# 15.4.2 Access through pointers

In addition to using the dereference operator * on a pointer, we can use the subscript operator []. For example:

```
double* p = new double[4]; // allocate 4 doubles on the free store
double x = *p; // read the (first) object pointed to by p
double y = p[0]; // read the 1st object pointed to by p
double z = p[2]; // read the 3rd object pointed to by p
```

Unsurprisingly, the subscript operator for a pointer counts from 0 just like vector's subscript operator, so p[2] refers to the third element; p[0] is the first element so p[0] means exactly the same as *p. The [] and * operators can also be used for writing:

```
*p = 7.7; // write to the (first) object pointed to by p
p[2] = 9.9; // write to the 3rd object pointed to by p
```

A pointer points to an object in memory. The “contents of” operator (also called the dereference operator) allows us to read and write the object pointed to by a pointer p:

```
double x = *p; // read the object pointed to by p
*p = 8.8; // write to the object pointed to by p
```

When applied to a pointer, the [] operator treats memory as a sequence of objects (of the type specified by the pointer declaration) with the first one pointed to by a pointer p:

```
double x = p[3]; // read the 4th object pointed to by p
p[3] = 4.4; // write to the 4th object pointed to by p
double y = p[0]; // p[0] is the same as *p
```

That's all: There is no checking, no implementation cleverness, just simple access to our computer's memory:

| p[0]: | p[1]: | p[2]: | p[3]: |
| :--- | :--- | :--- | :--- |
| 8.8 | | 9.9 | 4.4 |

This is exactly the simple and optimally efficient mechanism for accessing memory that we need to implement a vector.

We can have pointers to any object in memory. That includes object of class types, such as vectors. For example:

```
vector<int>* p = new vector<int>{7,8,9};
cout << p->size(); // access using ->
cout << (*p).size(); // access using .
```

We access a class member through a pointer using the -> operator. Alternatively, and equivalently, we can dereference the pointer (using operator *) and then use operator . (dot).