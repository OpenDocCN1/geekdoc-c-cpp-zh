tacker to guess, which is very important if these tokens are being used to prevent CSRF attacks. Notice that the code also stores the token's value into the $_SESSION global array to be checked later.

Example 15.37 shows the initial code for the transfer.php destination page. If the user is initiating the transfer properly by going through pre-transfer.php, then the form will include the hidden query parameter named token containing the token's value; and the user's session data will also contain the token value. We can compare these to make sure the form submission is genuine. By contrast, a bank transfer request initiated by a CSRF attack won't have gone directly through pre-transfer.php, therefore it will not have any means of creating or guessing such a token.

```
<?php
$token = md5(uniqid(rand(), TRUE)); # generate unique ID token for this user
$_SESSION["token"] = $token;
?>
<form action="transfer.php" method="post">
...
<input type="hidden" name="token" value="<?= $token ?>" />
...
<input type="submit" value="Make Transfer" />
</form>
```

# Example 15.36 PHP code for pre-transfer.php with unique ID token

```
<?php
if (!isset($_POST["token"]) || !isset($_SESSION["token"]) ||
    $_POST["token"] != $_SESSION["token"]) {
    # form POST does not contain proper ID token; invalid request
    # (your actual error message would likely be more verbose than this)
    print "Error: Your session is invalid. Transfer not performed.";
    die();
} else {
    unset($_SESSION["token"]); # throw away temporary token
    # process form; make transfer ...
}
?>
```

# Example 15.37 PHP code for transfer.php to check ID token

It is tricky and cumbersome to embed unique tokens in every sensitive web form in this way. For this reason, many advanced web development frameworks offer features to help automatically embed such tokens into your site's forms, making protection against CSRF much easier to implement.

Table 15.10 summarizes the two new PHP functions we used in this section to generate our pseudo-random mostly-unique token ID strings.

| PHP Function | Description |
|---|---|
| md5(text) | Computes and returns a cryptographic 128-bit "hash" of the given string using the MD5 algorithm |
| uniqid(prefix, moreUnique) | Returns a semi-unique ID string that begins with the given prefix and is based on the current time, such as "4b3403665fea6". If moreUnique is TRUE, works to make IDs more unique |

# Table 15.10 PHP functions for generating unique IDs and MD5 hashes