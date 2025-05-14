# How to create a custom field type

Let's create a custom `color` field.

## Option #1: using functions and hooks

```php
add_action( 'init', 'yourprefix_create_settings' );

function yourprefix_create_settings () {
    $page = new WP_Options_Page();

    // give your page a ID
    $page->id = 'my_settings';

    // set the menu name
    $page->menu_title = 'My Settings';

    // register your options fields
    $page->fields = [
        // a simple text input field
        [
            'type' => 'color',
            'id' => 'theme_color',
            'title' => 'Theme Color',
        ]
    ];

    // register the page
    $page->init();

    // render the color fields
    $page->add_action( 'render_field_color', 'yourprefix_settings_render_field_color', 10, 2 );
}

function yourprefix_settings_render_field_color ( $field_options, $page ) {
    $name = $field_options['name'];
    $desc = $field_options['description'];
    $value = $this->get_field_value( $field_options );

    $atts = $field_options['attributes'] ?? [];
    $atts['type'] = 'color';
    $atts['id'] = $name;
    $atts['name'] = $name;
    $atts['value'] = $value;
    $atts['aria-describedby'] = $desc ? \esc_attr( $name ) . '-description' : false;
    ?>

    <input <?php echo self::parse_tag_atts( $atts ); ?> />

    <?php $this->do_action( 'after_field_input', $field_options, $this ); ?>

    <?php if ( $desc ) : ?>
    <p class="description" id="<?php echo esc_attr( $name ); ?>-description">
        <?php echo $desc ?>
    </p>
    <?php endif;
}
```

## Option #2: create a method in a child class

```php
class My_Settings extends WP_Options_Page {
    public function __construct () {
        add_action( 'init', [ $this, 'init' ] );
    }

    // overrides the `init` method to setup your page
    public function init () {
        // give your page a ID
        $this->id = 'my_settings';

        // set the menu name
        $this->menu_title = 'My Settings';

        // register the page
        parent::init();
    }

    // overrides the `get_fields` method to register your fields
    public function get_fields () {
        return [
            [
                'type' => 'color',
                'id' => 'theme_color',
                'title' => 'Theme Color',
            ]
        ];
    }

    public function render_field_color ( $field_options ) {
        $name = $field_options['name'];
        $desc = $field_options['description'];
        $value = $this->get_field_value( $field_options );

        $atts = $field_options['attributes'] ?? [];
        $atts['type'] = 'color';
        $atts['id'] = $name;
        $atts['name'] = $name;
        $atts['value'] = $value;
        $atts['aria-describedby'] = $desc ? \esc_attr( $name ) . '-description' : false;
        ?>

        <input <?php echo self::parse_tag_atts( $atts ); ?> />

        <?php $this->do_action( 'after_field_input', $field_options, $this ); ?>

        <?php if ( $desc ) : ?>
        <p class="description" id="<?php echo esc_attr( $name ); ?>-description">
            <?php echo $desc ?>
        </p>
        <?php endif;
    }
}

new My_Settings();
```

