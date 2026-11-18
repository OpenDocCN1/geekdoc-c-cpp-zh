
```cpp
typename iterator_traits<BidirectionalIterator>::value_type
 tmp = *first;
 *first++ = *--last;
 *last = tmp;
 n -= 2;
 }
```

— end example

## 24.4.2 Basic iterator [iterator.basic]

1 The iterator template may be used as a base class to ease the definition of required types for new iterators.

```cpp
namespace std {
 template<class Category, class T, class Distance = ptrdiff_t,
 class Pointer = T*, class Reference = T&>
 struct iterator {
 typedef T value_type;
 typedef Distance difference_type;
 typedef Pointer pointer;
 typedef Reference reference;
 typedef Category iterator_category;
 };
}
```

## 24.4.3 Standard iterator tags [std.iterator.tags]

1 It is often desirable for a function template specialization to find out what is the most specific category of its iterator argument, so that the function can select the most efficient algorithm at compile time. To facilitate this, the library introduces category_tag classes which are used as compile time tags for algorithm selection. They are: input_iterator_tag, output_iterator_tag, forward_iterator_tag, bidirectional_iterator_tag and random_access_iterator_tag. For every iterator of type Iterator, iterator_traits<Iterator>::iterator_category shall be defined to be the most specific category tag that describes the iterator's behavior.

```cpp
namespace std {
 struct input_iterator_tag {};
 struct output_iterator_tag {};
 struct forward_iterator_tag: public input_iterator_tag {};
 struct bidirectional_iterator_tag: public forward_iterator_tag {};
 struct random_access_iterator_tag: public bidirectional_iterator_tag {};
 }
```

2 [Example: For a program-defined iterator BinaryTreeIterator, it could be included into the bidirectional iterator category by specializing the iterator_traits template:

```cpp
template<class T> struct iterator_traits<BinaryTreeIterator<T>> {
 typedef ptrdiff_t difference_type;
 typedef T value_type;
 typedef T* pointer;
 typedef T& reference;
 typedef bidirectional_iterator_tag iterator_category;
};
```

Typically, however, it would be easier to derive BinaryTreeIterator<T> from iterator<bidirectional_iterator_tag,T,ptrdiff_t,T*,T&>. — end example]

3 [Example: If evolve() is well defined for bidirectional iterators, but can be implemented more efficiently for random access iterators, then the implementation is as follows:

```cpp
template <class BidirectionalIterator>
inline void
evolve(BidirectionalIterator first, BidirectionalIterator last) {
    evolve(first, last,
    typename iterator_traits<BidirectionalIterator>::iterator_category()));
}
```

```cpp
template <class BidirectionalIterator>
void evolve(BidirectionalIterator first, BidirectionalIterator last,
bidirectional_iterator_tag) {
// more generic, but less efficient algorithm
}
```

```cpp
template <class RandomAccessIterator>
void evolve(RandomAccessIterator first, RandomAccessIterator last,
random_access_iterator_tag) {
// more efficient, but less generic algorithm
}
```

— end example]

4 [Example: If a C++ program wants to define a bidirectional iterator for some data structure containing double and such that it works on a large memory model of the implementation, it can do so with:

```cpp
class MyIterator :
public iterator<bidirectional_iterator_tag, double, long, double*, double&> {
// code implementing ++, etc.
};
```

5 Then there is no need to specialize the iterator_traits template. — end example]

## 24.4.4 Iterator operations [iterator.operations]

1 Since only random access iterators provide + and - operators, the library provides two function templates advance and distance. These function templates use + and - for random access iterators (and are, therefore, constant time for them); for input, forward and bidirectional iterators they use ++ to provide linear time implementations.

```cpp
template <class InputIterator, class Distance>
void advance(InputIterator& i, Distance n);
```

- 2 Requires: n shall be negative only for bidirectional and random access iterators.

- 3 Effects: Increments (or decrements for negative n) iterator reference i by n.

```cpp
template <class InputIterator>
typename iterator_traits<InputIterator>::difference_type
distance(InputIterator first, InputIterator last);
```

- 4 Effects: If InputIterator meets the requirements of random access iterator, returns (last - first); otherwise, returns the number of increments needed to get from first to last.

Requires: If InputIterator meets the requirements of random access iterator, last shall be reachable from first or first shall be reachable from last; otherwise, last shall be reachable from first.

```cpp
template <class ForwardIterator>
ForwardIterator next(ForwardIterator x,
typename std::iterator_traits<ForwardIterator>::difference_type n = 1);
```

Effects: Equivalent to advance(x, n); return x;

```cpp
template <class BidirectionalIterator>
BidirectionalIterator prev(BidirectionalIterator x,
typename std::iterator_traits<BidirectionalIterator>::difference_type n = 1);
```

Effects: Equivalent to advance(x, -n); return x;

## 24.5 Iterator adaptors

### 24.5.1 Reverse iterators

Class template reverse_iterator is an iterator adaptor that iterates from the end of the sequence defined by its underlying iterator to the beginning of that sequence. The fundamental relation between a reverse iterator and its corresponding iterator i is established by the identity: &*(reverse_iterator(i)) == &*(i - 1).

### 24.5.1.1 Class template reverse_iterator

```cpp
namespace std {
 template <class Iterator>
 class reverse_iterator : public
 iterator<typename Iterator::iterator_category,
 typename iterator_traits<Iterator>::value_type,
 typename iterator_traits<Iterator>::difference_type,
 typename iterator_traits<Iterator>::pointer,
 typename iterator_traits<Iterator>::reference> {
 public:
 typedef Iterator
 iterator_type;
 typedef typename iterator_traits<Iterator>::difference_type difference_type;
 typedef typename iterator_traits<Iterator>::reference reference;
 typedef typename iterator_traits<Iterator>::pointer pointer;

 reverse_iterator();
 explicit reverse_iterator(Iterator x);
 template <class U> reverse_iterator(const reverse_iterator<U>& u);
 template <class U> reverse_iterator& operator=(const reverse_iterator<U>& u);

 Iterator base() const; // explicit
 reference operator*() const;
 pointer operator->() const;

 reverse_iterator& operator++();
 reverse_iterator operator++(int);
 reverse_iterator& operator--();
 reverse_iterator operator--(int);

 reverse_iterator operator+ (difference_type n) const;
 reverse_iterator& operator+=(difference_type n);
 reverse_iterator operator- (difference_type n) const;
 reverse_iterator& operator-=(difference_type n);
 unspecified operator [](difference_type n) const;
 protected:
 Iterator current;
 private:
 Iterator deref_tmp; // exposition only
 };
 template <class Iterator1, class Iterator2>
 bool operator==(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 bool operator!=(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 bool operator<(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 bool operator<=(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 bool operator>(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 bool operator>=(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y);
 template <class Iterator1, class Iterator2>
 auto operator-(
 const reverse_iterator<Iterator1>& x,
 const reverse_iterator<Iterator2>& y) -> decltype(y.current - x.current);
 template <class Iterator>
 reverse_iterator<Iterator> operator+(
 typename reverse_iterator<Iterator>::difference_type n,
 const reverse_iterator<Iterator>& x);
 }
```

### 24.5.1.2 reverse_iterator requirements

- 1 The template parameter Iterator shall meet all the requirements of a Bidirectional Iterator (24.2.6).

- 2 Additionally, Iterator shall meet the requirements of a Random Access Iterator (24.2.7) if any of the members operator+ (24.5.1.3.8), operator- (24.5.1.3.10), operator+= (24.5.1.3.9), operator-= (24.5.1.3.11), operator[] (24.5.1.3.12), or the global operators operator< (24.5.1.3.14), operator> (24.5.1.3.16), operator<= (24.5.1.3.18), operator>= (24.5.1.3.17), operator- (24.5.1.3.19) or operator+ (24.5.1.3.20), is
