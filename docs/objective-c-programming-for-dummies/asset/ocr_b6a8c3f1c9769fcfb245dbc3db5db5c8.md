Reuse code. Reusing code has traditionally been a poster child for inheritance use. You find three approaches:

+   - Increasing specialization. If classes have some things in common, but also differ in key ways, the common functionality can be put in a superclass that all classes can inherit. Transaction is a good example of that.

+   - Implementing generic functionality, which is often coupled with the protocol approach. In the AppKit and UIKit user interface objects have been created for your using pleasure. They implement as much generic functionality as they can, but it is up to you to add the specific functionality to make it so that they do something useful in your application. For example, a view can display itself on the screen, scroll, and so on, but you need to implement methods that display what you want to be displayed.

+   - Modifying a class that more or less does what you want it to do. You may have a class that does most of what you want it to, but you need to change some things about how it works. You can make the changes in a subclass.

![](bbox=[0.11, 0.46, 0.2, 0.54])

> In programming, as in life, however, not much is either/or. You use inheritance to do all those things, and often you create new subclasses to implement one or more than one of the approaches I just described.

# # Implementing Inheritance in a Program

Now it’s time to put everything you know about inheritance and polymorphism together and add it to your program. You have to start by making some changes to the Transaction class.

# # Creating the Transaction superclass

![](bbox=[0.11, 0.75, 0.22, 0.82])

If you have been following along with me, I extend what you do in Chapter 9. If you prefer to start with a clean copy of the project from where you left off, you can use the project found in the Chapter 10 Start Here folder, which can be found in the Chapter 10 folder.

Go into the Xcode Project navigator and click Transaction.h to edit it. Then delete the bold, italic, underlined code in Listing 10-1 and add the code in bold. After that, select Transaction.m in the Project navigator, delete the bold, italic, underlined code in Listing 10-2, and add the code in bold.