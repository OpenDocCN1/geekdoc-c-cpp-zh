| Operator | Description | Example |
| :--- | :--- | :--- |
| + | Concatenate (combine) strings | message="this is " + " a test"; |
| + | Add | result = 5 + 7; |
| - | Subtract | score = score - 1; |
| * | Multiply | total = quantity * price; |
| / | Divide | average = sum / 4; |
| % | Modulo (remainder) | remainder = sum % 4; |
| ++ | Increment | tries++; |
| -- | Decrement | total--; |

Along with these, there are also many other operators used in conditional statements; you’ll learn about these in Chapter 18, “Controlling Flow with Conditions and Loops.”

# ## Operator Precedence

When you use more than one operator in an expression, JavaScript uses rules of operator precedence to decide how to calculate the value. Table 16.1 lists the operators from lowest to highest precedence, and operators with highest precedence are evaluated first. For example, consider this statement:
result = 4 + 5 * 3;

If you try to calculate this result, there are two ways to do it. You could multiply 5 * 3 first and then add 4 (result: 19) or add 4 + 5 first and then multiply by 3 (result: 27). JavaScript solves this dilemma by following the precedence rules: Because multiplication has a higher precedence than addition, it first multiplies 5 * 3 and then adds 4, producing a result of 19.

Sometimes operator precedence doesn’t produce the result you want. For example, consider this statement:
result = a + b + c + d / 4;

This is an attempt to average four numbers by adding them all together, and then dividing by four. However, because JavaScript gives division a higher precedence than addition, it will divide the d variable by 4 before adding the other numbers, producing an incorrect result.

> **NOTE**
> If you’re familiar with any other programming languages, you’ll find that the operators and precedence in JavaScript work, for the most part, the same way as those in C, C++, and Java, as well as web scripting languages such as PHP