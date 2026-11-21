# How to use a structure

Figure 12-20 shows you how to use a structure. To start, you declare a variable with the structure type just as you would any other data type. For example, the first statement in the first code example declares a variable named p of type Product.

When you declare a variable with a structure type, an instance of that structure is created but values aren't assigned to its instance variables. Then, you must assign values to those variables before you can call any methods or get any property values of the structure. That's why the three assignment statements that follow the structure declaration in this figure set the values of the Code, Description, and Price properties before the last statement calls the GetDisplayText method.

Because an instance is automatically created when you declare a structure, you don't need to use the new keyword to create an instance. If you do use the new keyword, though, the instance variables are initialized with default values. This is illustrated by the statement in the second example. Because it uses the new keyword, the default constructor is called. Then, the code and description instance variables are set to null, and the price instance variable is set to 0.

The third example shows how to call the constructor of the Product structure that accepts three parameters. To do that, you use the new keyword just as you would for a class.