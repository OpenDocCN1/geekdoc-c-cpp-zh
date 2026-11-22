# RUNNING YOUR LOCAL SERVER

The XAMPP directory has an htdocs subdirectory. Any files you want displayed on your local server must be in this directory or its subdirectories.

You might normally double-click a file in your file manager to display it in a browser, or you may drag it to the browser from your file-management system. This works for plain HTML files, but PHP programs must run through a web server. Dragging a PHP file to the browser will bypass the server, and the PHP programs will not work correctly. PHP code must be called through a formal http call, even if it’s localhost. All PHP code will be in an htdocs directory’s subdirectory, unless you specifically indicate in your httpd.conf file that you want another directory to be accessible to your web server. If you place your code anywhere but in htdocs (or a subdirectory of htdocs), it will not be accessible to your server and it will not work correctly.

# Adding PHP to Your Pages

Now that you’ve got PHP installed, it’s time to add some code.

See that PHP is installed and run a quick diagnostic check to see how it is configured. You should do this whether you’re installing your own web server or using an existing server for your programs.

The easiest way to determine if PHP exists on your server is this: Write a simple PHP program and see if it works. Here’s a very simple PHP program that greets the user and displays all kinds of useful information about the development system. To try it yourself, type it in and save it as “hello.php” in your server’s htdocs directory.

# Adding PHP Commands to an HTML Page

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Hello in PHP</title>
</head>
<body>
<h1>Hello in PHP</h1>
<?php
print "Hello, world!";
phpinfo();
```