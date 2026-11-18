```
const char* what() const noexcept override;
};
```

1 The class bad_array_new_length defines the type of objects thrown as exceptions by the implementation to report an attempt to allocate an array of size less than zero or greater than an implementation-defined limit (8.3.4).

```
bad_array_new_length() noexcept;
```

+   2 Effects: constructs an object of class bad_array_new_length.

```
const char* what() const noexcept override;
```

+   3 Returns: An implementation-defined NTBS.

+   4 Remarks: The message may be a null-terminated multibyte string (20.4.2.1.5.2), suitable for conversion and display as a wstring (24.3, 25.4.1.4).

# 21.6.3.3 Type new_handler

```
using new_handler = void (*)();
```

1 The type of a handler function to be called by operator new() or operator new[]() (21.6.2) when they cannot satisfy a request for additional storage.

+   2 Required behavior: A new_handler shall perform one of the following:

+   (2.1) — make more storage available for allocation and then return;

+   (2.2) — throw an exception of type bad_alloc or a class derived from bad_alloc;

+   (2.3) — terminate execution of the program without returning to the caller.

# 21.6.3.4 set_new_handler

```
new_handler set_new_handler(new_handler new_p) noexcept;
```

+   1 Effects: Establishes the function designated by new_p as the current new_handler.

+   2 Returns: The previous new_handler.

+   3 Remarks: The initial new_handler is a null pointer.

# 21.6.3.5 get_new_handler

```
new_handler get_new_handler() noexcept;
```

+   1 Returns: The current new_handler. [Note: This may be a null pointer value. — end note]

# 21.6.4 Pointer optimization barrier

```
template <class T> constexpr T* launder(T* p) noexcept;
```

+   1 Requires: p represents the address A of an object in memory. An object X that is within its lifetime (6.8) and whose type is similar (7.5) to T is located at the address A. All bytes of storage that would be reachable through the result are reachable through p (see below).

+   2 Returns: A value of type T * that points to X.

+   3 Remarks: An invocation of this function may be used in a core constant expression whenever the value of its argument may be used in a core constant expression. A byte of storage is reachable through a pointer value that points to an object Y if it is within the storage occupied by Y, an object that is pointer-interconvertible with Y, or the immediately-enclosing array object if Y is an array element. The program is ill-formed if T is a function type or cv void.