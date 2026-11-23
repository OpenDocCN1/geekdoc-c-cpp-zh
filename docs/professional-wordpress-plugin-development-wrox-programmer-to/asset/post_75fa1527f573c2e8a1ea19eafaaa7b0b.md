
```php
'Author' => 'Ozh',
'AuthorURI' => 'http://wrox.com/',
'TextDomain' => '',
'DomainPath' => '',
'Network' => false,
'Title' => 'My BOJ Plugin',
),
),
'active' => array (
0 => 'boj_myplugin/plugin.php',
),
),
?>
```

If your plugin is hosted on wordpress.org, and there is a new version available, the API server will reply with the following information array:

```php
<?php
// Sample response from api.wordpress.org with new plugin versions, if any
$response = array(
'boj_myplugin/plugin.php' => array(
'id' => 10256,
'slug' => 'boj_myplugin',
'new_version' => '2.0',
'url' => 'http://wordpress.org/extend/plugins/boj_myplugin/',
'package' => 'http://downloads.wordpress.org/plugin/boj-myplugin.zip'
)
);
?>
```

So every 12 hours, your blog checks for new plugin versions and stores the request sent and the response received in a site transient named 'update_plugins', containing the following information:

- 'last_checked': the last time it checked
- 'checked': the list of plugins and their version currently installed
- 'response': the response from the API server with new version information

The function responsible for this behavior is wp_update_plugins(), found in wp-includes/update.php.

## Polling an Alternative API from a Plugin

You can now code a plugin that also checks an alternative API for a new version about a particular plugin not hosted on WordPress.

Just before your blog stores the site transient, the filter 'pre_set_site_transient_update_plugins' is applied to the transient value. At this point, your plugin sends a request to your alternative API and appends its response to the transient value. This response contains information about a new value if applicable, along with a package URL that won't be hosted on wordpress.org.

```php
<?php
/*
Plugin Name: BOJ Alternate Plugin API
Plugin URI: http://example.com/
Description: Checks for a new version of itself against a self hosted API
Version: 1.0
Author: Ozh
Author URI: http://wrox.com/
*/
```

```php
define( 'BOJ_ALT_API', 'http://example.com/plugin-api/' );
```

This constant defines your alternative API that sends information about a new version of this plugin. You can code the server script for this API later.

Now, the function that checks the API at the moment the transient is about to be stored follows:

```php
// Hook into the plugin update check
add_filter('pre_set_site_transient_update_plugins', 'boj_altapi_check');

// Check alternative API before transient is saved
function boj_altapi_check( $transient ) {
    // Check if the transient contains the 'checked' information
    // If no, just return its value without hacking it
    if( empty( $transient->checked ) )
        return $transient;

    // The transient contains the 'checked' information
    // Now append to it information from your own API

    $plugin_slug = plugin_basename( __FILE__ );

    // POST data to send to your API
    $args = array(
        'action' => 'update-check',
        'plugin_name' => $plugin_slug,
        'version' => $transient->checked[$plugin_slug],
    );

    // Send request checking for an update
    $response = boj_altapi_request( $args );

    // If response is false, don't alter the transient
    if( false == $response ) {
        $transient->response[$plugin_slug] = $response;
    }
    return $transient;
}
// Send a request to the alternative API, return an object or false
function boj_altapi_request( $args ) {
    // Send request
    $request = wp_remote_post( BOJ_ALT_API, array( 'body' => $args ) );
    // Request
    // Make sure the request was successful
    if ( is_wp_error( $request )
    || wp_remote_retrieve_response_code( $request ) != 200 ) {
        // Request failed
        return false;
    }
    // Read server response, which should be an object
    $response = unserialize( wp_remote_retrieve_body( $request ) );
    if ( is_object( $response ) ) {
        return $response;
    } else {
        // Unexpected response
        return false;
    }
}
```

The purpose of the function `boj_altapi_check()` is to insert into the transient information about your plugin coming from another place than WordPress' repository, and in particular the URL of the new download package.

At this point, if the alternative API replies that a new version for this plugin is available, you see an upgrade link (see Figure 9-3) and can run the built-in upgrader with your own package URL (see Figure 9-4).

![](img/faa0d738571cb7845db4182d73d9a51c_287_0.png)

FIGURE 9-3

![](img/faa0d738571cb7845db4182d73d9a51c_288_0.png)

FIGURE 9-4

But things are not perfect yet: You need to also take care of the View Version Details link which, at this point, would still fetch detailed information from api.wordpress.org and thus display a blank screen.

The internal function you need to take over is plugins_api() ( found in wp-admin/includes/plugin-install.php) and that uses the filter 'plugins_api':

```php
// Hook into the plugin details screen
add_filter('plugins_api', 'boj_altapi_information', 10, 3);

function boj_altapi_information( $false, $action, $args ) {

    $plugin_slug = plugin_basename( __FILE__ );

    // Check if this plugins API is about this plugin
    if( $args->slug == $plugin_slug ) {
        return false;
    }

    // POST data to send to your API
    $args = array(
        'action' => 'plugin information',
        'plugin_name' => $plugin_slug,
        'version' => $transient->checked[$plugin_slug],
    );

    // Send request for detailed information
    $response = boj_altapi_request( $args );

// Send request checking for information
$request = wp_remote_post( BOJ_ALT_API, array( 'body' => $args ) );

return $response;
}
?>
```

Code snippet boj_altapi.php

Now if you click the detailed information link, your plugin can pull information from your own API, as shown on Figure 9-5.

![](img/faa0d738571cb7845db4182d73d9a51c_289_0.png)

FIGURE 9-5

## Building the Alternative API

Of course, your plugin is completely dependent on the alternative API that must reply with information about the plugin. Fortunately, such an API is fairly easy to implement.

On a remote server, defined as 'http://example.com/plugin-api/' in the plugin, a single script can handle the two types of requests your plugin can issue:

- Check for a new version (action parameter: 'update-check') that needs a reply with a newer version number and a package URL where to download the newer plugin.
- Check for detailed information about an updated plugin (action parameter: 'plugin-information')

```php
<?php
$action = $_REQUEST['action'];
$slug = $_REQUEST['plugin_name'];

// Create new object
$response = new stdClass;

switch( $action ) {

    // API is asked for the existence of a new version of the plugin
    case 'update-check':
        $response->slug = $slug;
        $response->new_version = '2.0';
        $response->url = 'http://example.com/boj-altapi/';
        $response->package = 'http://example.com/plugin-api/boj_altapi.zip';
        break;

    // Request for detailed information
    case 'plugin-information':
        $response->slug       = 'boj_altapi.php';
        $response->plugin_name = 'boj_altapi.php';
        $response->plugin_uri   = 'http://example.com/plugin-api/boj_altapi.php';
        $response->version      = '2.0';
        $response->requires     = '3.5';
        $response->tested       = '3.5.1';
        $response->downloaded   = 12540;
        $response->last_updated = '2010-08-23';
        $response->sections   = array(
            'description' => 'This plugin checks against a self-hosted API',
            'changelog'   => 'New features added!'
        );
        $response->download_link = 'http://example.com/plugin-api/boj_altapi.zip';
        break;
}
echo serialize( $response );
?>
```

Code snippet plugin-api/index.php

This single script generates a response object, which needs to be serialized (that is, transformed into a string), for printing purpose. The key variable in its response is the URL of a zip package that is not hosted on wordpress.org.

## A Few Words of Caution About Self-Hosted API

The flexibility of WordPress' plugin API enables all sorts of customization, including not being tied to wordpress.org if needed.

This being said, you should consider hosting your plugins on wordpress.org if you intend to release them publicly. You learn in Chapter 17 how doing so can play a great role in your promotion strategy.

## SPECIAL CASE: FETCHING REMOTE FEEDS

The HTTP API functions can fetch any type of remote content, such as HTML, images, zip archives, or JSON data. To fetch remote RSS feeds though, there is a better alternative: WordPress ships with SimplePie, a third-party popular and efficient RSS and Atom feed parser.

The function you use is fetch_feed(), which needs a single argument (the feed URL such as http://example.com/feed/) and returns either a WP_Error object on failure or a SimplePie object on success.

To illustrate how to use fetch_feed() and its return, you can now get the five latest articles from a web site and display their title, publication date, and link.
