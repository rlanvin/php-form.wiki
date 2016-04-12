- Internal type rules
  - [`is_empty`](#is_empty)
  - [`is_array`](#is_array)
  - [`is_string`](#is_string)
- Type rules
  - [`bool`](#bool)
  - [`date`](#date) [`datetime`](#datetime) [`time`](#time)
  - [`numeric`](#numeric) [`integer`](#integer) [`decimal`](#decimal) [`intl_integer`](#intl_integer) [`intl_decimal`](#intl_decimal)
  - [`email`](#email)
  - [`url`](#url)
  - [`ip`](#ip) [`ipv4`](#ipv4) [`ipv6`](#ipv6)
- Value rules
  - [`in`](#in) [`in_keys`](#in_keys)
  - [`between`](#between) [`min`](#min) [`max`](#max)
  - [`length`](#length) [`min_length`](#min_length) [`max_length`](#max_length)
  - [`regexp`](#regexp)
- Special rules
  - [`trim`](#trim)
  - [`required`](#required)
  - [`each`](#each)
  - [Sub-validator](#sub-validator)
  - [Callback](#callback)

## Internal type rules

These rules validate the *internal type* of the parameter, i.e. the type of the variable itself. For normal HTML form validation, they are not that useful, since everything is either a string or an array.

### `is_empty`

Check if the value is either `null`, an empty string or an empty array. This rule differs from PHP's `is_empty` in that 0 is not considered empty.

 * Parameter: none

### `is_array`

Check if the value is an array.

 * Parameter: none

When using this validator, keep in mind that the final value after validation might or might not be an array. Therefore, you should always test the type of the value before using it as an array, otherwise you might get PHP errors such as "expected an array, string given".

For more control over validating array of values, check the special rule [`each`](#each).

### `is_string`

Check if the value is a string.

 * Parameter: none

## Type rules

These rules check the type of the value that have been submitted, independantly of the type of the variable itself.

### `bool`

Check if the value is a boolean. The following values are considered a boolean:

```php
'true', 't', 'yes', 'y', 'on', '1', 1, true // true
'false', 'f', 'no', 'n', 'off', '0', 0, false // false
```

* Parameter: sanitizing option (optional) <sub><sup>(version >= 2.0)</sub></sup>

By default, this rule will only sanitize string values.

So for example the strings `'false'`, `'f'`, `'no'`, `'n'` and `'off'` will be converted to the string `'0'`, but the integer `0` and the boolean `false` will not be modified and retain their type.

Value            | Description
-----------------|-----------------------
`true` (default) | sanitize only strings
`false`          | do not sanitize (value remains the original)
`'bool'`         | sanitize and cast everything to a boolean
`'int'`          | sanitize and cast everything to an int
`'string'`       | sanitize and cast everything to a string

### `date`

Check if the value is a valid date representation.

* Parameter: Date format expected (default is `Y-m-d`) or `null` or `false` to accept any valid date format (not recommended). <sub><sup>(version >= 2.0)</sub></sup>

### `datetime`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is a datetime expression. Shortcut for [`date`](#date).

```php
[`datetime`]
// is the same as:
['date' => 'Y-m-d H:i:s']
```

### `time`

Check if the value is a time. Shortcut for [`date`](#date).

```php
[`time`]
// is the same as:
['date' => 'H:i']
```

### `numeric`

Check if the value is a number or a [numeric string](http://php.net/manual/en/function.is-numeric.php), that is an integer or a float. This rule is not recommended as it is very loose, and you should consider using one of the following: [`integer`](#integer), [`intl_integer`](#intl_integer), [`decimal`](#decimal) or [`intl_decimal`](#intl_decimal) instead.

* Parameter: None

### `integer`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is an integer number. Number with fractional parts (decimal) and/or thousands separators will be rejected. For example `1000` will be accepted, but `1 000` or `1,000` will not. For more localization options, check [`intl_integer`](#intl_integer).

* Parameter: None

### `decimal`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is a decimal (a float). The decimal separator is optionnal, but must be "." (dot). Number with thousands separators will be rejected. For example `1234.56` will be accepted, but `1,234.56` will not. For more localization options, check [`intl_decimal`](#intl_decimal).

* Parameter: None

### `intl_integer`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is a integer number, using [the `intl` extension](http://php.net/manual/en/book.intl.php), and convert to int on success.

* Parameter: The locale (leave empty to use the current locale [in the `Locale` class](http://php.net/manual/en/class.locale.php))

Example:

```php
['intl_integer' => 'fr_FR']
// or, if the default locale is already fr_FR, you can just write:
['intl_integer']

// '1 000' and '1.000' are valid and will be converted to 1000
```

### `intl_decimal`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is a decimal number, using [the `intl` extension](http://php.net/manual/en/book.intl.php). The format of the decimal number to expect is determined by the current locale.

* Parameter: The locale (leave empty to use the current locale [in the `Locale` class](http://php.net/manual/en/class.locale.php))

Example:

```php
['intl_decimal' => 'fr_FR']
// or, if the default locale is already fr_FR, you can just write:
['intl_decimal']

// '1.000,42' and '1 000,42' are valid and will be converted to 1000.42
```

### `email`

Check if the value is a valid email address.

* Parameter: none

Note: This rule is based on [PHP's `filter_var`](http://php.net/manual/en/function.filter-var.php), and suffers from the same restrictions.

> In general, this validates e-mail addresses against the syntax in RFC 822, with the exceptions that comments and whitespace folding are not supported.

### `url`

Check if a value is a valid URL. It must begin with a protocol, but not necessarily `http://` (`ssh://`, 'mailto://` are also valid)

* Parameter: protocol(s) to check (default is to accept any protocol)

Example:

```php
['url'] // will accept http://www.google.com and ssh://github.com
['url' => 'http'] // will only accept url starting with http
['url' => ['http','https']] // will only accept url starting with http or https
```

Note: This rule is based on [PHP's `filter_var`](http://php.net/manual/en/function.filter-var.php) and suffers from the same restrictions, in particular when it comes to internationalized domain names.

> Validates value as URL (according to [RFC 2396](http://www.faqs.org/rfcs/rfc2396). Beware a valid URL may not specify the HTTP protocol http:// so further validation may be required to determine the URL uses an expected protocol, e.g. ssh:// or mailto://. Note that the function will only find ASCII URLs to be valid; internationalized domain names (containing non-ASCII characters) will fail.

### `ip`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is a valid string representation of an IP address (IPv4 or IPv6).

* Parameter: a combination of constants from [PHP's `filter_var`](http://php.net/manual/en/filter.filters.validate.php) (optional)

Name                        | Description
----------------------------|--------------------------
`FILTER_FLAG_IPV4`          | only IPv4 (see [`ipv4`](#ipv4))
`FILTER_FLAG_IPV6`          | only IPv6 (see [`ipv6`](#ipv6))
`FILTER_FLAG_NO_PRIV_RANGE` | not from private range
`FILTER_FLAG_NO_RES_RANGE`  | not from reserver range

Example:

```php
['ip'] // validate any IPv4 or IPv6
['ip' => FILTER_FLAG_IPv4 | FILTER_FLAG_NO_PRIV_RANGE] // validate any public IPv4 (excluding private ranges)
```

### `ipv4`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is a valid IPv4. Shortcut for [`ip`](#ip).

* Parameter: none

### `ipv6`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is a valid IPv6. Shortcut for [`ip`](#ip).

* Parameter: none

## Value rules

### `in`

Check if the value is in an array of values.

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

For more control over validating array of values, check the special rule [`each`](#each).

### `in_keys`

Same as [`in`](#in), excepts that it checks that the value is a key of the array. Consequently it also checks that the value can be used as a key (`string` or `int` type).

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

For more control over validating array of values, check the special rule [`each`](#each).


### `between`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is between two values (inclusive). Works with any type that can be compared by PHP.

* Parameter: an array of exactly 2 values - minimum or `null` and maximum or `null`. (required)

Example:

```php
['between' => [0,10]]
// 5 will pass
// 12 will not

['between' => [10,null]]
// 10 or anything greater than 10 will pass

['between' => ['2015-01-01','2015-01-31']]
// '2015-01-15' will pass
// '2016-01-15' will not
```

Note: while this rule works with any type, it is **highly recommended** to check the type first with [one of the type rules](#type-rules), otherwise you might have unpleasant surprises due to PHP's loose type comparison.

### `min`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is greater or equal than a given value. Works with any type that can be compared by PHP.

* Parameter: the minimum value (required)

Example:

```php
['min' => 10]
// 10 or anything greater than 10 will pass
```

### `max`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the value is less or equal than a given value. Works with any type that can be compared by PHP.

* Parameter: the maximum value (required)

```php
['max' => 10]
// 10 or anything less than 10 will pass (including negative values)
```

### `length`

<sub><sup>(version >= 2.0)</sub></sup>

Check if the length of the value is between two values (inclusive). Consequently, it also checks if the value is a string or can be converted to a string. This rule can validate UTF-8 strings and requires [the `mbstring` extension](http://php.net/manual/en/mbstring.installation.php) to be loaded and configured.

* Parameter: an array of exactly 2 values - minimum or `null` and maximum or `null`. (required)

### `min_length`

Check if the length of the value is greater or equal than a given length. Consequently, it also checks if the value is a string or can be converted to a string. 

This rule can validate UTF-8 strings and requires [the `mbstring` extension](http://php.net/manual/en/mbstring.installation.php) to be loaded and configured.

* Parameter: the length (required)

```php
['min_length' => 10]
// 'hello' => false
// 'hello world' => true
```

Note: For this validator to have an effect, it must be paired with [`required`](#required) or with the option `allow_empty => false`.

### `max_length`

Check if the length of the value is less or equal than a given length.

This rule can validate UTF-8 strings and requires [the `mbstring` extension](http://php.net/manual/en/mbstring.installation.php) to be loaded and configured.

* Parameter: the length (required)

```php
['max_length' => 10]
// 'hello' => true
// 'hello world' => false
```

### `regexp`

Check if the value matches a regular expression

* Parameter: the regular expression (required).

Example:
```php
['regexp' => "/^([\p{L}0-9\-_]+)$/u"]
// 'rémi-123' => true
// 'garbage !$' => false
```

## Special rules

### `trim`

Trim the value. This rule will always pass, even if the value cannot be trimmed (e.g. an array).

* Parameter: The character(s) that will be stripped (optional). Default is PHP's [trim](http://www.php.net/trim) default.

Example:
```php
['trim']
['trim' => " \t\n\r\0\x0B"]
```

### `required`

The rule `required` will check if a value is present.

The following values are considered empty and will fail the check:
* `''` (empty string)
* `'       '` (a string only made of space)
* `null`
* `array()` (empty array)

The following values are considered not empty and will pass check:
* `0` (integer zero - considered as a valid integer value)
* `false` (boolean false - considered as a valid boolean value)

**Important** When the `required` rule is not present, it will cause empty value to pass all validators by default. Validators such as `min_length` will have no effect, and [callbacks](#custom-rules) will not be called. You can change this behavior by setting `allow_empty => false` in the options.

### `each`

The rule `each` will cause the validation to treat the value as an array, and validate each element of the array individually.

This rule will **automatically cast the value to an array**. Therefore, when using `each` alone, you are guaranteed that the value at the end will be of type array, which is usually the desired behavior in a web application. However if you want to have a strict type validation (i.e. fail when the value is not an array, for example with an API), you must use the [`is_array`](#is_array) validator **before** `each`.

This rule will also not run any validator on empty arrays. If you want to reject an empty array, you must use the [`required`](#required) validator before `each`.

If you want to reject empty values *inside* the array, you must use the [`required`](#required) validator inside the `each` validator.

Example #1:

HTML form:
```html
<p><input type="input" name="tags[]" value=""></p>
<p><input type="input" name="tags[]" value=""></p>
<p><input type="input" name="tags[]" value=""></p>
```

PHP:
```php
$form = new Form\Validator([
  'tags' => ['each' => ['required', 'trim', 'min_length' => 2, 'max_length' => 16]]
]);
$form->validate($_POST);
```

This will check that each tag in the `tags` array posted is not empty (`required`), and is between 2 and 16 characters long after trimming.

Example #2: using `each` instead of `in`

HTML form:
```html
<p><label><input type="checkbox" name="colors[]" value="red"> Red</label></p>
<p><label><input type="checkbox" name="colors[]" value="blue"> Blue</label></p>
<p><label><input type="checkbox" name="colors[]" value="green"> Green</label></p>
```

PHP:
```php
$form = new Form\Validator([
  'colors' => ['each' => ['in' => array('red','blue','green')]]
]);
$form->validate($_POST);
```

The above code will check that each colors in either "red", "blue" or "green".

The rule `each` is also special in that it will not appear "as it" in the errors. Instead, the index of the offending value will be returned. For example:

```php
// Input values are:
// ['colors' => ['red', 'blue', 'yellow']]

$form->getErrors();
// [
//   'colors' => [
//     2 => [
//       'in' => array('red','blue','green')
//     ]
//   ]
// ]
```

### Sub-validator

It's possible to pass another instance of `Form\Validator` as a rule - in this case it is called a "sub-validator".

This is used when a element to be validated contains more elements to be validated, such as when passing a object or a assoc array. For example, let's say your input is (in JSON):

```js
{
  "id": 1
  "address": {
    "street": "Some street",
    "postcode": 42,
    "city": "Some city"
  }
}
```

You can validate it with:

```php
$form = new Form\Validator([
    'id' => ['required'],
    'address' => new Form\Validator(array(
        'street' => ['required']
        'postcode' => ['required']
        'city' => ['required']
    ))
));
```

#### Sub-validator + `each`

It is also possible to combine `each` and a sub-validator, for example if you want validate an array of assoc arrays.

### Callback

Any special validation need can be fulfilled with a custom rule. You can pick any name for your custom rule and pass a [callable](http://www.php.net/manual/en/language.types.callable.php), for example a closure.

The callback takes 2 parameters: the value, and the form object itself (in case you need to access it).

The callback must return `true` on success or `false` on failure.

Example:
```php
$identical_password_validator = function($confirmation, $form) {
  return $form->password == $confirmation;
};

$form = new Form\Validator([
  'password' => ['required', 'min_length' => 6],
  'password_confirm' => ['required', 'identical' => $identical_password_validator]
]);

$form->validate(array('password' => 'abcdef', 'password_confirm' => 'abcdef'); // true
$form->validate(array('password' => 'abcdef', 'password_confirm' => 'x')); // false with 'identical' validation error
```

**Important** Fields are processed in order, so a callback can only access values of the fields already processed. For example, the following code will NOT work:

```php
$form = new Form\Validator([
  // the callback will be called before password has been validated, so $form->password will not be available!
  'password_confirm' => ['required', 'identical' => $identical_password_validator],
  'password' => ['required', 'min_length' => 6]
]);
```

The name of your custom rule will used in the errors array if the validation fails. For example in the previous example the value returned by `getErrors()` would look like:

```php
['password_confirm' => ['identical' => true]]
```