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

# 18.3.2 Copy assignments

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