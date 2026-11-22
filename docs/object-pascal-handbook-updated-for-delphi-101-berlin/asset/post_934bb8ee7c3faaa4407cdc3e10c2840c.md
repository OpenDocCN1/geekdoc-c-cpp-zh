
TTextLineBreakStyle is an enumeration indicating the line break style for text files on the given operating system. The DefaultTextLineBreakStyle global variable of this type holds the current information, used by many system libraries. Similarly the sLineBreak constant expresses the same information as a string value.

## Interfaces in the System Unit

There are several interface types (and a few classes implementing interfaces at the core level) that are part of the System unit it is worth looking into. Interfaces were covered in Chapter 11. Here are the most relevant interface-related types in the System unit:

- IInterface is the basic interface type all other interfaces inherit from and has the same fundamental role that TObject has for classes.
- IInvokable and IDispatch are interfaces supporting forms of dynamic invocation (partly tied to Windows COM implementation).
- Enumerator support and comparison operations are defined by the following interfaces: IEnumerator, IEnumerable, IEnumerator<T>, IEnumerable<T>, IComparable, IComparable<T>, and IEquatable<T>.

There are also a few core classes that offer a basic implementation of interfaces. You often inherit from these classes when implementing an interface, as also covered in Chapter 11:

- TInterfacedObject, a class that has a basic implementation of reference counting and interface ID checking.
- TAggregatedObject and TContainedObject, two classes that offer special implementation for aggregated object and the implements syntax.

## Selected System Routines

The number of intrinsic and standard procedures and functions in the System unit is quite large, but most of them are not commonly used. Here is a very limited selection of core functions and procedures every Object Pascal developer should know about:

- CheckForCyclesProc is used to verify the existence of cycle references among objects under ARC. It can be used only in ARC compilers.
- Move is the core memory copy operation in the system, just copying the given number of bytes from a memory location to another (very powerful, very fast, but a tad dangerous).
- The ParamCount and the ParamStr functions can be used for processing command line parameters of an application (and do actually work on GUI systems like Windows and Mac as well).
- Random and Randomize are two classic functions (likely coming from BASIC) providing you with random values (but truly random only if you remember to call Randomize).
- A significant number of core mathematical functions, totally omitted here.
- Many string processing and string conversion functions (between UTF-16 Unicode, UTF-8, ANSI, and other string formats), some of which are platform specific.

> **note** Some of these functions have an indirect definition. In other words, the function is actually a pointer to the real function, so that the original system behavior can be dynamically replaced in code at runtime. (If you know what you are doing, of course, as this can be a good way to trash the entire system.)

## Predefined RTTI Attributes

The last group of data types that I want to mention in this chapter relates to attributes, the extra RTTI information you can attach to any symbol of the language. This topic was covered in Chapter 16, but there I didn't mention the predefined attributes in the system.

Here are the attribute classes defined in the system unit:

- TCustomAttribute is the base class defined for all custom attributes. This is the base class you have to inherit attributes from (and it is the only way a class is identified by the compiler as being an attribute, as there is no special declaration syntax).
- WeakAttribute is used to indicate weak references under ARC (see Chapter 13).
- UnsafeAttribute is also used under ARC for special processing (also covered in Chapter 13).
- RefAttribute is apparently used for reference values.
- VolatileAttribute indicates volatile variables, which can be modified externally and should not be optimized by the compiler.
- StoredAttribute is an alternative way to express the stored flag of a property.
- HPPGenAttribute controls C++ interface file (HPP) generation.
- HFAAttribute is currently undocumented (but it relates to ARM 64-bit architecture).

There is more to the system unit, but that's for expert developers. I'd rather want to move to the last chapter, where I'm touching the classes unit and some of the RTL capabilities.

## 18: other core rtl classes

If the TObject class and the System unit can be considered to all effect as being a structural part of the language, something needed by the compiler itself for building any application, everything else in the runtime library can be considered as optional extensions to the core system.

The RTL has a very large collection of system functions, encompassing the most common standard operations and partially dating back to the Turbo Pascal days, pre-dating the Object Pascal language. Many units of the RTL are collections of functions and routines, including core units (sysutils), mathematical functions (math), string operations (stringutils) and date and time processing (DateUtils) and the like.

In this book I don't really want to delve into this more traditional part of the RTL, but rather focus on core classes, that are foundations of the visual component libraries used in Object Pascal (VCL and FireMonkey) and also of other subsystems. The TComponent class, for example, defines the concept of “component-based” architecture. It is also fundamental for memory management and other base features. The TPersistent class is key for streaming component representations.

There are many other classes we could look at, as the RTL is extremely large and encompasses the file system, the core threading support, the parallel programming library, string building, many different types of collections and containers classes, core geometrical structures (like points and rectangles), core mathematical structures (like vectors and matrices), and much, much more.

Given the focus of the book is really the Object Pascal language, and not a guide to the libraries, here I'm going to focus only on a few selected classes, chosen either for their key role or because they have been introduced over recent years and are largely ignored by developers.

### The Classes Unit

The unit at the foundation of the Object Pascal RTL class library (and also of the visual libraries) is appropriately called System.Classes. This unit contains a large collection of mostly assorted classes, without a specific focus. It is worth having a brief look at the important ones, and follow up with an in-depth analysis of the most important.

### The Classes in the Classes Unit

So here is the short list (of roughly half of the classes actually defined in the unit):

- `TList` is a core list of pointers which is often adapted to be an untyped list. In general it is recommended to use `TList<T>` instead, as covered in Chapter 14.
- `TInterfaceList` is a thread-safe list of interfaces implementing `IInterfaceList`, worth a second look (but not covered here).
- `TBits` is a very simple class for manipulating individual bits in a number or some other value. It is much higher level than doing bit manipulation with shifts and binary `or` and `and` operators.
- `TPersistent` is a fundamental class (the base class of `TComponent`), covered in detail in the next section.
- `TCollectionItem` and `TCollection` are classes used to define collection properties, that is properties with an array of values. These are important classes for component developers (and indirectly when using components), not as much for generic end users code.
- TStrings is an abstract list of strings, while TStringList is an actual implementation of the base TStrings class providing storage for the actual strings. Each item also has an object attached, and these are the standard way to use string lists for name/value string pairs. There are some further information about this class in the section “Using String Lists” at the end of this chapter.
- TStream is an abstract class representing any sequence of bytes with sequential access, which can encompass many different storage options (memory, files, strings, sockets, BLOB fields, and many others). The Classes unit defines many of the specific stream classes, including THandleStream, TFileStream, TCustomMemoryStream, TMemoryStream, TBytesStream, TStringStream, and TResourceStream. Other specific streams are declared in different RTL units. You can read an introduction to streams in the section “Introducing Streams” of this chapter.
- Classes for low-level component streaming, like TFiler, TReader, TWriter, and TParser, mostly used by component authors... and not even that often by them.
- TThread class, which defines support for platform-independent, multi-threaded applications. There is also a class for asynchronous operations, called TBaseAsyncResult.
- Classes for the implementation of the observer pattern (used for example in visual live bindings), including TObservers, TLinkObservers, and TObserverMapping.
- Classes for specific custom attributes like DefaultAttribute, NoDefaultAttribute, StoredAttribute, and TObservableMemberAttribute.
- The fundamental TComponent class, the base class of all visual and non visual components in both VCL and FireMonkey, covered in detail later in this chapter.
- Classes for actions and action lists support (actions are abstraction of “commands” issues by UI elements or internally), including TBasicAction and TBasicActionLink.
- The class representing a non visual component container, TDataModule.
- Higher level interfaces for file and stream operations, including TTextReader and TTextWriter, TBinaryReader and TBinaryWriter, TStringReader and TStringWriter, TStreamReader and TStreamWriter. These classes are also covered in this chapter.
