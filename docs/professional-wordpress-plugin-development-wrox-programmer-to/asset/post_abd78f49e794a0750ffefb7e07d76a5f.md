
Because the main function `boj_ti_get_infos()` returns an array with the follower count and last tweet, for more convenience you've added two simple shortcut functions to easily access one data set, `boj_ti_followers()` and `boj_ti_last_tweet()`.

To use your plugin, you would traditionally use the following snippet:

```php
<?php
if ( function_exists( 'boj_ti_followers' ) )
    boj_ti_followers()
?>
```

This way, if for some reason your plugin is deactivated, you won't break your blog by calling an undefined function.

But have a closer look at the end of the plugin. You have defined two custom actions. This good practice now enables you to simply use this one-liner:

```php
<?php
do_action( 'boj_ti_followers' );
?>
```

Using this method is simpler for end users (less code to add) and safer. (If the plugin is deactivated, the action simply does not exist and nothing is triggered.)

## PRACTICE: SENDING DATA TO A REMOTE API

You can now practice with `POST` requests.

Code a simple plugin that can automatically back up your blog posts to Tumblr, a popular free blogging platform located at http://www.tumblr.com/ and with a simple API, documented at http://www.tumblr.com/docs/api/.

### Formatting Parameters for POST Requests

First, you need to create an account there and write down the email used for login and your password.

Sending `POST` requests is like submitting a form in a web browser; the information you would write into form fields are instead collected in an array that is sent as the body of the request.

When you publish a new post, your plugin can get its title and content into `$post_title` and `$post_content`. You can now send a `POST` request to the Tumblr write API:

```php
<?php
// URL of the Tumblr API
$api = 'http://www.tumblr.com/api/write';

// Data for the POST request
$data = array(
    'email' => 'email@example.com',
    'password' => '123456',
    'title' => '$regular',
    'type' => '$post_title',
    'body' => '$post_body'
);

// Do the POST
$response = wp_remote_post( $api,
array(
    'body' => $data,
    'timeout' => 20
)
);
?>
```

The data of the POST request is passed as the body item of the request parameter array, along with any other parameter as, for instance here, a longer timeout.

### Your Functional Plugin

Your complete plugin, named Simple Tumblr Backup and using boj_stb as a prefix, follows:

```php
<?php
/*
Plugin Name: Simple Tumblr Backup
Plugin URI: http://example.com/
Description: Backup posts to a Tumblr account as you publish them
Version: WROX 1.0
Author: WROX
Author URI: http://wrox.com/
*/

// Edit this:
define( 'BOJ_STB_TUMBLR_EMAIL', 'email@example.com' );
define( 'BOJ_STB_TUMBLR_PASS', '123456' );

// Actions when new post is published
add_action( 'draft_to_publish', 'boj_stb_newpost' );
add_action( 'pending_to_publish', 'boj_stb_newpost' );
add_action( 'future_to_publish', 'boj_stb_newpost' );

// Function called when new post. Expecting post object.
function boj_stb_newpost( $post ) {

// Get post information
$post_title = $post->post_title;
$post_content = $post->post_content;

// URL of the Tumblr API
$api = 'http://www.tumblr.com/api/write';

// Data for the POST request
$data = array(
    'email' => BOJ_STB_TUMBLR_EMAIL,
    'password' => BOJ_STB_TUMBLR_PASS,
    'type' => 'regular',
    'title' => $post_title,
    'body' => $post_content
);

// Do the POST request
$response = wp_remote_post( $api,
    array(
        'body' => $data,
        'timeout' => 20
    )
);
} // All done!
}
?>
```

The simple trick here is to hook your function that sends to Tumblr into each action triggered when a new post is published, which is one of these scenarios:

- Draft post that eventually publish (action: 'draft_to_publish')
- A post pending review and now published (action: 'pending_to_publish')
- A post previously written but set with a future date (action: 'future_to_publish')

After you activate your plugin, each post you publish on your WordPress blog is automatically backed up on your Tumblr account, as shown in Figure 9-2.

![](img/faa0d738571cb7845db4182d73d9a51c_282_0.png)

FIGURE 9-2

## PRACTICE: READING ARBITRARY CONTENT

You cannot always poll a remote API with near results presented in formatted JSON or XML. Sometimes, you need to fetch arbitrary content, such as a plain HTML page, and extract the information out of it.

In Chapter 7, the practical example for using the Transients API included a hypothetical function to fetch the current song title from an online radio. The code used follows:

```php
<?php
// Fetches from an online radio a song title currently on air
function boj_myplugin_fetch_song_title_from_radio() {
    // ... code to fetch data from the remote website
    return $title;
}
?>
```

Now it’s time you make this function less imaginary and code it to retrieve the song currently on air on, say, radio KNAC located at http://www.knac.com/.

This web site does not offer a convenient API, but after some poking you’ll find that its system generates a text file located at http://knac.com/text1.txt and formatted as follow:

```
text1<=b>NOW PLAYING</b>: EL DORADO<br><b>By:</b> IRON MAIDEN
<current_song> EL DORADO
<current_artist> IRON MAIDEN
<current_album> THE FINAL FRONTIER
<last_5_songs_played> 10:32:37 - SLAYER, WAR ENSEMBLE<br> (... snip ...)
```

There is a slight resemblance to XML but it’s not, and you’ll be on your own to parse this file. You use regular expressions to extract the requested information from this text.

The working function will now be the following:

![](img/faa0d738571cb7845db4182d73d9a51c_283_0.png)

```php
<?php
function boj_myplugin_fetch_song_title_from_radio() {
    $url = 'http://knac.com/text1.txt';
    $text = wp_remote_retrieve_body( wp_remote_get( $url ) );
    preg_match( '/<current_song>(.*)\</', $text, $matches );
    $song = trim( $matches[1] );
    preg_match( '/<current_artist>(.*)\</', $text, $matches );
    $artist = trim( $matches[1] );

    return "$song by $artist";
}
?>
```

*Code snippet plugin_boj_current_title.php*

The regular expression used here to capture the song title, for instance, is '/\<current\_song>(.*)<\/current\_song>/' , which translates to: string <current\_song> followed by any character (the dot) repeated zero or more times (the *) until the end of the line.

Regular expressions are a key skill when it comes to parsing arbitrary content. If you are not familiar with them, they are introduced in Chapter 6, and then you can learn more at http://php.net/pcre.

## MAKE YOUR OWN PLUGIN REPOSITORY

A great trait of WordPress is that when plugins are hosted on http://wordpress.org/extend/plugins, users see right from their blog administration interface if there is a new version of a particular plugin, and they can update it without leaving their blog. WordPress' central repository is a key feature of plugin marketing, as you see in detail in Chapter 17, "Marketing Your Plugins."

This said, not all plugins you create end up available for public use on WordPress' repository: Clients often require that plugins created for their use remain private, or you may want to code plugins and sell them through your own repository.

Even if you host your plugin yourself, you can still have your users benefit from WordPress' built-in upgrade feature.

### How Plugin Upgrades Work in WordPress

Twice daily, WordPress sends a request to api.wordpress.org with the list of plugins currently installed. The API server replies with a list of new versions when available and information about these new versions.

For instance, if you have on your blog only one plugin installed and active, the request sent as POST to http://api.wordpress.org/plugins/update-check/1.0/ would be something like this:

```php
<?php
// Sample request sent to api.wordpress.org to check for new plugins

$request = array(
    'plugins' => array (
        'boj_myplugin/plugin.php' => array (
            'Name' => 'My BOJ Plugin',
            'PluginURI' => 'http://example.com/',
            'Version' => '',
            'Description' => 'This plugin does incredible stuff',
```
