# 20.5.5.10 Protection within classes [protection.within.classes]

It is unspecified whether any function signature or class described in Clauses 21 through 33 and Annex D is a friend of another class in the C++ standard library.

# 20.5.5.11 Derived classes [derivation]

An implementation may derive any class in the C++ standard library from a class with a name reserved to the implementation.

Certain classes defined in the C++ standard library are required to be derived from other classes in the C++ standard library. An implementation may derive such a class directly from the required base or indirectly through a hierarchy of base classes with names reserved to the implementation.

In any case:

+   - (3.1) — Every base class described as virtual shall be virtual;
+   - (3.2) — Every base class not specified as virtual shall not be virtual;
+   - (3.3) — Unless explicitly stated otherwise, types with distinct names shall be distinct types.182)

All types specified in the C++ standard library shall be non-final types unless otherwise specified.

# 20.5.5.12 Restrictions on exception handling [res.on.exception.handling]

Any of the functions defined in the C++ standard library can report a failure by throwing an exception of a type described in its Throws: paragraph, or of a type derived from a type named in the Throws: paragraph that would be caught by an exception handler for the base type.

Functions from the C standard library shall not throw exceptions183) except when such a function calls a program-supplied function that throws an exception.184)

Destructor operations defined in the C++ standard library shall not throw exceptions. Every destructor in the C++ standard library shall behave as if it had a non-throwing exception specification.

Functions defined in the C++ standard library that do not have a Throws: paragraph but do have a potentially-throwing exception specification may throw implementation-defined exceptions.185) Implementations should report errors by throwing exceptions of or derived from the standard exception classes (21.6.3.1, 21.8, 22.2).

An implementation may strengthen the exception specification for a non-virtual function by adding a non-throwing exception specification.

# 20.5.5.13 Restrictions on storage of pointers [res.on.pointer.storage]

Objects constructed by the standard library that may hold a user-supplied pointer value or an integer of type std::intptr_t shall store such values in a traceable pointer location (6.7.4.3). [Note: Other libraries are strongly encouraged to do the same, since not doing so may result in accidental use of pointers that are not safely derived. Libraries that store pointers outside the user's address space should make it appear that they are stored and retrieved from a traceable pointer location. — end note]

# 20.5.5.14 Value of error codes [value.error.codes]

Certain functions in the C++ standard library report errors via a std::error_code (22.5.3.1) object. That object's category() member shall return std::system_category() for errors originating from the operating system.

182) There is an implicit exception to this rule for types that are described as synonyms for basic integral types, such as size_t (21.2) and streamoff (30.5.2).

183) That is, the C library functions can all be treated as if they are marked noexcept. This allows implementations to make programs ill-formed if they use the absence of exceptions at runtime.

184) The functions qsort() and bsearch() (28.8) meet this condition.

185) In particular, they can report a failure to allocate storage by throwing an exception of type bad_alloc, or a class derived from bad_alloc (21.6.3.1).