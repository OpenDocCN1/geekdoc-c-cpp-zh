# 30.8.3.1 basic_istringstream constructors

```
```cpp
explicit basic_istringstream(ios_base::openmode which = ios_base::in);
```
```

Effects: Constructs an object of class basic_istringstream<charT, traits>, initializing the base class with basic_istream<charT, traits>() (30.7.4.1) and initializing sb with basic_stringbuf<charT, traits, Allocator>(which | ios_base::in) (30.8.2.1).

```
```cpp
explicit basic_istringstream(const basic_string<charT, traits, Allocator>& str, ios_base::openmode which = ios_base::in);
```
```

Effects: Constructs an object of class basic_istringstream<charT, traits>, initializing the base class with basic_istream<charT, traits>() (sb) (30.7.4.1) and initializing sb with basic_stringbuf<charT, traits, Allocator>(str, which | ios_base::in)) (30.8.2.1).

```
```cpp
basic_istringstream(basic_istringstream&& rhs);
```
```

Effects: Move constructs from the rvalue rhs. This is accomplished by move constructing the base class, and the contained basic_stringbuf. Next basic_istream<charT, traits>::set_rdbuf(&sb) is called to install the contained basic_stringbuf.

# 30.8.3.2 Assign and swap

```
```cpp
basic_istringstream& operator=(basic_istringstream&& rhs);
```
```

Effects: Move assigns the base and members of *this from the base and corresponding members of rhs.

Returns: *this.

```
```cpp
void swap(basic_istringstream& rhs);
```
```

Effects: Exchanges the state of *this and rhs by calling basic_istream<charT, traits>::swap(rhs) and sb.swap(rhs.sb).

```
```cpp
template <class charT, class traits, class Allocator>
void swap(basic_istringstream<charT, traits, Allocator>& x,
         basic_istringstream<charT, traits, Allocator>& y);
```
```

Effects: As if by x.swap(y).

# 30.8.3.3 Member functions

```
```cpp
basic_stringbuf<charT, traits, Allocator>* rdbuf() const;
```
```

Returns: const_cast<basic_stringbuf<charT, traits, Allocator>*>(&sb).

```
```cpp
basic_string<charT, traits, Allocator> str() const;
```
```

Returns: rdbuf()->str().

```
```cpp
void str(const basic_string<charT, traits, Allocator>& s);
```
```

Effects: Calls rdbuf()->str(s).

# 30.8.4 Class template basic_istringstream

```
```cpp
namespace std {
template <class charT, class traits = char_traits<charT>,
         class Allocator = allocator<charT>>
class basic_istringstream : public basic_istream<charT, traits> {
public:
```
```