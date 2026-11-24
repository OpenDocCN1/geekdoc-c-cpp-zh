
```
@synthesize operand1, operand2, accumulator;

-(id) init
{
    self = [super init];

    operand1 = [[Fraction alloc] init];
    operand2 = [[Fraction alloc] init];
    accumulator = [[Fraction alloc] init];

    return self;
}

-(void) clear
{
    if (accumulator) {
        accumulator.numerator = 0;
        accumulator.denominator = 0;
    }
}

-(Fraction *) performOperation: (char) op
{
    Fraction *result;

    switch (op) {
        case '+':
            result = [operand1 add: operand2];
            break;

        case '-':
            result = [operand1 subtract: operand2];
            break;

        case '*':
            result = [operand1 multiply: operand2];
            break;

        case '/':
            result = [operand1 divide: operand2];
            break;
    }

    accumulator.numerator = result.numerator;
    accumulator.denominator = result.denominator;

    return accumulator;
}

-(void) dealloc
{
    [operand1 release];
    [operand2 release];
    [accumulator release];
    [super dealloc];
}

@end
```

## Designing the UI

You may have noticed that you have two xib files in your project’s Resources folder: one called MainWindow.xib and the other called Fraction_CalculatorViewController.xib. You don’t need to work with the former file at all, so open up the latter by double-clicking on its file name. When Interface Builder starts up, you’ll see that you have an icon labeled View displayed in the window labeled Fraction_CalculatorViewController.xib. This is shown in Figure 21.23. If the View window isn’t already open, double-click on the icon and open it. Inside this View window is where you will design your calculator’s UI. Make the connections between each digit button and the clickDigit: method. Do this by Control-click-dragging each button in turn to the File’s Owner icon in the Fraction_CalculatorViewController.xib window and selecting clickDigit: from the Events drop-down. Also, for each digit button, in the Inspector window set the Tag value to the number that corresponds to the button’s title. So for the digit button labeled 0 set the Tag value to 0, for the digit button labeled 1, set the Tag value to 1, and so on. Draw the remaining buttons in the View window and make the corresponding connections. Don’t forget to insert a label for the calculator’s display and Control-click-drag from the File’s Owner to the label. Select display from the Outlets dropdown that appears. That’s it! Your interface design is done and your fraction calculator application is ready to be put into action.

![](img/baa6a987bf81f56f303131b940ee64a8_500_0.png)

Figure 21.23 Fraction_CalculatorViewController.xib window.

## Summary

Figure 21.24 shows the Xcode project window so that you can see all the files related to the Fraction calculator project.

![](img/baa6a987bf81f56f303131b940ee64a8_501_0.png)

Figure 21.24 Fraction calculator project files.

The following summarizes the steps you followed to create your iPhone fraction calculator application:

- 1. Created a new View-based Application.
- 2. Entered your UI code into the `Fraction_CalculatorViewController.h` and `.m` files.
- 3. Added the Fraction and Calculator classes to the project.
- 4. Opened `Fraction_CalculatorViewController.xib` in Interface Builder to create the UI.
- 5. Made the view window's background black.
- 6. Created a label and buttons and positioned them inside the View window.
- 7. Control-click-dragged from File's Owner to the label you created in the View window and set that to display.
- 8. Control-click-dragged from each button in the View window to the File’s Owner and made the connection to the appropriate action method. For each digit button, you set the tag button attribute to the corresponding digit 0–9 so that the clickDigit: method could identify which button was pressed.

It was a worthwhile exercise learning how to use a view controller, even though it was more work than simply doing everything in the app controller. However, if you want to do any sort of sophisticated things in your application, such as animation, responding to screen rotation, using a navigation controller, or building a tabbed interface, you’ll need to use a view controller.

Hopefully this brief introduction to developing iPhone applications gives you a good start for writing your own iPhone applications. As noted earlier, there are many features offered in UIKit and lots for you to explore!

There are several limitations with our fraction calculator application. Many of these are addressed in the exercises that follow.

## Exercises

- 1. Add a Convert button to the fraction calculator application. When the button is pressed, use the Fraction class’s convertToNum method to produce the numeric representation of the fractional result. Convert that result to a string and show it in the calculator’s display.

- 2. Modify the fraction calculator application so that a negative fraction can be entered if the – key gets pressed before a numerator is entered.

- 3. If the value of zero is keyed in for a denominator for either the first or second operand, display the string Error in the fraction calculator’s display.

- 4. Modify the fraction calculator application so that calculations can be chained. For example, allow for the following operation to be keyed: 1/5 + 2/7 – 3/8 =

- 5. You can add an icon to your application that will appear on the iPhone’s home screen. This can be done by adding an image to be used as the icon (.png file) to your application’s Resources folder and setting the value of the “Icon file” key in your information property list (Info.plist file in your Resources folder) to this image file, as shown in Figure 21.25. Find a suitable calculator image on the Internet that you can use and set up the fraction calculator to use this image as its application icon.

![](img/baa6a987bf81f56f303131b940ee64a8_503_0.png)

Figure 21.25 Adding an application icon.

## Part IV

## Appendixes

- A Glossary
- B Objective-C Language Summary
- C Address Book Source Code
- D Resources

![](img/baa6a987bf81f56f303131b940ee64a8_505_0.png)

## Glossary

This appendix contains informal definitions for many of the terms you will encounter. Some of these terms have to do directly with the Objective-C language itself, whereas others gain their etymology from the discipline of object-oriented programming. In the latter case, I provide the meaning of the term as it specifically applies to the Objective-C language.

- **abstract class** A class defined to make creating subclasses easier. Instances are created from the subclass, not of the abstract class. See also concrete subclass.
- **accessor method** A method that gets or sets the value of an instance variable. Using accessor methods to set and retrieve the values of instance variables is consistent with the methodology of data encapsulation.
- **Application Kit** A framework for developing an application’s user interface, which includes objects such as menus, toolbars, and windows. Part of Cocoa and more commonly called AppKit.
- **archiving** Translating the representation of an object’s data into a format that can later be restored (archived).
- **array** An ordered collection of values. Arrays can be defined as a basic Objective-C type and are implemented as objects through the NSArray and NSMutableArray classes.
- **automatic variable** A variable that is automatically allocated and released when a statement block is entered and exited. Automatic variables have scope that is limited to the block in which they are defined and have no default initial value. They are optionally preceded by the keyword auto.
- **autorelease pool** An object defined in the Foundation framework that keeps track of objects that are to be released when the pool itself is released. Objects are added to the pool by sending them autorelease messages.
- **bitfield** A structure containing one or more integer fields of a specified bit width. Bitfields can be accessed and manipulated the same way other structure members can.
- **category** A set of methods grouped together under a specified name. Categories can modularize the method definitions for a class and can be used to add new methods to an existing class.
- **character string** A null-terminated sequence of characters.
- **class** A set of instance variables and methods that have access to those variables. After a class is defined, instances of the class (that is, objects) can be created.
- **class method** A method (defined with a leading + sign) that is invoked on class objects. See also instance method.
- **class object** An object that identifies a particular class. The class name can be used as the receiver of a message to invoke a class method. In other places, the class method can be invoked on the class to create a class object.
- **cluster** An abstract class that groups a set of private concrete subclasses, providing a simplified interface to the user through the abstract class.
- **Cocoa** A development environment that consists of the Foundation and Application Kit frameworks.
- **Cocoa Touch** A development environment that consists of the Foundation and UIKit frameworks.
- **collection** A Foundation framework object that is an array, a dictionary, or a set used for grouping and manipulating related objects.
- **compile time** The time during which the source code is analyzed and converted into a lower-level format known as object code.
- **composite class** A class that is composed of objects from other classes; often it’s used as an alternative to subclassing.
- **concrete subclass** A subclass of an abstract class. Instances can be created from a concrete subclass.
- **conform** A class conforms to a protocol if it adopts all the required methods in the protocol, either directly through implementation or indirectly through inheritance.
- **constant character string** A sequence of characters enclosed inside a pair of double quotation marks. If preceded by an @ character, it identifies a constant character string object of type NSString.
- **data encapsulation** The notion that the data for an object is stored in its instance variables and is accessed only by the object’s methods. This maintains the integrity of the data.
