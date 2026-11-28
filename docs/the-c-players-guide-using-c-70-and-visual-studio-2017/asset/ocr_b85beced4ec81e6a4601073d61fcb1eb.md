# 358 Glossary

# Digit Separator

An underscore character (`_`) placed between the digits of a numeric literal, used to organize the digits more cleanly, without changing the meaning of the number. E.g., `1_543_220`. (Chapter 6.)

# Divide and Conquer

The process of taking a large, complicated task and breaking it down into more manageable, smaller pieces. (Chapter 15.)

# Division by Zero

An attempt to use a value of 0 on the bottom of a division operation. From a math standpoint, it is meaningless and isn't allowed. In programming, it often results in your program crashing. (Chapter 9.)

# DLL

A specific type of assembly that contains no specific entry point but rather a collection of code that can be reused by other applications. See also *assembly* and *EXE*. (Chapter 46.)

# Dynamic Object

An object whose members (methods, properties, operators, etc.) are either changeable at run-time or whose members are not known until run-time. A dynamic object should be stored in a variable of type `dynamic`, so that dynamic type checking can be done. (Chapter 41.)

# Dynamic Type Checking

The act of checking that members such as methods, properties, operators, etc. that are invoked on an object exist at run-time, instead of earlier at compile time. This is necessary for dynamic objects, which can change their members at run-time or whose members are not known at run-time. This is contrasted with static type checking, which happens at compile time. Most C# objects are checked dynamically type checked, with the exception of variables of type `dynamic`. (Chapter 41.)

# E Notation

A way of expressing very large or very small numbers in a modified version of scientific notation (e.g., `1.3 x 10^31`) by substituting the multiplication and 10 base with the letter 'E' (e.g., "1.3e31"). In C#, `float`, `double`, and `decimal` can all be expressed with E notation. (Chapter 6.)

# Enum

See *Enumeration*.

# Error List

A window in Visual Studio that displays a list of compiler errors and warnings. Any hidden window can be opened up through the *View* menu, or the *View > Other Windows* menu. (Chapter 45.)

# EXE

A specific type of assembly that contains an entry point which can be started and run by the .NET Platform. See also *assembly* and *DLL*. (Chapter 220.)

# Enumeration

A specific listing of the possible values something can take. In C#, enumerations are used to represent a type of data where there is a known, specific, finite set of options to choose from. (Chapter 14.)

# Event

A delegate-based mechanism that allow one part of the code to notify others that something specific has occurred. Event handlers are methods which match a particular delegate and they can be attached or removed from the event, allowing it to start or stop receiving notifications from the event. (Chapter 33.)

# Exception

An object that encapsulates an error that occurred while executing code. The object is "thrown" or passed up the call stack to the calling method until it is either handled ("caught") or is thrown from the Main method, causing the program to crash. (Chapter 30.)

# Explicit

A term frequently used to mean something must be formally stated or written out. The opposite of "implicit." (Chapter 9.)

# Extension Method

A special type of static method that appears to be a part of a class but is actually defined outside of it. This allows you to create methods for types that are sealed or that you do not have access to the source code for. (Chapter 36.)

# FCL

See *Framework Class Library*.

# Field

See *instance variable*.

# Fixed Size Array

An array variable that is always the same size, and whose bytes are allocated as a part of the struct it belongs to, instead of elsewhere in the heap. Also called a "fixed size buffer." Used primary for interoperating with non-managed code. (Chapter 42.)

# Fixed Statement

A statement that causes a normal reference to be "pinned" in place, barring the garbage collector from moving it temporarily. This is only allowed in an unsafe context, and allowing it to access managed objects. (Chapter 42.)