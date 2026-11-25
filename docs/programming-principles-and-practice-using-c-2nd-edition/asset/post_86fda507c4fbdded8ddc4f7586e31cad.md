
memory is potentially available for other uses; it is “free.” We can illustrate that graphically:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_625_0.png)

The C++ language makes this “free store” (also called the heap) available through an operator called new. For example:

```
double* p = new double[4]; // allocate 4 doubles on the free store
```

This asks the C++ run-time system to allocate four doubles on the free store and return a pointer to the first double to us. We use that pointer to initialize our pointer variable p. We can represent this graphically:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_625_1.png)

The new operator returns a pointer to the object it creates. If it created several objects (an array), it returns a pointer to the first of those objects. If that object is of type X, the pointer returned by new is of type X*. For example:

```
char* q = new double[4]; // error: double* assigned to char*
```

That new returns a pointer to a double and a double isn’t a char, so we should not (and cannot) assign it to the pointer to char variable q.

### 17.4.1 Free-store allocation

We request memory to be allocated on the free store by the new operator:

- The new operator returns a pointer to the allocated memory.
- A pointer value is the address of the first byte of the memory.
- A pointer points to an object of a specified type.
- A pointer does not know how many elements it points to.

The new operator can allocate individual elements or sequences (arrays) of elements. For example:

```
int* pi = new int;        // allocate one int
int* qi = new int[4];     // allocate 4 ints (an array of 4 ints)

double* pd = new double;  // allocate one double
double* qd = new double[n]; // allocate n doubles (an array of n doubles)
```

Note that the number of objects allocated can be a variable. That's important because that allows us to select how many objects we allocate at run time. If n is 2, we get

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_626_0.png)

Pointers to objects of different types are different types. For example:

```
pi = pd;    // error: can't assign a double* to an int*
pd = pi;    // error: can't assign an int* to a double*
```

Why not? After all, we can assign an int to a double and a double to an int. The reason is the [] operator. It relies on the size of the element type to figure out where to find an element. For example, qi[2] is two int sizes further on in memory than qi[0], and qd[2] is two double sizes further on in memory than qd[0]. If the size of an int is different from the size of double, as it is on many computers, we could get some rather strange results if we allowed qi to point to the memory allocated for qd.

That’s the “practical explanation.” The theoretical explanation is simply “Allowing assignment of pointers to different types would allow type errors.”

### 17.4.2 Access through pointers

In addition to using the dereference operator * on a pointer, we can use the subscript operator []. For example:

```
double* p = new double[4]; // allocate 4 doubles on the free store
double x = *p; // read the (first) object pointed to by p
double y = p[2]; // read the 3rd object pointed to by p
```

Unsurprisingly, the subscript operator counts from 0 just like vector’s subscript operator. So p[2] refers to the third element; p[0] is the first element so p[0] means exactly the same as *p. The [ ] and * operators can also be used for writing:

```
*p = 7.7; // write to the (first) object pointed to by p
p[2] = 9.9; // write to the 3rd object pointed to by p
```

A pointer points to an object in memory. The “contents of” operator (also called the dereference operator) allows us to read and write the object pointed to by a pointer p:

```
double x = *p; // read the object pointed to by p
*p = 8.8; // write to the object pointed to by p
```

When applied to a pointer, the [ ] operator treats memory as a sequence of objects (of the type specified by the pointer declaration) with the first one pointed to by a pointer p:

```
double x = p[3]; // read the 4th object pointed to by p
p[3] = 4.4; // write to the 4th object pointed to by p
double y = p[0]; // p[0] is the same as *p
```

That’s all. There is no checking, no implementation cleverness, just simple access to our computer’s memory:

| p[0]: | p[1]: | p[2]: | p[3]: |
| :--- | :--- | :--- | :--- |
| 8.8 | | 9.9 | 4.4 |

This is exactly the simple and optimally efficient mechanism for accessing memory that we need to implement a vector.

### 17.4.3 Ranges

The major problem with pointers is that a pointer doesn’t “know” how many elements it points to. Consider:

```
double* pd = new double[3];
pd[2] = 2.2;
pd[4] = 4.4;
pd[-3] = -3.3;
```

Does pd have a third element pd[2]? Does it have a fifth element pd[4]? If we look at the definition of pd, we find that the answers are yes and no, respectively. However, the compiler doesn't know that; it does not keep track of pointer values. Our code will simply access memory as if we had allocated enough memory. It will even access pd[-3] as if location three doubles before what pd points to was part of our allocation:

| pd[-3]: | pd[-2]: | pd[-1]: | pd[0]: | pd[1]: | pd[2]: | pd[3]: | pd[4]: |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| -3.3 | | | | | 2.2 | | 4.4 |

We have no idea what the memory locations marked pd[-3] and pd[4] are used for. However, we do know that they weren't meant to be used as part of our array of three doubles pointed to by pd. Most likely, they are parts of other objects and we just scribbled all over those. That's not a good idea. In fact, it is typically a disastrously poor idea: “disastrous” as in “My program crashes mysteriously” or “My program gives wrong output.” Try saying that aloud; it doesn't sound nice at all. We'll go a long way to avoid that. Out-of-range access is particularly nasty because apparently unrelated parts of a program are affected. An out-of-range read gives us a “random” value that may depend on some completely unrelated computation. An out-of-range write can put some object into an “impossible” state or simply give it a totally unexpected and wrong value. Such writes typically aren't noticed until long after they occurred, so they are particularly hard to find. Worse still: run a program with an out-of-range error twice with slightly different input and it may give different results. Bugs of this kind (“transient bugs”) are some of the most difficult bugs to find.

We have to ensure that such out-of-range access doesn't happen. One of the reasons we use vector rather than directly using memory allocated by new is that a vector knows its size so that it (or we) can easily prevent out-of-range access.

One thing that can make it hard to prevent out-of-range access is that we can assign one double* to another double* independently of how many objects each points to. A pointer really doesn't know how many objects it points to.

For example:

```
double* p = new double;        // allocate a double
double* q = new double[1000];  // allocate 1000 doubles

q[700] = 7.7;                  // fine
q = p;                         // let q point to the same as p
double d = q[700];             // out-of-range access!
```

Here, in just three lines of code, q[700] refers to two different memory locations, and the last use is an out-of-range access and a likely disaster.

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_629_0.png)

By now, we hope that you are asking, “But why can’t pointers remember the size?” Obviously, we could design a “pointer” that did exactly that – a vector is almost that, and if you look through the C++ literature and libraries, you’ll find many “smart pointers” that compensate for weaknesses of the low-level built-in pointers. However, somewhere we need to reach the hardware level and understand how objects are addressed – and a machine address does not “know” what it addresses. Also, understanding pointers is essential for understanding lots of real-world code.

### 17.4.4 Initialization

As ever, we would like to ensure that an object has been given a value before we use it; that is, we want to be sure that our pointers are initialized and also that the objects they point to have been initialized. Consider:

```
double* p0;                    // uninitialized: likely trouble
double* p1 = new double;       // get (allocate) an uninitialized double
double* p2 = new double(5.5);  // get a double initialized to 5.5
double* p3 = new double[5];    // get (allocate) 5 uninitialized doubles
```

Obviously, declaring p0 without initializing it is asking for trouble. Consider:

```
*p0 = 7.0;
```
