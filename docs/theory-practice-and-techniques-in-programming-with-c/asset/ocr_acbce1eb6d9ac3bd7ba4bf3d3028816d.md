# C++ Static Functions

Static member functions have a class scope and they do not have access to the ‘this’ pointer of the class. When a member is declared as static, a static member of class, it has only one data for the entire class even though there are many objects created for the class. The main usage of static function is when the **programmer** wants to have a function which is accessible even when the class is not instantiated.

# Defining Static Function

**Static function** is defined by using the keyword static before the member function that is to be declared as static function.

> Static Function is not visible outside of its translation unit, which is the object file it is compiled into.

# Syntax

```
1. static return_data_type function_name()
2. //Static function defined with keyword static
3. {
4. statement1;
5. //Statements for execution inside static function
6. statement2;
7. ...
8. ...
9. }
```

For example if a function exforsys returning nothing is to be declared as staic function it is done as follows:

```
1. static void exforsys()
2. {
3. ... ;
4. ... ;
5. }
```

# Accessing Static Function

A normal member function is accessed using the object and an operator called the dot member access