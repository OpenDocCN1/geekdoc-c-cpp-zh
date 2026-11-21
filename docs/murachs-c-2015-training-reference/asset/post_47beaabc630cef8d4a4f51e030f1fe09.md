
## Exercise 4-2 Enhance the Invoice Total application

This exercise will guide you through the process of enhancing the Invoice Total application of exercise 4-1 so it works like the application in figure 4-17. This will give you more practice in developing forms and working with data.

### Open the Invoice Total application and enhance the form

- 1. Open the application in the C:\C# 2015\Chapter 04\InvoiceTotalEnhanced directory.
- 2. Use the techniques that you learned in chapter 2 to enlarge the form and to add the new controls that are shown in figure 4-17 to the form.
- 3. Set the properties for each of the controls. You should be able to do this without any guidance, but try to name each control that's going to be referred to by code with the proper prefix followed by the name that identifies it in the form (like txtNumberOfInvoices).

### Add the code for the enhancements

- 4. Switch to the Code Editor and enter the three class variables shown in figure 4-17. These are the variables that will accumulate the data for all the invoices.
- 5. Enhance the code for the Click event of the Calculate button so it calculates and displays the new data. Try to do this without referring to figure 4-17.
- 6. Use the techniques you learned in chapter 3 to start the event handler for the Click event of the Clear Totals button. Then, add the code for this event. Here again, try to do this without referring to the code in figure 4-17.
- 7. Test the application and fix any errors until the application works properly. Be sure that it restarts properly when you click the Clear Totals button and enter another batch of invoices.

### Add more controls and code

- 8. Add two more labels and two more text boxes below the two columns of text boxes and labels on the right side of the form. The two labels should say "Largest invoice" and "Smallest invoice". The text boxes to the right of the labels should display the values for the largest invoice total and the smallest invoice total.
- 9. Add the code that makes this work. If you're new to programming, this may challenge you. (Hint: To find the smallest invoice total, use the Math.Min method to compare each invoice total to a variable that contains the smallest invoice total to that point. Then, replace the variable value with the smaller of the two invoice totals. To make this work for the first invoice, you can initialize this variable to a large number like the MaxValue member of the Decimal class.)
- 10. Test the application and fix any errors until the application works properly. Then, close the project.

## How to code control structures

In the last chapter, you learned how to write code that works with the most common data types. Now, you'll learn how to code the three types of control structures that are common to all modern programming languages: the selection, case, and iteration structures. When you finish this chapter, you'll be able to write applications that perform a wide range of logical operations.

- **How to code Boolean expressions**....................................138
- How to use the relational operators............................138
- How to use the logical operators...............................140
- **How to code conditional statements**.............................142
- How to code if-else statements.................................142
- How to code switch statements..................................144
- An enhanced version of the Invoice Total application...........146
- **How to code loops**................................................148
- How to code while and do-while loops ..........................148
- How to code for loops..........................................150
- Loops that use break and continue statements ..................152
- Debugging techniques for programs with loops ..................154
- **The Future Value application** ..................................156
- The design and property settings for the form .................156
- The code for the form .........................................158
- **Perspective** .....................................................160

### How to code Boolean expressions

When you code an expression that evaluates to a true or false value, that expression can be called a Boolean expression. Because you use Boolean expressions within the control structures you code, you need to learn how to code Boolean expressions before you learn how to code control structures.

### How to use the relational operators

Figure 5-1 shows how to use six relational operators to code a Boolean expression. These operators let you compare two operands, as illustrated by the examples in this figure. An operand can be any expression, including a variable, a literal, an arithmetic expression, or a keyword such as null, true, or false.

The first six expressions in this figure use the equality operator (==) to test if the two operands are equal. To use this operator, you must code two equals signs instead of one. That's because a single equals sign is used for assignment statements. As a result, if you try to code a Boolean expression with a single equals sign, your code won't compile.

The next expression uses the inequality operator (!=) to test if a variable is not equal to a string literal. The two expressions after that use the greater than operator (>) to test if a variable is greater than a numeric literal and the less than operator (<) to test if one variable is less than another. The last two expressions are similar, except they use the greater than or equal operator (>=) and less than or equal operator (<=) to compare operands.

If you want to include a Boolean variable in an expression, you often don't need to include the == or != operator. That's because a Boolean variable evaluates to a Boolean value by definition. So if isValid is a Boolean variable,

```
isValid
```

works the same as

```
isValid == true
```

When comparing numeric values, you usually compare values with the same data type. However, if you compare different types of numeric values, C# will automatically cast the value with the less precise type to the more precise type. For example, if you compare an int value to a decimal value, the int value will be cast to a decimal value before the comparison is performed.

If you're coming from another programming language such as Java, you may be surprised to find that you can also use some of these operators on strings, which are actually String objects. This is possible because C# allows classes and structures to define operators. In this case, since the String class defines the == and != operators, you can use these operators on strings.

### Relational operators

| Operator | Name | Description |
|---|---|---|
| == | Equality | Returns a true value if the left and right operands are equal. |
| != | Inequality | Returns a true value if the left and right operands are not equal. |
| > | Greater than | Returns a true value if the left operand is greater than the right operand. |
| < | Less than | Returns a true value if the left operand is less than the right operand. |
| >= | Greater than or equal | Returns a true value if the left operand is greater than or equal to the right operand. |
| <= | Less than or equal | Returns a true value if the left operand is less than or equal to the right operand. |

### Examples

```
firstName == "Frank"    // equal to a string literal
txtYears.Text == ""     // equal to an empty string
message == null         // equal to a null value
discountPercent == 2.3  // equal to a numeric literal
isValid == false        // equal to the false value
code == productCode     // equal to another variable

lastName != "Jones"     // not equal to a string literal

years > 0               // greater than a numeric literal
i < months              // less than a variable

subtotal >= 500         // greater than or equal to a literal value
quantity <= reorderPoint // less than or equal to a variable
```

### Description

- You can use the _relational operators_ to create a _Boolean expression_ that compares two operands and returns a Boolean value.
- To compare two operands for equality, make sure you use two equals signs. If you use a single equals sign, the compiler will interpret it as an assignment statement, and your code won't compile.
- When comparing strings, you can only use the equality and inequality operators.
- If you compare two numeric operands with different data types, C# will cast the less precise operand to the type of the more precise operand.
