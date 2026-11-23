
## What just happened?

When called by a click on the link, the function load_tweets() adds some feedback so that the user knows that something is happening in the background (“loading...”) and then sends a JSON request to Twitter, which if successful will be handled by the callback function that goes through each JSON item and adds its text element to the placeholder. These events happen on the same page without reloading the page, as shown in Figure 12-2.

![](img/faa0d738571cb7845db4182d73d9a51c_360_0.png)

> An important limitation of Ajax to understand is the Same Origin Policy: Due to browser security restrictions, most Ajax requests cannot successfully retrieve data from a different domain, subdomain, or even protocol. JSONP requests (as used here) are not subject to the same origin policy restrictions.

You have coded a page with a client script that can update a part of the HTML document (the empty <div> placeholder) with data asynchronously fetched: This is a typical Ajax example.

Review the entire page with both the HTML and the JavaScript:

![](img/faa0d738571cb7845db4182d73d9a51c_361_0.png)

```html
<html>
<head>
<title>Ajax Example</title>
<script src="http://code.jquery.com/jquery-1.4.2.js"></script>
</head>
<body>
<h1>Ajax example, reading JSON response</h1>
<p>View <a id="load" href="http://twitter.com/ozh">Ozh's latest tweets</a></p>
<div id="tweets"></div>

<script type="text/javascript">
// When the DOM is ready, add behavior to the link
$(document).ready(function(){
    $('#load').click(function(){
        load_tweets();
        // Skip default behavior (ie sending to the link href)
        return false;
    });
});

// Main function: load tweets in JSON
function load_tweets() {
    // Activity indicator
    $('#tweets').html('loading tweets...');

    // Ajax JSON request
    $.getJSON(
        'http://twitter.com/status/user_timeline/ozh.json?count=5&callback=?',
        // Callback function with JSON Response
        function (data) {
            // Put empty <ul> in the placeholder
            $('#tweets').html('<ul></ul>');
            // Read each object in the JSON response and add text to the <ul>
            $.each(data, function(i, tweet) {
                $('#tweets ul').append('<li>'+tweet.text+'</li>');
            });
        }
    );
}
</script>
</body>
</html>
```

## Ajax Best Practices

This simple page is also a neat example of a few JavaScript and Ajax good practices:

- Unobtrusive JavaScript — No inelegant onclick="doSomething( )" bits added to HTML elements; the behavior is added via JavaScript, and the content is separated from the function. First write content; then add functions.
- Accessible content — A direct consequence of unobtrusive JavaScript is that, on a browser with no JavaScript such as screen readers that sight-impaired people use, the page makes sense with a proper link to Twitter.
- Activity indicator — When the user clicks the View Tweets links, there is immediate feedback ("loading..."). This is important to let the user know that something is happening in the background.
- User feedback — When a part of the page updates successfully, it should be obvious to the user. (A counter example would be, for instance, a login box at the top of a page that would add content to the bottom of the page.) In more complex applications, it's also important to deal with errors and let the user know when something unexpectedly failed.

> Ajax popularized the usage of tiny animated images, called throbbers, to indicate background activity. Sites such as http://ajaxload.info/ enable you to create your own images that match your design.

## ADDING JAVASCRIPT IN WORDPRESS

Back to your favorite topic: WordPress! You now learn how to use JavaScript in WordPress: first the important techniques, and then full-fledged plugins illustrating them.

The main skill to master is how to add JavaScript into pages that WordPress generates. As trivial as it may sound at first, it can quickly become a source of conflicts between plugins or with the core if incorrectly done.

## A Proper Way to Include Scripts

The main function you use to insert JavaScript into a WordPress page is wp_enqueue_script(), which as it name suggests adds a script to a queue of required scripts.

## Introducing wp_enqueue_script()

The goal of wp_enqueue_script() is to register a script and tell WordPress to properly inject it in the page. The function syntax and its five arguments follow:

```php
<?php
// Add a script to the insert queue
wp_enqueue_script( $handle, $src, $dependencies, $ver, $in_footer );
?>
```

- $handle — The only mandatory argument of the function, this represents the name of the script in the form of a lowercase string. The name of the script is either provided by WordPress or is a custom name registered by your plugin. In such a case, you should of course make it unique.
- $src — If provided, this is the URL of the script. WordPress needs this parameter only if it does not know this script yet. If the script is already known, this parameter will be simply ignored.
- $dependencies — An optional array of handles the script you want to add depends on and as such that must be loaded before. This parameter is needed only if WordPress does not know about this script.
- $ver — An optional version number, in the liberal form of a string such as 1.0 or 3.0.1-RC1. This makes sure the browser fetches the correct version of a string, regardless of its caching settings.
- $in_footer — An optional Boolean you set to `true` if instead of having your script injected into the `<head>` of the document, you want it placed at the bottom of the page near the closing `</body>` tag.

Using WordPress' queue system to add scripts has four virtues:

- 1. No matter how many plugins require the same script, it will be added only once into the page.
- 2. You can precisely select on what page you want to add your script. You learn how to do this a little bit later.
- 3. Specifying dependencies as described next, you can expressly set the order in which several scripts will be included in the page, no matter the sequence of `wp_enqueue_script()` function calls.
- 4. Scripts are added in compliance to the `FORCE_SSL_ADMIN` constant value. (That is, if the user uses WordPress over https in the admin area, scripts will be added over https, too.)

Typically, you will use `wp_enqueue_script()` hooked to an early action that occurs before any content is sent to the browser, such as `init` or `template_redirect`, and the function call will output a proper `<script>` tag in the resulting HTML document, as in the following snippet:

```php
<?php
add_action( 'init', 'boj_js_add_script' );

function boj_js_add_script() {
    wp_enqueue_script( $handle, $src, $dependencies, $ver, $in_footer );
}
?>
```

You will use the various parameters of `wp_enqueue_script()` depending on the scenario, as you will now read in concrete examples of different usages.

## Adding a Core Script

You can easily use `wp_enqueue_script()` to add a core script to your PHP code, for instance the Prototype JavaScript library.

```php
<?php
// Example 1: Add prototype.js which is bundled with WordPress
function boj_ja_add_script1() {
    wp_enqueue_script( 'prototype' );
}
?>
```

In this first example, no script source is provided: WordPress ships with a version of the JavaScript framework PrototypeJS and thus knows where to find it.

This is equivalent to adding the following line to the document `<head>`:

```html
<script type="text/javascript"
src="http://example.com/wp-includes/js/prototype.js?ver=1.6.1"></script>
```

Notice the query string appended to the script URL: WordPress affixes the known version number to known scripts.

## Adding a Custom Script

To add a custom script to your code with `wp_enqueue_script()` you need to specify its source as well as its handle.

```php
<?php
// Example 2: Add a custom script
function boj_ja_add_script2() {
    wp_enqueue_script( 'boj1', 'http://example.com/script1.js' );
}
?>
```

In this example, you need to specify the full location of the script because it's not a core script.

This is equivalent to the following:

```html
<script type="text/javascript"
src="http://example.com/script1.js?ver=3.1"></script>
```

Notice again the version number in the script URL. Because the version number is omitted in the `wp_enqueue_script()` call, WordPress appends its own version number to it.

## Adding a Custom Script with Dependencies

Now you will look at how you can clarify that your script has dependencies on other scripts.

```php
<?php
// Example 3: Add a custom script that relies on jQuery components
function boj_ja_add_script3() {
    wp_enqueue_script(
        'boj2',
```
