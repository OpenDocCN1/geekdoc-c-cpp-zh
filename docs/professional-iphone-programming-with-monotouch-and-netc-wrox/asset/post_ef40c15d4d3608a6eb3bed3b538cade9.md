
question is on an Objective-C object or a C struct. Typically, this doesn't represent much of a problem, because it's clear from context which it is. If you're accessing the `text` property of a label, for example, you're clearly working with an Objective-C object. C structs act strictly as data models; they do _not_ have methods. In the example code, `aLabel` is sent a message, so you can see that it is not a struct. In Objective-C 2.0, dot notation for property values were added so instead of

```
[label setText:aString];
```

you can now just write

```
label.text = aString;
```

Another clue is that, because labels are common UI components, and because most iPhone app UIs are created using members of the Objective-C based UIKit, you can infer that `aLabel` is an Objective-C object.

The last line of the Objective-C example shows where C and Objective-C can mix. `NSLog` takes its arguments within parentheses, so it's a plain old C function. But, because it's a function written specifically for Objective-C, it "knows" what to do with the Objective-C objects and values it's passed. As a MonoTouch developer learning to read Objective-C, you don't need to worry about _how_ this is done. Still, it doesn't hurt to have some idea of how Objective-C and C can coexist like this. Simply put, the Objective-C runtime is a library written in C. Anything you can do with Objective-C syntax, you can also accomplish by coding directly against the Objective-C runtime library. It's tedious and cumbersome and something few app developers will ever have to do, but that's how they would do it.

## Memory Management

The last aspect of Objective-C that's most likely to confuse you at first is its memory-management.

Based on reference-counting, Objective-C's method of managing memory leaves the developer with a lot of control and responsibility over when an object should be created and when it should be destroyed. On the desktop, Objective-C supports garbage collection (as of Objective-C 2.0). It is not, however, available on the iPhone. This is one of the many things MonoTouch does for us. And although reference-counting is trivially simple compared to other methods of non-GC memory management, it still requires that a developer be cautious and extremely methodical while writing iPhone apps in Objective-C.

If you've ever used an iPhone app for a few minutes and then had it crash on you, it's likely that the developer wasn't paying enough attention to managing memory, and a leak resulted in depletion of system resources. That scenario prompts the OS to shut the app down before it takes _everything_ and brings the device to a halt, likely requiring a reboot. Hence, the crash.

As a MonoTouch developer, you're fortunate in that you can generally safely ignore any reference-counting you find in the Objective-C source you're reading.

Here's a list of messages involved in reference-counting:

- retain
- release
- autorelease

When you see these messages, feel free to discard them when mentally translating to C#.

In terms of implementation, reference-counting doesn't go away just because of MonoTouch, but because MonoTouch handles it for you, you can skip over those three messages and continue mentally parsing without concern.

It isn't inconceivable that there will be times when you *do* need to be aware of how memory is being handled in a particular block of Objective-C, but, for now, be happy that the burden has all but been taken off your shoulders.

Incidentally, the number of bugs in your apps, and, in turn, the number of crashes your users are likely to encounter, decreases tremendously because of what MonoTouch does for you. Even seasoned, expert Objective-C developers routinely make mistakes where memory-management is concerned.

When you belong to a demographic that's known for staying up for several days straight, drinking gallons of caffeinated beverages to remain alert, becoming sloppier by the minute, and constantly being “almost done with this feature,” the benefits of having a tool like MonoTouch cannot be overstated.

Once you've become comfortable with the syntactical and conceptual issues you looked at in this section, you should have just enough of an understanding of Objective-C to be able to determine well enough what's going on.

For the rest, the “cheat sheets” in the following section should help you with the smaller-picture issues you'll encounter along the way (terminology, compiler directives, and so on).

## CHEAT SHEETS

This section consists of a series of quick-reference translation tables organized by aspects of Objective-C and their corresponding C# analogs:

- Terminology
- Compiler Directives
- Data Types

The tables are organized by these categories and then in alphabetical order for the term/data type and so on.

Sometimes there isn't a C# equivalent for an item. In those cases, an explanation of the closest concept will be given, as well as whether or not it's something you need to worry about. There are a few things that can simply be ignored.

It's important to remember that these tables are meant to be a quick way to find the *closest C# version of an aspect of Objective-C. The technical underpinnings may vary widely, but for getting the gist of what's going on, these tables will help.

### Terminology

In French, “sensible” has the same meaning as the English word “sensible,” and the word “sensible” has the same meaning as the English word “sensitive.” The two languages have many things in common, and that often helps, but sometimes those commonalities are the source of confusion.

The same is true for any true programming languages, but even more so in this case. Objective-C and C# are both object-oriented languages, but how they’re implemented differs enough that to properly speak about one or the other requires independent sets of jargon.

Table 14-1 contains terms you’re likely to encounter in documentation or publications on Objective-C, and how to translate those terms into what you would likely find in C# documentation when analogous concepts are being discussed.

### TABLE 14-1: Terminology in Objective-C and C#

| IN OBJECTIVE-C... | IN C#... | NOTES |
| :--- | :--- | :--- |
| Attributes | N/A | In C#, attributes are used to provide metadata about a class. In Objective-C, attributes apply specifically to properties. They give the compiler information on how to generate a property (whether it should be treated as a value type, a reference type, and so on). |
| Categories | Extension Methods | Almost identical in use. You also might encounter the term “category method.” The word “categories” in Objective-C typically refers to a group of “category methods.” Also note that the convention is for categories to be defined in files that follow the naming convention ExtendedType+CategoryName.h/.m. So, for NSString, you might see NSString+JSONParsing.h/.m. What follows the “+” is a short name that describes what the category methods are for. In this case, you should expect the category to add methods to NSString for parsing JSON. It isn’t always so clear, though, because some developers are better at descriptive naming than others. |
| “Conforms to...” | “Implements interface...” | In C#, we say that a class implements an interface. In Objective-C, interfaces are called protocols, and classes are said to “conform” to a protocol. So, if an Objective-C class “conforms to the XYZ protocol,” it’s basically the same as saying that a C# class “implements the XYZ interface.” |
| Delegates | Events | Many Objective-C types have a property called “delegate” to which a protocol (an interface in C#) implementation is assigned. The implementation can exist in the current class (someObject.delegate = self) or in another object entirely. Functionally, Objective-C delegates implement methods that would be events in C#. Where it makes sense, some Objective-C delegates have been bound as C# events in MonoTouch, making the experience feel much more natural to C# developers. |
