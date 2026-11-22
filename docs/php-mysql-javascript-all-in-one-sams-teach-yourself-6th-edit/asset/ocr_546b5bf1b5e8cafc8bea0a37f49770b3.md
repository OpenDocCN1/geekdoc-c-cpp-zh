Once again, in line 2 the $mood variable is initialized with a value of "sad". The switch statement in line 3 uses this variable as its expression. The first case statement in line 4 tests for equality between "happy" and the value of $mood. There is no match in this case, so script execution moves on to the second case statement in line 7. The string "sad" is equivalent to the value of $mood, so this block of code is executed. The break statement in line 9 ends the process. Lines 10 through 12 provide the default action, should neither of the previous cases evaluate as true.

Put these lines into a text file called testswitch.php and place this file in your web server document root. When you access this script through your web browser, it produces the following output:

```
Aww. Don't be down!
```

Change the value of $mood to "happy" and run the script. It produces the following output:

```
Hooray! I'm in a good mood!
```

To emphasize the caution about the importance of the break statement, try running this script without the second break statement. Be sure to change the value of $mood back to "sad" and then run the script. Your output will be as follows:

```
Aww. Don't be down! I'm neither happy nor sad, but sad.
```

This is definitely not the desired output, so be sure to include break statements where appropriate.

# Using the ?: Operator

The ?: or ternary operator is similar to the if statement, except that it returns a value derived from one of two expressions separated by a colon. This construct provides you with three parts of the whole—hence the name ternary. The expression used to generate the returned value depends on the result of a test expression:

```
(expression) ? returned_if_expression_is_true : returned_if_expression_is_false;
```

If the test expression evaluates to true, the result of the second expression is returned; otherwise, the value of the third expression is returned. Listing 13.27 uses the ternary operator to set the value of a variable according to the value of $mood.

# LISTING 13.27 Using the ?: Operator

```
1: <?php
2: $mood = "sad";
3: $text = ($mood == "happy") ? "I am in a good mood!" : "I am in a $mood mood.";
4: echo "$text";
5: ?>
```