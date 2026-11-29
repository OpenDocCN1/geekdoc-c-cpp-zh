corresponding element in the vector being assigned. However, if T::operator=() leaves its operands in valid states before it throws (as it should), the vector is still in a valid state – even if it wasn’t the state we would have preferred.

The standard-library vector assignment offers the (weaker) basic exception-safety guarantee of this last implementation – and its potential performance advantages. If you need an assignment ptg10564057

that leaves the vector unchanged if an exception is thrown, you must either use a library implementation that provides the strong guarantee or provide your own assignment operation. For example:

```
```cpp
template<class T, class A>

void safe_assign(vector<T,A>& a, const vector<T,A>& b)

// simple a = b

{
    vector<T,A> temp{b};
    // copy the elements of b into a temporar y
    swap(a,temp);
}
```
```

Alternatively, we could simply use call-by-value (§12.2):

```
```cpp
template<class T, class A>

void safe_assign(vector<T,A>& a, vector<T,A> b)

// simple a = b (note: b is passed by value)

{
```
```