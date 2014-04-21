#### email

* Description: Check that the value is a valid email address.
* Parameter: none

#### max_length

* Description: Check that the value is a string shorter or equal than a certain length.
* Parameter: The length (required)
* Example:
```php
['max_length' => 10]
// 'hello' => true
// 'hello world' => false

Note: this validator is UTF-8 aware and requires `mbstring` extension to be loaded.
```

#### min_length

* Description: Check that the value is a string longer or equal than a certain length.
* Parameter: The length (required)
* Example:
```php
['min_length' => 10]
// 'hello' => false
// 'hello world' => true

Note: this validator is UTF-8 aware and requires `mbstring` extension to be loaded.
```

#### regexp

* Description: Check that the value matches a regular expression
* Parameter: The regular expression (required).
* Example:
```php
['regexp' => "/^([\p{L}0-9\-_]+)$/u"]
// 'rémi-123' => true
// 'garbage !$' => false
```

#### required

* Parameter: none
* Description:

#### trim

* Description: Check that the value is a string (or a integer that will be cast to string) and trim it.
* Parameter: The character that will be stripped (optional). Default is PHP's [trim](http://www.php.net/trim) default.
* Example:
```php
['trim']
['trim' => " \t\n\r\0\x0B"]
```