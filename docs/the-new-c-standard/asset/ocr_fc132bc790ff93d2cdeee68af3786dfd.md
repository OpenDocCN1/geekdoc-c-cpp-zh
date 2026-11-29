of objects or to allocate untyped storage. Only a few languages offer such functionality.

# Common Implementations

The only problem likely to be encountered with most implementations, in accessing the stored value of an object, is if the object being accessed is not suitably aligned for the type used to access it.

# Coding Guidelines

The guideline recommendation dealing with the use of representation information may be applicable here.

# Example

The following is a simple example of the substitutions that these aliasing rules permit:

```
extern int glob;
extern double f_glob;

extern void g(int);

void f(int *p_1, float *p_2)
{
  glob = 1;      /* May store value into object glob.  */
  *p_1 = 3;      /* Cannot replace the argument, glob, with 1.  */
  g(glob);
}
glob = 2;
*p_2 = f_glob = 8.6; /* Undefined behavior if store modifies glob.  */
g(glob);         /* Translator can replace the argument, glob, with 2.  */
}
```

Things become more complicated if an optimizer attempts to perform statement reordering. Moving the generated machine code that performs floating-point operations to before the assignment to glob is likely to improve performance on pipelined processors. Alias analysis suggests that the objects pointed to by p_1 and p_2 must be different and that statement reordering is possible (because it will not affect the result). As the following invocation of f shows, this assumption may not be true.

```
union
{
  int i;
  float f;
} u.g;

void h(void)
{
  f(&u.g.i, &u.g.f);
}
```

# 961 — a type compatible with the effective type of the object,

# Commentary

Accessing an object using a different, but compatible type(i.e., an enumerated type and its compatible integer type) is thus guaranteed to deliver the same result.

# C++

> — the dynamic type of the object,