# 8.3 Program Logic

In this section we will discuss Boolean logic and how to use conditional statements with if/else. Lastly, we’ll talk about while loops for indefinite repetition. Conditional statements can also be written using the JavaScript switch statement, but we do not cover it in this book.

# 8.3.1 Comparison Operators

Comparison operators (also called relational operators) examine a pair of operands and produce a boolean result. If two operands are not of the same type, JavaScript automatically attempts to convert them into the same type. Table 8.15 summarizes the common comparison operators.

| Operator | Description |
|---|---|
| > | Greater than |
| >= | Greater than or equal |
| < | Less than |
| <= | Less than or equal |
| == | Equal (tests whether values match, ignoring types) |
| === | Strictly equal (tests whether both values and types match) |
| != | Not equal (tests whether values differ, ignoring types) |
| !== | Strictly not equal (tests whether either values or types do not match) |

Table 8.15 Comparison operators

All of the operators are familiar if you have read the chapters about PHP. If not, the === and !== operators are perhaps the only unfamiliar ones. Since JavaScript tries to automatically convert two operands of different types into two operands that can be compared, there are situations where you want to be able to actually test both value and type. The === and !== will test both for value and type while the == and != operators will test only for value. Table 8.16 demonstrates several kinds of tests.

| Expression | Result |
|---|---|
| 5 < 10.0 | true |
| 7 == "7" | true |
| 7 === "7" | false |
| 7 != "7.0" | false |
| 7 !== "7.0" | true |
| 42 < "hello" | false |
| 42 >= "hello" | false |
| 10 > "3 french hens" | false |

Table 8.16 Logical tests