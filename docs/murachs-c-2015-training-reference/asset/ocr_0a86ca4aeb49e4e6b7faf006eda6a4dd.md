# How to work with structures

A structure is similar to a class, but it defines a value type rather than a reference type. Although structures require less memory and instantiate faster than classes, it’s generally considered a good programming practice to use them only for objects that contain a small amount of data and for objects that you want to work like the .NET value types, such as the int, decimal, and DateTime types.

# How to create a structure

Figure 12-22 shows how to create a structure. To do that, you can use the Code File template to create an empty code file. Then, you code a struct statement that names the structure. In the body of the structure, you can create members just as you can for classes. In fact, a structure can have all of the same types of members that a class can have, including fields, properties, methods, and events. Structures can also have static members as well as instance members. Structures can’t have auto-implemented properties, though.

To illustrate, consider the Product structure shown in this figure. It includes three private fields, a constructor that sets the values of those fields, three public properties that get and set the values of the fields, and a public method named GetDisplayText that formats the fields for display. This code is similar to code you would find in a class.

Note, however, that this structure doesn’t contain a parameterless constructor. That’s because the C# compiler always generates a default constructor, even if the structure contains other constructors. In contrast, if a class contains one or more constructors that accept parameters, a default constructor isn’t generated and a parameterless constructor must be included in the class.

Another difference between structures and classes is that if a structure contains a constructor that accepts parameters, the constructor must initialize all of the structure’s instance variables. That’s because a structure’s instance variables aren’t assigned default values like the instance variables of a class are. In the structure in this figure, for example, the constructor uses the three parameter values that are passed to the constructor to assign values to the three instance variables.

Notice here that the three assignment statements refer directly to the instance variables rather than to the properties associated with them. That’s because you can’t refer to the properties and methods of a structure until all of its instance variables have been initialized. Also notice that the this keyword used in these statements is required since the names of the parameters are the same as the names of the instance variables.