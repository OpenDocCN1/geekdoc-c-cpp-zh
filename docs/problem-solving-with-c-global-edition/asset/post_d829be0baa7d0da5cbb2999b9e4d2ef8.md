
and catching the exception into separate functions. In most cases, you should include any throw statement within a function definition, list the exception in the exception specification for that function, and place the catch clause in a different function. Thus, the preferred use of the try-throw-catch triad is as illustrated here:

```cpp
void functionA() throw (MyException)
{
    .
    .
    .
    throw MyException("Maybe an argument");
    .
    .
    .
}
```

Then, in some other function (perhaps even some other function in some other file), you have

```cpp
void functionB()
{
    .
    .
    .
    try
    {
        .
        .
        .
        functionA();
        .
        .
        .
    }
    catch(MyException e)
    {
        <Handle exception.>
        .
        .
        .
    }
}
```

Moreover, even this kind of use of a throw statement should be reserved for cases in which it is unavoidable. If you can easily handle a problem in some other way, do not throw an exception. Reserve throw statements for situations in which the way the exceptional condition is handled depends on how and where the function is used. If the way that the exceptional condition is handled depends on how and where the function is invoked, then the

## When to Throw an Exception

For the most part, throw statements should be used within functions and listed in an exception specification for the function. Moreover, they should be reserved for situations in which the way the exceptional condition is handled depends on how and where the function is used. If the way that the exceptional condition is handled depends on how and where the function is invoked, then the best thing to do is to let the programmer who invokes the function handle the exception. In all other situations, it is almost always preferable to avoid throwing an exception.

best thing to do is to let the programmer who invokes the function handle the exception. In all other situations, it is almost always preferable to avoid throwing exceptions.

## PITFALL Uncaught Exceptions

Every exception that is thrown by your code should be caught someplace in your code. If an exception is thrown but not caught anywhere, your program will end.

## PITFALL Nested try-catch Blocks

You can place a try block and following catch blocks inside a larger try block or inside a larger catch block. In rare cases, this may be useful, but if you are tempted to do this, you should suspect that there is a nicer way to organize your program. It is almost always better to place the inner try-catch blocks inside a function definition and place an invocation of the function in the outer try or catch block (or maybe just eliminate one or more try blocks completely).

If you place a try block and following catch blocks inside a larger try block, and an exception is thrown in the inner try block but not caught in the inner try-catch blocks, then the exception is thrown to the outer try block for processing and might be caught there.

## PITFALL Overuse of Exceptions

Exceptions allow you to write programs whose flow of control is so involved that it is almost impossible to understand the program. Moreover, this is not hard to do. Throwing an exception allows you to transfer flow of control from anyplace in your program to almost anyplace else in your program. In the early days of programming, this sort of unrestricted flow of control was allowed via a construct known as a goto. Programming experts now agree that such unrestricted flow of control is very poor programming style. Exceptions allow you to revert to these bad old days of unrestricted flow of control. Exceptions should be used sparingly and only in certain ways. A good rule is the following: If you are tempted to include a throw statement, then think about how you might write your program or class definition without this throw statement. If you think of an alternative that produces reasonable code, then you probably do not want to include the throw statement.

### Exception Class Hierarchies

It can be very useful to define a hierarchy of exception classes. For example, you might have an ArithmeticError exception class and then define an exception class DivideByZeroError that is a derived class of ArithmeticError. Since a DivideByZeroError is an ArithmeticError, every catch block for an ArithmeticError will catch a DivideByZeroError. If you list ArithmeticError in an exception specification, then you have, in effect, also added DivideByZeroError to the exception specification, whether or not you list DivideByZeroError by name in the exception specification.

![](img/c90b04008604404dac5baf37159858ca_948_0.png)

### Testing for Available Memory

In Chapter 13, we created new dynamic variables with code such as the following:

```cpp
struct Node
{
   int data;
   Node *link;
};
typedef Node* NodePtr;
...
NodePtr pointer = new Node;
```

This works fine as long as there is sufficient memory available to create the new node. But, what happens if there is not sufficient memory? If there is not sufficient memory to create the node, then a bad_alloc exception is thrown. The type bad_alloc is part of the C++ language. You do not need to define it. Since new will throw a bad_alloc exception when there is not enough memory to create the node, you can check for running out of memory as follows:

```cpp
try
{
   NodePtr pointer = new Node;
}
catch (bad_alloc)
{
    cout << "Ran out of memory!";
}
```

Of course, you can do other things besides simply giving a warning message, but the details of what you will do will depend on your particular programming task.

## Rethrowing an Exception

It is legal to throw an exception within a catch block. In rare cases, you may want to catch an exception and then, depending on the details, decide to throw the same or a different exception for handling farther up the chain of exception-handling blocks.

## SELF-TEST EXERCISES

- 10. What happens when an exception is never caught?
- 11. Can you nest a try block inside another try block?

## CHAPTER SUMMARY

- Exception handling allows you to design and code the normal case for your program separately from the code that handles exceptional situations.
- An exception can be thrown in a try block. Alternatively, an exception can be thrown in a function definition that does not include a try block (or does not include a catch block to catch that type of exception). In this case, an invocation of the function can be placed in a try block.
- An exception is caught in a catch block.
- A try block may be followed by more than one catch block. In this case, always list the catch block for a more specific exception class before the catch block for a more general exception class.
- Do not overuse exceptions.

## Answers to Self-Test Exercises

- 1. Try block entered.
  Exception thrown with
  wait_time equal to 46
  After catch block.

- 2. Try block entered.
  Leaving try block.
  After catch block.

- 3. throw wait_time;

Note that the following is an *if* statement, not a *throw* statement, even though it contains a *throw* statement:

```cpp
if (wait_time > 30)
throw wait_time;
```

- 4. When a *throw* statement is executed, that is the end of the enclosing *try* block. No other statements in the *try* block are executed, and control passes to the following *catch* block(s). When we say control passes to the following *catch* block, we mean that the value thrown is plugged in for the *catch*-block parameter (if any), and the code in the *catch* block is executed.

```cpp
try
{
    cout << "Try block entered.";
    if (wait_time > 30)
        throw (wait_time);
    cout << "Leaving try block.";
}
```

```cpp
catch(int thrown_value)
{
    cout << "Exception thrown with\n"
    << "wait_time equal to " << thrown_value << endl;
}
```

- 7. thrown_value is the *catch*-block parameter.

- 8. Trying.
Starting sample_function.
Catching.
End of program.

- 9. Trying.
Starting sample_function.
Trying after call.
End of program.

- 10. If an exception is not caught anywhere, then your program ends.

- 11. Yes, you can have a *try* block and corresponding *catch* blocks inside another larger *try* block. However, it would probably be better to place the inner *try* and *catch* blocks in a function definition and place an invocation of the function in the larger *try* block.
