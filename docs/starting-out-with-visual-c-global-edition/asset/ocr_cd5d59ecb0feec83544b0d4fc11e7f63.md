3.7 For each of the following items, determine whether the data type should be an integer, string, or real number.

+   - a. pet name
+   - b. sales tax
+   - c. mailing address
+   - d. video game score

3.8 Indicate whether each of the following is a legal variable name. If it is not, explain why.

+   - a. pay_Rate
+   - b. speed of sound
+   - c. totalCost
+   - d. 2ndPlaceName

3.9 What will be stored in the message variable after the following statement is executed?

```
string message = "He" + "ll" + "o!";
```

3.10 What is the lifetime of a variable that is declared inside of a Click event handler?

3.11 Assuming the variable greeting has not been assigned a value, what will be the result of the following statement?

```
MessageBox.Show(greeting);
```

3.12 Will the following statement cause an error? Why or why not?

```
string luckyNumber = 7;
```

3.13 Write a single declaration statement for the variables name, city, and state.

# 3.3 Numeric Data Types and Variables

CONCEPT: If you need to store a number in a variable and use that number in a mathematical operation, the variable must be of a numeric data type. You select a numeric data type that is appropriate for the type of number that you need to store.

In the previous section, you read about string variables. Variables of the string data type can be used to store text, but they cannot store numeric data for the purpose of performing mathematical operations. If you need to store numbers and perform mathematical operations on them, you have to use a numeric data type.

The C# language provides several primitive data types. You can read about all the C# primitive data types in Appendix A. Many of the data types provided by C# are for specialized purposes beyond the scope of this book. When it comes to numeric data, most of the time you will use the three numeric primitive data types described in Table 3-2.

Here are examples of declaring variables of each data type:

```
int speed;
double distance;
decimal grossPay;
```

The first statement declares an int variable named speed. The second example declares a double variable named distance. The third statement declares a decimal variable named grossPay.