## Basic rules

The rules are written in alphabetical order.

### `date`

Check that the value is a valid date (with or without a time). This validator relies on PHP's [strtotime](http://www.php.net/strtotime).

* Parameter: none

### `email`

Check that the value is a valid email address.

* Parameter: none

### `in`

Check that the value is in an array of values.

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

### `is_array`

Check that the value is an array.

When using this validator, keep in mind that the final value after validation might or might not be an array. Therefore, you should not always test the type of the value before using it as an array, otherwise you'll get PHP errors such as "expected an array, string given".

For more control over validating array of values, check the special rule [`each`](#each).

 * Parameter: none

### `max_length`

Check that the value is a string shorter or equal than a certain length. This validator is UTF-8 aware and requires `mbstring` extension to be loaded and properly configured (e.g. with `mb_internal_encoding()` or in php.ini).

* Parameter: The length (required)

```php
['max_length' => 10]
// 'hello' => true
// 'hello world' => false
```

### `min_length`

Check that the value is a string longer or equal than a certain length.

This validator is UTF-8 aware and requires `mbstring` extension to be loaded (e.g. with `mb_internal_encoding()` or in php.ini).

For this validator to have an effect, it must be paired with [`required`](#required) or with the option `allow_empty => false`.

* Parameter: The length (required)

```php
['min_length' => 10]
// 'hello' => false
// 'hello world' => true
```

### `regexp`

Check that the value matches a regular expression

* Parameter: The regular expression (required).

Example:
```php
['regexp' => "/^([\p{L}0-9\-_]+)$/u"]
// 'rémi-123' => true
// 'garbage !$' => false
```

### `time`

Check that the value is a valid time format "HH:MM" (24 hours)

* Parameter: none

### `trim`

Check that the value is a string (or a integer that will be cast to string) and trim it.

* Parameter: The character that will be stripped (optional). Default is PHP's [trim](http://www.php.net/trim) default.

Example:
```php
['trim']
['trim' => " \t\n\r\0\x0B"]
```

### `url`

Check that a value is a valid URL (according to PHP's `filter_var`)

* Parameter: none

Example:
```php
['url']
['url' => true]
```

## Special rules

### `required`

The rule `required` will check that a value is present.

The following values are considered empty and will not pass the "required" check:
* `''` (empty string)
* `'       '` (a string only made of space)
* `null`
* `array()` (empty array)

The following values are considered not empty and will pass the "required" check:
* `0` (integer zero - considered as a valid integer value)
* `false` (boolean false - considered as a valid boolean value)

**Important** When the `required` rule is not present, it'll cause empty value to pass all validators by default. Validators such as `min_length` will have no effect, and [callbacks](#custom-rules) will not be called. You can change this behavior by setting `allow_empty => false` in the options.

### `each`

The rule `each` will cause the validation to treat the value as an array, and validate each element of the array individually.

This rule will **automatically cast the value to an array**. Therefore, when using `each` alone, you are guaranteed that the value at the end will be of type array, which is usually the desired behavior in a web application. However if you want to have a strict type validation (i.e. fail when the value is not an array, for example with an API), you must use the [`is_array`](#is_array) validator **before** `each`.

This rule will also not run any validator on empty arrays. If you want to reject an empty array, you must use the [`required`](#required) validator before `each`.

If you want to reject empty values *inside* the array, you must use the [`required`](#required) validator inside the `each` validator.

**Example 1**

HTML form:
```html
<p><input type="input" name="tags[]" value=""></p>
<p><input type="input" name="tags[]" value=""></p>
<p><input type="input" name="tags[]" value=""></p>
```

PHP:
```php
$form = new Form([
  'tags' => ['each' => ['required', 'trim', 'min_length' => 2, 'max_length' => 16]]
]);
$form->validate($_POST);
```

This will check that each tag in the `tags` array posted is not empty (required), and is between 2 and 16 characters long after trimming.

**Example 2: using `each` instead of `in`**

HTML form:
```html
<p><label><input type="checkbox" name="colors[]" value="red"> Red</label></p>
<p><label><input type="checkbox" name="colors[]" value="blue"> Blue</label></p>
<p><label><input type="checkbox" name="colors[]" value="green"> Green</label></p>
```

PHP:
```php
$form = new Form([
  'colors' => ['each' => ['in' => array('red','blue','green')]]
]);
$form->validate($_POST);
```

The above code will check that each colors in either "red", "blue" or "green".

### Sub-form

It's possible to pass another instance of `Form` as a rule - in this case it is called a "sub-form".

This is used when a element to be validated contains more elements to be validated, such as when passing a object. For example, let's say your input is (in JSON):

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
$form = new Form([
    'id' => ['required'],
    'address' => new Form(array(
        'street' => ['required']
        'postcode' => ['required']
        'city' => ['required']
    ))
));
```

### Custom rules

Any special validation need can be fulfilled with a custom rule. You can pick any name for your custom rule and pass a [callable](http://www.php.net/manual/en/language.types.callable.php), for example a closure.

The callback takes 2 parameters : the value, and the form object itself (in case you need to access it).

The callback must return `true` on success or `false` on failure.

Example:
```php
$identical_password_validator = function($confirmation, $form) {
  return $form->password == $confirmation;
};

$form = new Form([
  'password' => ['required', 'min_length' => 6],
  'password_confirm' => ['required', 'identical' => $identical_password_validator]
]);

$form->validate(array('password' => 'abcdef', 'password_confirm' => 'abcdef'); // true
$form->validate(array('password' => 'abcdef', 'password_confirm' => 'x')); // false with 'identical' validation error
```

**Important** Fields are processed in order, so a callback can only access values of the fields already processed. For example, the following code will NOT work:

```php
$form = new Form([
  // the callback will be called before password has been validated, so $form->password will not available!
  'password_confirm' => ['required', 'identical' => $identical_password_validator],
  'password' => ['required', 'min_length' => 6]
]);
```

The name of your custom rule will used in the errors array if the validation fails. For example in the previous example the value returned by `getErrors()` would look like:

```php
['password_confirm' => ['identical' => true]]
```