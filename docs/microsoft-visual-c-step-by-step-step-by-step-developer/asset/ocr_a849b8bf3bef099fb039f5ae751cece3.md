# # Operator overloading

After completing this chapter, you will be able to:

+   - Explain how operator overloading works.
+   - Write increment and decrement operators for your own types.
+   - Understand the nuances of operators in structs and classes.
+   - Explain the need to implement some operators as pairs.
+   - Override operators in a struct, and implement custom equality operators.
+   - Implement implicit and explicit conversion operators for your own types.

The examples throughout this book make great use of the standard operator symbols (such as + and -) to perform standard operations (such as addition and subtraction) on types (such as int and double). Many of the built-in types come with their own predefined behaviors for each operator. You can also define how operators should behave in your own structures and classes, which is the subject of this chapter.

# ## Understanding operators

It's worth recapping some of the fundamental aspects of operators before delving into the details of how they work and how you can overload them. The following list summarizes these aspects:

+   - You use operators to combine operands into expressions. Each operator has its own semantics, which are dependent on the type it works with. For example, the addition (+) operator means add when you use it with numeric types or concatenate when you use it with strings.
+   - Each operator has a precedence. For example, the multiplication (*) operator has a higher precedence than the + operator. This means that the expression a + b * c is the same as a + (b * c).