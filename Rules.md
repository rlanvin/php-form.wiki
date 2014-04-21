#### required

* Parameter: none
* Description:

#### trim

* Description: Check that the value is a string (or a integer that will be cast to string) and trim it.
* Parameter: The character that will be stripped (optional) Default is PHP's [trim](http://www.php.net/trim) default.
* Example:
```php
['trim']
['trim' => " \t\n\r\0\x0B"]
```