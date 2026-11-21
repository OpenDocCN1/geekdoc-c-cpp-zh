
- 6. Click on the Visualizer icon to display the value in the Text Visualizer dialog box. Then, close this dialog box, and click on the minus sign to the left of this keyword to collapse this entry.

- 7. Press F11 to step through the statements, and notice the parameters and variables that are displayed in the Locals window at each step. Then, set a second breakpoint on the last statement in the CalculateFutureValue method (the return statement), and press F5 to run the application until it enters break mode again. Now, you can see the final values for the calculation.

- 8. Press F5 to restart the application and display the Future Value form. Click on the Calculate button to start another calculation and enter break mode again. Next, locate the months variable in the Locals window, double-click in the Value column, enter 24, and press the Enter key to change the value. Then, press F5 to continue execution, and notice that 24 is used as the value of the months variable in the future value calculation.

## Use the Breakpoints window to disable both breakpoints

- 9. Display the Breakpoints window and click the Disable All Breakpoints button at the top of the Breakpoints window. This disables both breakpoints without removing them. Then, press F5 to continue execution. Since no breakpoints are enabled, this should display the Future Value form.

- 10. Click the Exit button to end the program. Then, use the Debug->Enable All Breakpoints command to enable both breakpoints, and run the application until it enters break mode at the first breakpoint.

## Use the Immediate window to work with a variable and a method

- 11. Display the Immediate window, and display the value of the months variable in this window by entering

```
? months
```

- 12. Assign a value of 12 to the months variable by entering an assignment statement in the Immediate window:

```
months = 12
```

- 13. Then, continue running the application so you can see that this value is used in the calculations.

## Use a Watch window to monitor expressions

- 14. Run the application one more time with a value of 1 for the years entry. When the application enters break mode, display a Watch window, highlight the futureValue variable, and drag it to that window. Next, drag the i variable to that window. Then, click in the Name column of the first blank row in the Watch window and enter this expression:

```
i < months
```

- 15. Press F11 to step through the application and check the values in the Watch window until the value of i < months becomes false.

- 16. When you're through experimenting, close the project.

## Object-oriented programming with C++

In the first two sections of this book, you've learned how to use classes that are provided as part of the .NET Framework. For instance, you've learned how to use the properties, methods, and events of the form and control objects that are defined by the .NET classes, and you've learned how to use the List<> class to create collection objects that can hold other objects. Although that's one aspect of object-oriented programming, it's not the whole picture.

In addition to using the .NET classes, you can create your own classes. That's what the chapters in this section teach you to do. To start, chapter 12 shows you the basics of creating classes. Then, chapter 13 expands on those basics to show you how to create classes that include advanced features such as indexers, delegates, events, and overloaded operators.

After that, chapter 14 shows you how to use inheritance, one of the most important features of object-oriented programming. Chapter 15 shows you how to use interfaces (another important feature of object-oriented programming) and generics (a feature that became available with C++ 2005). And Chapter 16 shows you how to document and organize your classes, including how to work with class libraries. When you're done, you'll not only know how to create and use your own classes, but you'll also understand how the .NET classes work.

You can read the chapters in this section any time after you complete the first 11 chapters of this book, and you should read them in sequence. However, only chapter 12 is a prerequisite for section 4. So if you want to learn how to work with text, binary, or XML files, you can skip to chapter 17 or 18 after you read chapter 2. Eventually, though, you need to master the object-oriented skills that are presented in chapters 13 through 16, so be sure to return to them.

## How to create and use classes

This chapter presents the basics of creating and using classes in C++ applications. Here, you'll learn how to create classes that include properties, methods, fields, and constructors, as well as classes that contain static members. In addition, you'll see a complete application that uses three user-defined classes.

When you complete this chapter, you'll start to see how creating your own classes can help simplify the development of an application. As a bonus, you'll have a better understanding of how the .NET classes work.

- An introduction to classes ........................ 334
- How classes can be used to structure an application ............ 334
- The members you can define within a class .................... 336
- The code for the Product class ............................... 338
- How instantiation works ..................................... 340
- How to create a class ...................................... 342
- How to add a class file to a project.......................... 342
- How to code fields ........................................... 344
- How to code properties ....................................... 346
- How to code methods .......................................... 348
- How to code constructors ..................................... 350
- How to code static members ................................... 352
- How to use the Class View window ............................. 354
- The Product Maintenance application .......................... 356
- The operation of the Product Maintenance application ......... 356
- The classes used by the Product Maintenance application ...... 358
- The code for the Product Maintenance application ............. 358
- Perspective................................................... 364

## An introduction to classes

The topics that follow introduce you to the concepts you need before you create your own classes. First, you'll learn how classes are typically used in a business application to simplify the overall design of the application. Next, you'll learn about the variety of members you can add to a class. Then, you'll see a complete example of a simple class. Finally, you'll learn how classes are instantiated to create objects.

### How classes can be used to structure an application

Figure 12-1 shows how you can use classes to simplify the design of a business application using a multi-layered architecture. In a multi-layered application, the classes that perform different functions of the application are separated into two or more layers.

A three-layered application architecture like the one shown in this figure consists of a presentation layer, a middle layer, and a database layer. In practice, the middle layer is sometimes omitted and its functions split between the database and presentation layers. On the other hand, the design of some applications further develops the middle layer into additional layers.

The classes in the presentation layer handle the details of the application's user interface. For a Windows application, this consists of the form classes that display the user interface. One class is required for each form displayed by the application.

The classes of the database layer are responsible for all data access required by the application. These classes typically include methods that connect to the database and retrieve, insert, add, and delete information from the database. Then, the other layers can call these methods to access the database, leaving the details of database access to the database classes. Although we refer to this layer as the database layer, it can also contain classes that work with data that's stored in files.

The middle layer provides an interface between the database layer and the presentation layer. This layer often includes classes that correspond to business entities (for example, products and customers). It may also include classes that implement business rules, such as discount or credit policies. When the classes represent business objects, they are often called business classes.

One advantage of developing applications with a layered architecture is that it allows application development to be spread among members of a development team. For example, one group of developers might work on the database layer, another group on the middle layer, and still another group on the presentation layer.

Another advantage is that it allows classes to be shared among applications. In particular, the classes that make up the database and middle layers can be
