```
void draw(struct Shape2* p)
{
    (p->draw)(p);
}
```

```
void rotate(struct Shape2* p, int d)
{
    (p->rotate)(p,d);
}
```

This Shape2 can be used just like Shape1.

```
int f(struct Shape2* pp)
{
    draw(pp);
    /* ... */
}
```

With a little extra work, an object need not hold one pointer to a function for each pseudo-virtual function. Instead, it can hold a pointer to an array of pointers to functions (much as virtual functions are implemented in C++). The main problem with using such schemes in real-world programs is to get the initialization of all those pointers to functions right.

# 27.3 Minor language differences

This section gives examples of minor C/C++ differences that could trip you up if you have never heard of them. Few seriously impact programming in that the differences have obvious work-arounds.

# 27.3.1 struct tag namespace

In C, the names of structs (there is no class keyword) are in a separate namespace from other identifiers. Therefore, every name of a struct (called a *structure tag*) must be prefixed with the keyword `struct`. For example:

```
struct pair { int x,y; };
pair p1;    // error: no identifier pair in scope /*
struct pair p2;    // OK/*
int pair = 7;    // OK: the struct tag pair is not in scope /*
struct pair p3;    // OK: the struct tag pair is not hidden by the int /*
pair = 8;    // OK: pair refers to the int /*
```