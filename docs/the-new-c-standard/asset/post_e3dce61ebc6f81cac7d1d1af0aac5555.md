
The member-access -> operator requires a pointer type for its left operand. This will need to be an address constant if the resulting expression is to be an address constant.

Casts to structure type are not permitted in constant expressions, but casts of integer constants to pointer-to-structures are permitted. A common implementation of the offsetof macro is:

```c
#define offsetof(TYPE, MEMBER) ((size_t) &((TYPE *)0)->MEMBER)
```

## Example

```c
1 struct S {
2   int m_1;
3   short m_2[3];
4   } x; y;
5
6 struct S spl_s = &x;
7 int *p1_m1_s = &(y.m1);
8 int *p2_m1_s = &((y)->m1);
9 int *p3_m1_s = &((struct S *)0)->m1;
10 int *p4_m1_s = &(y.m1);
11
12 int arr[10];
13 int *p1_arr = arr;
14 int *p2_arr = &arr[4];
15
16 short *p3_m2_s = y.m_2;
17 short *p4_m2_s = &(y.m_2[2][0]);
```

An implementation may accept other forms of constant expressions.

## Commentary

Here the standard gives explicit permission for translators to extend the kinds of expressions that are translation-time constants.

## C++

The C++ Standard does not give explicit latitude for an implementation to accept other forms of constant expression.

## Other Languages

Translators for other languages sometimes include extensions to what the language specification defines as a constant expression. Not many language definitions explicitly condone such extensions.

## Coding Guidelines

Developers may be making use of implementation-defined constant expressions when they use one of the standard macros (e.g., invoking the offsetof macro). In this case the choice is made by the implementation and is treated as being invisible to the developer (who may be able to make use of a translator option to save the output from the preprocessor to view the constant). The guideline recommendation dealing with the use of extensions is applicable here.

## Example

```c
1 static int foo = 2;
2 static int bar = foo + 2; /* A constant in the Foobar, Inc. implementation. */
```

1345 The semantic rules for the evaluation of a constant expression are the same as for nonconstant expressions.

**Commentary** Additional constraints on constant expressions apply when they appear in conditional inclusion directives.

**C++** The C++ Standard does not explicitly state this requirement, in its semantic rules, for the evaluation of a constant expression.

**Common Implementations** Because the evaluation occurs during translation rather than during program execution, the effects of any undefined behaviors may be different. For instance, a translator may perform checks that enable a diagnostic to be generated, warning the developer of the conformance status of the construct.

1346 Forward references: array declarators (6.7.5.2), initialization (6.7.8).

1347 98) Thus, in the following initialization,

```c
static int i = 2 || 1 / 0;
```

the expression is a valid integer constant expression with value one.

**Commentary** While this usage is unlikely to appear in the visible source, as such, it can occur indirectly as the result of macro replacement.

**C++** The C++ Standard does not make this observation.

## 6.7 Declarations

```text
declaration:
    declaration-specifiers init-declarator-list_opt ;
declaration-specifiers:
    storage-class-specifier declaration-specifiers_opt
    type-specifier declaration-specifiers_opt
    type-qualifier declaration-specifiers_opt
    function-specifier declaration-specifiers_opt
init-declarator-list:
    init-declarator
    init-declarator-list , init-declarator
init-declarator:
    declarator
    declarator = initializer
```

**Commentary** The intent of this syntax is for an identifier's declarator to have the same visual appearance as an instance of that identifier in an expression. For instance, in:

```c
1 int x[3], *y, z(void);
2 char (*f(int))[];
```

the identifier x might appear in the source as an indexed array, y as a dereferenced pointer, and z as a function call. An example of an expression using the result of a call to f is (*f(42))[1].

### C90

Support for function-specifier is new in C99.

### C++

The C++ syntax breaks declarations down into a number of different categories. However, these are not of consequence to C, since they involve constructs that are not available in C.

The nonterminal type-qualifier is called cv-qualifier in the C++ syntax. It also reduces through type-specifier, so the C++ abstract syntax tree is different from C. However, sequences of tokens corresponding to C declarations are accepted by the C++ syntax.

The C++ syntax specifies that declaration-specifiers is optional, which means that a semicolon could syntactically be interpreted as an empty declaration (it is always an empty statement in C). Other wording requires that one or the other always be specified. A source file that contains such a construct is not ill-formed and a diagnostic may not be produced by a translator.

### Other Languages

Some languages completely separate the syntax of the identifier being declared from its type (requiring the type to appear to the left of the identifier being declared, or on the right). For instance, in the Pascal declaration:

```pascal
1 x : array[1..3] of integer;
2 y : ^ integer;
3 function z() : integer; (* Function types don't follow the pattern. *)
```

the identifiers x, y, and z are separated from their type by a colon.

In a few languages the identifier being declared is also part of a declarator, which may include type information (e.g., an example array declaration in Fortran is Integer Arr(3)). Java syntax supports two methods of declaring objects to have an array type.

```java
1 int [ ] al;
2 int al2[];
3 int b1[], // has the same type as al
4 int b2[1]; // has the same type as al2
```

Ada does not allow object declarations to occur between function definitions. The intent[629] was to avoid the poor readability that occurs when items that are visibly smaller, because they contain few characters (an object declaration) are mixed with items that are visibly larger, because they contain many characters (a function definition). However, this restriction is cumbersome and was removed in Ada 95.

### Common Implementations

Some implementations (e.g., most vendors target freestanding environments) support an extension that enables developers to specify the start address to be used for the object or function defined by the declaration. The token @ is often used.

```c
int i @ 0x800;
```

gcc supports the __attribute__ in declarations. Quite a large number of different attributes are supported (an identifier denoting the attribute appears between a pair of parentheses). They can apply to functions, objects, or types. For instance, int square(int) __attribute__((const)); specifies an attribute of the function square.

### Coding Guidelines

The visual layout of declarations can affect the reader effort required to extract information and the likelihood of them making mistakes. Declaration layout has three degrees of freedom:

- The source file selected to contain the declaration. This issue is discussed elsewhere.

- The order in which different declarations occur within the same file or block (individual declarations can often occur in many different orders with the same effect).

Identifiers declared at file scope are often read by people having more diverse information-gathering needs than those declared at block scope (where the use is usually very specific). Also, long sequences of identifier declarations usually only occur, with any frequency, at file scope. The number of declarations in block scope tend to be small. The quantity of file scope declarations and the diverse needs of readers suggests that an investment in organizing these declarations and providing more detailed commenting will produce a worthwhile benefit.

- The layout of a single declaration and the token sequence used to specify it. (It is often possible to use different token sequences to specify the same declaration.)

### The ordering of declarations at file scope

There are a number of patterns, in declaration ordering, commonly seen in existing source code:

- #include preprocessing directives are invariably placed before most other declarations in a file. This directive occupies a single line and placing all of them first ensures that subsequent declarations will be able to reference the identifiers they declare.

- All declarations of macros, typedefs, objects, and function declarations usually occur before the function definitions. The issue of ordering function definitions is discussed elsewhere.

- The grouping of declarations of macros, typedefs, objects, and function declarations. This grouping may be by kind of declaration (e.g., all macros, all typedefs, etc.), or it may be by some internal subdomain (e.g., all declarations related to a tree data structure, or the organization of program output, etc.).

- New declarations of a particular kind of identifier (e.g., macro or object) are often added at the end of the list of existing declarations of those kinds of identifiers.

People's performance in recalling, recently remembered, words from a list has been found to have a number of characteristics. Studies by Howard and Kahana[607,608] investigated the probability of a particular word on a list being recalled when subjects were given the name of another word. The results showed (see Figure 1348.1) that the words immediately following the words presented were most likely to be recalled.

When subjects were asked to perform free recall of a list of words they had seen, successive recalled words tended to be related in some way (responses could be given in any word order) rather than being completely unrelated. A measure of pairwise similarity between the words presented was calculated using latent semantic analysis. The results showed that these LSA similarity values were highly predictive of the order in which subjects recalled words.

What are the costs and benefits of putting declarations in a particular order? As discussed elsewhere developers tend to read source on an as-needed basis. A developer is unlikely to need to read a declaration unless it declares an identifier that is referenced from other source that is currently being read. Reading an identifier's declaration, once found, may in turn create the need to read other identifier declarations.

To locate an identifier using a text editor, a developer might go to the top of the file and use a search command to find the first occurrence. Within an IDE, it is often possible to click on an identifier to bring up a window containing its declaration. A developer might also perform a quick visual search.

If the information required relates to a single identifier, the cost is the search time for that identifier declaration. The cost of obtaining information on N identifiers can be much greater than N times the search cost of a single identifier declaration. Reading a declaration can be like walking a tree—one declaration leading to another and then back to the original for more information extraction.

Having all related declarations visible on the screen at the same time (perhaps in multiple windows) minimizes the keyboard and mouse activity needed to switch between different declarations.
