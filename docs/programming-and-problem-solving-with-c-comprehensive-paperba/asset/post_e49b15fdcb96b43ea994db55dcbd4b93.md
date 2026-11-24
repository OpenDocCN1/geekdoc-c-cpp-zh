
```cpp
else if (temperature > 70)
    cout << "tennis." << endl;
else if (temperature > 32)
    cout << "golf." << endl;
else if (temperature > 0)
    cout << "skiing." << endl;
else
    cout << "dancing." << endl;
return 0;
}
```

To understand how the If-Then-Else-If structure in this program works, consider the branch that tests for temperature greater than 70. If it has been reached, we know that temperature must be less than or equal to 85 because that condition causes this particular else branch to be taken. Thus we need to test only whether temperature is above the bottom of this range (> 70). If that test fails, then we enter the next else-clause knowing that temperature must be less than or equal to 70. Each successive branch checks the bottom of its range until we reach the final else, which takes care of all the remaining possibilities. If the ranges aren't consecutive, however, we must test the data value against both the highest and lowest values of each range. We still use an If-Then-Else-If because that is the best structure for selecting a single branch from multiple possibilities, and we may arrange the ranges in consecutive order to make them easier for a human reader to follow. In such a case, there is no way to reduce the number of comparisons when there are gaps between the ranges.

### The Dangling else

When If statements are nested, you may find yourself confused about the if-else pairings. That is, to which if does an else belong? For example, suppose that if a student's average is below 60, we want to print "Failing"; if the average is at least 60 but less than 70, we want to print "Passing but marginal"; and if it is 70 or greater, we don't want to print anything. We code this information with an If-Then-Else nested within an If-Then:

```cpp
if (average < 70.0)
    if (average < 60.0)
        cout << "Failing";
    else
        cout << "Passing but marginal";
```

How do we know to which if the else belongs? Here is the rule that the C++ compiler follows: In the absence of braces, an else is always paired with the closest preceding if that doesn't already have an else paired with it. We indented the code to reflect this pairing. Suppose we write the fragment like this:

```cpp
if (average >= 60.0)    // Incorrect version
    if (average < 70.0)
        cout << "Passing but marginal";
else
    cout << "Failing";
```

Here we want the else branch attached to the outer If statement, not the inner If, so we indent the code as you see it. Of course, indentation does not affect the execution of the code. Even though the else aligns with the first if, the compiler pairs it with the second if. An else that follows a nested If-Then is called a dangling else. It doesn't logically belong with the nested if but is attached to it by the compiler.

To attach the else to the first if, not the second, you can turn the outer then-clause into a block:

```cpp
if (average >= 60.0) // Correct version
    if (average < 70.0)
        cout << "Passing but marginal";
else
    cout << "Failing";
```

The { } pair indicates that the inner if statement is complete, so the else must belong to the outer if.

- 5.4.1 What purpose does a nested branch serve? (pp. 203–205)
- 5.4.2 Write nested if statements to print messages indicating whether a temperature is below freezing, freezing, above freezing but not boiling, or boiling and above. (pp. 203–205)
- 5.4.3 What type of control structure do we have when an if statement is within another if statement? (p. 203)
- 5.4.4 What type of branching control structure is used when we have many (more than 2) alternative courses of action? (p. 204)
- 5.4.5 What problem does a C++ compiler solve using the rule: In the absence of braces, an else is always paired with the closest preceding if that doesn't already have an else paired with it. (p. 206)

## 5.5 Logical Operators

In mathematics, the logical (or Boolean) operators AND, OR, and NOT take logical expressions as operands. C++ uses special symbols for the logical operators: && (for AND), || (for OR), and ! (for NOT). By combining relational operators with logical operators, we can make more complex assertions. For example, in the last section we used two if statements to determine if an average was greater than 60.0 but less than 70.0. In C++, we would write the expression this way:

```
average >= 60.0 && average < 70.0
```

The AND operation (&&) requires both relationships to be true for the overall result to be true. If either or both of the relationships is false, the entire result is false.

The OR operation (||) takes two logical expressions and combines them. If either or both are true, the result is true. Both values must be false for the result to be false. For example, we can determine whether the midterm grade is an A or the final grade is an A. If either the midterm grade or the final grade equals A, the assertion is true. In C++, we write the expression like this:

```
midtermGrade == 'A' || finalGrade == 'A'
```

The && and || operators always appear between two expressions; they are binary (two-operand) operators. The NOT operator (!) is a unary (one-operand) operator. It precedes a single logical expression and gives its opposite as the result. If (grade == 'A') is false, then !(grade == 'A') is true. NOT gives us a convenient way of reversing the meaning of an assertion. For example,

```
!(hours > 40)
```

is the equivalent of

```
hours <= 40
```

In some contexts, the first form is clearer; in others, the second makes more sense.

The following pairs of expressions are equivalent:

| Expression | Equivalent Expression |
| :--- | :--- |
| !(a == b) | a != b |
| !(a >= b || a == c) | a < b && a != c |
| !(a == b && c > d) | a != b || c <= d |

Take a close look at these expressions to be sure you understand why they are equivalent. Try evaluating them with some values for a, b, c, and d. Notice the pattern: The expression on the left is just the one to its right with ! added and the relational and logical operators reversed (for example, == instead of != and || instead of &&). Remember this pattern. It allows you to rewrite expressions in the simplest form.3

Logical operators can be applied to the results of comparisons. They can also be applied directly to variables of type bool. For example, instead of writing

```
isElector = (age >= 18 && district == 23);
```

to assign a value to the Boolean variable isElector, we could use two intermediate Boolean variables, isVoter and isConstituent:

```
isVoter = (age >= 18);
isConstituent = (district == 23);
isElector = isVoter && isConstituent;
```

The following two tables summarize the results of applying && and || to a pair of logical expressions (represented here by Boolean variables x and y).

| Value of x | Value of y | Value of x && y |
| :--- | :--- | :--- |
| true | true | true |
| true | false | false |
| false | true | false |
| false | false | false |

| Value of x | Value of y | Value of x \|\| y |
| :--- | :--- | :--- |
| true | true | true |
| true | false | true |
| false | true | true |
| false | false | false |

The following table summarizes the results of applying the ! operator to a logical expression (represented by Boolean variable x):

| Value of x | Value of !x |
| :--- | :--- |
| true | false |
| false | true |

Technically, the C++ operators !, &&, and || are not required to have logical expressions as operands. Their operands can be of any simple data type, even floating-point types. If an operand is not of type bool, its value is temporarily coerced to type bool as follows: A 0 value is coerced to false, and any nonzero value is coerced to true. As an example, you sometimes encounter C++ code that looks like this:

```cpp
float height;
bool badData;
.
.
.
cin >> height;
badData = !height;
```

The assignment statement says to set badData to true if the coerced value of height is false. That is, the statement is really saying, “Set badData to true if height equals 0.0.” Although this assignment statement works correctly in the C++ language, the following statement is more readable:

```
badData = (height == 0.0);
```

Throughout this text we apply the logical operators only to logical expressions, not to arithmetic expressions.

Caution: It’s easy to confuse the logical operators && and || with two other C++ operators, & and |. We don’t discuss the & and | operators here, but we’ll tell you that they are used for manipulating individual bits within a memory cell—a role quite different from that of the logical operators. If you accidentally use & instead of &&, or | instead of ||, you won’t get an error message from the compiler, but your program probably will compute wrong answers. Some programmers pronounce && as “and-and” and || as “or-or” to avoid making mistakes.

The preceding assignment statement can also be implemented using an If statement. That is,

```
badData = (height == 0.0);
```

can be implemented as

```cpp
if (height == 0.0)
    badData = true;
else
    badData = false;
```

As you can see, the first form is simpler to write and, with a little practice, is easier to read.

The following application sets the Boolean variables walk, movie, and book to true or false depending on what the temperature is and whether it is raining. An If statement is then used to print the results.
