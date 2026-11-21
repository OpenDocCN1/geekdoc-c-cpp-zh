# # OVERLOADING OPERATORS

**NOTE** In Chapter 6 you learned that when a class defines an operator such as the plus sign has multiple meanings depending on the context, it is overloaded and supports polymorphism.

C# operators are the symbols you use to perform operations on objects. You have used many operators, including arithmetic operators (such as + and -) and logical operators (such as == and <). Separate actions can result from what seems to be the same operation or command. This occurs frequently in all computer programming languages, not just object-oriented languages. For example, in most programming languages and applications such as spreadsheets and databases, the + operator has a variety of meanings. A few of them include:*

+   * Alone before a value (called unary form), + indicates a positive value, as in the expression +7.

+   * Between two integers (called binary form), + indicates integer addition, as in the expression 5 + 9.

+   * Between two floating-point numbers (also called binary form), + indicates floating-point addition, as in the expression 6.4 + 2.1.

Expressing a value as positive is a different operation from using the + operator to perform arithmetic, so + is overloaded several times in that it can take one or two arguments and have a different meaning in each case. It also can take different operand types—you use a + to add two ints, two doubles, an int and a double, and a variety of other combinations. Each use results in different actions behind the scenes.

**NOTE** In addition to overloading, compilers often need to perform coercion, or implicit casting, when the + symbol is used with mixed arithmetic. For example, when an integer and floating-point number are added in C#, the integer is coerced into a floating-point number before the appropriate addition code executes. You learned about casting in Chapter 2.

Just as it is convenient to use a + between both integers and doubles to add them, it also can be convenient to use a + between objects, such as Employees or Books, to add them. To be able to use arithmetic symbols with your own objects, you must overload the symbols.

C# operators are classified as unary or binary, depending on whether they take one or two arguments, respectively. The rules for overloading are shown in the following list:

+   * The overloadable unary operators are:
+   + - ! ~ ++ -- true false

**NOTE** Although true and false are not used explicitly as operators in expressions, they are considered operators in Boolean expressions and in expressions involving the conditional operator and conditional logical operators.

+   * The overloadable binary operators are:
+   + - * / % & | ^ == != < > <= >=

+   * You cannot overload the following operators:
+   = && || ?? ?:: checked unchecked new typeof as is