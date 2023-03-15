# Input fields

## Text

```php
[
    'id' => 'phone',
    'type' => 'text',
    'title' => 'Phone',

    // optional
    'default' => '+55 11 99632-5152', 
	'attributes' => [
		'placeholder' => '+55 99 99999-9999',
    	'type' => 'tel',
	],
	'description' => 'Lorem ipsum dolor sit amet.', // optional
]
```

![text preview](https://user-images.githubusercontent.com/1798830/215268885-5a88551b-3f33-4c46-96a2-dc22ec40b396.png)

## Select

```php
[
	'id' => 'plan',
	'title' => 'Current Plan',
	'type' => 'select',
    // the select options are an array of keys and values
	'options' => [
		'plan-1' => 'Free',
		'plan-2' => 'Pro',
		'plan-3' => 'Business'
	],

    // optional
	'default' => 'plan-2',
    'attributes' => [
        'class' => ''
    ],
	'description' => 'Lorem ipsum dolor sit amet.',
]
```

![select preview](https://user-images.githubusercontent.com/1798830/215269541-91078e3a-57b0-4035-9c2a-322b467e56ad.png)

## Checkbox

**Note**: this field renders only one checkbox. For multiple checkbox use the `checkboxes` field (see below).

```php
[
	'id' => 'send_email',
	'title' => 'Send emails',
	'type' => 'checkbox',

    // optional
    'label' => 'Yes', // default is "Enable"
	'default' => true, // default is false (unchecked)
	'description' => 'Lorem ipsum dolor sit amet.'
]
```

![checkbox preview](https://user-images.githubusercontent.com/1798830/215271500-323f0d36-2682-4032-a33a-fdac2c88d331.png)

## Checkboxes

```php
[
	'id' => 'favorite_fruits',
	'title' => 'Favorite fruits',
	'type' => 'checkboxes',
    // the checkbox group is an array of keys and values
	'options' => [
		'banana' => 'Banana',
		'apple' => 'Apple',
		'orange' => 'Orange'
	],

    // optional
	'default' => [ 'banana', 'apple' ],
	'description' => 'Lorem ipsum dolor sit amet.'
]
```
![checkboxes preview](https://user-images.githubusercontent.com/1798830/215271372-4a89d5af-6fba-4395-959d-5384bd1ebafb.png)

## Radio

```php
[
	'id' => 'favorite_color',
	'title' => 'Favorite color',
	'type' => 'radio',
    // the radio group is an array of keys and values
	'options' => [
		'red' => 'Red',
		'blue' => 'Blue',
		'cyan' => 'Cyan'
	],
	'default' => 'blue', // optional
	'description' => 'Lorem ipsum dolor sit amet.' // optional
],
```

![radio preview](https://user-images.githubusercontent.com/1798830/215271723-c45ded44-519e-4ac4-83f2-828bd9644b66.png)

## Textarea

```php
[
	'id' => 'content',
	'title' => 'Content',
	'type' => 'textarea',
	
    // optional
	'attributes' => [
        'rows' => 5
    ],
    'description' => 'Lorem ipsum dolor sit amet.',
```

![textarea preview](https://user-images.githubusercontent.com/1798830/215271829-b8718706-618f-4ce6-aff0-89e5b9aca0c5.png)

# Visual fields

## Title

This field generates a `<h1>` title with a optional description. 

By default, every page will have a title inserted at the top.

```php
[
	'type' => 'title',
	'title' => 'Hello World',

    // optional
    'tag' => 'h3', // default is "h2"
	'description' => 'Lorem ipsum dolor sit amet.',
]
```

![Title preview](https://user-images.githubusercontent.com/1798830/215562772-ca0153e5-0f1e-4231-9fc4-6addc6cbf249.png)

## Submit

This field generates submit button. 

By default, every page will have a submit button inserted at the bottom.

```php
[
	'type' => 'submit',

    // optional
	'title' => 'Click to Save', // default is "Save Changes"
]
```

![Submit preview](https://user-images.githubusercontent.com/1798830/215564955-5a6139c4-d473-4a1a-8504-37f8eb76fc67.png)

