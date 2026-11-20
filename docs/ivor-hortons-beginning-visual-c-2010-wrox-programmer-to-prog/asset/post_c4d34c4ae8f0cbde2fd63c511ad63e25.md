
```
if((str + index) == '*') // If it's multiply,
    value *= number(str, ++index); // multiply by next number
else if((str + index) == '/') // If it's divide,
    value /= number(str, ++index); // divide by next number
else
    break;
}
return value; // We've finished, so return what we've got
}
```

code snippet Ex6_10.cpp

## How the Function Functions

You first declare a local double variable, value, in which you'll accumulate the value of the current term. Because a term must contain at least one number, the first action in the function is to obtain the value of the first number by calling the number( ) function and storing the result in value. You implicitly assume that the function number( ) accepts the string and an index to a position in the string as arguments, and returns the value of the number found. Because the number( ) function must also update the index to the string to the position after the number that was found, you'll again specify the second parameter as a reference when you come to define that function.

The rest of the term( ) function is a while loop that continues as long as the next character is '*' or '/'. Within the loop, if the character found at the current position is '*', you increment the variable index to position it at the beginning of the next number, call the function number( ) to get the value of the next number, and then multiply the contents of value by the value returned. In a similar manner, if the current character is '/', you increment the index variable and divide the contents of value by the value returned from number( ). Because the function number( ) automatically alters the value of the variable index to the character following the number found, index is already set to select the next available character in the string on the next iteration.

The loop terminates when a character other than a multiply or divide operator is found, whereupon the current value of the term accumulated in the variable value is returned to the calling program.

The last analytical function that you require is number( ), which determines the numerical value of any number appearing in the string.

## Analyzing a Number

Based on the way you have used the number( ) function within the term( ) function, you need to declare it with this prototype:

```
double number(char* str, int& index); // Function to recognize a number
```

The specification of the second parameter as a reference allows the function to update the argument in the calling program directly, which is what you require.

You can make use of a function provided in a standard C++ library here. The `cctype` header file provides definitions for a range of functions for testing single characters. These functions return values of type `int` where nonzero values correspond to `true` and zero corresponds to `false`. Four of these functions are shown in the following table:

| FUNCTIONS | DESCRIPTION |
| :--- | :--- |
| `int isalpha(int c)` | Returns nonzero if the argument is alphabetic; otherwise, returns 0. |
| `int isupper(int c)` | Returns nonzero if the argument is an uppercase letter; otherwise, returns 0. |
| `int islower(int c)` | Returns nonzero if the argument is a lowercase letter; otherwise, returns 0. |
| `int isdigit(int c)` | Returns nonzero if the argument is a digit; otherwise, returns 0. |

NOTE A number of other functions are provided by <cctype>, but I won’t grind through all the details. If you’re interested, you can look them up in the Visual C++ 2010 Help. A search on “is routines” should find them.

You only need the last of the functions shown above in the program. Remember that `isdigit()` is testing a character, such as the character ‘9’ (ASCII character 57 in decimal notation) for instance, not a numeric 9, because the input is a string.

You can define the function `number()` as follows:

![](img/cd2ccde59e96c04ece6f9813fb59cffa_368_0.png)

// Function to recognize a number in a string
double number(char* str, int& index)
{
    double value(0.0);        // Store the resulting value

    // There must be at least one digit...
    if(!isdigit(*(str + index)))
    {
        cout << endl
             << "Arrrghh*!!!! There’s an error"
             << endl;
        exit(1);
    }

    while(isdigit(*(str + index)))    // Loop accumulating leading digits
        value = 10*value + (*(str + index++) - '0');

    if(*(str + index) != '.')        // Not a digit when we get to here
        // so check for decimal point
return value;                       // and if not, return value

double factor(1.0);                 // Factor for decimal places
while(isdigit(*(str + index)))   // Loop as long as we have digits
{
  factor *= 0.1;                    // Decrease factor by factor of 10
  value = value + (*(str + index++) - '0')*factor; // Add decimal place
}

return value;                       // On loop exit we are done
```

code snippet Ex6_10.cpp

## How the Function Functions

You declare the local variable value as type double that holds the value of the number that is found. You initialize it with 0.0 because you add in the digit values as you go along. There must always be at least one digit present for the number to be valid, so the first step is to verify that this is the case. If there is no initial digit, the input is badly formed, so you terminate the program after issuing a message.

As the number in the string is a series of digits as ASCII characters, the function steps through the string accumulating the value of the number digit by digit. This occurs in two phases — the first phase accumulates digits before the decimal point; then, if you find a decimal point, the second phase accumulates the digits after it.

The first step is in the while loop that continues as long as the current character selected by the variable index is a digit. The value of the digit is extracted and added to the variable value in the loop statement:

```
value = 10*value + (*(str + index++) - '0');
```

The way this is constructed bears closer examination. A digit character has an ASCII value between 48, corresponding to the digit 0, and 57, corresponding to the digit 9. Thus, if you subtract the ASCII code for '0' from the code for a digit, you convert it to its equivalent numeric digit value from 0 to 9. You have parentheses around the subexpression `*(str + index++) - '0'`; these are not essential, but they do make what's going on a little clearer. The contents of the variable `value` are multiplied by 10 to shift the value one decimal place to the left before adding the digit value, because you'll find digits from left to right — that is, the most significant digit first. This process is illustrated in Figure 6-6.

As soon as you come across something other than a digit, it is either a decimal point or something else. If it's not a decimal point, you've finished, so you return the current contents of the variable `value` to the calling program. If it is a decimal point, you accumulate the digits corresponding to the fractional part of the number in the second loop. In this loop, you use the `factor` variable, which has the initial value 1.0, to set the decimal place for the current digit, and, consequently `factor` is multiplied by 0.1 for each digit found. Thus, the first digit after the decimal point is multiplied by 0.1, the second by 0.01, the third by 0.001, and so on. This process is illustrated in Figure 6-7.

**ASCII codes as decimal values**
digits in number: 5 1 3
[53] [49] [51]
**Initially** value = 0
**1st digit** value = 10*value + (53 - 48) = 10*0.0 + 5 = 5.0
**2nd digit** value = 10*value + (49 - 48) = 10*5.0 + 1 = 51.0
**3rd digit** value = 10*value + (51 - 48) = 10*51.0 + 3 = 513.0

## FIGURE 6-6

**ASCII codes as decimal values**
digits in integral part of number: 5 1 3
digits in fractional part of number: 6 0 8
[53] [49] [51] [46] [54] [48] [56]
**Before the decimal point** value = 513.0 factor = 1.0
**1st digit** factor = 0.1*factor value = value + factor*(54 - 48) = 513.0 + 0.1*6 = 513.6
**2nd digit** factor = 0.1*factor value = value + factor*(48 - 48) = 513.6 + 0.01*0 = 513.60
**3rd digit** factor = 0.1*factor value = value + factor*(56 - 48) = 513.60 + 0.001*8 = 513.608

## FIGURE 6-7
