# Perspective

In this chapter, you've learned about a variety of features that you can include in the classes you create. You should keep in mind, however, that not all classes require these features. In fact, most classes require just the features you learned about in chapter 12. Nevertheless, it's important that you know about the features presented in this chapter so you can use them when that's appropriate.

Now that you've read this chapter, you should begin to appreciate the power and complexity of C++ classes. Still, there's much more to learn about coding C++ classes than what's presented here. In the next chapter, then, you'll learn about one of the most important and potentially confusing aspects of object-oriented programming in C++: inheritance.

# Terms

+   indexer
+   delegate
+   event
+   overload an operator
+   operator overloading

# Exercise 13-1 Create a Customer Maintenance application that uses classes

In this exercise, you'll create a Customer Maintenance application that uses classes with the features presented in this chapter. To make this application easier to develop, we'll give you the starting forms and classes.

# Open the project and add validation code to the Customer class

+   1. Open the application in the C:\C++ 2008\Chapter 13\CustomerMaintenance directory.
+   2. Open the Customer class and note how the constructor for this class sets the properties to the appropriate parameters. Then, add code to the set accessors for the FirstName, LastName, and Email properties that throws an exception if the value is longer than 30 characters.
+   3. Test the class by trying to add a new customer with an email address that's longer than 30 characters. Then, end the application.
+   4. Set the MaxLength properties of the First Name, Last Name, and Email text boxes to 30. Then, run the application again and try to add a new customer with an email address that's longer than 30 characters. This shows one way to avoid the exceptions, but your classes should still throw them in case they are used by other applications that don't avoid them.