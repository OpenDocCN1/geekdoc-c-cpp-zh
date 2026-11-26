![](bbox=[0.06, 0.11, 0.87, 0.45])

FIGURE 14.5
Check to see that the instance is created.

# # Implementing a Method

The Converter class can create an instance, as you have just seen, but it cannot do much of anything except perform the instance methods specified in the NSObject class and protocol. You need to implement a converter method to make it useful.

If you have gone through a process of analysis and design similar to “Working with a New Project” at the beginning of this hour, you know what you have to do inside the convertUnits:withFactor: method: Multiply units by factor.

In this section, you see two ways of doing this. The first method is a detailed step-by-step method that shows you how to manage the conversion to and from NSNumber objects and arithmetic float values. The second method is a concise one-line compression of the step-by-step method.

> **TIP**
> As you work through code such as this, you might want to use a step-by-step method until you are familiar with the various type and class conversion routines.