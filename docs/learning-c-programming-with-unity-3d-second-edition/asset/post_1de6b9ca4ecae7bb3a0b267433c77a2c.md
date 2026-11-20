
Here is a basic function called MyFunction. We can add in additional keywords to modify the function's visibility. One common modifier we'll be seeing soon is public. We'll get further into the public keyword in Section 4.13 on accessibility.

```
public void MyPublicFunction()
{
}
```

The public keyword needs to appear before the return type of the function. In this case, it's void, which means that the function doesn't return anything. Return types are something else that we'll get into in Section 6.3.3, but functions can act as a value in a few different ways. For reference, a function that returns an int would look like this. A return statement of some kind must always be present in a function that has a return type.

```
public int MyIntFunction()
{
 return 1;
}
```

The public modifier isn't always necessary, unless you need to make this function available to other classes. If this point doesn't make sense, it will soon. The last part of the function that is always required is the parameter list. It's valid to leave it empty, but to get a feeling for what an arg, or argument in the parameter list, looks like, move on to the next example.

```
public void MyArgFunction(int i)
{
}
```

For the moment, we'll hold off on using the parameter list, but it's important to know what you're looking at later so it doesn't come as a surprise. Parameter lists are used to pass information from outside of the function to the inside of the function. This is how classes can pass information between one another.

We've been passing an argument for a while now using the Debug class. The Log member function of the Debug class takes a single argument. In Debug.Log("start"), the "start" is an argument we've been passing to the Log function. The Debug class is in the UnityEngine library and made available because of the using UnityEngine; statement.

We'll see how all these different parts of a function work as we get to them. Functions are versatile but require to be set up. Luckily, code is easy to build up one line at a time. It's good to know that very few people are capable of writing more than a few lines of code at a time before testing them.

To use a function, you simply enter the identifier followed by its argument list.

```
void SimpleFunction()
{
 Debug.Log("Simple function called.");
}
```

```
// Update is called once per frame
void Update ()
{
 SimpleFunction();
}
```

The placement of SimpleFunction() in the class has no effect on how it's called. For the sake of argument we can use SimpleFunction() anywhere in the class as long as it's been declared at the class scope.

For a function to work, we need to give it some instructions. If we declare an int a and set it to 0, we'll have some data to start with. In a function called SetAtoThree(), we set a to 3. If we call CheckOnA() in the Start() function we'll get 0, the value which was set in the beginning. Then the function SetAtoThree() is called, which sets a to 3, so when a is logged again its new output is 3.

![](img/c2d973d966e3bd0374c67db0671bafd0_157_0.png)

## 4.6.4 More on White Space and Tabs

Tabs are used to delimit the contents of a function. So far, we've been seeing each function written with its contents tabbed to the right with a single tab.

```
120 ... void MoreTabs()
121 ... {
122 ... ... //tabbed-over-once!
123 ... ... int i = 0;
124 ... ... //while statement tabbed-over as well
125 ... ... while (i < 10)
126 ... ... {
127 ... ... ... ... //tabbed over even more
128 ... ... ... Debug.Log(i);
129 ... ... ... i++;
130 ... ... }
131 ... }
```

The contents of the function are tabbed over once. The contents of the while statement inside of the function are tabbed over twice, as indicated by more spaces. This presentation helps to clarify that the contents of the while statement are executed differently from the rest of the function.

To help understand how the previous code fragment is read by the computer, we will step through the code one line at a time. This emulates how the function is run when it's called upon. Of course, a computer does this very quickly, but it's necessary for us to understand what the computer is doing many millions, if not billions, of times faster than we can comprehend.

> NOTE: For a moment imagine your central processing unit (CPU) was made of gears spinning more than 2 billion times per second. The 2.4 GHz means 2,400,000,000 cps. A cycle is an update of every transistor in the silicon on the chip, over 2 billion pulses of electrons running through the silicon, every second turning on and off various transistors based on your instructions. Of course, not all the updates are dedicated to your game; many of the cycles are taken up by the operating system running Unity 3D, so performance isn't always what it should be.

The first line void MoreTabs() is identified by the compiler and is used to locate the code to execute. Once the function is started the contents of the code begin at the first statement. In this case we reach // tabbed over once!, which is a comment and ignored.

Next we reach int i = 0;, which is a declaration and assignment of a variable that is identified as i, an identifier commonly used for integers. This declaration tells the computer to create a small place in memory for an integer value and we're told that we're going to use i to locate that data.

Following the variable declaration, we get to another comment that is also ignored by the computer. The while (i < 10) line of code follows the comment and this opens another space in memory for some operations. This also creates a connection to the `i` variable to check if the `while` statement will execute. If `i` is a value less than 10 then the statements in the following (curly braces) will be executed; otherwise, the contents of the while statement are ignored.

Another important character the computer finds is the opening curly brace (`{`) that tells it to recognize a new context for execution. The computer will read and execute each line in the while statement till it finds a closing curly brace (`}`). In this new context we'll return to the first curly brace until the while statement's condition is false.

Because `i` is less than 10, the while statement's condition is `true`, so we will proceed to the first line of the while statement. In this case, it's a comment that is ignored. This is followed by a `Debug.Log()` function, which also has a connection to the `i` variable. Therefore, this line prints to the console the value which is being stored at `i`. Once the value has been printed to the console the computer moves to the next line down.

The `i++;` statement tells the computer to look at the contents of `i`, add 1 to that value, and assign that new value back to `i`. This means that the new value for `i` is 1 since we started at 0. Once the computer reaches the closing curly brace, we jump back to the top of the while statement.

The contents of the curly braces are repeated until the value for `i` reaches 10; once the iteration returns 11, the condition of the while statement changes from `true` to `false`. Because 11 is not less than 10, the statements found between the curly braces will not be read. Therefore, the code in the while statement will be skipped. Once the computer reaches the closing curly brace of `MoreTabs()`, the computer stops running the function.

Computers do exactly what they're told and nothing more. The compiler runs using very explicit rules which it adheres to adamantly. Because of this, any strange behavior, which you might attribute to a bug, should point to how you've written your code. In many cases, small syntactical errors lead to errors which the computer will not be able to interpret.

It's greatly up to you to ensure that all of your code adheres to a format the computer can understand. When writing in English, a great deal of the sentiment and thought you put into words can be interpreted by each reader differently. For a computer there's only one way to interpret your code, so either it works or it doesn't.

## 4.6.5 What We've Learned

Function declaration is a bit like class declaration. Functions are the meat of where logic is done to handle variables. How variables make their way into and out of a function is covered in Section 6.18. There are many different ways to handle this, but we'll have to handle them one at a time.

On your own experiment with functions like the following:

```
void ATimesA()
{
    a = a * a;
}
```

You might want to set int a to a value other than 0 or 1 to get anything interesting out of this. Later, we'll be able to see how logic and loops can be used to make functions more powerful.

## 4.7 Order of Operation: What Is Calculated and When

Variables and functions work together to make your class operate as a part of your game. As an example, we're going to move an object through space using some simple math. To use numbers correctly, we need to be very specific. Remember, computers do exactly what they're told and nothing more.

Code is executed only when the function code lives in is called. If the function is never called then nothing in the function will run. Once a function is called, the operation starts with evaluating the code at the top and works its way down to the end of the function one line at a time.
