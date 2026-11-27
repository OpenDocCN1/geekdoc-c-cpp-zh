
```
void operator%=(const valarray<T>&) const;
void operator*=(const valarray<T>&) const;
void operator/=(const valarray<T>&) const;
void operator&=(const valarray<T>&) const;
void operator|=(const valarray<T>&) const;
void operator^=(const valarray<T>&) const;
void operator<<=(const valarray<T>&) const;
void operator>>=(const valarray<T>&) const;

mask_array(const mask_array&);
~mask_array();
const mask_array& operator=(const mask_array&) const;
void operator=(const T&) const;

mask_array() = delete;        // as implied by declaring copy constructor above
};
}
```

1 This template is a helper template used by the mask subscript operator:

```
mask_array<T> valarray<T>::operator[] (const valarray<bool>&) .
```

2 It has reference semantics to a subset of an array specified by a boolean mask. Thus, the expression a[mask] = b; has the effect of assigning the elements of b to the masked elements in a (those for which the corresponding element in mask is true.)

### 26.7.8.2 mask_array assignment [mask.array.assign]

```
void operator=(const valarray<T>&) const;
const mask_array& operator=(const mask_array&) const;
```

1 These assignment operators have reference semantics, assigning the values of the argument array elements to selected elements of the valarray<T> object to which it refers.

### 26.7.8.3 mask_array compound assignment [mask.array.comp.assign]

```
void operator+=(const valarray<T>&) const;
void operator-=(const valarray<T>&) const;
void operator*=(const valarray<T>&) const;
void operator/=(const valarray<T>&) const;
void operator%=(const valarray<T>&) const;
void operator&=(const valarray<T>&) const;
void operator|=(const valarray<T>&) const;
void operator^=(const valarray<T>&) const;
void operator<<=(const valarray<T>&) const;
void operator>>=(const valarray<T>&) const;
```

1 These compound assignments have reference semantics, applying the indicated operation to the elements of the argument array and selected elements of the valarray<T> object to which the mask object refers.

### 26.7.8.4 mask_array fill function [mask.array.fill]

```
void operator=(const T&) const;
```

1 This function has reference semantics, assigning the value of its argument to the elements of the valarray<T> object to which the mask_array object refers.

## 26.7.9 Class template indirect_array [template.indirect.array]

### 26.7.9.1 Class template indirect_array overview [template.indirect.array.overview]

```
namespace std {
template<class T> class indirect_array {
public:
using value_type = T;

void operator=(const valarray<T>&) const;
void operator*=(const valarray<T>&) const;
void operator/=(const valarray<T>&) const;
void operator%=(const valarray<T>&) const;
void operator+=(const valarray<T>&) const;
void operator-=(const valarray<T>&) const;
void operator^=(const valarray<T>&) const;
void operator&=(const valarray<T>&) const;
void operator|=(const valarray<T>&) const;
void operator<<=(const valarray<T>&) const;
void operator>>=(const valarray<T>&) const;

indirect_array(const indirect_array&);
~indirect_array();
const indirect_array& operator=(const indirect_array&) const;
void operator=(const T&) const;

indirect_array() = delete; // as implied by declaring copy constructor above
};
}
```

- 1 This template is a helper template used by the indirect subscript operator
  indirect_array<T> valarray<T>::operator[] (const valarray<size_t>&).

- 2 It has reference semantics to a subset of an array specified by an indirect_array. Thus the expression
  a[indirect] = b; has the effect of assigning the elements of b to the elements in a whose indices
  appear in indirect.

### 26.7.9.2 indirect_array assignment [indirect.array.assign]

```
void operator=(const valarray<T>&) const;
const indirect_array& operator=(const indirect_array&) const;
```

- 1 These assignment operators have reference semantics, assigning the values of the argument array
  elements to selected elements of the valarray<T> object to which it refers.

- 2 If the indirect_array specifies an element in the valarray<T> object to which it refers more than
  once, the behavior is undefined.

- 3 [ Example:
  int addr[] = { 2, 3, 1, 4, 4 };
  valarray<size_t> indirect(addr, 5);
  valarray<double> a(0., 10), b(1., 5);
  a[indirect] = b;
  results in undefined behavior since element 4 is specified twice in the indirection. — end example]

### 26.7.9.3 indirect_array compound assignment [indirect.array.comp.assign]

```
void operator*=(const valarray<T>&) const;
```

```
void operator/=(const valarray<T>&) const;
void operator*=(const valarray<T>&) const;
void operator+=(const valarray<T>&) const;
void operator-=(const valarray<T>&) const;
void operator%=(const valarray<T>&) const;
void operator^=(const valarray<T>&) const;
void operator&=(const valarray<T>&) const;
void operator|=(const valarray<T>&) const;
void operator<<=(const valarray<T>&) const;
void operator>>=(const valarray<T>&) const;
```

1 These compound assignments have reference semantics, applying the indicated operation to the elements of the argument array and selected elements of the valarray<T> object to which the indirect_array object refers.

2 If the indirect_array specifies an element in the valarray<T> object to which it refers more than once, the behavior is undefined.

### 26.7.9.4 indirect_array fill function

```
void operator=(const T&) const;
```

1 This function has reference semantics, assigning the value of its argument to the elements of the valarray<T> object to which the indirect_array object refers.

## 26.7.10 valarray range access

1 In the begin and end function templates that follow, unspecified1 is a type that meets the requirements of a mutable random access iterator (24.2.7) and of a contiguous iterator (24.2.1) whose value_type is the template parameter T and whose reference type is T&. unspecified2 is a type that meets the requirements of a constant random access iterator (24.2.7) and of a contiguous iterator (24.2.1) whose value_type is the template parameter T and whose reference type is const T&.

2 The iterators returned by begin and end for an array are guaranteed to be valid until the member function resize(size_t, T) (26.7.2.8) is called for that array or until the lifetime of that array ends, whichever happens first.

```
template<class T> unspecified1 begin(valarray<T>& v);
template<class T> unspecified2 begin(const valarray<T>& v);
```

3 Returns: An iterator referencing the first value in the array.

```
template<class T> unspecified1 end(valarray<T>& v);
template<class T> unspecified2 end(const valarray<T>& v);
```

4 Returns: An iterator referencing one past the last value in the array.

## 26.8 Generalized numeric operations

### 26.8.1 Header <numeric> synopsis

```
namespace std {
template<class InputIterator, class T>
T accumulate(InputIterator first, InputIterator last, T init);
template<class InputIterator, class T, class BinaryOperation>
T accumulate(InputIterator first, InputIterator last, T init,
BinaryOperation binary_op);

template<class InputIterator>
typename iterator_traits<InputIterator>::value_type
reduce(InputIterator first, InputIterator last);
}

template<class InputIterator, class T>
T reduce(InputIterator first, InputIterator last, T init);
template<class InputIterator, class T, class BinaryOperation>
T reduce(InputIterator first, InputIterator last, T init,
         BinaryOperation binary_op);

template<class ExecutionPolicy, class InputIterator>
typename iterator_traits<InputIterator>::value_type
reduce(ExecutionPolicy&& exec, // see 25.4.5
       InputIterator first, InputIterator last);
template<class ExecutionPolicy, class InputIterator, class T>
T reduce(ExecutionPolicy&& exec, // see 25.4.5
         InputIterator first, InputIterator last, T init);
template<class ExecutionPolicy, class InputIterator, class T, class BinaryOperation>
T reduce(ExecutionPolicy&& exec, // see 25.4.5
         InputIterator first, InputIterator last, T init,
         BinaryOperation binary_op);

template<class InputIterator, class UnaryOperation, class T, class BinaryOperation>
T transform_reduce(InputIterator first, InputIterator last,
                   UnaryOperation unary_op, T init, BinaryOperation binary_op);
template<class ExecutionPolicy, class InputIterator,
         class UnaryOperation, class T, class BinaryOperation>
T transform_reduce(ExecutionPolicy&& exec, // see 25.4.5
                   InputIterator first, InputIterator last,
                   UnaryOperation unary_op, T init, BinaryOperation binary_op);

template <class InputIterator1, class InputIterator2, class T>
T inner_product(InputIterator1 first1, InputIterator1 last1,
                InputIterator2 first2, T init);
template <class InputIterator1, class InputIterator2, class T,
          class BinaryOperation1, class BinaryOperation2>
T inner_product(InputIterator1 first1, InputIterator1 last1,
                InputIterator2 first2, T init,
                BinaryOperation1 binary_op1,
                BinaryOperation2 binary_op2);

template <class ExecutionPolicy, class InputIterator1, class InputIterator2,
          class T>
T inner_product(ExecutionPolicy&& exec, // see 25.4.5
                InputIterator1 first1, InputIterator1 last1,
                InputIterator2 first2, T init);
template <class ExecutionPolicy, class InputIterator1, class InputIterator2,
          class T, class BinaryOperation1, class BinaryOperation2>
T inner_product(ExecutionPolicy&& exec, // see 25.4.5
                InputIterator1 first1, InputIterator1 last1,
                InputIterator2 first2, T init,
                BinaryOperation1 binary_op1,
                BinaryOperation2 binary_op2);

template <class InputIterator, class OutputIterator>
OutputIterator partial_sum(InputIterator first,
                           InputIterator last,
                           OutputIterator result);

template <class InputIterator, class OutputIterator, class BinaryOperation>
OutputIterator partial_sum(InputIterator first,
                           InputIterator last,
```
