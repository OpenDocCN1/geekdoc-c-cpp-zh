
```cpp
try {
    if (x)
        p[x] = v.at(x); // subscripting may throw
    // ...
}
catch (...) { // catch every exception
    delete[] p; // release memory
    throw; // re-throw the exception
}
// ...
delete[] p; // release memory
```

This solves the problem at the cost of some added code. In other words, this solution is ugly; worse, it doesn't generalize well. Consider acquiring more resources:

```cpp
void suspicious(int s)
{
    int* p = new T[s];
    // ...
    int* q = new T[s];
    // ...
    delete[] p;
    // ...
    delete[] q;
}
```

The try-catch technique works for this example also, but we will need several try-blocks, and the code is repetitive and ugly. We don't like repetitive and ugly code because “repetitive” translates into code that is a maintenance hazard, and “ugly” translates into code that is hard to get right, hard to read, and a maintenance hazard. In particular, if we try to handle resource leaks with try-catch, we have to remember to use try-catch consistently. That's not a good idea. Experience shows that we sometimes forget. It is easy to forget to release a resource; just ask any librarian! Release must be implicit and guaranteed.

Having a lot of try-blocks is a sign of poor design and an indicator of likely problems with error handling. We must – and can – do better.

> > TRY THIS
> > Add try-blocks to this last example to ensure that all resources are properly released
> > in all cases where an exception might be thrown.

We use the new/delete example just because it's easy to understand and experiment with. However, most examples of resource leaks are less easy to spot. Consider an old-style example that can still be found in many programs:

```cpp
void old_style()
{
    FILE* output = fopen("myfile","r");      // acquire
    fprintf(output,"Hello, old world!\n");   // print to file
    // ...
    fclose(output);
}
```

Here we use the (C and C++) standard-library functions fopen() and fclose() to open and close a file. Again, it is easy for code in the ... part to exit the function without closing the file. If so, the output buffer may never be flushed, leaving us without a hint of why no output was produced.

## 18.4.2 Resource acquisition is initialization

Fortunately, we don't need to plaster our code with complicated try ... catch statements to deal with potential resource leaks. Consider a combination of suspicious() and old_style():

```cpp
void user(int s)
{
    vector<T> p(s);
    vector<T> q(s);
    ifstream in ("myfile");
    // ...
}
```

This is better. More importantly, it is obviously better. The resources (here, free-store memory and a file handle) are acquired by constructors and released by the matching destructors. We actually solved this particular “exception problem” when we solved the memory leak problems for vectors. The solution is general: it applies to all kinds of resources: acquire a resource in the constructor for some object that manages it and releases it again in the matching destructor. Examples of resources that are usually best dealt with in this way include character strings, database transactions, locks, sockets, and I/O buffers (iostream`s do it for you). This technique is usually referred to by the awkward phrase “Resource Acquisition Is Initialization,” abbreviated to RAII.

Consider the example above. Whichever way we leave user(), the destructors for p, q, and in are invoked appropriately. This general rule holds: when the thread of execution leaves a scope, the destructors for every fully constructed and sub-object are invoked. An object is considered constructed when its constructor completes. Exploring the detailed implications of those two statements might cause a headache, but they simply mean that constructors and destructors are invoked as needed.

In particular, use vector rather than explicit new and delete when you need a nonconstant amount of storage within a scope.

Finally, consider an artificial example concocted to test error handling:

```cpp
void test()
{
    string name;
    cin>>name;
    ifstream in {name};            // §9.3
    if (!in)
        error("couldn't open ",name);

    vector<string> v {"hello"};
    for (string s; in>>s;)
        v.push_back(s);
    v[3] += "odd";

    Simple_window win;             // Chapter 10
    auto ps = make_unique<Shape>(read_shape(cin));   // §18.5.2, §12.2
    Smiley_face face {Point{0,0},20};
    win.attach(face);
    // ...
}
```

Real-world code can be far more complex than that:

- Imagine what it would take to re-write this test() with types that did not have destructor.
- Imagine what it would take to re-write this test() and catch and correctly report all possible errors without using exceptions.

Note that we didn't rely on exceptions when opening the file. We could have done so, but there is nothing exceptional about not being able to open a file, so we dealt with that possibility locally.

## 18.4.3 Resource-management guarantees

When we leave a function – or just a scope – what kinds of guarantees can we offer to make resource management comprehensible? To be able to think rationally about such problems, consider these basic concepts:

- The basic guarantee: A function either succeeds or throws an exception without having leaked any resources. All code that is part of a program that we expect to recover from an exception throw (or any other form of error affecting resources) should provide the basic guarantee. All standard-library code provides the basic guarantee.
- The strong guarantee: A function provides the basic guarantee and also ensures that all observable values (all values not local to the function) are the same after failure as they were when we called the function. The strong guarantee is the ideal when we write a function: either the function succeeded at doing everything it was asked to do or else nothing happened except that an exception was thrown to indicate failure.
- The no-throw guarantee: Unless we could do simple operations without any risk of failing or throwing an exception, we would not be able to write code to meet the basic guarantee or the strong guarantee. Fortunately, essentially all built-in facilities in the C++ language provide the no-throw guarantee: they simply can't throw. To avoid throwing, simply avoid throw itself, new, and dynamic_cast of reference types. The main danger is a simple return that leaves a required resource unreleased.

The basic guarantee and the strong guarantee are most useful for thinking about correctness of programs. RAII is essential for implementing code written according to those ideals simply and with high performance.

## 18.4.4 RAII for Vector

As an example of resource management, let’s look at how we can provide guarantees for **Vector** assignment. As we saw in §17.8, the key to memory management and element initialization for **Vector** is the `reserve()` operation, so we must start there. That `reserve()` was written without thought about exceptions. However, the call to allocate more memory may fail (throwing an exception) and so might the move of the elements into the newly allocated space. Ouch! We could try adding a try-block, but in that direction lies complexity (§18.4.1). A better solution is to step back and realize that “memory for a **Vector**” is a resource; that is, we can define a class `Vector_rep` to represent the fundamental concept we have been using all the time, the picture with the three elements defining a **Vector**’s memory use:

![](img/6af7720f6819df1efc73b9c641320024_546_0.png)

In code, that is (after adding the allocator for completeness):

```cpp
template<typename T, typename A = allocator<T>>
struct Vector_rep {
    A alloc;        // allocator
    int sz;         // number of elements
    T* elem;        // start of allocation
    int space;      // amount of allocated space

    Vector_rep(const A& a, int n)
        : alloc{ a }, sz{ n }, elem{ alloc.allocate(n) }, space{ n } {}
    ~Vector_rep() { alloc.deallocate(elem, space); }
};
```

That `Vector_rep` deals with memory rather than (typed) objects. Our `Vector` implementation can use that to hold objects of the desired element type. Basically, `Vector` (dealing with typed elements) is simply a convenient interface to `Vector_rep` (dealing with “raw” memory):

```cpp
template<typename T, typename A = allocator<T>>
class Vector {
    Vector_rep<T,A> r;
public:
    Vector() : r{A{},0} { }
```
