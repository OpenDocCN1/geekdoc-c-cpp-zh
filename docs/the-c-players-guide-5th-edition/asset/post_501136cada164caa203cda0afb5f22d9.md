
## **Memory Address**
A number that represents a specific location in memory. (Level 5.)

## **Memory Allocation**
Reserving a location in memory to hold specific data for a newly created object or value. (Level 14.)

## **Memory Leak**
Occurs when a program fails to clean up memory it is no longer using. Memory leaks often lead to consuming more and more memory until none is left. C# uses a managed memory scheme, which largely avoids this problem. (Level 14.)

## **Memory Safety**
The ability of .NET's managed memory system to ensure that all accesses to memory contain legitimate living objects and data. (Level 50.)

## **Method**
A section of code that accomplishes a single job or task in the broader system. Methods have a name, a list of parameters for supplying data to the method, and a return value to track its result. (Level 13.)

## **Method Body**
See method implementation.

## **Method Call**
The act of pausing execution in one method, jumping over to a second method, and running it to completion before returning to the original method to resume execution. Method calls are tracked on the stack. (Level 13.)

## **Method Call Syntax**
A way of performing LINQ queries using method calls instead of the LINQ keywords. Contrast with query syntax. (Level 42.)

## **Method Group**
The collection of all methods within a type that share the same name. All overloads of a method. (Level 13.)

## **Method Implementation**
The code that defines what a method should do when it is called. (Level 13.)

## **Method Invocation**
See method call.

## **Method Overload**
Defining two or more methods with the same name but differing in number or types of parameters. Overloads should perform the same conceptual task, just with different arguments. (Level 13.)

## **Method Signature**
A method's name and the number and types of its parameters. This does not include its return type, nor does it include parameter names. This is primarily how methods can distinguish same-named methods that take different types but cannot share the same method signature. (Level 13.)

## **Mono**
An open source .NET implementation, but that runs on non-Windows platforms. Largely supervised by .NET Core and .NET. (Level 50.)

## **Multi-Dimensional Array**
An array that contains items in a 2D grid (or three or more dimensions) instead of just a single row. (Level 12.)

## **Multi-Threading**
Using more than one thread of execution to run code simultaneously. (Level 43.)

## **Mutex**
See mutual exclusion.

## **Mutual Exclusion**
Structuring code so that only one thread can access it at a time. The mechanism that forces this is often called a mutex. (Level 43.)

## **Name Collision**
Occurs when two types share a name and need to be disambiguated with fully qualified names or an alias. (Level 33.)

## **Name Hiding**
When a local variable or parameter shares the same name as a field, making the field not directly accessible. The field may still be accessed using the this keyword. (Level 18.)

## **Named Argument**
Listing parameter names associated with an argument. This allows arguments to be supplied out of order. (Level 34.)

## **Namespace**
A grouping of types under a shared name. (Level 33.)

## **NaN**
A special value used by floating-point types to indicate a computation resulted in an undefined or unrepresentable value. It stands for "Not a Number." (Level 7.)

## **Narrowing Conversion**
A conversion from one type to another that loses data in the process. Casting from a `long` to an `int` is a narrowing conversion. See also `widening conversion`. (Level 7.)

## **Native Code**
*See Unmanaged Code.*

## **Nesting**
Placing a code element inside another of the same type, such as nested parentheses, nested loops, nested `if` statements, and nested classes. (Level 9.)

## **Noun and Verb Extraction**
Marking the nouns and verbs in a set of requirements, used as a way to begin the software design process. (Level 23.)

## **NuGet Package Manager**
A tool for making it easy to find and use code created by other programmers (bundled into packages) in your program. (Level 48.)

## **Null Reference**
A special reference that refers to no object at all. (Level 22.)

## **Nullable Value Type**
A mechanism for allowing value types to express a lack of a value (`null`). Done by placing a `?` after a value type variable: `int? a = null;` (Level 32.)

## **Object**
An element in an object-oriented system, usually a single, focused responsibility or set of related responsibilities. In `C#`, all objects belong to a specific class, and all objects of the same class share the same structure and definition. (Level 18.)

## **Object-Initializer Syntax**
The ability to set values for an object's properties immediately after a constructor runs. (Level 20.)

## **Object-Oriented Design**
Deciding how to split a large program into multiple objects and how to have them coordinate with each other. (Level 23.) See also `object-oriented programming`.

## **Object-Oriented Programming**
An approach to programming where the functionality is split across multiple components called objects, each responsible for a slice of the overall problem and collaborating with other objects to complete the job. `C#` is an object-oriented programming language. (Level 15.)

## **Operation**
An expression that combines other elements into one, using symbols instead of names to indicate the operation, `+`, `-`, `*` and `/` are all operators. (Level 7.)

## **Operator**
A symbol that denotes a specific operation, such as the `+`, `==`, or `!` operators. (Level 7.)

## **Operator Associativity**
The rules that determine the order that operations of the same precedence are evaluated in. This is either left-to-right or right-to-left. For example, in the expression `5 - 3 - 1`, `5 - 3` is evaluated first because subtraction's associativity is left-to-right. (Level 7.)

## **Operator Overloading**
Defining what an operator should do for some specific type. (Level 41.)

## **Operator Precedence**
The rules that determine which operations should happen first. For example, multiplication has higher precedence than addition and should be done first. (Level 7.)

## **Optional Parameter**
A method parameter with a default value. Allows the method to be called without supplying a value for that parameter. (Level 34.)

## **Order of Operations**
The rules determining the order that operations are applied in when an expression contains more than one, determined first by operator precedence and second by operator associativity. (Level 7.)

## **Out-of-Order Execution**
The compiler or hardware's ability to reorder instructions for performance reasons as long as the code still behaves as though the statements happen in the order they are written in. (Level 47.)

## **Overflow**
When the result of an operation exceeds what the data type can represent. (Level 7.)

## **Overload**
For overloading methods, see *method overload*. For overloading operators, see *operator overloading*.

## **Overload Resolution**
The rules the compiler uses when determining which of many candidate methods is intended by C# code. (Level 13.)

## **Override**
When a derived class supplies an alternative implementation for a method defined in the base class. (Level 26.)

## **P/Invoke**
See *Platform Invocation Services*.

## **Package**
A bundle of compiled code (usually a *.dll*) and metadata that can be referenced and managed with the NuGet Package Manager. (Level 48.)

## **Parameter**
A type of variable with method scope like a local variable, but whose initial value is supplied by the calling method. (Level 13.)

## **Parent Class**
See *base class*.

## **Parentheses**
The symbols ( and ), used for forcing an operation to happen outside of its standard order, the conversion operator, and method calls. (Levels 7 and 13.)

## **Parse**
Taking text and breaking it up into small pieces that have individual meaning. Parsing is often done when reading content from a file or interpreting user input. (Level 8.)

## **Partial Class**
A class that is defined across multiple sections, usually across multiple files. (Level 47.)

## **Passing by Reference**
Said of a method parameter, when parameters do not represent a new memory location but act as aliases for an existing memory location elsewhere. Typically done in C# with the *ref* or *out* keywords. Contrast with *passing by value*. (Level 34.)

## **Passing by Value**
Said of a method parameter, when parameters represent new memory locations. The data supplied to the method is copied into the parameter's memory location. Most things in C# is passed by value, including both value types and reference types, though with reference types, a copy of the reference is made rather than a copy of the entire object. Contrast with *passing by reference*. (Level 34.)

## **Pattern Matching**
A code element that allows for placing data into one of several categories based on the object's structure and properties. Used in switches and with the **is** keyword. (Level 40.)

## **Pinning**
See *fixed statement*.

## **Platform Invocation Services**
A mechanism that lets your C# code directly invoke unmanaged code that lives in another DLL referenced by your project. (Level 46.)

## **Pointer**
A variable type that contains a raw memory address. Philosophically similar to a reference, but sidesteps the managed memory system. Used only in unsafe code and intended for working with native code. (Level 46.)

## **Polymorphism**
The ability for a base class to define a method that derived classes can then override. As the program is running, it will invoke the correct version of the method as determined by the type of the object, not the type of the variable, allowing for different behavior depending on the class of the object involved. (Level 26.)

## **Public**
See *accessibility level*.

## **Precedence**
See *operator precedence*.

## **Preprocessor Directive**
Special instructions for the compiler embedded in source code. (Level 47.)

## **Primitive Type**
See *built-in type*.

## **Print Debugging**
Using `Console.WriteLine` and similar calls to diagnose what your program is doing. Contrasted with using a debugger. (Bonus Level C.)

## **Private**
See *accessibility level*.
