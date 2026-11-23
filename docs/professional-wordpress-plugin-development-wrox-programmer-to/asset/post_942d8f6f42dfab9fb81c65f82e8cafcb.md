
This array contains the default values when omitted. For instance, instead of identifying your blog in the user-agent string and if you want to disguise your HTTP request as one made by a generic browser, you would write the following:

```php
<?php
$args = array(
    'user-agent' => 'Mozilla/5.0 (Windows NT 5.1; en-US) Firefox/3.6.8',
);
$result = wp_remote_get( $url, $args );
?>
```

In Chapter 6, you learned that despite its trustful name, the PHP generated array $_SERVER should not be trusted. As you can see, it takes a single PHP line to forge and fake the content of, for example, $_SERVER ( 'HTTP_USER_AGENT' ).

Table 9-3 contains a comprehensive description of the most important default values. You can consider the others either partially implemented, not always functional depending on the transport used, or simply of minor interest.

TABLE 9-3: Default Settings of wp_remote_ Functions Optional Parameters

| PARAMETER | SIGNIFICATION |
| :--- | :--- |
| 'method' | Either 'GET', 'POST', or 'HEAD'. Some transports (the HTTP or the CURL extension for instance) may accept other rarely used methods such as 'PUT' or 'TRACE', but should not be assumed. |
| 'timeout' | A number of seconds: how long the connection should stay open before failing when no response. |
| 'user-agent' | The user-agent used to identify "who" is performing the request. Defaults to "WordPress /" followed by the version of WordPress running and the URL of the blog issuing the request. |
| 'headers' | An array of additional headers. |
| 'cookies' | An array of cookie values passed to the server. |
| 'body' | The body of the request, either a string or an array, which is data submitted to the URL. |

## wp_remote_* Return Values

All wp_remote_* functions return an array if the request has completed, or an error object if it was unsuccessful.

### Unsuccessful Requests

In case of a malformed HTTP request, or if the request cannot be performed for any other reason (site not responding, temporary connection problem, etc.), the result will be an object instance of WordPress class `WP_Error`, containing an error code and an error message, as illustrated in the following code snippet:

```php
<?php

var_dump( wp_remote_get( 'malformed-url' ) );

?>
```

The result of this ill-fated GET request follows:

```
object(WP_Error)#259 (2) {
  ["errors"]=>
  array(1) {
    ["http_request_failed"]=>
    array(1) {
      [0]=>
      string(29) "A valid URL was not provided."
    }
  }
  ["error_data"]=>
  array(0) {
  }
}
```

Error objects returned by HTTP requests will contain the error code “http_request_failed” and a detailed diagnosis. Consider the following attempts:

![](img/faa0d738571cb7845db4182d73d9a51c_266_0.png)

```php
<?php

$bad_urls = array(
    'malformed',
    'http://0.0.0.0/',
    'irc://example.com/',
    'http://inexistant',
);

foreach ( $bad_urls as $bad_url ) {
    $response = wp_remote_head( $bad_url, array( 'timeout' => 1 ) );
    if ( is_wp_error( $response ) ) {
        $error = $response->get_error_message();
        echo "*<p>$bad_url returned: <br /> $error </p>";
    }
}

?>
```

Notice a couple of things in this snippet:

- To speed up things because it's obvious these requests will fail, and you don't want to wait for 5 seconds each, an additional timeout parameter is set, to 1 second.
- Because HTTP requests return a WP_Error object on failure, you can test the response using function is_wp_error(). You learn more about dealing with errors and the WP_Error class in Chapter 16, “Debugging and Optimizing.”

Finally, look at the actual result of this code snippet:

```
Trying malformed returned:
A valid URL was not provided.

Trying http://0.0.0.0/ returned:
couldn't connect to host

Trying irc://example.com/ returned:
Unsupported protocol: irc

Trying http://inexistant returned:
Could not resolve host: inexistant; No data record of requested type
```

As you can see, the HTTP request functions can diagnose most scenarios, so you know you can rely on them if you need to troubleshoot unexpected behavior within your code.

### Successful Requests

When the HTTP request has completed, wp_remote_functions return a multidimensional array of four elements, containing the raw server response in four parts: 'headers', 'body', 'response', and 'cookies'.

Consider the following request:

```php
<?php
var_dump( wp_remote_get( 'http://example.com/asdfgh' ) );
?>
```

The output of this request will be akin to the following:

```
array(4) {
["headers"] => array(5) {
  ["date"] => string(29) "Wed, 01 Sep 2010 14:39:21 GMT"
  ["server"] => string(85) "Apache/2.2.8 mod_ssl/2.2.8 PHP/5.2.5"
  ["content-length"] => string(3) "461"
  ["connection"] => string(5) "close"
  ["content-type"] => string(25) "text/html; charset=utf-8"
}

["body"]=> string(461) "<html><head>
<title>404 Not Found</title>
</head><body>
(... snip ...)
</body></html>"
["response"] => array(2) (
    ["code"] => int(404)
    ["message"] => string(9) "Not Found")
["cookies"] => array(0) (
)
```

The first thing you should note here is that despite sending an HTTP request to a nonexistent page, the request is still considered successful. Whenever the web server replies to the client request, no matter its reply, the HTTP transaction is complete.

The four elements of the response array consist of the following:

- 'headers' — The raw list of the server response as detailed in the first section of this chapter, minus the HTTP response code.
- 'body' — The body of the server response, which is typically the page HTML content itself but can be JSON or XML encoded data when polling a remote API for instance.
- 'response' — The server response code and its signification, as detailed in Table 9-1 and Table 9-2. This particular information is especially valuable: Despite the HTTP transaction being successful, its result may be totally different from what you expect. You should always check that you obtain 200 as a response code.
- 'cookies' — If the server wants the client to store cookie information, they will be included here. In case you need this info for any subsequent HTTP request, include them as additional optional parameter in the next wp_remote_ function call.

### wp_remote_ Companion Functions

The array returned by wp_remote_functions enclose exhaustive information, and as such may contain too much data if you need just a part of it.

Along with functions performing HTTP requests, you can use “companion” functions that enable quick access to a part of the returned array. These functions follow:

- wp_remote_retrieve_response_code() — Returns just the response code (for example, 200) of an HTTP response
- wp_remote_retrieve_response_message() — Returns just the response message (for example, “OK”)
- wp_remote_retrieve_body() — Returns the body of the response
- wp_remote_retrieve_headers() — Returns all the headers of a server response
- wp_remote_retrieve_header() — Returns just one particular header from a server response

For example, to check if a link exists and does not return a 404 Not Found error, you can use the following code:

```php
<?php
$url = 'http://www.example.com/bleh';
// Send GET request
$response = wp_remote_get( $url );
// Check for server response
if ( is_wp_error( $response ) ) {
    $code = $response->get_error_message();
    wp_die( 'Requests could not execute. Error was: ' . $code );
}
// Check that the server sent a *404 Not Found* HTTP status code
if ( wp_remote_retrieve_response_code( $response ) == 404 ) {
    wp_die( 'Link not found' );
}
// So far, so good
echo 'Link found';
?>
```

Code snippet wp_remote_check_404.php

You can use these simple companion functions more in the next examples and plugins.

## Advanced Configuration and Tips

Thanks to these wp_remote_ functions, you are now able to perform most tasks involving HTTP requests in a standard WordPress environment. But not all environments are customary, and not all tasks are basic. Fortunately, the HTTP API is extensible and versatile.

For instance, it is frequent that networks in corporate environments are isolated behind a firewall or a proxy. You will now read how to bypass this, and maybe treat HTTP responses differently.

In the following sections, you will also learn how to fine-tune the behavior of the HTTP API, utilizing its hooks and filters, for example to log requests for troubleshooting.

### Proxy Support

In computer networks, a proxy server is a server that acts as an intermediary between the client and the requested server.
