Two end-of-stream iterators are always equal. An end-of-stream iterator is not equal to a non-end-of-stream iterator. Two non-end-of-stream iterators are equal when they are constructed from the same stream.

```
namespace std {
template <class T, class charT = char, class traits = char_traits<charT>,
          class Distance = ptrdiff_t>
class istream_iterator:
public iterator<input_iterator_tag, T, Distance, const T*, const T&> {
public:
  typedef charT char_type;
  typedef traits traits_type;
  typedef basic_istream<charT,traits> istream_type;
  see below istream_iterator();
  istream_iterator(istream_type& s);
  istream_iterator(const istream_iterator& x) = default;
  ~istream_iterator() = default;
  const T& operator*() const;
  const T* operator->() const;
  istream_iterator<T,charT,traits,Distance>& operator++();
  istream_iterator<T,charT,traits,Distance> operator++(int);
private:
  basic_istream<charT,traits>* in_stream; // exposition only
  T value; // exposition only
};
template <class T, class charT, class traits, class Distance>
bool operator==(const istream_iterator<T,charT,traits,Distance>& x,
                const istream_iterator<T,charT,traits,Distance>& y);
template <class T, class charT, class traits, class Distance>
bool operator!=(const istream_iterator<T,charT,traits,Distance>& x,
                const istream_iterator<T,charT,traits,Distance>& y);
}
```

# 24.6.1.1 istream_iterator constructors and destructor

see below istream_iterator();

+   1 Effects: Constructs the end-of-stream iterator. If T is a literal type, then this constructor shall be a constexpr constructor.

+   2 Postcondition: in_stream == 0.

+   3 Effects: Initializes in_stream with &s. value may be initialized during construction or the first time it is referenced.

+   4 Postcondition: in_stream == &s.

+   5 Effects: Constructs a copy of x. If T is a literal type, then this constructor shall be a trivial copy constructor.

+   6 Postcondition: in_stream == x.in_stream.

'istream_iterator() = default;

§ 24.6.1.1