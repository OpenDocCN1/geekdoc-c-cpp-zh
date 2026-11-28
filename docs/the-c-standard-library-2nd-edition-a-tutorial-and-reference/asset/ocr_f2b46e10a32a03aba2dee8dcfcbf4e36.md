```
is_const<int* const>::value       //true
is_const<const int*>::value       //false
is_const<const int&>::value       //false
is_const<int[3]>::value           //false
is_const<const int[3]>::value     //true
is_const<int[]>::value            //false
is_const<const int[]>::value      //true
```

Note that a nonconstant pointer or reference to a constant type is not constant, whereas an ordinary array of constant elements is 22

Note that the traits checking for copy and move semantics only check whether the corresponding expressions are possible. For example, a type with a copy constructor with constant argument but no move constructor is still movable.

The is_nothrow... type traits are especially used to formulate noexcept specifications (see Section 3.1.7, page 24).

# Traits for Type Relations

Table 5.15 lists the type traits that allow checking relations between types. This includes checking which constructors and assignment operators are provided for class types.

| Trait | Effect |
|---|---|
| is_same<T1, T2> | T1 and T2 are the same types (including const/volatile qualifiers) |
| is_base_of<T, D> | Type T is base class of type D |
| is_convertible<T, T2> | Type T is convertible into type T2 |
| is_constructible<T, Args...> | Can initialize type T with types Args |
| is_trivially_constructible<T, Args...> | Can trivially initialize type T with types Args |
| is_nothrow_constructible<T, Args...> | Initializing type T with types Args doesn't throw |
| is_assignable<T, T2> | Can assign type T2 to type T |
| is_trivially_assignable<T, T2> | Can trivially assign type T2 to type T |
| is_nothrow_assignable<T, T2> | Assigning type T2 to type T doesn't throw |
| uses_allocator<T, Alloc> | Alloc is convertible into T::allocator_type |

Table 5.15. Traits to Check Type Relations

22 Whether this is correct is currently an issue to decide in the core language group.