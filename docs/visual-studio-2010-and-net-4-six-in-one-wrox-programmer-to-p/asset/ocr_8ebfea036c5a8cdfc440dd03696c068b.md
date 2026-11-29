language compiler, together with the CLI, which is also standardized. Following is a brief list of well-known C# and CLI implementations:

+   > Mono project — This is considered by some to be the best non-Microsoft implementation of an Open Source C# compiler, as well as a complete implementation of the CLI with the required framework libraries as they appear in the ECMA specification. Mono was led by Ximian for a long time; as of this writing, it is now led by Novell.

+   > DotGNU — A part of the GNU Project by Free Software Foundation, this also provides an Open Source C# compiler and CLI with framework libraries as required by the ECMA specification. However, this implementation is not yet complete.

+   > Shared Source Common Language Infrastructure — This Microsoft project is licensed for education and research only (formerly known as Rotor). This is a shared source implementation of a C# compiler and a subset of required framework libraries, according to the ECMA CLI specification.

# C# 1.0

This section provides a brief overview features included with this version of the programming language. Rather than teaching you C#, this discussion assumes that you have experience with this language — or at least with any other .NET language.

From its first version, C# has been the programming language that most directly reflects the underlying CLI by design, and this trait has not changed over time. Most of the intrinsic types in C# correspond to value types implemented by the CLI framework.

# Type System

C# has a unified type system that is the Common Type System in the .NET Framework. Each type has a root ancestor, namely System.Object. This type system separates data types into two categories:

+   > Value types — These are plain aggregations of data, and their instances do not have either referential identity or referential comparison semantics at all. Operations on value types are carried out with the actual data within the instances.

+   > Reference types — These have the notion of referential identity. Each instance of a reference type is inherently distinct from every other instance, even if the data within both instances is the same.

Both type categories can be extended by user-defined types. The value behind a value type instance can be converted into a value of a corresponding reference type by the _boxing operation_ that is implicit in the C# language. The previously boxed value of a reference type can be converted into an instance of a value type with the unboxing operation. However, this requires an explicit type cast. The type system allows full type reflection and discovery.

There are no global variables or global functions in C#. All methods and data members must be declared within types. The following “Hello, World” example mirrors this fact: