these statements. This program will successively display three alert boxes. The first two boxes will contain the message A JavaScript exception can be anything, and the third will contain i = 3. Comments in the code point out small differences between some of the JavaScript keyword statements and their Java analogs.

# 4.7 Operators

In this section, we'll cover many of JavaScript's operators. Since most of these operators are similar to operators in Java and C++, our focus will not be on the basic functionality of the operators, but instead on some specific ways in which JavaScript operators differ from those in Java.

Before covering the operators themselves, let's review some terminology related to operators. A binary operator is one such as * that has two operands. Other operators, such as ! (the logical NOT operator) and typeof, have a single operand and are called unary operators. A unary operator may be either prefix, meaning that it precedes its operand, or postfix, meaning that it follows.

JavaScript also has one ternary operator that takes three operands: the conditional operator, which separates its first and second operands with a question mark (?) and its second and third operands with a colon (:). Although this operator also appears in Java and C++, you may not have used it before, so I'll describe it briefly here. The conditional operator provides a convenient means to code if-then-else logic within a single statement: the first operand (preceding the question mark) is treated as a Boolean value, and the overall

```
// KeywordStmts.js
// Can use "var" to define a loop variable inside a 'for'
for (var i=1; i<3; i++) {
  switch (i) {
    // 'case' value can be any expression and data type,
    // not just constant int as in Java. Automatic
    // type conversion is performed if needed.
    case 1.0 + 2:
      window.alert("i = " + i);
      break;
    default:
      try {
        throw("A JavaScript exception can be anything");
        window.alert("This is not executed.");
      }
      // Do not supply exception data type in 'catch'
      catch (e) {
        window.alert("Caught: " + e);
      }
      break;
    }
  }
```

FIGURE 4.7 JavaScript program illustrating several keyword statements.