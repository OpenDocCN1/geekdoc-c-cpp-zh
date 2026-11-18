
3 If a deallocation function terminates by throwing an exception, the behavior is undefined. The value of the first argument supplied to a deallocation function may be a null pointer value; if so, and if the deallocation function is one supplied in the standard library, the call has no effect.

4 If the argument given to a deallocation function in the standard library is a pointer that is not the null pointer value (7.11), the deallocation function shall deallocate the storage referenced by the pointer, ending the duration of the region of storage.

## 6.7.4.3 Safely-derived pointers [basic.stc.dynamic.safety]

- 1 A traceable pointer object is
  - (1.1) — an object of an object pointer type (6.9.2), or
  - (1.2) — an object of an integral type that is at least as large as std::intptr_t, or
  - (1.3) — a sequence of elements in an array of narrow character type (6.9.1), where the size and alignment of the sequence match those of some object pointer type.

- 2 A pointer value is a safely-derived pointer to a dynamic object only if it has an object pointer type and it is one of the following:
  - (2.1) — the value returned by a call to the C++ standard library implementation of ::operator new(std::size_t) or ::operator new(std::size_t, std::align_val_t);40)
  - (2.2) — the result of taking the address of an object (or one of its subobjects) designated by an lvalue resulting from indirection through a safely-derived pointer value;
  - (2.3) — the result of well-defined pointer arithmetic (8.7) using a safely-derived pointer value;
  - (2.4) — the result of a well-defined pointer conversion (7.11, 8.4) of a safely-derived pointer value;
  - (2.5) — the result of a reinterpret_cast of a safely-derived pointer value;
  - (2.6) — the result of a reinterpret_cast of an integer representation of a safely-derived pointer value;
  - (2.7) — the value of an object whose value was copied from a traceable pointer object, where at the time of the copy the source object contained a copy of a safely-derived pointer value.

- 3 An integer value is an integer representation of a safely-derived pointer only if its type is at least as large as std::intptr_t and it is one of the following:
  - (3.1) — the result of a reinterpret_cast of a safely-derived pointer value;
  - (3.2) — the result of a valid conversion of an integer representation of a safely-derived pointer value;
  - (3.3) — the value of an object whose value was copied from a traceable pointer object, where at the time of the copy the source object contained an integer representation of a safely-derived pointer value;
  - (3.4) — the result of an additive or bitwise operation, one of whose operands is an integer representation of a safely-derived pointer value P, if that result converted by reinterpret_cast<void*> would compare equal to a safely-derived pointer computable from reinterpret_cast<void*>(P).

- 4 An implementation may have relaxed pointer safety, in which case the validity of a pointer value does not depend on whether it is a safely-derived pointer value. Alternatively, an implementation may have strict pointer safety, in which case a pointer value referring to an object with dynamic storage duration that is not a safely-derived pointer value is an invalid pointer value unless the referenced complete object has previously been declared reachable (23.10.4). [Note: The effect of using an invalid pointer value (including passing it to a deallocation function) is undefined, see 6.7. This is true even if the unsafely-derived pointer value might compare equal to some safely-derived pointer value. — end note ] It is implementation-defined whether an implementation has relaxed or strict pointer safety.

40) This section does not impose restrictions on indirection through pointers to memory not allocated by ::operator new. This maintains the ability of many C++ implementations to use binary libraries and components written in other languages. In particular, this applies to C binaries, because indirection through pointers to memory allocated by std::malloc is not restricted.

## 6.7.5 Duration of subobjects [basic.stc.inherit]

- 1 The storage duration of subobjects and reference members is that of their complete object (4.5).

## 6.8 Object lifetime [basic.life]

- 1 The lifetime of an object or reference is a runtime property of the object or reference. An object is said to have non-vacuous initialization if it is of a class or aggregate type and it or one of its subobjects is initialized by a constructor other than a trivial default constructor. [ Note: Initialization by a trivial copy/move constructor is non-vacuous initialization. — end note ] The lifetime of an object of type T begins when:
  - (1.1) — storage with the proper alignment and size for type T is obtained, and
  - (1.2) — if the object has non-vacuous initialization, its initialization is complete, except that if the object is a union member or subobject thereof, its lifetime only begins if that union member is initialized in the union (11.6.1, 15.6.2), or as described in 12.3. The lifetime of an object o of type T ends when:
  - (1.3) — if T is a class type with a non-trivial destructor (15.4), the destructor call starts, or
  - (1.4) — the storage which the object occupies is released, or is reused by an object that is not nested within o (4.5).

- 2 The lifetime of a reference begins when its initialization is complete. The lifetime of a reference ends as if it were a scalar object.

- 3 [ Note: 15.6.2 describes the lifetime of base and member subobjects. — end note ]

- 4 The properties ascribed to objects and references throughout this document apply for a given object or reference only during its lifetime. [ Note: In particular, before the lifetime of an object starts and after its lifetime ends there are significant restrictions on the use of the object, as described below, in 15.6.2 and in 15.7. Also, the behavior of an object under construction and destruction might not be the same as the behavior of an object whose lifetime has started and not ended. 15.6.2 and 15.7 describe the behavior of objects during the construction and destruction phases. — end note ]

- 5 A program may end the lifetime of any object by reusing the storage which the object occupies or by explicitly calling the destructor for an object of a class type with a non-trivial destructor. For an object of a class type with a non-trivial destructor, the program is not required to call the destructor explicitly before the storage which the object occupies is reused or released; however, if there is no explicit call to the destructor or if a delete-expression (8.3.5) is not used to release the storage, the destructor shall not be implicitly called and any program that depends on the side effects produced by the destructor has undefined behavior.

- 6 Before the lifetime of an object has started but after the storage which the object will occupy has been allocated[41], or, after the lifetime of an object has ended and before the storage which the object occupied is reused or released, any pointer that represents the address of the storage location where the object will be or was located may be used but only in limited ways. For an object under construction or destruction, see 15.7. Otherwise, such a pointer refers to allocated storage (6.7.4.2), and using the pointer as if the pointer were of type void*, is well-defined. Indirection through such a pointer is permitted but the resulting lvalue may only be used in limited ways, as described below. The program has undefined behavior if:
  - (6.1) — the object will be or was of a class type with a non-trivial destructor and the pointer is used as the operand of a delete-expression,
  - (6.2) — the pointer is used to access a non-static data member or call a non-static member function of the object, or

41) For example, before the construction of a global object of non-POD class type (15.7).
