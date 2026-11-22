Objective-C allows you to accomplish virtually the same thing by using *delegation*, which enables you to implement methods defined by other classes, and *categories*, which enable you to extend the behavior of a class without subclassing.

Although you are probably not going to use delegation and categories in your programs (yet), they are used a lot in the frameworks. So, to make using the frameworks as transparent as possible, I explain them before you stumble across them on your own. As I mention, frameworks provide a good model for how to create extensible and enhanceable applications, and in this chapter, you see an example of that in action.

To show you how to do that, instead of using inheritance and modifying the code in *Destination* (or creating a *Destination* subclass) to implement `useATM:`, I show you how to accomplish the same thing by using delegation and categories.

![](bbox=[0.105, 0.415, 0.205, 0.49])

I am not suggesting that you implement a new *Transaction* type this way. On the contrary: creating a new *Transaction* subclass is the best way to do that. I show you how to use delegation and categories in this way only to illustrate how delegation and categories work because it is often one of the more difficult concepts for programmers new to Cocoa and Objective-C to understand.

# Understanding Delegation

I start by showing you how to use delegation to create a class that implements the *spend* method of the *Transaction* (the delegator) class, one that behaves in the same way as a subclass.

*Delegation* is a pattern (I explain patterns in Chapter 11) used extensively in the UIKit and AppKit frameworks to customize the behavior of an object without subclassing. Instead, one object (a framework object) delegates the task of implementing one of its methods to another object.

To implement a delegated method, you put the code for the behavior your application requires into a separate (*delegate*) object. When a request is made of the delegator, the delegate’s method that implements the application-specific behavior is invoked by the delegator.

The methods a class delegates are defined in a *protocol* — similar to the “spend: protocol” that you define in the *Transaction* class in Chapter 10. Protocols can be *formal* or *informal*. I start with formal protocols and then work my way into informal ones.