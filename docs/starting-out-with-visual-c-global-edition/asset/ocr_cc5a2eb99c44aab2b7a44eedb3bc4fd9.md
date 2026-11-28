data. A cast operator is the name of the desired data type, written inside parentheses and placed to the left of the value that you want to convert. The following code sample demonstrates:

```
// Declare an int variable.
int wholeNumber;

// Declare a double variable.
double realNumber = 3.0;

// Assign the double to the int.
wholeNumber = (int)realNumber;
```

The following points describe the code:

+   - Line 2 declares an int variable named wholeNumber.
+   - Line 5 declares a double variable named realNumber, initialized with the value 3.0.
+   - Line 8 uses a cast operator to convert the value of realNumber to an int and assigns the converted value to wholeNumber. After this statement executes, the wholeNumber variable is assigned the value 3.

Table 3-3 shows other code examples involving different types of cast operators.

| Code Example | Description |
| :--- | :--- |
| `int wholeNumber;`<br>`decimal moneyNumber = 4500m;`<br>`wholeNumber = (int)moneyNumber;` | The (int) cast operator converts the value of the moneyNumber variable to an int. The converted value is assigned to the wholeNumber variable. |
| `double realNumber;`<br>`decimal moneyNumber = 625.70m;`<br>`realNumber = (double)moneyNumber;` | The (double) cast operator converts the value of the moneyNumber variable to a double. The converted value is assigned to the realNumber variable. |
| `decimal moneyNumber;`<br>`double realNumber = 98.9;`<br>`moneyNumber = (decimal)realNumber;` | The (decimal) cast operator converts the value of the realNumber variable to a decimal. The converted value is assigned to the moneyNumber variable. |

When you use a cast operator, you are essentially telling the compiler that you know what you are doing and you are willing to accept the consequences of the conversion. It is still possible that a loss of data can occur. For example, look at the following code sample:

```
int wholeNumber;
double realNumber = 8.9;
wholeNumber = (int)realNumber;
```

In this example, the double variable contains a fractional number. When the cast operator converts the fractional number to an int, the part of the number that appears after the decimal point is dropped. The process of dropping a number's fractional part is called truncation. After this code executes, the wholeNumber variable contains the value 8.

It's important to realize that when a cast operator is applied to a variable, it does not change the contents of the variable. The cast operator merely returns the value that is stored in the variable, converted to the specified data type. In the previous code sample, when the (int) cast operator is applied to the realNumber variable, the cast operator returns the value 8. The realNumber variable remains unchanged, however, still containing the value 8.9.