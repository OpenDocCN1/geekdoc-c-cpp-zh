![](bbox=[0.17, 0.11, 0.94, 0.38])

Figure 7-11 Typical execution of the application in Figure 7-10

# TWO TRUTHS AND A LIE: UNUSUAL USE: USING PRIVATE FUNCTIONS AND PUBLIC DATA

+   1. When you create a class, usually you want to make data items public so that client programs can use their data.
+   2. When you create a class, usually you want to make functions public to provide a means to access and manipulate the private data.
+   3. Although it is unusual, you can make functions private.

# CONSIDERING SCOPE WHEN DEFINING MEMBER FUNCTIONS

You already know about scope: a local variable is in scope only within the function in which it is declared. The scope resolution operator is a C++ operator that identifies a member function as being in scope within a class. It consists of two colons (::).

For example, the Customer class in Figure 7-12 contains two fields (one for the name and another to hold the balance due) and four functions (two that set the field values and two that display them). The headers for the functions signal that they are members of the Customer class by using the class name and scope resolution operator in front of the function identifiers.