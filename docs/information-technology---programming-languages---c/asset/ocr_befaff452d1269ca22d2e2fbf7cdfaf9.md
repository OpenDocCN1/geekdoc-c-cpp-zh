Requires: The expression `static_cast<T*>(r.get())` shall be well formed.
Returns: If `r` is empty, an empty `shared_ptr<T>`; otherwise, a `shared_ptr<T>` object that stores `static_cast<T*>(r.get())` and shares ownership with `r`.
Postconditions: `w.get() == static_cast<T*>(r.get())` and `w.use_count() == r.use_count()`, where `w` is the return value.
[Note: The seemingly equivalent expression `shared_ptr<T>(static_cast<T*>(r.get()))` will eventually result in undefined behavior, attempting to delete the same object twice. — end note]

```
template<class T, class U> shared_ptr<T> dynamic_pointer_cast(const shared_ptr<U>& r) noexcept;
```

Requires: The expression `dynamic_cast<T*>(r.get())` shall be well formed and shall have well defined behavior.
Returns:
— When `dynamic_cast<T*>(r.get())` returns a nonzero value, a `shared_ptr<T>` object that stores a copy of it and shares ownership with `r`;
— Otherwise, an empty `shared_ptr<T>` object.
Postcondition: `w.get() == dynamic_cast<T*>(r.get())`, where `w` is the return value.
[Note: The seemingly equivalent expression `shared_ptr<T>(dynamic_cast<T*>(r.get()))` will eventually result in undefined behavior, attempting to delete the same object twice. — end note]

```
template<class T, class U> shared_ptr<T> const_pointer_cast(const shared_ptr<U>& r) noexcept;
```

Requires: The expression `const_cast<T*>(r.get())` shall be well formed.
Returns: If `r` is empty, an empty `shared_ptr<T>`; otherwise, a `shared_ptr<T>` object that stores `const_cast<T*>(r.get())` and shares ownership with `r`.
Postconditions: `w.get() == const_cast<T*>(r.get())` and `w.use_count() == r.use_count()`, where `w` is the return value.
[Note: The seemingly equivalent expression `shared_ptr<T>(const_cast<T*>(r.get()))` will eventually result in undefined behavior, attempting to delete the same object twice. — end note]

# 20.7.2.2.10 get_deleter

```
template<class D, class T> D* get_deleter(const shared_ptr<T>& p) noexcept;
```

Returns: If p owns a deleter d of type cv-unqualified D, returns d; otherwise returns 0. The returned pointer remains valid as long as there exists a shared_ptr instance that owns d. [Note: It is unspecified whether the pointer remains valid longer than that. This can happen if the implementation doesn't destroy the deleter until all weak_ptr instances that share ownership with p have been destroyed. — end note]

# 20.7.2.2.11 shared_ptr I/O

```
template<class E, class T, class Y> basic_ostream<E, T>& operator<< (basic_ostream<E, T>& os, shared_ptr<T> const& p);
```

Effects: os << p.get();
Returns: os.

§ 20.7.2.2.11