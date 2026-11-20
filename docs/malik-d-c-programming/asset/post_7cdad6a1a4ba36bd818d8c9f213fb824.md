
cout << "Line 19: Additional suitcase charges: $"       //Line 19
     << additionalCharges << endl;                //Line 20
return 0;                                        //Line 21
}                                                //Line 22

## Sample Run

Line 10: Enter suitcase dimensions (length + width + depth) in inches: 110
Line 14: Enter suitcase weight: 49
Line 19: Additional suitcase charges: $50.00

## Relational Operators and the string Type

The relational operators can be applied to variables of type string. Variables of type string are compared character by character, starting with the first character and using the ASCII collating sequence. The character-by-character comparison continues until either a mismatch is found or the last characters have been compared and are equal. The following example shows how variables of type string are compared.

### EXAMPLE 4-15

Suppose that you have the following statements:

```
string str1 = "Hello";
string str2 = "Hi";
string str3 = "Aie";
string str4 = "Bill";
string str5 = "Big";
```

The following expressions show how string relational expressions evaluate.

| Expression | Value / Explanation |
| :--- | :--- |
| `str1 < str2` | true<br>str1 = "Hello" and str2 = "Hi". The first characters of str1 and str2 are the same, but the second character 'e' of str1 is less than the second character 'i' of str2. Therefore, str1 < str2 is true. |
| `str1 > "Hen"` | false<br>str1 = "Hello". The first two characters of str1 and "Hen" are the same, but the third character 'l' of str1 is less than the third character 'n' of "Hen". Therefore, str1 > "Hen" is false. |
| `str3 < "An"` | true<br>str3 = "Air". The first characters of str3 and "An" are the same, but the second character 'i' of "Air" is less than the second character 'n' of "An". Therefore, str3 < "An" is true. |
| `str1 == "hello"` | false<br>str1 = "Hello". The first character 'H' of str1 is less than the first character 'h' of "hello" because the ASCII value of 'H' is 72, and the ASCII value of 'h' is 104. Therefore, str1 == "hello" is false. |
| `str3 <= str4` | true<br>str3 = "Air" and str4 = "Bill". The first character 'A' of str3 is less than the first character 'B' of str4. Therefore, str3 <= str4 is true. |
| `str2 > str4` | true<br>str2 = "Hi" and str4 = "Bill". The first character 'H' of str2 is greater than the first character 'B' of str4. Therefore, str2 > str4 is true. |
| `str4 >= "Billy"` | false<br>str4 = "Bill". It has four characters, and "Billy" has five characters. Therefore, str4 is the shorter string. All four characters of str4 are the same as the corresponding first four characters of "Billy", and "Billy" is the larger string. Therefore, str4 >= "Billy" is false. |
| `str5 <= "Bigger"` | true<br>str5 = "Big". It has three characters, and "Bigger" has six characters. Therefore, str5 is the shorter string. All three characters of str5 are the same as the corresponding first three characters of "Bigger", and "Bigger" is the larger string. Therefore, str5 <= "Bigger" is true. |

The program Ch4_StringComparisons.cpp at the Web site accompanying this book shows the results of the previous expressions.

## Compound (Block of) Statements

The if and if...else structures control only one statement at a time. Suppose, however, that you want to execute more than one statement if the expression in an if or if...else statement evaluates to true. To permit more complex statements, C++ provides a structure called a compound statement or a block of statements. A compound statement takes the following form:

```
{
    statement_1
    statement_2
    .
    .
    .
    statement_n
}
```

In general, a compound statement consists of one or more statements enclosed in curly braces, {and }. In an if or if...else structure, a compound statement functions as if it was a single statement. Thus, instead of having a simple two-way selection similar to the following code:

```
if (age > 18)
    cout << "Eligible to vote." << endl;
else
    cout << "Not eligible to vote." << endl;
```

you could include compound statements, similar to the following code:

```
if (age > 18)
{
    cout << "Eligible to vote." << endl;
    cout << "No longer a minor." << endl;
}
else
{
    cout << "Not eligible to vote." << endl;
    cout << "Still a minor." << endl;
}
```

The compound statement is very useful and will be used in most of the structured statements in this book.

## Multiple Selections: Nested if

In the previous sections, you learned how to implement one-way and two-way selections in a program. Some problems require the implementation of more than two alternatives. For example, suppose that if the checking account balance is more than $50,000, the interest rate is 7%; if the balance is between $25,000 and $49,999.99, the interest rate is 5%; if the balance is between $1,000 and $24,999.99, the interest rate is 3%; otherwise, the interest rate is 0%. This particular problem has four alternatives—that is, multiple selection paths. You can include multiple selection paths in a program by using an if...else structure if the action statement itself is an if or if...else statement. When one control statement is located within another, it is said to be nested.

Example 4-16 illustrates how to incorporate multiple selections using a nested if...else structure.

### EXAMPLE 4-16

Suppose that balance and interestRate are variables of type double. The following statements determine the interestRate depending on the value of the balance:

```
if (balance > 50000.00) //Line 1
    interestRate = 0.07; //Line 2
else //Line 3
    if (balance >= 25000.00) //Line 4
        interestRate = 0.05; //Line 5
    else //Line 6
        if (balance >= 1000.00) //Line 7
            interestRate = 0.03; //Line 8
        else //Line 9
            interestRate = 0.00; //Line 10
```

A nested if...else structure demands the answer to an important question: How do you know which else is paired with which if? Recall that in C++, there is no stand-alone else statement. Every else must be paired with an if. The rule to pair an else with an if is as follows:

**Pairing an else with an if:** In a nested if statement, C++ associates an else with the most recent incomplete if—that is, the most recent if that has not been paired with an else.

Using this rule, in Example 4-16, the else in Line 3 is paired with the if in Line 1. The else in Line 6 is paired with the if in Line 4, and the else in Line 9 is paired with the if in Line 7. This means that the block for each else extends from the else all the way to line 10.

To avoid excessive indentation, the code in Example 4-16 can be rewritten as follows:

```
if (balance > 50000.00) //Line 1
    interestRate = 0.07; //Line 2
else if (balance >= 25000.00) //Line 3
    interestRate = 0.05; //Line 4
else if (balance >= 1000.00) //Line 5
    interestRate = 0.03; //Line 6
else //Line 7
    interestRate = 0.00; //Line 8
```

The following examples will help you to see the various ways in which you can use nested if structures to implement multiple selection.

### EXAMPLE 4-17

Assume that score is a variable of type int. Based on the value of score, the following code outputs the grade:

```
if (score >= 90)
    cout << "The grade is A." << endl;
else if (score >= 80)
    cout << "The grade is B." << endl;
else if (score >= 70)
    cout << "The grade is C." << endl;
else if (score >= 60)
    cout << "The grade is D." << endl;
else
    cout << "The grade is F." << endl;
```

### EXAMPLE 4-18

Assume that all variables are properly declared, and consider the following statements:

```
if (temperature > 50)          //Line 1
    if (temperature > 80)      //Line 2
        cout << "Good day for swimming." << endl; //Line 3
    else                       //Line 4
        cout << "Good day for golfing." << endl;  //Line 5
else                           //Line 6
    cout << "Good day to play tennis." << endl;   //Line 7
```

In this C++ code, the else in Line 6 is paired with the if in Line 2, and the else in Line 6 is paired with the if in Line 1. Note that the else in Line 4 cannot be paired with the if in Line 1. If you pair the else in Line 4 with the if in Line 1, the if in Line 2 becomes the action statement part of the if in Line 1, leaving the else in Line 6 dangling. Also, the statements in Lines 2 through 5 form the statement part of the if in Line 1. The indentation does not determine the pairing, but should be used to communicate the pairing.

### EXAMPLE 4-19

Assume that all variables are properly declared, and consider the following statements:

```
if (temperature > 70)          //Line 1
    if (temperature > 80)      //Line 2
        cout << "Good day for swimming." << endl; //Line 3
    else                       //Line 4
        cout << "Good day for golfing." << endl;  //Line 5
```
