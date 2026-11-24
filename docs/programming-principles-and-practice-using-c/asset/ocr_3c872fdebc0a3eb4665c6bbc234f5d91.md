Similarly, vector<T,A>::resize() is not too difficult:

```
template<class T, class A>
void vector<T,A>::resize(int newsize, T val = T())
{
    reserve(newsize);
    for (int i = sz; i < newsize; ++i) alloc.construct(&elem[i], val); // construct
    for (int i = newsize; i < sz; ++i) alloc.destroy(&elem[i]); // destroy
    sz = newsize;
}
```

Note that because some types do not have a default constructor, we again provide the option to supply a value to be used as an initial value for new elements.

The other new thing here is the destruction of “surplus elements” in the case where we are resizing to a smaller vector. Think of the destructor as turning a typed object into “raw memory.”

“Messing with allocators” is pretty advanced stuff, and tricky. Leave it alone until you are ready to become an expert.

# 19.4 Range checking and exceptions

We look at our vector so far and find (with horror?) that access isn’t range checked. The implementation of operator[] is simply

```
template<class T, class A> T& vector<T,A>::operator[](int n)
{
    return elem[n];
}
```

So, consider:

```
vector<int> v(100);
v[-200] = v[200]; // oops!
int i;
cin >> i;
v[i] = 999; // maul an arbitrary memory location
```

This code compiles and runs, accessing memory not owned by our vector. This could mean big trouble! In a real program, such code is unacceptable. Let’s try to improve our vector to deal with this problem. The simplest approach would be to add a checked access operation, called at():