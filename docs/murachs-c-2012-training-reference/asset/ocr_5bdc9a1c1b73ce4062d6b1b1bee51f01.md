# How to work with strings

In the topics that follow, you'll learn some basic skills for working with the string data type. These skills should be all you need for many of your applications. Then, in chapter 9, you'll learn the skills you need for advanced string operations.

# How to declare and initialize a string

A string can consist of any letters, numbers, and characters. Figure 4-8 summarizes the techniques that you can use to work with string variables. To start, you use the string keyword to declare a string. Then, you can assign a string literal to a string by enclosing the characters within double quotes.

To assign an empty string to a variable, you can code a set of double quotes with nothing between them. You do that when you want the string to have a value, but you don't want it to contain any characters. A third alternative is to assign a null value to a string by using the null keyword, which usually indicates that the value of the string is unknown.

# How to join and append strings

Figure 4-9 also shows how to join, or concatenate, two or more strings into one string. To do that, you use the + operator as shown in the second example in this figure. Here, two string variables are concatenated with a string literal that consists of one space. The result is then stored in another string variable.

You can also join a string with a value data type. This is illustrated in the third example in this figure. Here, a variable that's defined with the double data type is appended to a string. When you use this technique, C# automatically converts the value to a string.

You can also use the + and += operators to append a string to the value of a string variable. This is illustrated in the last two examples in this figure. Notice that when you use the + operator, you include the string variable in the expression that you're assigning to this variable. In contrast, when you use the += operator, you can omit the string variable from the expression. Because of that, it's common to use this operator to simplify your code.