```
```php
function boj_rrs_deactivate() {
    flush_rewrite_rules();
}

// Add the rewrite rule
add_action( 'init', 'boj_rrs_add_rules' );
function boj_rrs_add_rules() {
    add_rewrite_rule( 'stores?(/([^/]*))?',
        'index.php?pagename=stores&store_id=$matches[1]', 'top' );
}

// Add the store_id var so that WP recognizes it
add_filter( 'query_vars', 'boj_rrs_add_query_var' );
function boj_rrs_add_query_var( $vars ) {
    $vars[] = 'store_id';
    return $vars;
}
?>
```
```

Code snippet boj_rewrite_shops/plugin.php

That's it for the plugin part: Now http://example.com/stores/denver/ redirects to the Stores WordPress parent page with the additional internal parameter store_id. You can now create that page and do a simple theme modification.

# ## Creating the Shops Page that Can Generate Its Children

The additional internal parameter store_id is a query variable, which value can be read using the function get_query_var(), as following:

```
```php
<?php
// Get store id
$store = get_query_var( 'store_id' );
?>
```
```

You can now create a regular WordPress page using the Add New Page admin page, but there is a twist: This page uses a page template.

When WordPress displays a Page (as opposed to a Post), it looks for the template file page.php within the current theme directory. You can set individual pages to use a more specific template file stores.php, simply by creating a new file within the theme directory and starting it as follows:

```
```php
<?php
/*
Template Name: Store
*/
?>
```
```