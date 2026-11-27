3 Throws: Nothing.
4 Complexity: Constant time.

```
const_reference at(size_type pos) const;
reference at(size_type pos);
```

5 Throws: out_of_range if pos >= size().
6 Returns: operator[](pos).

```
const charT& front() const;
charT& front();
```

7 Requires: !empty().
8 Effects: Equivalent to return operator[](0);

```
const charT& back() const;
charT& back();
```

9 Requires: !empty().
10 Effects: Equivalent to return operator[](size() - 1);

# 21.3.2.6 basic_string modifiers [string.modifiers]

# 21.3.2.6.1 basic_string::operator+= [string.op+=]

```
basic_string& operator+=(const basic_string& str);
```

+   1 Effects: Calls append(str).
+   2 Returns: *this.

```
basic_string& operator+=(basic_string_view<charT, traits> sv);
```

+   3 Effects: Calls append(sv).
+   4 Returns: *this.

```
basic_string& operator+=(const charT* s);
```

+   5 Effects: Calls append(s).
+   6 Returns: *this.

```
basic_string& operator+=(charT c);
```

+   7 Effects: Calls push_back(c).
+   8 Returns: *this.

```
basic_string& operator+=(initializer_list<charT> il);
```

+   9 Effects: Calls append(il).
+   10 Returns: *this.

# 21.3.2.6.2 basic_string::append [string.append]

```
basic_string& append(const basic_string& str);
```

+   1 Effects: Calls append(str.data(), str.size()).
+   2 Returns: *this.