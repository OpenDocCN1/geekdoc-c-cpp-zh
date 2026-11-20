
private. You put the class's instance variables and the declarations for methods that you want to be public in a normal header file. The methods that form the class's private API go in a category file.

You then distribute only the public header file to potential users of the class. But keep in mind that this is only an information hiding scheme. If someone discovers the name of a private method by doing some snooping, there is nothing that you can do to prevent them from calling it.

- Finally, category header files (without corresponding implementation files) can be used to declare informal protocols (see Chapter 13, “Protocols”). You use the category header to tell the compiler that the methods in the protocol exist and are implemented in classes that adopt the protocol.

## Category Methods Are First-Class Citizens

Methods that are defined in a category have all the rights and privileges of methods defined in the class interface. In fact, at runtime, there is no difference between the two. They have full access to any of the class’s instance variables. They are inherited if the class is subclassed.

## Extensions

Suppose you’re writing a class that other programmers will use. You’d like to have some methods that are for your internal use only. If you declare the methods in your class’s header file, they will be visible to anyone using the class. Extensions let you declare methods—out of public view—by adding an interface section in the class’s implementation file. (Extensions extend the interface declaration into the .m file.)

A common use for extensions is to provide an internal setter method for an instance variable that you want to be publicly read-only. Listing 11.3 shows the header file for a class like that. The class declares a getter for the instance variable readOnlyBool, but it does not declare a setter method. This makes readOnlyBool effectively a read-only variable (at least for those who do not go snooping, see Security, later in this chapter).

```
Listing 11.3 ClassWithExtension.h

@interface ClassWithExtension : NSObject
{
    BOOL readOnlyBool;
}

- (BOOL) readOnlyBool;

@end
```

Extensions look exactly like category declarations, except that they have no name. The extension goes in the class's implementation file, before the @implementation directive, as shown in Listing 11.4. Note that the empty parentheses are required on the @interface line.

### Listing 11.4 ClassWithExtension.m

```
#import "ClassWithExtension.h"

@interface ClassWithExtension ()

- (void) setReadOnlyBool: (BOOL) newValue;

@end

@implementation ClassWithExtension

- (BOOL) readOnlyBool
{
    return readOnlyBool;
}

- (void) setReadOnlyBool:(BOOL) newValue
{
    readOnlyBool = newValue;
}

- (id) init
{
    if (self = [super init] )
    {
        [self setReadOnlyBool: YES];
    }
    return self;
}

@end
```

You can think of an extension as an anonymous category, but there are a couple of differences:

- The implementation of the extension methods must be in the @implementation section of the same file.
- Unlike a category, the compiler checks up on you; if you declare a method in an extension but forgot to implement it, you'll get a warning.

## Instance Variable Scope (Access Control)

Objective-C provides three directives to control access to an object's instance variables:

- @private
  The instance variable is only accessible in methods of the class that declared it.
  Trying to access it from a subclass results in an error.
- @protected
  The instance variable is accessible in methods of the class that declared it and in
  the methods of any class that inherits from that class.
- @public
  The instance variable is accessible anywhere, even in code outside of the class that
  declared it or any of that class's subclasses.

In addition to being allowed to access the instance variable from methods inside the declaring class or one of its subclasses, @public enables you to treat a pointer to an instance of the class as if it were a pointer to a C structure. You can access the instance variable like this:

```
instance->instance variable;
```

> > **Don't Access Instance Variables Directly**
> >
> > But now that I've told you that you can access instance variables directly, let me tell you not to do it. Accessing the internals of a class violates encapsulation, one of the basic principles of object-oriented programming. If you access the inner working of a class directly and the implementation of that class changes, your code may break.

The directives go before the instance variables they describe, in the class's interface section. When given, a directive is in effect until a different directive replaces it. The default, if you don't provide a directive, is @protected, as shown in Listing 11.5.

### Listing 11.5 DinnerDish.h

```
@interface DinnerDish : NSObject
{
    Chef * chef;
    @private
    Recipe * recipe;
    int calories;
    @protected
    BOOL lowFat;
    BOOL spicy;
    @public
    NSString* description;
}
@end
```

In Listing 11.5, DinnerDish's instance variables chef, lowFat, and spicy are @protected; recipe and calories are @private; and description is @public. Historically, Objective-C programmers have been fairly lax about using these directives (although this is slowly changing). Most programmers seem content to go with the default @protected (see the upcoming section Security). However, if you find yourself using a class that has instance variables marked @private, you should take the hint and not access those instance variables directly or try to use or modify them in a category or subclass. (You would have to subvert the @private directive with a category to access private instance variables in a subclass.) The original programmer is telling you that those instance variables are not part of the class's public interface and might be subject to change in a future version of the class.

## Access Control for Methods

There are none. Objective-C doesn't have any notion of private, protected, and public for methods. If you know the name of a method, you can try to use it to message any object you choose. If the compiler thinks (by looking at the method declarations in the current scope) that the object won't respond to the message, you get a warning. But the ultimate test is at run time: If the object can respond to the message, it does. Otherwise, the object either forwards the message (if the designer of the class has arranged for that) or raises an exception.

You can try to prevent users of a class from calling methods that you consider private by putting their declarations in extensions or private category files. But, in the end, this approach functions like the lock on your front door. It keeps the honest people honest, but if someone is determined to call one of your “private” methods, there is nothing you can do to stop him or her.

## Namespaces

Objective-C doesn't have namespaces at present. Namespaces in other languages are used to prevent name collisions between objects defined in different libraries. (Libraries in Objective-C are called frameworks; see Chapter 8, “Frameworks.”) If you try to link against two separate frameworks both of which define a class Button, you would have problems. Most Objective-C frameworks solve this on an ad hoc basis by prepending two or three letters to the beginning of all the classes in the framework. The Cocoa frameworks use NS (for NeXTSTEP, of course); the button class in the AppKit framework, for example, is named NSButton.

## Security

As noted earlier, in practice, relatively few Objective-C programmers bother with the @private, @protected, @public directives. One reason (other than sheer laziness) is that they are easily defeated by using a category.

Listing 11.6 shows a class with a secret:

```
Listing 11.6 ClassWithSecret.h

@interface ClassWithSecret : NSObject
{
    @private
        int secretNumber;
}

@end
```

The compiler doesn't allow a subclass to access the instance variable secretNumber—if you try, you get an error. But if you really want to get at secretNumber, all you have to do is define some accessor methods in a category on ClassWithSecret, as shown in Listings 11.7 and 11.8.

```
Listing 11.7 ClassWithSecret+Cheating.h

@interface ClassWithSecret (Cheating)

- (int) revealSecretNumber;
- (void) changeSecretNumber:(int) newSecretNumber;

@end
```

```
Listing 11.8 ClassWithSecret+Cheating.m

#import "ClassWithSecret+Cheating.h"

@implementation ClassWithSecret (Cheating)

- (int) revealSecretNumber;
{
    return secretNumber;
}
```

2. I didn't use the standard naming convention for accessors here. This is because ClassWithSecret might have defined methods with those names for its own internal use in a private header or extension. I didn't want to accidentally replace those because if they have side effects, replacing them might break the class.
