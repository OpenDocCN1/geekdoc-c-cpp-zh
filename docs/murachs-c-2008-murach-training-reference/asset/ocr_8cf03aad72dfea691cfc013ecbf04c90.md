# How to code fields

Figure 12-6 shows how to code the fields that define the variables used by a class. A class can contain two types of fields: instance variables and static variables. This figure shows you how to work with instance variables. You'll learn about static variables in figure 12-10.

When you declare a field, you should use an access specifier to control the accessibility of the field. If you specify private as the access specifier, the field can be used only within the class that defines it. In contrast, if you specify public as the access specifier, the field can be accessed by other classes.

This figure shows two examples of field declarations. The first example declares a private field of type int. The second declares a public field of type double.

Note that although fields work like regular variables, they must be declared within the class body, not inside properties, methods, or constructors. That way, they're available throughout the entire class. In this book, all of the fields for a class are declared at the beginning of the class. However, when you read through code from other sources, you may find that the fields are declared at the end of the class or at other locations within the class.

This figure also presents another version of the Product class that uses public fields instead of properties. This works because the properties of the Product class that was presented in figure 12-3 didn't do anything except get and set the values of private fields. Because of that, you could just provide direct access to the fields by giving them public access as shown here. In some cases, though, a property will perform additional processing. Then, you'll need to use a property instead of a public field.

By the way, you may notice that the names of the public fields in this class and in the second example at the beginning of this figure begin with a capital letter. That's because these fields are used in place of properties, and the names of properties are usually capitalized. In contrast, the name of the private field in the first example begins with a lowercase letter because it can only be accessed within the class.