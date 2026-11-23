
## 14

## The Rewrite API

### WHAT'S IN THIS CHAPTER?

- Understanding the concepts of URL rewriting
- Creating Rewrite rules in plugins
- Making a complete, new permalink structure
- Integrating a non-WordPress page with the same URL layout
- Generating a custom feed

The Rewrite API is often considered as one of the trickiest areas in WordPress and is certainly one of the least documented on the Web. This chapter first gives you some background information on why URLs are rewritten, then explains how to do this in WordPress, and finally shows you real-life client situations in which you can leverage the Rewrite API.

### WHY REWRITE URLs

Dynamic sites use URLs that generate content from query string parameters. These URLs are often rewritten to resemble URLs for static pages on a site with a subdirectory hierarchy. For example, the URL to a wiki page might be http://example.com/index.php?title=Rewrite_URL and actually rewritten to http://example.com/Rewrite_URL. A request to this latter, prettier URL will be transparently rewritten by the web server to the former URL.

This introductory section familiarizes you with the concept of “pretty permalinks” (sometimes called “fancy URLs” in web applications) and URL rewriting, in general and specifically in WordPress.

### Permalink Principles

Web applications and sites can have two completely different audiences: human readers and search engines. Online resources should be both search engine and user friendly.

### Search Engine Friendly

Suppose you have coded a complete online store for a client, with various products and categories. From a programmer's perspective, each URL of the site would be similar to http://example.com/shop.php?action=display&category=12&subcat=4. This URL easily maps to variables that can then typically fetch information from a database or perform actions.

The problem with that URL is that search engines may index it or just index http://example.com/shop.php, which may not even return something intelligible.

### User Friendly

As a human user, you want a URL to be easy to understand and, if possible, memorable. For instance, consider the two URLs that would actually display the same product page:

- example.com/shop.php?action=display&category=123&subcat=7&product_id=43
- example.com/shop/liquor/whisky/lagavulin/

The first URL is long and cryptic, whereas the second one is shorter and self-explanatory.

Even when URLs are not obscure like the first one, having a directory-like structure makes it much more understandable. The following two URLs would, for instance, point to the same page on a WordPress powered site:

- http://example.com/index.php?year=2011&paged=6
- http://example.com/2011/page/6/

### Apache's mod_rewrite

Web server developers have imagined ways to rewrite URLs, from something programmatically convenient (shop.php?product=43) to something user and search engine friendly ( /buy/ardberg/ ). This section highlights how this is done with the Apache web server, but other web server software (Lighttpd, Nginx, IIS, and so on) all have similar techniques.

The key module for permalinks in Apache is mod_rewrite, a module that enables defining rewrite rules typically found in the .htaccess file. A classic rewrite rule consists in the following code block:

```
<IfModule mod_rewrite.c>
RewriteEngine on
RewriteRule [ pattern ] [ substitution ] [ optional flag(s) ]
</IfModule>
```

The pattern and substitution parameters can use regular expressions. Consider for instance the following rewrite rule:

```
RewriteRule /buy/([^/]+)/ /shop.php?product=$1 [L]
```

Now, when a client requests a URL that starts with /buy/ followed several times by a character that is not a slash ([^/]+) and then a slash, the web server internally redirects the request to /shop.php and passes the parameter product with the value caught inside the parentheses of the pattern.

If you want to learn more about mod_rewrite and URL rewriting in a non-WordPress environment, you can read a thorough guide at http://articles.sitepoint.com/article/guide-url-rewriting.

### URL Rewriting in WordPress

A typical WordPress URL such as /2011/03/hello-world/ doesn't match an actual physical path on the web server. (No “hello-world” directory is in a “03” directory, which is in a “2011” folder.) At some point, the URL was therefore rewritten.

![](img/faa0d738571cb7845db4182d73d9a51c_425_0.png)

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

- 1. If the request is index.php, redirect to this file and don't try to match any other rewrite rule. (The [L] flag stands for Last.)
- 2. If the request is not a file (%{REQUEST_FILENAME} !-f)...
- 3. ... and if the request is not a directory (%{REQUEST_FILENAME} !-d)...
- 4. ... then rewrite the URL to index.php and don't try to apply another rewrite rule.

This .htaccess directive redirects requests such as /2011/page/6/ to /index.php. This means that practically all requests in the frontend area of a WordPress site are internally redirected to index.php, which then has to guess how to interpret the request. Enter the Rewrite API.

## HOW WORDPRESS HANDLES QUERIES

You now know that when a visitor loads a WordPress powered page, the file actually loaded is `index.php`. For instance if you request `http://example.com/2011/03/hello-world/`, WordPress internally redirects this URL into `http://example.com/index.php?p=1` and eventually fetches from the database data for the post with ID 1. How is the translation from a URL to a MySQL query done?

The following section explains what magic happens when the web server displays a WordPress powered page and how plugins can interfere with this process.

### Overview of the Query Process

You need to understand how and when events occur within WordPress because this can highlight the parts where your plugin can interfere with the process. You can now dissect the flow of events when a page is requested and determine which files are included and which functions are called:

- 1. The root `index.php` file is loaded, as per the `.htaccess` rewrite rule, and loads the file `wp-blog-header.php`.
- 2. This file loads `wp-load.php`, which searches and includes `wp-config.php`, which will in turn load `wp-settings.php` that includes the function files, active plugins, and then pluggable functions.
- 3. Two new objects are instantiated: `$wp_query` and `$wp_rewrite`. You learn about these later.
- 4. A few other files are loaded, such as translation files and the theme’s functions file.

> If you have not done it already, read the source of `wp-settings.php`: This file explains the flow of initial events, of which you’ve read an overview in Chapter 1, “An Introduction to Plugins.”

WordPress is now fully loaded and plugins can start interacting, but it doesn’t know yet what to display and what page has been requested. Back to `wp-blog-header.php`: After everything is loaded, this file calls the function `wp()`, which starts the magic — the function `WP::parse_request()`.

The function `parse_request()` from the `wp` class (found in `wp-includes/classes.php`) prepares everything WordPress needs to know to understand the page request:

- 5. This function fetches the list of all the registered rewrite rules. Just as previously explained with `mod_rewrite`, it consists in a list of pattern → replacement pairs, to tell WordPress that `category/tutorials/page/2` actually means `index.php?category_name=tutorials&paged=2`.
- 6. The function goes through each rewrite rule, compares it to the requested URL, and tries to find a match. If no match is eventually found, this is a 404 error.

At this point, if the page is not a 404 error, WordPress now has a permalink translation pattern with query variable placeholders, such as `index.php?category_name=<string>&paged=<number>`. It now needs to get the values of these query variables.
