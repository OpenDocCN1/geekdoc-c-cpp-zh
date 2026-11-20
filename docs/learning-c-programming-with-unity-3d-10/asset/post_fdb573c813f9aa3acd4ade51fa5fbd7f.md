
Here, I've created another directory in Assets called OtherScripts. Inside of this directory, I've added another OtherScope.cs file, which means that in the project as a whole, there are two OtherScope classes. As each new file is created, they're added to the global namespace. This is similar to what would happen should we define two variables with the same name in a class. Changing the name of one of the classes resolves the problem.

Going back to the MoreScope class from the beginning of the tutorial we added an OtherScope other; variable. Next we want to assign a variable within other a value. In the game scene assign the OtherScope.cs class to a new Cube GameObject before running the game. In the MoreScope's Start () function, use the following statement.

```
OtherScope other;

void Start () {
    other = (OtherScope)GameObject.FindObjectOfType (typeof (OtherScope));
    Debug.Log(other.gameObject.name);
}
```

Unity's GameObject class has a function called FindObjectOfType() that will search the scene for any object of the type we're requesting. The statement following the assignment to other is Debug.Log(other.gameObject.name), which prints the name of the gameObject that the component is attached to in the Console panel. When the game is run, we get the following output.

```
Cube
UnityEngine.Debug:Log(Object)
MoreScope.Start () (at Assets/MoreScope.cs:11)
```

This output indicates that we've correctly found and assigned the variable other to the component attached to the cube object in the scene. Now let's add some meaningful variables.

```
using UnityEngine;
using System.Collections;

public class OtherScope : MonoBehaviour
{
    public float Size;
    Vector3 mScale;
    //Use this for initialization
    void Start ()
    {
    }

    //Update is called once per frame
    void Update ()
    {
    }
}
```

In the OtherScope class, we'll create two variables, one public float named Size and a Vector3 called mScale. The "m" notation is commonly used by programmers as a short version of "my." Thus "mScale" refers to "myScale." In the Update () function of the OtherScope class, we'll add the following statements:

```
//Update is called once per frame
void Update ()
{
    mScale = new Vector3(Size, Size, Size);
    gameObject.transform.localScale = mScale;
}
```

This will set the size of the cube object's transform.localScale to the public Size variable on the x, y, and z axes. In the MoreScope class attached to the Camera, we'll add a new public variable called otherScale.

```
//Update is called once per frame
public float otherScale;
void Update ()
{
    other.Size = otherScale;
}
```

The Update () function in the MoreScope class attached to the Main Camera should look like the above code. Because the Size variable in the OtherScope class was made public, it's now accessible through the dot operator. When the scene is run, the size of the cube is controlled by the otherScale variable assigned to the Main Camera.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_184_0.png)

You can click-drag on the otherScale variable that has been exposed to the Inspector panel with the Main Camera selected. This action directly affects the size of the cube in the scene. Even though there's no visible connection between the two objects, their variables have been connected to one another through a global connection.

Accessing a variable is not the only way a class can manipulate another class. Functions can also be accessed by another class, if they've been made public.

The importance here is that both MoreScope and OtherScope could see one another. Once they can see each other, the variables inside one another are accessible if they're made public. Could it be possible to declare variables that are accessible globally?

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_185_0.png)

We could try to put a variable outside of a class. This might make it visible to any class that might want to access it. This, unfortunately, won't work. However, this doesn't mean that there are no systems that can make a variable globally accessible. However we'll have to leave off here for now. The systems that allow for globally accessible variables require some steps along the way to fully understand, so we'll get to that stuff soon enough.

### 4.13.3 What We've Learned

Defining public variables allows for interobject communication, which is one of the principles behind object oriented programming. This enables objects to communicate to one another in many unique ways. Scope and object oriented programming are related. Variable scope is related to object oriented programming. By defining and maintaining scope, you're better able to control how other objects are allowed to communicate.

When working with a team of programmers, it's important to inform all on how your code behaves. You should communicate which variables in your class are allowed to be modified by how they are defined. Making variables public informs everyone that these are the variables allowed to be altered.

By protecting them, you're able to tell others which variables they are not allowed to touch. Much of the time, it's simple to leave things public while testing and making decisions on what needs to be made public. Once you've isolated what can and cannot be altered, it's best to hide variables that shouldn't be changed by outside objects.

## 4.14 Warnings versus Errors

There are two basic events that we will encounter early on in C#. The first are errors, and then we will get to the many warnings. Compile-time errors will stop all your classes from compiling. Because one class can look at and interact with another class, we need to make sure that every class is free from errors before our code can be compiled.

Most of these compile-time errors occurs from typos or trying to do something with the code that can't be interpreted by the lexer. Most of these errors deal with syntax or type-casting errors, which will prevent the rest of the code from working, so it's best to fix these errors before moving on.

At the same time, we'll get many warnings. Some of these warnings can be considered somewhat harmless. If you declare a variable and don't do anything to either assigning something to it or use it in any way, then the lexer will decide that you're wasting resources on the variable. This produces a simple unused-variable warning.

In some cases, code can still be compiled, but there will be some minor warnings. Warnings usually inform us that we've either written unused code, or perhaps we've done something unexpected. Code with a few warnings will not stop the compilation process, but it will let us know we've done something that might not necessarily work with Unity 3D.

### 4.14.1 Warnings

The most common warning is an alert bringing to your attention a variable declaration without any use. The MonoDevelop IDE is quite good at reading your code and interpreting how it’s used. A function like the following will produce a warning:

```
void MyFunction()
{
    int j = 0;
}
```

This simply states that j is unused, which is true. Nothing is doing anything with it, so it is really necessary? Often, in an effort to write code, you’ll be gathering and preparing data for use later on. When we do this, we might forget that we created some data that might have been useful but never did anything with it.

In this case, we might do something with it later on, so it’s sometimes useful to comment it out.

```
void MyFunction()
{
    //int j = 0;
}
```

This leaves the variable around in case we need to use it, but it also clears out the warning. Most warnings don’t lead to any serious problems.

### 4.14.2 Errors

One most common error occurs when we are dealing with missing variables or incorrect types. These errors show up fairly often when we first start off writing our own functions and aren’t used to working with different data types or know how they interact.

```
float f = 1.0;
```

This is a commonly written statement that produces the following error:

> Assets/Errors.cs (32,23): error CS0664: Literal of type double cannot be implicitly converted to type ‘float’. Add suffix ‘f’ to create a literal of this type

The fix for the error is included in the error message. The message includes “Add suffix ‘f’ to create a literal of this type,” which means we need to do the following.

```
float f = 1.0f;
```

This fixes the error. Many of the error messages give a clue as to what’s going on and how to fix the error. Many of these errors show up before the game is run. These are called compile-time errors. Errors that show up while the game is running are called run-time errors.

Run-time errors are harder to track down. Often, this requires a debugging session to figure out where and why an error is happening.

### 4.14.3 Understanding the Debugger

Writing code that works is hard enough. To make sure that the code works, it’s often easier to make it readable. To understand how the code works, we often need to add in additional statements to make it easier to debug as well.

To start, we’ll want to begin with the DebuggingCode project. We haven’t covered declaration of multiple variables in one line; this is because it’s bad form, but it’s not illegal.
