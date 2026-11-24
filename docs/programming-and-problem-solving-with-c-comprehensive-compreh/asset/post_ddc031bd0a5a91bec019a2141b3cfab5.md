
compiler can check the syntax of the call. After the compiler finishes its work, the linker finds the object code for that function and links it with your main function's object code. We do this kind of thing all the time when we invoke library functions. C++ systems supply only the object code—not the source code—for library functions like sqrt. The source code for their implementations is physically hidden from view.

One advantage of physical hiding is that it helps the programmer avoid the temptation to take advantage of any unusual features of a function's implementation. For example, suppose we want a program to read temperatures and output activities repeatedly. Knowing that the GetTemp function that reads the data doesn't perform range checking on the input value, we might be tempted to use

```
int main()
{
    int temperature;
    GetTemp(temperature);
    while (temperature == -1000)
    {
        PrintActivity(temperature);
        GetTemp(temperature);
    }
    return 0;
}
```

-1000 as a sentinel for the loop reading temperatures:

This code works fine for now, but later another programmer decides to improve GetTemp so that it checks for a valid temperature range (as it should): void GetTemp(int& temp)

```
void GetTemp(int& temp)

// This function prompts for and reads a temperature
// and checks to be sure it is between -50 and 130
{
    cout << "Enter the outside temperature (-50 through 130): ";
    cin >> temp;
    while (temp < -50 || temp > 130)     // temp is invalid.
    {
        cout << "Temperature must be"
             << " -50 through 130." << endl;
        cout << "Enter the outside temperature: ";
        cin >> temp;
    }
}
```

Unfortunately, this improvement causes main to become stuck in an infinite loop because GetTemp won't let us enter the value -1000. If the original implementation of GetTemp had been physically hidden, we would not have relied on the knowledge that it does not perform error checking.

Later in the book, you will learn how to write multifile programs and hide implementations physically. In the meantime, conscientiously avoid writing code that depends on the internal workings of a function.

## Writing Assertions as Function Documentation

We have been talking informally about preconditions and postconditions. From now on, we include preconditions and postconditions as comments to document function interfaces. Here's an example:

```
void PrintAverage(float sum,
                  int count)
// Pre: sum has been assigned and count is greater than 0
// Post: The average has been output on one line
{
    cout << "Average is " << sum / float(count) << endl;
}
```

The precondition is an assertion describing everything that the function requires to be true at the moment when the caller invokes the function. The postcondition describes the state of the program at the moment when the function finishes executing.

You can think of the precondition and the postcondition as forming a contract. The contract states that if the precondition is true at function entry, then the postcondition must be true at function exit. The caller is responsible for ensuring the precondition, and the function body must ensure the postcondition. If the caller fails to satisfy its part of the contract (the precondition), the contract is off; the function cannot guarantee that the postcondition will be true.

In the preceding example, a precondition warns the caller to make sure that sum has been assigned a meaningful value and that count is positive. If this precondition is true, the function guarantees it will satisfy the postcondition. If count isn't positive when PrintAverage is invoked, the effect of the module is undefined. (For example, if count equals 0, the postcondition surely isn't satisfied—any code that implements this module crashes!) Sometimes the caller doesn't need to satisfy any precondition before calling a function. In this case, the precondition can be written as the value true or simply omitted. In the following example, no precondition is necessary:

```
void Get2Ints(int int1, int int2)
// Post: User has been prompted to enter two integers
//         int1 is the first input value
//         int2 is the second input value
{
    cout << "Please enter two integers: " << endl;
    cin >> int1 >> int2;
}
```

## MATTERS OF STYLE

### Function Documentation

![](img/bd41361c8cd4e736eeb035c1237fbe0f_512_0.png)

Preconditions and postconditions, when well written, provide a concise but accurate description of the behavior of a function. A person reading your function should be able to see at a glance how to use the function simply by looking at its interface (the heading and the precondition and postcondition). The reader should never have to look into the function body to understand its purpose or use.

A function interface describes what the function does, not the details of how it works its magic. For this reason, the postcondition should mention (by name) each outgoing parameter and its value but should not mention any local variables. Local variables are implementation details; they are irrelevant to the module's interface.

In this book, we write pre/postconditions informally. However, some programmers use a very formal notation to express them. For example, function Get2Ints might be documented as follows:

```
// Postcondition:
// User has been prompted to enter two integers
// & int1 == first input value
// & int2 == second input value
```

Some programmers place comments next to the parameters to explain how each parameter is used and use embedded comments to indicate which of the data flow categories each parameter belongs to.

```
Print(/*In*/ float val, // Value to be printed
      /*In/out*/ int count) // Number of lines printed so far
```

To write a postcondition that refers to parameter values that existed at the moment the function was invoked, you can attach the symbol @entry to the end of the variable name. An example of the use of this notation follows. The Swap function exchanges, or swaps, the contents of its two parameters.

```
void Swap(/*In/out*/ int& firstInt,
          /*In/out*/ int& secondInt)
//Precondition:
// firstInt and secondInt are assigned
//Postcondition:
// firstInt == secondInt@entry
// & secondInt == firstInt@entry
{
  int temporaryInt;
  temporaryInt = firstInt;
  firstInt = secondInt;
  secondInt = temporaryInt;
}
```

![](img/bd41361c8cd4e736eeb035c1237fbe0f_513_0.png)

## QUICK CHECK

- 8.4.1 Why does C++ mostly allow only variables to be passed as an argument to a reference parameter? (p. 371)
- 8.4.2 Why is it important for a programmer to not only make sure that the argument list and parameter list match up syntactically but also semantically? (p. 372)
- 8.4.3 Which character do we use to indicate a reference parameter, and where does it appear in the parameter's declaration? (pp. 361-365)
- 8.4.4 Where do arguments appear, and where do parameters appear? (pp. 361-366)
- 8.4.5 You are writing a function to return the first name from a string containing a full name. How many parameters does the function have, and which of them are reference parameters and which are value parameters? (pp. 361-366)
- 8.4.6 Which kind of parameter would you use for an incoming value from an argument? For an outgoing value? For a value that comes in, is changed, and returns to the argument? (pp. 361-366)

## Problem-Solving Case Study

### Lawn Care Company Billing

PROBLEM: A lawn care company has hired you to write a program to help with monthly billing. The company works for each client several times a month. Customers are billed by the number of hours spent on each job. The monthly record for a client consists of a sheet with the client's name, address, and a series of times in hours and minutes. Your program will read this information from a file, print a bill for each client, and output the monthly total and average of the time and charges for the company.

INPUT: A file contains a series of client records. Each client record begins with the customer's name and address. On the following line is a number indicating how many jobs were done for the
