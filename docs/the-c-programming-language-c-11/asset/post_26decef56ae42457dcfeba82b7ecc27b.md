
The const after the (empty) argument list in the function declarations indicates that these functions do not modify the state of a Date.

Naturally, the compiler will catch accidental attempts to violate this promise. For example:

```cpp
int Date::year() const
{
    return ++y; // error: attempt to change member value in const function
}
```

When a const member function is defined outside its class, the const suffix is required:

```cpp
int Date::year() // error: const missing in member function type
{
    return y;
}
```

In other words, const is part of the type of Date::day(), Date::month(), and Date::year().

A member function can be invoked for both const and non-const objects, whereas a non-const member function can be invoked only for non-const objects. For example:

```cpp
void f(Date& d, const Date& cd)
{
    int i = d.year(); // OK
    d.add_year(1); // OK

    int j = cd.year(); // OK
    cd.add_year(1); // error: cannot change value of a const Date
}
```

### 16.2.9.2 Physical and Logical Constness

Occasionally, a member function is logically const, but it still needs to change the value of a member. That is, to a user, the function appears not to change the state of its object, but some detail that the user cannot directly observe is updated. This is often called logical constness. For example, the Date class might have a function returning a string representation. Constructing this representation could be a relatively expensive operation. Therefore, it would make sense to keep a copy so that repeated requests would simply return the copy, unless the Date's value had been changed. Caching values like that is more common for more complicated data structures, but let's see how it can be achieved for a Date:

```cpp
class Date {
public:
    // ...
    string string_rep() const; // string representation

private:
    bool cache_valid;
    string cache;
    void compute_cache_value(); // fill cache
    // ...
};
```

From a user's point of view, string_rep doesn't change the state of its Date, so it clearly should be a const member function. On the other hand, the cache and cache_valid members must change occasionally for the design to make sense.

Such problems could be solved through brute force using a cast, for example, a const_cast (§11.5.2). However, there are also reasonably elegant solutions that do not involve messing with type rules.

### 16.2.9.3 mutable

We can define a member of a class to be mutable, meaning that it can be modified even in a const object:

```cpp
class Date {
public:
    // ...
    string string_rep() const;     // string representation
private:
    mutable bool cache_valid;
    mutable string cache;
    void compute_cache_value() const;  // fill (mutable) cache
    // ...
};
```

Now we can define string_rep() in the obvious way:

```cpp
string Date::string_rep() const
{
    if (!cache_valid) {
        compute_cache_value();
        cache_valid = true;
    }
    return cache;
}
```

We can now use string_rep() for both const and non-const objects. For example:

```cpp
void f(Date d, const Date cd)
{
    string s1 = d.string_rep();
    string s2 = cd.string_rep();    // OK
    // ...
}
```

### 16.2.9.4 Mutability through Indirection

Declaring a member mutable is most appropriate when only a small part of a representation of a small object is allowed to change. More complicated cases are often better handled by placing the changing data in a separate object and accessing it indirectly. If that technique is used, the string-with-cache example becomes:

```cpp
struct cache {
    bool valid;
    string rep;
};
```

```cpp
class Date {
public:
    // ...
    string string_rep() const;     // string representation
private:
    cache* c;                       // initialize in constructor
    void compute_cache_value() const; // fill what cache refers to
    // ...
};
```

```cpp
string Date::string_rep() const
{
    if (!c->valid) {
        compute_cache_value();
        c->valid = true;
    }
    return c->rep;
}
```

The programming techniques that support a cache generalize to various forms of lazy evaluation.

Note that const does not apply (transitively) to objects accessed through pointers or references.

The human reader may consider such an object as “a kind of subobject,” but the compiler does not know such pointers or references to be any different from any others. That is, a member pointer does not have any special semantics that distinguish it from other pointers.

### 16.2.10 Self-Reference

The state update functions add_year(), add_month(), and add_day() (§16.2.3) were defined not to return values. For such a set of related update functions, it is often useful to return a reference to the updated object so that the operations can be chained. For example, we would like to write:

```cpp
void f(Date& d)
{
    // ...
    d.add_day(1).add_month(1).add_year(1);
    // ...
}
```

to add a day, a month, and a year to d. To do this, each function must be declared to return a reference to a Date:

```cpp
class Date {
    // ...
    Date& add_year(int n); // add n years
    Date& add_month(int n); // add n months
    Date& add_day(int n); // add n days
};
```

Each (non-static) member function knows for which object it was invoked and can explicitly refer to it. For example:

```cpp
Date& Date::add_year(int n)
{
 if (d==29 && m==2 && !leap_year(y+n)) { // beware of February 29
   d = 1;
   m = 3;
 }
 y += n;
 return *this;
}
```

The expression *this refers to the object for which a member function is invoked.

In a non-static member function, the keyword this is a pointer to the object for which the function was invoked. In a non-const member function of class X, the type of this is X*. However, this is considered an rvalue, so it is not possible to take the address of this or to assign to this. In a const member function of class X, the type of this is const X* to prevent modification of the object itself (see also §7.5).

Most uses of *this are implicit. In particular, every reference to a non-static member from within a class relies on an implicit use of this to get the member of the appropriate object. For example, the add_year function could equivalently, but tediously, have been defined like this:

```cpp
Date& Date::add_year(int n)
{
 if (this->d==29 && this->m==2 && !leap_year(this->y+n)) {
   this->d = 1;
   this->m = 3;
 }
 this->y += n;
 return *this;
}
```

One common explicit use of *this is in linked-list manipulation. For example:

```cpp
struct Link {
   Link* pre;
   Link* suc;
   int data;

   Link* insert(int) // insert x before this
   {
      return pre = new Link(pre,this,x);
   }
}
```

```cpp
void remove() // remove and destroy this
{
 if (pre) pre->suc = suc;
 if (suc) suc->pre = pre;
 delete this;
}
...
```

Explicit use of this is required for access to members of base classes from a derived class that is a template (§26.3.7).

### 16.2.11 Member Access

A member of a class X can be accessed by applying the . (dot) operator to an object of class X or by applying the -> (arrow) operator to a pointer to an object of class X. For example:

```cpp
struct X {
 void f();
 int m;
};
```

```cpp
void user(X x, X* px)
{
 m = 1; // error: there is no m in scope
 x.m = 1; // OK
 x->m = 1; // error: x is not a pointer
 px->m = 1; // OK
 px.m = 1; // error: px is a pointer
}
```

Obviously, there is a bit of redundancy here: the compiler knows whether a name refers to an X or to an X*, so a single operator would have been sufficient. However, a programmer might be confused, so from the first days of C the rule has been to use separate operators.

From inside a class no operator is needed. For example:

```cpp
void X::f()
{
 m = 1; // OK: "this->m = 1;" (§16.2.10)
}
```

That is, an unqualified member name acts as if it had been prefixed by this->. Note that a member function can refer to the name of a member before it has been declared:

```cpp
struct X {
 int f() { return m; } // fine: return this X's m
 int m;
};
```

If we want to refer to a member in general, rather than to a member of a particular object, we qualify by the class name followed by ::. For example:
