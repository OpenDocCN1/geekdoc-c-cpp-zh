
| Operator | Sample expression | Explanation |
|---|---|---|
| ++ (prefix increment) | ++a | Increments a by 1 and uses the new value of a in the expression in which a resides. |
| ++ (postfix increment) | a++ | Increments a by 1, but uses the original value of a in the expression in which a resides. |
| -- (prefix decrement) | --b | Decrements b by 1 and uses the new value of b in the expression in which b resides. |
| -- (postfix decrement) | b-- | Decrements b by 1 but uses the original value of b in the expression in which b resides. |

Fig. 5.15 | Increment and decrement operators.

Using the postfix increment (or decrement) operator to add 1 to (or subtract 1 from) a variable is known as postincrementing (or postdecrementing). This causes the current value of the variable to be used in the expression in which it appears; then the variable's value is incremented (decremented) by 1.

> Good Programming Practice 5.4
> Unlike binary operators, the unary increment and decrement operators as a matter of style should be placed next to their operands, with no intervening spaces.

## 5.13.1 Prefix Increment vs. Postfix Increment

Figure 5.16 demonstrates the difference between the prefix-increment and postfix-increment versions of the ++ operator. The decrement operator (--) works similarly.

```csharp
// Fig. 5.16: Increment.cs
// Prefix increment and postfix increment operators.

using System;

class Increment
{
   static void Main()
   {
      // demonstrate postfix increment operator
      int c = 5; // assign 5 to c
      Console.WriteLine("c before postincrementing: {0}"); // displays 5
      Console.WriteLine("c postincrementing: {0}"); // displays 5
      Console.WriteLine("c after postincrement: {0}"); // displays 6
```

Fig. 5.16 | Prefix-increment and postfix-increment operators. (Part 1 of 2.)

```csharp
Console.WriteLine(); // skip a line

// demonstrate prefix increment operator
c = 5; // assign 5 to c
Console.WriteLine( "{0} before preincrement: {1}", // displays 5
    c);
Console.WriteLine( "{0} preincrementing c: {1}", // displays 6
    ++c ); // preincrementing c: {1} // displays 6
Console.WriteLine( "{0} after preincrement: {1}", // displays 6
    c );
}
```

c before postincrement: 5
c after postincrement: 6
c before preincrement: 5
c after preincrement: 6

Fig. 5.16 | Prefix-increment and postfix-increment operators. (Part 2 of 2.)

Line 10 initializes the variable c to 5, and line 11 outputs c’s initial value. Line 12 outputs the value of the expression c++. This expression postincrements the variable c, so c’s original value (5) is output, then c’s value is incremented (to 6). Thus, line 12 outputs c’s initial value (5) again. Line 13 outputs c’s new value (6) to prove that the variable’s value was indeed incremented in line 12.

Line 18 resets c’s value to 5, and line 19 outputs c’s value. Line 20 outputs the value of the expression ++c. This expression preincrements c, so its value is incremented; then the new value (6) is output. Line 21 outputs c’s value again to show that the value of c is still 6 after line 20 executes.

## 5.13.2 Simplifying Increment Statements

The arithmetic compound assignment operators and the increment and decrement operators can be used to simplify statements. For example, the three assignment statements in Fig. 5.13 (lines 24, 28 and 32)

```
passes = passes + 1;
failures = failures + 1;
studentCounter = studentCounter + 1;
```

can be written more concisely with compound assignment operators as

```
passes += 1;
failures += 1;
studentCounter += 1;
```

and even more concisely with prefix-increment operators as

```
++passes;
++failures;
++studentCounter;
```

or with postfix increment operators as

```
passes++;
failures++;
studentCounter++;
```

When incrementing or decrementing a variable in a statement by itself, the prefix increment and postfix increment forms have the same effect, and the prefix decrement and postfix decrement have the same effect. It's only when a variable appears in the context of a larger expression that the prefix increment and postfix increment have different results (and similarly for the prefix decrement and postfix decrement).

### Common Programming Error 5.5

Attempting to use the increment or decrement operator on an expression other than one to which a value can be assigned is a syntax error. For example, writing ++(x + 1) is a syntax error, because (x + 1) is not an expression to which a value can be assigned.

## 5.13.3 Operator Precedence and Associativity

Figure 5.17 shows the precedence and associativity of the operators introduced to this point. The operators are shown from top to bottom in decreasing order of precedence. The second column describes the associativity of the operators at each level of precedence. The conditional operator (?:); the unary operators prefix increment (++), prefix decrement (--), plus (+) and minus (-); the cast operators; and the assignment operators, +=, -=, *=, /= and %= associate from right to left. All the other operators in the operator chart in Fig. 5.17 associate from left to right. The third column names the groups of operators.

| Operators | Associativity | Type |
|---|---|---|
| . new ++(postfix) --(postfix) (type) | left to right | highest precedence |
| ++ -- + - (type) | right to left | unary prefix |
| * / % | left to right | multiplicative |
| + - | left to right | additive |
| < <= > >= | left to right | relational |
| == != | left to right | equality |
| ? : | right to left | conditional |
| = += -= *= /= %= | right to left | assignment |

Fig. 5.17 | Precedence and associativity of the operators discussed so far.

## 5.14 Simple Types

The table in Appendix B lists C#'s 13 simple types. Like its predecessor languages C and C++, C# requires all variables to have a type.

In C and C++, you frequently have to write separate versions of apps to support different computer platforms, because the simple types are not guaranteed to be identical from computer to computer. For example, an int value on one machine might be represented by 16 bits (2 bytes) of storage, while an int value on another machine might be represented by 32 bits (4 bytes) of storage. In C#, int values are always 32 bits (4 bytes). In fact, all C# numeric types have fixed sizes, as is shown in Appendix B.

Each type in Appendix B is listed with its size in bits (there are eight bits to a byte) and its range of values. Because the designers of C# want it to be maximally portable, they use internationally recognized standards for both character formats (Unicode; http://www.unicode.org) and floating-point numbers (IEEE 754; http://groups.ieee.org/groups/754/).

Recall that variables of simple types declared outside of a method as instance variables of a class are automatically assigned default values unless explicitly initialized. Instance variables of types char, byte, sbyte, short, ushort, int, uint, long, ulong, float, double, and decimal are all given the value 0 by default. Instance variables of type bool are given the value false by default. Similarly, reference-type instance variables are initialized by default to the value null.

## 5.15 Wrap-Up

This chapter presented basic problem-solving techniques that you'll use in building classes and developing methods for these classes. We demonstrated how to construct an algorithm, then how to refine the algorithm through several phases of pseudocode development, resulting in C# code that can be executed as part of a method. The chapter showed how to use top-down, stepwise refinement to plan out the specific actions that a method must perform and the order in which the method must perform these actions.

Only three types of control statements—sequence, selection and iteration—are needed to develop any algorithm. Specifically, we demonstrated the if and if...else selection statements and the while iteration statement. These are some of the building blocks used to construct apps. We used control-statement stacking to compute the total and the average of a set of student grades with counter- and sentinel-controlled iteration, and we used control-statement nesting to analyze and make decisions based on a set of exam results. We introduced C#'s compound assignment, unary cast, conditional (?), increment and decrement operators. Finally, we discussed the simple types. In Chapter 6, we continue our discussion of control statements, introducing the for, do...while and switch statements.

## Summary

## Section 5.2 Algorithms

- An algorithm is a procedure for solving a problem in terms of the actions to execute and the order in which these actions execute.

- Specifying the order in which statements (actions) execute in an app is called program control.
