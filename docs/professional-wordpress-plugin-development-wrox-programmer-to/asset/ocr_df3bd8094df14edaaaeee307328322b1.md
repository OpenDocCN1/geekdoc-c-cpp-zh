# Creating a New Permalink Structure and Integrating Non-WordPress Pages

In the previous plugin, you created a WordPress page to handle URLs rewritten to it. You can now create other rewrite rules using a different approach.

The client you're now working with already has a product listing script and wants you to integrate it in its new web site you created for them. You can make WordPress handle all requests to http://example.com/shop/something/ and use the existing listing script.

# Creating a rewrite Tag

In the Permalink Options settings page, you can define custom permalinks using tags such as %year% or %monthnum%. You can now define a new tag %product% and use it in the permalink structure of the site:

```
<?php
// Create new tag %product% and handle /shop/%product% URLs
add_action('init', 'boj_products_rewrite');
function boj_products_rewrite() {
    add_rewrite_tag( '%product%', '([^/]+)' );
    add_permastruct( 'product', 'shop/%product%' );
}
?>
```

The first function call, add_rewrite_tag(), defines the tag and what can match it. Here, the tag %product% matches one or more characters that are not a forward slash, using the regular expression ([^/]+). This function call also registers a new query variable with the same name product.

The tag defined, the function add_permastruct(), describes a new permalink structure, with two parameters: an arbitrary name for the structure and how URLs and tags should be formed.

Now look at the rewrite rules that have been added to the $wp_rewrite object and its rules property:

```
[shop/([^/]+)/feed/(feed|rdf|rss|rss2|atom)/?]
    >> index.php?product=$matches[1]&feed=$matches[2]
[shop/([^/]+)/(feed|rdf|rss|rss2|atom)/?]
    >> index.php?product=$matches[1]&feed=$matches[2]
[shop/([^/]+)/page/?([0-9]{1,})/?]
    >> index.php?product=$matches[1]&paged=$matches[2]
[shop/([^/]+)/?]
    >> index.php?product=$matches[1]
```

Example URLs matching these rewrite rules could be the following:

+   > http://example.com/shop/something/feed/rss2/
+   > http://example.com/shop/stuff/atom/
+   > http://example.com/shop/thing/page/3/
+   > http://example.com/shop/item/