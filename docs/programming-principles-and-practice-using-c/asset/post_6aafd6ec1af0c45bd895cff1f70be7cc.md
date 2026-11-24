
Often, making an estimate involves coming up with estimates of data that are needed for a proper calculation, but that we don't yet have. Imagine you have to test a program that estimates driving times between cities. Is a driving time of 15 hours and 33 minutes plausible for New York City to Denver? From London to Nice? Why or why not? What data do you have to “guess” to answer these questions? Often, a quick web search can be most helpful. For example, 2000 miles is not a bad guess on the road distance from New York City to Denver, and it would be hard (and illegal) to maintain an average speed of 130 mi/hr, so 15 hours is not plausible (15*130 is just a bit less than 2000). You can check: we overestimated both the distance and the average speed, but for a check of plausibility we don't have to be exactly right; we just have to guess well enough.

## TRY THIS

Estimate those driving times. Also, estimate the corresponding flight times (using ordinary commercial air travel). Then, try to verify your estimates by using appropriate sources, such as maps and timetables. We’d use online sources.

## 5.9 Debugging

When you have written (drafted?) a program, it’ll have errors. Small programs do occasionally compile and run correctly the first time you try. But if that happens for anything but a completely trivial program, you should at first be very, very suspicious. If it really did run correctly the first time, go tell your friends and celebrate – because this won’t happen every year.

So, when you have written some code, you have to find and remove the errors. That process is usually called *debugging* and the errors *bugs*. The term *bug* is often claimed to have originated from a hardware failure caused by insects in the electronics in the days when computers were racks of vacuum tubes and relays in filling rooms. Several people have been credited with the discovery and the application of the word *bug* to errors in software. The most famous of those is Grace Murray Hopper, the inventor of the COBOL programming language (§22.2.2). Whoever invented the term more than 50 years ago, *bug* is evocative and ubiquitous. The activity of deliberately searching for errors and removing them is called *debugging*.

Debugging works roughly like this:

- 1. Get the program to compile.
- 2. Get the program to link.
- 3. Get the program to do what it is supposed to do.

Basically, we go through this sequence again and again: hundreds of times, thousands of times, again and again for years for really large programs. Each time something doesn't work we have to find what caused the problem and fix it. I consider debugging the most tedious and time-wasting aspect of programming and will go to great lengths through design and programming to minimize the amount of time spent hunting for bugs. Others find that hunt thrilling and the essence of programming – it can be as addictive as any video game and keep a programmer glued to the terminal for days and nights (I can vouch for that from personal experience also).

Here is how not to debug:

```
while (the program doesn't appear to work) { // pseudo code
    Randomly look through the program for something that "looks odd"
    Change it to look better
}
```

Why do we bother to mention this? It's obviously a poor algorithm with little guarantee of success. Unfortunately, that description is only a slight caricature of what many people find themselves doing late at night when feeling particularly lost and clueless, having tried "everything else."

The key question in debugging is

*How would I know if the program actually worked correctly?*

If you can't answer that question, you are in for a long and tedious debug session, and most likely your users are in for some frustration. We keep returning to this point because anything that helps answer that question minimizes debugging and helps produce correct and maintainable programs. Basically, we'd like to design our programs so that bugs have nowhere to hide. That's typically too much to ask for, but we aim to structure programs to minimize the chance of error and maximize the chance of finding the errors that do creep in.

### 5.9.1 Practical debug advice

Start thinking about debugging before you write the first line of code. Once you have a lot of code written it's too late to try to simplify debugging.

Decide how to report errors: "Use error() and catch exception in main()" will be your default answer in this book.

Make the program easy to read so that you have a chance of spotting the bugs:

- Comment your code well. That doesn't simply mean "Add a lot of comments." You don't say in English what is better said in code. Rather, you say in the comments – as clearly and briefly as you can – what can't be said clearly in code:
  - The name of the program
  - The purpose of the program
  - Who wrote this code and when
  - Version numbers
  - What complicated code fragments are supposed to do
  - What the general design ideas are
  - How the source code is organized
  - What assumptions are made about inputs
  - What parts of the code are still missing and what cases are still not handled

- Use meaningful names.
  - That doesn't simply mean “Use long names.”

- Use a consistent layout of code.
  - Your IDE tries to help, but it can’t do everything and you are the one responsible.
  - The style used in this book is a reasonable starting point.

- Break code into small functions, each expressing a logical action.
  - Try to avoid functions longer than a page or two; most functions will be much shorter.

- Avoid complicated code sequences.
  - Try to avoid nested loops, nested if-statements, complicated conditions, etc. Unfortunately, you sometimes need those, but remember that complicated code is where bugs can most easily hide.

- Use library facilities rather than your own code when you can.
  - A library is likely to be better thought out and better tested than what you could produce as an alternative while busily solving your main problem.

This is pretty abstract just now, but we’ll show you example after example as we go along.

Get the program to compile. Obviously, your compiler is your best help here. Its error messages are usually helpful – even if we always wish for better ones – and, unless you are a real expert, assume that the compiler is always right; if you are a real expert, this book wasn’t written for you. Occasionally, you will feel that

![](img/49d35ebf4730bbc1eb58f55e21a5a5d7_187_0.png)

the rules the compiler enforces are stupid and unnecessary (they rarely are) and that things could and ought to be simpler (indeed, but they are not). However, as they say, “a poor craftsman blames his tools.” A good craftsman knows the strengths and weaknesses of his tools and adjusts his work accordingly. Here are some common compile-time errors:

- Is every string literal terminated?

  ```cpp
  cout << "Hello, << name << '\n';
  // oops!
  ```

- Is every character literal terminated?

  ```cpp
  cout << "Hello, " << name << '\n';
  // oops!
  ```

- Is every block terminated?

  ```cpp
  int f(int a)
  {
   if (a<0) { /* do something * / else { /* do something else * / }
   }
  // oops!
  ```

- Is every set of parentheses matched?

  ```cpp
  if (a<=0) // oops!
   x = f(y);
  ```

The compiler generally reports this kind of error “late”; it doesn’t know you meant to type a closing parenthesis after the 0.

- Is every name declared?
  - Did you include needed headers (for now, #include "std_lib_facilities.h")?
  - Is every name declared before it’s used?
  - Did you spell all names correctly?

  ```cpp
  int count; /* ... */ ++Count; // oops!
  char ch; /* ... */ cin>>c; // double oops!
  ```

- Did you terminate each expression statement with a semicolon?

  ```cpp
  x = sqrt(y)+2 // oops!
  z = x+3;
  ```

We present more examples in this chapter’s drills. Also, keep in mind the classification of errors from §5.2.

After the program compiles and links, next comes what is typically the hardest part: figuring out why the program doesn’t do what it’s supposed to. You look at the output and try to figure out how your code could have produced that. Actually,
