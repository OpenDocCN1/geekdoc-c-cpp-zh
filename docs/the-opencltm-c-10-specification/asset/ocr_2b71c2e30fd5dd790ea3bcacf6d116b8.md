```
```cpp
template <class T, class U>
constant_ptr<T> reinterpret_asptr_cast(constant_ptr<U> const& ptr) noexcept;
template <class T, class U>
private_ptr<T> reinterpret_asptr_cast(private_ptr<U> const& ptr) noexcept;

template <class T>
T* addressof(T& t) noexcept;
}
```
```

# 3.4.2. Explicit address space storage classes

The explicit address space storage classes described in this section are designed to allocate memory in one of the named address spaces: global, local, constant or private.

# global class

The variables declared using `global<T>` class refer to memory objects allocated from the global memory pool (see the *Global Memory Pool* section). The global storage class can only be used to declare variables at program, function and class scope. The variables at function and class scope must be declared with `static` specifier.

If **T** is a fundamental or an array type, the `global` class should meet the following requirements:

+   - no user provide default constructor
+   - default copy and move constructors
+   - default copy and move assignment operators
+   - address-of operators that return a generic **T** pointer (**T*** )
+   - conversion operators to a generic **T** lvalue reference type (**T&**)
+   - assignment `const T&` operator
+   - `ptr()` methods that return a `global_ptr<T>` pointer class

If **T** is a class type, the `global` class should provide the following interface:

+   - the same public interface as **T** type including constructors and assignment operators address-of operators that return a generic **T** pointer (**T*** )
+   - conversion operators to a generic **T** lvalue reference type (**T&**)
+   - `ptr()` methods that return a `global_ptr<T>` pointer class

# local class

The variables declared using `local<T>` class refer to memory objects allocated from the local memory pool (see the *Local Memory Pool* section). The local storage class can only be used to declare variables at program, kernel and class scope. The variables at class scope must be declared with `static` specifier.

If **T** is a fundamental or an array type, the `local` class should meet the following requirements: