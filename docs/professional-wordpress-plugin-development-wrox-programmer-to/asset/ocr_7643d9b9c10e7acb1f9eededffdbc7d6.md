```
jQuery.post('http://example.com/wp-admin/admin-ajax.php', data, function(resp) {
/*
1. process response object 'resp',
2. update part of page
*/
});
```

All Ajax requests are sent to admin-ajax.php, located in the wp-admin directory. Despite its name and location, this file can indeed handle and process Ajax requests sent both from the admin area and the public side of the site, from both logged in known users and anonymous users.

> Head to http://api.jquery.com/category/ajax/ to learn more about the syntax of Ajax requests in jQuery.

# Server-Side: Receive Ajax Request; Send Response

In the client-side part, the JavaScript posts data to admin-ajax.php, including a parameter named 'action' with a value of 'bob_myplugin_do_ajax_request'. You guessed it already: This value must be unique, and prefixing it as usual is a good practice.

The 'action' parameter is how you connect a function defined in WordPress and an Ajax request, using the two wp_ajax_actions:

+   > wp_ajax_action hooks functions if the user is logged in.
+   > wp_ajax_nopriv_$action hooks functions if the user is not logged in and has no privilege.

For instance, in your plugin you would define the following action hook:

```
<?php
add_action( 'wp_ajax_bob_myplugin_do_ajax_request', 'bob_myplugin_process_ajax' );
?>
```

Now define the function that will process the request and return data:

```
<?php
// process Ajax data and send response
function bob_myplugin_process_ajax() {

// check authority and permissions: current_user_can()

// check intention: wp_verify_nonce()

// process data sent by the Ajax request

// echo data response that the Ajax function callback will process

die();
}
?>
```