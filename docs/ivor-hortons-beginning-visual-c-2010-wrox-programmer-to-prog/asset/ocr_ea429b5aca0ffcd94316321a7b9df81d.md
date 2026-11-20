```
value *= number(str, ++index); // multiply by next number
else if((str + index) == '/') // If it's divide,
    value /= number(str, ++index); // divide by next number
else
    break;
}
return value; // We've finished, so return what
} // we've got
```

code snippet Ex6_10.cpp

# How the Function Functions

You first declare a local double variable, value, in which you'll accumulate the value of the current term. Because a term must contain at least one number, the first action in the function is to obtain the value of the first number by calling the number( ) function and storing the result in value. You implicitly assume that the function number( ) accepts the string and an index to a position in the string as arguments, and returns the value of the number found. Because the number( ) function must also update the index to the string to the position after the number that was found, you'll again specify the second parameter as a reference when you come to define that function.

The rest of the term( ) function is a while loop that continues as long as the next character is '*' or '/'. Within the loop, if the character found at the current position is '*', you increment the variable index to position it at the beginning of the next number, call the function number( ) to get the value of the next number, and then multiply the contents of value by the value returned. In a similar manner, if the current character is '/', you increment the index variable and divide the contents of value by the value returned from number( ). Because the function number( ) automatically alters the value of the variable index to the character following the number found, index is already set to select the next available character in the string on the next iteration.

The loop terminates when a character other than a multiply or divide operator is found, whereupon the current value of the term accumulated in the variable value is returned to the calling program.

The last analytical function that you require is number( ), which determines the numerical value of any number appearing in the string.

# Analyzing a Number

Based on the way you have used the number( ) function within the term( ) function, you need to declare it with this prototype:

```
double number(char* str, int& index); // Function to recognize a number
```

The specification of the second parameter as a reference allows the function to update the argument in the calling program directly, which is what you require.