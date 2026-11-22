8. Save the file as **Customer.cpp**. Compile and execute the program. The pre-existing Name and CreditData classes perform as expected, as you can see from the output in Figure 8-33. In the first loop, the Customer has a maximum that is greater than the balance, so both are set using the input value. In the second loop, the maximum did not exceed the balance, so the maximum was reset to the current balance. When you created the Customer class, you did not have to perform these decisions and calculations because the member-object classes already contained them.

![](bbox=[0.18, 0.27, 0.95, 0.6])

Figure 8-33 Output of the Customer program

# CHAPTER SUMMARY

+   * You can classify the roles of member functions into four basic groups: inspector functions that return information about an object, mutator functions that change an object, auxiliary functions that perform some action or service, and manager functions, which create and destroy objects for you.
+   * A constructor is a function that is called automatically each time an object is created. A default constructor is one that does not require any arguments; a non-default constructor requires at least one argument.
+   * You write your own constructors for classes any time you want specific tasks performed when an object is instantiated. You must give a constructor the same name as the class for which it is a constructor and you cannot give a constructor a return type.