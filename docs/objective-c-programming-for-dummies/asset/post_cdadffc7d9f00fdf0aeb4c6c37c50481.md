
![](img/c8314d682c4965b9dbd970a67d5e0ed1_188_0.png)

Figure 6-3: Creating a new folder.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_188_1.png)

Figure 6-4: A new Classes group.

- 3. Choose File > New File (or press ⌘+N) to open the New File dialog. Make sure that the Classes folder is still selected; Xcode puts new files into the selected folder.

- 4. In the leftmost column of the dialog, first select Cocoa under OS X, select the Objective-C class template in the upper-right pane as I did in Figure 6-5, and then click Next. You see a new dialog asking for some more information.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_189_0.png)

Figure 6-5: A Cocoa class template.

- 5. Enter Budget in the Class field and make sure that NSObject is selected in the drop menu, as I did in Figure 6-6, and then click Next.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_189_1.png)

Figure 6-6: Creating the Budget class.

- 6. Choose a place to save the file (the default location is fine) and then click Create.

Xcode will then add the files to the project, as you can see in the window on the left side in Figure 6-7 (I deleted the comments at the start of the file that Xcode automatically puts in there). After you created the files, you can select or double-click them in the list to edit them. Xcode also includes some standard code, depending on the template, such as empty #import and #implementation directives for you to fill in as well as #import <Foundation/Foundation.h>.

I find it useful at this point to double-click main.m to open it in a new window, which is shown as the window on the right side in Figure 6-7.

At this point, you have the files you need to separate the Budget interface (into Budget.h) and implementation (into Budget.m), as you can see in Figure 6-7.

- 7. Select the interface code in main.m, as shown in Figure 6-7.

- 8. Make sure that Budget.h is displayed in the Editor view, as you can see in Figure 6-7, and select everything except the #import <Foundation/Foundation.h>, as shown in the figure.

- 9. Cut the Interface (don't worry, you can always undo it if it doesn't work) from main.m and paste it into the Budget.h file, as shown in Figure 6-8.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_190_0.png)

- 10. Select the implementation code in main.m, as I did in Figure 6-9.

- 11. Select Budget.m in the Project navigator pane so that you can see it in the Editor view, as I did in Figure 6-9, and select everything except #import "Budget.h", as I have in Figure 6-9.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_191_0.png)

Figure 6-8: Cut and paste.

- 12. Cut the implementation code in the Budget.m file and paste it into the Budget.m file.

- 13. Add a line of code to the main.m file, as shown in Figure 6-10:

```
#import "Budget.h"
```

This imports the header file for the class, which makes the classes and methods accessible from main. This is standard procedure, which you'll end up doing in virtually every project you create. The compiler needs to know what is in the interface of any classes you refer to from main (or any of your other classes). So to keep the compiler happy, you add the #import "Budget.h" statement. Try commenting it out and see how the compiler responds.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_191_1.png)

Figure 6-9: Ready to cut and paste.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_192_0.png)

- 14. Click the Run button on the Project Window toolbar to build and run the application.

You should get a successful build, as I did in Figure 6-11.

If you look at the text editor jump bar (at the top of the Editor view), you can see a pair of triangles on the left side of the bar, pointing left and right. To the right of these you should see several items, which in Figure 6-11 are Budget Object, followed by Classes, and then Budget.m. If you click Budget.m, you will see a pop-up menu that allows you to select either Budget.m or Budget.h to display in the Editor view. You can quickly switch from the header, or interface file, to the implementation file, and vice versa. And clicking the Show the Assistant Editor button will split the Editor view to show you the header and implementation files next to each other. This enables you to look at the interface and the implementation files at the same time, or even the code for two different methods in the same or different classes. If you have any questions about what something does, just position the mouse pointer above the button and a tooltip will explain it.

You can find the completed project at the website in the Example 6B folder, which is in the Chapter 6 folder.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_193_0.png)

Figure 6-1: Success!

### Knowing the Naming Conventions

It is helpful to have some idea about how to name things to avoid having the compiler scream at you. Here are some areas you need to pay attention to:

- The names of files that contain Objective-C source code have the .m extension. Files that declare class and category (a category is used to extend a class; I explain that in Chapter 16) interfaces or that declare protocols (I explain that in Chapter 16 as well) have the .h extension typical of header files.
- Class, category, and protocol names generally begin with an uppercase letter; the names of methods and instance variables typically begin with a lowercase letter. The names of variables that hold instances also typically begin with lowercase letters.
- In Objective-C, identical names that serve different purposes are allowed:
  - A class can declare methods with the same names as methods in other classes.
  - A class can declare instance variables with the same names as variables in other classes.
  - An instance method can have the same name as a class method.
  - A method can have the same name as an instance variable.
  - Method names beginning with _ a single underscore character, are reserved for use by Apple.

> However, class names are in the same name space as global variables and defined types. A program can't have a defined type with the same name as a class.

### Using id and nil

As part of its extensions to C, Objective-C adds two built-in types that you will use.

id is a generic type that's used to refer to any kind of object regardless of class — id is defined as a pointer to an object data structure. All objects, regardless of their instance variables or methods, are of type id. You use id when I explain protocols in Chapter 16. For now, just keep this in mind.

Similarly, the keyword nil is defined as a null object, an id with a value of 0. You use it starting in Chapter 7.

id, nil, and the other basic types of Objective-C are defined in the header file objc/objc.h.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_194_0.png)

## Chapter 7

### Objects Objects Everywhere

### In This Chapter

- Turning numbers into objects
- Working with mutable arrays
- Using each object in an array in a message
- Getting to know C arrays

Now that you know how to create classes and send messages to your objects, I want to expand your ideas about what you can do with objects. In Chapter 6, what you did was create objects and then you sent messages from main to the objects you created. What you will soon find out is that your objects will be sending messages to other objects to assist them in carrying out their responsibilities as well. You also discover that you don’t have to write all the objects you need to use in your program. The frameworks I mention in Chapter 1 supply many of them for you. So you not only create your own objects but also use the objects in Cocoa’s Foundation classes that provide some of the “utility” functionality you need.

In this chapter, I introduce you to two of those objects. The first is NSNumber, one of the hundred or so classes in the Foundation Framework. All the data types I explain in Chapter 4 — signed or unsigned char, short int, int, long int, long long int, float, double, and BOOL — can be represented by using the NSNumber class.

The second will be NSMutableArray. Arrays are what you will use to manage lists of objects. Right now, you don’t have that many objects to manage, but as you develop your application you’ll begin to see how useful they can be. In this chapter, I show you how to take the NSNumber objects that you create and manage them by using an NSMutableArray.
