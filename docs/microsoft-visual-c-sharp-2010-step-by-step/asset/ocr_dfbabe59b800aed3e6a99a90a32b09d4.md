The final statement displays the result of the calculation by assigning it to the Text property of the result text box. Remember that the Text property is a string and that the result of the calculation is an int, so you must convert the string to an int before assigning it to the Text property. This is what the ToString method of the int type does.

# The ToString Method

Every class in the .NET Framework has a ToString method. The purpose of ToString is to convert an object to its string representation. In the preceding example, the ToString method of the integer object, outcome, is used to convert the integer value of outcome to the equivalent string value. This conversion is necessary because the value is displayed in the Text property of the result text box—the Text property can contain only strings. When you create your own classes, you can define your own implementation of the ToString method to specify how your class should be represented as a string. You learn more about creating your own classes in Chapter 7, “Creating and Managing Classes and Objects.”

# Controlling Precedence

Precedence governs the order in which an expression’s operators are evaluated. Consider the following expression, which uses the + and * operators:

```
2 + 3 * 4
```

This expression is potentially ambiguous; do you perform the addition first or the multiplication first? The order of the operations matters because it changes the result:

+   - If you perform the addition first, followed by the multiplication, the result of the addition (2 + 3) forms the left operand of the * operator, and the result of the whole expression is 5 * 4, which is 20.

+   - If you perform the multiplication first, followed by the addition, the result of the multiplication (3 * 4) forms the right operand of the + operator, and the result of the whole expression is 2 + 12, which is 14.

In C#, the multiplicative operators (*, /, and %) have precedence over the additive operators (+ and –), so in expressions such as 2 + 3 * 4, the multiplication is performed first, followed by the addition. The answer to 2 + 3 * 4 is therefore 14.

You can use parentheses to override precedence and force operands to bind to operators in a different way. For example, in the following expression, the parentheses force the 2 and the 3 to bind to the + operator (making 5), and the result of this addition forms the left operand of the * operator to produce the value 20:

```
(2 + 3) * 4
```