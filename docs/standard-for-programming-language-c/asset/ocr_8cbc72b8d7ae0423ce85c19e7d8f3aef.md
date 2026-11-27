il.end())) for the second form. max_load_factor() returns 1.0.
4 Complexity: Average case linear, worst case quadratic.

# 23.5.4.3 unordered_map element access [unord.map.elem]

```
mapped_type& operator[](const key_type& k);
```

+   1 Effects: Equivalent to: return try_emplace(k).first->second;

```
mapped_type& operator[](key_type&& k);
```

+   2 Effects: Equivalent to: return try_emplace(move(k)).first->second;

```
mapped_type& at(const key_type& k);
const mapped_type& at(const key_type& k) const;
```

+   3 Returns: A reference to x.second, where x is the (unique) element whose key is equivalent to k.

+   4 Throws: An exception object of type out_of_range if no such element is present.

# 23.5.4.4 unordered_map modifiers [unord.map.modifiers]

```
template <class P>
pair<iterator, bool> insert(P&& obj);
```

+   1 Effects: Equivalent to return emplace(std::forward<P>(obj));

+   2 Remarks: This signature shall not participate in overload resolution unless is_constructible_<value_type, P&&> is true.

```
template <class P>
iterator insert(const_iterator hint, P&& obj);
```

+   3 Effects: Equivalent to: return emplace_hint(hint, std::forward<P>(obj));

+   4 Remarks: This signature shall not participate in overload resolution unless is_constructible_<value_type, P&&> is true.

```
template <class... Args>
pair<iterator, bool> try_emplace(const key_type& k, Args&&... args);
```

```
template <class... Args>
iterator try_emplace(const_iterator hint, const key_type& k, Args&&... args);
```

+   5 Requires: value_type shall be EmplaceConstructible into unordered_map from piecewise_construct, forward_as_tuple(std::forward<Args>(args)...).

+   6 Effects: If the map already contains an element whose key is equivalent to k, there is no effect. Otherwise inserts an object of type value_type constructed with piecewise_construct, forward_as_tuple(k), forward_as_tuple(std::forward<Args>(args)...).

+   7 Returns: In the first overload, the bool component of the returned pair is true if and only if the insertion took place. The returned iterator points to the map element whose key is equivalent to k.

+   8 Complexity: The same as emplace and emplace_hint, respectively.

```
template <class... Args>
pair<iterator, bool> try_emplace(key_type&& k, Args&&... args);
```

```
template <class... Args>
iterator try_emplace(const_iterator hint, key_type&& k, Args&&... args);
```

+   9 Requires: value_type shall be EmplaceConstructible into unordered_map from piecewise_construct, forward_as_tuple(std::move(k)), forward_as_tuple(std::forward<Args>(args)...).