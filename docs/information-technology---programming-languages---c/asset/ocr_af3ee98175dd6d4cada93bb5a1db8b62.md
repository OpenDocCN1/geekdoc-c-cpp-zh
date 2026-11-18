```
template <class U> move_iterator& operator=(const move_iterator<U>& u);
```

+   1. Effects: Assigns u.base() to current.
+   2. Requires: U shall be convertible to Iterator.

# ### 24.5.3.3.3 move_iterator conversion

```
Iterator base() const;
```

+   1. Returns: current.

# ### 24.5.3.3.4 move_iterator::operator*

```
reference operator*() const;
```

+   1. Returns: std::move(*current).

# ### 24.5.3.3.5 move_iterator::operator->

```
pointer operator->() const;
```

+   1. Returns: current.

# ### 24.5.3.3.6 move_iterator::operator++

```
move_iterator& operator++();
```

+   1. Effects: ++current.
+   2. Returns: *this.

```
move_iterator operator++(int);
```

+   3. Effects:
+      move_iterator tmp = *this;
+      ++current;
+      return tmp;

# ### 24.5.3.3.7 move_iterator::operator--

```
move_iterator& operator--();
```

+   1. Effects: --current.
+   2. Returns: *this.

```
move_iterator operator--(int);
```

+   3. Effects:
+      move_iterator tmp = *this;
+      --current;
+      return tmp;

§ 24.5.3.3.7