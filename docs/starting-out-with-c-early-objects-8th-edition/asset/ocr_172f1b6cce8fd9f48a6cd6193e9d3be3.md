# Checkpoint

+   7.1 Which of the following shows the correct use of the scope resolution operator in a member function definition?
+   A) `InvItem::void setOnHand(int units)`
+   B) `void InvItem::setOnHand(int units)`

+   7.2 An object's private member variables can be accessed from outside the object by
+   A) public member functions
+   B) any function
+   C) the dot operator
+   D) the scope resolution operator

+   7.3 Assuming that `soap` is an instance of the `Inventory` class, which of the following is a valid call to the `setOnHand` member function?
+   A) `setOnHand(20);`
+   B) `soap::setOnHand(20);`
+   C) `soap.setOnHand(20);`
+   D) `Inventory.setOnHand(20);`

+   7.4 Complete the following code skeleton to declare a class called `Date`. The class should contain member variables and functions to store and retrieve the month, day, and year components of a date.
+   
+   ```
+   class Date
+   {
+      private:
+      public:
+   }
+   ```

# 7.6 Constructors

**CONCEPT:** A constructor is a member function that is automatically called when a class object is created.

A *constructor* is a special public member function that is automatically called to *construct* a class object when it is created. If the programmer does not write a constructor, C++ automatically provides one. You never see it, but it runs silently in the background each time your program defines an object. Often, however, programmers write their own constructor when they create a class. If they do this, in addition to constructing each newly created object of the class, it will execute whatever code the programmer has included in it. Most often programmers use a constructor to initialize an object's member variables. However, it can do anything a normal function can do.

**NOTE:** Appendix F shows how to denote a constructor in UML.

A constructor looks like a regular function except that its name must be the same as the name of the class it is a part of. This is how the compiler knows that a particular member function is a constructor. Also, a constructor is not allowed to have a return type.