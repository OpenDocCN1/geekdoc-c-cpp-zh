```
// We've finished, so return what we've got
return value;
}
```

code snippet Ex6_12.cpp

After calling the number() function to get the value of the first number or parenthesized expression in a term, the function steps through the string in the while loop. The loop continues while there are still characters in the input string, as long as a * or / operator followed by another number or parenthesized expression is found.

# Evaluating a Number

The number() function extracts and evaluates a parenthesized expression if there is one; otherwise, it determines the value of the next number in the input.

![](bbox=[0.1, 0.39, 0.15, 0.45])

```
// Function to recognize a number
double number(String^ str, int^ index)
{
    double value(0.0);        // Store for the resulting value

    // Check for expression between parentheses
    if((*index == str->index)    // Start of parentheses
    {
        ++(*index);
        String^ substr = extract(str, index);    // Extract substring in brackets
        return expr(substr);    // Return substring value
    }

    // There must be at least one digit...
    if(!(lChar := sDigit(str, *index)))
    {
        Console::WriteLine(L"Arrgh!#1! There's an error.\n");
        exit(1);
    }

    // Loop accumulating leading digits
    while((*index < str->Length) && Char::IsDigit(str, *index))
    {
        value = 10.0*value + Char::GetNumericValue(str[(*index)]);
        ++(*index);
    }

    // Not a digit when we get to here
    if((*index == str->Length) || (str[*index] != '.'))    // so check for decimal point
        return value;           // and if not, return value

    double factor(1.0);         // Factor for decimal places
    ++(*index);                 // Move to digit

    // Loop as long as we have digits
    while((*index < str->Length) && Char::IsDigit(str, *index))
```