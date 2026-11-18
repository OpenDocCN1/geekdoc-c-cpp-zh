```
13 if (debugging)
14 {
15   dump_variables();
16 }
```

into the statement:

```
// Nothing
```

Now let's look at the number of times debugging is used. It's initialized on line 11 and used on line 13. Line 13 is optimized out, so debugging is never used. If a variable is never used, it can be optimized out.

The result is an optimized program that looks like:

```
9 void do_work()
10 {
11   // Declaration optimized out
12 }
13
14 // Block optimized out
15 //
16 // End of block that was removed
17 // Do real work
18 }
```

Now our programmer wanted to use the debugging variable to help him debug things. The trouble is there is no debugging variable after optimization.

The problem is that C++ didn't know that the programmer was going to use magic (a debugger) to change variables behind its back. If you plan on doing something like this, you must tell the compiler. This is done by declaring the debugging variable volatile.

```
static volatile int debugging = 0;
```

The "volatile" keyword tells C++, "Something strange such as an interrupt routine, a debugger command, or something else may change this variable behind your back. You can make no assumptions about its value."

# Answer 85: The printf statement:

```
11 printf("The answer is %d\n");
```

tells C to print an integer, but fails to supply one. The printf function doesn't know this, so it will take the next number off the stack (some random number) and print it.

What the programmer should have written is:

```
printf("The answer is %d\n", answer);
```