
## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 6 Intermediate: The Tricks of the Trade

The coming chapters are big, dense, and exciting. Getting into a programming language means discovering many cool tricks. The basics of most programming languages have already been covered. From here on out, you'll be learning some of the more clever systems that made the C# language elegant and concise. Rather than having long chains of if-else statements, you can use a switch statement. Rather than having a large uncontrolled nest of different variables, you can group them together in a struct. Don't worry about not making rapid progress; learning is more about the journey than it is about the goal. Of course, if you do have a goal of making a featured mobile game, then by all means, speed forth toward your goal. Just try not to skip around too much; there's much stuff that is explained for a reason.

### 6.1 What Will Be Covered in This Chapter

*The long journey begins. We're going to cover some important concepts here, including the following:*

- Classes as objects
- Class constructors
- Arrays
- Enums
- Switch statement
- Structures
- Namespaces
- More on functions
- More on inheritance
- More on type casting
- Some work on vectors
- Goto
- Out parameter
- Ref parameter
- Operator overloading

This chapter discusses a few concepts more than once, or rather, we look at different aspects of type casting, for instance, but we divide the concept over more than one chapter. In between the chapters, we cover a few other concepts that do relate back to the topic. Learning a single concept can mean taking in a few separate concepts before coming back to the original topic.

### 6.2 Review

By now you've been equipped with quite a vocabulary of terms and a useful set of tools to take care of nearly any basic task. Moving forward, you'll only extend your ability and come to grips that you've still got a long way to go. Even after years of engineering software, there's always more to learn. Even once you think you've covered a programming language, a new version is released then you need to learn more features.

Aside from learning one language, most companies will eventually toss in a task that involves learning another programming language. In a modern setting, it’s likely you’ll need to learn some of the programming languages while on the job. This might involve knowing something like Scala or PHP, yet another programming language you’ll have to learn.

Learning additional programming languages isn’t daunting as you might think. Once you know one language, it’s far easier to learn another. The keyword var is used in many other programming languages in the exact same context. It’s a keyword used to store a variable. In C#, we see `var v = "things"`, which is similar to JavaScript where `var v = "things"`.

So far, the principles that have been covered in this book are general enough such that almost every other programming language has similar concepts. Nearly all languages have conditions and operators. Most languages use tokens and white space in the same way as well.

### 6.2.1 Class Members

Classes provided by Unity 3D become accessible when you add using UnityEngine at the top of your C# code. All the classes found inside of that library have names which you can use directly in your own code. This includes Input, and all the members of Input are imported into your code.

### 6.2.1.1 A Basic Example

Follow along with the ClassMembers_Scene and the ClassMembers script found in the Chapter 6 Unity 3D project. Let’s start off with a new class that will have some functions in it. We’ve done this before by creating a new C# class in the Project panel.

```csharp
public class Members
{
    public void FirstFunction()
    {
        Debug.Log("FirstFunction");
    }
}
```

Create a new class called Members.cs because we’re going to use members of the Members class. Then we’ll add public void FirstFunction() with Debug.Log("First Function"); to print to the Console panel when it’s invoked.

There are two classifications for the stuff that classes are made of: data members and function members. As you might imagine, function members are the lines of code that execute and run logic on data. Data members are the variables that are accessible within the class.

In our Example class we’ve been abusing a lot, we’ll add in the following line to the Start() function:

```csharp
void Start()
{
    Members m = new Members();
}
```

This creates what’s called an instance. We’re assigning the identifier m to being a new copy or instance of the Members class. The keyword new is used to create new instances. Members(); is used to tell the new keyword what class we’re using. It seems like we’re using the class as a function, and to a limited extent we are, but we’ll have to leave those details for Section 6.3.3.1.

The m variable that is an instance of the Members class is now a thing we can use in the function. When we use m, we can access its members.

```
28 | void Start()
29 | {
30 | Members m = new Members();
31 | m.
32 | }

void Members.FirstFunction()
34 | {
35 | }
```

Type "m." and a new pop-up will appear in Visual Studio showing a list of things that m can do. FirstFunction, as well as a few other items, is in the list. These other items were things that Object was able to do. Accessing the different functions within a class is a simple matter of using the dot operator.

```csharp
void Start()
{
    Members m = new Members();
    m.FirstFunction();
}
```

Finish off the m. by adding FirstFunction(); Running the script when it's attached to a cube or something in the scene will produce the following Console output. Objects and its members have many uses; though, this might not be clear from this one example.

![](img/c2d973d966e3bd0374c67db0671bafd0_301_0.png)

### 6.2.1.2 Thinking Like a Programmer

A peek into a programmer's thinking process reveals a step-by-step process of evaluating a situation and finding a solution for each step. The plan begins with an overall goal but finding the small incremental steps to reach the goal are just as important.

Gathering data and then doing something with the data follows. Then logic takes the front seat in this case, as the programmer needs to not only investigate each function, he or she must use but also clean up the thinking process as he or she writes code.

Intuition and deduction are a huge part of programming. The programmer needs to guess what sort of functions he or she should be looking for. With each new development environment, the programmer needs to learn the software's application programming interface, the interface between you (the programmer) and the application you're working with, in this case, Unity 3D.

At this point, we have some basic tools to do something interesting with our game scene. However, to make a game, we're going to read input from the keyboard, mouse, and any other input device that the player might want to use. An appropriate place to start would be looking up the word "input" in the Solution Explorer in Visual Studio.

Dig into the UnityEngine.dll and expand the UnityEngine library. You should find an Input class that looks very promising. From here, we can start hunting for a function inside of input that might be useful for us. At this point, I should mention that programmers all seem to use a unique vocabulary.

The words “Get” and “Set” are often used by programmers for getting and setting values. For getting a keyboard command, we should look for a function that gets things for us. We can find “GetKey” in the numerous functions found in Input.

```
public static bool GetKey (string name) ...
public static bool GetKey (KeyCode key) ...
public static bool GetKeyDown (string name) ...
public static bool GetKeyDown (KeyCode key) ...
public static bool GetKeyUp (string name) ...
public static bool GetKeyUp (KeyCode key) ...
```

There seems to be a string name and KeyCode key for each one of the functions. We did mention that reusing names for things means erasing a previously used name. However, this doesn’t always hold true. In the case of functions, when you duplicate a name, you’re allowed to share the name, as long as you do something different with the arguments found in parentheses. This is called overloading, and we’ll learn more about that in Section 6.13.1. It’s just good to know what you’re looking at so you don’t get too lost.

So now that we’ve found something that looks useful, how do we use it? The “GetKey” function looks like its public function, which is good. Functions with keyword public are functions that we’re allowed to use.

The context when using the dot operator in numbers changes an int to a double or float if you add in an f at the end of the number. When you add the dot operator after the name of a class found in UnityEngine, you’re asking to gain access to a class member. In this case, we found GetKey inside of Input, so talk to that function we use the dot operator after Input to get to that function.

There were two GetKey functions. The first had “KeyCode key” and the second had “string name” written in the arguments for the function. This means we have two options we can use. When you add the first parenthesis, MonoDevelop pops up some helpers.

![](img/c2d973d966e3bd0374c67db0671bafd0_302_0.png)

These help you fill in the blanks. There are many KeyCode options to choose from. You can see them all by scrolling through the pop-up. I picked the KeyCode.A. To test this out, I’m guessing that pressing the A key on the keyboard is going to change something. In the Example.cs file, add in the following:

```csharp
bool AKey = Input.GetKey(KeyCode.A);
Debug.Log(AKey);
```

We’re setting the bool AKey to this function; why a bool and why even do this? Remember that the function was designated as a public static bool. The last word is the reason why we’re using a bool AKey. The variable type we’re setting matches the return type of the function.
