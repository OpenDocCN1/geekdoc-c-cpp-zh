# Defining a Deleter

We can declare our own deleter, which, for example, prints a message before it deletes the referenced object:

```
shared_ptr<string> pNico(new string("nico"),
                         [](string* p) {
                             cout << "delete " << *p << endl;
                             delete p;
                         });
```

pNico = nullptr; //pNico does not refer to the string any longer
whoMadeCoffee.resize(2); //all copies of the string in pNico are destroyed

Here, we pass a lambda (see Section 3.11.10, page 28) as the second argument to the constructor of a shared_ptr. Having pNico declared that way, the lambda function gets called when the last owner of a string gets destroyed. So the preceding program with this modification would print
delete Nicolai
when resize() gets called after all statements as discussed before. The effect would be the same if we first changed the size of the vector and then assigned nullptr or another object to pNico.

For another example application of shared_ptr<>, see how elements can be shared by two containers in Section 7.11, page 388.

# Dealing with Arrays

Note that the default deleter provided by shared_ptr calls delete, not delete[]. This means that the default deleter is appropriate only if a shared pointer owns a single object created by new. Unfortunately, creating a shared_ptr for an array is possible but wrong:
std::shared_ptr<int> p(new int[10]); // ERROR, but compiles

So, if you use new[] to create an array of objects you have to define your own deleter. You can do that by passing a function, function object, or lambda, which calls delete[] for the passed ordinary pointer. For example:

```
std::shared_ptr<int> p(new int[10],
                       [](int* p) {
                           delete[] p;
                       });
```

You can also use a helper officially provided for unique_ptr, which calls delete[] as deleter (see Section 5.2.5, page 106):

```
std::shared_ptr<int> p(new int[10],
std::default_delete<int>());
```

Note, however, that shared_ptr and unique_ptr deal with deleters in slightly different ways. For example, unique_ptrs provide the ability to own an array simply by passing the corresponding element type as template argument, whereas for shared_ptrs this is not possible: