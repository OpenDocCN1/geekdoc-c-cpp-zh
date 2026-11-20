# Evaluating an Arithmetic Expression

You can implement the function to evaluate an expression like this:

![](bbox=[0.106, 0.175, 0.15, 0.235])

```
// Function to evaluate an arithmetic expression
double expr(String^ str)
{
    int^ index(0);    // Keeps track of current character position
    double value(term(str, index)); // Get first term
    while(*index < str->Length)
    {
        switch(str[*index])    // Choose action based on current character
        {
            case '+':    // + found so
                value += term(str, index); // increment index and add
                break;    // the next term
            case '-':    // - found so
                value -= term(str, index); // increment index and subtract
                break;    // the next term
            default:    // If we reach here the string is junk
                Console::WriteLine(L"Arrgh!*#!! There's an error.\n");
                exit(1);
        }
    }
    return value;
}
```

code snippet Ex6_12.cpp

The index variable is declared as a handle because you want to pass it to the term() function and allow the term() function to modify the original variable. If you declared index simply as type int, the term() function would receive a copy of the value and could not refer to the original variable to change it.

The declaration of index results in a warning message from the compiler, because the statement relies on autoboxing of the value 0 to produce the Int32 value class object that the handle references, and the warning is because people often write the statement like this but intend to initialize the handle to null. Of course, to do this, you must use nullptr as the initial value in place of 0. If you want to eliminate the warning, you could rewrite the statement as:

```
int^ index(gcnew int(0));
```

This statement uses a constructor explicitly to create the object and initialize it with 0, so there's no warning from the compiler.