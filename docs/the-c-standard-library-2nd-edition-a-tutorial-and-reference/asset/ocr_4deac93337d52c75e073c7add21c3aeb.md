```
char c = '0';
auto f = std::async(doSomething, c); // call doSomething(c) asynchronously
```

You can also pass arguments by reference, but the risk of doing so is that the values passed become invalid before the background task even starts. This applies to both lambdas and functions directly called:

```
char c = '0';
auto f = std::async([&]{ doSomething(c); }); // risky!
```

```
char c = '0';
auto f = std::async(doSomething, std::ref(c)); // risky!
```

If you control the lifetime of the argument passed so that it exceeds the background task, you can do it. For example:

```
void doSomething (const char& c); // pass character by reference
...
char c = '0';
auto f = std::async([&]{ doSomething(c); }); // pass c by reference
...
f.get(); // needs lifetime of c until here
```

But beware: If you pass arguments by reference to be able to modify them from a separate thread, you can easily run into undefined behavior. Consider the following example where after trying to start an output loop for printing a character in the background you switch the character printed:

```
void doSomething (const char& c); // pass character by reference
...
char c = '0';
auto f = std::async([&]{ doSomething(c); }); // pass c by reference
...
c = '2'; // switch output of doSomething() to underscores, if it still runs
f.get(); // needs lifetime of c until here
```

First, the order of accessing c here and in doSomething() is undefined. Thus, the switch of the output character might come before, in the middle of, or after the output loop. Even worse, because we modify c in one thread and another thread reads c, this is a nonsynchronized concurrent access to the same object (a so-called data race, see Section 18.4.1, page 982), which results in undefined behavior unless you protect the concurrent access by using mutexes (see Section 18.5, page 989) or atomics (see Section 18.7, page 1012).

So, let me make clear: If you start to use async(), you should pass all objects necessary to process the passed functionality by value so that async() uses only local copies. If copying is too expensive, ensure that the objects are passed as constant reference and that mutable is not used. In any other case, read Section 18.4, page 982, and make sure that you understand the implications of your approach.

You can also pass a pointer to a member function to async(). In that case, the first argument after the member function has to be a reference or a pointer to the object for which the member function gets called: