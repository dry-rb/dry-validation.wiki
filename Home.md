# dry-validation

This wiki documents dry-validation API.

### Rules Depending On Other Rules

When a rule needs input from other rules and depends on their results you can
define it using `rule` DSL. A common example of this is "confirmation validation":

``` ruby
class Schema < Dry::Validation::Schema
  key(:password, &:filled?)
  key(:password_confirmation, &:filled?)

  rule(:password_confirmation, eql?: [:password, :password_confirmation])
end
```

A short version of the same thing:

``` ruby
class Schema < Dry::Validation::Schema
  confirmation(:password)
end
```

Notice that you must add `:password_confirmation` error message configuration if
you want to have the error converted to a message.

### Defining Custom Predicates

You can simply define predicate methods on your schema object:

``` ruby
class Schema < Dry::Validation::Schema
  key(:email) { |value| value.str? & value.email? }

  def email?(value)
    ! /magical-regex-that-matches-emails/.match(value).nil?
  end
end
```

You can also re-use a predicate container across multiple schemas:

``` ruby
module MyPredicates
  include Dry::Validation::Predicates

  predicate(:email?) do |input|
    ! /magical-regex-that-matches-emails/.match(value).nil?
  end
end

class Schema < Dry::Validation::Schema
  configure do |config|
    config.predicates = MyPredicates
  end

  key(:email) { |value| value.str? & value.email? }
end
```

You need to provide error messages for your custom predicates if you want them
to work with `Schem#messages` interface.

You can learn how to do that in the [Error Messages](https://github.com/dryrb/dry-validation#error-messages) section.

## List of Built-In Predicates

### Basic

* `none?`
* `eql?`
* `key?`

### Types

* `str?`
* `int?`
* `float?`
* `decimal?`
* `bool?`
* `date?`
* `date_time?`
* `time?`
* `array?`
* `hash?`

### Number, String, Collection

* `empty?`
* `filled?`
* `gt?`
* `gteq?`
* `lt?`
* `lteq?`
* `max_size?`
* `min_size?`
* `size?(int)`
* `size?(range)`
* `format?`
* `inclusion?`
* `exclusion?`

## Error Messages

By default `dry-validation` comes with a set of pre-defined error messages for
every built-in predicate. They are defined in [a yaml file](https://github.com/dryrb/dry-validation/blob/master/config/errors.yml)
which is shipped with the gem. This file is compatible with `I18n` format.

You can provide your own messages and configure your schemas to use it like that:

``` ruby
class Schema < Dry::Validation::Schema
  configure { |config| config.messages_file = '/path/to/my/errors.yml' }
end
```

You can also provide a namespace per-schema that will be used by default:

``` ruby
class Schema < Dry::Validation::Schema
  configure { |config| config.namespace = :user }
end
```

Lookup rules:

``` yaml
en:
  errors:
    size?:
      arg:
        default: "%{name} size must be %{num}"
        range: "%{name} size must be within %{left} - %{right}"

      value:
        string:
          arg:
            default: "%{name} length must be %{num}"
            range: "%{name} length must be within %{left} - %{right}"

    filled?: "%{name} must be filled"

    rules:
      email:
        filled?: "the email is missing"

      user:
        filled?: "%{name} name cannot be blank"

        rules:
          address:
            filled?: "You gotta tell us where you live"
```

Given the yaml file above, messages lookup works as follows:

``` ruby
messages = Dry::Validation::Messages.load('/path/to/our/errors.yml')

# matching arg type for size? predicate
messages[:size?, rule: :name, arg_type: Fixnum] # => "%{name} size must be %{num}"
messages[:size?, rule: :name, arg_type: Range] # => "%{name} size must within %{left} - %{right}"

# matching val type for size? predicate
messages[:size?, rule: :name, val_type: String] # => "%{name} length must be %{num}"

# matching predicate
messages[:filled?, rule: :age] # => "%{name} must be filled"
messages[:filled?, rule: :address] # => "%{name} must be filled"

# matching predicate for a specific rule
messages[:filled?, rule: :email] # => "the email is missing"

# with namespaced messages
user_messages = messages.namespaced(:user)

user_messages[:filled?, rule: :age] # "%{name} cannot be blank"
user_messages[:filled?, rule: :address] # "You gotta tell us where you live"
```

By configuring `messages_file` and/or `namespace` in a schema, default messages
are going to be automatically merged with your overrides and/or namespaced.

## I18n Integration

If you are using `i18n` gem and load it before `dry-validation` then you'll be
able to configure a schema to use `i18n` messages:

``` ruby
require 'i18n'
require 'dry-validation'

class Schema < Dry::Validation::Schema
  configure { config.messages = :i18n }

  key(:email, &:filled?)
end

schema = Schema.new

# return default translations
puts schema.call(email: '').messages
{ :email => ["email must be filled"] }

# return other translations (assuming you have it :))
puts schema.call(email: '').messages(locale: :pl)
{ :email => ["email musi być wypełniony"] }
```

Important: I18n must be initialized before using schema, `dry-validation` does
not try to do it for you, it only sets its default error translations automatically.

## Rule AST

Internally, `dry-validation` uses a simple AST representation of rules and errors
to produce rule objects and error messages. If you would like to programatically
generate rules, it is a very simple process:

``` ruby
ast = [
  [
    :and,
    [
      [:key, [:age, [:predicate, [:key?, []]]]],
      [
        :and,
        [
          [:val, [:age, [:predicate, [:filled?, []]]]],
          [:val, [:age, [:predicate, [:gt?, [18]]]]]
        ]
      ]
    ]
  ]
]

compiler = Dry::Validation::RuleCompiler.new(Dry::Validation::Predicates)

# compile an array of rule objects
rules = compiler.call(ast)

puts rules.inspect
# [
#   #<Dry::Validation::Rule::Conjunction
#     left=#<Dry::Validation::Rule::Key name=:age predicate=#<Dry::Validation::Predicate id=:key?>>
#     right=#<Dry::Validation::Rule::Conjunction
#       left=#<Dry::Validation::Rule::Value name=:age predicate=#<Dry::Validation::Predicate id=:filled?>>
#       right=#<Dry::Validation::Rule::Value name=:age predicate=#<Dry::Validation::Predicate id=:gt?>>>>
# ]

# dump it back to ast
puts rules.map(&:to_ary).inspect
# [[:and, [:key, [:age, [:predicate, [:key?, [:age]]]]], [[:and, [:val, [:age, [:predicate, [:filled?, []]]]], [[:val, [:age, [:predicate, [:gt?, [18]]]]]]]]]]
```

Complete docs for the AST format are coming soon, for now please refer to
[this spec](https://github.com/dryrb/dry-validation/blob/master/spec/unit/rule_compiler_spec.rb).