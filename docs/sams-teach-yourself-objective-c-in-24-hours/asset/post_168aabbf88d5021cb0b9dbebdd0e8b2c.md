
## NOTE

## Using id

id is used in this section as the most basic type for an object in Objective-C. Static typing (that is, declaring a property or variable as something such as UIWindow rather than id) is preferred in most cases.

You can expand on a basic declaration by declaring several identifiers that use the same type, as in the following:

```
id currencyConverter, somethingElse;
```

Array declarations can add a bit more complexity, as in the following:

```
id currencyConverter[15], somethingElse[100];
```

But that is about it for variable declarations in C. Because C is valid syntax inside Objective-C code, all of them are usable in Objective-C.

Beyond the declarations, you should consider the basic object-oriented principle of encapsulation. Many people believe that the instance variables of a class should not be directly accessible. They prefer to hide the instance variables themselves to enforce the use of accessors—utility methods that get an instance variable’s value (getter) or set an instance variable’s value (setter).

Because the use of accessors is an implementation standard in these cases, accessors are designed according to the needs of the project. A very common standard (and one that is used in many Objective-C projects) is to declare accessors such as the following:

- (int)value //getter
- (void)setValue: (int)newValue; //setter

You can then write the following code:

```
int localValue = [myObject value]; //use the getter
[localObject setValue: localValue]; //use the setter
```

But this use of accessors to achieve the goal of encapsulation is a convention or standard; it is not enforced in any way. You can write all the accessors you want, but if you have an instance variable declared in this way,

```
id currencyConverter;
```

you can use it directly. You can write

```
currencyConverter = nil;
```

or

```
currencyConverter = myObject;
```

### TIP
Remember that the declaration uses id, and as a result, any type is compatible.

These lines of code bypass accessors and break the encapsulation concept.

## Creating Declared Properties: The Basics

In the simplest view, declared properties enable you to require the use of accessors, thus enforcing encapsulation instead of relying on coding conventions or standards. This section shows you this simplest scenario; the later section, “Working with Attributes for Declared Properties,” shows you the variety of advanced features.

## TRY IT YOURSELF

## Declare and Synthesize a Property

There are two basic components of a declared property: the @property declaration in your interface and a corresponding directive in your implementation that tells the app how the property is created at runtime. You must take steps 1 and 2 in this task to declare the property. Steps 3 and 4 create the corresponding implementation directive and may now be carried out automatically by Xcode as described in this task.

These steps show you how to code them:

- 1. Declare a `currencyConverter` property in your interface.
  It consists of the type and identifier as in a standard declaration preceded by an @property directive. (Eventually it will be declared as a CurrencyConverter type.)
  @property id currencyConverter;
- 2. If you want, you can declare several properties and separate them with commas.
  You must have the same type and attributes.
  @property id currencyConverter, anotherProperty;
- 3. Unless Xcode does it for you automatically (see below), use an @synthesize directive in your implementation file.
  @synthesize currencyConverter;
- 4. If you want, you can synthesize several declared properties with one directive.
  @synthesize currencyConverter, anotherDeclaredProperty, yetAnotherOne;

## Using More Than @synthesize

@synthesize is one of several ways you can implement declared properties. There are other directives and options that are described later in this hour in “Implementing Properties,” but @synthesize is the most basic of the directives. That’s one of the reasons that Xcode can provide the basic @synthesize code for you automatically and behind the scenes. In this section, you start to see how you can create your own @synthesize statements that go beyond the basics.

Listing 9.1 shows the declaration from Hour 8 using a traditional instance variable along with getter and setter accessors.

### LISTING 9.1 Instance Variable Declarations

```
#import <UIKit/UIKit.h>
#import "CurrencyConverter.h"

@interface AppDelegate : UIResponder <UIApplicationDelegate>{
	CurrencyConverter *currencyConverter;
}

- (CurrencyConverter *)currencyConverter; //getter
- (void)setCurrencyConverter: (CurrencyConverter *)newValue; //setter

@end
```

Listing 9.2 shows the instance variable declaration converted to a declared property. Xcode now has enough information to generate the traditional instance variable declarations as well as the same accessors that you could write for yourself in Listing 9.1. As previously noted, this now happens automatically, so all you have to write is the code in Listing 9.2; but the accessors and instance variable are present behind the scenes.

### LISTING 9.2 Instance Declared Properties

```
#import <UIKit/UIKit.h>
#import "CurrencyConverter.h"

@interface AppDelegate : UIResponder <UIApplicationDelegate>

@property CurrencyConverter *currencyConverter;

@end
```

### TIP
Note that in Listing 9.2 there are no instance variables. The brackets enclosing the instance variables are removed. As you see in the next section, this is not always the case.

## Dealing with Memory for Objects

The simplicity of these declarations (`type` and `identifier`) can become a weakness when dealing with objects. One of the challenges of developing object-oriented languages and compilers has always been managing memory. If you declare an `int` in a section of code such as a function or block, when control is passed out of that block, the `int` is undefined. In most implementations, a location in memory has been assigned to each variable declared in the block; often these variables are stored in a stack. When control passes out of the block, because those variables are undefined, the entire section of the stack that was allocated for the block's variable is deleted.

### NOTE
Cut back is a term used particularly in Burroughs large systems—the first major operating system written in a high-level language.

Because you know that your local variables disappear on exit from the block, if you want to preserve their values, you need to somehow preserve them before leaving the block. A common way of doing this is to set a variable that is outside the block to the value of the variable that will be cut back, possibly by passing the value out as a result of a function call.

Objects are not simple variables such as an `int` or `float`. Moving them around in memory can require a good deal of manipulation to find space for these often large objects. More important, in most object-oriented languages, objects such as class instances that are declared in a block are not automatically cut back. Thus, in many object-oriented languages, it is not enough just to declare a variable: If it is an object, you also have to create it and delete it.

### NOTE
An `int` that is declared in a block may be initialized to nil or just left undefined depending on the language, operating system, and compiler. But nil or not, it usually takes the same amount of space when it is uninitialized or initialized to a value.

You have seen this code already in calls to `alloc` and `init`. If you do not use Automatic Reference Counting (ARC), you would add a call to `dealloc` to the standard `alloc` and `init` calls to handle releasing memory for objects. (Although ARC is the standard today, you may encounter other memory management techniques in legacy code.)

## Working with Attributes for Declared Properties

After you start dealing with memory issues, you see one of the weaknesses of traditional declarations: It is not enough just to specify a type and identifier. When dealing with objects, you need to provide additional information such as how they will be managed in memory. The declared property syntax allows for attributes to be placed in parentheses, and you can use them to specify a number of attributes about the property you are declaring.

One property that is used with ARC is strong. You see it defined in “Setter Semantics” later in this hour. For now, just use it in your declaration as follows (this avoids a compiler error).

```
@property (strong) CurrencyConverter *currencyConverter;
```

## Using Declared Properties

Remember, if you are modifying legacy code, you need to add an @synthesize directive in your implementation file. By convention, it is placed at the top of the implementation file right after @implementation.

```
@synthesize myCurrencyConverter;
```

## Add a Property and a Method to Your Code

You can use declared properties in two ways. To explore those two ways, add a method to CurrencyCalculator and two properties to AppDelegate, as shown in the following steps:

- 1. Add a calculate method to CurrencyCalculator.h.

```
@interface CurrencyConverter : NSObject
- (void)calculate;
@end
```

- 2. You can add a shell of the method to the implementation in CurrencyCalculator.m.

```
@implementation CurrencyConverter
- (void)calculate {
}
@end
```
