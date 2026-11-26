
## TRY IT YOURSELF

## Build an iOS App with Best Practices

The following steps summarize and review the creation of a Testbed app for iOS using the concepts that have been introduced in the last few hours and in the previous sections of this hour:

- 1. Create a new Xcode project from the iOS Single View Application template, as shown in Figure 14.1.

![](img/9da407f2ae297f36af759d609f6f9e9f_215_0.png)

FIGURE 14.1 Create a new project.

- 2. Name it Testbed in the project options as shown in Figure 14.2.

- 3. Open AppDelegate.h and add a forward @class declaration for Converter. (It goes just before the @interface line.)

- 4. Add an instance declared property for the converter:

```
@property (strong) Converter *converter;
```

AppDelegate.h should look like Figure 14.3 at this point.

![](img/9da407f2ae297f36af759d609f6f9e9f_216_0.png)

FIGURE 14.2 Set the project options.

![](img/9da407f2ae297f36af759d609f6f9e9f_216_1.png)

FIGURE 14.3 Finish the AppDelegate interface.

GO TO The strong attribute is explained in Hour 16, “Managing Memory and Runtime Objects,” p. 221.

> **TIP**
> Note that you may have a warning until after you complete the following step.

- 5. Create the Converter class. Use File, New, File, Objective-C Class and make it a subclass of NSObject, as shown in Figure 14.4. Save it in your project's folder.

![](img/9da407f2ae297f36af759d609f6f9e9f_217_0.png)

FIGURE 14.4 Create the Converter class.

- 6. Create a Converter instance and assign it to the converter property in AppDelegate.m with this code. Place it in applicationDidFinishLaunchingWithOptions: just before the return statement.

```
_converter = [[Converter alloc] init];
```

- 7. You must import Converter.h into AppDelegate.m. So add the #import statement to the top of the file.

- 8. Set a breakpoint on the assignment statement created in step 6, and run the app on any of the simulators you have installed. You should see that converter is not allocated when the breakpoint is reached; if you step over that line, you should see that it is now created, as shown in Figure 14.5.

![](img/9da407f2ae297f36af759d609f6f9e9f_218_0.png)

FIGURE 14.5 Check to see that the instance is created.

## Implementing a Method

The Converter class can create an instance, as you have just seen, but it cannot do much of anything except perform the instance methods specified in the NSObject class and protocol. You need to implement a converter method to make it useful.

If you have gone through a process of analysis and design similar to “Working with a New Project” at the beginning of this hour, you know what you have to do inside the convertUnits:withFactor: method: Multiply units by factor.

In this section, you see two ways of doing this. The first method is a detailed step-by-step method that shows you how to manage the conversion to and from NSNumber objects and arithmetic float values. The second method is a concise one-line compression of the step-by-step method.

> **TIP**
> As you work through code such as this, you might want to use a step-by-step method until you are familiar with the various type and class conversion routines.

## TRY IT YOURSELF

## Build a Step-by-Step Conversion Routine

Here is the detailed conversion routine. These steps provide the full details for a debugging view of what is happening:

- 1. Declare the convertUnits method in Converter.h. When you add the declaration, the file looks like this:

```
@interface Converter: NSObject
- (NSNumber *) convertUnits: (NSNumber *)units withFactor: (NSNumber *)factor;
@end
```

- 2. Add the definition to Converter.m. Add the method header and brackets to begin. You can copy the declaration from the interface file and just change the semicolon at the end to brackets. When you have added the method header to the interface file, the file should look like this:

```
#import "Converter.h"

@implementation Converter

- (NSNumber *) convertUnits: (NSNumber *)units withFactor: (NSNumber *)factor{
}

@end
```

- 3. For debugging, declare float variables inside the convertUnits:withFactor: method and set them to the arguments:

```
float f1 = [units floatValue];
float f2 = [factor floatValue];
```

- 4. Do the arithmetic and return the result as an NSNumber:

```
return [NSNumber numberWithFloat: (f1 * f2) ];
```

- 5. In AppDelegate.m, locate applicationDidFinishLaunchingWithOptions:. Before allocating the Converter (step 5 in “Build an iOS App with Best Practices”), create local NSNumber variables to use as the arguments to the new method. Set them to any test values you want to use:

```
NSNumber * myUnits = [NSNumber numberWithFloat:5];
NSNumber * myFactor = [NSNumber numberWithFloat:10];
_converter = [[Converter alloc] init ];
```

- 6. You may still have a breakpoint set on the line that allocates the Converter instance. If not, set one there.

- 7. Add the invocation of convertUnits:withFactor: to applicationDidFinishLaunchingWithOptions:. It should now look like Figure 14.6.

![](img/9da407f2ae297f36af759d609f6f9e9f_220_0.png)

FIGURE 14.6 Invoke convertUnits:withFactor:.

> **TIP**
> In step 7, you will have a warning because result is not used.

GO TO Hour 23, “Working with the Debugger,” p. 293, explains how to use NSLog to write a value to the log rather than storing it in a variable that you declare only for the purpose of debugging.

- 8. Set a breakpoint on the invocation of convertUnits:withFactor: and run it. When execution stops, you should be able to see your debugging variables set properly. Use the controls as shown in the debug pane at the bottom of the workspace window in Figure 14.6 to step into convertUnits:withFactor:.

- 9. Monitor the variables you created in step 3 to make certain that the arguments are passed in properly. You can create temporary variables for them to view in the debugger.

GO TO Hour 23, “Working with the Debugger,” p. 293, for techniques to write variables to NSLog.

- 10. Eliminate any debugging code, and you’re done.

Remember that this process is painstakingly slow and pedantic to show you how you can use the debugger and temporary variables to track the app's execution. Many people find that this step-by-step process is the only way to track down certain types of bugs that are caused by careless typing. Xcode is very good at catching mistakes as you make them, but some types of errors slip past. And, because the eye and brain work together to help you process what you see, you (and perhaps several colleagues) can look at code with a dash instead of a minus sign and never notice that the symbol is a fraction of an inch too big for a minus sign.

## Expanding the Class with init Methods

This is an example of how you can develop a method in a real-life project. The method started as a currency converter, and it performs the conversion task well; you just pass in the units to convert and the conversion factor.

Some conversions do not require a conversion factor to be passed in each time. Feet to meters, for example, can be done with a constant. Even currency conversion is often done with a relatively constant value such as the real-time value from the close of yesterday’s foreign exchange trading.

> **NOTE**
> For currency conversion for a specific business, the conversion factor is often set periodically to a value that reflects both the real-time value on foreign exchange markets as well as a markup for the business.

Just as you refined the syntax of the method in order to create `convertUnits:withFactor:`, you can also refine the functionality so that you can store the conversion factor inside the `Converter` instance. That requires three changes:

- Add a declared property for the factor.
- Create an `init` method that takes the factor as an argument and sets the property.
- Add a new method that uses the declared property for the factor. It is `units:` because it already has the factor.

You also need accessors for the factor (both a getter and a setter), but they come for free with the synthesis of a declared property.
