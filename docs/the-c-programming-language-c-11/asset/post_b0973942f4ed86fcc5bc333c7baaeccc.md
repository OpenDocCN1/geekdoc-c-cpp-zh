
int x[99];
void f()
{
struct x { int a; };
sizeof(x); /* size of the array in C, size of the struct in C++ */
sizeof(struct x); /* size of the struct */
}

## 44.3.3 C Code That Is Not C++

The C/C++ incompatibilities that cause most real problems are not subtle. Most are easily caught by compilers. This section gives examples of C code that is not C++. Most are deemed poor style or even obsolete in modern C. A comprehensive list of incompatibilities can be found in §iso.C.

- In C, most functions can be called without a previous declaration. For example:

```
int main() /* not C++; poor style in C */
{
double sq2 = sqrt(2); /* call undeclared function */
printf("the square root of 2 is %g\n", sq2); /* call undeclared function */
}
```

Complete and consistent use of function declarations (function prototypes) is generally recommended for C. Where sensible advice is followed, and especially where C compilers provide options to enforce it, C code conforms to the C++ rule. Where undeclared functions are called, you have to know the functions and the rules for C pretty well to know whether you have made a mistake or introduced a portability problem. For example, the previous main() contains at least two errors as a C program.

- In C, a function declared without specifying any argument types can take any number of arguments of any type at all.

```
void f(); /* argument types not mentioned */
void g()
{
f(2); /* poor style in C; not C++ */
}
```

Such use is deemed obsolete in ISO C.

- In C, functions can be defined using a syntax that optionally specifies argument types after the list of arguments:

```
void f(a,p,c) char *p; char c; { /* ... */ } /* C; not C++ */
```

Such definitions must be rewritten:

```
void f(int a, char *p, char c) { /* ... */ }
```

- In C, structs can be defined in return type and argument type declarations. For example:

```
struct S { int x,y; } f(); /* C, not C++ */
void g(struct S { int x,y; } y); /* C, not C++ */
```

The C++ rules for defining types make such declarations useless, and they are not allowed.

- In C, integers can be assigned to variables of enumeration type:

```
enum Direction { up, down };
enum Direction d = 1; /* error: int assigned to Direction; OK in C++ */
```

- C++ provides many more keywords than C does. If one of these appears as an identifier in a C program, that program must be modified to make it a C++ program:

| C++ Keywords That Are Not C Keywords | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| alignas | alignof | and | and_eq | asm | bitand |
| bitor | bool | catch | char16_t | char32_t | class |
| compl | const_cast | constexpr | decltype | delete | dynamic_cast |
| explicit | false | friend | inline | mutable | namespace |
| new | noexcept | not | not_eq | nullptr | operator |
| or | or_eq | private | protected | reinterpret_cast | static_assert |
| static_cast | template | this | thread_local | throw | true |
| try | typeid | typename | using | virtual | wchar_t |
| xor | xor_eq | | | | |

In addition, the word export is reserved for future use. C99 adopted inline.

- In C, some of the C++ keywords are macros defined in standard headers:

| C++ Keywords That Are C Macros | | | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| and | and_eq | bitand | bitor | bool | compl | false | not | not_eq |
| or | or_eq | true | wchar_t | xor | xor_eq | | | |

This implies that in C they can be tested using #ifdef, redefined, etc.

- In C, a global data object may be declared several times in a single translation unit without using the extern specifier. As long as at most one such declaration provides an initializer, the object is considered defined only once. For example:

```
int i;
int i; /* just another declaration of a single integer i; not C++ */
```

In C++, an entity must be defined exactly once; §15.2.3.

- In C, a void* may be used as the right-hand operand of an assignment to or initialization of a variable of any pointer type; in C++ it may not (§7.2.1). For example:

```
void f(int n)
{
...
}
int *p = malloc(n*sizeof(int)); /* not C++; in C++, allocate using "new" */
```

This is probably the single most difficult incompatibility to deal with. Note that the implicit conversion of a void* to a different pointer type is not in general harmless:

```
char ch;
void *pv = &ch;
int *pi = pv; // not C++
// pi = 666; // override ch and other bytes near ch
```

If you use both languages, cast the result of malloc() to the right type. If you use only C++, avoid malloc().

- In C, the type of a string literal is "array of char," but in C++ it is "array of const char," so:

```
char* p = "a string literal is not mutable"; // error in C++; OK in C
p[7] = 'd';
```

- C allows transfer of control to a labeled statement (a switch or a goto; §9.6) to bypass an initialization; C++ does not. For example:

```
goto foo; // OK in C; not C++
...
{
int x = 1;
foo:
if (x==1) abort();
/* ... */
}
```

- In C, a global const by default has external linkage; in C++ it does not and must be initialized, unless explicitly declared extern (§7.5). For example:

```
const int ci; // OK in C; const not initialized error in C++
```

- In C, names of nested structures are placed in the same scope as the structure in which they are nested. For example:

```
struct S {
struct T { /* ... */ } t;
...
};
struct T x; // OK in C, meaning "S::T x"; not C++
```

- In C++, the name of a class is entered into the scope in which it is declared; thus it cannot have the same name as another type declared in that scope. For example:

```
struct X { /* ... */ };
typedef int X; // OK in C; not C++
```

- In C, an array can be initialized by an initializer that has more elements than the array requires. For example:

```
char v[5] = "Oscar"; // OK in C, the terminating 0 is not used; not C++
printf("%s", v); // likely disaster
```

### 44.3.3.1 “Classic C” Problems

Should you need to upgrade Classic C programs (“K&R C”) or C89 programs, a few more problems will emerge:

- C89 does not have the // comments (though most C89 compilers added them):

```
int x; // not C89
```

- In C89, the type specifier defaults to int (known as “implicit int”). For example:

```
const a = 7; /* In C89, int assumed; not C++ or C89 */

f() /* f()'s return type is int by default; not C++ or C89 */
{
    ... /* ... */
}
```

### 44.3.3.2 C Features Not Adopted by C++

A few additions to C99 (compared with C89) were deliberately not adopted in C++:

- [1] Variable-length arrays (VLAs); use vector or some form of dynamic array

- [2] Designated initializers; use constructors

The C11 features are too new to have been considered for C++, except for features such as the memory model and atomics (§41.3) that came from C++.

### 44.3.3.4 C++ Code That Is Not C

This section lists facilities offered by C++ but not by C (or adopted by C years after their introduction in C++, as marked, so that they may be missing in old C compilers). The features are sorted by purpose. However, many classifications are possible, and most features serve multiple purposes, so this classification should not be taken too seriously.

- Features primarily for notational convenience:
  - [1] // comments (§2.1, §9.7); added to C99
  - [2] Support for restricted character sets (§iso.2); partially added to C99
  - [3] Support for extended character sets (§6.2.3); added to C99
  - [4] Non-constant initializers for objects in static storage (§15.4.1)
  - [5] const in constant expressions (§2.2.3, §10.4.2)
  - [6] Declarations as statements (§9.3); added to C99
  - [7] Declarations in for-statement initializers (§9.5); added to C99
  - [8] Declarations in conditions (§9.4.3)
  - [9] Structure names need not be prefixed by struct (§8.2.2)
  - [10] Anonymous unions (§8.3.2); added to C11

- Features primarily for strengthening the type system:
  - [1] Function argument type checking (§12.1); partially added to C (§44.3.3)
  - [2] Type-safe linkage (§15.2, §15.2.3)
  - [3] Free-store management using new and delete (§11.2)
