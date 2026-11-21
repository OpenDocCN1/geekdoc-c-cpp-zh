placed in class libraries that can be used by more than one project. You'll learn how to work with class libraries in chapter 16.

A third advantage is that you can run different layers on different servers to improve performance. In that case, a three-layered architecture is often referred to as a three-tiered architecture. But often, these terms are used interchangeably without implying how the layers are implemented in terms of hardware.

# The members you can define within a class

As you already know, the members of a class include its properties, methods, and events. Throughout this book, you've seen many examples of applications that work with the .NET Framework classes and their members. You've also used the constructors of these classes to create objects, and these constructors are just a special type of method that's executed when an object is created.

The classes you design yourself can also have properties, methods, constructors, and events. For example, figure 12-2 presents the members of a Product class that can be used to work with products. This class has three properties that store the code, description, and price for each product; a method named GetDisplayText that returns a formatted string that contains the code, description, and price for a product; and two constructors that create instances of the class.

The second table in this figure lists all the different types of members a class can have. You already know how to code constants, and you know the basic skills for coding methods. By the time you finish the chapters in this section, you'll know how to create the other types of members as well.

Of course, not every class you create will contain all these types of members. In fact, most classes will have just properties, methods, and constructors. But it's important to know about all possible member types so you'll be able to decide which types are appropriate for the classes you create.

This figure also reviews the basic concepts of object-oriented programming that were first introduced in chapter 3. In addition, it presents a fundamental concept of object-oriented programming that you may not be familiar with. This is the concept of encapsulation.

Encapsulation lets the programmer hide, or encapsulate, some of the data and operations of a class while exposing others. For example, although a property or method of a class can be called from other classes, its implementation is hidden within the class. That way, users of the class can think of it as a black box that provides useful properties and methods. This also means that you can change the code within a class without affecting the other classes that use it. This makes it easier to enhance or change an application because you only need to change the classes that need changing. You'll get a better idea of how encapsulation works when you see the code for the Product class in the next figure.