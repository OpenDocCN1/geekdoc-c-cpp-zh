If you want a collection of something that refers to an object, you must use a pointer:

```
```cpp
int x, y;
string& a1[] = {x, y};        // error: array of references
string* a2[] = {&x, &y};      // OK
vector<string>& s1 = {x, y};  // error: vector of references
vector<string*> s2 = {&x, &y}; // OK
```
```

Once we leave the cases where C++ leaves no choice for the programmer, we enter the domain of aesthetics. Ideally, we will make our choices so as to minimize the probability of error and in particular to maximize readability of code.

If you need a notion of “no value,” pointers offer nullptr. There is no equivalent “null reference,” so if you need a “no value,” using a pointer may be most appropriate. For example:

```
```cpp
void fp(X* p)
{
    if (p == nullptr) {
        // no value
    }
    else {
        // use *p
    }
}

void fr(X& r)   // common style
{
    // assume that r is valid and use it
}
```
```

If you really want to, you can construct and check for a “null reference” for a particular type:

```
```cpp
void fr2(X& r)
{
    if (&r == &nullX) {  // or maybe r==nullX
        // no value
    }
    else {
        // use r
    }
}
```
```

Obviously, you need to have suitably defined nullX. The style is not idiomatic and I don’t recommend it. A programmer is allowed to assume that a reference is valid. It is possible to create an invalid reference, but you have to go out of your way to do so. For example:

```
```cpp
char* ident(char * p) { return p; }

char& r { *ident(nullptr) }; // invalid code
```
```

This code is not valid C++ code. Don’t write such code even if your current implementation doesn’t catch it.