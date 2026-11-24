The precondition is an assertion describing everything that the function requires to be true at the moment when the caller invokes the function. The postcondition describes the state of the program at the moment when the function finishes executing.

You can think of the precondition and the postcondition as forming a contract. The contract states that if the precondition is true at function entry, then the postcondition must be true at function exit. The caller is responsible for ensuring the precondition, and the function body must ensure the postcondition. If the caller fails to satisfy its part of the contract (the precondition), the contract is off, the function cannot guarantee that the postcondition will be true.

In the preceding example, the precondition warns the caller to make sure that sum has been assigned a meaningful value and that count is positive. If this precondition is true, the function guarantees it will satisfy the postcondition. If count isn't positive when PrintAverage is invoked, the effect of the module is undefined. (For example, if count equals 0, the postcondition surely isn't satisfied—any code that implements this module crashes!)

Sometimes the caller doesn't need to satisfy any precondition before calling a function. In this case, the precondition can be written as the value true or simply omitted. In the following example, no precondition is necessary:

```
void Get2Ints(int& int1,
             int& int2)
// Post: User has been prompted to enter two integers
//       int1 is the first input value
//       int2 is the second input value
{
    cout << "Please enter two integers: " << endl;
    cin >> int1 >> int2;
}
```

# MATTERS OF STYLE Function Documentation

Preconditions and postconditions, when well written, provide a concise but accurate description of the behavior of a function. A person reading your function should be able to see at a glance how to use the function simply by looking at its interface (the heading and the precondition and postcondition). The reader should never have to look into the function body to understand its purpose or use.

A function interface describes what the function does, not the details of how it works its magic. For this reason, the postcondition should mention (by name) each outgoing parameter and its value but should not mention any local variables. Local variables are implementation details; they are irrelevant to the module's interface.

In this book, we write preconditions informally. However, some programmers use a very formal notation to express them. For example, function Get2Ints might be documented as follows:

```
// Postcondition:
// User has been prompted to enter two integers
// & int1 == first input value
// & int2 == second input value
```

![](bbox=[0.57, 0.56, 0.82, 0.73])