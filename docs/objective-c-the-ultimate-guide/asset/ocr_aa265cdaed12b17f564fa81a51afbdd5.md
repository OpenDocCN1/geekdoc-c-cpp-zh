# PROTOCOLS AND CATEGORIES

A protocol specifies methods that may be implemented by any class, even if those classes do not share a superclass. Protocol methods create behavior that is agnostic to specific classes. Protocols merely specify an interface that other classes must implement. When your class implements a protocol's methods, it is said to conform to that protocol.

A protocol specifies a set of methods that forms a contract between objects without needing them to be instances of a specific class. This contract allows these items to communicate with one another. One object wants to inform another object about the events it is experiencing, or it may seek guidance on these occurrences.

The UIApplication class implements an application's needed functionality. Instead of requiring you to subclass UIApplication to get basic messages on the current status of the application, the UIApplication class provides these notifications by invoking particular methods of the delegate object it has allocated. An object that implements the UIApplicationDelegate protocol's methods may receive these alerts and respond appropriately.

In the interface block, you indicate that your class adheres to or adopts a protocol by enclosing the protocol's name in angle brackets (<...>) following the name of the class from which our class inherits. In our First iOS App, you adopted the UITextFieldDelegate protocol in the following line of code:

```
@interface HelloEveryoneViewController :
UIViewController <UITextFieldDelegate> {
```

We are not required to declare the protocol methods that we implement. A protocol's declaration resembles that of a class interface, with the distinction that protocols do not have a parent class and do not have instance variables (although they can declare properties). The following is a basic protocol declaration with only one method:

```
@protocol MyProtocol
- (void)myProtocolMethod;
@end
```

Adopting a protocol for many delegate protocols is as simple as implementing the techniques described by that protocol. Some protocols need