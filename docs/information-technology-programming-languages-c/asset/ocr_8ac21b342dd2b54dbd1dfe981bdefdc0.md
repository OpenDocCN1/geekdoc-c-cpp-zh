# 27.6.3.2 istreambuf_iterator constructors

For each istreambuf_iterator constructor in this section, an end-of-stream iterator is constructed if and only if the exposition-only member sbuf_ is initialized with a null pointer value.

+   1 constexpr istreambuf_iterator() noexcept;
+   2 Effects: Initializes sbuf_ with nullptr.
+   3 istreambuf_iterator(stream_type& s) noexcept;
+   4 Effects: Initializes sbuf_ with s.rdbuf().
+   5 istreambuf_iterator(stream_type* s) noexcept;
+   Effects: Initializes sbuf_ with s.
+   istreambuf_iterator(const proxy& p) noexcept;
+   Effects: Initializes sbuf_ with p.sbuf_.

# 27.6.3.3 istreambuf_iterator operations

```
charT operator*() const
```

+   1 Returns: The character obtained via the streambuf member sbuf_->sgetc().

```
istreambuf_iterator& operator++();
```

+   2 Effects: As if by sbuf_->sbumpc().
+   3 Returns: *this.

```
proxy operator++(int);
```

+   4 Returns: proxy(sbuf_->sbumpc(), sbuf_).

```
bool equal(const istreambuf_iterator& b) const;
```

+   5 Returns: true if and only if both iterators are at end-of-stream, or neither is at end-of-stream, regardless of what streambuf object they use.

```
template <class charT, class traits> bool operator==(const istreambuf_iterator<charT,traits>& a, const istreambuf_iterator<charT,traits>& b);
```

+   6 Returns: a.equal(b).

```
template <class charT, class traits> bool operator!=(const istreambuf_iterator<charT,traits>& a, const istreambuf_iterator<charT,traits>& b);
```

+   7 Returns: !a.equal(b).

# 27.6.4 Class template ostreambuf_iterator

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class ostreambuf_iterator {
public:
    using iterator_category = output_iterator_tag;
    using value_type = void;
```