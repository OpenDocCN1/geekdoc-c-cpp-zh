Because the main function `boj_ti_get_infos()` returns an array with the follower count and last tweet, for more convenience you've added two simple shortcut functions to easily access one data set, `boj_ti_followers()` and `boj_ti_last_tweet()`.

To use your plugin, you would traditionally use the following snippet:

```
<?php
if ( function_exists( 'boj_ti_followers' ) )
    boj_ti_followers()
?>
```

This way, if for some reason your plugin is deactivated, you won't break your blog by calling an undefined function.

But have a closer look at the end of the plugin. You have defined two custom actions. This good practice now enables you to simply use this one-liner:

```
<?php
do_action( 'boj_ti_followers' );
?>
```

Using this method is simpler for end users (less code to add) and safer. (If the plugin is deactivated, the action simply does not exist and nothing is triggered.)

# PRACTICE: SENDING DATA TO A REMOTE API

You can now practice with `POST` requests.

Code a simple plugin that can automatically back up your blog posts to Tumblr, a popular free blogging platform located at http://www.tumblr.com/ and with a simple API, documented at http://www.tumblr.com/docs/api/.

# Formatting Parameters for POST Requests

First, you need to create an account there and write down the email used for login and your password.

Sending `POST` requests is like submitting a form in a web browser; the information you would write into form fields are instead collected in an array that is sent as the body of the request.

When you publish a new post, your plugin can get its title and content into `$post_title` and `$post_content`. You can now send a `POST` request to the Tumblr write API:

```
<?php
// URL of the Tumblr API
$api = 'http://www.tumblr.com/api/write';

// Data for the POST request
$data = array(
```