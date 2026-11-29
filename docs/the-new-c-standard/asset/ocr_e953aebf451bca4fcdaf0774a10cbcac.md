In other words, a typedef declaration does not act like a macro definition (i.e., with the expression evaluated for every invocation), but like an initialization (i.e., the expression is evaluated once).

# C90

Support for variable length array declarators is new in C99.

# C++

Support for variable length array declarators is new in C99 and is not specified in the C++ Standard.

# Other Languages

Other languages either follow the C behavior (e.g., Algol 68), or evaluated on each instance of a typedef name usage (e.g., Ada).

# Coding Guidelines

While support for this construct is new in C99 and at the time of this writing insufficient experience with its use is available to know whether any guideline recommendation is worthwhile, variable length array declarations can generate side effects, a known problem area. The guideline recommendation applicable to side effects in declarations is discussed elsewhere.

# Example

In the following the objects q and r will contain the same number of elements as the object p.

```
void f(int n)
{
START_AGAIN: ;

typedef int f[n];

A p;
n++;
A q;
{
int n = 99;
A r; /* Uses the object n visible when the typedef was defined. */
}
if ((n % 4) != 0)
goto START_AGAIN;
if ((n % 5) != 0)
f(n+2)
}
```

# 1633 A typedef declaration does not introduce a new type, only a synonym for the type so specified.

# Commentary

typedef names provide a mechanism for easily modifying (by changing a single definition) the types of a set of objects (those declared using a given typedef name) declared within the source code. The fact that a typedef only introduces a synonym for a type, not a new type, is one of the reasons C is considered to be a typed language but not a strongly typed language.

It is not possible to introduce a new name for a tag. For instance:

```
typedef oldtype newtype; /* Supported usage. */
typedef struct oldtype struct newtype; /* Syntax violation. */
```

One difference between a typedef name and a tag is that the former may include type qualifier information. For instance, in: