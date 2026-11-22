This code results in the following text on the screen:

```
HELLO WORLD!
```

# NOTE

The print() and echo() functions, which you may see throughout the examples in this book, are not actually functions—they’re language constructs designed to output strings to the browser. However, you will find them in the PHP function list, at http://www.php.net/print and http://www.php.net/echo, respectively. These constructs are similar in functionality and can be used interchangeably. Whichever one you use is a matter of taste.

The abs() function, for example, requires a signed numeric value and returns the absolute value of that number. Let’s try it out in Listing 13.1.

# LISTING 13.1 Calling the Built-In abs() Function

```
<?php
$num = -321;
$snewnum = abs($num);
echo $snewnum;
//prints "321".
?>
```

This example assigns the value -321 to the variable $num. It then passes that variable to the abs() function, which makes the necessary calculation and returns a new value. The code assigns this to the variable $snewnum and displays the result.

Put these lines into a text file called abs.php and place this file in your web server document root. When you access this script through your web browser, it produces the following:

321

In fact, Listing 13.1 could have dispensed with temporary variables altogether, passing the number straight to the abs() function and directly printing the result:

```
echo abs(-321);
```

This example uses the temporary variables $num and $snewnum, though, to make each step of the process as clear as possible. Sometimes you can make your code more readable by breaking it up into a greater number of simple expressions.

You can call user-defined functions in exactly the same way that we have been calling built-in functions.