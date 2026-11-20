# Objects in Visual C#

Let’s review some of the vocabulary of object-oriented programming. These are terms you’ve seen before in working with the built-in objects of Visual C#. A class provides a general description of an object. All objects are created from this class description. The first step in creating an object is adding a class to a Visual C# project. Every application we build in this course is a class itself. Note the top line of every application has the keyword Class.

The class provides a framework for describing three primary components:

+   > Properties – attributes describing the objects > Constructors – methods that initialize the object
+   > Methods – procedures describing things an object can do

Once a class is defined, an object can be created or instantiated from the class. This simply means we use the class description to create a copy of the object we can work with. Once the instance is created, we construct the finished object for our use.

One last important term to define, related to OOP, is inheritance. This is a capability that allows one object to ‘borrow’ properties and methods from another object. This prevents the classic ‘reinventing the wheel’ situation. Inheritance is one of the most powerful features of OOP. In this chapter, we will see how to use inheritance in a simple example and how we can create our own control that inherits from an existing control.