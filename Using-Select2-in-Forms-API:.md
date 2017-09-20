For attaching Select2 plugin with custom properties to form element
you must define '#select2' key as array for form element

```php

  'products_categories' => array(
    '#title' => t('Element title'),
    '#type'     => 'select',
    '#options' => array(),
    '#empty_option' => t('Select element'),
    '#multiple'     => 1,
    '#select2' => array(),
  );
```
You can define all (except value as function) properties of Select2 plugin
(look at http://ivaynberg.github.io/select2/#documentation), in "#select2" array
of element: array key - property name, value - property value.
```php
  'products_categories' => array(
    '#title' => t('Element title'),
    '#type'     => 'select',
    '#options' => array(),
    '#empty_option' => t('Select element'),
    '#multiple'     => 1,
    '#select2' => array(
      'width' => 300,
      'allowClear' => true,
      'minimumInputLength' => 1,
      ...
    ),
  );
```
For some fields (if field type supported by module) you can define Select2 properties on field settings page.



