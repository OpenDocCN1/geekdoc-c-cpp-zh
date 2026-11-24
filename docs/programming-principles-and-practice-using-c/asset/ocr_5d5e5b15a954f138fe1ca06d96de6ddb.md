```
struct out_of_range { /* ... */ }; // class used to report range access errors
```

```
template<class T, class A = allocator<T> > class vector {
  // ...
  T& at(int n); // checked access
  const T& at(int n) const; // checked access
  // ...
  T& operator[](int n); // unchecked access
  const T& operator[](int n) const; // unchecked access
  // ...
};
```

```
template<class T, class A > T& vector<T,A>::at(int n)
{
  if (n<0 || size()<=n) throw out_of_range();
  return elem[n];
}
```

```
template<class T, class A > T& vector<T,A>::operator[](int n) // as before
{
  return elem[n];
}
```

Given that, we could write

```
void print_some(vector<int>& v)
{
  int i = -1;
  cin >> i;
  while(i!=-1) try {
    cout << "v[" << i << "]==" << v.at(i) << "\n";
  }
  catch(out_of_range) {
    cout << "bad index: " << i << "\n";
  }
}
```

Here, we use at() to get range-checked access and we catch out_of_range in case of an illegal access.

The general idea is to use subscribing with [] when we know that we have a valid index and at() when we might have an out-of-range index.