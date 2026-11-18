
```
pair<T*, ptrdiff_t> get_temporary_buffer(ptrdiff_t n) noexcept;
template <class T>
void return_temporary_buffer(T* p);
}
```

```
template <class T>
pair<T*, ptrdiff_t> get_temporary_buffer(ptrdiff_t n) noexcept;
```

Effects: Obtains a pointer to uninitialized, contiguous storage for N adjacent objects of type T, for some non-negative number N. It is implementation-defined whether over-aligned types are supported (6.11).

Remarks: Calling get_temporary_buffer with a positive number n is a non-binding request to return storage for n objects of type T. In this case, an implementation is permitted to return instead storage for a non-negative number N of such objects, where N <= n (including N == 0). [Note: The request is non-binding to allow latitude for implementation-specific optimizations of its memory management. —end note]

Returns: If n <= 0 or if no storage could be obtained, returns a pair P such that P.first is a null pointer value and P.second == 0; otherwise returns a pair P such that P.first refers to the address of the uninitialized storage and P.second refers to its capacity N (in the units of sizeof(T)).

```
template <class T> void return_temporary_buffer(T* p);
```

Effects: Deallocates the storage referenced by p.

Requires: p shall be a pointer value returned by an earlier call to get_temporary_buffer that has not been invalidated by an intervening call to return_temporary_buffer(T*).

Throws: Nothing.

## D.12 Deprecated type traits

The header <type_traits> has the following addition:

```
namespace std {
template <class T> struct is_literal_type;
template <class T> constexpr bool is_literal_type_v = is_literal_type<T>::value;
template <class> struct result_of; // not defined
template <class Fn, class... ArgTypes> struct result_of<Fn(ArgTypes...)>;
template <class T> using result_of_t = typename result_of<T>::type;
}
```

Requires: For is_literal_type, remove_all_extents_t<T> shall be a complete type or cv void. For result_of<Fn(ArgTypes...)>, Fn and all types in the parameter pack ArgTypes shall be complete types, cv void, or arrays of unknown bound.

is_literal_type<T> is a UnaryTypeTrait (23.15.1) with a base characteristic of true_type if T is a literal type (6.9), and false_type otherwise. The partial specialization result_of<Fn(ArgTypes...)> is a TransformationTrait whose member typedef type is defined if and only if invoke_result_t<Fn, ArgTypes...>::type is defined. If type is defined, it names the same type as invoke_result_t<Fn, ArgTypes...>.

The behavior of a program that adds specializations for is_literal_type or is_literal_type_v is undefined.

## D.13 Deprecated iterator primitives

### D.13.1 Basic iterator

1 The header <iterator> has the following addition:

```
namespace std {
  template<class Category, class T, class Distance = ptrdiff_t,
    class Pointer = T*, class Reference = T&>
  struct iterator {
    using iterator_category = Category;
    using value_type = T;
    using difference_type = Distance;
    using pointer = Pointer;
    using reference = Reference;
  };
}
```

2 The iterator template may be used as a base class to ease the definition of required types for new iterators.

> 3 [Note: If the new iterator type is a class template, then these aliases will not be visible from within the iterator class's template definition, but only to callers of that class. —end note]

4 [Example: If a C++ program wants to define a bidirectional iterator for some data structure containing double and such that it works on a large memory model of the implementation, it can do so with:

```
class MyIterator :
  public bidirectional_iterator_tag, double, long, T*, T& {
  // code implementing ++, etc.
};
```
—end example]

## D.14 Deprecated shared_ptr observers

1 The following member is defined in addition to those members specified in 23.11.2.2:

```
namespace std {
  template<class T> class shared_ptr {
  public:
    bool unique() const noexcept;
    ...
  };
}
```

```
bool unique() const noexcept;
```

2 Returns: use_count() == 1.

## D.15 Deprecated standard code conversion facets

1 The header <codecvt> provides code conversion facets for various character encodings.

### D.15.1 Header <codecvt> synopsis

```
namespace std {
  enum codecvt_mode {
    consume_header = 4,
    generate_header = 2,
    little_endian = 1
  };
}
```

```
template <class Elem, unsigned long Maxcode = 0x10ffff,
  codecvt_mode Mode = (codecvt_mode)0>
class codecvt_utf8 : public codecvt<Elem, char, mbstate_t> {
public:
explicit codecvt_utf8(size_t refs = 0);
~codecvt_utf8();
};
```

```
template <class Elem, unsigned long Maxcode = 0x10ffff, codecvt_mode Mode = (codecvt_mode)0>
class codecvt_utf16 : public codecvt<Elem, char, mbstate_t> {
public:
explicit codecvt_utf16(size_t refs = 0);
~codecvt_utf16();
};
```

```
template <class Elem, unsigned long Maxcode = 0x10ffff, codecvt_mode Mode = (codecvt_mode)0>
class codecvt_utf8_utf16 : public codecvt<Elem, char, mbstate_t> {
public:
explicit codecvt_utf8_utf16(size_t refs = 0);
~codecvt_utf8_utf16();
};
```

### D.15.2 Requirements [depr.locale.stdcvt.req]

- 1 For each of the three code conversion facets codecvt_utf8, codecvt_utf16, and codecvt_utf8_utf16:

- (1.1) — Elem is the wide-character type, such as wchar_t, char16_t, or char32_t.

- (1.2) — Maxcode is the largest wide-character code that the facet will read or write without reporting a conversion error.

- (1.3) — If (Mode & consume_header), the facet shall consume an initial header sequence, if present, when reading a multibyte sequence to determine the endianness of the subsequent multibyte sequence to be read.

- (1.4) — If (Mode & generate_header), the facet shall generate an initial header sequence when writing a multibyte sequence to advertise the endianness of the subsequent multibyte sequence to be written.

- (1.5) — If (Mode & little_endian), the facet shall generate a multibyte sequence in little-endian order, as opposed to the default big-endian order.

- 2 For the facet codecvt_utf8:

- (2.1) — The facet shall convert between UTF-8 multibyte sequences and UCS2 or UCS4 (depending on the size of Elem) within the program.

- (2.2) — Endianness shall not affect how multibyte sequences are read or written.

- (2.3) — The multibyte sequences may be written as either a text or a binary file.

- 3 For the facet codecvt_utf16:

- (3.1) — The facet shall convert between UTF-16 multibyte sequences and UCS2 or UCS4 (depending on the size of Elem) within the program.

- (3.2) — Multibyte sequences shall be read or written according to the Mode flag, as set out above.

- (3.3) — The multibyte sequences may be written only as a binary file. Attempting to write to a text file produces undefined behavior.

- 4 For the facet codecvt_utf8_utf16:

- (4.1) — The facet shall convert between UTF-8 multibyte sequences and UTF-16 (one or two 16-bit codes) within the program.

- (4.2) — Endianness shall not affect how multibyte sequences are read or written.

- (4.3) — The multibyte sequences may be written as either a text or a binary file.

SEE ALSO: ISO/IEC 10646-1:1993.

## D.16 Deprecated convenience conversion interfaces [depr.conversions]

1 The header <codecvt> has the following additions:

```
namespace std {
template <class Codecvt, class Elem = wchar_t,
          class Wide_alloc = allocator<Elem>,
          class Byte_alloc = allocator<char>>
class wstring_convert;

template <class Codecvt, class Elem = wchar_t,
          class Tr = char_traits<Elem>>
class wbuffer_convert;
}
```

### D.16.1 Class template wstring_convert [depr.conversions.string]

1 Class template wstring_convert performs conversions between a wide string and a byte string. It lets you specify a code conversion facet (like class template codecvt) to perform the conversions, without affecting any streams or locales. [Example: If you want to use the code conversion facet codecvt_utf8 to output to cout a UTF-8 multibyte sequence corresponding to a wide string, but you don't want to alter the locale for cout, you can write something like:

```
wstring_convert<std::codecvt_utf8<wchar_t>> myconv;
std::string mbstring = myconv.to_bytes(L"Hello\n");
std::cout << mbstring;
```

— end example ]

```
namespace std {
template <class Codecvt, class Elem = wchar_t,
          class Wide_alloc = allocator<Elem>,
          class Byte_alloc = allocator<char>>
class wstring_convert {
public:
    using byte_string = basic_string<char, char_traits<Elem>, Byte_alloc>;
    using wide_string = basic_string<Elem, char_traits<Elem>, Wide_alloc>;
    using state_type = typename Codecvt::state_type;
    using int_type = typename wide_string::traits_type::int_type;

explicit wstring_convert(Codecvt* pvt = new Codecvt());
wstring_convert(Codecvt* pvt, state_type state);
explicit wstring_convert(const wstring_convert& byte_err,
                         const wide_string& wide_err = wide_string());
~wstring_convert();

wstring_convert(const wstring_convert&) = delete;
wstring_convert& operator=(const wstring_convert&) = delete;

wide_string from_bytes(char byte);
wide_string from_bytes(const char* ptr);
wide_string from_bytes(const byte_string& str);
wide_string from_bytes(const char* first, const char* last);

byte_string to_bytes(Elem wchar);
}
```
