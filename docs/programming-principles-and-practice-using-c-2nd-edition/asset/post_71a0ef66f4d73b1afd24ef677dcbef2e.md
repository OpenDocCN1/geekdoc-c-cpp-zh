
## 18.3.1 Copy constructors

So, what do we do? We’ll do the obvious: provide a copy operation that copies the elements and make sure that this copy operation gets called when we initialize one vector with another.

Initialization of objects of a class is done by a constructor. So, we need a constructor that copies. Unsurprisingly, such a constructor is called a copy constructor. It is defined to take as its argument a reference to the object from which to copy. So, for class vector we need

```
vector(const vector&);
```

This constructor will be called when we try to initialize one vector with another. We pass by reference because we (obviously) don’t want to copy the argument of the constructor that defines copying. We pass by const reference because we don’t want to modify our argument (§8.5.6). So we refine vector like this:

```
class vector {
    int sz;
    double* elem;
public:
    vector(const vector&); // copy constructor: define copy
    // . . .
};
```

The copy constructor sets the number of elements (sz) and allocates memory for the elements (initializing elem) before copying element values from the argument vector:

```
vector::vector(const vector& arg)
// allocate elements, then initialize them by copying
:sz(arg.sz), elem(new double[arg.sz])
{
    copy(arg.elem,arg.elem+sz,elem); // std::copy(); see §B.5.2
}
```

Given this copy constructor, consider again our example:

```
vector v2 = v;
```

This definition will initialize v2 by a call of vector’s copy constructor with v as its argument. Again given a vector with three elements, we now get

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_666_0.png)

Given that, the destructor can do the right thing. Each set of elements is correctly freed. Obviously, the two vectors are now independent so that we can change the value of elements in v without affecting v2 and vice versa. For example:

```
v.set(1,99);        // set v[1] to 99
v2.set(0,88);       // set v2[0] to 88
cout << v.get(0) << ' ' << v2.get(1);
```

This will output 0. Instead of saying

```
vector v2 = v;
```

we could equally well have said

```
vector v2 (v);
```

When v (the initializer) and v2 (the variable being initialized) are of the same type and that type has copying conventionally defined, those two notations mean exactly the same thing and you can use whichever notation you like better.

## 18.3.2 Copy assignments

We handle copy construction (initialization), but we can also copy vectors by assignment. As with copy initialization, the default meaning of copy assignment is memberwise copy, so with vector as defined so far, assignment will cause a double deletion (exactly as shown for copy constructors in §18.3.1) plus a memory leak. For example:

```
void f2(int n)
{
    vector v(3);        // define a vector
    v.set(2,2,2);
    vector v2(4);
    v2 = v;             // assignment: what happens here?
}
```

We would like v2 to be a copy of v (and that's what the standard library vector does), but since we have said nothing about the meaning of assignment of our vector, the default assignment is used; that is, the assignment is a memberwise copy so that v2's sz and elem become identical to v's sz and elem, respectively. We can illustrate that like this:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_668_0.png)

When we leave f(20), we have the same disaster as we had when leaving f() in §18.3 before we added the copy constructor: the elements pointed to by both v and v2 are freed twice (using delete[]). In addition, we have leaked the memory initially allocated for v2’s 4 elements. We “forgot” to free those. The remedy for this copy assignment is fundamentally the same as the copy initialization (§18.3.1). We define an assignment that copies properly:

```
class vector {
    int sz;
    double* elem;
public:
    vector& operator=(const vector& ); // copy assignment
    // ...
};
```

```
vector& vector::operator=(const vector& a)
// make this vector a copy of a
{
    double* p = new double[a.sz]; // allocate new space
    copy(a.elem,a.elem+sz,p); // copy elements
    delete[] elem; // deallocate old space
    elem = p; // now we can reset elem
    sz = a.sz;
    return *this; // return a self-reference (see ...
}
```

Assignment is a bit more complicated than construction because we must deal with the old elements. Our basic strategy is to make a copy of the elements from the source vector:

```
double* p = new double[a.sz]; // allocate new space
copy(a.elem,a.elem+sz,p); // copy elements
```

Then we free the old elements from the target vector:

```
delete[] elem; // deallocate old space
```

Finally, we let elem point to the new elements:

```
elem = p;    // now we can reset elem
sz = a.sz;
```

We can represent the result graphically like this:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_669_0.png)

We now have a vector that doesn't leak memory and doesn't free (delete[] any memory twice.

When implementing the assignment, you could consider simplifying the code by freeing the memory for the old elements before creating the copy, but it is usually a very good idea not to throw away information before you know that you can replace it. Also, if you did that, strange things would happen if you assigned a vector to itself.

```
vector v(10);
v = v;    // self-assignment
```

Please check that our implementation handles that case correctly (if not with optimal efficiency).

## 18.3.3 Copy terminology

Copying is an issue in most programs and in most programming languages. The basic issue is whether you copy a pointer (or reference) or copy the information pointed to (refer to):

- Shallow copy copies only a pointer so that the two pointers now refer to the same object. That's what pointers and references do.
- Deep copy copies what a pointer points to so that the two pointers now refer to distinct objects. That's what vectors, strings, etc. do. We define copy constructors and copy assignments when we want deep copy for objects of our classes.

Here is an example of shallow copy:

```
int* p = new int(77);
int* q = p;         // copy the pointer p
*p = 88;            // change the value of the int pointed to by p and q
```

We can illustrate that like this:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_670_0.png)

In contrast, we can do a deep copy:

```
int* p = new int(77);
int* q = new int(*p); // allocate a new int, then copy the value pointed to by p
*p = 88;              // change the value of the int pointed to by p
```

We can illustrate that like this:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_670_1.png)

Using this terminology, we can say that the problem with our original vector was that it did a shallow copy, rather than copying the elements pointed to by its element pointer. Our improved vector, like the standard library vector, does a deep copy by allocating new space for the elements and copying their values. Types that provide shallow copy (like pointers and references) are said to have *pointer semantics* or *reference semantics* (they copy addresses). Types that provide deep copy (like string and vector) are said to have *value semantics* (they copy the values pointed to). From a user perspective, types with value semantics behave as if no pointers were involved – just values that can be copied. One way of thinking of types with value semantics is that they “work just like integers” as far as copying is concerned.

## 18.3.4 Moving

If a vector has a lot of elements, it can be expensive to copy. So, we should copy vectors only when we need to. Consider an example:

```
vector fill(istream& is)
{
vector res;
for (double x; is>>x; ) res.push_back(x);
return res;
}
```

```
void use()
{
vector vec = fill(cin);
// ... use vec
}
```

Here, we fill the local vector res from the input stream and return it to use(). Copying res out of fill() and into vec could be expensive. But why copy? We don't want a copy! We can never use the original (res) after the return. In fact, res is destroyed as part of the return from fill(). So how can we avoid the copy? Consider again how a vector is represented in memory:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_671_0.png)

We would like to "steal" the representation of res to use for vec. In other words, we would like vec to refer to the elements of res without any copy.

After moving res's element pointer and element count to vec, res holds no elements. We have successfully moved the value from res out of fill() to vec. Now, res can be destroyed (simply and efficiently) without any undesirable side effects:

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_671_1.png)

We have successfully moved 100,000 doubles out of fill() and into its caller at the cost of four single-word assignments.

How do we express such a move in C++ code? We define move operations to complement the copy operations:

```
class Vector {
int sz;
double* elem;
```
