# Chapter 19

```
```cpp
template<typename T>

Ptr Ptr<T>::operator++(int)

// increment and return a Ptr with the old value

{
// ... check that ptr+1 can be pointed to ...

Ptr<T> old {ptr,array,sz};

++ptr;

return old;
}
```
```

The pre-increment operator can return a reference to its object. The post-increment operator must make a new object to return.

Using Ptr, the example is equivalent to:

```
```cpp
void f3(T a)

// checked
{

T v[200];

Ptr<T> p(&v[0],v,200);

p.operator--(0); // suffix: p--

p.operator*() = a;

// run-time error: p out of range
```
```