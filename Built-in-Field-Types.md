## Text

```php
[
    'id' => 'phone',
    'type' => 'text',
    'title' => 'Phone',
    'description' => 'Lorem ipsum dolor sit amet.', // optional
    'default' => '+55 11 99632-5152', // optional
    'placeholder' => '+55 99 99999-9999', // optional
    'input_type' => 'tel', // optional: input type attribute (default is "text")
    'class' => '', // optional: default is "regular-text"
]
```

![text field preview](https://user-images.githubusercontent.com/1798830/215268885-5a88551b-3f33-4c46-96a2-dc22ec40b396.png)

## Select

```php
[
	'id' => 'plan',
	'title' => 'Current Plan',
	'type' => 'select',
    // the select options are an array of keys and values
    // array keys are the "option value attribute"
    // array values are the "option visible text"
	'options' => [
		'plan-1' => 'Free',
		'plan-2' => 'Pro',
		'plan-3' => 'Business'
	],
	'default' => 'plan-2', // optional (default is the first option)
	'description' => 'Lorem ipsum dolor sit amet.', // optional
	'class' => '', // optional
]
```

![select field preview](https://user-images.githubusercontent.com/1798830/215269541-91078e3a-57b0-4035-9c2a-322b467e56ad.png)

