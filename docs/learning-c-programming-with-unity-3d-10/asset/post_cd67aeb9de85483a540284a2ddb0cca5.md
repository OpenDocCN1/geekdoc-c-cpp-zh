
## 1.6 Compiling: Turning Words into Computer Instruction

Once your source code is finished, it is time to compile. Compiling is the process of taking all of your source files and building bytecode. Unity 3D uses Mono, as it is a compiler to generate the bytecode, but Unity 3D does this automatically. Mono is an open-source compiler that runs on many different processors and operating systems.

The combination of central processing unit (CPU) and operating system is often called a platform. Each platform requires a unique native machine code to execute or run. Building code for each platform is called a target. Unity 3D converts the bytecode to a native machine code and can target Mac, PC, Android, and iOS. Native machine code is the set of instructions that directly talk to the CPU and operating system. Unity 3D is a simple way to generate the complex set of instructions for your computer to run. Code that talks directly to the hardware is referred to as "low-level" programming.

There are layers of software between you and the computer's hardware. When writing C# for games using Unity 3D, your code is compiled by Mono. Unity 3D then takes the bytecode from Mono and compiles for a target platform into a native machine code.

Both Unity 3D and Mono are the layers underneath your code and the computer's hardware putting you on a higher level. This is often referred to as a computer layer abstraction. That is why C# is usually considered a high-level programming language.

Programming at a lower level requires much more knowledge of memory management and a wide variety of other APIs that might include graphic cards, physics, sound, and everything else that runs a game. Writing for a layer involves an in-depth knowledge of both the layers below and above the one you're writing for. The computer hardware, such as CPU, graphics card, memory, and storage, live on the lowest level.

Above them is the basic input/output system (BIOS) and software that stores the hardware when you press the Power button. Above that is your computer's operating system and drivers that talk to the hardware. Finally, Unity 3D lives above the operating system, and then your code lives above Unity 3D. That is why we're going to use Unity 3D to write games, and not starting from scratch in raw C++. Otherwise we'll have to spend a few years learning about physics, rendering, and assembly language, or the instruction set that your CPU uses to think.

## 1.7 What We've Learned

As a result, we've figured out what C# is, and what learning how to program will require of you. If you haven't already downloaded Unity 3D from the website https://github.com/badkangaroo/UnityProjects, then do so, as the upcoming chapters will be hands-on tutorials.

Unity 3D is free; there are no fees or royalties that need to be paid to the Unity 3D developers ever. If you want to port your games to iOS or Android that will require a Unity 3D Pro license, then you'll need to pay up. Until then, the free license is all you'll need for learning and sharing your game with your peers on your computer.

## 1.8 Leveling Up

The computer systems in place today have evolved from machines with moving parts. Telling these machines what to do involved setting knobs and switches. Today, we use text organized into statements and logic.

It is difficult to imagine a time when computers were so slow that simple calculations involved waiting for clattering switches to finish moving around to produce an answer. Today, computers complete many billions of calculations in a single second. All too often we take for granted that computers rely on the same concepts and systems that were built nearly a century ago.

Understanding how computers work puts into context how we write software. It is possible to write software without this understanding, but it is harder to appreciate how it works.

## 2 Before You Begin

This book focuses on learning C# and the fundamentals involved with programming a computer language. However, it does not necessarily focus on using Unity 3D to complete a specific game. You're not required to make any purchases, since this book assumes that you're using the free version of Unity 3D.

### 2.1 What Will Be Covered in This Chapter

Since this is a light chapter, it does not focus more on the C# language. Before we get to know C#, we're going to need to make sure that you're ready with Unity 3D; otherwise you're not going to be able to follow along with the content of the rest of this book.

If you are already familiar with Unity 3D, then this chapter might be a bit of an extra review. If you think you already understand how a scene works and how to attach scripts to objects, then you can skip ahead to the next chapter.

- We'll go over where to get and how to install the Unity 3D game engine.
- We'll go over how to get around in the Unity 3D game engine editor.
- We'll look at how to read C# code.
- Finally, before moving on we'll see how to make use of C# within Unity 3D.

The chapters that discuss Unity 3D will remain focused on how the code works and interacts with software that usually includes C#. There are plenty of books that do focus on Unity 3D's game development tools. It is recommended that you also obtain some reading materials to help you learn the rest of the Unity 3D tool set.

For the tutorials in this book I'll be working in Windows. If you're running C# on a Mac, you can follow along with most of the tutorials as most of the tools will work in the same way in both operating systems. Unfortunately, some features of .NET outside of these tutorials are not supported across both platforms. Truth be told, .NET has had a wide acceptance on every operating system, so its support is quite universal.

Most of the elements of the Unity 3D tools such as particle systems, animation systems, and other components such as lighting and sound are not covered in this book. However, this book enables you to add any interactivity with those elements of the engine. By the end of this book, you should be able to intuitively know how to look up what's involved with playing a sound when the player clicks buttons or fires weapons.

We will be encountering a lot of what is called source code. Source code is the term given to the text that is entered into a file by the programmers. Samples of this code, and in many cases a complete source, are provided. A sample of source code will look like the following:

```csharp
using UnityEngine;
using System.Collections;
public class Example : MonoBehaviour {
    //Use this for initialization
    void Start () {
    }
    //Update is called once per frame
    void Update () {
    }
}
```

If the sample makes no sense at all, don't worry, after just a few chapters you'll be more comfortable looking at all of the new punctuation and formatting. Each character space and word has a special meaning. To programmers this formatting of characters is called syntax. If you've written something like HTML or even JavaScript, some of this might seem familiar.

It is important that you take care to notice the syntax—the placement of words and punctuation. Each curly brace, colon, and period is important. Forgetting a period or a semicolon will keep all of your code away from working. To help us along in our programming adventure, you'll be introduced to a new software tool called MonoDevelop that looks like the one shown below.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_33_0.png)

MonoDevelop is an open-source software that is installed along with Unity 3D. Both the free and professional versions of Unity 3D use the same version of MonoDevelop. This is commonly referred to as an integrated development environment (IDE). You could use another text editor such as Notepad, but many of the examples will require MonoDevelop for a complete understanding.

We will be spending a lot of time writing code and observing each line to interpret what each line is for. More importantly, we'll be thinking about why the code works and the alternate methods of accomplishing the same task. One important topic we'll also be looking at is how a line of code can break and how to fix it. There are many common mistakes all programmers make, which we may also get used to them early on.

Just as important we'll take a look at how the code misbehaves and what common mistakes can take place. Error messages are not a huge problem; they act as clues and inform you where you need to fix your code. You can expect a lot of errors when you first get started; in many cases, a single line may have more than one error, so there might be multiple fixes before you're able to move on.

Alternate methods are important so you know that each task you approach isn't solved with a single solution. Approaching a problem is more important than memorizing and regurgitating the same solution when you see a similar problem again. In the real world, no two situations will be exactly alike. Each time you need to solve a problem, you'll need to invent a unique solution.

Programming is a creative process that allows for any number of different methods to accomplish a single task. Each variation of code has pros and cons. Each line of code may vary depending on the programmer; in this case, you may feel differently about what code to use and why you prefer it. Always use the version which you find easier to read and understand.
