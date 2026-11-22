Typically I take great pains to ensure all code in this book is XHTML 1.0 strict compliant. This first program is not, because the phpinfo() directive assumes there's no other HTML or XHTML around. It doesn't cause any problems in this case, but as you'll see, it's often best to aim for XHTML strict unless you have a good reason otherwise.

# Configuring Your Version of PHP

PHP comes in a reasonable form out of the box (at least if you install it with XAMPP), but there are a few configuration options you should be aware of, because your production server (the one the universe can really see) may be set differently than your development server (the one on your personal machine). Sometimes it's nice to configure the machine at home just like the production machine so you aren't too surprised.

You can modify your PHP configuration by editing a text file called php.ini. In the standard XAMPP installation, it's found in the xampp/php directory. You can edit it with a standard text editor.

You can cause a lot of problems tinkering with configuration files you don't completely understand. Make a backup before you start messing with this file, and change only one thing at a time. Restart PHP and check your PHPInfo() page to see if the change has taken place. Use the XAMPP control panel to turn Apache off then back on, and Apache will restart with the new configuration in place.

In particular, think about the following elements.

# Display Errors

When you make a mistake in your code, the error message is not (at least in some installations) displayed to the browser. Malicious users can use error messages to find security loopholes in your system. Error messages are sent to a log file instead, which you can view with a text editor. While this is a reasonable solution in production (where errors will be rare), it is too complicated for development. On a development server, I prefer to turn display_errors on. When you're testing a program, if there's an error, you'll see the error right away rather than having to dig around in an error log. Check PHPInfo() to see if this particular setting is currently on or off. If it's off, here's how to turn it on.

+   1. Find the line in php.ini that says display_errors.
+   2. Change the text of that line from display_errors = off to display_errors = on.
+   3. Restart Apache to ensure the changes are permanent.
+   4. Check PHPInfo (in your hello.php program) to ensure the change has been made.