```
```
iterator_traits<Iterator>::difference_type
iterator_traits<Iterator>::value_type
iterator_traits<Iterator>::iterator_category
```
```

be defined as the iterator's difference type, value type and iterator category, respectively. In addition, the types

```
```
iterator_traits<Iterator>::reference
iterator_traits<Iterator>::pointer
```
```

shall be defined as the iterator's reference and pointer types, that is, for an iterator object a, the same type as the type of *a and a->, respectively. In the case of an output iterator, the types

```
```
iterator_traits<Iterator>::difference_type
iterator_traits<Iterator>::value_type
iterator_traits<Iterator>::reference
iterator_traits<Iterator>::pointer
```
```

may be defined as void.

+   2 If Iterator has valid (17.8.2) member types difference_type, value_type, pointer, reference, and iterator_category, iterator_traits<Iterator> shall have the following as publicly accessible members:
+   ```
+   using difference_type = typename Iterator::difference_type;
+   using value_type = typename Iterator::value_type;
+   using pointer = typename Iterator::pointer;
+   using reference = typename Iterator::reference;
+   using iterator_category = typename Iterator::iterator_category;
+   ```
+   Otherwise, iterator_traits<Iterator> shall have no members by any of the above names.

+   3 It is specialized for pointers as
+   ```
+   namespace std {
+   template<class T> struct iterator_traits<T*> {
+   using difference_type = ptrdiff_t;
+   using value_type = T;
+   using pointer = T*;
+   using reference = T&;
+   using iterator_category = random_access_iterator_tag;
+   };
+   }
+   ```
+   and for pointers to const as
+   ```
+   namespace std {
+   template<class T> struct iterator_traits<const T*> {
+   using difference_type = ptrdiff_t;
+   using value_type = T;
+   using pointer = const T*;
+   using reference = const T&;
+   using iterator_category = random_access_iterator_tag;
+   };
+   }
+   ```

+   4 [Example: To implement a generic reverse function, a C++ program can do the following:
+   ```
+   template <class BidirectionalIterator>
+   void reverse(BidirectionalIterator first, BidirectionalIterator last) {
+   typename iterator_traits<BidirectionalIterator>::difference_type n =
+   distance(first, last);
+   ```