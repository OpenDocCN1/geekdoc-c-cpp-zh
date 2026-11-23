# Good Practice: Identifying Potentially Tainted Data

Imagine you are coding a plugin with an interface asking users to enter their age and to pick a color between red, green, or blue.

Consider the following code fragment:

```
<?php
$clean = array();
// Age: positive integer only
$clean['age'] = absint( $_POST['age'] );
// Color: red, green or blue only
switch( $_POST['color'] ) {
    case 'red':
    case 'green':
    case 'blue':
        $clean['color'] = $_POST['color'];
        break;
}
?>
```

Notice how this validating snippet makes use of an array named $clean. This illustrates a good practice that can help developers identify whether data is potentially unsanitary or can be considered safe. Because you cannot be sure of what the submitted array $_POST contains, don't validate it. Instead, select the expected part of it.

This snippet also introduces a WordPress function that is a convenient wrapper for PHP functions intval() and abs(), used to return a positive integer.

> You should never validate data and leave it in $_POST, $_GET or $_REQUEST because it is important for developers to always be suspicious of data within these superglobal arrays.

Initializing variables, such as $clean at the beginning of the snippet here, is another good practice because you make sure the result of your validating procedure contains only what you expect.

Using PHP's error_reporting and setting WordPress constant WP_DEBUG to true can help to enforce the initialization of variables because a reference to an undefined variable generates a notice on the screen. For more details about debugging, see Chapter 16.

The previous snippet validated only data: User input is accepted if it is valid and ignored otherwise. It does not sanitize, or “fix,” the input: If incorrect data is submitted (such as a user entering a string instead of their age), the resulting array $clean simply ignores the item.