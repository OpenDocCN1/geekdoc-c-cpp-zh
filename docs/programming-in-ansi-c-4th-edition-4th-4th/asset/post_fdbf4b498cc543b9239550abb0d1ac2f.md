
## Forgetting a Space for Null character in a String

All character arrays are terminated with a null character and therefore their size should be declared to hold one character more than the actual string size.

## Using Uninitialized Pointers

An uninitialized pointer points to garbage. The following program is wrong:

```
main()
{
    int a[25], *ptr;
    a = 25;
    *ptr = a+5;
}
```

The pointer ptr has not been initialized.

## Missing Indirection and Address Operators

Another common error is to forget to use the operators * and & in certain places. Consider the following program:

```
main()
{
    int m, *p1;
    m = 5;
    p1 = m;
    printf("%d\n", *p1);
}
```

This will print some unknown value because the pointer assignment is wrong. It should be:

```
p1 = &m;
```

Consider the following expression:

```
y = p1 + 10;
```

Perhaps, y was expected to be assigned the value at location p1 plus 10. But it does not happen. y will contain some unknown address value. The above expression should be rewritten as:

## Missing Parentheses in Pointer Expressions

The following two statements are not the same:

```
x = *p1 + 1;
x = (*p1) + 1;
```

The first statement would assign the value at location p1 plus 1 to x, while the second would assign the value at location p1 + 1.

## Omitting Parentheses around Arguments in Macro Definitions

This would cause incorrect evaluation of expression when the macro definition is substituted.

```
Example:    # define f(x) x * x + 1
The call    y = f(a+b);
will be evaluated as  y = a+b * a+b+1; which is wrong.
```

Some other mistakes that we commonly make are:

- Wrong indexing of loops.
- Wrong termination of loops.
- Unending loops.
- Use of incorrect relational test.
- Failure to consider all possible conditions of a variable.
- Trying to divide by zero.
- Mismanaging of data specifications and variables in scanf and printf statements.
- Forgetting truncation and rounding off errors.

## 15.5 PROGRAM TESTING AND DEBUGGING

Testing and debugging refer to the tasks of detecting and removing errors in a program, so that the program produces the desired results on all occasions. Every programmer should be aware of the fact that rarely does a program run perfectly the first time. No matter how thoroughly the design is carried out, and no matter how much care is taken in coding, one can never say that the program would be 100 per cent error-free. It is therefore necessary to make efforts to detect, isolate and correct any errors that are likely to be present in the program.

## Types of Errors

We have discussed a number of common errors. There might be many other errors, some obvious and others not so obvious. All these errors can be classified under four types, namely, syntax errors, run-time errors, logical errors, and latent errors.

Syntax errors: Any violation of rules of the language results in syntax errors. The compiler can detect and isolate such errors. When syntax errors are present, the compilation fails and is terminated after listing the errors and the line numbers in the source program, where the errors have occurred. Remember, in some cases, the line number may not exactly indicate the place of the error. In other cases, one syntax error may result in a long list of errors. Correction of one or two errors at the beginning of the program may eliminate the entire list.

Run-time errors: Errors such as a mismatch of data types or referencing an out-of-range array element go undetected by the compiler. A program with these mistakes will run, but produce erroneous results and therefore, the name run-time errors is given to such errors. Isolating a run-time error is usually a difficult task.

Logical errors: As the name implies, these errors are related to the logic of the program execution. Such actions as taking a wrong path, failure to consider a particular condition, and incorrect order of evaluation of statements belong to this category. Logical errors do not show up as compiler-generated error messages. Rather, they cause incorrect results. These errors are primarily due to a poor understanding of the problem, incorrect translation of the algorithm into the program and a lack of clarity of hierarchy of operators. Consider the following statement:

```
if (x == y)
printf("They are equal\n");
```

when x and y are float values, they rarely become equal, due to truncation errors. The print call may not be executed at all. A test like while(x == y) might create an infinite loop.

Latent errors: It is a 'hidden' error that shows up only when a particular set of data is used. For example, consider the following statement:

```
ratio = (x*y) / (p-q);
```

An error occurs only when p and q are equal. An error of this kind can be detected only by using all possible combinations of test data.

## Program Testing

Testing is the process of reviewing and executing a program with the intent of detecting errors, which may belong to any of the four kinds discussed above. We know that while the compiler can detect syntactic and semantic errors, it cannot detect run-time and logical errors that show up during the execution of the program. Testing, therefore, should include necessary steps to detect all possible errors in the program. It is, however, important to remember that it is impractical to find all errors. Testing process may include the following two stages:

- 1. Human testing.
- 2. Computer-based testing.

Human testing is an effective error-detection process and is done before the computer-based testing begins. Human testing methods include code inspection by the programmer, code inspection by a test group, and a review by a peer group. The test is carried out mentally by statement by statement and is analyzed with respect to a checklist of common programming errors. The main intention in finding the errors, the programming style and choices of algorithms are also reviewed.

Computer-based testing involves two stages, namely compiler testing and run-time testing. Compiler testing is the simplest of the two and detects yet undiscovered syntax errors. The program executes when the compiler detects no more errors. Should it mean that, the program is correct? Will it produce the expected results? The answer is negative. The program may still contain run-time and logic errors.

Run-time errors may produce run-time error messages such as "null pointer assignment" and "stack overflow". When the program produces run-time errors, it produces output which might or might not be correct. If it is free from all such errors, it produces output which might or might not be correct.

Test for correct output is done using test data with known results for the purpose of comparison. The most important consideration here is the design or invention of effective test data. A suitable criteria for test data is that all the various conditions and paths that the processing can take during execution must be tested.

Program testing during execution must be tested at module (function) level or at program level. Module level tests can be done either at module (function) level or at program level.

Once all modules are unit tested, they should be integrated together to perform the desired function(s). There are likely to be interfacing problems, such as data mismatch between the modules. An integration test is performed to discover errors associated with interfacing.

## Program Debugging

Debugging is the process of isolating and correcting the errors. One simple method of debugging is to place print statements throughout the program to display the values of variables. It displays the dynamics of a program and allows us to examine and compare the information at various points. Once the location of an error is identified and the error corrected, the debugging statements may be removed. We can use the conditional compilation statements, discussed in Chapter 14, to switch on or off the debugging statements.

Another approach is to use the process of deduction. The location of an error is arrived at using the process of elimination and refinement. This is done using a list of possible causes of the error.

The third error-locating method is to backtrack the incorrect results through the logic of the program until the mistake is located. That is, beginning at the place where the symptom has been uncovered, the program is traced backward until the error is located.

## 15.6 PROGRAM EFFICIENCY

Two critical resources of a computer system are execution time and memory. The efficiency of a program is measured in terms of these two resources. Efficiency can be improved with good design and coding practices.

## Execution Time

The execution time is directly tied to the efficiency of the algorithm selected. However, certain coding techniques can considerably improve the execution efficiency. The following are some of the techniques, which could be applied while coding the program.
