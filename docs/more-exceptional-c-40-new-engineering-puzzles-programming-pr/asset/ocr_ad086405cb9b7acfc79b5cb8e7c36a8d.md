Nonetheless, there's still a lot of code out there that is designed to work with C-style arrays. For example, consider the following code:

```
```cpp
// Example 7-1(a): A function that operates
// on a C-style array
int FindCustomer(
    const char* szName,    // name to search for
    Customer* pCustomers,  // pointer to beginning
    size_t   nLength )     // of a Customer array
                      // with nLength entries
{
    // performs a (possibly optimized) search and
    // returns the index at which the specified
    // name was found
}
```
```

To use the above function, we might create, populate, and pass in an array as follows:

```
```cpp
// Example 7-1(b): Using an array
// Customer c[100];
// -- populate the contents of c somehow --
int i = FindCustomer( "Fred Jones", &c[0], 100 );
```
```

Example 7-1(b) is all well and good, but as modern C++ programmers aren't we supposed to use vectors instead of arrays? Indeed, wouldn't it be nice if we could have the best of both worlds—use a vector for its convenience and safety, yet still use the vector's contents with functions that expect an array? This desire comes up most often when an organization is migrating to C++ and people who want to write new parts of the system in the "new and better" way while still tying in easily with a legacy code base.

So let's use a vector. Our first attempt could look something like this:

```
```cpp
// Example 7-1(c): Using a vector -- will this work?
vector<Customer> c;
// -- populate the contents of c somehow --
int i = FindCustomer( "Fred Jones", &c[0], c.size() );
```
```

In Example 7-1(c), when it comes time to call FindCustomer(), the idea is to pass in the address of the first element, and the number of elements, which is pretty much just what we did in Example 7-1(b).

Before reading on, stop for a moment and consider these questions: What potential benefits does the code in Example 7-1(c) have over the code in Example 7-1(b)? Do you see any potential problems with Example 7-1(c), or do you think that it will work as intended?