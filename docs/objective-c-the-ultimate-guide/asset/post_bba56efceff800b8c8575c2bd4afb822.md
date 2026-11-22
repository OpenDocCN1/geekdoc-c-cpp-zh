
way to access an object's data, and hence the only interface, is via its methods.

When both state and behavior are combined in a single thing, it becomes more than either alone; the whole is greater than the sum of its parts. An object is a self-contained “subprogram” having authority over a specific functional area. It can function as a full-fledged modular component inside a bigger program design.

For example, if we were to create software that simulated residential water usage, we might create objects to represent the various components of the water-delivery system. One example is a Faucet object, which has methods for starting and stopping the water flow, adjusting the flow rate, returning the quantity of water consumed in a specific period, and so on. A Faucet object would require instance variables to track whether the tap is open or closed, how much water is being used, and where the water is coming from to perform this function.

A programmatic Faucet object can be wiser than a real one (it’s like a mechanical faucet with many gauges and instruments). But, like any other system component, a genuine faucet has both state and behavior. We’ll need programming units, like objects, which mix state and behavior, to represent a system successfully.

A program comprises a network of linked items that work together to solve a puzzle piece (as illustrated in the below image). Each object has a defined position in the program’s general architecture and may connect with other objects. Objects interact through messages, which are requests for methods to be performed.

![](img/71198cb7d44aaff73322e67f971b537e_92_0.png)

Network in objects.

The network's objects will not be identical. In addition to Faucet objects, a program that replicates water use may include Pipe objects that carry water to the Faucet and Valve objects that control the flow between pipes. There may be a Building object to coordinate a system of pipes, valves, and faucets, some Appliance objects that can switch valves on and off (equivalent to dishwashers, toilets, and washing machines), and perhaps some User objects to operate the appliances and faucets. When a Building object in Objective-C is asked how much water is being utilized, it may request information from each Faucet and Valve object. When a user turns on an appliance, it must first turn on a valve to get the water it needs.

## THE METAPHOR OF MESSAGING

Each programming paradigm has its own set of terms and metaphors. The vocabulary of object-oriented programming encourages you to consider what happens in a program from a unique viewpoint.

There's a temptation, for example, to consider things to be actors with human-like motivations and capacities. It's tempting to speak about an object determining what to do in a scenario, requesting information from other objects, introspecting to get the required information, transferring responsibilities to another object, or managing a process.

This metaphor requires you to conceive objects as executing their methods rather than functions or methods doing the job, as you would in a procedural programming language. Objects are the agents of the program's action rather than passive receptacles for state and behavior.

This metaphor is quite helpful. An object is similar to an actor in specific ways: it has a specific job to perform in the program's overall design. Within that role, it may work somewhat independently of the other components. It interacts with other things as they perform their functions, yet it is self-contained and may operate independently. It can't deviate from the script, just like a performer onstage, yet the part it performs might be diverse and intricate.

Objects as actors mesh well with the primary metaphor of object-oriented programming, which is that objects interact through messages. Instead of executing a method like a function, we send a message to an object and ask it to do one of its methods.

This metaphor leads to a beneficial way of thinking about methods and objects; however, it takes some getting accustomed to it. It isolates procedures from the specific data they operate on and instead focuses on behavior. A start method, for example, in an object-oriented programming interface, may start an operation, an archive method, and a draw method, for example, might output an image. The method name does not tell which action is started, which information is saved, or which picture is drawn. These procedures may be performed differently by distinct objects.

Methods are, therefore, a vocabulary of abstract activities. To make one of those behaviors concrete, you must associate the method with an object. This is accomplished by designating the object as the message's recipient. The process that is started, the data archived, and the rendered picture are all determined by the item you choose as the recipient.

Methods are called via a specific receiver since they are objects (the owner of the method and the data structure the method will act on). The same procedure might be implemented differently by different receivers. As a result, various receivers might respond to the same message differently. A message's outcome can't be determined just based on the message or method name; it additionally relies on the object that receives the message.

The messaging metaphor nicely captures the concept that actions may be abstracted from their specific implementations by separating the message (the requested behavior) from the receiver (the owner of a method that can react to the request).

Objective-C offers considerable support for designing object-oriented iOS iPad apps. However, the field of object-oriented programming is vast. It is not hyperbole to say that whole volumes have been written on the subject. As a result, a comprehensive review of object-oriented software development is outside the scope of this book. Instead, we will present the fundamental notions of object-oriented programming before describing the concept as it applies to Objective-C application development. Again, while we aim to offer the essential knowledge you need in this chapter, if we are inexperienced with Objective-C programming, we recommend reading a copy of Objective-C 2.0 Essentials.

The main goal of the Objective-C programming language is to add object orientation to the C programming language, and classes, also known as user-defined types, are the central feature of Objective-C that support object-oriented programming.

A class is used to specify an object's form, and it combines data representation and data manipulation methods into a single package. Members of a class are the data and methods contained within it.

## CHARACTERISTIC OF OBJECTIVE-C

- @interface and @implementation are the two sections that define the class.
- Almost everything takes the shape of an object.
- Objects are often referred to as receivers because they receive messages.
- Instance variables are found in objects.
- Scope exists in objects and instance variables.
- Classes hide the implementation of an object.
- Properties are used to give other classes access to class instance variables.

## DEFINITIONS OF OBJECTIVE-C CLASSES

We create a blueprint for a data type when you create a class. This doesn't define any data, but it does define what the class name means, that is, what a class object will be made up of and what operations are performed on it.

The @interface keyword is followed by the interface(class) name and the class body, enclosed by a pair of curly braces. All classes in Objective-C are derived from the base class NSObject. All Objective-C classes are derived from it. It includes basic memory allocation and initialization methods. For example, using the keyword class, we defined the Box data type as follows:

```
@interface Box:NSObject {
    //Instance-variables
    double length;    // box Length
    double breadth;   // box Breadth
}
@property(nonatomic, readwrite) double height; // Property
@end
```
