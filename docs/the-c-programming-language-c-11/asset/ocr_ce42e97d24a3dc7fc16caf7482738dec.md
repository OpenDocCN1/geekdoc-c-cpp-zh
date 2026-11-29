# Classes

> *Those types are not "abstract";*
> *they are as real as* *int* *and* *float*.
> *— Doug McIlroy*

+   * Introduction
+   * Class Basics
+   	* Member Functions; Default Copying; Access Control; **class** and **struct**; Constructors; **explicit**
+   		Constructors; In-Class Initializers; In-Class Function Definitions; Mutability; Self-Refer-
+   		ence; Member Access; **static** Members; Member Types
+   * Concrete Classes
+   	* Member Functions; Helper Functions; Overloaded Operators; The Significance of Concrete
+   		Classes
+   * Advice

# 16.1 Introduction

C++ classes are a tool for creating new types that can be used as conveniently as the built-in types.
In addition, derived classes (§3.2.4, Chapter 20) and templates (§3.4, Chapter 23) allow the pro-
grammer to express (hierarchical and parametric) relationships among classes and to take advantage
of such relationships.

A type is a concrete representation of a concept (an idea, a notion, etc.). For example, the C++
built-in type *float* with its operations +, -, *, etc., provides a concrete approximation of the mathe-
matical concept of a real number. A class is a user-defined type. We design a new type to provide
a definition of a concept that has no direct counterpart among the built-in types. For example, we
might provide a type TrunkLine in a program dealing with telephony, a type Explosion for a video
game, or a type List<Paragraph> for a text-processing program. A program that provides types that
closely match the concepts of the application tends to be easier to understand, easier to reason
about, and easier to modify than a program that does not. A well-chosen set of user-defined types