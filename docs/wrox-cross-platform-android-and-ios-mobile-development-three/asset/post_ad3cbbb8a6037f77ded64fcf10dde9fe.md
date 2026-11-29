
The same is true for any true programming languages, but even more so in this case. Objective-C and C# are both object-oriented languages, but *how* they're implemented differs enough that to properly speak about one or the other requires independent sets of jargon.

Table 14-1 contains terms you're likely to encounter in documentation or publications on Objective-C, and how to translate those terms into what you would likely find in C# documentation when analogous concepts are being discussed.

### TABLE 14-1: Terminology in Objective-C and C#

| IN OBJECTIVE-C... | IN C#... | NOTES |
|---|---|---|
| Attributes | N/A | In C#, attributes are used to provide metadata about a class. In Objective-C, attributes apply specifically to properties. They give the compiler information on how to generate a property (whether it should be treated as a value type, a reference type, and so on). |
| Categories | Extension Methods | Almost identical in use. You also might encounter the term "category method." The word "categories" in Objective-C typically refers to a group of "category methods." Also note that the convention is for categories to be defined in files that follow the naming convention ExtendedType+CategoryName.h/.m. So, for NSString, you might see NSString+JSONParsing.h/.m. What follows the "+" is a short name that describes what the category methods are for. In this case, you should expect the category to add methods to NSString for parsing JSON. It isn't always so clear, though, because some developers are better at descriptive naming than others. |
| "Conforms to..." | "Implements interface..." | In C#, we say that a class *implements* an interface. In Objective-C, interfaces are called protocols, and classes are said to "conform" to a protocol. So, if an Objective-C class "conforms to the XYZ protocol," it's basically the same as saying that a C# class "implements the XYZ interface." |
| Delegates | Events | Many Objective-C types have a property called "delegate" to which a protocol (an interface in C#) implementation is assigned. The implementation can exist in the current class (someObject.delegate = self) or in another object entirely. Functionally, Objective-C delegates implement methods that would be events in C#. Where it makes sense, some Objective-C delegates have been bound as C# events in MonoTouch, making the experience feel much more natural to C# developers. |
| Interfaces | Class definition | In Objective-C, an interface (see `@interface` in Table 14-2) specifies the class name, superclass, which protocols (interfaces in C#) it implements, its local instance variables, method definitions, and properties. It goes in the class's header file. In C#, the class definition and its implementation are the same. |
| Messages | Methods | Wherever “messages” are discussed, it’s safe to think of them as C# methods. Though there are differences, for the purposes of reading Objective-C, you can usually get away without having to consider these differences. |
| Properties | Properties | Though properties are similar between Objective-C and C#, their purposes can be quite different. In Objective-C, properties don’t just generate getters and setters for local instance variables, but can also handle some of the repetitive drudgery of Objective-C, such as reference-counting. Because C# is garbage-collected, and because MonoTouch takes care of reference-counting for us, the particulars of Objective-C’s property implementation don’t matter much to the C# developer. One thing to remember is that Objective-C properties are always accessed via “self” (the equivalent of C#’s “this”). It’s also the only place Objective-C makes use of dot-notation (`self.propertyName = someVariable`). |
| Protocols | Interfaces | An Objective-C protocol is very similar to a C# interface, but with one important exception: Objective-C protocols can be partially implemented. With Objective-C 2.0, developers can now specify that a method is required (see `@optional` and `@required` in Table 14-2). However, traditionally, Objective-C protocols don’t require full implementation. |
| Receivers | Object instances | In Objective-C, you “send messages,” and those messages go to a “receiver.” In C#, you “call methods” on an “object.” |
| Selectors | Methods | Like messages, the C# developer can safely think of selectors as methods. The distinction becomes important when working with the Objective-C runtime. For more information, see Chapter 11 on creating MonoTouch bindings. |

## Compiler Directives

As discussed in the “Basic Syntax and Concepts” section, compiler directives, which are preceded by the “@” symbol, tell the compiler that there’s work for it to do.

Sometimes, a compiler directive is intended to replace code that, were it written by the developer, would be more or less identical regardless of the app being written. The first directive listed — that for string literals — is a good example. Strings are used often in app development, and developers shouldn't have to write the code to manually instantiate a string (unless there's a specific reason to do so, which, with strings, is often not the case). So, the @" directive frees the developer from having to write that repetitive code.

In other cases, compiler directives can provide metadata. They can represent code that would be tedious to write that the compiler can safely generate for you.

Whatever function they perform, they're instructions that serve a purpose at compile time. Table 14-2 contains these compiler directives.

### TABLE 14-2: Compiler Directives in Objective-C and C#

| OBJECTIVE-C | APPLIES TO... | C# | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| @"string" | Data Types | "string" | The only significant difference between string literals in Objective-C and string literals in C# is the "@" symbol that precedes the literal in Objective-C. Otherwise, the two may be treated equally. |
| @catch() | Exception Handling | catch | Functionally equivalent. |
| @class | Data Types | using | @class is used in Objective-C when referencing a data type that hasn't been defined in any of the header files referenced by the current class. It's a way of telling the compiler that the data type exists, but to resolve it at runtime. |
| @dynamic | Properties | None | When properties are declared in Objective-C, the compiler expects to find a corresponding implementation in the class body. Sometimes a property implementation is created at runtime. @dynamic tells the compiler not to look for implementations for the specified properties. |
| @end | Classes/Interfaces/Extension Methods | } | @end allows the compiler to recognize the end of an Objective-C definition. Translating to C# is as simple as substituting a closing curly-brace. |
| @finally | Exception Handling | finally | Functionally equivalent. |
| @implementation | Classes | Class definition | Objective-C splits a class definition and its implementation between two files (".h" and ".m"). C# combines these in the same file. The C# equivalent is the beginning of a class definition. |
| @interface | Classes | None | Not to be confused with C#'s interface keyword, @interface begins an Objective-C class definition (found in a class implementation's header file). C# basically combines @interface and @implementation in one line (public class ClassName...). |
| @optional | Interfaces | None | Indicates that the specified methods in an Objective-C protocol (analogous to a C# interface) don't have to be implemented. There is no equivalent in C#. |
| @private | Scope | private | Functionally equivalent. |
| @property | Properties | property | An Objective-C property consists of a definition and implementation. The @property directive goes in a class's header file. It specifies the property's attributes (in parentheses), data type, and name. Its implementation is either generated automatically (see: @synthesize) or at runtime (see: @dynamic). |
| @protected | Scope | protected | Functionally equivalent. |
| @protocol | Interfaces | interface | An Objective-C protocol is roughly the same as a C# interface, and may be treated as such. The primary difference is that Objective-C has support for interfaces |
| @public | Scope | public | Functionally equivalent. |
| @required | Interfaces | None | Indicates that the specified methods in an Objective-C protocol (analogous to a C# interface) must be implemented. There is no equivalent in C#. |
