
![](img/fb68fc7f519114935722abdf18d4401f_53_0.png)

Figure 1-17: The Inspector window

You may also notice a tick box, in the Inspector window, to the left of the name of the object, that can be used to temporarily deactivate (and consequently reactivate) the object. This can be useful when you would like to temporarily remove an object from the scene without having to recreate it.

As we will see later, there are many types of components that can be added to an object to enhance it, including physics properties (to enhance how an object will behave realistically following the laws of physics), rendering (to enhance its appearance), or collision (to refine how it will detect collisions with other objects). For example, the default component Transform includes the position, rotation, and scale attributes of the object selected.

The attributes, while important, will be covered in later sections.

As we will see later, a scene can be edited and played. However, if we try to modify the attributes of an object while the game is playing, these will not be saved. In other words, for modifications to be saved in the scene, they have to be made while the game is stopped (i.e., not played).

## The console view

As seen previously, the console window will display messages from Unity, related to possible errors and warnings in your code that may prevent the game from playing, or messages that you can print through your own code (e.g., for debugging purposes).

![](img/fb68fc7f519114935722abdf18d4401f_54_0.png)

## The asset store window

This window, which is not displayed by default, connects you to the Asset Store, an online repository and marketplace where you can search for and find free or premium assets for your game. This window can be accessed through the main menu (i.e., Window | Asset Store or by using the corresponding shortcut) and will be displayed in your default browser.

![](img/fb68fc7f519114935722abdf18d4401f_54_1.png)

Figure 1-18: The Asset Store view

## Level roundup

## Summary

In this chapter, we have become familiar with the different views and windows available in Unity. We also looked at how to navigate through scenes and how to change the layout of our working environment. In the next chapter, we will harness these skills to be able to create and navigate through our own 3D environment.

## Checklist

Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist Checklist Checklist Checklist Checklist Checklist
Checklist Checklist

## Quiz

It is now time to test your knowledge. Please specify whether the following statements are TRUE or FALSE. The answers are available at the end of the book.

- The shortcut to open the Console window is CTRL + 1.
- The shortcut to open the Project window is CTRL + 2.
- The shortcut to open the Hierarchy window is CTRL + 4.
- The Console window can display all the objects included in your scene.
- The Project window can display messages or errors from your code.
- Once an asset has been downloaded in the scene, it is not available in other scenes within the same project.
- Once an object has been deactivated (i.e., using the tick box in the Inspector, it will be deleted from your project forever.
- To make some objects children of other objects, you can select the option:
  GameObject | Create
- Unity is using a right-hand coordinate system.
- Help on Unity is only available online (i.e., you need to be connected to the Internet to access it).

## Introduction to C# programming

In this section, we will go through an introduction to C# programming and look at key aspects that you will need for your games, including:

- C# Syntax.
- Variable types and scope.
- Useful coding structures (e.g., loops or conditional statements).

So, after completing this chapter, you will be able to:

- Understand key concepts related to C# programming.
- Understand the concepts of variables and methods.
- Create a Flappy Bird game based on the concepts covered in this chapter.

The code solutions for this chapter are included in the resource pack that you can download by following the instructions included in the section entitled and Resources for this

### Introduction

When you are using scripting in Unity, you are communicating with the Game Engine and asking it to perform actions. To communicate with the system, you are using a language or a set of words bound by a syntax that the computer and you know. This language consists of keywords, key phrases, and a syntax that ensures that the instructions are written and (more importantly) understood properly.

In computer science, this language needs to be exact, precise, unambiguous, and with a correct syntax. In other words, it needs to be

When writing C# code, you will be following a syntax; this syntax will consist in a set of rules that will make it possible for you to communicate with Unity clearly and unambiguously. In addition to its syntax, C# also uses classes, and your C# scripts will, by default, be saved as classes.

In the next section, we will learn how to use this syntax. If you have already coded in JavaScript, some of the information provided in the rest of this chapter may look familiar and this prior exposure to JavaScript will definitely help you. This being said, UnityScript and C#, despite some relative similarities, are quite different in many aspects; for example, in C#, variables and functions are declared differently.

When scripting in C#, you will be using a specific syntax to communicate with Unity; this syntax will be made of sentences that will be used to convey information on what you would like the computer to do; these sentences or statements will include a combination of keywords, variables, methods, or events; and the next section will explain how you can confidently build these sentences together and consequently program in C#.

### Statements

When you code in C#, you need to tell the system to execute your instructions (e.g., print information) using statements. A statement is literally an order or something that you ask the system to do. For example, in the next line of code, the statement will tell Unity to print a message in the Console window:

```
print ("Hello World");
```

When writing statements, you will need to follow several rules, including the following:

The order of each statement is executed in the same order as it appears in the script. For example, in the next example, the code will print "hello" then "world"; this is because the associated statements are in that particular sequence.

```
print ("hello");
print ("world");
```

Statements are separated by semi-colons (i.e., semi-colon at the end of each statement).

Note that several statements can be added on the same line, as long as they are separated by a semi-colon.

For example, the next line of code has a correct syntax, as all of its statements are separated by a semi-colon.

Multiple spaces are ignored; however, it is good practice to add spaces around the operators or % for clarity. For example, in the next code snippet, we say that a is equal to b. You may notice that spaces have been included both before and after the operator

```
a = b;
```

Statements to be executed together (e.g., based on the same condition) can be grouped using code blocks. In C#, code blocks are symbolized by curly
