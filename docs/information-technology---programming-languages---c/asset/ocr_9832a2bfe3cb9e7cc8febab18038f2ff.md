Effects: If r is empty, constructs an empty weak_ptr object; otherwise, constructs a weak_ptr object that shares ownership with r and stores a copy of the pointer stored in r.

Postconditions: use_count() == r.use_count().

# 20.7.2.3.2 weak_ptr destructor [util.smartptr.weak.dest]

```
~weak_ptr();
```

Effects: Destroys this weak_ptr object but has no effect on the object its stored pointer points to.

# 20.7.2.3.3 weak_ptr assignment [util.smartptr.weak.assign]

```
weak_ptr& operator=(const weak_ptr& r) noexcept;
template<class Y> weak_ptr& operator=(const weak_ptr<Y>& r) noexcept;
template<class Y> weak_ptr& operator=(const shared_ptr<Y>& r) noexcept;
```

Effects: Equivalent to weak_ptr(r).swap(*this).

Remarks: The implementation may meet the effects (and the implied guarantees) via different means, without creating a temporary.

# 20.7.2.3.4 weak_ptr modifiers [util.smartptr.weak.mod]

```
void swap(weak_ptr& r) noexcept;
```

Effects: Exchanges the contents of *this and r.

```
void reset() noexcept;
```

Effects: Equivalent to weak_ptr().swap(*this).

# 20.7.2.3.5 weak_ptr observers [util.smartptr.weak.obs]

```
long use_count() const noexcept;
```

Returns: 0 if *this is empty; otherwise, the number of shared_ptr instances that share ownership with *this.

[Note: use_count() is not necessarily efficient. — end note]

```
bool expired() const noexcept;
```

Returns: use_count() == 0.

[Note: expired() may be faster than use_count(). — end note]

```
shared_ptr<T> lock() const noexcept;
```

Returns: expired() ? shared_ptr<T>() : shared_ptr<T>(*this).

```
template<class Y> bool owner_before(shared_ptr<Y> const& b);
template<class Y> bool owner_before(weak_ptr<Y> const& b);
```

Returns: An unspecified value such that — x.owner_before(y) defines a strict weak ordering as defined in 25.4;

§ 20.7.2.3.5