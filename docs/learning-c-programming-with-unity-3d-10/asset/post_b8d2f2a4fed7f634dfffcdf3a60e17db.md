
running. When the object is destroyed, OnDestroy() is called. There are also various rendering functions that can be called, but we don't need to go over them here.

To better understand what happens during each frame of the game it's best to imagine the game operation a bit like a movie. At the very beginning of the game, when the player presses Start, every actor in the scene with a script based on MonoBehaviour has its Start() function called.

Calling a function basically executes the lines of code that live inside the curly braces that follow the function's declaration. Before the end of the first frame, the Update() functions of each script in the scene are called in no particular order.

At the beginning of the next frame, if there are no new scripts in the scene, the Start() functions are not called. Only Update() functions are called from that point on. Only if new scripts are introduced to the scene are Start() functions called on scripts new to the scene. If there is no code in the Start() function or if there is no Start() function in the script, then nothing happens.

To benefit from anything happening on each frame you'll need to put code into the Update() function. When a class is first introduced into the game world you need to add code into the Start() function. There are several other entry points that we'll be working with. And you'll be able to make use of them all as you see fit. It's important to know that without these entry points your class will be functioning on its own.

Functions all have specific names or identifiers. So far we've seen Start() and Update(), but there are many more functions which we'll make use of throughout this book. The first function we'll make use of the Log(), which is a function found inside of the Debug class. We'll return in a moment to how this function is used, but first we'll demonstrate how it's used.

If Debug is a class, this means that Log() is a member of Debug. The dot operator allows us to access the Log() function found in the Debug class.

```
void Start () {
    //This will print out "start" in the Unity Console!
    Debug.Log("start");
}
```

Inside of the Start() function add in Debug.Log("start"), as seen in the example above. When the game is started the class will execute the code found inside of the Start() function. This means that the Debug.Log("start"); statement is executed.

Continuing from the previous FirstExample project, click on the Play button and then click on the Console panel to bring it to the top. You should see the following lines of text in the Console panel.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_132_0.png)

The first line says Start, followed by UnityEngine.Debug.Log(Object), which is the expected result. If not, then double check a few different things. First check that the line of code you wrote ends with a semicolon (;) and is not left empty. Next, make sure that you're using quotes around the word: "Start."

Then, check that your spelling and case are correct: Debug and Log. Also make sure you didn't forget the dot operator (".") between Debug and Log. All of the punctuation matters a great deal. Missing any one of these changes the outcome of the code. This is why syntax matters so much to programmers. Missing one detail breaks everything.

There are a few important things happening here, though many details left out for now. By the end of this chapter everything should be clear.

## 4.6.3 Writing a Function

A function consists of a declaration and a body. Some programmers like to call these _methods_, but semantics aside, a function is basically a container for a collection of statements.

### 4.6.3.1 A Basic Example

Let's continue with the FirstClass example project.

```
void MyFunction ()
{
}
```

Here is a basic function called MyFunction. We can add in additional keywords to modify the function's visibility. One common modifier we'll be seeing soon is public. We'll get further into the public keyword in Section 4.13 on accessibility.

```
public void MyFunction ()
{
}
```

The public keyword needs to appear before the return type of the function. In this case, it's void, which means that the function doesn't return anything. Return types are something else that we'll get into in Section 6.3.3, but functions can act as a value in a few different ways. For reference, a function that returns an int would look like this. A return statement of some kind must always be present in a function that has a return type.

```
public int MyFunction ()
{
	return 1;
}
```

The public modifier isn't always necessary, unless you need to make this function available to other classes. If this point doesn't make sense, it will soon. The last part of the function that is always required is the parameter list. It's valid to leave it empty, but to get a feeling for what an arg, or argument in the parameter list, looks like, move on to the next example.

```
public void MyFunction (int i)
{
}
```

For the moment, we'll hold off on using the parameter list, but it's important to know what you're looking at later on so it doesn't come as a surprise. Parameter lists are used to pass information from outside of the function to the inside of the function. This is how classes are able to send information from one to another.

We've been passing an argument for a while now using the Debug class. The Debug member function of the Debug class takes a single argument. In Debug.Log("start"); the "start" is an argument we've been sending to the Log function. The Debug class is located in the UnityEngine library and made available because of the using UnityEngine; statement.

We'll see how all of these different parts of a function work as we get to them. Functions are versatile but require to be set up. Luckily, code is easy to build up one line at a time. It's good to know that very few people are capable of writing more than a few lines of code at a time before testing them.

To use a function, you simply enter the identifier followed by its argument list.

```
void SimpleFunction ()
{
    Debug.Log ("simple function is being called");
}
void Start ()
{
    SimpleFunction();
}
```

The placement of SimpleFunction () in the class has no effect on how it's called. For the sake of argument we can use SimpleFunction () anywhere in the class as long as it's been declared at the class scope.

```
void Start ()
{
    SimpleFunction();
}
void SimpleFunction ()
{
    Debug.Log ("simple function is being called");
}
```

Here, we've used SimpleFunction() before it was declared. You may have noticed that Debug.Log(); looks similar to our simple function. The identifier print followed by () with text inside of the parentheses is a commonly used function.

```
int a = 0;
void SetAtoThree ()
{
    a = 3;
}
void Start ()
{
    Debug.Log (a);
    SetAtoThree ();
    Debug.Log (a);
}
```

For a function to work, we need to give it some instructions. If we declare an int a and set it to 0, we'll have some data to start with. Create a new function called SetAtoThree(), and then in its code block tell it to set a to 3. If we print a in the Start () function we'll get 0, the value which a was set to in the beginning. Then the function SetAtoThree() was executed, which set a to 3, so when a is printed again its new output is 3.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_134_0.png)

## 4.6.4 More on White Space and Tabs

Tabs are used to delineate the contents of a function. So far, we've been seeing each function written with its contents tabbed to the right with a single tab.

```
void MyFunction()
{
 -> //tabbed over once
 -> int i = 0;
 -> //while statement tabbed over once as well
 -> while (i < 10) {
 -> -> //contents of the while statement tabbed twice
 -> -> print (i);
 -> -> i++;
 -> }
}
```

The contents of the function are tabbed over once. The contents of the while statement inside of the function are tabbed over twice, as indicated by the arrows. This presentation helps to clarify that the contents of the while statement are executed differently from the rest of the function.

To help understand how the previous code fragment is read by the computer, we will step through the code one line at a time. This emulates how the function is run when it's called upon. Of course, a computer does this very quickly, but it's necessary for us to understand what the computer is doing many millions, if not billions, of times faster than we can comprehend.

```
void MyFunction()
{
 //tabbed over once
 int i = 0;
//while statement tabbed over once as well
while (i < 10) {
 //contents of the while statement tabbed twice
 print (i);
 i++;
 }
}
```

**NOTE:** For a moment imagine your central processing unit (CPU) was made of gears spinning more than 2 billion times per second. The 2.4 GHz means 2,400,000,000 cycles per second. A cycle is an update of every transistor in the silicon on the chip: over 2 billion pulses of electrons running through the silicon, every second turning on and off various transistors based on your instructions. Of course, not all of these updates are dedicated to your game; many of the cycles are taken up by the operating system running Unity 3D, so performance isn't always what it should be.

The first line void MyFunction() is identified by the computer and is used to locate the code to execute. Once the function is started the contents of the code begin at the first statement. In this case we reach //tabbed over once, which is a comment and ignored by the computer.

Next we reach int i = 0;, which is a declaration and assignment of a variable that is identified as i, an identifier commonly used for integers. This declaration tells the computer to create a small place in memory for an integer value and it's told that we're going to use i to locate that data.

Following the variable declaration, we get to another comment that is also ignored by the computer. The while (i < 10) { line of code follows the comment and this opens another space in memory for some operations. This also creates a connection to the i variable to check if the while statement will execute. If i is a value less than 10 then the contents will be executed; otherwise, the contents of the while statement are ignored.

Another important character the computer finds is the opening curly brace ({) that tells it to recognize a new context for execution. The computer will read and execute each line in the while statement till it finds a closing curly brace: }. In this new context we'll return to the first curly brace until the while statement's condition is false.

Because i is less than 10, the while statement's condition is true, so we will proceed to the first line of the while statement. In this case, it's a comment that is ignored. This is followed by a print function,
