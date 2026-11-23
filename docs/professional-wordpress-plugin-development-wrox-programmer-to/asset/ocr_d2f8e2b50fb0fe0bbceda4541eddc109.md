```
```php
// date is valid
} else {
// date is invalid
}
?>
```
```

Regular expressions are an extremely powerful tool designed to match any structured pattern. You can find more about this subject at http://php.net/pcre.

# Email Strings

Emails are a type of pattern text string that is easy to validate or sanitize within WordPress, thanks to functions is_email() and sanitize_email():

```
```php
<?php
$email = 'wrox@example.com';
// Validate:
return is_email( $email );
// Sanitize:
return( sanitize_email( $email ) );
?>
```
```

Function is_email() returns either false or the email address if valid. Consider the following examples:

```
```php
<?php
var_dump( is_email( 'wrox@example' ) );
// bool(false)
var_dump( is_email( 'wrox@example.com' ) );
// string(11) "wrox@example.com"
?>
```
```

To use this function, you need to strictly compare an email and the result of is_email():

```
```php
<?php
if ( is_email( $email ) == $email ) {
// email seems valid
} else {
// email is invalid
}
?>
```
```

Be aware that in a LAN environment and some corporate networks, possibly functional email addresses such as admin@localhost or webmaster@server will not be considered valid. In such a case, you can simply check for the presence of the @ character, or maybe if possible test against a finite list of valid email addresses.