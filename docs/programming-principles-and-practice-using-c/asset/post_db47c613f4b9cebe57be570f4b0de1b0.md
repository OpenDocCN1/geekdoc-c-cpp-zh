
Reinterpret cast is used for reinterpreting a bit pattern. It is not guaranteed to be portable. In fact, it is best to assume that every use of reinterpret_cast is non-portable. A typical example is an int-to-pointer conversion to get a machine address into a program: see §17.8 and §25.4.1.

The C-style and functional casts can perform any conversion that can be achieved by a static_cast or a reinterpret_cast, combined with a const_cast.

Casts are best avoided. In most cases, consider their use a sign of poor programming. Exceptions to this rule are presented in §17.8 and §25.4.1. The C-style cast and function-style casts have the nasty property that you don't have to understand exactly what the cast is doing (§27.3.4). Prefer the named casts when you cannot avoid an explicit type conversion.

## A.6 Statements

Here is a grammar for C++'s statements (_opt means "optional"):

```
statement:
    declaration
    { statement-list_opt }
    try { statement-list_opt } handler-list
    expression_opt ;
    selection-statement
    iteration-statement
    labeled-statement
    control-statement

selection-statement:
    if ( condition ) statement
    if ( condition ) statement else statement
    switch ( condition ) statement

iteration-statement:
    while ( condition ) statement
    do statement while ( expression ) ;
    for ( for-init-statement condition_opt ; expression_opt ) statement

labeled-statement:
    case constant-expression : statement
    default : statement
    identifier : statement

control-statement:
    break ;
    continue ;
    return expression_opt ;
    goto identifier ;

statement-list:
    statement statement-list_opt

condition:
    expression
    type-specifier declarator = expression

for-init-statement:
    expression_opt ;
    type-specifier declarator = expression ;

handler-list:
    catch ( exception-declaration ) ( statement-list_opt )
    handler-list handler-list_opt
```

Note that a declaration is a statement and that there is no assignment statement or procedure call statement; assignments and function calls are expressions. More information:

- Iteration (for and while); see §4.4.2.
- Selection (if, switch, case, and break); see §4.4.1. A break “breaks out of” the nearest enclosing switch-statement, while-statement, do-statement, or for-statement; that is, the next statement executed will be the statement following that enclosing statement.
- Expressions; see §A.5, §4.3.
- Declarations; see §A.6, §8.2.
- Exceptions (try and catch); see §5.6, §19.4.

Here is an example concocted simply to demonstrate a variety of statements (what does it do):

```
int* f(int p[], int n)
{
    if (p==0) throw Bad_p(n);
    vector<int> v;
    int x;
    while (cin>>x) {
        if (x==terminator) break; // exit while loop
        v.push_back(x);
    }
    for (int i = 0; i<v.size() && i<cn; ++i) {
        if (v[i]=='*')
            return p;
        else
            ++p;
    }
    return 0;
}
```

## A.7 Declarations

A declaration consists of three parts:

- The name of the entity being declared
- The type of the entity being declared
- The initial value of the entity being declared (optional in most cases)

We can declare

- Objects of built-in types and user-defined types (§A.8)
- User-defined types (classes and enumerations) (§A.10–11, Chapter 9)
- Templates (class templates and function templates) (§A.13)
- Aliases (§A.16)
- Namespaces (§A.15, §8.7)
- Functions (including member functions and operators) (§A.9, Chapter 8)
- Enumerators (values for enumerations) (§A.11, §9.5)
- Macros (§A.17.2, §27.8)

### A.7.1 Definitions

A declaration that initializes, sets aside memory, or in other ways provides all the information necessary for using a name in a program is called a definition. Each type, object, and function in a program must have exactly one definition. Examples:

```
double f0;        // a declaration
double f() { /* ... */ }    // (also) a definition
```

```
extern const int x; // a declaration
int y; // (also) a definition
int z = 10; // a definition with an explicit initializer
```

A const must be initialized. This is achieved by requiring an initializer for a const unless it has an explicit extern in its declaration (so that the initializer must be on its definition elsewhere) or it is of a type with a default constructor (§A.12.3). Class members that are consts must be initialized in every constructor using a member initializer (§A.12.3).

## A.8 Built-in types

C++ has a host of fundamental types and types constructed from fundamental types using modifiers:

| Built-in types | |
|---|---|
| bool x | x is a Boolean (values true and false). |
| char x | x is a character (usually 8 bits). |
| short x | x is a short int (usually 16 bits). |
| int x | x is the default integer type. |
| float x | x is a floating-point number (a “short double”). |
| double x | x is a (“double-precision”) floating-point number. |
| void* p | p is a pointer to raw memory (memory of unknown type). |
| T* p | p is a pointer to T. |
| T *const p | p is a constant (immutable) pointer to T. |
| T a[n] | a is an array of n Ts. |
| T& r | r is a reference to T. |
| T f(arguments) | f is a function taking arguments and returning a T. |
| const T x | x is a constant (immutable) version of T. |
| long T x | x is a long T. |
| unsigned T x | x is an unsigned T. |
| signed T x | x is a signed T. |

Here, T indicates “some type,” so you can have a long unsigned int, a long double, an unsigned char, and a const char * (pointer to constant char). However, this system is not perfectly general; for example, there is no short double (that would have been a float), no signed bool (that would have been meaningless), no short long int (that would have been redundant), and no long long long long int. Some compilers anticipate the C++0x standard and accept long long int (read that as “very long integer”). A long long is guaranteed to hold at least 64 bits.

The floating-point types are float, double, and long double. They are C++’s approximation of real numbers.

The integer types (sometimes called integral types) are bool, char, short, int, long, and (in C++0x) long long and their unsigned variants. Note that an enumeration type or value can often be used where an integer type or value is needed.

The sizes of built-in types are discussed in §3.8, §17.3.1, and §25.5.1. Pointers and arrays are discussed in Chapters 17 and 18. References are discussed in §8.5.4–6.

## A.8.1 Pointers

A pointer is an address of an object or a function. Pointers are stored in variables of pointer types. A valid object pointer holds the address of an object:

```
int x = 7;
int* pi = &x;     // pi points to x
int xx = *pi;     // *pi is the value of the object pointed to by pi, that is, 7
```

An invalid pointer is a pointer that does not hold the value of an object:

```
int* pi2;         // uninitialized
*pi2 = 7;         // undefined behavior
pi2 = 0;          // the null pointer (pi2 is still invalid)
*pi2 = 7;         // undefined behavior

pi2 = new int(7); // now pi2 is valid
int xxx = *pi2;   // fine: xxx becomes 7
```

We try to have invalid pointers hold the null pointer (0), so that we can test it:

```
if (p2 == 0) {    // “if invalid”
    // don’t use *p2
}
```

Or simply

```
if (p2) {         // “if valid”
    // use *p2
}
```

See §17.4 and §18.5.4.

The operations on a (non-void) object pointer are:

| Pointer operations |
|---|
| *p | dereference/indirection |
| p[i] | dereference/subscripting |
| p=q | assignment and initialization |
| p==q | equality |
| p!=q | inequality |
| p+i | add integer |
| p-i | subtract integer |
| p-q | distance: subtract pointers |
| ++p | pre-increment (move forward) |
| p++ | post-increment (move forward) |
| --p | pre-decrement (move backward) |
| p-- | post-decrement (move backward) |
| p+=i | move forward i elements |
| p-=i | move backward i elements |

Note that any form of pointer arithmetic (e.g., ++p and p+=7) is allowed only for pointers into an array and that the effect of dereferencing a pointer pointing outside the array is undefined (and most likely not checked by the compiler or the language run-time system).

The only operations on a void* pointer are copying (assignment or initialization) and casting (type conversion).

A pointer to function (§27.2.5) can only be copied and called. For example:

```
typedef void (*Handle_type)(int);
void my_handler(int);
Handle_type handle = my_handler;
handle(10); // equivalent to my_handler(10)
```

## A.8.2 Arrays

An array is a fixed-length contiguous sequence of objects (elements) of a given type:

```
int a[10]; // 10 ints
```
