# Inheritance and the is-a Relationship

When one object is a specialized version of another object, there is an is-a relationship between them. For example, a grasshopper is an insect. Here are a few other examples of the is-a relationship:

+   - A circle is a dog.
+   - A mobile is a vehicle.
+   - A rectangle is a shape.

When an is-a relationship exists between objects, it means that the specialized object has all of the characteristics of the general object, plus additional characteristics that make it special. In object-oriented programming, inheritance is used to create an is-a relationship between classes.

Inheritance involves a base class and a derived class. The base class is the general class and the derived class is the specialized class. The derived class is based on, or derived from, the base class. You can think of the base class as the parent and the derived class as the child. This is illustrated in Figure 11-6.

![](bbox=[0.05, 0.55, 0.58, 0.75])

The derived class inherits the member variables and member functions of the base class without any of them being rewritten. Furthermore, new member variables and functions may be added to the derived class to make it more specialized than