```
```cpp
explicit basic_ostringstream(ios_base::openmode which = ios_base::out);
```
```

+   1 Effects: Constructs an object of class basic_ostringstream, initializing the base class with basic_ostreambuf(sb) and initializing sb with basic_stringbuf<charT, traits, Allocator>(which | ios_base::out()) (27.8.2.1).

```
```cpp
explicit basic_ostringstream(
  const basic_stringstream<charT, traits, Allocator>& str,
  ios_base::openmode which = ios_base::out);
```
```

+   2 Effects: Constructs an object of class basic_ostringstream<charT, traits>, initializing the base class with basic_ostreambuf(sb) and initializing sb with basic_stringbuf<charT, traits, Allocator>(str, which | ios_base::out()) (27.8.2.1).

```
```cpp
basic_ostringstream(basic_ostringstream&& rhs);
```
```

+   3 Effects: Move constructs from the rvalue rhs. This is accomplished by move constructing the base class, and the contained basic_stringbuf. Next basic_ostream<charT,traits>::set_rdbuf(&sb) is called to install the contained basic_stringbuf.

# 27.8.4.2 Assign and swap

```
```cpp
basic_ostringstream& operator=(basic_ostringstream& rhs);
```
```

+   1 Effects: Move assigns the base and members of *this from the base and corresponding members of rhs.

+   2 Returns: *this.

```
```cpp
void swap(basic_ostringstream& rhs);
```
```

+   3 Effects: Exchanges the state of *this and rhs by calling basic_ostream<charT,traits>::swap(rhs) and sb.swap(rhs.sb).

```
```cpp
template <class charT, class traits, class Allocator>
void swap(basic_ostringstream<charT, traits, Allocator>& x,
          basic_ostringstream<charT, traits, Allocator>& y);
```
```

+   4 Effects: x.swap(y).

# 27.8.4.3 Member functions

```
```cpp
basic_stringbuf<charT, traits, Allocator>* rdbuf() const;
```
```

+   1 Returns: const_cast<basic_stringbuf<charT,traits,Allocator>*>(&sb).

```
```cpp
basic_string<charT, traits, Allocator> str() const;
```
```

+   2 Returns: rdbuf()->str().

```
```cpp
void str(const basic_string<charT, traits, Allocator>& s);
```
```

+   3 Effects: Calls rdbuf()->str(s).

# 27.8.5 Class template basic_stringstream

§ 27.8.5