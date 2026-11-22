
## Defining a Function

You can define your own functions using the function statement:

```
function some_function($argument1, $argument2)
{
    //function code here
}
```

The name of the function follows the function statement and precedes a set of parentheses. If your function requires parameters, you must place comma-separated names within the parentheses. These parameters are filled by the values passed to your function as arguments. Even if your function doesn't require parameters, you must nevertheless supply the parentheses.

### NOTE

The naming rules for functions are similar to the naming rules for variables: Names cannot include spaces, and they must begin with a letter or an underscore. As with variables, your function names should be meaningful and consistent in style. The capitalization of function names is one such stylistic touch you can add to your code; using mixed case in names, such as myFunction() or handleSomeDifficultTask(), makes your code much easier to read. You may hear this naming convention referred to as camelCase.

Listing 13.2 declares and calls a function.

### LISTING 13.2 Declaring and Calling a Function

```
<?php
function bighello()
{
    echo "<h1>HELLO!</h1>";
}
bighello();
?>
```

The script in Listing 13.2 simply outputs the string "HELLO!" wrapped in an HTML h1 element.

Listing 13.2 declares a function, bighello(), that requires no arguments. Because of this, the parentheses are left empty. Although bighello() is a working function, it is not terribly useful. Listing 13.3 creates a function that requires an argument and actually does something with it.

### LISTING 13.3 Declaring a Function That Requires an Argument

```
1: <?php
2: function printBR($txt)
3: {
4:     echo $txt."<br>";
5: }
6: printBR("This is a line.");
7: printBR("This is a new line.");
8: printBR("This is yet another line.");
9: ?>
```

### NOTE

Unlike variable names, function names are not case sensitive. In Listing 13.3, the `printBR()` function could have been called as `printbr()`, `PRINTBR()`, or any combination thereof, with success.

Put these lines into a text file called `printbr.php` and place this file in your web server document root. When you access this script through your web browser, it should look like Figure 13.1.

![](img/fd1a045802321d7c8ab685a617971216_347_0.png)

### FIGURE 13.1 A function that prints a string with an appended `<br>` tag.

In line 2, the `printBR()` function expects a string, so the variable name `$txt` is placed between the parentheses when the function is declared. Whatever is passed to `printBR()` is stored in this `$txt` variable. Within the body of the function, line 3 prints the `$txt` variable, appending a `<br>` element to it.

When you want to print a line to the browser, such as in line 6, 7, or 8, you can call `printBR()` instead of the built-in `print()`, saving you the bother of typing the `<br>` element.

## Returning Values from User-Defined Functions

The previous example output an amended string to the browser within the `printBR()` function. Sometimes, however, you will want a function to provide a value that you can work with yourself. If your function has transformed a string that you have provided, you might want to get the amended string back so that you can pass it to other functions. A function can return a value using the `return` statement in conjunction with a value. The `return` statement stops the execution of the function and sends the value back to the calling code.

Listing 13.4 creates a function that returns the sum of two numbers.

### LISTING 13.4 A Function That Returns a Value

```
1: <?php
2: function addNums($firstnum, $secondnum)
3: {
4:     $result = $firstnum + $secondnum;
5:     return $result;
6: }
7: echo addNums(3,5);
8: // will print "8"
9: ?>
```

Put these lines into a text file called `addnums.php` and place this file in your web server document root. When you access this script through your web browser, it produces the following:

8

Notice in line 2 that `addNums()` should be called with two numeric arguments (line 7 shows those to be 3 and 5 in this case). These values are stored in the variables `$firstnum` and `$secondnum`. Predictably, `addNums()` adds the numbers contained in these variables and stores the result in a variable called `$result`.

The `return` statement can return a value or nothing at all. How you arrive at a value passed by `return` can vary. The value can be hard-coded:

```
return 4;
```

It can be the result of an expression:

```
return $a/$b;
```

It can be the value returned by yet another function call:

```
return another_function($an_argument);
```

## Understanding Variable Scope

A variable declared within a function remains local to that function. In other words, it is not available outside the function or within other functions. In larger projects, this can save you from accidentally overwriting the contents of a variable when you declare two variables with the same name in separate functions.

Listing 13.5 creates a variable within a function and then attempts to print it outside the function.

### LISTING 13.5 Variable Scope: A Variable Declared Within a Function Is Unavailable Outside the Function

```
<?php
function test()
{
    $testvariable = "this is a test variable";
}
echo "test variable: ".$testvariable."<br>";
?>
```

Put these lines into a text file called scopetest.php and place this file in your web server document root. When you access this script through your web browser, it should look like Figure 13.2.

![](img/fd1a045802321d7c8ab685a617971216_349_0.png)

### FIGURE 13.2
Output of scopetest.php.

### NOTE

The exact output you see depends on your PHP error settings. That is, it might or might not produce a “notice,” as shown in Figure 13.2, but it will show the lack of an additional string after “test variable”.

The value of the variable $testvariable is not printed because no such variable exists outside the test() function. Remember that the attempt in line 6 to access a nonexistent variable produces a notice such as the one displayed only if your PHP settings are set to display all errors, notices, and warnings. If your error settings are not strictly set, only the string “test variable: ” is shown.

Similarly, a variable declared outside a function is not automatically available within it.

### Accessing Variables with the global Statement

From within one function, you cannot (by default) access a variable defined in another function or elsewhere in the script. Within a function, if you attempt to use a variable with the same name, you will only set or access a local variable. Let’s put this to the test in Listing 13.6.

### LISTING 13.6 Variables Defined Outside Functions Are Inaccessible from Within a Function by Default

```
1: <?php
2: $life = 42;
3: function meaningOfLife()
4: {
5:     echo "The meaning of life is ".$life;
6: }
7: meaningOfLife();
8: ?>
```

Put these lines into a text file called scopetest2.php and place this file in your web server document root. When you access this script through your web browser, it should look like Figure 13.3.

![](img/fd1a045802321d7c8ab685a617971216_350_0.png)

### FIGURE 13.3 Attempting to reference a variable from outside the scope of a function.

As you might expect, the meaningOfLife() function does not have access to the $life variable in line 2; $life is empty when the function attempts to print it. On the whole, this is a good thing because it saves you from potential clashes between identically named variables, and a function can always demand an argument if it needs information about the outside world. Occasionally, you might want to access an important variable from within a function without passing it in as an argument. This is where the global statement comes into play. Listing 13.7 uses global to restore order to the universe.

### LISTING 13.7 Accessing Global Variables with the global Statement

```
1: <?php
2: $life=42;
3: function meaningOfLife()
4: {
5: global $life;
6: echo "The meaning of life is ".$life;
7: }
8: meaningOfLife();
9: ?>
```

Put these lines into a text file called scopetest3.php and place this file in your web server document root. When you access this script through your web browser, it should look like Figure 13.4.

![](img/fd1a045802321d7c8ab685a617971216_351_0.png)

### FIGURE 13.4 Successfully accessing a global variable from within a function using the global statement.

When you place the global statement in front of the $life variable when it is declared in the meaningOfLife() function (line 5), it refers to the $life variable declared outside the function (line 2).
