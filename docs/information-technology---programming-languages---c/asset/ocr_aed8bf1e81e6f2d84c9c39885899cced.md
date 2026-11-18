```
D d;
unique_ptr<int, D> p1(new int, D()); // D must be MoveConstructible
unique_ptr<int, D> p2(new int, d);   // D must be CopyConstructible
unique_ptr<int, D&> p3(new int, d);  // p3 holds a reference to d
unique_ptr<int, const D&> p4(new int, D()); // error: value deleter object combined
                                              // with reference deleter type
```

— end example]

```
unique_ptr(unique_ptr&& u) noexcept;
```

15 Requires: If D is not a reference type, D shall satisfy the requirements of MoveConstructible (Table 20). Construction of the deleter from an rvalue of type D shall not throw an exception.

16 Effects: Constructs a unique_ptr by transferring ownership from u to *this. If D is a reference type, this deleter is copy constructed from u's deleter; otherwise, this deleter is move constructed from u's deleter. [Note: The deleter constructor can be implemented with std::forward<D>. — end note]

17 Postconditions: get() yields the value u.get() yielded before the construction. get_deleter() returns a reference to the stored deleter that was constructed from u.get_deleter(). If D is a reference type then get_deleter() and u.get_deleter() both reference the same lvalue deleter.

```
template <class U, class E> unique_ptr(unique_ptr<U, E>&& u) noexcept;
```

18 Requires: If E is not a reference type, construction of the deleter from an rvalue of type E shall be well formed and shall not throw an exception. Otherwise, E is a reference type and construction of the deleter from an value of type E shall be well formed and shall not throw an exception.

19 Remarks: This constructor shall not participate in overload resolution unless:
— unique_ptr<T, E&>::pointer is implicitly convertible to pointer,
— U is not an array type, and
— either D is a reference type and E is the same type as D, or D is not a reference type and E is implicitly convertible to D.

20 Effects: Constructs a unique_ptr by transferring ownership from u to *this. If E is a reference type, this deleter is copy constructed from u's deleter; otherwise, this deleter is move constructed from u's deleter. [Note: The deleter constructor can be implemented with std::forward<E>. — end note]

21 Postconditions: get() yields the value u.get() yielded before the construction. get_deleter() returns a reference to the stored deleter that was constructed from u.get_deleter().

```
template <class U> unique_ptr(auto_ptr<U>&& u) noexcept;
```

22 Effects: Constructs a unique_ptr object, initializing the stored pointer with u.release() and value-initializing the stored deleter.

23 Postconditions: get() yields the value u.get() yielded before the construction. u.get() == nullptr. get_deleter() returns a reference to the stored deleter.

24 Remarks: This constructor shall not participate in overload resolution unless U* is implicitly convertible to T* and D is the same type as default_delete<T>.

# 20.7.1.2.2 unique_ptr destructor

```
[unique.ptr.single.dtor]
```

```
~unique_ptr();
```

§ 20.7.1.2.2