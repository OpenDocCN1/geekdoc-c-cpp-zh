# UNIX - SHELL LOOP CONTROL

So far you have looked at creating loops and working with loops to accomplish different tasks. Sometimes you need to stop a loop or skip iterations of the loop.

In this chapter you will learn following two statements used to control shell loops.

+   1. The break statement
+   2. The continue statement

# The infinite Loop

All the loops have a limited life and they come out once the condition is false or true depending on the loop.

A loop may continue forever due to required condition is not met. A loop that executes forever without terminating executes an infinite number of times. For this reason, such loops are called infinite loops.

# Example:

Here is a simple example that uses the while loop to display the numbers zero to nine:

```
#!/bin/sh
a=10
while [ $a -lt 10 ]
do
    echo $a
    a=`expr $a + 1`
done
```

This loop would continue forever because a is always greater than 10 and it would never become less than 10. So this true example of infinite loop.

# The break statement

The break statement is used to terminate the execution of the entire loop, after completing the execution of all of the lines of code up to the break statement. It then steps down to the code following the end of the loop.