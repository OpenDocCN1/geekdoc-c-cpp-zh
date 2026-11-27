# Resolving Cyclic Dependencies – Design for Testability

Yurii Boreisha, Oksana Myronovych

Department of Computer Science, Minnesota State University Moorhead, Moorhead, MN, USA

Department of Computer Science, North Dakota State University, Fargo, ND, USA

**Abstract -** This paper is dedicated to the issues of resolving cyclic/circular dependencies in contemporary software systems. Interface-based and event-based approaches are the best practices to deal with dependency problems and provide for creating software that is easier to test. The main design patterns to support these practices are the dependency injection and observer/listener. It is demonstrated how the C# mechanism based on events and delegates can be used to implement the observer/listener design pattern to resolve cyclic/circular dependencies.

**Keywords:** Dependencies and layering, design for testability, acyclic dependencies principle.

# 1 Introduction

To produce high-quality software, developers must strive to ensure that their code is maintainable and testable. The code also should be adaptive to change. Agile development, the leading trend in system development, helps keep system development projects responsive to change [6, 10].

Agile developers follow these steps to create contemporary high quality software [3, 4, 8]:

+   - Detect problems by following agile practices.
+   - Diagnose problems by applying design principles.
+   - Solve problems by applying appropriate design patterns.

SOLID is the acronym for a set of principles, patterns and practices that, when implemented together, make code adaptive to change. The SOLID practices were introduced by Bob Martin almost 15 years ago:

**S –** Single responsibility principle: “a class should have only one reason to change”.

**O –** Open/closed principle: “software entities (classes, modules, functions, etc.) should be open for extension, but close for modification”.

**L –** Liskov substitution principle: “subtypes must be substitutable for their base types”.

**I –** Interface segregation principle: “clients should not be forced to depend upon methods that they don’t use; interfaces belong to clients, not to hierarchies”.

**D –** Dependency inversion principle: “higher-level modules should not depend on low-level modules; both should depend on abstractions. Abstractions should not depend upon details; details should depend upon abstractions”.

Even taken in isolation, each of these principles are very useful. When used in collaboration, they give the code a structure that lends itself to change. SOLID patterns and practices are merely tools for you to use. Deciding when and where to apply any pattern or practice is a part of the art of software development.

In the context of software engineering, a broadly accepted definition for testability is “the ease of performing testing”. Testing is the process of checking software to ensure that it behaves as expected, contains no errors, and satisfies its requirements. The ability to test software, and in particular to test software automatically, is an aspect of extraordinary importance because automated tests give us a mechanical way to figure out quickly and reliably whether certain features that worked at some point still work after we make some required changes. In addition, tests make it possible for us to calculate metrics and take the pulse of a project, as well. Testing is an important part of the change [1, 2, 9].

Testable software is inherently better from a design perspective. Design for testability (DfT) was adapted to software engineering and applied to test units of code through tailor-made programs. DfT defines three attributes that any unit of software must have to be easily testable: control, visibility, and simplicity. When you apply control, visibility, and simplicity to the software development process, you