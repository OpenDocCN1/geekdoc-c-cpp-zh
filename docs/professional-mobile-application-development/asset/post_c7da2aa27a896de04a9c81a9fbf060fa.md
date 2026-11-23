
## Instance Variables

The attributes that are declared between the curly brackets are instance variables. Instance variables are declared like local or global variables, but have a different scope. Instance variables by default are visible in all instance methods of a class and its subclasses.

## Methods

Methods can be declared as either instance methods or class methods. Instance methods are called by sending a message directly to the instance of the class, which means you need to have your own instance of the class before you can call these methods. Instance methods are prefixed with a minus sign (-). The following is an example of the declaration for an instance method that returns the name of the animal, and takes no parameters:

```
- (NSString *)getNameOfAnimal;
```

A class method does not require an instance of a class. You call a class method by sending a message to the unique class object. C# or Java developers may recognize class methods as static methods. The following method returns an array containing a list of all nonextinct animals:

```
+ (NSArray *)getNonExtinct();
```

## Calling Methods

You may have noticed that Objective-C is heavy on the use the brackets. In Objective-C, methods are not called in the traditional sense; their objects are sent messages. The syntax for sending messages is to enclose the name of the object and the message with square brackets:

```
[object method];
[object methodWithInput:input];
```

Methods can return values:

```
output = [object methodWithOutput];
output = [object methodWithInputAndOutput:input];
```

Objective-C 2.0 provides a dot-notation that can be used to invoke methods. Many new Objective-C developers like this syntax because it looks like other languages in which they are more proficient.

Implementation in Non-Dot Notation:

```
int lastLocation = [myAnimal getLastLocation];
```

Implementation in Dot Notation:

```
int lastLocation = myAnimal.getLastLocation;
```

## Control Structures

Oftentimes when learning a new language, we like to look at the control structures to get an idea of how to implement these types of structures.

### If Statements

If statements are pretty straightforward in Objective-C. The following example checks to see if an array of animal names contains a name “luna”:

```
NSArray *animalNames = ...;
NSString *nameOne = @"luna";
if ( [animalNames containsObject: nameOne] )
{
    ...
}
else
{
    // do something else
}
```

### For Loops

The standard C for loop can be used to iterate over an enumerable object such as an array in Objective-C. The following example loops over an array of animal objects and prints their location to the console screen:

```
NSArray *animals = ...;
NSUInteger animalCount = [animals count];
for (j=0; j < animalCount; j++ )
{
    NSLog([[animals objectAtIndex: j] getLastLocation]);
}
```

### Fast Enumeration

Objective-C 2.0 also gives us new syntax for a control structure called Fast Enumeration. Fast Enumeration is easier for developers to code, and runs faster than other traditional loops such as for and while loops.

```
NSMutableArray *animals = ...
for (Animal *singleAnimalObject in animals )
{
    NSLog([singleAnimalObject getLastLocation]);
}
```

### Try Catch

Error handling is one of those developer religious debates that we are not going to get into in this chapter. We will tell you that exception handling in Objective-C is expensive, and was designed for catching programmer errors or other nonrecoverable problems. If you can test for an error condition in advance, you should do so rather than catching exceptions. Your code will run faster.

The following example illustrates the structure of exception handling in Objective-C:

```
@try {
    // code that may cause the exception
}
@catch (NSException *e) {
    //exception is caught and logic should be added to handle the exception
}
@finally {
    // code that should be executed no matter if an exception has occurred or not.
}
```

Now that the Objective-C basics are covered, you can dive in and create your first native iOS app with Objective-C and the iOS SDK.

## HELLO WORLD APP

Before you can run, you need to walk. We are not huge fans of creating Hello World-type apps, but with the iOS SDK and Objective-C so different from many other application frameworks, we felt it made sense.

This section illustrates the steps needed to create a simple iOS application that contains a label and a button. When the button is touched, the text in the label changes. This allows us to explain xCode and the various tools contained within xCode that are required when making an iOS application.

## Creating the Project

After opening xCode, create a Single View Application project type found under the iOS project types, as shown in Figure 7-23. When you select a Single View Application, xCode generates the files you need to start creating an iOS app that has only one view.

![](img/a2ee65fa12dec630c30eee1873b57f84_237_0.png)

FIGURE 7-23: iOS project template

After you select a project template, you are prompted to enter the project level options as shown in Figure 7-24.

![](img/a2ee65fa12dec630c30eee1873b57f84_238_0.png)

FIGURE 7-24: iOS project options

For this example, enter a product name of Hello World, target the iPhone, set the company identifier to whatever you choose, and leave the default settings for the rest.

## Product Name

xCode uses the product name you enter to name your project and the application. If you want your application name to show up differently in iOS, there is an option in the .plist file to set the display name of the app.

## Company Identifier

This identifier is used to generate the bundle identifier for the iOS app. The company identifier is usually something like com.gravityworksdesign.

## Bundle Identifier

The bundle identifier is automatically generated for you and is a combination of the product name and company identifier. This identifier is used when provisioning your app to be installed on devices. The bundle identifier is unique to an app, and the Apple developer tools will not allow you to provision an app when an existing app is using the same bundle identifier.

## Class Prefix

The text you enter into the Class Prefix field is prefixed to the filenames and class names of all header and implementation files.

### Device Family

This option enables you to target which type of device your application will run on: iPhone, iPad, or Universal. Universal allows your application to be run on both iPhone and iPad. Beneath Device Family are three checkboxes:

- Use Storyboard: As mentioned previously in this chapter, Storyboards are new to iOS 5. They are a great feature to aid in iOS development, but some developers are stuck in their ways, and may not like Storyboards (or may have some other valid reason). This option creates .xib files for every view just like previous versions of the iOS SDK/xCode.

- Use Automatic Reference Counting: A new feature to iOS 5, automatic reference counting manages memory so that developers do not have to do it themselves. Automatic reference counting can be considered a type of garbage collection mechanism. If you are creating an application that needs to be deployed on versions of iOS less than 5, automatic reference counting is not supported, so this option must be disabled.

- Include Unit Tests: When this option is checked, xCode generates the file structure for a set of unit tests for your iOS application. It is your responsibility to create and maintain these unit tests.

After the project has been created, you will see a screen similar to Figure 7-25. This screen contains the project level options for your app. On this screen, you can add a launch image (splash screen), the app icon, target-specific device orientations, target-specific versions of iOS, and the list goes on and on.

![](img/a2ee65fa12dec630c30eee1873b57f84_239_0.png)

FIGURE 7-25: iOS Project screen
