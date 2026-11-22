
## Working with Declared Properties

As you soon discover, you will use declared properties a lot (most people just call them *properties*). If you need to have an instance variable accessible by other objects in your program, you need to create accessor methods for that particular instance variable.

Accessor methods effectively get (using a *getter method*) and set (using a *setter method*) the values for an instance variable. For many years, programmers had to code these methods themselves or buy add-on tools that would do it for them (usually advertised late at night on the Programmers Channel). The nice folks in charge of Objective-C came to our collective rescue when they released Objective-C 2.0 with its *declared properties* feature. Now the compiler can write access methods for you, according to the direction you give it in the *property declaration*. Kind of like getting the smartest kid in your class to do your homework while you hang out with your friends at the malt shoppe.

Objective-C creates the getter and setter methods for you by using a `@property` declaration in the interface file. The default names for the getter and setter methods associated with a property are *whateverThePropertyNameIs* for the getter (yes, the default getter method name is the same as the property’s name) and *setWhateverThePropertyNameIs:* for the setter. (You replace what is in italic with the actual property name or identifier.) For example, the accessors that are generated for the `exchangeRate` instance variable are `exchangeRate` as the getter and `setExchangeRate:` as the setter.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_332_0.png)

## Adding properties

If you have been following along with me, I extend what you did in Chapter 12. If you prefer to start from a clean copy of the project from where you left off, you can use the project found in the Chapter 14 Start Here folder, which is in the Chapter 14 folder.

To declare some properties for the `Destination` class, add the code in bold, and remove the bold, italic, underlined code in Listing 14-1 to `Destination.h`.

## Listing 14-1: Adding Properties to the Destination Class

```
#import <Foundation/Foundation.h>
@class Budget;
@interface Destination : NSObject {
    NSString* country;
    NSMutableArray *transactions;
    Budget *theBudget;
}
@property (nonatomic, strong) NSString* country;
@property (readwrite) double exchangeRate;
- (id) initWithCountry: (NSString*) theCountry
    andBudget: (double) budgetAmount
    withExchangeRate: (double) theExchangeRate;
- (void) spendCash: (double) aTransaction;
- (void) chargeCreditCard: (double) aTransaction;
- (double) leftToSpend;
@end
```

Creating accessor methods is a simple process that is achieved with the @property declaration, which tells the compiler to create accessor methods for these variables.

That is what you just did — coded the corresponding @property declarations for country and exchangeRate. These specify how the accessor methods are to behave. I explain exactly what that means in the next section.

This is all you need to do to make use of properties in your classes. For every @property you declare in your @interface file, Objective-C creates all the accessor methods for you when you build your code.

## Implementing declared properties

At the end of the day, you need to do only one thing in your code for the compiler to create accessors: Declare an instance variable in the interface file as an @property.

This is straightforward, but there are a couple of interesting parts to the @property declaration, and so I explain them here.

The declaration specifies the name and type of the property and some attributes that provide the compiler with information about exactly how you want the accessor methods to be implemented.

## Strong and weak properties

One memory management challenge happens when each of two objects contains a reference to the other. ARC runs into difficulty when it comes time to free up the memory of these two objects because trying to free up the memory for object A causes it to check whether any other object still has a reference to it — which will be object B. And when ARC tries to free up the memory of object B, it finds that object A still has a reference to it. Each object can be recycled only when the other is. So ARC depends on you to give it a hint about which reference is more important than the other by using the attributes strong and weak for your properties (strong is used by default). If object A maintains a strong reference to object B, then the application does not free up the memory for object B as long as object A is still in use. To prevent the aforementioned challenge, object B should mark its reference to object A as weak, so that the application knows it can free up the memory for object A without causing problems for object B. Generally, you don’t need to worry about using these property attributes, but you may someday find a need to create a mutually referencing relationship between objects — one example is a container object maintaining relationships to the objects it contains and its relationship to the contained objects maintaining a reference back to their container. The container should maintain its references to the contained objects as strong; the contained objects should maintain their reference to the container as weak.

For example, the declaration

```
@property (readwrite) double exchangeRate;
```

declares a property named exchangeRate, which is a double. The property attribute (readwrite) tells the compiler that this property can be both read and updated outside the object.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_334_0.png)

You also could have specified readonly, in which case, only a getter method is implemented in the implementation. This means that if you attempt to assign a value by using the accessor (I explain how to do that later for variables you can update), you get a compiler error.

Now take a look at the following declaration:

```
@property (nonatomic, strong) NSString* country;
```

It declares a property named country, which is a pointer to an NSString object. Enclosed in parentheses are two attributes: nonatomic and strong.

nonatomic addresses an important technical consideration for multi-threaded systems, which is beyond the scope of this book. nonatomic works fine for applications like this one.

strong directs the compiler to refrain from recycling the referenced object's memory until the owning object — in this case, a Destination — has been recycled. Because the NSString assigned to a Destination could be referenced from other objects, strong prevents the application from giving up the memory occupied by the NSString when some other object that references itself is being recycled.

And, oh yes, nonatomic and strong apply only to pointers to objects.

In Chapter 13, I go over Automatic Reference Counting (ARC), an important feature of Objective-C that makes managing your application's memory simple and easy.

![](img/c8314d682c4965b9dbd970a67d5e0ed1_335_0.png)

## Accessing the instance variables from within the class

After you declare the properties, you can access them from other objects or from main. But before I show you that, I want to show you about accessing them within the class.

You can use the getter and setter accessors within your code. Objective-C follows a simple pattern for naming the accessors it creates for your properties. For instance, for the property named country, the getter is

```
NSString* myCountry = [self country];
```

For the same property, the setter is

```
[self setCountry:aCountry];
```

You also can use the dot notation (which refugees from other object-oriented languages will recognize):

```
NSString* aCountry = self.country;
self.country = aCountry;
```

Now, I want you to update Destination.m to use properties by deleting the bold, italic, underlined code in Listing 14-2 and adding the code in bold.

## Listing 14-2: Using Accessors within the Destination Class

```
#import "Destination.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
#import "Budget.h"
```
