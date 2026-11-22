# Managing all those objects

This particular situation is not unique — managing a list of similar objects is the kind of thing you'll need to do in many of your applications.

As you'll see, using the features available in an object-oriented programming language such as Objective-C enables you to manage all these objects in a single array. To do that, you'll use inheritance to create different types of transaction objects (you haven't seen this yet, but you will in the next chapter) and take advantage of polymorphism — one of the ways to create extensible programs that I speak about in Chapter 3.

But before I do that, I want to show you an interim “solution” to the multiplying array problem by using a C control statement called the switch statement, or switch. This solution will still require an array for each country, but you will be able to store both cash and credit card transactions in the same array.

To do that, you'll need to extend your NSNumber-based transaction object to store the kind of transaction it is (dollar or credit card). Then I'll show you how to use a switch statement in main to determine which “spend” message (spendDollars: or chargeForeignCurrency:) should be sent to the Budget and for what amount, based on the kind of transaction it is.

# Adding the Transaction class

I start by having you change the current NSNumber-based transaction object from a wrapper (an object that is there mostly to turn something into an object) into a real Transaction object with its own instance variables and methods.

![](bbox=[0.035, 0.665, 0.135, 0.755])

If you have been following along with me, I extend what you do in Chapter 7. If you want to start with a clean copy of the project from where you left off, you can use the project found at the website in the Chapter 9 Start Here folder, which is in the Chapter 9 folder.

I have you start by adding a new file to your project. (I explain how to do this in more detail in Chapter 6.) Follow these steps:

+   1. Select the Classes folder in the Project navigator.

This tells Xcode to place the new file in the Classes folder.

+   2. Choose File>New File (or press ⌘+N) to get the New File dialog.