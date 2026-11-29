```
{
a.elem = a.space = a.last = nullptr; // no longer owns any memor y
}
```

```
template<class T, class A>
vector_base<T,A>::& vector_base<T,A>::operator=(vector_base&& a)
{
swap(*this,a);
return *this;
}
```

# 380 Exception Handling

# Chapter 13

This definition of the move assignment uses swap() to transfer ownership of any memory allocated for elements. There are no objects of type T to destroy: vector_base deals with memory and leaves concerns about objects of type T to vector.

Given vector_base, vector can be defined like this:

```
template<class T, class A = allocator<T>> >
class vector {
vector_base<T,A> vb;
// the data is here
void destroy_elements();
```