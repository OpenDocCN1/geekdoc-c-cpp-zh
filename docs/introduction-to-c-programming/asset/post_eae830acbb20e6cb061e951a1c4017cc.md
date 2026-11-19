
## Variable Assignment Review

So far in our study of the C programming language, we've seen three distinct ways of assignment of a value to a variable. As a reminder as we end this section of the notes, we present the three ways again:

### When a variable is declared

When you first declare a variable, you have the option of assigning a variable to the variable right then. Here again are some examples:

```
int num = 5;

float total = 0.0F;

string name = "Fred Farkle";

char grade = 'A';
```

Remember that if you don't initially assign a value to a variable, its value is unknown until you assign it a value using one of the other methods. You should not reference a variable that has never been assigned a value without first assigning it something; otherwise the results of any calculations using the variable will be unpredictable.

### When you assign a value to the variable using the assignment operator

The most commonly used command to assign a value to a variable is the assignment statement. This statement utilizes the assignment operator ( = ). You can either assign a variable a constant value, the value of another variable, or the result of a mathematical expression.

Here are several examples of variable assignment with the assignment operator:

```
x = 5;
name = "Sally Smith";
a = x;
total = sum + value - 3;
```

Always remember to evaluate the value on the right of the assignment operator and then assign the result to the variable on the left of the operator.

### When a variable is read from the user's input

The third way to assign a value to a variable is by using the cin statement. It reads a value from the input and assigns it to the variable indicated in the statement. Here are several examples:

```
cin >> data;
cin >> num1;
cin >> x;
```

## Section 3 - Conditionals

### if Conditional

### Comparison Operation

The if conditional statement gives us the ability to ask a question inside our program (such as: "Is variable x equal to variable y?"), and perform different tasks depending upon the result of the comparison. This logical comparison capability is one of the key elements that sets a computer apart from a common electronic calculator.

```
if Conditional Syntax:

if (expression) statement;

if Conditional Semantics:

"If the expression is true, then execute statement, else continue to next instruction "
```

The expression usually involves a logical comparison of two or more values, such as:

```
discount < 10.0
```

The expression is always interpreted as a true/false result.

C can even interpret standard mathematical expressions as logical expressions. C considers any nonzero value to be true, whereas anything that evaluates to 0 is considered false.

### Comparison Operators

When comparisons are made, they are usually questions that involve the comparison of two or more values in your program. The C programming language supports a wide variety of comparison operators, and most of them should be familiar to you from your math background:

| Operator | Meaning |
|---|---|
| < | less than |
| <= | less than or equal to |
| > | greater than |
| >= | greater than or equal to |
| == | equal to |
| != | not equal to |
| && | and |
| || | or (two vertical bars) |
| ! | not |

### C if conditional examples:

```
if (result > 200) total = result + 5;

if (discount < 10.0)
    cout << "Low discount" << endl;

// a "compound" comparison that uses && (and)
if (num < 10 && total <= 5) x = 7;

// a "compound" comparison that uses || (or)
if (interest == 5.5 || debt < 10000.0)
    cout << interest << " " << debt << endl;
```

```
// Example without using a comparison operator:
// "if the difference between total and value1
// is non zero, display total."
if (total - value1) cout << total << endl;
```

```
// The hard way to do more than one thing
// as a result of a conditional
if (sum > 50) total = sum * sum;
if (sum > 50) cout << total << endl;
```

You should be very cautious whenever you have to perform an equality comparison. This requires the use of double-equal (==) operator:

```
if (total == 12.5) cout << total;
```

Accidentally using the single equal sign (=):

```
if (total = 12.5) cout << total;
```

is not the same thing! Remember that the single equal sign is the assignment operator, and it means take the value on the right of the equal sign and assign it to the variable on the left. It does NOT mean comparison. This is one of the most common mistakes in C programming.

## if Conditional Code Examples

ifExample1.cpp

```
// if Conditional Example 1

#include <iostream>

int main() {
    int counter;

    cout << "if Conditional Example 1" << endl << endl;

    cout << "Enter a number: ";
    cin >> counter;

    if (counter > 100)
        cout << "The number is > 100." << endl;

    return 0;
}
```

```
// if Conditional Example 2
// Determine if the value entered is negative,
// positive, or zero

#include <iostream>

int main() {
double counter;

cout << "If Conditional Example 2" << endl << endl;

cout << "Enter a number: ";
cin >> counter;

if (counter < 0.0)
cout << "The value entered is negative." << endl;

if (counter == 0.0)
cout << "The value entered is 0." << endl;

if (counter > 0.0)
cout << "The value entered is positive." << endl;

return 0;
}
```

## C code Blocks

Statements can be grouped in a block by enclosing them in braces:
{ }

Blocks are essential for if conditionals to deal with the situation when you would like to do two or more instructions as a result of a condition being true.

C code examples involving blocks in if conditionals:

```
// Without a block
if (a > b) sum = sum + total;
if (a > b)
cout << "The sum is " << sum << endl;
```

```
// With a block
if (a > b) {
sum = sum + total;
cout << "The sum is " << sum << endl;
}
```

```
if (numValues > 0 && test <= 5) {
cout << "Enter new value: ";
cin >> value;
numValues = numValues + 1;
if (x == y) value = value - numValues;
}
```

```
if (interest_rate > 10.0F) {
cout << "High interest rate." << endl;
if (mortgage > 100000.00F) {
total = total + 1;
finance = mortgage * 0.004F;
}
}
```

Please note the use of **indentation** in the preceding code examples. The use of indentation is very important to show the nested logic of a program.

When there are multiple code blocks present in a program, they are nested inside each other, each block completely enclosed inside each other, similar to Matryoshka dolls, or **Russian Nesting Dolls**.

One goal a programmer needs to always be aware of is how their source is formatted so that it is readable by other programmers (and their teacher!). Without indentation, code blocks can become much harder to understand:

```
if (interest_rate > 10.0F) {
    cout << "High interest rate." << endl;
    if (mortgage > 100000.0F) {
        total = total + 1;
        finance = mortgage * 0.004F;
    }
}
```

What is the order of execution sequence for these instructions? Is it simple sequence? The indentation certainly implies that. What will be executed second? Third? etc. It's not obvious without the use of indentation to help clarify the execution order.

Terminology Reminder:

### Compound ifs:

When the compound comparison operators && or || are used in an if statement:

```
if (n > 5 && a == 10)
    cout << "message" << endl;
```

### Nested ifs:

When an if is inside the body of another if statement:

```
if (n > 5) {
    if (a == 10)
        cout << "message" << endl;
}
```

## if-else Conditional

There are times when you are making comparisons that you want to do two distinctly different things depending on whether the comparison was true or false. If you used the basic if conditional already discussed, this would require two separate if statements to produce two results:

```
if (value >= 7.2)
    cout << "Display one thing." << endl;

if (value < 7.2)
    cout << "Display something else." << endl;
```

The if-else conditional was created to simplify this form of comparison:

if-else Conditional Syntax:

```
if (expression) statement1;
else statement2;
```

if-else Conditional Semantics:

> "If expression is true (not 0) then execute statement1, else execute statement2."

if-else Conditional Examples:

```
// find the largest of a and b;
// save in z
if (a > b) z = a;
else z = b;
```

```
if (value >= 7.2)
    cout << "Display one thing." << endl;
else
    cout << "Display something else." << endl;
```
