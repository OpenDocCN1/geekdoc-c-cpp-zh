
these statements. This program will successively display three alert boxes. The first two boxes will contain the message A JavaScript exception can be anything, and the third will contain i = 3. Comments in the code point out small differences between some of the JavaScript keyword statements and their Java analogs.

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

## 4.7 Operators

In this section, we'll cover many of JavaScript's operators. Since most of these operators are similar to operators in Java and C++, our focus will not be on the basic functionality of the operators, but instead on some specific ways in which JavaScript operators differ from those in Java.

Before covering the operators themselves, let's review some terminology related to operators. A binary operator is one such as * that has two operands. Other operators, such as ! (the logical NOT operator) and typeof, have a single operand and are called unary operators. A unary operator may be either prefix, meaning that it precedes its operand, or postfix, meaning that it follows.

JavaScript also has one ternary operator that takes three operands: the conditional operator, which separates its first and second operands with a question mark (?) and its second and third operands with a colon (:). Although this operator also appears in Java and C++, you may not have used it before, so I'll describe it briefly here. The conditional operator provides a convenient means to code if-then-else logic within a single statement: the first operand (preceding the question mark) is treated as a Boolean value, and the overall expression evaluates to either the value of the second operand, if the Boolean value is true, or the value of the third operand otherwise. For example,

```
window.alert ( "Error " + (debugLevel>2 ? details : "" ) );
```

adds a string representing the value of the details variable to an output message if the relational expression debugLevel>2 evaluates to true. Otherwise, the empty string is appended to the message.

### 4.7.1 Precedence

Table 4.6 lists the JavaScript operators covered in this chapter, in order of their operator precedence. Recall that, in an unparenthesized expression, an operator of higher precedence is performed before one of lower precedence. Table 4.6 lists operators from highest to lowest precedence. As in most languages, parentheses can be used to override these default precedences, with innermost parenthesized subexpressions evaluated before those farther out.

The assignment, conditional, and prefix unary operators are right associative, which means that if there is a tie among multiple operators at the same precedence level, the rightmost operator is applied first. For example, an expression such as

```
a *= b += c
```

is equivalent to

```
a *= (b += c)
```

### TABLE 4.6 Precedence (High to Low) for Selected JavaScript Operators

| Operator Category | Operators |
| :--- | :--- |
| Object creation | new |
| Postfix unary | ++, -- |
| Prefix unary | delete, typeof, +, -, ~, ! |
| Multiplicative | *, /, % |
| Additive | +, - |
| Shift | <<, >>, >>> |
| Relational | <, >, <=, >= |
| (In)equality | ==, !=, ===, !== |
| Bitwise AND | & |
| Bitwise XOR | ^ |
| Bitwise OR | | |
| Logical AND | && |
| Logical OR | || |
| Conditional and assignment | ?, :, =, ^=, /%=, +=, -=, <<=, >>=, >>>=, &=, ^=, |= |

The postfix unary operators cannot be applied repeatedly. For example,

```
++ ++
```

is not a syntactically correct expression. Therefore, associativity does not apply to these operators. The remaining operators—those that are not in the conditional, assignment, or unary categories—are left associative, so ties among these operators are broken in favor of the leftmost operator.

Almost all of the operator symbols in Table 4.6 should already be familiar to you, either from your knowledge of Java or C++ or from material earlier in this chapter (two operators that are not found in Java or C++, === and !==, are covered in some detail later). However, many of these symbols have a somewhat different meaning in JavaScript than they do in Java or C++. We'll give an overview of the primary differences in the remainder of this section.

### 4.7.2 Type Conversion

One of the key differences between JavaScript and Java/C++ operators has to do with automatic type conversion. Let's begin with the additive and multiplicative operators +, -, *, /, and %. Each of these operators will convert its operands to Number (according to the rules of Table 4.4) if they are not already of this type. Thus, for example, the following is legal JavaScript code and outputs 3:

```
window.alert("5" - 2);
```

One exception to this conversion rule involves the + operator: much as in Java, if either or both of the operands of the + operator are of type String, then the non-String operand (if any) will automatically be converted to String and the two String operand values will be concatenated. (Use of the + operator in this way was illustrated in the calls to the alert() method within the high-low game program of Figure 4.4.)

Similarly, we learned earlier that if a String and a Number value are compared with a relational operator such as <, then the String will be converted to a Number before the comparison is performed. More generally, for each of the four relational operators listed in Table 4.6, unless both of its operands are of type String, the operands are converted to Number as needed before the comparison is performed. (Although a bit off the topic of conversions, note that relational expressions involving the special Infinity Number value generally behave as you would expect. For example, everything except Infinity is less than Infinity. The special NaN value, on the other hand, is treated as if it is not less than, equal to, or greater than any other value, including itself.)

If both operands to one of the relational operators or one of the operators == and != are of type String, then a lexicographical string comparison is performed. Recall that a lexicographical comparison of two strings s1 and s2 is performed as follows. String s1 is lexicographically less than string s2 if, at the first character position where the strings differ, the character value for s1 is numerically less than the corresponding character value for s2. If the strings do not differ in any character position, then s1 is lexicographically less than s2 if the length of s1 is less than the length of s2. If neither of these conditions holds, then the strings are lexicographically equal.

As you're probably aware, lexicographic comparisons of String objects in Java cannot be performed with relational or equality operators, but instead are normally performed with calls to methods such as equals() and compareTo(). For example, if str1 and str2 are two Java String objects, then to compare strings lexicographically we would normally use code such as

```
if (str1.equals(str2)) { ... }
```

On the other hand, if str3 and str4 are JavaScript variables containing String values, JavaScript's automatic type conversion feature allows us to instead write

```
if (str3 == str4) { ... }
```

The type conversion rules for the == and != operators generally follow the pattern we have seen earlier: if the operands are not both of type String, then both are typically converted to Number for comparison purposes. However, there are several exceptions. First, the value of the Undefined type (the type of a declared variable that has not been assigned a value) is considered equal to null, the one value of the Null type. Also, if one of the operands is an Object value and this object is an instance of the Date built-in object (described in Section 4.12.3), then the Object is converted to String instead of Number. Finally, if one of the operands is an Object value representing a host object rather than a native object, then the type conversion of the object is implementation dependent.

To allow for (in)equality comparisons without type conversion, JavaScript provides the two strict operators. The strict equality (===) operator evaluates to true only if both operands are of the same type (without conversion) and have exactly the same value. The strict inequality (!==) operator is of course just the logical NOT of strict equality. For values of type Object, the values are “the same” only if both operands are references to exactly the same object. If you’re not quite sure what an object reference is, this concept is covered in detail in Section 4.10.4. For now, it’s enough to know that this is how Java defines its == operator when applied to two Java objects (and in fact the JavaScript == operator also behaves this way when applied to two Object values).

Certain other operators perform natural automatic conversions. For example, each of the unary + and – operators converts its operand to Number (this is in fact all that the unary + operation does). Likewise, the logical AND, logical OR, and logical negation (!) operators will all convert their operands to Boolean as needed. (Technically, the logical AND and OR operators behave somewhat differently than this. But you can only use them in the normal way—within the condition expression of statements such as an if or while statement—then they will effectively behave as just described.)

### 4.7.3 Bit Operators

A JavaScript programmer cannot access the internal bit representation of a Number value. However, JavaScript does supply the same bit-level operators found in Java: bitwise ones complement (~); the bitwise AND, XOR, and OR operators; and the shift operators (Table 4.6). The JavaScript operators first convert their operands to 32-bit twos-complement integers by converting them to Number (Table 4.4) if needed, then truncating decimal values
