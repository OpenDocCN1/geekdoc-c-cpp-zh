
So far we’ve created a class and we gave the class some places to store data. We’ve even used some of those variables in Unity 3D. Then we exposed some variables to the editor to update when manipulated in the Inspector panel. We also wrote a simple function to print a number, but we really didn’t get into how that worked or why the syntax looked the way it did.

To add useful behavior to our game, we’ll need to add in logic. The logic needs to process data for anything in the game to happen. To coordinate this merging of data and logic, we’ll need to write some functions.

## 4.6.1 What Are Functions?

In Chapter 3, we talked about the process of shampooing. A second look at the idea of a function is to comprehend the words _wash_, _rinse_, and _repeat_ in more depth. If you’ve never heard of the word _wash_ before then you’re probably dirty, or a computer. Computers need every word defined for them before they understand it.

```
void Wash()
{
}

void Rinse()
{
}

void Repeat()
{
}
```

On a superficial level, we’ve used the above code to define the three words used to shampoo hair. However, none of the definitions contains any actions. They define the words or identifiers, but when they’re used nothing will happen. However, the computer will be able to `Wash(); Rinse(); Repeat();` without any problems now.

In the previous chapter we wrote in `DataFields`:

```
public void PrintMyNumber()
{
    Debug.Log(myNumber);
}
```

`PrintMyNumber()` which is a simple function. Now that we can write some functions for use in Unity 3D let’s get to some real coding.

**NOTE:** Functions may look different in different programming languages, but the way they work is mostly the same. The usual pattern is taking in data and using logic to manipulate that data. Functions may also be referred to by other names, for example, methods.

The major differences come from the different ways the languages use syntax. Syntax is basically the use of spaces or tabs, operators, or keywords. In the end, all you’re doing is telling the compiler how to convert your instructions into computer-interpreted commands.

Variables and functions make up the bulk of programming. Any bit of data you want to remember is stored in a variable. Variables are manipulated by your functions. In general, when you group variables and functions together in one place, you call that a class.

In Chapter 3, we discussed a bit about writing a class starting with a declaration and the opening and closing curly braces that make up the body. Functions are written in a similar fashion.

We start with the declaration `void MyFunction`; then we add in both parentheses `( )` and the curly braces `{ }`, indicating to ourselves that we may or may not fill this in later. The first pair of parentheses `( )`, doesn't necessarily always require anything to be added. However, the curly braces `{ }`, or the body of the function, do need code added for the function to have any purpose.

When writing a new function, it's good practice to fill in the entirety of the function's layout before continuing to another task. This puts the compiler at ease, leaving a function in the form `void MyFunction` and then moving on to another function leaves the compiler confused as to what you're planning on doing.

The integrated development environment, in this case Visual Studio, is constantly reading and interpreting what you are writing, somewhat like a spell checker in a word processor. When it comes across a statement that has no conclusive form, like a variable, function, or class definition, its interpretation of the code you're writing will raise a warning or an error. Visual Studio might seem a bit fussy, but it's doing its best to help.

## 4.6.2 Unity 3D Entry Points

The Unity 3D developers provided us with MonoBehaviour which is a class that grants our C# classes to have direct access to the inner workings of the Unity 3D game scene. The MonoBehaviour class is a collection of every function and data type available to Unity 3D. We'll learn how to use these parts of Unity 3D in the following tutorials.

NOTE: It's also important to know that when learning the specifics of Unity 3D, you should be aware that these Unity 3D-specific lessons can be applied to other development environments. When you use C# with Windows or OSX, you'll be able to write applications for other operating systems for software other than Unity 3D.

Think of MonoBehaviour as a set of tools for talking to Unity 3D. Other systems have different sets of tools for making apps for other purposes. Learning how to use the other systems should be much easier after reading this book and learning how to talk to Unity 3D.

When dealing with most other C# applications, you'll need to use `Main()` as the starting point for your C# application. This is like many other development environments using C++ and C.

When Unity 3D creates a class it automatically added `void Start()` and `void Update()` to the body of the class. These two functions are called entry points. Basically, the base MonoBehaviour class has several functions, that include `Start()` and `Update()`, which are called based on events that happen when your game is running.

There are other functions that are also automatically called when MonoBehaviour is used: `Awake()`, `OnEnable()`, `Start()`, `OnApplicationPause()`, `Update()`, `FixedUpdate()`, and `LateUpdate()`; these functions are commonly called when the object is created and your game is running.

When the object is destroyed, `OnDestroy()` is called. There are also various rendering functions that can be called, but we don't need to go over them here.

To better understand what happens during each frame of the game it's best to imagine the game operating a bit like a movie. At the very beginning of the game, when the player presses Start, every actor in the scene with a script based on MonoBehaviour has its `Start()` function called.

Calling a function basically executes the lines of code that live inside of the curly braces that follow the function's declaration. Before the end of the first frame, the `Update()` functions of each script in the scene are called in no particular order.

At the beginning of the next frame, if there are no new scripts in the scene, the `Start()` functions are not called. Only `Update()` functions are called from that point on. Only if new scripts are introduced to the scene are `Start()` functions called on scripts new to the scene. If there is no code in the `Start()` function or if there is no `Start()` function in the script, then nothing happens.

To benefit from anything happening on each frame you'll need to put code into the `Update()` function. When class is first introduced into the game world you need to add code into the `Start()` function. There are several other entry points that we'll be working with. And you'll be able to make use of them all as you see fit. It's important to know that without these entry points your class will be functioning on its own.

Functions all have specific names or identifiers. So far we've seen Start() and Update(), but there are many more functions which we'll make use of throughout this book. The first function we'll make use of is the Log(); which is a function found inside of the Debug class. We'll return in a moment to how this function is used, but first we'll demonstrate how it's used.

If Debug is a class, this means that Log() is a member of Debug. The dot operator allows us to access the Log() function found in the Debug class.

```
Debug.Log("Start");
```

Inside of the Start() function add in Debug.Log("Start");, as seen in the example above. When the game is started, the class will execute the code found inside of the Start() function. This means that the Debug.Log("Start"); statement is executed.

Continuing in the Functions_Scene, click on the Play button and then click on the Console panel to bring it to the top. You should see the following lines of text in the Console panel.

![](img/c2d973d966e3bd0374c67db0671bafd0_155_0.png)

The first lines say Start, followed by UnityEngine.Debug.Log(Object), which is the expected result. If not, then double check a few different things. First check that the line of code you wrote ends with a semicolon (;) and is not left empty. Next, make sure that you're using quotes around the word: "Start".

Then, check that your spelling and case are correct: Debug and Log. Also make sure you didn't forget the dot operator (.) between Debug and Log. The punctuation matters a great deal. Missing any one of these changes the outcome of the code. Syntax is important for programming. Missing one detail breaks everything.

There are a few important things happening here, though many details left out for now. By the end of this chapter everything should be clear.

## 4.6.3 Writing a Function

A function consists of a declaration and a body. Some programmers like to call these methods, but semantics aside, a function is basically a container for a collection of statements. Let's continue with the Functions.cs script in the Chapter 4 Assets directory.

```
/*
 * function declaration   parameters
 *      |                   |
 *      |                   |
 *      |                   |
 *      |                   |
void MyFunction()
{
    // Function Body
}
```
