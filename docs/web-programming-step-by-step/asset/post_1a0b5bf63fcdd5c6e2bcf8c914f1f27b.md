
Encourage the user to make an impulse purchase quickly. You could do so by setting a persistent cookie with a 1-hour expiration in the client’s browser when that client has been selected. Example 14.4 shows a simple example of this. (Note that this example isn’t really robust; a sneaky user could just repeatedly reload the page thousands of times until they got a coupon. But the general idea is there.)

```
# randomly give roughly every 1000th visitor a coupon
if (rand(1, 1000) == 1000) {
    $one_hour_from_now = time() + 60 * 60;    # expire 1 hour from now
    setcookie("couponnumber", "389752", $one_hour_from_now);
    setcookie("couponvalue", "10.00", $one_hour_from_now);
    ...
}
```

### Example 14.4 Setting persistent cookies

| Function | Description |
|---|---|
| date("format string", timestamp) | returns a string representing the given date/time stamp in the given format (see php.net/date for more information about format string syntax) |
| strtotime(string) | tries to convert a formatted date string into a timestamp (seconds since 1/1/1970) and return it |
| time() | return number of seconds since 1/1/1970 as an integer |

We haven’t talked much about processing dates in PHP, but you may find yourself wanting to do so now that we’re calculating times and dates for expiration of cookies. A full discussion of dates and times in PHP is outside the scope of this chapter, but the most important function to look up is PHP’s date function, which accepts two parameters: a string representing the way to format the date, and an integer for the timestamp to format (a number of seconds since 1/1/1970).

Example 14.5 is a short demonstration of formatting and displaying a date using the date function. The most unusual part of the code is the date format string, "l g:i A". This is a terse way of indicating that we want to display the day of the week (Sunday in this case) followed by the hour, colon, minute, and AM/PM indicator. There are too many formatting codes and options to list them all here, but you can figure out how to include or exclude particular parts of the date by looking up the documentation for the date function on php.net, which contains a large table listing all of the possible options. The full link to type into your browser is php.net/date.

```
<?php
$one_hour_from_now = time() + 60 * 60;
$datestr = date("l g:i A", $one_hour_from_now);
?>
<p>Congratulations, lucky winner!</p>
You have been randomly selected to receive a $10-off coupon!
Your coupon expires in one hour: <?= $datestr ?>.</p>
```

Congratulations, lucky winner! You have been randomly selected to receive a $10-off coupon! Your coupon expires in one hour: Sunday 6:22 PM.

### Example 14.5 Displaying a date (when run on Sunday at 5:14 PM)

## 14.2.2 Cookies in JavaScript

Though the creation and manipulation of cookies is typically done by a web server, it is also possible to create cookies in JavaScript code running in the browser. Generally this is done when the cookie's purpose is to remember something about the page state that is useful only to the client, such as whether a given checkbox is checked or what value has been typed into a particular text field.

To interact with cookies in JavaScript code, use the global DOM object document.cookie. This is a very unusual object that does not behave in ways that are consistent with other JavaScript objects. In some ways, this object acts as though it were a string. You can set a particular cookie by assigning a new string value into document.cookie in a "name=value" format. Example 14.6 shows the syntax

```
```
// set a cookie (with or without expiration date)
document.cookie = "name=value";
document.cookie = "name=value; expires=date";

// delete a cookie
document.cookie = "name=value; expires=Thu, 01-Jan-1970 00:00:01 GMT";
```

### Example 14.6 Syntax template for setting and deleting cookies in JavaScript

But when we assign values into document.cookie, what happens is not really a variable assignment in the usual sense. We think of assignment statements as replacing old values; in this case, assigning a cookie is more like adding a cookie to a collection. It does not replace or remove any other cookies when we make such an assignment. For example, if you make the three assignments shown in Example 14.7, it will actually set three different cookies. If you then examine the contents of document.cookie, it will show all of the previously set cookies, separated by semicolons.

```
document.cookie = "firstname=Barney";
document.cookie = "lastname=Rubble";
document.cookie = "city=Bedrock";
alert(document.cookie) // "firstname=Barney; lastname=Rubble; city=Bedrock"
```

### Example 14.7 Setting three JavaScript cookies

The bottom line is that document.cookie is a weird hack in the DOM that doesn't behave in normal ways. You might think that if you set document.cookie to null or an empty string "" that it would remove the cookies from the current page. It doesn't; such code has no effect. To remove a particular cookie, you must re-assign that cookie's name=value pairing with an expiration date that is in the past, as shown at the end of Example 14.6.

Unfortunately, if you want to retrieve the value of a cookie you set previously, there is no easy way to do it. You must grab the string contents of document.cookie and then break them apart by semicolons and equals signs to look at each individual cookie. (Who designed this, anyway?) Example 14.8 demonstrates a function to break apart the cookies set in the previous example and store their values into an associative array, with the keys being cookie names and the values being cookie values.

```
```
// Returns all of the current page's cookies as an associative array.
function getAllCookies() {
  // e.g. document.cookie = "firstname=Barney; lastname=Rubble; city=Bedrock"
  var pairs = document.cookie.split("; "); // ["firstname=Barney", ...]
  var cookies = [];
  for (var i = 0; i < pairs.length; i++) {
    var pair = pairs[i].split("="); // e.g. ["firstname", "Barney"]
    cookies[pair[0]] = pair[1]; // cookies["firstname"] = "Barney";
  }
  return cookies;
}
...
var cookies = getAllCookies();
alert(cookies["lastname"]); // Rubble
alert(cookies["city"]); // Bedrock
```

### Example 14.8 Retrieving and examining cookie values

## 14.2.3 A JavaScript Cookie Library

The authors of this textbook find it unnecessarily clunky to manage cookies in JavaScript. Some JavaScript libraries provide functionality to make cookie management easier. We have written our own small library, Cookie.js, that provides simple functions for cookie manipulation. You can find this library on the Supplements page of our textbook's web site, webstepbook.com. Table 14.3 lists the functions found in this library.

| Function | Description |
| :--- | :--- |
| Cookie.clear(); | removes all cookies on the current page |
| Cookie.exists("name") | returns true if the current page has the given cookie |
| Cookie.get("name") | returns the value of the given cookie; null if missing |
| Cookie.remember(element); Cookie.remember(element, "name"); | Remembers the state of the given form control DOM element (e.g., if it is checked, what text is typed into it); can pass an optional cookie name for remembering this info, or one will be auto-created |
| Cookie.remove("name"); | deletes the given cookie from the current page |
| Cookie.set("name", "value"); Cookie.set("name", "value", expire); | sets the given cookie to the given value; you can pass an optional integer for the number of days till the cookie should expire (default = session cookie) |
| Cookie.toArray() | returns all cookies in page as an associative array |
| Cookie.toArrayNames() | returns all cookie names in page as an array |

### Table 14.3 Author-provided Cookie.js library functions

The code in Example 14.9 is similar to code in previous examples but uses the Cookie.js library. We feel that this code is easier to read and write than standard JavaScript cookie manipulation.
