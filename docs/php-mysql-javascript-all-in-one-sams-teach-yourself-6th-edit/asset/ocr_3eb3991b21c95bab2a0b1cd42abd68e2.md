In line 2, $mood is set to "sad". In line 3, $mood is tested for equivalence to the string "happy". Because this test returns false, the result of the third of the three expressions is returned.

Put these lines into a text file called testtern.php and place this file in your web server document root. When you access this script through your web browser, it produces the following output: I am in a sad mood.

The ternary operator can be difficult to read, but it's useful if you are dealing with only two alternatives and want to write compact code.

# # Implementing Loops

So far, you've looked at decisions that a script can make about what code to execute. Scripts can also decide how many times to execute a block of code. Loop statements are specifically designed to enable you to perform repetitive tasks because they continue to operate until a specified condition is achieved or until you explicitly choose to exit the loop. Again, these structures will look familiar to you based on previous chapters that included discussions of loops in JavaScript.

# # The while Statement

The while statement looks similar in structure to a basic if statement, but it has the ability to loop:

```
while (expression) {
    // do something
}
```

Unlike an if statement, a while statement executes for as long as the expression evaluates to true, over and over again if need be. Each execution of a code block within a loop is called an iteration. Within the block, you usually change something that affects the while statement's expression; otherwise, your loop continues indefinitely. For example, you might use a variable to count the number of iterations and act accordingly. Listing 13.28 creates a while loop that calculates and prints multiples of 2 up to 24.

# # LISTING 13.28 A while Statement

```
<?php
$counter = 1;
while ($counter <= 12) {
    echo $counter . " times 2 is " . ($counter * 2) . "<br>";
    $counter++;
}
?>
```