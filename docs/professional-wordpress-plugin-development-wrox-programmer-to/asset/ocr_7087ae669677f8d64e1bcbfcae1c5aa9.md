Now, when a client requests a URL that starts with /buy/ followed several times by a character that is not a slash ([^/]+) and then a slash, the web server internally redirects the request to /shop.php and passes the parameter product with the value caught inside the parentheses of the pattern.

If you want to learn more about mod_rewrite and URL rewriting in a non-WordPress environment, you can read a thorough guide at http://articles.sitepoint.com/article/guide-url-rewriting.

# URL Rewriting in WordPress

A typical WordPress URL such as /2011/03/hello-world/ doesn't match an actual physical path on the web server. (No “hello-world” directory is in a “03” directory, which is in a “2011” folder.) At some point, the URL was therefore rewritten.

![](bbox=[0.16, 0.36, 0.86, 0.47])

When installed, WordPress creates an .htaccess file in its root directory that contains the following block:

```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
```

This mod_rewrite directive contains a conditional rewrite rule, which tells the following to the web server:

+   1. If the request is index.php, redirect to this file and don't try to match any other rewrite rule. (The [L] flag stands for Last.)
+   2. If the request is not a file (%{REQUEST_FILENAME} !-f)...
+   3. ... and if the request is not a directory (%{REQUEST_FILENAME} !-d)...
+   4. ... then rewrite the URL to index.php and don't try to apply another rewrite rule.

This .htaccess directive redirects requests such as /2011/page/6/ to /index.php. This means that practically all requests in the frontend area of a WordPress site are internally redirected to index.php, which then has to guess how to interpret the request. Enter the Rewrite API.