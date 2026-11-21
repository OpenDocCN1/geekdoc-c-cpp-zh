# # Chapter 15
# Implementing Properties to Access Fields

After completing this chapter, you will be able to:

+   - Encapsulate logical fields by using properties.
+   - Control read access to properties by declaring get accessors.
+   - Control write access to properties by declaring set accessors.
+   - Create interfaces that declare properties.
+   - Implement interfaces containing properties by using structures and classes.
+   - Generate properties automatically based on field definitions.
+   - Use properties to initialize objects.

The first two parts of this book have introduced the core syntax of the C# language and have shown you how to use C# to build new types by using structures, enumerations, and classes. You have also seen how the runtime manages the memory used by variables and objects when in a program runs, and you now understand the life cycle of C# objects. The chapters in Part III, “Creating Components,” build on this information, showing you how to use C# to create reusable components—functional classes that you can reuse in many different applications.

This chapter looks at how to define and use properties to encapsulate fields and data in a class. Previous chapters have emphasized that you should make the fields in a class private and provide methods to store values in them and to retrieve their values. This approach provides safe and controlled access to fields and enables you to encapsulate additional logic and rules concerning the values that are permitted. However, the syntax for accessing a field in this way is unnatural. When you want to read or write a variable, you normally use an assignment statement, so calling a method to achieve the same effect on a field (which is, after all, just a variable) feels a little clumsy. Properties are designed to alleviate this awkwardness.