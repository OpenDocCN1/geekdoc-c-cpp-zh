
After the function header comes the function body. This portion of the function definition is enclosed between a pair of curly braces:

![](img/d1536b76dc9068b304a24b0563beff53_392_0.png)

Between these braces, we place any statements that we want to be performed when the `setup()` function is called. For example, let's have the `setup()` function display information in the console announcing when the performance of the statements in the body of this function is beginning and ending:

```
void setup()
{
    println("Beginning the setup() function...");
    println("The setup() function has finished.");
}
```

As we have learned, the `setup()` function is special. When we run an active mode program containing the `setup()` function, Processing will begin by *automatically* calling this function, just *once*. Thus, when we run our current program, the `setup()` function is immediately performed a single time, and we see the following output to the console:

```
Beginning the setup() function...
The setup() function has finished.
```

Save the `Active` program. We will continue working with it in the next section.

## Creating Our Own void Function

Return to the `Active` program. Let's try adding a *new void function* of our own creation to this program, a function that is *not* already built into Processing. We define such a function for an active mode program in very much the same way we defined the `setup()` function: by defining the function *header* and the function *body*.

First, we start with the three required parts of the header of our function:

- 1) The type of value that will be returned.

![](img/d1536b76dc9068b304a24b0563beff53_392_1.png)

In this chapter, we're focusing on `void` functions, which are functions that do not return a value. Thus, the return type we specify here is `void`.

- 2) The name of the function.

![](img/d1536b76dc9068b304a24b0563beff53_393_0.png)

Let's use "greet" as the name of this function.

- 3) The parameters required by the function, enclosed in a pair of parentheses.

![](img/d1536b76dc9068b304a24b0563beff53_393_1.png)

To keep our first function simple, we won't have any required parameters. Thus, we simply add an empty pair of parentheses.

In addition to defining the header of our function, we need to define the body of our function. We can start this definition by placing statements between a pair of curly braces below the function header.

![](img/d1536b76dc9068b304a24b0563beff53_393_2.png)

Let's have this greet() function issue a greeting: "Hello!" But let's also have the greet() function display in the console announcements that the performance of the statements in the body of this function is beginning and ending. As a result, the body of our new greet() function is

```
void greet()
{
  println(" Beginning the greet() function...");

  println(" Hello!");

  println(" The greet() function has finished.");
}
```

And our complete program is now

```
void setup()
{
  println("Beginning the setup() function...");
  println("The setup() function has finished.");
}
```

```
void greet()
{
    println(" Beginning the greet() function...");
    println(" Hello!");
    println(" The greet() function has finished.");
}
```

However, when we run this program, we see the same console output as before:

```
Beginning the setup() function...
The setup() function has finished.
```

Why didn't we see the announcements or the greeting from the greet() function? In active mode, the setup() function is automatically called once by Processing as soon as we start the run of our program. However, unlike the setup() function, any function that we create ourselves must be explicitly called in order for the statements it contains to be performed. Thus, we need to add an explicit call to our greet() function inside the setup() function.

How do we create an explicit call to our greet() function? As we have learned, a call to a void function consists of the function name, followed by a list of any necessary arguments enclosed in a pair of parentheses followed by a semicolon. Thus, to create a call to our new greet() function, which is a void function, we can simply add the following statement inside the setup() function:

```
void setup()
{
    println("Beginning the setup() function... ");
    greet();
    println("The setup() function has finished.");
}
```

```
void greet()
{
    println(" Beginning the greet() function...");
    println(" Hello!");
    println(" The greet() function has finished.");
}
```

Now, when we run this program, our greet() function is called as part of the automatic performance of the setup() function. Thus, we see the following output to the console:

```
Beginning the setup() function...
Beginning the greet() function...
Hello!
The greet() function has finished.
The setup() function has finished.
```

This particular output results because of the order in which the statements are executed—also known as the flow of execution. Let's examine our program's flow of execution, step by step. When we run our program, Processing immediately calls the setup() function automatically. As a result, the statements in the body of the setup() function are performed in sequential order. Thus, the first statement of the setup() function is performed:

```
void setup()
{
  println("Beginning the setup() function...");

  greet();

  println("The setup() function has finished.");
}
```

And the following console output results:

```
Beginning the setup() function...
```

The next statement contains a call to the greet() function:

```
void setup()
{
  println("Beginning the setup() function...");

  greet();

  println("The setup() function has finished.");
}
```

As a result of this function call, the flow of execution now jumps to the greet() function:

```
void setup()
{
    println("Beginning the setup() function...");
}
greet();
{
    println("The setup() function has finished.");
}
-> void greet()
{
    println(" Beginning the greet() function...");
    println(" Hello!");
    println(" The greet() function has finished.");
}
```

The statements in the body of the greet() function are now performed in the order in which they are listed, starting with the first statement:

```
void greet()
{
    println(" Beginning the greet() function...");
    println(" Hello!");
    println(" The greet() function has finished.");
}
```

This statement produces another line of console output:

**Beginning the greet() function...**

Next, the second statement in the greet() function is performed:

```
void greet()
{
    println(" Beginning the greet() function...");
    println(" Hello!");
    println(" The greet() function has finished.");
}
```

This statement produces another line of console output:

Hello!

Finally, the last statement of the greet() function is performed:

```
void greet()
{
  println(" Beginning the greet() function...");
  println(" Hello!");
  println(" The greet() function has finished.");
}
```

This statement also produces a line of console output:

The greet() function has finished.

The performance of the statements in the body of the greet() function is now complete. What happens next? When the performance of the statements in the body of a function has been completed, the flow of execution always returns to the point from which the function was called. Thus, once Processing reaches the end of the body of the greet() function, the flow of execution then returns to the exact point in the setup() function where the greet() function was called.

```
void setup()
{
  println("Beginning the setup() function...");
  greet(); <--
  println("The setup() function has finished.");
}
void greet()
{
  println(" Beginning the greet() function...");
  println(" Hello!");
  println(" The greet() function has finished.");
}
```

Flow of execution returns to the point from which the function was called.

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

## Graphical Example of a void Function

Select File > New to start a new program. Save this program as *BalloonDraw*.

![](img/d1536b76dc9068b304a24b0563beff53_398_0.png)

Suppose we have the following setup() function that generates a canvas that is 200 pixels by 200 pixels:
