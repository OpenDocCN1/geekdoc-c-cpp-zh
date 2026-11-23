```
// Don't forget to return the response!
return $response;
}
?>
```

Code snippet plugin_boy_loghttp.php

The two logging functions are similar: They receive from the filters a number of parameters that are then printed into a flat text file using PHP function `error_log()`; then they eventually return the unmodified filtered value.

Notice the particular syntax used here to delimit strings, called the heredoc syntax. The opening string delimiter is an identifier after `<<<`, and the closing delimiter is the identifier, not indented.

After you activate this plugin, it starts appending entries to the file http.log in the plugin’s directory. This is an interesting plugin that demonstrates the inner working of WordPress’ core, because it will, for instance, log all transactions with `api.wordpress.org` when checking the latest version of plugins, themes, and core, or when fetching the feeds displayed in your dashboard.

> Remember that logging events is for debugging only and is not suitable for production environments, as it could leak sensitive information or even fill up disk space with log data.

# Example: Advanced Filtering

Filters and actions in the `WP_Http` class enable specific customization of how WordPress handles HTTP requests.

Imagine working for a client who wants a plugin that can monitor the content of an FTP directory. As a seasoned plugin author, you know that the HTTP API supports only the HTTP and HTTPS protocols, but as an experienced PHP hacker you also remember that the CURL extension can perform FTP requests.

You could obviously code something using CURL directly instead of the HTTP API functions, but that would not be best practice because you would lose access to the hooks of this API.

When you are confident the client server will have CURL support, you can code a specific plugin to leverage CURL’s capability to work with the FTP protocol.

You can now write the part of such a plugin to do the following:

+   - Disable all transports except CURL.
+   - Add custom parameters to the CURL session.
+   - Fetch and display the content of an FTP directory (for example, `ftp://ftp.gnu.org`, a public repository).