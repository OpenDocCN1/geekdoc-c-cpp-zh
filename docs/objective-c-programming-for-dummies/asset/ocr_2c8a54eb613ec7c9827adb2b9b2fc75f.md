strong directs the compiler to refrain from recycling the referenced object's memory until the owning object — in this case, a Destination — has been recycled. Because the NSString assigned to a Destination could be referenced from other objects, strong prevents the application from giving up the memory occupied by the NSString when some other object that references itself is being recycled.

And, oh yes, nonatomic and strong apply only to pointers to objects.

In Chapter 13, I go over Automatic Reference Counting (ARC), an important feature of Objective-C that makes managing your application's memory simple and easy.

![](bbox=[0.12, 0.26, 0.22, 0.35])

# Accessing the instance variables from within the class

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

# Listing 14-2: Using Accessors within the Destination Class

```
#import "Destination.h"
#import "CashTransaction.h"
#import "CreditCardTransaction.h"
#import "Budget.h"
```