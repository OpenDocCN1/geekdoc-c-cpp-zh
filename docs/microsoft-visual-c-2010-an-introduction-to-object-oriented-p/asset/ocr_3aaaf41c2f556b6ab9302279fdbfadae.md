+   - You can overload an operator to use with objects by writing a method whose identifier is operator, followed by the operator being overloaded—for example, operator+() or operator*(). When you overload an operator, you should write statements that intuitively have the same meaning as the common use of the operator.
+   - You can declare arrays of references to objects. After doing so, you must call a constructor to instantiate each object. To use a method that belongs to an object that is part of an array, you insert the appropriate subscript notation after the array name and before the dot-method. The IComparable interface contains the definition for the CompareTo() method; you override this method to tell the compiler how to compare objects.
+   - A destructor contains the actions you require when an instance of a class is destroyed. If you do not explicitly create a destructor for a class, C# automatically provides one. To explicitly declare a destructor, you use an identifier that consists of a tilde (~) followed by the class name. You cannot provide any parameters to a destructor; a class can have one destructor at most.
+   - GUI objects such as Forms, Buttons, and Labels are typical C# objects that encapsulate properties and methods. When you start a Windows Forms application and drag a Button onto a Form, a statement is automatically created by the IDE to instantiate a Button object.

# # Key Terms

An instantiation of a class is a created object.

The instance variables of a class are the data components that exist separately for each instantiation.

Fields are instance variables within a class.

An object’s state is the set of contents of its fields.

Instance methods are methods that are used with object instantiations.

A class client or class user is a program or class that instantiates objects of another prewritten class.

A class header or class definition describes a class; it contains an optional access modifier, the keyword class, and any legal identifier for the name of the class.