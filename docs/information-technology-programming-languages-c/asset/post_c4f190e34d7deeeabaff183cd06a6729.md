
## 27.5.3.3.2 move_iterator::operator*

```
constexpr explicit move_iterator(Iterator i);
```

Effects: Constructs a move_iterator, initializing current with i.

```
template <class U> constexpr move_iterator(const move_iterator<U>& u);
```

Effects: Constructs a move_iterator, initializing current with u.base().

Requires: U shall be convertible to Iterator.

```
template <class U> constexpr move_iterator& operator=(const move_iterator<U>& u);
```

Effects: Assigns u.base() to current.

Requires: U shall be convertible to Iterator.

## 27.5.3.3.3 move_iterator conversion

```
constexpr Iterator base() const;
```

Returns: current.

## 27.5.3.3.4 move_iterator::operator*

```
constexpr reference operator*() const;
```

Returns: static_cast<reference>(*current).

## 27.5.3.3.5 move_iterator::operator->

```
constexpr pointer operator->() const;
```

Returns: current.

## 27.5.3.3.6 move_iterator::operator++

```
constexpr move_iterator& operator++();
```

Effects: As if by ++current.

Returns: *this.

```
constexpr move_iterator operator++(int);
```

Effects: As if by:

```
move_iterator tmp = *this;
++current;
return tmp;
```

## 27.5.3.3.7 move_iterator::operator--

```
constexpr move_iterator& operator--();
```

Effects: As if by --current.

Returns: *this.

```
constexpr move_iterator operator--(int);
```

Effects: As if by:

```
move_iterator tmp = *this;
--current;
return tmp;
```

## 27.5.3.3.8 move_iterator::operator+ [move.iter.op.+]

constexpr move_iterator operator+(difference_type n) const;
1 Returns: move_iterator(current + n).

## 27.5.3.3.9 move_iterator::operator+= [move.iter.op.+=]

constexpr move_iterator& operator+=(difference_type n);
1 Effects: As if by: current += n;
2 Returns: *this.

## 27.5.3.3.10 move_iterator::operator- [move.iter.op.-]

constexpr move_iterator operator-(difference_type n) const;
1 Returns: move_iterator(current - n).

## 27.5.3.3.11 move_iterator::operator-= [move.iter.op.-=]

constexpr move_iterator& operator-=(difference_type n);
1 Effects: As if by: current -= n;
2 Returns: *this.

## 27.5.3.3.12 move_iterator::operator[] [move.iter.op.index]

constexpr unspecified operator[](difference_type n) const;
1 Returns: std::move(current[n]).

## 27.5.3.3.13 move_iterator comparisons [move.iter.op.comp]

template <class Iterator1, class Iterator2>
constexpr bool operator==(const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
1 Returns: x.base() == y.base().

template <class Iterator1, class Iterator2>
constexpr bool operator!=(const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
2 Returns: !(x == y).

template <class Iterator1, class Iterator2>
constexpr bool operator<(const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
3 Returns: x.base() < y.base().

template <class Iterator1, class Iterator2>
constexpr bool operator>(const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
4 Returns: !(y < x).

template <class Iterator1, class Iterator2>
constexpr bool operator<=(const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
5 Returns: y < x.

template <class Iterator1, class Iterator2>
constexpr bool operator>=(const move_iterator<Iterator1>& x, const move_iterator<Iterator2>& y);
6 Returns: !(x < y).

## 27.5.3.3.14 move_iterator non-member functions

```
template <class Iterator1, class Iterator2>
constexpr auto operator-(
    const move_iterator<Iterator1>& x,
    const move_iterator<Iterator2>& y) -> decltype(x.base() - y.base());
```

- 1 Returns: x.base() - y.base().

```
template <class Iterator>
constexpr move_iterator<Iterator> operator+(
    typename move_iterator<Iterator>::difference_type n, const move_iterator<Iterator>& x);
```

- 2 Returns: x + n.

```
template <class Iterator>
constexpr move_iterator<Iterator> make_move_iterator(Iterator i);
```

- 3 Returns: move_iterator<Iterator>(i).

## 27.6 Stream iterators

To make it possible for algorithmic templates to work directly with input/output streams, appropriate iterator-like class templates are provided.

- 1 [Example:
partial_sum(istream_iterator<double, char>(cin),
    istream_iterator<double, char>(),
    ostream_iterator<double, char>(cout, "\n"));

reads a file containing floating-point numbers from cin, and prints the partial sums onto cout. — end example]

## 27.6.1 Class template istream_iterator

The class template istream_iterator is an input iterator (27.2.3) that reads (using operator>>) successive elements from the input stream for which it was constructed. After it is constructed, and every time ++ is used, the iterator reads and stores a value of T. If the iterator failed to read and store a value of T (fail() on the stream returns true), the iterator becomes equal to the end-of-stream iterator value. The constructor with no arguments istream_iterator() always constructs an end-of-stream input iterator object, which is the only legitimate iterator to be used for the end condition. The result of operator* on an end-of-stream iterator is not defined. For any other iterator value a const T& is returned. The result of operator-> on an end-of-stream iterator is not defined. For any other iterator value a const T* is returned. The behavior of a program that applies operator++ to an end-of-stream iterator is undefined. It is impossible to store things into istream iterators. The type T shall meet the DefaultConstructible, CopyConstructible, and CopyAssignable requirements.

- 2 Two end-of-stream iterators are always equal. An end-of-stream iterator is not equal to a non-end-of-stream iterator. Two non-end-of-stream iterators are equal when they are constructed from the same stream.

```
namespace std {
    template <class T, class charT = char, class traits = char_traits<charT>,
        class Distance = ptrdiff_t>
    class istream_iterator {
    public:
        using iterator_category = input_iterator_tag;
        using value_type = T;
        using difference_type = Distance;
        using pointer = const T*;
        using reference = const T&;
        using char_type = charT;
        using traits_type = traits;
        using istream_type = basic_istream<charT,traits>;

        constexpr istream_iterator();
        istream_iterator(istream_type& s);
        ~istream_iterator() = default;

        const T& operator*() const;
        const T* operator->() const;
        istream_iterator& operator++();
        istream_iterator operator++(int);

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

## 27.6.1.1 istream_iterator constructors and destructor [istream.iterator.cons]

constexpr istream_iterator();
1 Effects: Constructs the end-of-stream iterator. If is_trivially_default_constructible_v<T> is true, then this constructor is a constexpr constructor.
2 Postconditions: in_stream == 0.

istream_iterator(istream_type& s);
3 Effects: Initializes in_stream with addressof(s). value may be initialized during construction or the first time it is referenced.
4 Postconditions: in_stream == addressof(s).

istream_iterator(const istream_iterator& x) = default;
5 Effects: Constructs a copy of x. If is_trivially_copy_constructible_v<T> is true, then this constructor is a trivial copy constructor.
6 Postconditions: in_stream == x.in_stream.

~istream_iterator() = default;
7 Effects: The iterator is destroyed. If is_trivially_destructible_v<T> is true, then this destructor is a trivial destructor.

## 27.6.1.2 istream_iterator operations [istream.iterator.ops]

const T& operator*() const;
1 Returns: value.

const T* operator->() const;
2 Returns: addressof(operator*()).

istream_iterator& operator++();
3 Requires: in_stream != 0.
4 Effects: As if by: *in_stream >> value;
5 Returns: *this.

istream_iterator operator++(int);
6 Requires: in_stream != 0.
7 Effects: As if by:
istream_iterator tmp = *this;
*in_stream >> value;
return tmp;

template <class T, class charT, class traits, class Distance>
bool operator==(const istream_iterator<T,charT,traits,Distance>& x,
const istream_iterator<T,charT,traits,Distance>& y);
8 Returns: x.in_stream == y.in_stream;

template <class T, class charT, class traits, class Distance>
bool operator!=(const istream_iterator<T,charT,traits,Distance>& x,
const istream_iterator<T,charT,traits,Distance>& y);
9 Returns: !(x == y).

## 27.6.2 Class template ostream_iterator

ostream_iterator writes (using operator<<) successive elements onto the output stream from which it was constructed. If it was constructed with charT* as a constructor argument, this string, called a delimiter string, is written to the stream after every T is written. It is not possible to get a value out of the output iterator. Its only use is as an output iterator in situations like

```
while (first != last)
{ result++ = *first++; }
```

ostream_iterator is defined as:

```
namespace std {
template <class T, class charT = char, class traits = char_traits<charT>>
class ostream_iterator {
public:
using iterator_category = output_iterator_tag;
using value_type = void;
using difference_type = void;
using pointer = void;
using reference = void;
using char_type = charT;
using traits_type = traits;
using ostream_type = basic_ostream<charT,traits>;
ostream_iterator(ostream_type& s);
ostream_iterator(ostream_type& s, const charT* delimiter);
~ostream_iterator();
}
```
