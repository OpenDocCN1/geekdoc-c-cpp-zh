Function `sanitize_email()` either returns an empty string or a sanitized email address, depending on how malformed the input was. Consider the following sample outputs:

```
<?php
var_dump( sanitize_email( 'oz@ozh' ) );
// string(0) ""

var_dump( sanitize_email( 'ozh@ozh.org' ) );
// string(0) ""

var_dump( sanitize_email( ' (ozh)@(ozh).org' ) );
// string(11) "ozh@ozh.org"

var_dump( sanitize_email( 'ozh@ozh.org' ) );
// string(11) "ozh@ozh.org"
?>
```

In any case, you should compare the sanitized emails with the original input, and if different ask the users to confirm their address.

Note that these functions do not check whether the email is actually an existing address, but only whether the pattern looks correct: one or more allowed characters, an at sign @, more characters, a dot, and again a few characters for the top-level domain. A blatantly fake email address such as kk@kk.kk will pass the test.

> The only way to test the existence of an email address is to send a mail to that address and ask the recipients to confirm they have received it by completing an action (usually clicking on a link that contains a unique identifier).

# HTML (or XML)

HTML in this section can either be a full HTML fragment (a comment on a blog post, for instance), or single nodes, that is, an HTML element with text and attributes.

# HTML Fragments

HTML fragments can be sanitized at input with WordPress function `force_balance_tags()`, although this cannot be considered as an HTML validator but more a helper function to achieve validity. This function finds incorrectly nested or missing closing tags and fixes the markup:

```
<?php
// 1. Fixing missing closing tags:

$html = '<p>Please close my <strong>tags!';
var_dump( force_balance_tags( $html ) );
```