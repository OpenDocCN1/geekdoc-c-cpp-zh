```
template <class Alloc, size_t I, class... Args>
variant(allocator_arg_t, const Alloc&, in_place_index_t<I>, Args&&...);
template <class Alloc, size_t I, class U, class... Args>
variant(allocator_arg_t, const Alloc&, in_place_index_t<I>,
        initializer_list<U>, Args&&...);

// 23.7.3.2, destructor
~variant();

// 23.7.3.3, assignment
variant& operator=(const variant&);
variant& operator=(variant&&) noexcept(see below);

template <class T> variant& operator=(T&&) noexcept(see below);

// 23.7.3.4, modifiers
template <class T, class... Args>
T& emplace(Args&&...);
template <class T, class U, class... Args>
T& emplace(initializer_list<U>, Args&&...);
template <size_t I, class... Args>
variant_alternative_t<I, variant<Types...>>&& emplace(Args&&...);
template <size_t I, class U, class... Args>
variant_alternative_t<I, variant<Types...>>&& emplace(initializer_list<U>, Args&&...);

// 23.7.3.5, value status
constexpr bool valueless_by_exception() const noexcept;
constexpr size_t index() const noexcept;

// 23.7.3.6, swap
void swap(variant&) noexcept(see below);
};
```

+   1 Any instance of variant at any given time either holds a value of one of its alternative types, or it holds no value. When an instance of variant holds a value of alternative type T, it means that a value of type T, referred to as the variant object's *contained value*, is allocated within the storage of the variant object. Implementations are not permitted to use additional storage, such as dynamic memory, to allocate the contained value. The contained value shall be allocated in a region of the variant storage suitably aligned for all types in Types.... It is implementation-defined whether over-aligned types are supported.
+   2 All types in Types... shall be (possibly cv-qualified) object types that are not arrays.
+   3 A program that instantiates the definition of variant with no template arguments is ill-formed.

# 23.7.3.1 Constructors [variant.ctor]

+   1 In the descriptions that follow, let i be in the range [0, sizeof...(Types)), and Ti be the ith type in Types...

```
constexpr variant() noexcept(see below);
```

+   2 Effects: Constructs a variant holding a value-initialized value of type T0.
+   3 Postconditions: valueless_by_exception() is false and index() is 0.
+   4 Throws: Any exception thrown by the value-initialization of T0.
+   5 Remarks: This function shall be constexpr if and only if the value-initialization of the alternative