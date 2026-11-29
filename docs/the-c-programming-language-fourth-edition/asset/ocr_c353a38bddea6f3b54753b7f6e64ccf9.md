Use abstract classes as interfaces to class hierarchies; avoid “brittle base classes,” that is, base classes with data members.

+   [10] Use scoped resource management (“Resource Acquisition Is Initialization”; RAII) whenever er possible.

+   [11] Use a constructor to establish a class invariant (and throw an exception if it can’t).

+   [12] If a cleanup action is needed when an object is deleted (e.g., goes out of scope), use a destructor for that. Don’t imitate finally (doing so is more ad hoc and in the longer run far more work than relying on destructors).

+   [13] Avoid

“naked” new and delete; instead, use containers (e.g., vector, string, and map) and handle classes (e.g., lock and unique_ptr).

+   [14] Use freestanding functions (nonmember functions) to minimize coupling (e.g., see the standard algorithms), and use namespaces (§2.4.2, Chapter 14) to limit the scope of freestanding functions.

+   [15] Don’t use exception specifications (except noexcept; §13.5.1.1).

+   [16] A C++ nested class does not have access to an object of the enclosing class.

+   [17] C++ offers only the most minimal run-time reflection: dynamic_cast and typeid (Chapter 22). Rely more on compile-time facilities (e.g., compiple-time polymorphism; Chapter 27, ptg10564057 Chapter 28).

Most of this advice applies equally to C# programmers.

# 1.4 History

I inv ented C++, wrote its early definitions, and produced its first implementation. I chose and formulated the design criteria for C++,