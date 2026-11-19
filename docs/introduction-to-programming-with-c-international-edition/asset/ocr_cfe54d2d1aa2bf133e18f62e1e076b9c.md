# CHAPTER SUMMARY

+   1. A class is a blueprint for objects.
+   2. A class defines the data fields for storing the properties of objects and provides constructors for creating objects and functions for manipulating them.
+   3. Constructors must have the same name as the class itself.
+   4. A non-arg constructor is a constructor that does not have arguments.
+   5. A class is also a data type. You can use it to declare and create objects.
+   6. An object is an instance of a class. You use the dot (.) operator to access members of that object through its name.
+   7. The state of an object is represented by data fields (also known as properties) with their current values.
+   8. The behavior of an object is defined by a set of functions.
+   9. The data fields do not have initial values. They must be initialized in constructors.
+   10. You can separate class definition from class implementation by defining class in a header file and class implementation in a separate file.
+   11. The C++ #ifndef directive, called inclusion guard, can be used to prevent a header file from being included multiple times.
+   12. When a function is implemented inside a class definition, it automatically becomes an inline function.
+   13. Visibility keywords specify how the class, function, and data are accessed.
+   14. A public function or data is accessible to all clients.
+   15. A private function or data is accessible only inside the class.
+   16. You can provide a get function or a set function to enable clients to see or modify the data.
+   17. Colloquially, a get function is referred to as a getter (or accessor), and a set function is referred to as a setter (or mutator).
+   18. A get function has the signature
+      returnType getPropertyName()
+   19. If the returnType is bool, the get function should be defined as
+      bool isPropertyName().
+   20. A set function has the signature
+      void setPropertyName(dataType propertyValue)