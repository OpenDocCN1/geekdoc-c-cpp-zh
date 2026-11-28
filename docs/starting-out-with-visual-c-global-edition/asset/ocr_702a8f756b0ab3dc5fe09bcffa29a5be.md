# 3.2 A First Look at Variables

**CONCEPT:** A variable is a storage location in memory that is represented by a name.

Most programs store data in the computer's memory and perform operations on that data. For example, consider the typical online shopping experience: you browse a Web site and add the items that you want to purchase to the shopping cart. As you add items to the shopping cart, data about those items is stored in memory. Then, when you click the checkout button, a program running on the Web site's computer calculates the cost of all the items you have in your shopping cart, applicable sales taxes, shipping costs, and the total of all these charges. When the program performs these calculations, it stores the results in the computer's memory.

Programs use variables to store data in memory. A **variable** is a storage location in memory that is represented by a name. For example, a program that manages a company's customer mailing list might use a variable named `lastName` to hold a customer's last name, a variable named `firstName` to hold the customer's first name, a variable named `address` to hold the customer's mailing address, and so forth.

In C#, you must declare a variable in a program before you can use it to store data. You do this with a **variable declaration**, which specifies two things about the variable:

+   1. The variable's data type, which is the type of data the variable will hold
+   2. The variable's name

A variable declaration statement is written in this general format:

```
DataType VariableName;
```

Let's take a closer look at each of these.

# Data Type

A variable's **data type** indicates the type of data that the variable will hold. Before you declare a variable, you need to think about the type of value that will be stored in the variable. For example, will the variable hold a string or a number? If it will hold a number, what kind of number will it be, an integer or a real number? When you have determined the kind of data that the variable will hold, you select one of the data types that C# provides for a variable.

The C# language provides many data types for storing fundamental types of data, such as strings, integers, and real numbers. These data types are known as **primitive data types**. We will look at several of them in this chapter.

# Variable Name

A **variable name** identifies a variable in the program code. When naming a variable, you should always choose a meaningful name that indicates what the variable is used for. For example, a variable that holds the temperature might be named `temperature`, and a variable that holds a car's speed might be named `speed`. You may be tempted to give variables short, nondescript names such as `x` or `b2`, but names such as these give no clue as to the purpose of the variable.

In addition, there are some specific rules that you must follow when naming a variable. The same rules for identifiers that apply to control names also apply to variable names. We discussed these rules in Chapter 2, but we review them now:

+   • The first character must be one of the letters a through z or A through Z or an underscore character ( _ ).