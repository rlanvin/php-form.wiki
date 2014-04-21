### Basic rules

The rules are written in alphabetical order.

#### date

* Description: Check that the value is a valid date (with or without a time).
* Parameter: none
* Note: This validator relies on PHP's [strtotime](http://www.php.net/strtotime).

#### email

* Description: Check that the value is a valid email address.
* Parameter: none

#### in

* Description: Check that the value is in an array of values.
* Parameter: Array of allowed values (required)

Example:
```php
['in' => array('foo','bar')]
// 'foo' => true
// 'foobar' => false
```

If the value itself is a array, this will check that all values of the array are in the array given as a parameter.

Example:
```php
['in' => array('foo','bar')]
// ['foo','bar'] => true ('foo' and 'bar' are both allowed)
// ['foo', 'foobar'] => false ('foo' is allowed, but not 'foobar')
```

For more control over validating array of values, check the special rule [each](#each).

#### in_keys

* Description: Same as [in](#in) expects it checks that the value is a key of the array. Consequently it also checks that the value can be used as a key (string or int).
* Parameter: Associative array where the key is the allowed value (required).

Example:
```php
['in_keys' => array(1 => 'Foo', 2 => 'Bar')]
// 1 => true
// 3 => false
// 'foo' => false
```

If the value itself is a array, this will check that all values of the array are keys of the array given as a parameter.

Example:
```php
['in' => array(1 => 'Foo', 2 => 'Bar')]
// [1,2] => true
// [1,3] => false
// ['Foo','Bar'] => false
```

For more control over validating array of values, check the special rule [each](#each).

#### max_length

* Description: Check that the value is a string shorter or equal than a certain length.
* Parameter: The length (required)
* Note: this validator is UTF-8 aware and requires `mbstring` extension to be loaded.
```php
['max_length' => 10]
// 'hello' => true
// 'hello world' => false
```

#### min_length

* Description: Check that the value is a string longer or equal than a certain length.
* Parameter: The length (required)
* Note: this validator is UTF-8 aware and requires `mbstring` extension to be loaded.

Example:
```php
['min_length' => 10]
// 'hello' => false
// 'hello world' => true
```

#### regexp

* Description: Check that the value matches a regular expression
* Parameter: The regular expression (required).

Example:
```php
['regexp' => "/^([\p{L}0-9\-_]+)$/u"]
// 'rémi-123' => true
// 'garbage !$' => false
```

#### required

* Description:
* Parameter: none

#### time

* Description: Check that the value is a valid time format "HH:MM" (24 hours)
* Parameter: none

#### trim

* Description: Check that the value is a string (or a integer that will be cast to string) and trim it.
* Parameter: The character that will be stripped (optional). Default is PHP's [trim](http://www.php.net/trim) default.

Example:
```php
['trim']
['trim' => " \t\n\r\0\x0B"]
```

### Special rules

#### Each

#### Custom rule (callback)

#### Subform