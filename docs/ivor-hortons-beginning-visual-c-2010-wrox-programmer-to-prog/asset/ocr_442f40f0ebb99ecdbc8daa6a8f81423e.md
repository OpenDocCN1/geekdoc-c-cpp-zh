Notice that the expressions in parentheses always form part of a term in your original parlance. Whatever sort of computation you come up with, this is always true. In fact, if you could substitute the value of the expressions within parentheses back into the original string, you would have something that you could already deal with. This indicates a possible approach to handling parentheses. You might be able to treat an expression in parentheses as just another number, and modify the function number() to sort out the value of whatever appears between the parentheses.

That sounds like a good idea, but “sorting out” the expression in parentheses requires a bit of thought: the clue to success is in the terminology used here. An expression that appears within parentheses is a perfectly good example of a full-blown expression, and you already have the expr() function that will return the value of an expression. If you can get the number() function to work out what the contents of the parentheses are and extract those from the string, you could pass the substring that results to the expr() function, so recursion would really simplify the problem. What’s more, you don’t need to worry about nested parentheses. Because any set of parentheses contains what you have defined as an expression, they are taken care of automatically. Recursion wins again.

Take a stab at rewriting the number() function to recognize an expression between parentheses.

```
// Function to recognize an expression in parentheses
// or a number in a string
double number(char* str, int& index)
{
    double value(0.0);                                      // Store the resulting value

    if(*(str + index) == '(')                               // Start of parentheses
    {
        char* psubstr(nullptr);                             // Pointer for substring
        psubstr = extract(str, ++index);                    // Extract substring in brackets
        value = expr(psubstr);                              // Get the value of the substring
        delete[]psubstr;                                    // Clean up the free store
        return value;                                       // Return substring value
    }

    // There must be at least one digit...
    if(!isdigit(*(str + index)))
    { // There's no digits so input is junk...
        cout << endl
             << "Arrghh!*#!@! There's an error"
             << endl;
        exit(1);
    }

    while(isdigit(*(str + index)))                          // Loop accumulating leading digits
        value = 10*value + *(str + index++) - '0');         // Not a digit when we get to here

    if(*(str + index) == '.')                               // so check for decimal point
```

![](bbox=[0.04, 0.46, 0.08, 0.5])