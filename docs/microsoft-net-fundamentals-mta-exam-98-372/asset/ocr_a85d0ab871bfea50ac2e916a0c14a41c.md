```
"The Product Id is {0}",
OrderValidation.IsProductIdValid(id)
? "valid" : "invalid");
}
}
```

**TAKE NOTE**

The StartUp Project is set by default when the first project is created in the solution. If another project in the solution needs to take over that responsibility, you need to explicitly set that project as the startup project.

+   4. Click Project > Set as StartUp Project to set the project as the startup project for the solution.
+   5. Press Ctrl+F5 to run the OrderEntry project. A console window prompts you to type a Product Id.
+   6. Type Z12345. A message indicating The Product Id is valid is displayed on the screen.
+   7. SAVE your project.

In the code above, before you can access classes from the Orders.dll class library, you'll need to add a reference to the Order.dll in the OrderEntry project. When you add a reference, the compiler knows about the classes available in the library. The OrderEntry program also adds a using directive for the CompanyA.Orders namespace so that the OrderValidation class can be written in the code without a need for fully qualified name.

# SKILL SUMMARY

+   **IN THIS LESSON YOU LEARNED:**
+   
+   * Object-oriented programming is a programming technique that makes use of objects. Objects are self-contained data structures that consist of properties, methods, and events. Properties provide access to the data represented by the object; methods specify an object's behavior and the events provide communication between the objects.
+   * A class is the template from which individual objects are created.
+   * Constructors are used to initialize the data members of the object.
+   * The this keyword can be used to access members from within constructors, instance methods, and the accessors of instance properties.
+   * Namespace allows you to organize code and ensure unique class names even when the same class name is used within multiple namespaces.
+   * The static keyword is used to declare members that do not belong to individual objects but to the class itself.
+   * Encapsulation is a mechanism to restrict access to a class or class members in order to hide design decisions that are likely to change. Encapsulation provides class designers with the flexibility to change code when needed without changing all the code that makes use of that code.
+   * An access modifier specifies what region of the code will have access to a field. For example, a public access modifier will not limit access, but the access modifier private will limit access within the class in which the field is defined.
+   * Inheritance enables you to create new classes that reuse, extend, and modify the functionality defined in existing classes. The class that inherits functionality is called a derived class, and the class whose functionality is inherited is called a base class.
+   * Polymorphism refers to the ability of the derived classes to share common functionality with the base classes but still define their own unique behavior.
+   * The override keyword replaces a base class member in a derived class. The new keyword creates a new member with the same name in the derived class and hides the base class implementation.
+   * A class library is a collection of functionality defined in terms of classes, interfaces, and other types that can be reused to create applications, components and controls.