# CHAPTER 4 STRUCTURAL PATTERNS

This chapter examines structural patterns including Adapter, Bridge, Composite, Decorator, Facade, Flyweight, and Proxy. These patterns help organize system structures by enhancing flexibility and ensuring efficient composition of classes and objects. With detailed explanations and practical applications, readers gain insights into improving code modularity and maintainability, enabling the development of robust systems through optimized structural design solutions in C++.

# 4.1 Overview of Structural Patterns

Structural patterns address the critical challenge of designing systems that are both flexible and efficient by emphasizing the composition of classes and objects over inheritance hierarchies. Advanced practitioners know that the intricate relationships between objects, multiple levels of abstraction, and the need for runtime flexibility demand solutions that extend beyond basic class hierarchies. At their core, structural patterns focus on how components are combined and interact, providing proven methodologies for managing complexity in large-scale software systems.

In modern C++ programming, the emphasis on value semantics, resource management via RAII, and template metaprogramming forces a re-evaluation of classical structural approaches. The intent is to minimize coupling, maximize encapsulation, and enable polymorphic behavior without excessive overhead. Typically, these patterns enable the separation of concerns by delegating responsibilities to smaller, interchangeable components. This separation enhances both the maintainability and testability of the system. For example, when using the Adapter pattern, one can convert an interface in such a manner that existing client code does not require any modifications. This decoupling is achieved through the introduction of an intermediary adapter—a technique often enhanced by leveraging C++ lambda functions and modern constructs like std::function to defer binding decisions until runtime.

The utility of structural patterns is not confined solely to object composition; they encapsulate architectural decisions regarding object creation and lifetime management. Although the GoF catalog categorizes these patterns under structural patterns, modern approaches often extend these patterns with smart pointers (std::unique_ptr, std::shared_ptr), move semantics, and deterministic destruction. This integration provides a robust framework that simplifies the management of resource lifetimes, especially when objects have non-trivial destruction semantics. Consider the following code listing that demonstrates a simplified Adapter implementation in C++ which employs smart pointers:

```
#include <memory>
#include <iostream>
```