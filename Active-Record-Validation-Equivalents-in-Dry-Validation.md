## 1. Validation Overview

When using ActiveRecord validation, you are declare your validations in the model in the following format:

`validates :name, :email, presence: true`

When using Dry Validation, you declare your validation in a seperate schema class using predicates to build up rules.
For example:

```ruby
require 'dry-validation'

class Schema < Dry::Validation::Schema
  key(:email) { |email| email.filled? }
  key(:name) { |name| name.filled? }
end
```
or the short-hand:

```ruby
require 'dry-validation'

class Schema < Dry::Validation::Schema
  key(:email, &:filled? }
  key(:name, &:filled? }
end
```
You can declare multiple predicates per key (or attribute) for example

Active Record: `validates :email, presence: true, format: { with: EMAIL_REGEX }`

Dry Validation: ` key(:email) { |email| email.filled? & email.format?(EMAIL_REGEX) }` 

## 2. Validation Helpers
### 2.1 acceptance
| Active Record Validation                         | Dry Validation                         |
|--------------------------------------------------|----------------------------------------|
| `validates :attr, acceptance: true`              | `key(:attr){ |attr| attr.eql?('1') }`  |
| `validates :attr, acceptance: { accept: 'yes' }` | `key(:attr){ |attr| attr.eql?('yes') }`|

Note: Active Record automatically creates the virtual acceptance attribute for you, so you will need to do this manually.

### 2.2 validates_associated
You will need to create a custom predicate to achieve this.

**Unsure if you can access the object & its associated objects in dry-v**

### 2.3 confirmation
| Active Record Validation              | Dry Validation        |
|---------------------------------------|-----------------------|
| `validates :attr, confirmation: true` | `confirmation(:attr)` |

> Note: Active Record automatically creates the virtual confirmation attribute for you, so you will need to do this manually.

> If using in combination with `:allow_nil` or `:allow_blank` options you will need to create your own rules instead of using the above dry validation helper.

### 2.4 exclusion
| Active Record Validation                    | Dry Validation                               |
|---------------------------------------------|----------------------------------------------|
| `validates :attr, exclusion: { in: array }` | `key(:attr){ |attr| attr.exclusion?(array) }`|

> Note: As per ActiveRecord docs, `:within` option is an alias of `:in`

### 2.5 format
| Active Record Validation                      | Dry Validation                               |
|-----------------------------------------------|----------------------------------------------|
| `validates :attr, format: { with: regex }`    | `key(:attr) { |attr| attr.format?(regex) }`  |
| `validates :attr, format: { without: regex }` | `key(:attr) { |attr| !attr.format?(regex) }` |

### 2.6 inclusion
| Active Record Validation                    | Dry Validation                                 |
|---------------------------------------------|------------------------------------------------|
| `validates :attr, inclusion: { in: array }` | `key(:attr) { |attr| attr.inclusion?(array) }` |

> Note: As per ActiveRecord docs, `:within` option is an alias of `:in`

### 2.7 Length
| Active Record                               | Dry Validation Predicate                    |
|---------------------------------------------|---------------------------------------------|
| `validates :attr, length: { minimum: int }` | `key(:attr) { |attr| attr.min_size?(int) }` |
| `validates :attr, length: { maximum: int }` | `key(:attr) { |attr| attr.max_size?(int) }` |
| `validates :attr, length: { in: range }`    | `key(:attr) { |attr| attr.size?(range) }`   |
| `validates :attr, length: { is: int }`      | `key(:attr) { |attr| attr.size?(int) }`     |

### 2.8 Numericality
| Active Record                                                     | Dry Validation Predicate                           |
|-------------------------------------------------------------------|----------------------------------------------------|
| `validates :name, numericality: true`                             | Custom Predicate                                   |
| `validates :attr, numericality: { only_integer: true }`           | `key(:attr){ |attr| attr.format?(/\A[+-]?\d+\Z/) }`|
| `validates :attr, numericality: { greater_than: int }`            | `key(:attr){ |attr| attr.gt?(int) }`               |
| `validates :attr, numericality: { greater_than_or_equal_to: int }`| `key(:attr){ |attr| attr.gteq?(int) }`             |
| `validates :attr, numericality: { less_than: int }`               | `key(:attr){ |attr| attr.lt?(int) }`               |
| `validates :attr, numericality: { less_than_or_equal_to: int }`   | `key(:attr){ |attr| attr.lteq?(int) }`             |
| `validates :attr, numericality: { equal_to: int }`                | `key(:attr){ |attr| attr.eql?(int) }`              |
| `validates :attr, numericality: { odd: int }`                     | custom predicate                                   |
| `validates :attr, numericality: { even: int }`                    | custom predicate                                   |

### 2.9 presence
| Active Record Validation          | Dry Validation                       |
|-----------------------------------|--------------------------------------|
| `validates :attr, presence: true` | `key(:attr) { |attr| attr.filled? }` |

#### Associations
If you want to be sure that an association is present, you'll need to create a custom predicate to test whether the associated object itself is present.

If you want to replicate Active Record's presence validation of an object associated via a has_one or has_many relationship (checking `.blank?` and `.marked_for_destruction?`), you will need a custom predicate.

#### Booleans
If you want to validate the presence of a boolean field (e.g. true or false) you should use the built in predicate `.bool?`.
E.g. `key(:attr) { |attr| attr.bool? }`

### 2.10 absence
| Active Record Validation          | Dry Validation                                                             |
|-----------------------------------|----------------------------------------------------------------------------|
| `validates :attr, absence: true`  | `key(:attr) { |attr| attr.blank? }` or `key(:attr) { |attr| attr.empty? }` |

#### none? or empty?
`empty?` allows an empty string(```""```), array(```[]```), hash(```{}```) etc.

`none?` allows `nil`

E.g.
`{}.empty? == true`, `[].empty? == true`, `"".empty? == true`, `nil.empty? == false`

`{}.none? == false`, `[].none? == false`, `"".none? == false`, `nil.none? == true`

Use whichever is most applicable remembering that an empty string can be turned into nil when using to_nil coercion.

#### Associations
If you want to be sure that an association is absent, you'll need create a custom predicate to test whether the associated object itself is absent.

#### Booleans
To validate the absence of a boolean field (e.g. not true or false) you should use:

`key(:attr) { |attr| attr.exclusion?([true, false]) }`

### 2.11 uniqueness
Custom Predicate

### 2.12 validates_with

### 2.13 validates_each

### 3. Common Validation Options
These are the common options allowed by ActiveRecord validations and their equivalents in Dry Validation

#### 3.1 `:allow_nil`
add `.none?` into your rule E.g.

**Active Record:** `validates :attr, length: { minimum: int, allow_nil: true }` 

**Dry Validation:** `key(:attr) { |attr| attr.none? | attr.min_size?(int) }`

#### 3.2  `:allow_blank`
add `.empty?` into your rule

**Active Record:** `validates :attr, length: { minimum: int, allow_blank: true }` 

**Dry Validation:** `key(:attr) { |attr| attr.empty? | attr.min_size?(int) }`

#### 3.3 `:message`
Custom messages are implemented through a seperate yaml file (see [wiki page](https://github.com/dryrb/dry-validation/wiki/Error-Messages))

#### 3.4 `:on`
To validate based on the state of the object (e.g. create or update) you would need to create a custom rule and access the persisted status of the object.
**Unsure whether this is possible**

### 4. Conditional Validation
In Active Record you can use `:if` or `:unless` to only perform a validation based on the result of a proc or method.
For example:
```ruby
validates :card_number, presence: true, if: :paid_with_card?
 
def paid_with_card?
  payment_type == "card"
end
```

To acheive this in Dry Validation you will need to create a custom rule.

.1. Initially we declare a rule for each of the attributes we need to reference
```ruby
key(:payment_type) { |payment_type| payment_type.inclusion?(["card", "cash", "cheque"]) }
key(:card_number) { |card_number| card_number.none? | card_number.filled? }
```
.2. Declare a custom predicate to check if `payment_type == 'card'`
```ruby
def paid_with_card?(value)
  value == "card"
end
```

.3. Declare a high level rule to require the card number if `payment_type == 'card'`
```ruby
rule(:require_card_number) do
  rule(:payment_type).paid_with_card? > rule(:card_number).filled?
end
```

Put it all together and you get:
```ruby
key(:payment_type) { |payment_type| payment_type.inclusion?(["card", "cash", "cheque"]) }
key(:card_number) { |card_number| card_number.none? | card_number.filled? }

rule(:require_card_number) do
  rule(:payment_type).paid_with_card? > rule(:card_number).
end 

def paid_with_card?(value)
  value == "card"
end
```