Take a closer look at how you used `add_action()` from the preceding code.

```
<?php
add_action( 'wp_footer', 'boj_example_footer_message', 100 );
?>
```

The first parameter is the name of the hook (`wp_footer`). The second parameter is a callback to your custom function (`boj_example_footer_message`). The third parameter is the priority (100). Your function will likely be executed much later than other functions hooked to `wp_footer` because of its priority of 100. If this number were changed to 1, it would be called earlier.

> It should be noted that hooks might be fired more than once in the WordPress flow for various reasons. Any actions added to these hooks will execute each time the hook is fired.

# Action Hook Functions

You've now learned how the two most basic action hook functions work: `do_action()` and `add_action()`. WordPress also has other functions for working with action hooks that can be useful in your plugins.

# do_action_ref_array

The `do_action_ref_array()` function works the same way as `do_action()` works, with a difference in how the arguments are passed. Rather than passing multiple, optional values as additional parameters, it passes an array of arguments. The array of arguments is also a required parameter. The purpose of the function is to pass an object by reference to actions added to a specific hook. This means the action can change the object itself without returning it.

```
<?php
do_action_ref_array( $tag, $args );
?>
```

+   - $tag — The name of the action hook.
+   - $args — An array of arguments passed to actions registered for the hook. Generally, this would be an object that actions can change.

Now take a look at a specific instance of how WordPress calls `do_action_ref_array()`. The following code shows the `pre_get_posts` action hook. WordPress executes this hook before loading posts from the database, enabling plugins to change how posts are queried.

```
<?php
do_action_ref_array( 'pre_get_posts', array( &$this ) );
?>
```