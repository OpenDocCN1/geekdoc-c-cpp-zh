The purpose of a drill is to establish or reinforce your practical programming skills and give you experience with programming environment tools. Typically, a drill is a sequence of modifications to a single program, “growing” it from something completely trivial to something that might be a useful part of a real program. A traditional set of exercises is designed to test your initiative, cleverness, or inventiveness. In contrast, a drill requires little invention from you. Typically, sequencing is crucial, and each individual step should be easy (or even trivial). Please don’t try to be clever and skip steps; on average that will slow you down or even confuse you.

You might think you understand everything you read and everything your Mentor or instructor told you, but repetition and practice are necessary to develop programming skills. In this regard, programming is like athletics, music, dance, or any skill-based craft. Imagine people trying to compete in any of those fields without regular practice. You know how well they would perform. Constant practice – for professionals that means lifelong constant practice – is the only way to develop and maintain a high-level practical skill.

So, never skip the drills, no matter how tempted you are; they are essential to the learning process. Just start with the first step and proceed, testing each step as you go to make sure you are doing it right.

Don’t be alarmed if you don’t understand every detail of the syntax you are using, and don’t be afraid to ask for help from instructors or friends. Keep going, do all of the drills and many of the exercises, and all will become clear in due time.

So, here is your first drill:

+   [1] Figure out how to compile and run a program on your machine. This may be a good time to get a bit of help from someone who has done that before.

+   [2] If you use an IDE, set up an empty console C++ project called `hello_world`. Otherwise, if you plan to use the command line, get a command window, figure out how to use an editor to type in your code, and see §0.3.1.

+   [3] Type in `hello_world.cpp`, exactly as specified below, save it in your practice directory (folder), and include it in your `hello_world` project.

```
import std;
int main() // C++ programs start by executing the function main
{
    std::cout << "Hello, World!"; // output "Hello, World!"
}
```

What if you don’t have an up-to-date C++ implementation that supports module std? Then, use a less elegant and less efficient technique that has worked since the early days of C: #include a header file as is explained in §7.7.2:

```
#include<iostream>
int main() // C++ programs start by executing the function main
{
    std::cout << "Hello, World!"; // output "Hello, World!"
}
```

+   [4] Compile and run the “Hello, World!” program. An IDE will have a compile-and-run button. Even something as simple as “Hello, World!” very rarely compiles and runs in a first attempt to use a new programming language or a new programming environment.