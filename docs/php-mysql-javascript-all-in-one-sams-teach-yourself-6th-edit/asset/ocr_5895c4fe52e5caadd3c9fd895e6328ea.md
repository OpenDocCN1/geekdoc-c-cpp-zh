# LISTING 13.3 Declaring a Function That Requires an Argument

```
1: <?php
2: function printBR($txt)
3: {
4:     echo "txt ."<br>";
5: }
6: printBR("This is a line.");
7: printBR("This is a new line.");
8: printBR("This is yet another line.");
9: ?>
```

# NOTE

Unlike variable names, function names are not case sensitive. In Listing 13.3, the `printBR()` function could have been called as `printbr()`, `PRINTBR()`, or any combination thereof, with success.

Put these lines into a text file called `printbr.php` and place this file in your web server document root. When you access this script through your web browser, it should look like Figure 13.1.

![](bbox=[0.095, 0.455, 0.62, 0.74])

# FIGURE 13.1 A function that prints a string with an appended `<br>` tag.

In line 2, the `printBR()` function expects a string, so the variable name `$txt` is placed between the parentheses when the function is declared. Whatever is passed to `printBR()` is stored in this `$txt` variable. Within the body of the function, line 3 prints the `$txt` variable, appending a `<br>` element to it.

When you want to print a line to the browser, such as in line 6, 7, or 8, you can call `printBR()` instead of the built-in `print()`, saving you the bother of typing the `<br>` element.