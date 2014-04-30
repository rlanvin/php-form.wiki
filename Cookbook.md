Recipes for different validation scenario with the Form class.

### A field is required depending on the value of another field

For example, the field "State" is required only if "Country" is "US".

```php
$form = new Form([
  'country_code' => ['required', 'in' => $country_codes],
  'state' => ['required' => function($form) { return $form->country_code == 'US'; }]
]);
```