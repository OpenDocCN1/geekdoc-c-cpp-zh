
```
c.pop_back();
}
bool       empty() const { return c.empty(); }
size_type  size() const  { return c.size(); }
const value_type& top() const { return c.front(); }
...;
};
```

These algorithms are described in Section 11.9.4, page 604.

Note that, unlike other container adapters, no comparison operators are defined. See Section 12.4, page 645, for details of the provided members and operations.

## 12.4 Container Adapters in Detail

The following subsections describe the members and operations of the container adapters stack<>, queue<>, and priority_queue<> in detail.

### 12.4.1 Type Definitions

- contadapt::value_type
  - The type of the elements.
  - It is equivalent to container::value_type.

- contadapt::reference
  - The type of element references.
  - It is equivalent to container::reference.
  - Available since C++11.

- contadapt::const_reference
  - The type of read-only element references.
  - It is equivalent to container::const_reference.
  - Available since C++11.

- contadapt::size_type
  - The unsigned integral type for size values.
  - It is equivalent to container::size_type.

- contadapt::container_type
  - The type of the container.

### 12.4.2 Constructors

```
contadapt::contadapt ()
```

- The default constructor.
- Creates an empty stack or (priority) queue.

```
explicit contadapt::contadapt (const Container& cont)
```

```
explicit contadapt::contadapt (Container&& cont)
```

- Creates a stack or queue that is initialized by the elements of cont, which has to be an object of the container type of the container adaptor.
- With the first form, all elements of cont are copied.
- With the second form, all elements of cont are moved if the passed container provides move semantics; otherwise, they are copied (available since C++11).
- Both forms are not provided for priority_queue<>

Since C++11, all constructors allow you to pass an allocator as additional argument, which is used to initialize the allocation of the internal container.

### 12.4.3 Supplementary Constructors for Priority Queues

```
explicit priority_queue::priority_queue (const CompFunc& op)
```

- Creates an empty priority queue with op used as the sorting criterion.
- See Section 7.7.5, page 328, and Section 7.8.6, page 351, for examples that demonstrate how to pass a sorting criterion as a constructor argument.

```
priority_queue::priority_queue (const CompFunc& op, const Container& cont)
```

- Creates a priority queue that is initialized by the elements of cont and that uses op as the sorting criterion.
- All elements of cont are copied.

```
priority_queue::priority_queue (InputIterator beg, InputIterator end)
```

- Creates a priority queue that is initialized by all elements of the range [beg,end).
- This function is a member template (see Section 3.2, page 34), so the elements of the source range might have any type that is convertible into the element type of the container.

```
priority_queue::priority_queue (InputIterator beg, InputIterator end,
 const CompFunc& op)
```

- Creates a priority queue that is initialized by all elements of the range [beg,end) and that uses op as the sorting criterion.

- This function is a member template (see Section 3.2, page 34), so the elements of the source range might have any type that is convertible into the element type of the container.

- See Section 7.7.5, page 328, and Section 7.8.6, page 351, for examples that demonstrate how to pass a sorting criterion as a constructor argument.

```
priority_queue::priority_queue (InputIterator beg, InputIterator end,
 const CompFunc& op, const Container& cont)
```

- Creates a priority queue that is initialized by all elements of the container cont plus all elements of the range [beg,end) and that uses op as the sorting criterion.

- This function is a member template (see Section 3.2, page 34), so the elements of the source range might have any type that is convertible into the element type of the container.

Since C++11, all constructors allow you to pass an allocator as additional argument, which is used to initialize the allocation of the internal container.

### 12.4.4 Operations

```
bool contadapt::empty () const
```

- Returns whether the container adapter is empty (contains no elements).

- It is equivalent to contadapt::size()==0 but might be faster.

```
size_type contadapt::size () const
```

- Returns the current number of elements.

- To check whether the container adapter is empty (contains no elements), use empty() because it might be faster.

```
void contadapt::push (const value_type& elem)
void contadapt::push (value_type&& elem)
```

- The first form inserts a copy of elem.

- The second form moves elem if move semantics are provided; otherwise, it copies elem (available since C++11).

```
void contadapt::emplace (args)
```

- Inserts a new element, which is initialized by the argument list args.

- Available since C++11.

```
reference contadapt::top ()
const_reference contadapt::top () const
reference contadapt::front ()
const_reference contadapt::front () const
```

- All forms, if provided, return the next element.

- For a stack, both forms of top() are provided, which return the element that was inserted last.

- For a queue, both forms of front() are provided, which return the element that was inserted first.

- For a priority queue, only the second form of top() is provided, which yields the element with the maximum value. If more than one element has the maximum value, it is undefined which element it returns.

- The caller has to ensure that the container adapter contains an element (size()>0); otherwise, the behavior is undefined.

- The forms that return a nonconstant reference allow you to modify the next element while it is in the stack/queue. It is up to you to decide whether this is good style.

- Before C++11, the return type was (const) value_type&, which usually should be the same.

```
void contadapt::pop ()
```

- Removes the next element from the container adapter.

- For a stack, the next element is the one that was inserted last.

- For a queue, the next element is the one that was inserted first.

- For a priority queue, the next element is the one with the maximum value. If more than one element has the maximum value, it is undefined which element it removes.

- This function has no return value. To process this next element, you must call top() or front() first.

- The caller must ensure that the container adapter contains an element (size()>0); otherwise, the behavior is undefined.

```
reference queue::back ()
const_reference queue::back () const
```

- Both forms return the last element of a queue. The last element is the one that was inserted after all other elements in the queue.

- The caller must ensure that the queue contains an element (size()>0); otherwise, the behavior is undefined.

- The first form for nonconstant queues returns a reference. Thus, you could modify the last element while it is in the queue. It is up to you to decide whether this is good style.

- Before C++11, the return type was (const) value_type&, which usually should be the same.

- Provided for queue<> only.

```
bool comparison (const container_adapt& stack1, const container_adapt& stack2)
```

- Returns the result of the comparison of two stacks or queues of the same type.

- comparison might be any of the following operators:
  - operators <=, >=, <, >, and ==

- Two stacks or queues are equal if they have the same number of elements and contain the same elements in the same order (all comparisons of two corresponding elements must yield true).

- To check whether a stack or queue is less than another, the container adapters are compared lexicographically (see Section 11.5.4, page 548).

- Not provided for priority_queue<>.

```
void container_adapt::swap (container_adapt& c)
```

```
void swap (container_adapt& c1, container_adapt& c2)
```

- Swaps the contents of *this with c or c1 with c2, respectively. For priority queues, it also swaps the sorting criterion.

- Calls swap() for the corresponding container (see Section 8.4, page 407).

- Available since C++11.
