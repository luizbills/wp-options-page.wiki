# Scripts & Styles

Use `$page->add_script` to add JavaScript and `$page->add_style` to add CSS in page.

## Option #1: using functions and hooks

```php
add_action( 'init', 'yourprefix_create_settings' );

function yourprefix_create_settings () {
    $page = new WP_Options_Page();

    // same arguments as https://developer.wordpress.org/reference/functions/wp_enqueue_script/
    $page->add_script( 'select2', 'https://cdn.jsdelivr.net/npm/select2@4.1.0-rc.0/dist/js/select2.min.js' )

    // same arguments as https://developer.wordpress.org/reference/functions/wp_enqueue_style/
    $page->add_style( 'select2', 'https://cdn.jsdelivr.net/npm/select2@4.1.0-rc.0/dist/css/select2.min.css' )
}
```

## Option #2: using your own class

```php
class My_Settings extends WP_Options_Page {
    public function __construct () {
        add_action( 'init', [ $this, 'init' ] );
    }

    public function init () {
        // register the page
        parent::init();

        // same arguments as https://developer.wordpress.org/reference/functions/wp_enqueue_script/
        $this->add_script( 'select2', 'https://cdn.jsdelivr.net/npm/select2@4.1.0-rc.0/dist/js/select2.min.js' )

        // same arguments as https://developer.wordpress.org/reference/functions/wp_enqueue_style/
        $this->add_style( 'select2', 'https://cdn.jsdelivr.net/npm/select2@4.1.0-rc.0/dist/css/select2.min.css' )
    }
}
```