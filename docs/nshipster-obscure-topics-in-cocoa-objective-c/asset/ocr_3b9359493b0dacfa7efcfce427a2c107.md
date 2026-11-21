# attribute

**attribute** is a compiler directive that specifies characteristics on declarations. They allow the compiler to perform advanced optimizations and enable new kinds of warnings for the analyzer.

The syntax for this keyword is **attribute** followed by two sets of parentheses. **attribute directives are placed after function, variable, and type declarations. Inside the parentheses is a comma-delimited list of attributes.**

# GCC

+   1. format

The format attribute specifies that a function takes format arguments in the style of printf, scanf, strftime or strfmon.

```
extern int my_printf (void *my_object, const char *my_format, ...) __attribute__((format(printf, 2, 3)));
```

+   2. nonnull

The nonnull attribute specifies that some function parameters should be non-null pointers.

```
extern void * my_memcpy (void *dest, const void *src, size_t len) __attribute__((nonnull (1, 2)));
```

Using nonnull codifies expectations about values into an explicit contract, which can help catch any NULL pointer bugs lurking in any calling code.

+   3. noreturn

```
static BOOL different (NSString *a, NSString *b) __attribute__((noreturn))
```

+   4. pure / const

+   i. The pure attribute specifies that a function has no effects except the return value. That is to say, the return value of a pure function depends only on the parameters and/or global variables.

+   ii. The const attribute specifies that a function does not examine any values except their arguments, and have no side-effects except the return value. Note that a function with pointer arguments or calls a non-const function usually should not be const.

```
int square(int n) __attribute__((const));
```

+   5. unused

This attribute, when attached to a function, denotes that the function is not meant to be used. GCC will not produce a warning for this function.

*The same effect can be accomplished with the __unused keyword.*

# LLVM

__attribute__