any) you need to set, and do so at the start of your PHP code, before switching out of PHP mode
and into HTML output mode.

The setcookie function does a bit of work under the hood for you, such as automatically URL-
encoding and decoding the cookies’ values as they are sent and received. Recall that all data sent be-
tween a client and server is sent in an encoded form where some characters are replaced by longer
escape sequences, such as %26 for an & ampersand. This is generally a good thing. There is also a
setrawcookie function for the rare cases when you do not want automatic URL-encoding and de-
coding. In all of our examples, however, we do the encoding, and we rarely find ourselves using
setrawcookie in our code; so we won’t discuss setrawcookie further here.

Once you set a cookie and send back the page to the user, that cookie will (most likely) be re-
turned to your server by the client on future page requests. To examine the value of the cookie, rather
than a getcookie function to match setcookie, PHP uses a superglobal associative array named
$_COOKIE to hold all current cookies. As with $_GET and $_POST, the keys of this array are cookie
names as strings. Example 14.2 demonstrates the general syntax for retrieving values from this array.

# Example 14.2 Syntax template for accessing cookies in $_COOKIES array

For example, if we had set the three cookies in the previous example, we could use them as part
of our page output. You want to be careful not to assume that any particular cookie value exists in
the global array, because this might be the user’s first visit to the page (and therefore the cookie hasn’t
been sent back yet), or their browser might have disabled cookies. Remember that calling setcookie
doesn’t cause anything to appear in $_COOKIE for the current page you’re preparing to generate; but
the next time the user requests that same page or another page on your site, you’ll get the cookies.
You can check for the presence or absence of a particular cookie using the isset function, just as
you have done with $_GET and $_POST. Example 14.3 demonstrates using the cookies from Example
14.1 along with the page that appears when the user returns to the site within a week of the first visit.

```
<?php
if (isset($_COOKIE["heroname"]) && isset($_COOKIE["quest"])) {
?>
<p>Welcome back to this great site, <?= $_COOKIE["heroname"] ?>!
We wish you luck on your quest: "<?= $_COOKIE["quest"] ?>"!</p>
<?php
} else {
?>
<p>Welcome, new user! Welcome to our site.
What is your name? ...</p>
<?php } ?>
```

Welcome back to this great site, Lancelot! We wish you luck on your quest: "To seek the Holy Grail!"

# Example 14.3 Examining and using cookies in PHP

Note that while it is legal to assign new values directly into $_COOKIE, doing so basically has no
effect; it will not actually change what cookies are sent back to the client. If you want to add, modify,
or delete an existing cookie, you must do so through setcookie.

A persistent cookie is useful if you want the data to remain even potentially after the browser has
closed. For example, suppose your online store wants to offer occasional $10-off coupons to ran-
domly selected visitors. But you want the coupon to be time-sensitive and expire after an hour to en