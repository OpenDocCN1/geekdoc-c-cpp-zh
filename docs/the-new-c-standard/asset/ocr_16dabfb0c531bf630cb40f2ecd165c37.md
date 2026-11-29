```
}
struct fred {
    int mem;
};
```

is that both x and y are being declared as being pointers to the type of f, that is an incomplete type, and that the declaration of the tag fred, in a nested scope, has no effect on the declaration of y.

# Example

```
typedef struct foo T;

struct foo *ptr;
struct foo f(void);

void g(void *p)
{
    (struct foo *)p;
    struct foo *p;
}
```

The specification has to be complete before such a function is called or defined.

# 1467 The specification has to be complete before such a function is called or defined.

# Commentary

In these contexts the commonly used methods for mapping source code to machine code need to know the number of bytes in a types object representation.

# C90

> The specification shall be complete before such a function is called or defined.

The form of wording has been changed from appearing to be a requirement (which would not be normative in a footnote) to being commentary.

# 1468 110) If there is no identifier, the type can, within the translation unit, only be referred to by the declaration of which it is a part.

# Commentary

The requirements for referring to objects declared using such types are discussed elsewhere. Such types are distinct and are said to be anonymous. They cannot be referred to elsewhere in the translation unit. Although their associated objects can be accessed. In:

```
struct {
    int m1;
} x, y;
struct
    int m1;
} z;
```

x and y are compatible with each other. They both have the same anonymous type, but the object z has a different anonymous type. Note that the types of the objects x, y, and z would be considered to be compatible if they occurred in different translation units.

# C90

This observation was is new in the C90 Standard.