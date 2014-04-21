### Basic rules

#### date

* Description: Check that the value is a valid date (with or without a time).
* Parameter: none
* Note: This validator relies on PHP's [strtotime](http://www.php.net/strtotime).

#### email

* Description: Check that the value is a valid email address.
* Parameter: none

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