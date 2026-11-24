+   - Shallow copy copies only a pointer so that the two pointers now refer to the same object. That's what pointers and references do.

+   - Deep copy copies what a pointer points to so that the two pointers now refer to distinct objects. That's what vectors, strings, etc. do. We define copy constructors and copy assignments when we want deep copy for objects of our classes.

Here is an example of shallow copy:

```
int* p = new int(77);
int* q = p; // copy the pointer p
*p = 88; // change the value of the int pointed to by p and q
```

We can illustrate that like this:

![](bbox=[0.35, 0.37, 0.62, 0.48])

In contrast, we can do a deep copy:

```
int* p = new int(77);
int* q = new int(*p); // allocate a new int, then copy the value pointed to by p
*p = 88; // change the value of the int pointed to by p
```

We can illustrate that like this:

![](bbox=[0.35, 0.63, 0.62, 0.72])

Using this terminology, we can say that the problem with our original vector was that it did a shallow copy, rather than copying the elements pointed to by its elem pointer. Our improved vector, like the standard library vector, does a deep copy by allocating new space for the elements and copying their values. Types that provide shallow copy (like pointers and references) are said to have pointer semantics or reference semantics (they copy addresses). Types that provide deep copy (like string and vector) are said to have value semantics (they copy the values pointed to). From a user perspective, types with value semantics behave as if no pointers were involved – just values that can be copied. One way of thinking of types with value semantics is that they “work just like integers” as far as copying is concerned.