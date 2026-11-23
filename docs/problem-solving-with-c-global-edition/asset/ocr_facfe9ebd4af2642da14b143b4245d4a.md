2. Try block entered.
Leaving try block.
After catch block.

3. throw wait_time;

Note that the following is an *if* statement, not a *throw* statement, even though it contains a *throw* statement:

if (wait_time > 30)
throw wait_time;

4. When a *throw* statement is executed, that is the end of the enclosing *try* block. No other statements in the *try* block are executed, and control passes to the following *catch* block(s). When we say control passes to the following *catch* block, we mean that the value thrown is plugged in for the *catch*-block parameter (if any), and the code in the *catch* block is executed.

```
try
{
    cout << "Try block entered.";
    if (wait_time > 30)
        throw (wait_time);
    cout << "Leaving try block.";
}
```

```
catch(int thrown_value)
{
    cout << "Exception thrown with\n"
    << "wait-time equal to " << thrown_value << endl;
}
```

7. thrown_value is the *catch*-block parameter.

8. Trying.
Starting sample_function.
Catching.
End of program.

9. Trying.
Starting sample_function.
Trying after call.
End of program.

10. If an exception is not caught anywhere, then your program ends.

11. Yes, you can have a *try* block and corresponding *catch* blocks inside another larger *try* block. However, it would probably be better to place the inner *try* and *catch* blocks in a function definition and place an invocation of the function in the larger *try* block.