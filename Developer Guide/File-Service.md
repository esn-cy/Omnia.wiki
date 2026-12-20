# File Service (`omnia.file_service`)

Omnia provides a safe, structured way for modules to store, replace, move, and serve managed files (especially private
files) that should never live in Drupal's default public directory.

## Step 1: Create a Custom Stream Wrapper

Omnia's directory clean-up safeguards only operate on URIs backed by a `StreamWrapperBase` subclass. Create one for your
module to get isolated storage (and automatic `.htaccess` deny-all protection for private files):

```php
namespace Drupal\my_module\StreamWrapper;

use Drupal\Core\GeneratedUrl;
use Drupal\Core\Url;
use Drupal\omnia\StreamWrapper\StreamWrapperBase;

class MyModulePrivateStream extends StreamWrapperBase {

  public function moduleMachineName(): string {
    return 'my_module';
  }

  public function moduleFormatedName(): string {
    return 'My Module';
  }

  public function isPrivate(): bool {
    return TRUE; // Stored in DRUPAL_ROOT . '/../../private/my_module_storage'
  }

  public function getExternalUrl(): GeneratedUrl|string {
    $path = str_replace('\\', '/', $this->getTarget());
    return Url::fromRoute('my_module.file_access', ['filepath' => $path], ['absolute' => TRUE])->toString();
  }

}
```

Register the stream wrapper in `my_module.services.yml`:

```yaml
services:
  stream_wrapper.my_module_private:
    class: Drupal\my_module\StreamWrapper\MyModulePrivateStream
    tags:
      - { name: stream_wrapper, scheme: my_module_private }
```

## Step 2: Subclass `FileServiceBase`

While `omnia.file_service` can be injected directly for reading, moving, or replacing files, creating and deleting files
are intentionally `protected` so each module enforces its own directory layout and file usage tracking.

Extend `FileServiceBase` in your module:

```php
namespace Drupal\my_module\Service;

use Drupal\omnia\Service\FileServiceBase;

class MyFileService extends FileServiceBase {

  public function saveMemberPhoto(string $binaryData, int $memberId): ?string {
    return $this->createFile(
      fileData: $binaryData,
      directory: "my_module_private://members/$memberId",
      fileName: 'photo',
      moduleName: 'my_module',
      entities: ['my_member' => $memberId],
    );
  }

  public function deleteMemberFolder(int $memberId): bool {
    return $this->deleteDirectory("my_module_private://members/$memberId");
  }

}
```

Register it in `my_module.services.yml` with the same parent arguments as `omnia.file_service`:

```yaml
services:
  my_module.file_service:
    class: Drupal\my_module\Service\MyFileService
    parent: omnia.file_service
```

## Step 3: Use Your File Service

When saving or replacing files, Omnia automatically detects the MIME type (`jpg`, `png`, or `pdf`), writes the file,
marks the Drupal file entity permanent, records file usage, and resets entity caches:

```php
// Save a new photo and store the returned Drupal file ID on your entity
$fileId = $this->myFileService->saveMemberPhoto($uploadedBytes, $member->id());

// Later, replace the image in place without changing the file ID
$this->myFileService->replaceFileData($fileId, $newBytes);

// Or move it to another directory inside your scheme
$this->myFileService->moveFile($fileId, 'my_module_private://archive', "item_{$entity->id()}");
```

## Step 4: Serve Private Files via `FileAccessControllerBase`

Because private stream wrappers live outside the web root, create a controller extending `FileAccessControllerBase` to
serve downloads securely:

```php
namespace Drupal\my_module\Controller;

use Drupal\my_module\StreamWrapper\MyModulePrivateStream;
use Drupal\omnia\Controller\FileAccessControllerBase;
use Drupal\omnia\StreamWrapper\StreamWrapperBase;
use Symfony\Component\HttpFoundation\Response;

class MyFileAccessController extends FileAccessControllerBase {

  public function schemeName(): string {
    return 'my_module_private';
  }

  public function streamWrapper(): StreamWrapperBase {
    return new MyModulePrivateStream();
  }

  public function downloadFile(string $folder, string $filename): Response {
    return $this->download("$folder/$filename");
  }

}
```

Wire the route in `my_module.routing.yml`:

```yaml
my_module.file_access:
  path: '/my-module/files/{folder}/{filename}'
  defaults:
    _controller: '\Drupal\my_module\Controller\MyFileAccessController::downloadFile'
  requirements:
    _access: 'TRUE'
```

`FileAccessControllerBase::download()` automatically invokes Drupal's `hook_file_download($uri)` and denies access
(`403`) unless a module returns response headers and no module returns `-1`. Implement `hook_file_download()` in
`my_module.module` to enforce your access rules:

```php
use Drupal\Core\StreamWrapper\StreamWrapperManager;

/**
 * Implements hook_file_download().
 */
function my_module_file_download(string $uri): array|int|null {
  if (StreamWrapperManager::getScheme($uri) !== 'my_module_private') {
    return NULL;
  }

  if (!\Drupal::currentUser()->hasPermission('access my module files')) {
    return -1;
  }

  return [
    'Content-Type' => \Drupal::service('file.mime_type.guesser')->guessMimeType($uri),
    'Cache-Control' => 'private',
  ];
}
```

<!-- api-ref
Drupal\omnia\Service\FileServiceBase | File creation, replacement, inspection, and safeguarded directory operations
Drupal\omnia\StreamWrapper\StreamWrapperBase | Base class for isolated public/private module storage schemes
Drupal\omnia\Controller\FileAccessControllerBase | Base controller for serving private stream wrapper files
-->
