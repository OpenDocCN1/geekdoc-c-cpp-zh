If you discover additional functionality you want to add to PHP after you install it, simply run the configuration and build process again. Doing so creates a new version of `libphp7.so` and places it in the Apache directory structure. All you have to do is restart Apache to load the new file.

# ## Integrating PHP with Apache on Linux/UNIX

To ensure that PHP and Apache get along with one another, you need to check for—and potentially add—a few items to the `httpd.conf` configuration file. First, look for a line like the following:

```
LoadModule php7_module modules/libphp7.so
```

If this line is not present or only appears with a pound sign (#) at the beginning of the line, you must add the line or remove the #. This line tells Apache to use the PHP shared object file created by the PHP build process (`libphp7.so`).

Next, look for this section:

```
#
# AddType allows you to add to or override the MIME configuration
# file mime.types for specific file types.
#
```

Add the following line to that section:

```
AddType application/x-httpd-php .php
```

This statement ensures that the PHP engine will parse files that end with the `.php` extension. Your selection of filenames might differ; you might want to parse all files ending with `*.html` as PHP, for example.

Save this file and then restart Apache. When you look in your `error_log`, you should see something like the following line:

```
[Fri Jun 30 18:03:47 2017] [Notice] Apache/2.4.26 (Unix) PHP/7.1.6 configured
```

PHP is now part of the Apache web server. If you want to learn how to install PHP on a Mac OS X or Windows platform, keep reading. Otherwise, you can skip ahead to the “Testing Your Installation” section.

# ## Installing PHP on Mac OS X

There are a few different options for installing PHP with Apache on Mac OS X, including building from source, as described in the previous section. Some users may find the simplest method is to install PHP from a recompiled binary package, such as one from MacPorts (at http://www.macports.org/), or as part of the all-in-one installation packages from XAMPP