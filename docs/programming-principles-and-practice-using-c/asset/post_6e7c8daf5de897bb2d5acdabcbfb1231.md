

- Whenever an object of type X is created, one of X's constructors is invoked.
- Whenever an object of type X is destroyed, X's destructor is invoked.

A destructor is called whenever an object of its class is destroyed; that happens when names go out of scope, the program terminates, or delete is used on a pointer to an object. A constructor (some appropriate constructor) is invoked whenever an object of its class is created; that happens when a variable is initialized, an object is created using new (except for built-in types), and whenever an object is copied.

But when does that happen? A good way to get a feel for that is to add print statements to constructors, assignment operations, and destructors and then just try. For example:

```
struct X { // simple test class
    int val;

    void out(const string& s)
    { cerr << s << ": " << val << "\n"; }

    X() { out("X()"); val = 0; } // default constructor
    X(int v) { out("X(int)"); val = v; }
    X(const X& a) { out("X(&a)"); val = a.val; } // copy constructor
    X& operator=(const X& a) // copy assignment
    { out("X::operator=()"); val = a.val; return *this; }
    ~X() { out("~X()"); } // destructor
};
```

Anything we do with this X will leave a trace that we can study. For example:

```
X glob(2); // a global variable

X copy(X a) { return a; }

X copy2(X a) { X aa = a; return aa; }

X& ref_to(X& a) { return a; }

X* make(int i) { X a(i); return new X(a); }

struct XX { X a; X b; };

int main()
{
    X loc(4); // local variable
    X loc2 = loc;
    loc = X(5);
}

loc2 = copy(loc);
loc2 = copy2(loc);
X loc3{};
X& r = ref_to(loc);
delete make(7);
delete make(8);
vector<X> v(4);
XX loc4;
X* p = new X(9); // an X on the free store
delete p;
X* pp = new X[5]; // an array of Xs on the free store
delete pp;
}
```

Try executing that.

### TRY THIS

We really mean it: do run this example and make sure you understand the result. If you do, you'll understand most of what there is to know about construction and destruction of objects.

Depending on the quality of your compiler, you may note some "missing copies" relating to our calls of copy() and copy2(). We (humans) can see that those functions do nothing: they just copy a value unmodified from input to output. If a compiler is smart enough to notice that, it is allowed to eliminate the calls to the copy constructor. In other words, a compiler is allowed to assume that a copy constructor copies and does nothing but copy. Some compilers are smart enough to eliminate many spurious copies.

Now consider: why should we bother with this "silly class X"? It's a bit like the finger exercises that musicians have to do. After doing them, other things – things that matter – become easier. Also, if you have problems with constructors and destructors, you can insert such print statements in constructors for your real classes to see that they work as intended. For larger programs, this exact kind of tracing becomes tedious, but similar techniques apply. For example, you can determine whether you have a memory leak by seeing if the number of constructions minus the number of destructions equals zero. Forgetting to define copy constructors and copy assignments for classes that allocate memory or hold pointers to objects is a common – and easily avoidable – source of problems.

If your problems get too big to handle by such simple means, you will have learned enough to be able to start using the professional tools for finding such problems; they are often referred to as "leak detectors." The ideal, of course, is not to leak memory by using techniques that avoid such leaks.

## 18.4 Access to vector elements

So far (§17.6), we have used set() and get() member functions to access elements. Such uses are verbose and ugly. We want our usual subscript notation: v[i]. The way to get that is to define a member function called operator[]. Here is our first (naive) try:

```
class vector {
    int sz;         // the size
    double* elem;   // a pointer to the elements
public:
    // ...
    double operator[](int n) { return elem[n]; } // return element
};
```

That looks good and especially it looks simple, but unfortunately it is too simple. Letting the subscript operator (operator[]()) return a value enables reading but not writing of elements:

```
vector v(10);
int x = v[2]; // fine
v[3] = x; // error: v[3] is not an lvalue
```

Here, v[i] is interpreted as a call v.operator[](i), and that call returns the value of v's element number i. For this overly naive vector, v[3] is a floating-point value, not a floating-point variable.

### TRY THIS

Make a version of this vector that is complete enough to compile and see what error message your compiler produces for v[3] = x;.

Our next try is to let operator[]() return a pointer to the appropriate element:

```
class vector {
    int sz;         // the size
    double* elem;   // a pointer to the elements
public:
    // ...
    double* operator[](int n) { return &elem[n]; } // return pointer
};
```

Given that definition, we can write

```
vector v(10);
for (int i = 0; i < v.size(); ++i) { // works, but still too ugly
    *v[i] = i;
    cout << *v[i];
}
```

Here, v[i] is interpreted as a call v.operator[](i), and that call returns a pointer to v's element number i. The problem is that we have to write * to dereference that pointer to get to the element. That's almost as bad as having to write set() and get(). Returning a reference from the subscript operator solves this problem:

```
class vector {
    // ...
    double& operator[](int n) { return elem[n]; } // return reference
};
```

Now we can write

```
vector v(10);
for (int i = 0; i < v.size(); ++i) { // works!
    v[i] = i; // v[i] returns a reference element i
    cout << v[i];
}
```

We have achieved the conventional notation: v[i] is interpreted as a call v.operator[](i), and that returns a reference to v's element number i.

### 18.4.1 Overloading on const

The operator[]() defined so far has a problem: it cannot be invoked for a const vector. For example:

```
void f(const vector& cv)
{
    double d = cv[1]; // error, but should be fine
    cv[1] = 2.0; // error (as it should be)
}
```

The reason is our vector::operator[]() could potentially change a vector. It doesn't, but the compiler doesn't know that because we "forgot" to tell it. The solution is to provide a version that is a const member function (see §9.7.4). That's easily done:

```
class vector {
    // ...
    double& operator[](int n); // for non-const vectors
    double operator[](int n) const; // for const vectors
};
```

We obviously couldn't return a double& from the const version, so we returned a double value. We could equally well have returned a const double&, but since a double is a small object there would be no point in returning a reference (§8.5.6) so we decided to pass it back by value. We can now write:

```
void ff(const vector& cv, vector& v)
{
    double d = cv[1]; // fine (uses the const [])
    cv[1] = 2.0; // error (uses the const [])
    double d = v[1]; // fine (uses the non-const [])
    v[1] = 2.0; // fine (uses the non-const [])
}
```

Since vectors are often passed by const reference, this const version of operator[]() is an essential addition.

## 18.5 Arrays

For a while, we have used array to refer to a sequence of objects allocated on the free store. We can also allocate arrays elsewhere as named variables. In fact, they are common

- As global variables (but global variables are most often a bad idea)
- As local variables (but arrays have serious limitations there)
- As function arguments (but an array doesn't know its own size)
- As class members (but member arrays can be hard to initialize).

Now, you might have detected that we have a not-so-subtle bias in favor of vectors over arrays. Use vector where you have a choice – and you have a choice in most contexts. However, arrays existed long before vectors and are roughly equivalent to what is offered in other languages (notably C), so you must know arrays, and know them well, to be able to cope with older code and with code written by people who don't appreciate the advantages of vector.

So, what is an array? How do we define an array? How do we use an array? An array is a homogeneous sequence of objects allocated in contiguous memory; that is, all elements of an array have the same type and there are no gaps between the objects of the sequence. The elements of an array are numbered from 0 upward. In a declaration, an array is indicated by “square brackets”:

```
const int max = 100;
int gai[max]; // a global array (of 100 ints); “lives forever”
```

