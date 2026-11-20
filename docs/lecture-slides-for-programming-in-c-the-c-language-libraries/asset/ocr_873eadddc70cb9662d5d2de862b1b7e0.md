+   std::for_each applies given function/functor to each element in range specified by pair of iterators

+   definition of std::for_each would typically resemble:

```
template<class InputIterator, class Function>
Function for_each(InputIterator first,
InputIterator last, Function func) {
while (first != last) {
func(*first);
++first;
}
return move(func);
}
```