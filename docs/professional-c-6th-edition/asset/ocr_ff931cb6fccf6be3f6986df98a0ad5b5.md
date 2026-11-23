```
case Custom:
{
    int someVariable { 42 };
    value = someVariable * 2;
    [[fallthrough]];
}
case Standard:
case Default:
    // Do something with value ...
    break;
}
```

When using a switch statement for enumerations, most compilers issue a warning when you don't handle all different enumerators, either by explicitly writing cases for each enumerator or by writing cases for only a selection of the enumerators in combination with a default case. However, it's recommended not to include a default case in a switch statement switching on enumerations. Instead, you should explicitly list all enumerators. The reason is that this makes the code less error prone when you later add more enumerators to the enumeration. In that case, if you forget to add any new enumerator to specific switch statements, the compiler will issue a warning instead of silently handling the new enumerator using the default case.

# Initializers for switch Statements

Just as for if statements, you can use initializers with switch statements. The syntax is as follows:

```
switch (<initializer>; <expression>) { <body> }
```

Any variables introduced in the `<initializer>` are available only in the `<expression>` and in the `<body>`. They are not available outside the switch statement.

# The Conditional Operator

C++ has one operator that takes three arguments, known as a ternary operator. It is used as a shorthand conditional expression of the form “if [something] then [perform action], otherwise [perform some other action]”. The conditional operator is represented by a ? and a : . The following code outputs “yes” if the variable i is greater than 2, and “no” otherwise:

```
printfn("{}" , (i > 2) ? "yes" : "no");
```

The parentheses around i > 2 are optional, so the following is equivalent:

```
printfn("{}" , i > 2 ? "yes" : "no");
```

The advantage of the conditional operator is that it is an expression, not a statement like the if and switch statements. Hence, a conditional operator can occur within almost any context. In the preceding example, the conditional operator is used within code that performs output. A convenient way to remember how the syntax is used is to treat the question mark as though the statement that comes before it really is a question. For example, “Is i greater than 2? If so, the result is “yes”; if not, the result is “no.”

# Logical Evaluation Operators

You have already seen a logical evaluation operator without a formal definition. The > operator compares two values. The result is true if the value on the left is greater than the value on the right. All logical evaluation operators follow this pattern—they all result in a true or false.