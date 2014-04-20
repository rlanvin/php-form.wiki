Lightweight form validation library for PHP.

## Introduction

This library consists of a `Form` class and a `Validator` static class used internally. You configure the `Form` class with _rules_, give it _input values_ to validate and it'll return _validated values_ and possibly _errors_.

<pre>
   Input data       Rules
       |              |
       +----+  +------+
            |  |
            V  V
        +----------+
        |   Form   | ---> Errors
        +----------+
             |
             V
      Validated values
</pre>

The `Form` class can be used to validate anything, whether it's actual values posted by a user through a web form, or GET parameters, API input, etc. Think of it as a proxy between input values and your code.

Basic example:

```php
// create the form with rules
$form = new Form([
    'name' => ['required', 'trim', 'max_length' => 255],
    'email' => ['required', 'email']
]);

if ( $form->validates($_POST) ) {
    // $_POST data is valid
    save_to_db_or_something($form->getValues());
}
else {
   // $_POST data is not valid
   display_errors_or_something($form->getErrors();
   // $form->getValues() can be used to repopulate the form
}
```   

## Rules

When creating a `Form`, you need to define a set a _rules_ for each field you want validated. The validation process typically consist of making sure that a field value follows the rule that you defined. Rules can also alter the value during the validation process, for example to cast it to the right type, to sanitize it, etc.

For the list of all available rules, [check this page](Rules).

### Syntax

Rules are stored in an assoc array. The key is the rule name (also called _validator name_) and the value is the rule value (also called _validator parameter_).

Example, to specify that the length of the a field should be between 2 and 255, you would write the following rules array for this field:

```php
['min_length' => 2, 'max_length' => 255]
```

#### Short syntax

If the rule doesn't take any parameter, it's possible to omit it. Example:

```php
['required', 'trim']
// is the same as to:
['required' => true, 'trim' => true]
```

### Getting and setting rules

Rules can be set in the constructor, or using `setRules()` or `addRules()` methods. Rules can be retrieved with `getRules()`. You can pass a field name to `setRules()` and `getRules()` to set or get rules for a particular field instead of the whole object.

```php
// setting rules in constructor
$form = new Form([
    'name' => ['required', 'trim', 'max_length' => 255],
    'email' => ['required', 'email']
]);

// setRules will replace any existing rules
$form->setRules([
    'name' => ['max_length' => 255]
]);
var_dump($form->getRules()); // ouputs array('name' => array('max_length' => 255))

// setRules can also be called for a specific field
$form->setRules('name', ['required']);
var_dump($form->getRules()); // ouputs array('name' => array('required' => true))

// addRules will add the rules to the existing ones instead of replacing them
$form->addRules(['name' => ['max_length' => 255]]);
var_dump($form->getRules()); // ouputs array('name' => array('required' => true, 'max_length' => 255))
var_dump($form->getRules('name')); // ouputs array('required' => true, 'max_length' => 255))
```