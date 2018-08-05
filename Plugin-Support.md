This page is designed to list fixes and adjustments for third-party plugins.

Conflicts should be relatively rare.  However, the most common conflict will be with the templating system.  This is simply due to a [years-old bug](https://core.trac.wordpress.org/ticket/13239) that has not been fixed in WordPress.

## WooCommerce template path

Custom theme templates are expected to be in the `woocommerce` folder.  If you want those in your `resources/views` folder, you'll need to filter the `woocommerce_template_path` filter hook.  This is quite easy to do when used in conjunction with the `Hybrid\Template\path()` function.

```php
add_filter( 'woocommerce_template_path', function( $path ) {

    return \Hybrid\Template\path( $path );
} );
```

That should put WC templates under `resources/views/woocommerce` in your theme.
