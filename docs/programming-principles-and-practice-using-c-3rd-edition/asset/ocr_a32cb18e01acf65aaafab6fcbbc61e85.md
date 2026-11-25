# ## 5.1 A problem

Writing a program starts with a problem; that is, you have a problem that you'd like a program to help solve. Understanding that problem is key to a good program. After all, a program that solves the wrong problem is likely to be of little use to you, however elegant it may be. There are happy accidents when a problem just happens to be useful for something for which it was never intended, but let's not rely on such rare luck. What we want is a program that simply and cleanly solves the problem we decided to solve.

+   - Illustrates design and programming techniques
+   - Gives us a chance to explore the kinds of decisions that a programmer must make and the considerations that go into such decisions
+   - Doesn't require too many new programming language constructs
+   - Is complicated enough to require thought about its design
+   - Allows for many variations in its solution
+   - Solves an easily understood problem
+   - Solves a problem that's worth solving
+   - Has a solution that is small enough to completely present and completely comprehend

We chose “Get the computer to do ordinary arithmetic on expressions we type in”; that is, we want to write a simple calculator. Such programs are clearly useful; every personal computer and modern phone comes with such a program.

For example, if you enter

```
2+3*1+4
```

the program should respond

```
14.4
```

Unfortunately, such a calculator program doesn’t give us anything we don’t already have available on our computer, but that would be too much to ask from a first program.

# ## 5.2 Thinking about the problem

So how do we start? Basically, think a bit about the problem and how to solve it. First think about what the program should do and how you’d like to interact with it. Later, you can think about how the program could be written to do that. Try writing down a brief sketch of an idea for a solution and see what’s wrong with that first idea. Maybe discuss the problem and how to solve it with a friend. Trying to explain something to a friend is a marvelous way of figuring out what’s wrong with ideas, even better than writing them down; paper (or a computer) doesn’t talk back at you and challenge your assumptions. Ideally, design isn’t a lonely activity.

Unfortunately, there isn’t a general strategy for problem solving that works for all people and all problems. There are whole books that claim to help you be better at problem solving and another huge branch of literature that deals with program design. We won’t go there. Instead, we’ll present a page’s worth of suggestions for a strategy for the kind of smaller problems an individual might face. After that, we’ll quickly proceed to try out these suggestions on our tiny calculator problem.