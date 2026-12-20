# Enum-Backed Entities

Omnia lets you define Drupal content entities using a PHP 8.3 backed enum as the single source of truth for all base
fields. This provides autocomplete, refactoring safety, and concise storage queries without repetitive
`BaseFieldDefinition` boilerplate.

## Step 1: Define Your Field Enum

Create a string-backed enum implementing `FieldEnumInterface`. Each case represents a Drupal base field and declares its
label, type, constraints, cardinality, default value, and settings:

```php
namespace Drupal\my_module\Entity;

use Drupal\omnia\Entity\FieldEnumInterface;

enum MemberField: string implements FieldEnumInterface {

  case Email = 'email';
  case FullName = 'full_name';
  case Photo = 'photo';

  public function label(): string {
    return match ($this) {
      self::Email => 'Email',
      self::FullName => 'Full Name',
      self::Photo => 'Photo',
    };
  }

  public function type(): string {
    return match ($this) {
      self::Email => 'email',
      self::FullName => 'string',
      self::Photo => 'entity_reference',
    };
  }

  public function required(): bool {
    return $this !== self::Photo;
  }

  public function unique(): bool {
    return $this === self::Email;
  }

  public function unlimitedCardinality(): bool {
    return FALSE;
  }

  public function default(): mixed {
    return NULL;
  }

  public function settings(): array {
    return match ($this) {
      self::Photo => ['target_type' => 'file'],
      default => [],
    };
  }

}
```

## Step 2: Create the Entity Class

Annotate your entity with `#[EnumBackedEntity(...)]` (which automatically wires `EnumBackedEntityStorage` and default
`id`/`uuid` entity keys), extend `EnumBackedEntityBase`, and return your enum class from `getFieldEnumClass()`:

```php
namespace Drupal\my_module\Entity;

use Drupal\Core\StringTranslation\TranslatableMarkup;
use Drupal\omnia\Attribute\EnumBackedEntity;
use Drupal\omnia\Entity\EnumBackedEntityBase;

#[EnumBackedEntity(
  id: 'my_member',
  label: new TranslatableMarkup('Member'),
  withUUID: TRUE,
)]
class Member extends EnumBackedEntityBase {

  protected static function getFieldEnumClass(): string {
    return MemberField::class;
  }

}
```

`EnumBackedEntityBase` automatically turns every enum case into a Drupal `BaseFieldDefinition` (including `UniqueField`
constraints and unlimited cardinality).

## Step 3: Create, Read, and Query Entities

Use the typed `storage()` helper and your enum cases everywhere:

```php
$storage = Member::storage($this->entityTypeManager);

// Create and save
$member = $storage->create();
$member
  ->setValue(MemberField::Email, 'jane@esncy.org')
  ->setValue(MemberField::FullName, 'Jane Doe')
  ->save();

// Read values (automatically extracts target_id for entity_reference fields and arrays for multi-value fields)
$email = $member->getValue(MemberField::Email);

// Query by unique field or count matches
$existing = $storage->getByUniqueField(MemberField::Email, 'jane@esncy.org');
$total = $storage->countByField(MemberField::FullName, 'Jane Doe');
```

## Step 4: Extending Storage for Custom Queries (Optional)

If your entity needs domain-specific query helpers, extend `EnumBackedEntityStorage` (and
`EnumBackedEntityStorageInterface`) and register it in the `#[EnumBackedEntity]` attribute:

```php
namespace Drupal\my_module\Entity;

use Drupal\omnia\Entity\EnumBackedEntityStorage;

class MyEntityStorage extends EnumBackedEntityStorage {

  public function countByEmail(string $email): int {
    return $this->countByField(MemberField::Email, $email);
  }

}
```

Then pass `handlers: ['storage' => MyEntityStorage::class]` to `#[EnumBackedEntity(...)]`. Calling
`MyEntity::storage($this->entityTypeManager)` will automatically verify and return your custom storage instance.

<!-- api-ref
Drupal\omnia\Attribute\EnumBackedEntity | Class attribute registering an enum-backed Drupal content entity
Drupal\omnia\Entity\FieldEnumInterface | Interface implemented by field enums
Drupal\omnia\Entity\EnumBackedEntityBase | Base entity class with automatic baseFieldDefinitions() and typed getters/setters
Drupal\omnia\Entity\EnumBackedEntityInterface | Interface for enum-backed content entities
Drupal\omnia\Entity\EnumBackedEntityStorage | Storage handler with getByUniqueField() and countByField()
Drupal\omnia\Entity\EnumBackedEntityStorageInterface | Interface for enum-backed entity storage handlers
-->
