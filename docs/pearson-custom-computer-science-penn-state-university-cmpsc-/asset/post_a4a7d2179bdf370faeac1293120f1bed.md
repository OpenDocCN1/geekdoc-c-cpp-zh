
One by one, each character in the first operand is compared with the character in the corresponding position in the second operand. If all the characters in both string objects match, the two strings are equal. Other relationships can be determined if two characters in corresponding positions do not match. The first operand is less than the second operand if the first mismatched character in the first operand is less than its counterpart in the second operand. Likewise, the first operand is greater than the second operand if the first mismatched character in the first operand is greater than its counterpart in the second operand.

For example, assume a program has the following definitions:

```
string name1 = "Mary";
string name2 = "Mark";
```

The value in name1, "Mary", is greater than the value in name2, "Mark". This is because the first three characters in name1 have the same ASCII values as the first three characters in name2, but the 'y' in the fourth position of "Mary" has a greater ASCII value than the 'k' in the corresponding position of "Mark".

Any of the relational operators can be used to compare two string objects. Here are some of the valid comparisons of name1 and name2.

```
name1 > name2 // true
name1 <= name2 // false
name1 == name2 // true
```

string objects can also, of course, be compared to string literals:

```
name1 < "Mary Jane" // true
```

Program 21 further demonstrates how relational operators can be used with string objects.

### Program 21

```
// This program uses relational operators to compare a string
// entered by the user with valid stereo part numbers.

#include <iostream>
#include <iomanip>
#include <string>
using namespace std;

int main()
{
   const double PRICE_A = 249.0,
                  PRICE_B = 299.0;

   string partNum; // Holds a stereo part number

   // Display available parts and get the user's selection
   cout << "The stereo part numbers are:\n"
        << "Boom Box: part number S-29A \n"
        << "Shelf Model: part number S-29B \n"
        << "Enter the part number of the stereo you\n"
```

### Program 21 (continued)

```
20      << "wish to purchase: ";
21      cin >> partNum;
22
23      // Set the numeric output formatting
24      cout << fixed << showpoint << setprecision(2);
25
26      // Determine and display the correct price
27      if (partNum == "S-29A")
28          cout << "The price is $" << PRICE_A << endl;
29      else if (partNum == "S-29B")
30          cout << "The price is $" << PRICE_B << endl;
31      else
32          cout << partNum << " is not a valid part number.\n";
33      return 0;
34  }
```

### Program Output with Example Input Shown in Bold

The stereo part numbers are:
Boom Box: part number S-29A
Shelf Model: part number S-29B
Enter the part number of the stereo you
wish to purchase: S-29A [Enter]
The price is $249.00

### Checkpoint

- 22 Indicate whether each of the following relational expressions is true or false.
- Refer to the ASCII table in the appendix "The ASCII Character Set" if necessary.
- A) 'a' < 'z'
- B) 'a' == 'A'
- C) '5' < '7'
- D) 'a' < 'A'
- E) '1' == 1
- F) '1' == 49

- 23 Indicate whether each of the following relational expressions is true or false.
- Refer to the ASCII table in the appendix "The ASCII Character Set" if necessary.
- A) "BILL" == "BILL"
- B) "Bill" < "Bill"
- C) "Bill" < "Bob"
- D) "189" > "23"
- E) "189" > "Bill"
- F) "Mary" < "MaryEllen"
- G) "MaryEllen" < "Mary Ellen"

## 13 The Conditional Operator

CONCEPT: You can use the conditional operator to create short expressions that work like if/else statements.

The conditional operator is powerful and unique. It provides a shorthand method of expressing a simple if/else statement. The operator consists of the question-mark (?) and the colon (:). Its format is:

```
expression ? expression : expression;
```

Here is an example of a statement using the conditional operator:

```
x < 0 ? y = 10 : z = 20;
```

The statement above is called a conditional expression and consists of three sub-expressions separated by the ? and : symbols. The expressions are x < 0, y = 10, and z = 20, as illustrated here:

```
x < 0   ?   y = 10   :   z = 20;
```

NOTE: Since it takes three operands, the conditional operator is considered a ternary operator.

The conditional expression above performs the same operation as the following if/else statement:

```
if (x < 0)
  y = 10;
else
  z = 20;
```

The part of the conditional expression that comes before the question mark is the expression to be tested. It's like the expression in the parentheses of an if statement. If the expression is true, the part of the statement between the ? and the : is executed. Otherwise, the part after the : is executed. Figure 10 illustrates the roles played by the three sub-expressions.

### Figure 10

![](img/ea048bc65e8ee21d98a0fbb890f80641_204_0.png)

If it helps, you can put parentheses around the sub-expressions, as in the following:

```
(x < 0) ? (y = 10) : (z = 20);
```

### Using the Value of a Conditional Expression

In C++ all expressions have a value, and this includes the conditional expression. If the first sub-expression is true, the value of the conditional expression is the value of the second sub-expression. Otherwise it is the value of the third sub-expression. Here is an example of an assignment statement using the value of a conditional expression:

```
a = x > 100 ? 0 : 1;
```

The value assigned to a will be either 0 or 1, depending upon whether x is greater than 100. This statement could be expressed as the following if/else statement:

```
if (x > 100)
    a = 0;
else
    a = 1;
```

Program 22 can be used to help a consultant calculate her charges. Her rate is $50.00 per hour, but her minimum charge is for five hours. The conditional operator is used in a statement that ensures the number of hours does not go below five.

### Program 22

```
// This program calculates a consultant's charges at $50
// per hour, for a minimum of 5 hours. The ?: operator
// adjusts hours to 5 if less than 5 hours were worked.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   const double PAY_RATE = 50.00; // Hourly pay rate
   const int MIN_HOURS = 5; // Minimum billable hours
   double hours, // Hours worked
          charges; // Total charges

   // Get the hours worked.
   cout << "How many hours were worked? ";
   cin >> hours;

   // Determine the hours to charge for.
   hours = hours < MIN_HOURS ? MIN_HOURS : hours;

   // Calculate and display the charges.
   charges = PAY_RATE * hours;
   cout << fixed << showpoint << setprecision(2)
        << "The charges are $" << charges << endl;
   return 0;
}
```

### Program Output with Example Input Shown In Bold

How many hours were worked? 10 [Enter]
The charges are $500.00

### Program Output with Example Input Shown In Bold

How many hours were worked? 2 [Enter]
The charges are $250.00

Notice that in line 11 a constant named MIN_HOURS is defined to represent the minimum number of hours worked, which is 5. Here is the statement in line 20, with the conditional expression:

hours = hours < MIN_HOURS ? MIN_HOURS : hours;

If the value in hours is less than 5, then 5 is stored in hours. Otherwise hours is assigned the value it already has. The hours variable will not have a value less than 5 when it is used in the next statement, which calculates the consultant's charges.

As you can see, the conditional operator gives you the ability to pack decision-making power into a concise line of code. With a little imagination it can be applied to many other programming problems. For instance, consider the following statement:

```
cout << "Your grade is: " << (score < 60 ? "Fail." : "Pass.");
```

If you were to use an if/else statement, the statement above would be written as follows:

```
if (score < 60)
    cout << "Your grade is: Fail.";
else
    cout << "Your grade is: Pass.";
```

> **NOTE:** The parentheses are placed around the conditional expression because the << operator has higher precedence than the ?: operator. Without the parentheses, just the value of the expression score < 60 would be sent to cout.

### Checkpoint

- 24 Rewrite the following if/else statements as conditional expressions:

- A) if (x > y)
    z = 1;
else
    z = 20;

- B) if (temp > 45)
    population = base * 10;
else
    population = base * 2;

- C) if (hours > 40)
    wages *= 1.5;
else
    wages *= 1;

- D) if (result >= 0)
    cout << "The result is positive\n";
else
    cout << "The result is negative.\n";
