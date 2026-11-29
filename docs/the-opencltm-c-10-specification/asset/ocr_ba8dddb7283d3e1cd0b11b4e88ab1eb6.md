modifier is supported only if 64-bit integers are supported by the device.

If the vector specifier is used, the length modifiers and their meanings are:

# hh

Specifies that a following *d*, *i*, *o*, *u*, *x* or *X* conversion specifier applies to a *charn* or *ucharn* argument (the argument will not be promoted).

# h

Specifies that a following *d*, *i*, *o*, *u*, *x* or *X* conversion specifier applies to a *shortn* or *ushortn* argument (the argument will not be promoted); that a following *a*, *A*, *e*, *E*, *f*, *F*, *g* or *G* conversion specifier applies to a *halfn* argument.

# hl

This modifier can only be used with the vector specifier. Specifies that a following *d*, *i*, *o*, *u*, *x* or *X* conversion specifier applies to an *intn* or *uintn* argument; that a following *a*, *A*, *e*, *E*, *f*, *F*, *g* or *G* conversion specifier applies to a *floatn* argument.

# l (ell)

Specifies that a following *d*, *i*, *o*, *u*, *x* or *X* conversion specifier applies to a *longn* or *ulongn* argument; that a following *a*, *A*, *e*, *E*, *f*, *F*, *g* or *G* conversion specifier applies to a *doublen* argument. The *l* modifier is supported by the full profile. For the embedded profile, the *l* modifier is supported only if 64-bit integers or double-precision floating-point are supported by the device.

If a vector specifier appears without a length modifier, the behavior is undefined. The vector data type described by the vector specifier and length modifier must match the data type of the argument; otherwise the behavior is undefined.

If a length modifier appears with any conversion specifier other than as specified above, the behavior is undefined.

The conversion specifiers and their meanings are:

# d, i

The *intn*, *charn*, *shortn*, *intn* or *longn* argument is converted to signed decimal in the style [-]*dddd*. The precision specifies the minimum number of digits to appear; if the value being converted can be represented in fewer digits, it is expanded with leading zeros. The default precision is 1. The result of converting a zero value with a precision of zero is no characters.

# o, u, x, X

The *uint*, *uchar*, *ushort*, *uintn* or *ulongn* argument is converted to unsigned octal (*o*), unsigned decimal (*u*), or unsigned hexadecimal notation (*x* or *X*) in the style *dddd*; the letters *abcdef* are used for *x* conversion and the letters *ABCDEF* for *X* conversion. The precision specifies the minimum number of digits to appear; if the value being converted can be represented in fewer digits, it is expanded with leading zeros. The default precision is 1. The result of converting a zero value with a precision of zero is no characters.

# f, F