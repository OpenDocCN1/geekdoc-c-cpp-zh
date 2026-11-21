
## Object-oriented programming

In the first two sections of this book, you've learned how to use classes that are provided as part of the .NET Framework. For instance, you've learned how to use the properties, methods, and events of the form and control objects that are defined by the .NET classes, and you've learned how to use the List<> class to create collection objects that can hold other objects. Although that's one aspect of object-oriented programming, it's not the whole picture.

In addition to using the .NET classes, you can create your own classes. That's what the chapters in this section teach you to do. To start, chapter 12 shows you the basics of creating classes. Then, chapter 13 expands on those basics to show you how to create classes that include advanced features such as indexers, delegates, events, and overloaded operators.

After that, chapter 14 shows you how to use inheritance, one of the most important features of object-oriented programming. Chapter 15 shows you how to use interfaces (another important feature of object-oriented programming) and generics. And Chapter 16 shows you how to document and organize your classes, including how to work with class libraries. When you're done, you'll not only know how to create and use your own classes, but you'll also understand how the .NET classes work.

You can read the chapters in this section any time after you complete the first 11 chapters of this book, and you should read them in sequence. However, only chapter 12 is a prerequisite for sections 4, 5, and 6. So if you want to learn database programming before you learn more about object-oriented programming, you can skip to section 4 after you complete chapter 12. Or, if you want to learn how a database class is implemented for a text, binary, or XML file, you can skip to chapter 21 or 22 after you read chapter 12. Eventually, though, you need to master the object-oriented skills that are presented in chapters 13 through 16, so be sure to return to them.

## How to create and use classes

This chapter presents the basics of creating and using classes in C# applications. Here, you’ll learn how to create classes that include properties, methods, fields, and constructors, as well as classes that contain static members. In addition, you’ll see a complete application that uses three user-defined classes, and you’ll learn how to create structures, which are similar to classes.

When you complete this chapter, you’ll start to see how creating your own classes can help simplify the development of an application. As a bonus, you’ll have a better understanding of how the .NET classes work.

| Title | Page |
|-------|------|
| An introduction to classes | 354 |
| How classes can be used to structure an application | 354 |
| The members you can define within a class | 356 |
| The code for the Product class | 358 |
| How instantiation works | 360 |
| How to create a class | 362 |
| How to add a class file to a project | 362 |
| How to code fields | 364 |
| How to code properties | 366 |
| How to code methods | 368 |
| How to code constructors | 370 |
| How to code static members | 372 |
| How to generate code stubs | 374 |
| The Product Maintenance application | 376 |
| The operation of the Product Maintenance application | 376 |
| The classes used by the Product Maintenance application | 378 |
| The code for the Product Maintenance application | 380 |
| How to browse classes and use class diagrams | 384 |
| How to browse the classes in a solution | 384 |
| How to use class diagrams and the Class Details window | 386 |
| How to work with structures | 388 |
| How to create a structure | 388 |
| How to use a structure | 390 |
| Perspective | 392 |

### An introduction to classes

The topics that follow introduce you to the concepts you need before you create your own classes. First, you'll learn how classes are typically used in a business application to simplify the overall design of the application. Next, you'll learn about the variety of members you can add to a class. Then, you'll see a complete example of a simple class. Finally, you'll learn how classes are instantiated to create objects.

### How classes can be used to structure an application

Figure 12-1 shows how you can use classes to simplify the design of a business application using a multi-layered architecture. In a multi-layered application, the classes that perform different functions of the application are separated into two or more layers.

A three-layered application architecture like the one shown in this figure consists of a presentation layer, a middle layer, and a database layer. In practice, the middle layer is sometimes eliminated and its functions split between the database and presentation layers. On the other hand, the design of some applications further develops the middle layer into additional layers.

The classes in the presentation layer handle the details of the application's user interface. For a Windows application, this consists of the form classes that display the user interface. One class is required for each form displayed by the application.

The classes of the database layer are responsible for all database access required by the application. These classes typically include methods that connect to the database and retrieve, insert, add, and delete information from the database. Then, the other layers can call these methods to access the database, leaving the details of database access to the database classes. Although we refer to this layer as the database layer, it can also contain classes that work with data that's stored in files.

The middle layer provides an interface between the database layer and the presentation layer. This layer often includes classes that correspond to business entities (for example, products and customers). It may also include classes that implement business rules, such as discount or credit policies. When the classes represent business objects, they are often called business classes.

One advantage of developing applications with a layered architecture is that it allows application development to be spread among members of a development team. For example, one group of developers might work on the database layer, another group on the middle layer, and still another group on the presentation layer.

Another advantage is that it allows classes to be shared among applications. In particular, the classes that make up the database and middle layers can be

### The architecture of a three-layered application

![](img/02fb839fef7d0d6dbcc9389ed7c298da_374_0.png)

### Description

- To simplify development and maintenance, many applications use a *three-layered architecture* to separate the application’s user interface, business rules, and database processing. Classes are used to implement the functions performed at each layer of the architecture.
- The classes in the *presentation layer* control the application’s user interface. For a Windows Forms application, the user interface consists of the various forms that make up the application.
- The classes in the *database layer* handle all of the application’s data processing.
- The classes in the *middle layer*, sometimes called the *business rules layer*, act as an interface between the classes in the presentation and database layers. These classes can represent business entities, such as customers or products, or they can implement business rules, such as discount or credit policies.
- When the classes in the middle layer represent business entities, the classes can be referred to as *business classes*, and the objects that are created from these classes can be referred to as *business objects*.
- Often, the classes that make up the database layer and the middle layer are implemented in *class libraries* that can be shared among applications.

Figure 12-1 How classes can be used to structure an application
