```
<?php
)
// Find unused tags, return them in an array
function boj_utags_find_orphans() {
    global $wpdb;

    $sql = "SELECT terms.term_id, terms.name FROM {$wpdb->terms} terms
            INNER JOIN {$wpdb->term_taxonomy} taxo
            ON terms.term_id=taxo.term_id
            WHERE taxo.taxonomy = 'post_tag'
            AND taxo.count=0";

    return $wpdb->get_results( $sql );
}
?>
```

Code snippet plugin-unused-tags.php

Copy or download this plugin, activate it, and you can access a new page under the Posts menu that resembles Figure 6-3:

![](bbox=[0.1, 0.48, 0.72, 0.74])

FIGURE 6-3

Spot a few more good practices in this plugin:

+   1. Function `boj_utags_do_action()`, which checks for the presence of a `boj_action` parameter in the query string or the POST data, is hooked to action `admin_init`. This way, the plugin actually does something only when the user is in the admin area. When viewing the public part (the blog itself), no event is triggered. The gain here is negligible because the plugin is simple, but this technique applied to complex plugins does speed up execution.