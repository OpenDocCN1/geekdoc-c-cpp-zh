```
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

+   - Imagine what it would take to re-write this test() with types that did not have destructor.
+   - Imagine what it would take to re-write this test() and catch and correctly report all possible errors without using exceptions.

Note that we didn't rely on exceptions when opening the file. We could have done so, but there is nothing exceptional about not being able to open a file, so we dealt with that possibility locally.

# 18.4.3 Resource-management guarantees

When we leave a function – or just a scope – what kinds of guarantees can we offer to make resource management comprehensible? To be able to think rationally about such problems, consider these basic concepts:

+   - The basic guarantee: A function either succeeds or throws an exception without having leaked any resources. All code that is part of a program that we expect to recover from an exception throw (or any other form of error affecting resources) should provide the basic guarantee. All standard-library code provides the basic guarantee.
+   - The strong guarantee: A function provides the basic guarantee and also ensures that all observable values (all values not local to the function) are the same after failure as they were when we called the function. The strong guarantee is the ideal when we write a function: either the function succeeded at doing everything it was asked to do or else nothing happened except that an exception was thrown to indicate failure.
+   - The no-throw guarantee: Unless we could do simple operations without any risk of failing or throwing an exception, we would not be able to write code to meet the basic guarantee or the strong guarantee. Fortunately, essentially all built-in facilities in the C++ language provide the no-throw guarantee: they simply can't throw. To avoid throwing, simply avoid throw itself, new, and dynamic_cast of reference types. The main danger is a simple return that leaves a required resource unreleased.

The basic guarantee and the strong guarantee are most useful for thinking about correctness of programs. RAII is essential for implementing code written according to those ideals simply and with high performance.