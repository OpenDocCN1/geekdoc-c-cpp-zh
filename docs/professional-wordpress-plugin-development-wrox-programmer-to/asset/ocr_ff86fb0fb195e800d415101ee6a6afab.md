![](bbox=[0.09, 0.1, 0.69, 0.44])

FIGURE 7-2

# # Improving Feedback on Validation Errors

The validation function you've previously defined could be slightly improved by letting the users know they have entered an unexpected value and that it has been modified so that they can pay attention to it and maybe amend their input.

The relatively unknown function add_settings_error() of the Settings API can handle this case. Here's how it is used:

```
<code>
add_settings_error(
    'boj_myplugin_text_string',
    'boj_myplugin_text_error',
    'Incorrect value entered!',
    'error'
);
?>
</code>
```

This function call registers an error message that displays to the user. The first parameter is the title of the setting to which this error applies. The second parameter is an HTML ID tag. Then comes the error message itself, which WordPress encloses in appropriate <div> and <p> tags. The last parameter is the HTML class and can be either 'error' or 'update'.

You can improve the validating function with a user notice if applicable:

```
<code>
function boj_myplugin_validate_options( $input ) {
    $valid['text_string'] = preg_replace(
</code>
```