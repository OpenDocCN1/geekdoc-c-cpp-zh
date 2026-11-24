
is a palindrome.

Enter string: madam I'm adam

madam I'm adam

is not a palindrome

Hint: Use the substr function within a loop to extract and print the characters one by one from the string, starting at the end of the string; at the same time, extract the corresponding character starting at the beginning of the string to compare with it.

Use a prompting message, meaningful variable names, proper indentation, and appropriate comments. Thoroughly test the program using your own data sets.

- 7. You're working for a company that's building an email list from files of mail messages. Your boss would like you to write a program that reads a file called mail.dat, and that outputs every string containing the @ sign to file addresses.dat. For the purpose of this project, a string is defined as it is by the C++ stream reader—a contiguous sequence of non-whitespace characters. Given the data

```
From: sharon@marzipan.edu
Date: Wed, 13 Aug 2003 17:12:33 EDT
Subject: Re: hi
To: john@meringue.com
John,
Dave's email is dave_smith@icing.org.
ttyl,
```

the program would output the following information on file addresses.dat:

sharon@marzipan.edu
john@meringue.com
dave_smith@icing.org.

Use meaningful variable names, proper indentation, and appropriate comments. Thoroughly test the program using your own data sets.

## Case Study Follow-Up

- 1. The first version of program **Acoustic** remembers the reading number of the highest reading. If there are multiple readings with the same value, it remembers only the first one. Change the program so that it remembers the last of these values instead. *Hint:* You need to add only one character to the program.

- 2. The second version of program **Acoustic** keeps track of the lowest dip in the readings. If there are two dips that are equal, it remembers the first one. Change the program so that it remembers the last one.

- 3. Does the loop in program **Acoustic** use a priming read?

- 4. Which type of loop, event-controlled or count-controlled, is used in program **Acoustic**?

- 5. The problem for the Case Study states that the readings are on a file. They could equally well have been entered from the keyboard. Change the revised program so that the values are entered in real time.

- 6. How might you determine whether it is better to enter data from a file or from the keyboard?

- 7. Discuss how you might go about devising a test plan for program **Acoustic**.

## 7

## Additional Control Structures

### KNOWLEDGE GOALS

- To know how to choose the most appropriate looping statement for a given problem.
- To understand the purpose of the Break and Continue statements.
- To be familiar with specialized C++ operators and expressions.

### SKILL GOALS

*To be able to:*

- Write a Switch statement for a multiway branching problem.
- Write a Do-While statement and contrast it with a While statement.
- Write a For statement to implement a count-controlled loop.
- Cast a value from one type to another.

In the preceding chapters, we introduced C++ statements for sequence, selection, and loop structures. In some cases, we introduced more than one way of implementing these structures. For example, selection may be implemented by an If-Then structure or an If-Then-Else structure. The If-Then statement is sufficient to implement any selection structure, but C++ provides the If-Then-Else statement for convenience because the two-way branch is frequently used in programming.

This chapter introduces five new statements that are also nonessential to, but nonetheless convenient for, programming. One, the Switch statement, makes it easier to write selection structures that have many branches. Two new looping statements, For and Do-While, make it easier to program certain types of loops. The other two statements, Break and Continue, are control statements that are used as part of larger looping and selection structures.

### 7.1 The Switch Statement

The Switch statement is a selection control structure that allows us to list any number of branches. In other words, it is a control structure for multiway branches. A Switch is similar to nested If statements. The value of the switch expression—an expression whose value is matched with a label attached to a branch—determines which one of the branches is executed. For example, look at the following statement:

Switch expression The expression whose value determines which switch label is selected. It cannot be a floating-point or string expression.

```
switch (letter)
{
    case 'X' : Statement1;
    break;
    case 'L' :
    case 'M' : Statement2;
    break;
    case 'S' : Statement3;
    break;
    default : Statement4;
}
Statement5;
```

In this example, letter is the switch expression. The statement means “If letter is 'X', execute Statement1 and break out of the Switch statement, and proceed with Statement5. If letter is 'L' or 'M', execute Statement2 and break out to Statement5. If letter is 'S', execute Statement3 and go to Statement5. If letter is none of the characters mentioned, execute Statement4 and exit to Statement5.” The Break statement causes an immediate exit from the Switch statement. We’ll see shortly what happens if we omit the Break statements.

The syntax template for the Switch statement is

### SwitchStatement

```
switch ( IntegralOrEnumExpression )
{
    SwitchLabel ... Statement
    ...
}
```

IntegralOrEnumExpression is an expression of integral type—char, short, int, long, bool—or of enum type (we discuss enum in Chapter 10). The optional SwitchLabel in front of a statement is either a case label or a default label: SwitchLabel

```
{ case ConstantExpression :
    default :
```

In a case label, ConstantExpression is an integral or enum expression whose operands must be literal or named constants. The following are examples of constant integral expressions (where CLASS_SIZE is a named constant of type int):

- 3
- CLASS_SIZE
- 'A'
- 2 * CLASS_SIZE + 1

The data type of ConstantExpression is coerced, if necessary, to match the type of the switch expression.

In our opening example that tests the value of letter, the case labels have the following form:

```
case 'X' :
case 'L' :
case 'M' :
case 'S' :
```

As that example shows, a single statement may be preceded by more than one case label. Each case value may appear only once in a given Switch statement. If a value appears more than once, a syntax error results. Also, there can be only one default label in a Switch statement.

The flow of control through a Switch statement goes like this. First, the switch expression is evaluated. If this value matches one of the values in the case labels, control branches to the statement following that case label. From there, control proceeds sequentially until either a Break statement or the end of the Switch statement is encountered. If the value of the switch expression doesn't match any case value, then one of two things happens. If there is a default label, control branches to the statement following that label. If there is no default label, all statements within the Switch are skipped and control simply proceeds to the statement following the entire Switch statement.

The following Switch statement prints an appropriate comment based on a student's grade (grade is of type char):

```
{
    switch (grade)
    {
        case 'A' : cout << "Good Work";
                   break;
        case 'B' : cout << "Average Work";
                   break;
        case 'D' :
        case 'F' : cout << "Poor Work";
                   numberInTrouble++;
                   break; // Unnecessary, but a good habit
    }
}
```

Notice that the final Break statement is unnecessary. Programmers often include it anyway, because it's easier to insert another case label at the end if a Break statement is already present.

If grade does not contain one of the specified characters, none of the statements within the Switch is executed. Unless a precondition of the Switch statement is that grade is definitely one of 'A', 'B', 'C', 'D', or 'F', it would be wise to include a default label to account for an invalid grade: switch (grade) {

```
    case 'A' : cout << "Good Work";
               break;
    case 'B' : cout << "Average Work";
               break;
    case 'C' : cout << "Average Work";
               break;
    case 'D' :
    case 'F' : cout << "Poor Work";
               numberInTrouble++;
               break;
    default : cout << grade << " is not a valid letter grade.";
              break;
}
```

A Switch statement with a Break statement after each case alternative behaves exactly like an If-Then-Else-If control structure. For example, our Switch statement is equivalent to the following code:
