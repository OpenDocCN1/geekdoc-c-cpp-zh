```
template <class InputIterator>
void append(InputIterator first,
InputIterator last);
virtual locale locale() const;
protected:
basic_buffer() noexcept;
void set(Char* s, size_type n)
noexcept;
virtual void grow(size_type n) = 0;
};
```

# FORMAT STRING

+   • template <class Char>

```
class basic_cstring_view {
public:
basic_cstring_view(const basic_
strings::Char>& str);
basic_cstring_view(const Char* str);
const Char* c_str() const noexcept;
};
```

# USER-DEFINED TYPES

If a format string refers to a user-defined type object, as in:

```
X x;
string s = format("{}}", x);
```

buf, x, ctx where buf is a reference to the formatting buffer, x is a const reference, and ctx is a reference to the formatting