functions, depending on the actual class of the object z. Some people use the word polymorphism to describe this phenomenon.

+   In C++ a template can be used to define a kind of parametric polymorphism that applies to an entire class definition. This is true of Java too, where parametric polymorphism is most often used not with individual functions, but with entire class definitions. In Ada the same kind of thing can be done for an entire package definition. The result is sometimes called a polymorphic class or polymorphic package.

+   A language that provides a rich collection of these features is sometimes called a polymorphic language.

On top of all that, of course, the word polymorphic is used to mean completely different things in geology, biology, and a host of other sciences.

In spite of all this confusion, here is an attempt at a few simple definitions. The four major examples of polymorphism were all ways to make functions work on different types of parameters. At least those four uses of the word can be covered with this definition:

A function or operator is polymorphic if it has at least two possible types.

The four examples can also be divided into two major categories: ad hoc polymorphism and universal polymorphism. Something is polymorphic if it can have more than one possible type. How many different types?

+   A function or operator exhibits ad hoc polymorphism if it has at least two but only finitely many possible types.

+   A function or operator exhibits universal polymorphism if it has infinitely many possible types.

Of course, in any particular terminating run of a program, each function is called only finitely many times, so it needs only finitely many different types. The thing about universal polymorphism is that there is no limit to the number of possible types for the function.

Overloading is an example of ad hoc polymorphism. In overloading, each different overload for a function requires a different definition, so there can be only finitely many of them in a program. The function definition (or rather, the set of function definitions for that function name) enumerates all the possible types.

Parameter coercion, too, almost certainly qualifies as ad hoc polymorphism. As long as there are only finitely many different types that could be coerced to a given parameter type, the number of different possible types for the function is also finite.