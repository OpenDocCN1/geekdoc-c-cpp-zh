
### **Floating-Point Type**

One of several built-in types that are used for storing real-valued numbers, such as fractional or decimal numbers. (Chapter 6.)

### **Framework Class Library**

A massive collection of reusable code that is a part of the .NET Framework. This includes all of the Base Class Library, plus additional code, including all of the app models in the .NET Framework stack. (Chapter 44.)

### **Fully Qualified Name**

The full name of a type, including the namespace that it belongs in. (Chapter 27.)

### **Function**

A chunk of reusable code that does some specific task. A function is identified by a name, and indicates the inputs provided to the function (parameters) and the values it produces as a result (return values). Nearly all functions in C# are methods (owned by a class) with the exception of local functions. The terms “function” and “method” are frequently used interchangeably in C# programming. (Chapter 15.)

### **Garbage Collection**

The process of removing objects on the heap that are no longer accessible. Garbage collection in C# is automated. It makes it so that you do not need to worry as much about memory leaks, and you do not need to manually deallocate memory for your program, in most cases. See also managed memory. (Chapter 16.)

### **Generic Variance**

A mechanism for specifying hierarchy-like relationships among generic types. While one class is derived from another, Generic<Derived> has no association to Generic<Base>. Generic variance allows you to set up rules for how the generic class can be used in hierarchy-like relationships, but is dependent on how the generic type parameter is used inside of the generic class. If a type is only used as an output from a generic type, it can be more covariant, which makes Generic<Derived> substitutable for Generic<Base>. If a type parameter is only used as input to the generic type, then it can be made contravariant, which makes Generic<Base> substitutable for Generic<Derived>. If the generic type is used as both input and output, it must remain invariant, and Generic<Base> and Generic<Derived> will have no substitution relationship. (Chapter 43.)

### **Generics**

A mechanism that allows you to create classes that are type safe, without having to commit to specific types at compile time. Rather than creating something that can work with only a specific type (and then creating a very similar version for other types), and instead of using a very generalized type (like object) and casting to and from that to the wanted type, generics can be used to specify that at run-time, a certain specific type will be used, but it is currently unknown, and may be different in different instances. (Chapters 25 and 26.)

### **Global Namespace**

The root level namespace. If your code is not placed in a namespace block, then it will live in the global namespace. In some instances where name conflicts occur, you can reference a name by starting at the global namespace by starting with global:: followed by the fully qualified name of a namespace or type. (Chapter 43.)

### **Heap**

One of two main parts of a program’s memory. The heap is unstructured, and any part of the program can access the information on the heap as needed. Because the heap is unstructured, memory allocation and deallocation must be handled carefully. The CLR manages the heap (see managed memory) using garbage collection. See also struct and reference type. (Chapter 16.)

### **Hexadecimal**

A base-16 numbering scheme, popular in computing because of its ability to represent the contents of a byte using two characters, which uses 16 total digits, instead of the 10 that is used in a normal decimal system. These characters are 0 through 9, then A through F. (Chapter 6.)

### **Hexadecimal Literal**

A literal that specifies an integer in hexadecimal, and is preceded by the marker “0x”: 0ac915d6c. (Chapter 6.)

### **IDE**

See Integrated Development Environment.

### **IL**

See Common Intermediate Language.

### **Implicit**

A term frequently used to mean something happens without needing to be specifically stated. The opposite of “explicit.” (Chapter 9.)

### **Incrementing**

Adding 1 to a variable. See also Decrementing. (Chapter 9.)

### **Indexer**

An indexer is a part of a type that defines what the indexing operator should do for the type. Indexers can use any number of parameters, and can use any type—they're not just limited to integers. (Chapter 35.)

### **Inference**

See Type Inference.

### **Inheritance**

The ability of one class to include all of the members that another class has, and add on additional members. Inheritance is designed to mimic an is-a relationship, or an is-a-special-type-of relationship—in other words, things where one type is a special type of another. For example, an octagon is a special type of polygon, and so an Octagon class may inherit from, or be derived from, a Polygon class. C# does not allow for inheritance from more than one base class (multiple inheritance) but a similar effect can be accomplished by implementing multiple interfaces. Inheritance can be many levels deep. Every type in C# is ultimately derived from the object type. Note that structs do not support inheritance. (Chapter 22.)

### **Instance**

See object.

### **Interface**

A listing of specific members that a type that implements the interface must have. It defines a specific contract that a type needs to present to the outside world. A type may implement multiple interfaces. All members defined in any interface that a type implements must be defined in the type. (Chapter 24.)

### **Integer Division**

A special kind of Division, used when working with only integral types, in which any remainder or fractional part of the result is dropped. Using integer division, 7 / 2 is 3. (Chapter 9.)

### **Integral Type**

One of several built-in types that are used for storing integers. (Chapter 6.)

### **Integrated Development Environment**

A program that is built for the purpose of making it easy to create programs. It typically includes a source code editor and a compiler, along with many other features to assist with things like project management, testing, and debugging. (Chapters 1 and 45.)

### **IntelliSense**

A feature of Visual Studio that performs auto-completion of various tasks such as name completion, but also provides a convenient way to view the XML documentation comments of types and their members. IntelliSense is brought up automatically when the dot operator (member access operator) is used, but it can also be brought up any time by using Ctrl + Space. (Chapter 45.)

### **Internal**

See accessibility level.

### **Invariance**

See Generic Variance.

### **Immutability**

A feature of a type (or sometimes, just a member of a type) that prevents it from being modified once it has been created. In order to make changes to an instance, a new instance must be created with the desired changes. Immutability provides certain benefits, including simplicity, automatic thread safety, usable as keys in a dictionary or hash table, and you do not need to make defensive copies when returning them from a method or property. Value types should be made immutable in most cases. Classes should be immutable when possible. (Chapter 21.)

### **Implicitly Typed Local Variable**

Using type inference, a local variable's type does not need to be specified in some cases. Instead, the var keyword is used to indicate that type inference should be used. Only local variables can be implicitly typed. It is important to remember that implicitly typed local variables actually do have a specific type (they're not loosely typed) but that type is determined by the compiler instead of the programmer. (Chapter 6.)

### **Instance Variable**

A non-static variable that is declared as a member of a type. As such, it is available throughout the type, and depending on its accessibility level, it may be accessible from outside the type as well. Contrasted with a static class variable, where all instances of the type share the same variable, each instance of the type will have its own variable that functions independently of the variable with the same name in other instances. It is good practice to make sure instance variables are not accessible from outside of the type to adhere to the principle of encapsulation. (Chapters 17 and 18.)

### **Iterator**

A mechanism for visiting or looking at each item in a collection of data. A foreach loop can "iterate" over (or loop over) items in any type that provides an Iterator. (Chapter 43.)

### **Jagged Array**

An array of arrays, where each array within the main array can be a different length. (Chapter 13.)
