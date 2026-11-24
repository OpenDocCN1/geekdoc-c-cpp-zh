So, in review, why would you want to create a subclass? Here are three reasons:

+   1. You want to extend the functionality of a class, perhaps by adding some new methods and/or instance variables.

+   2. You want to make a specialized version of a class (e.g., a particular type of graphic object).

+   3. You need to change the default behavior of a class by overriding one or more of its methods.

# Abstract Classes

What better way to conclude this chapter than with a bit of terminology? We introduce it here because it’s directly related to the notion of inheritance.

Sometimes classes are created just to make it easier for someone to create a subclass.

For that reason, these classes are called abstract classes or, equivalently, abstract superclasses. Methods and instance variables are defined in the class, but no one is expected to actually create an instance from that class. For example, consider the root object NSObject. Can you think of any use for defining an object from that class?

The Foundation framework, covered in Part II, “The Foundation Framework,” has several of these so-called abstract classes. As an example, the Foundation’s NSNumber class is an abstract class that was created for working with numbers as objects. Integers and floating-point numbers typically have different storage requirements. Separate subclasses of NSNumber exist for each numeric type. Because these subclasses, unlike their abstract superclasses, actually exist, they are known as concrete subclasses. Each concrete subclass falls under the NSNumber class umbrella and is collectively referred to as a cluster. When you send a message to the NSNumber class to create a new integer object, the appropriate subclass is used to allocate the necessary storage for an integer object and to set its value appropriately. These subclasses are actually private. You don’t access them directly yourself; they are accessed indirectly through the abstract superclass. The abstract superclass gives a common interface for working with all types of number objects and relieves you of the burden of having to know which type of number you have stored in your number object and how to set and retrieve its value.

Admittedly, this discussion might seem a little “abstract” (sorry); don’t worry—just a basic grasp of the concept is sufficient here.

# Exercises

+   1. Add a new class called ClassC, which is a subclass of ClassB, to Program 8.1. Make an initVar method that sets the value of its instance variable x to 300. Write a test routine that declares ClassA, ClassB, and ClassC objects and invokes their corresponding initVar methods.