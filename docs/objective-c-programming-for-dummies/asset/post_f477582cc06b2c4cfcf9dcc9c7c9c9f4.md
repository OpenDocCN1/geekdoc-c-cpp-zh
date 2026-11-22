
- 3. Run the instructions through the compiler.

A compiler is actually just another program, albeit one that uses your instructions as data for its instructions on how to turn Objective-C into computer code.

- 4. Link the result to other precompiled modules.

As you will see, the code you write is a relatively small part of what makes up your program. The rest is made up of all the plumbing you need to run the program, open and close windows, and do all that user interface stuff. Fortunately, that code is provided for you in a form that is easy to attach (link) to your program. A linker program takes your code, identifies all the things it needs, collects all pieces (from the disk), and combines them into the executable program you see in your applications or utilities folder.

- 5. Store that output somewhere.

You usually store the output on a hard drive, but it can be anything the computer can access, like punch cards.

- 6. Run the program.

When you want to run the program (say, the user double-clicks the program icon), the operating system (Mac OS X, for example, which is also just another program) gets the program from where it’s stored and loads it into memory, and then the CPU (central processing unit) executes the instructions.

## Running a computer program

Just as you don’t need to be a weatherman to know which way the wind blows, you don’t need to be an engineer who understands the intimate details of a computer to write a world-class application.

Most people don’t find it that difficult to learn to drive a car. Although you don’t have to know everything about internal combustion engines, fuel injection, drivetrains and transmissions, you do need to know a little bit about how a car works. That means you need to know how to start it, make it go forward, make it go backward, make it stop (generally a very valuable piece of information), make it turn left or right, and so on.

In the same way, you do need to know a little bit about how computers work to have what you do to write a computer program make sense.

```c
int main(int argc, char *argv[]) {
    char *theSandwich = "I hate peanut butter and jelly";
    printf(theSandwich);
    return 0;
}
```

![](img/c8314d682c4965b9dbd970a67d5e0ed1_37_0.png)

**Figure 1-3** How programming works.

When you run a computer program, the computer does its primary work in a part of the machine you cannot see, the central processing unit (CPU), which executes the program instructions that are loaded into the computer's memory. (This is a fast, temporary form of storage that is in one of those chips you see when you look inside a computer, as opposed to persistent storage such as a disk drive, which is slower and offers permanent storage.) It requests the data it needs from memory, processes it, and writes new data back to memory millions of times every second.

But if the data is all in memory, the CPU needs to be able to find a particular instruction or piece of data. How does it do that?

The location in memory for each instruction and each piece of data is identified by an *address*, like the mailboxes in the post office or an apartment house you see in Figure 1-4 (and notice that the first address for a mailbox in your computer is always 0). But these are very small mailboxes that can hold only one piece of information at a time, referred to as a *byte*. So for all practical purposes, you can think of the smallest division of memory as a byte, with each byte being able to be addressed on its own. The good news is that if you need more mailboxes, they are yours for the taking. So if you get more than one letter a day, the number of mailboxes assigned to you will increase to hold all the letters you need them to.

A byte represents 8 binary digits, also known as *bits*. Most of the time, you'll use all 8 bits as a group, which could be the number 119 or the letter Z. You can also write code to access the individual bits independently, so those 8 bits could represent 8 flags that are either true (equal to 1) or false (equal to 0). I cover bytes in detail in Chapter 4.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_38_0.png)

## What Is Objective-C, Anyway?

Objective-C is an object-oriented programming language, which means that it was created to support a certain style of programming. Yes, I know it is hard to believe, but even things like programming have different styles, in fact a lot of them, although the two heavyweights are object-oriented and procedural. Unless you're a dyed-in-the-wool member of a particular camp, it is really unnecessary to get into that discussion here (or probably ever). But you will, I promise, intimately understand what object-oriented programming is by the time you're done with this book, and you'll probably wonder why anyone would ever want to program in any other way.

But it takes more than a language to write a program; it takes a village. So who lives in the Objective-C village? Most object-oriented development environments consist of several parts:

- An object-oriented programming language
- A runtime environment
- A framework or library of objects and functions
- A suite of development tools

This is where, for many people, things start to cloud up. You may be saying, “You mean I have to master more than the language, and what is all this stuff about runtime environment and frameworks and libraries?” The answer is yes; but not to worry. I take you slowly through each part. The following sections cover each part of the Objective-C development environment.

## Understanding programming languages

When you write a program, you write it as series of statements. Some of these statements are about data. You may allocate areas of memory to use for data in your program, as well as describe how data is structured. Other statements are really instructions for the computer to do something.

Here is an example of an Objective-C statement that adds together b and c and assigns the result to a (and you thought you’d never use all that algebra you picked up in school):

```
a = b + c;
```

Statements like these use operators (like + or ->) to tell modules (functions or objects) to do something to, or with, the data. For now, think of functions or objects as simply a packaged series of statements that perform a task. It might help to think of operators and modules as words you use to create sentences (the statements) that tell the computer what to do. Chapters 4, 5, 6, and 7 cover operators, functions, objects, and modules in detail.

When most people want to learn how to program, they usually focus on the language. I want to program in C++, for example. Or C++ is a real dog; give me Java any day. People really do become passionate about languages, and believe me, it is best to keep out of the way when an unstoppable force meets an immovable object.

What you really should keep in mind, unless computer science is your life, is that what you want to master is how to create applications. What makes that easy or difficult is not just the language, but the application development tools available to you as well.

If you want to develop iOS and Mac OS X applications, Objective-C is the language you need to take full advantage of everything both platforms have to offer. Objective-C is the dominant programming language used by developers on both platforms, and Apple stands behind it.

## Running your program in a runtime environment

One of the features of Objective-C is its runtime system. This is one of those things that gets linked into your program in Step 4 in the section “Creating a computer program,” earlier in this chapter. It acts as a kind of operating system (like the Mac OS or iOS) for an individual Objective-C program. It is this runtime system that is responsible for making some of the very powerful features of Objective-C work.

Objective-C’s runtime environment also makes it possible to use tools like Interface Builder (I explain Interface Builder in Chapters 17 and 18) to create user interfaces with a minimum of work (I’m all for that, and after you find out about Interface Builder, you will be, too).

## Using frameworks and libraries

The framework you will use is called Cocoa. It came along with Objective-C when Apple acquired NeXT in 1996 (when it was called NeXTSTEP). I have worked in many development environments in my life, and Objective-C and Cocoa are hands down my favorites.

Cocoa enables you to write applications for Mac OS X, and a version of it enables you to write applications for iOS devices, such as the iPhone, iPad, and iPod. If the operating system does the heavy lifting vis-à-vis the hardware, the framework provides all the stuff you need to make your application an application. It provides support for windows and other user-interface items as well as many of the other things that are needed in most applications. When you use Cocoa to develop your application, all you need to do is add the application’s specific functionality — the content as well as the controls and views that enable the user to access and use that content — to the Cocoa framework.
