
## 2.6.8 What We've Learned

Creating and assigning a new C# file to an object doesn't require so much work. There are plenty of ways to do this within the Unity 3D Editor. Once we add some code to the new C# file we're just a button press away from seeing our code in action. With some of the tutorials in this book, you'll be expected to create a new project, create new scripts, and assign the scripts to an object in a scene. With some of the more detailed tutorials, a completed version of the scene will be provided for you.

Amazingly enough, other professional tools for building things for Windows, Linux, or OSX all involve a similar process for creating desktop software. There's generally a lot more footwork involved with getting started. Templates, frameworks, and other IDE setup processes are required before even being able to get something to print out to a Console panel.

Learning C# with Unity 3D is one of the shortest routes from typing to execution that I can think of that has the most interactive results. The Editor itself allows you to interact with variables and values in real time. Selecting an object in the Scene editor and changing numbers in the Inspector panel allow you to have a direct connection to your code and see the changes in behavior in real time. This kind of interaction is only possible in the real-time nature of a game engine.

So far, we've gotten to do a bit of setup and preparation. Getting Unity 3D up and running is necessary, and if you've gotten stuck somewhere, make sure that you get on the internet for any solutions. Naming files and classes correctly is also necessary to get your code to work. A single spelling error can break your code and nothing will work. Also remember that the upper- and lowercase letters matter a great deal. Naming your file the same as the contained class is also important, as a mismatch will also break your code and produce errors.

Programming is a highly rewarding endeavor. Don't let a small hitch bring you down. As you accumulate knowledge, writing code will only get easier. After you've learned one programming language, it is much easier to learn another.

I hope that after you've managed to wrap your head around C#, you'll be able to take the knowledge earned here, look at other programming languages, and feel a need to learn more. If you're an artist, adding the cool tricks that programming can offer to your palette of skills will only make you richer. And I mean richer in more than just the depth of skill.

## 2.7 Leveling Up: The Journey Has Just Begun

Get ready for some new concepts. Telling computers what to do and how to do it takes a lot of work. Computers aren't very bright; they're actually downright dumb. They do exactly what you tell them to do. If you get unexpected behaviors, it is up to you to make yourself clearer.

Of course, this all involves talking to a computer in its language, something that we should be able to do part way into this book. Once we've gone through the basics, we should be able to tell the computer simple commands and get expected results.

If you feel that you've gotten to a saturation point while reading this book, put this book aside for a bit and practice some of the concepts you've just learned. If you feel that you've explored all you can on your own, it is time to come back and pick up where you left off.

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

## First Steps: Just Getting Started

This section will cover many basic terms and some of the basic ideas behind writing code. C# is among the many programming languages which share words and concepts to convey instructions to the computer. Once we get through the first few chapters you'll be introduced to some more of the basics which are directly related to reading and writing code.

Before we can get to that, we'll need to cover some terms and concepts that hold true for many different programming languages, not just C#. The methods and systems that allow converting words into executable code require strict rules.

When writing English or chatting online we tend to ignore formatting and punctuation. The brevity allows for faster communication; though only because as humans have learned many new words and can use context to better interpret the contractions and acronyms in the written form of English used online or in text messages. Computers aren't so smart as to be able to interpret intent precisely.

Unity 3D is a 3D game engine. By 3D we mean three dimensions, which means we have an x, y, and z coordinate space. 2D or two-dimensional game engines like Game Maker only use x and y. This is the difference between a cube and a square. One has depth to each shape and the other does not.

Later, we will be working with three-dimensional vectors. Unity 3D uses Euclidean vectors to describe where objects are positioned in a 3D scene. When a position is described in terms of x = 1, y = 2, and z = 3, you should understand that this describes a position in 3D space. Unity 3D isn't limited to 3D space. Plenty of games use the x and y coordinates to make plenty of 2D games, but Unity 3D is by default a 3D game engine.

### 3.1 What Will Be Covered in This Chapter

We'll go over the specifics of the most basic concepts behind the C# programming language. C# has a great deal in common with other programming languages, so much of the knowledge here is transferable to many other programming languages. To get started on our journey toward an understanding of C#, we'll investigate the following:

- Tokens, the smallest elements of C#
- How statements give tokens meaning
- Keywords in C# with specific meaning
- How to use white space and proper formatting
- How statements are grouped together into a code block
- How classes are organized and what they're used for
- What a variable is and how it's used
- Types and how they behave when converted between one another
- Commenting on code and leaving messages to yourself and others within the code

Each section of this chapter will cover each new term in detail with some examples. There is a lot of vocabulary to learn. If you speak to a programmer, it may sound like they're speaking in a different language. The words they use have specific meaning in relation to programming. To continue through the rest of the book you'll need to learn what these new words mean in relation to writing code.

## 3.2 Review

In Chapter 2 we looked at what code looks like. Before going too much further, we want to make sure that we are able to open each of the different projects in Unity 3D to follow along.

Near the start of Chapter 2 you may have created a new GitHub account. In GitHub a fork of the book’s repo was created to your account. From the fork the contents were pulled to your computer.

Your fork of the repo is visible to the public. You’re the only one with access rights to make changes to your fork. If you discover a typo or any errors or “bugs,” feel free to post a comment on the original repo.

If you didn’t create a GitHub account and just downloaded a zip of the contents, that’s fine too. Just be aware that there are a few chapters covering Git which you should still look at, since Git is indispensable even if you’re not using it right now.

Before continuing you should be able to run Unity 3D, create and open C# files, and attach and remove the C# files to an object in a scene. You should also have the BookContents repo on your computer. Once all of this is done, you should be able to open a project from any of the chapters, then open a scene from the project. Finally, test the scene with the Play-in-Editor button and read the output in the Console window.

Double check by opening the BookContents/Chapters/Chapter2 project. Open the Sample Scene and press the Play-In-Editor button to make sure you’ve got everything working by looking for the output in the Console window.

![](img/c2d973d966e3bd0374c67db0671bafd0_72_0.png)

If any of this seems unfamiliar, go back and review Chapter 2; we’ll be doing quite a lot here which depends on your being able to move objects and create and edit C# files. It’s time to get into what code is, so keep calm and carry on!

### 3.2.1 Submitting Changes to Git

To make the most of Git you’ll want to make some changes to files and submit them for safe keeping. At the root of BookContents is a README.md or markdown file. This is basically a text file with some clever formatting. Open this with Visual Studio and add in some information.

```
README.md
1 # This is My version of the README
2
3 Make sure to personalize it with your own welcome message!
```

In the first line I’ve added the above two lines. Make sure you’re more original than I am with your welcome message. Once you’re done with your welcome message open Git Bash. Enter the following command:
