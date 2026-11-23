
## Design General-Purpose Interfaces

The interfaces should be general purpose enough that they can be adapted to a variety of tasks. If you encode specifics of one application in a supposedly general interface, it will be unusable for any other purpose. Here are some guidelines to keep in mind.

## Provide Multiple Ways to Perform the Same Functionality

In order to satisfy all your “customers,” it is sometimes helpful to provide multiple ways to perform the same functionality. Use this technique judiciously, however, because over-application can easily lead to cluttered interfaces.

Consider cars again. Most new cars these days provide remote keyless entry systems, with which you can unlock your car by pressing a button on a key fob. However, these cars always provide a standard key that you can use to physically unlock the car, for example, when the battery in the key fob is drained. Although these two methods are redundant, most customers appreciate having both options.

Sometimes there are similar situations in program interface design. For example, `std::vector` provides two methods to get access to a single element at a specific index. You can use either the `at()` method, which performs bounds checking, or `operator[]`, which does not. If you know your indices are valid, you can use `operator[]` and forgo the overhead that `at()` incurs due to bounds checking.

Note that this strategy should be considered an exception to the “uncluttered” rule in interface design. There are a few situations where the exception is appropriate, but you should most often follow the “uncluttered” rule.

## Provide Customizability

In order to increase the flexibility of your interfaces, provide customizability. Customizability can be as simple as allowing a client to turn error logging on or off. The basic premise of customizability is that it allows you to provide the same basic functionality to every client, but gives clients the ability to tweak it slightly.

You can allow greater customizability through function pointers and template parameters. For example, you could allow clients to set their own error-handling routines.

The Standard Library takes this customizability strategy to the extreme and actually allows clients to specify their own memory allocators for containers. If you want to use this feature, you must write a memory allocator object that follows the Standard Library guidelines and adheres to the required interfaces. Each container in the Standard Library takes an allocator as one of its template parameters. Chapter 21 provides more details.

## Reconciling Generality and Ease of Use

The two goals of ease of use and generality sometimes appear to conflict. Often, introducing generality increases the complexity of the interfaces. For example, suppose that you need a graph structure in a map program to store cities. In the interest of generality, you might use templates to write a generic map structure for any type, not just cities. That way, if you need to write a network simulator in your next program, you can employ the same graph structure to store routers in the network.

Unfortunately, by using templates, you make the interface a little clumsier and harder to use, especially if the potential client is not familiar with templates.

However, generality and ease of use are not mutually exclusive. Although in some cases increased generality may decrease ease of use, it is possible to design interfaces that are both general purpose and straightforward to use. Here are two guidelines you can follow.

## Supply Multiple Interfaces

In order to reduce complexity in your interfaces while still providing enough functionality, you can provide multiple separate interfaces. This is called the Interface Segregation Principle (ISP). For example, you could write a generic networking library with two separate facets: one presents the networking interfaces useful for games, and the other presents the networking interfaces useful for the HyperText Transport Protocol (HTTP) for web browsing.

## Make Common Functionality Easy to Use

When you provide a general-purpose interface, some functionality will be used more often than other functionality. You should make the commonly used functionality easy to use, while still providing the option for the more advanced functionality. Returning to the map program, you might want to provide an option for clients of the map to specify names of cities in different languages. English is so predominant that you could make that the default but provide an extra option to change languages. That way, most clients will not need to worry about setting the language, but those who want to will be able to do so.

## The SOLID Principles

The basic principles of object-oriented design are often abbreviated with the easy-to-remember acronym: SOLID. The following table summarizes the five SOLID principles. Most of the principles are discussed earlier in this chapter, if not, a reference is given to the chapter where they are discussed.

| S | Single Responsibility Principle (SRP) | A single component should have a single, well-defined responsibility and should not combine unrelated functionality. |
|---|---|---|
| O | Open/Closed Principle (OCP) | A class should be open to extension (by deriving from it), but closed for modification. |
| L | Liskov Substitution Principle (LSP) | You should be able to replace an instance of an object with an instance of a subtype of that object. Chapter 5 explains this principle in the section “The Fine Line between Has-A and Is-A” with an example to decide whether the relationship between `HashTable` and `MultiHash` is a has-a or an is-a relationship. |
| I | Interface Segregation Principle (ISP) | Keep interfaces clean and simple. It is better to have many smaller, well-defined single-responsibility interfaces than to have broad, general-purpose interfaces. |
| D | Dependency Inversion Principle (DIP) | Use interfaces to invert dependency relationships. Chapter 4 briefly mentions an example of an ErrorLogger service. You should define an ErrorLogger interface, and use dependency injection to inject this interface into each component that wants to use the ErrorLogger service. Dependency injection is one way to support the dependency inversion principle. |

## SUMMARY

By reading this chapter, you learned *why* you should design reusable code and *how* you should do it. You read about the philosophy of reuse, summarized as “write once, use often,” and learned that reusable code should be both general purpose and easy to use. You also discovered that designing reusable code requires you to use abstraction, to structure your code appropriately, and to design good interfaces.

This chapter presented specific tips for structuring your code: to avoid combining unrelated or logically separate concepts, to use templates for generic data structures and algorithms, to provide appropriate checks and safeguards, and to design for extensibility.

This chapter also presented six strategies for designing interfaces: to follow familiar ways of doing things, to not omit required functionality, to present uncluttered interfaces, to provide documentation and comments, to provide multiple ways to perform the same functionality, and to provide customizability. It concluded with two tips for reconciling the often-conflicting demands of generality and ease of use: to supply multiple interfaces and to make common functionality easy to use.

The chapter concluded with SOLID, an easy-to-remember acronym that describes the most important design principles discussed in this and other chapters.

This is the last chapter of the second part of the book, which focuses on discussing design themes on a higher level. The next part delves into the implementation phase of the software engineering process, with details of C++ coding.

## PART III

## C++ Coding the Professional Way

- CHAPTER 7: Memory Management
- CHAPTER 8: Gaining Proficiency with Classes and Objects
- CHAPTER 9: Mastering Classes and Objects
- CHAPTER 10: Discovering Inheritance Techniques
- CHAPTER 11: C++ Quirks, Oddities, and Incidentals
- CHAPTER 12: Writing Generic Code with Templates
- CHAPTER 13: Demystifying C++ I/O
- CHAPTER 14: Handling Errors
- CHAPTER 15: Overloading C++ Operators
- CHAPTER 16: Overview of the C++ Standard Library
- CHAPTER 17: Understanding Containers and Iterators
- CHAPTER 18: Mastering Standard Library Algorithms
- CHAPTER 19: String Localization and Regular Expressions
- CHAPTER 20: Additional Library Utilities
