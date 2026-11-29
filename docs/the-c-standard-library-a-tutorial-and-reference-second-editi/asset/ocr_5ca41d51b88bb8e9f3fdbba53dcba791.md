# # 13.3.13 Allocator Support

Strings provide the usual members of classes with allocator support.

```
```cpp
string :: allocator_type
```
```

+   - The type of the allocator.
+   - Third template parameter of class `basic_string<>`.
+   - For type `string`, it is equivalent to `allocator<char>`.

```
```cpp
allocator_type string :: get_allocator () const
```
```

+   - Returns the memory model of the string.

Strings also provide all constructors with optional allocator arguments. The following are all the string constructors, including their optional allocator arguments, according to the standard:[1]

```
```cpp
namespace std {
  template <typename charT,
            typename traits = char_traits<charT>,
            typename Allocator = allocator<charT> >
  class basic_string {
  public:
    // default constructor
    explicit basic_string(const Allocator& a = Allocator());

    // copy and move constructor (with allocator)
    basic_string(const basic_string& str);
    basic_string(basic_string&& str);
    basic_string(const basic_string& str, const Allocator&);
    basic_string(basic_string&& str, const Allocator&);

    // constructor for substrings
    basic_string(const basic_string& str,
                 size_type str_idx = 0,
                 size_type str_num = npos,
                 const Allocator& a = Allocator());

    // constructor for C-strings
    basic_string(const charT* cstr,
                 const Allocator& a = Allocator());
```
```

[1] The copy constructor with allocator, the move constructors, and the constructor for initializer list are available since C++11.