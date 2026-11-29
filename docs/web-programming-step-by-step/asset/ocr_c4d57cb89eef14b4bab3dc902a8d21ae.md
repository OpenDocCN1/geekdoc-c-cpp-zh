# 5.2.9 Errors and Debugging

It's inevitable that your PHP programs will contain occasional errors. In this section we'll look at a few common mistakes and techniques for finding and fixing these errors.

# Syntax Errors

Syntax errors are displayed as part of the HTML output. If we forget a quotation mark in a print statement, the page would have instead displayed an error message about an unexpected comma. Example 5.21 and Example 5.22 show the erroneous code and the resulting output. Example 5.22's error message is one you'll probably see a lot, about an "unexpected $end". It means that PHP reached the end of the file but didn't see the end of a block, string, or other construct.

```
```
print "Hello, world!";
Parse error: syntax error, unexpected ';' in C:\Users\author\examples\error.php on line 11
```
```

# Example 5.21 Syntax error: Missing opening quote

```
```
print "Hello, world!";
Parse error: syntax error, unexpected $end in C:\Users\author\error2.php on line 16
```
```

# Example 5.22 Syntax error: Missing closing quote

There are many kinds of warnings and errors that PHP can display. You can tell PHP to display every kind of error message by calling the built-in error_reporting function and passing the constant E_ALL. To hide all errors, call the same function and pass E_NONE. There's also an E_STRICT setting that reports some code issues not covered by E_ALL, such as calling deprecated functions or various poor coding styles. To get both, you can combine them with the | (bitwise-OR) operator:

```
```
error_reporting(E_ALL); # show all error and warning messages for debugging:
error_reporting(E_ALL | E_STRICT); # show error, warning, and style messages
```
```

The server PHP configuration file, php.ini, is global settings you can use to set the default error level for all pages. Detailed discussion of server configuration is outside the scope of this textbook.

# Runtime Errors

If your program contains a runtime error, this will also be displayed on the output web page. Example 5.23 shows a short piece of code that declares some variables and then accidentally divides by zero. The resulting page displays a short error message with bold formatting.

```
```
$x = 10;
$a = array(5, 7, 9);
print 1 / 0;
```
```

Warning: Division by zero in D:\www\grade\errors.php on line 4

# Example 5.23 Runtime error

The error in our example is easy to see, but some errors can be more difficult to find. There is a useful server tool for PHP called Xdebug that you (or your server administrator) can install on your server to make it easier for you to debug PHP programs. Xdebug attaches to your PHP runtime and causes it to print much more verbose, helpful output when errors occur in running programs. Among