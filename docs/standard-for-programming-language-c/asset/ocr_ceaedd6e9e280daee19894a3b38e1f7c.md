```
inline namespace literals {
inline namespace string_literals {
// 21.3.6, suffix for basic_string literals
string operator "" s(const char* str, size_t len);
u16string operator "" s(const char16_t* str, size_t len);
u32string operator "" s(const char32_t* str, size_t len);
wstring operator "" s(const wchar_t* str, size_t len);
}
}
```

# 21.3.2 Class template basic_string [basic.string]

1 The class template basic_string describes objects that can store a sequence consisting of a varying number of arbitrary char-like objects with the first element of the sequence at position zero. Such a sequence is also called a "string" if the type of the char-like objects that it holds is clear from context. In the rest of this Clause, the type of the char-like objects held in a basic_string object is designated by charT.

2 The member functions of basic_string use an object of the Allocator class passed as a template parameter to allocate and free storage for the contained char-like objects.225)

3 A basic_string is a contiguous container (23.2.1).

4 In all cases, size() <= capacity().

5 The functions described in this Clause can report two kinds of errors, each associated with an exception type:

+   - (5.1) — a length error is associated with exceptions of type length_error (19.2.5);
+   - (5.2) — an out-of-range error is associated with exceptions of type out_of_range (19.2.6).

```
namespace std {
template<class charT, class traits = char_traits<charT>, class Allocator = allocator<charT>> class basic_string {
public:
// types:
using traits_type = traits;
using value_type = typename traits::char_type;
using allocator_type = Allocator;
using size_type = typename allocator_traits<Allocator>::size_type;
using difference_type = typename allocator_traits<Allocator>::difference_type;
using pointer = typename allocator_traits<Allocator>::pointer;
using const_pointer = typename allocator_traits<Allocator>::const_pointer;
using reference = value_type&;
using const_reference = const value_type&;

// 21.3.2
using iterator = implementation-defined; // see 23.2
using const_iterator = implementation-defined; // see 23.2
using reverse_iterator = std::reverse_iterator<iterator>;
using const_reverse_iterator = std::reverse_iterator<const_iterator>;
static const size_type npos = -1;
```

```
// 21.3.2.2, construct/copy/destroy
basic_string() noexcept(noexcept(Allocator())) : basic_string(Allocator()) {}
explicit basic_string(const Allocator& a) noexcept;
basic_string(const basic_string& str);
```