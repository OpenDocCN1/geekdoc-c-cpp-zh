— functions, which have parameters of given types and return void or references or objects of a given type, 8.3.5;

The parameters, in C++, need to be part of a function's type because they may be needed for overload resolution. This difference is not significant to developers using C because it does not support overloaded functions.

# Other Languages

Functions, as types, are not common in other algorithmic languages. Although nearly every language supports a construct similar to C functions, and may even call them function (or procedure) types, it is not always possible to declare objects to refer to these types (like C supports pointers to functions). Some languages do allow references to function types to be passed as arguments in function calls (this usage invariably requires some form of prototype definition). Then the called function is able to call the function referred to by the corresponding parameter. In functional languages, function types are an integral part of the design of the language type system. A Java method could be viewed as a function type.

A function type is characterized by its return type and the number and types of its parameters.

# Commentary

The inline function specifier is not part of the type.

# C++

C++ defines and uses the concept of function signature (1.3.10), which represents information amount the number and type of a function's parameters (not its return type). The two occurrences of the word characteristics in C++ Standard are not related to functions.

# Usage

Usage information on function return types is given elsewhere (see Table 1005.1) as is information on parameters (see Table 1831.1).

A function type is said to be derived from its return type, and if its return type is T, the function type is sometimes called “function returning T”.

# Commentary

The term function returning T is a commonly used term. The term function taking parameters is heard, but not as often.

# C++

The term function returning T appears in the C++ Standard in several places; however, it is never formally defined.

# Other Languages

Different languages use a variety of terms to describe this kind of construct.

The construction of a function type from a return type is called “function type derivation”.

# Commentary

This terminology may appear in the standard, but it is very rarely heard in discussions.

# C++

There is no such definition in the C++ Standard.

35) CHAR_MIN, defined in <limits.h>, will have one of the values 0 or SCHAR_MIN, and this can be used to distinguish the two options.