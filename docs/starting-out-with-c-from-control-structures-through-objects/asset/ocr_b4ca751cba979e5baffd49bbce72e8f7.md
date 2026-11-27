```
// Display the total area of the three rooms.
cout << "The total area of the three rooms is "
     << totalArea << endl;
// Delete the objects from memory.
delete kitchen;
delete bedroom;
delete den;
kitchen = 0; // Make kitchen point to null.
bedroom = 0; // Make bedroom point to null.
den = 0; // Make den point to null.
return 0;
}
```

# Checkpoint

myprogramminglab www.myprogramminglab.com

+   13.1 True or False: You must declare all private members of a class before the public members.

+   13.2 Assume that RetailItem is the name of a class, and the class has a void member function named setPrice which accepts a double argument. Which of the following shows the correct use of the scope resolution operator in the member function definition?
+   A) RetailItem::void setPrice(double p)
+   B) void RetailItem::setPrice(double p)

+   13.3 An object's private member variables are accessed from outside the object by
+   A) public member functions
+   B) any function
+   C) the dot operator
+   D) the scope resolution operator

+   13.4 Assume that RetailItem is the name of a class, and the class has a void member function named setPrice which accepts a double argument. If soap is an instance of the RetailItem class, which of the following statements properly uses the soap object to call the setPrice member function?
+   A) RetailItem::setPrice(1.49);
+   B) soap::setPrice(1.49);
+   C) soap.setPrice(1.49);
+   D) soap.setPrice(1.49);

+   13.5 Complete following code skeleton to declare a class named Date. The class should contain variables and functions to store and retrieve a date in the form 4/2/2012.
+   class Date
+   {
+   private:
+   public:
+   }