The performance of the statements in the body of the setup() function now continues, starting at this return point. Thus, the statement immediately following the call to the greet() function is performed next:

```
void setup()
{
  println("Beginning the setup() function...");
  greet();
  println("The setup() function has finished.");
}
```

This statement produces the final line of console output:

*The setup() function has finished.*

Because all the statements in the body of the setup() function have been performed, the execution of setup() is now complete. Thus, the execution of our program is finished. The total output to the console produced by our program is:

```
Beginning the setup() function...
Beginning the greet() function...
Hello!
The greet() function has finished.
The setup() function has finished.
```

We have now defined a void function of our own: greet(). We have successfully called this function from the setup() function. We have also learned a bit about the flow of execution that results from calling a function.

Save and close the Active program.

# Graphical Example of a void Function

Select File > New to start a new program. Save this program as *BalloonDraw*.

![](bbox=[0.42, 0.76, 0.58, 0.83])

Suppose we have the following setup() function that generates a canvas that is 200 pixels by 200 pixels: