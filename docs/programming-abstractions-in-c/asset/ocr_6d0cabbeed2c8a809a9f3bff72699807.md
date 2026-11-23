# FIGURE 14-13 Implementation of the Vector class

```
/*
 * Implementation notes: Vector methods
 * The basic Vector methods are straightforward and should require
 * no detailed documentation.
 */
template <typename ValueType>
inline int Vector<ValueType>::size() {
   return count;
}

template <typename ValueType>
bool Vector<ValueType>::isEmpty() {
   return count == 0;
}

template <typename ValueType>
void Vector<ValueType>::clear() {
   count = 0;
}

template <typename ValueType>
ValueType Vector<ValueType>::get(int index) {
   if (index < 0 || index >= count) {
      error("get: index out of range");
   }
   return array[index];
}

template <typename ValueType>
void Vector<ValueType>::set(int index, ValueType elem) {
   if (index < 0 || index >= count) {
      error("set: index out of range");
   }
   array[index] = elem;
}

/*
 * Implementation notes: Vector selection
 * The following code implements traditional array selection using square
 * brackets for the index. To ensure that clients can assign to array
 * elements, this method uses an & to return the result by reference.
 */
template <typename ValueType>
ValueType & Vector<ValueType>::operator[](int index) {
   if (index < 0 || index >= count) {
      error("Vector selection index out of range");
   }
   return array[index];
}
```