# LISTING 13.9 Using the static Statement to Remember the Value of a Variable Between Function Calls

```
<?php
function numberedHeading($txt)
{
    static $num_of_calls = 0;
    $num_of_calls++;
    echo "<h1>.$num_of_calls." . $txt ."</h1>";
}
numberedHeading("Widgets");
echo "<p>We build a fine range of widgets.</p>";
numberedHeading("Doodads");
echo "<p>Finest in the world.</p>";
?>
```

The numberedHeading() function has become entirely self-contained. When the $num_of_calls variable is declared on line 4, an initial value is assigned to it. This assignment is made when the function is first called on line 8. This initial assignment is ignored when the function is called a second time on line 10. Instead, the code remembers the previous value of $num_of_calls. You can now paste the numberedHeading() function into other scripts without worrying about global variables. Although the output of Listing 13.9 is the same as that of Listing 13.8, the code is a bit more elegant.

# More About Arguments

You've already seen how to pass arguments to functions, but there's plenty more to cover. This section covers a technique for giving your arguments default values and explores a method of passing variables by reference rather than by value. This means that the function is given an alias of the original value rather than a copy of it.

# Setting Default Values for Arguments

PHP provides a nifty feature to help build flexible functions. Until now, you've heard that some functions require one or more arguments. By making some arguments optional, you can render your functions a little less autocratic.

Listing 13.10 creates a useful little function that wraps a string in an HTML span element. To give the user of the function the chance to change the font-size style, you can demand a $fontsize argument in addition to the string (line 2).