```
$response->send();
exit();
}
?>
```

Code snippet boj_deletecomment/plugin.php

First, notice the security measures and then the use of a new class: WP_Ajax_Response.

# Ajax Security: Nonces and Permissions

Similarly to what you have practiced in the Chapter 6, before executing any request here, you first verify the user's permission and intention.

The function check_ajax_referer() is similar to check_admin_referer() and takes up to three parameters:

+   1. $action — A string corresponding to the unique action used to compute the nonce string, here 'boj_idc-delete'. $comment_id.
+   2. $query_arg — The name of the parameter passed to the Ajax request and containing the nonce string. If this parameter is omitted, the function will look in $_REQUEST for _ajax_nonce or _wpnonce. In this case, you are looking for the nonce string in the parameter nonce.
+   3. $die — A Boolean with a default value of true telling WordPress to die with message –1, which can then be interpreted as a failure by the client-side JavaScript. In this plugin you handle the error checking yourself; therefore, the value of false passed.

# The WP_Ajax_Response Class

Notice how the function boj_idc_ajax_delete() uses an instance of this new class:

```
<?php
// New class instance
$response = new WP_Ajax_Response;

// Add data to the response
$response->add( array(
    'data' => 'success',
    'supplemental' => array(
        'cid' => $cid,
        'message' => 'this comment has been deleted'
    ),
) );

// Output the response
$response->send();
?>
```