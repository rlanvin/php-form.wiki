#### email

* Description: Check that the value is a valid email address.
* Parameter: none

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