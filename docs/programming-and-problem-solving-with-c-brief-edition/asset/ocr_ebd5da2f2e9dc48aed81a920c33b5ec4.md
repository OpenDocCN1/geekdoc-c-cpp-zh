This semicolon causes an infinite loop in most cases; the compiler thinks the loop body is the null statement (the do-nothing statement composed solely of a semicolon). In a count-controlled loop, make sure the loop control variable is incremented within the loop. In a flag-controlled loop, make sure the flag eventually changes.

As always, watch for the = versus == problem in While conditions as well as in If conditions. The line

```
while (someVar = 5) // Wrong (should be ==)
```

produces an infinite loop. The value of the assignment (not relational) expression is always 5, which is interpreted as true.

+   3. Check the loop termination condition carefully and be sure that something in the loop causes it to be met. Watch closely for values that cause one iteration too many or too few (the “off-by-one-bug” syndrome).

+   4. Remember to use the get function rather than the >> operator in loops that are controlled by detection of a newline character.

+   5. Perform an algorithm walk-through to verify that all of the appropriate preconditions and postconditions occur in the right places.

+   6. Trace the execution of the loop by hand with a code walk-through. Simulate the first few passes and the last few passes very carefully to see how the loop really behaves.

+   7. Use a debugger if your system provides one. A debugger is a program that runs your program in “slow motion,” allowing you to execute one instruction at a time and to examine the contents of variables as they change. If you haven’t already done so, check whether a debugger is available on your system.

+   8. If all else fails, use debug output statements—output statements inserted into a program to help debug it. They output messages that indicate the flow of execution in the program or report the values of variables at certain points in the program. For example, if you want to know the value of variable beta at a certain point in a program, you could insert this statement:

```
cout << "beta = " << beta << endl;
```

If this output statement appears in a loop, you will get as many values of beta output as there are iterations of the body of the loop.

After you have debugged your program, you can remove the debug output statements or just precede them with // so that they’ll be treated as comments. (This practice is referred to as commenting out a piece of code.) You can remove the double slashes if you need to use the statements again.

+   9. An ounce of prevention is worth a pound of debugging. Use the checklist questions to design your loop correctly at the outset. It may seem like extra work, but it pays off in the long run.