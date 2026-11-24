
```cpp
DeterminePayment(loanAmount, monthlyInterest,
    numberOfPayments, payment);
totalInterest = payment * numberOfPayments - loanAmount;
PrintResults(loanAmount, monthlyInterest, numberOfPayments,
    payment, totalInterest);
GetLoanAmt(loanAmount);
}

return 0;
}

//************************************************************

void GetLoanAmt(float& loanAmount)
{
    cout << "Input loan amount. "
        << "A negative loan amount ends the processing."
        << endl;
    cin >> loanAmount;
}

//************************************************************

void GetRest(float& monthlyInterest, int& numberOfYears)
{
    GetInterest(monthlyInterest);
    cout << "Enter the number of years of the loan." << endl;
    cin >> numberOfYears;
}

//************************************************************

void GetInterest(float& monthlyInterest)
{
    float yearlyInterest;    // Local variable
    cout << "Input interest rate. "
        << "An interest rate of less than 0.25 is assumed "
        << " to be a decimal rather than a percent." << endl;
    cin >> yearlyInterest;
    if (yearlyInterest >= 0.25)    // Assume percent entered
        yearlyInterest = yearlyInterest / 100.0;
    monthlyInterest = yearlyInterest / 12;
}

//************************************************************

void DeterminePayment(float loanAmount, float monthlyInterest,
    int numberOfPayments, float& payment)
{
    using namespace std;
    payment = (loanAmount + pow(1 + monthlyInterest, numberOfPayments)
        * monthlyInterest) /
        (pow(1 + monthlyInterest, numberOfPayments) - 1);
}
//**********************************************
void PrintResults(float loanAmount, float yearlyInterest,
    int numberOfPayments, float payment,
    float totalInterest)
{
    cout << fixed << "Loan amount: " << setprecision(2)
        << loanAmount << endl << "Interest rate: "
        << setprecision(4) << yearlyInterest * 100.0 << "%" << endl
        << "Number of payments: " << numberOfPayments << endl;
    cout << fixed << "Monthly payments: " << setprecision(2)
        << payment << endl;
    cout << fixed << "Total Interest: " << setprecision(2)
        << (payment * numberOfPayments - loanAmount) << endl;
}
```

Sample output:

![](img/bd41361c8cd4e736eeb035c1237fbe0f_506_0.png)

## THEORETICAL FOUNDATIONS

### Argument-Passing Mechanisms

There are two major ways of passing arguments to and from subprograms. C++ supports both mechanisms. Some languages, such as Java, support just one.

C++ reference parameters employ a mechanism called pass by address or pass by location, in which a memory address is passed to the function. Another name for this technique is pass by reference, so called because the function can refer directly to the caller's variable that is specified in the argument list.

C++ value parameters are an example of the pass by value mechanism. The function receives a copy of the value of the caller's argument. Passing by value can be less efficient than passing by address because the value of an argument may occupy many memory locations (as we see in Chapter 11), whereas an address usually occupies only a single location. For the simple data types **int, char, bool, and float**, the efficiency of either mechanism is about the same. Java supports only pass by value, although many of its data types are represented by an address that references the actual information, so in practice it passes arguments with efficiency comparable to C++.

A third method of passing arguments is called pass by name. With this mechanism, the argument is passed to the function as a character string that must be interpreted by special run-time support software called a thunk. Passing by name is less efficient than the other two argument-passing mechanisms. It is supported by the older ALGOL and LISP programming languages, but not by C++. More recently, a research language called Haskell has implemented a variation of pass by name, called pass by need, which remembers the interpretation of the string between calls so that subsequent calls can be more efficient.

There are two different ways of matching arguments with parameters, although C++ supports only one of them. Most programming languages (C++ among them) match arguments and parameters based on their relative positions in the argument and parameter lists. This technique is called positional matching, relative matching, or implicit matching. A few languages, such as Ada, also support explicit or named matching. In explicit matching, the argument list specifies the name of the parameter to be associated with each argument. Explicit matching allows arguments to be written in any order in the function call. The real advantage is that each call documents precisely which values are being passed to which parameters.

### Using Expressions with Parameters

Only a variable should be passed as an argument to a reference parameter because a function can assign a new value to the argument.5 (In contrast, an arbitrarily complicated expression can be passed to a value parameter.) Suppose that we have a function with the following heading:

```
void DoThis(float val, int& count) // Value parameter
// Reference parameter
```

Then the following function calls are all valid:

```
DoThis(someFloat, someInt);
DoThis(9.83, intCounter);
DoThis(4.9 * sqrt(y), myInt);
```

In the DoThis function, the first parameter is a value parameter, so any expression is allowed as the argument. The second parameter is a reference parameter, so the argument *must* be a variable name. The statement DoThis(y, 3); generates a compile-time error because the second argument isn't a variable name. Earlier we said the syntax template for an argument list is

### ArgumentList

![](img/bd41361c8cd4e736eeb035c1237fbe0f_508_0.png)

Keep in mind, however, that Expression is restricted to a variable name if the corresponding parameter is a reference parameter.

The following table summarizes the appropriate forms of arguments.

| Parameter | Argument |
|---|---|
| Value parameter | A variable, constant, or arbitrary expression (type coercion may take place) |
| Reference parameter (&) | A variable *only*, of exactly the same data type as the parameter |

### A Last Word of Caution About Argument and Parameter Lists

It is the programmer's responsibility to make sure that the argument list and parameter list match up semantically as well as syntactically. For example, suppose we had written the modification to the **LoanCalculator** program as follows. Can you spot the error?

```
int main()
{
.
.
.
GetRest(monthlyInterest, numberOfYears);
numberOfPayments = numberOfYears * 12;
DeterminePayment(monthlyInterest, loanAmount,
numberOfPayments, payment);
.
.
.
}
```

The argument list in the last function call matches the corresponding parameter list in its number and type of arguments, so no syntax error message would be generated. However, the output would be wrong because the first two arguments are switched. If a function has two parameters of the same data type, you must be careful that the arguments appear in the correct order.

## SOFTWARE ENGINEERING TIP

### Conceptual Versus Physical Hiding of a Function Implementation

![](img/bd41361c8cd4e736eeb035c1237fbe0f_509_0.png)

In many programming languages, the encapsulation of an implementation is purely conceptual. If you want to know how a function is implemented, you simply look at the function body. C++, however, permits function implementations to be written and stored separately from main.

Larger C++ programs are usually split into separate files. One file might contain just the source for main; another file, the source for two functions invoked by main; and so on. This organization is called a multifile program. To translate the source code into object code, the compiler is invoked for each file. A program called the linker then collects all the resulting object code into a single executable program.

When you write a program that invokes a function located in another file, it isn’t necessary for that function’s source code to be available. You just need to include a function prototype so that the
