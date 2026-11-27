
## 7 Declarations [dcl.dcl]

1 Declarations generally specify how names are to be interpreted. Declarations have the form

```
declaration-seq:
declaration
declaration-seq declaration
declaration:
block-declaration
function-declaration
function-definition
template-declaration
deduction-guide
explicit-instantiation
explicit-specialization
linkage-specification
namespace-definition
empty-declaration
attribute-declaration
block-declaration:
simple-declaration
asm-definition
namespace-alias-definition
using-declaration
using-directive
static_assert-declaration
alias-declaration
opaque-enum-declaration
function-declaration:
attribute-specifier-seq_opt decl-specifier-seq declarator ;
alias-declaration:
using identifier attribute-specifier-seq_opt = defining-type-id ;
simple-declaration:
decl-specifier-seq init-declarator-list_opt ;
attribute-specifier-seq decl-specifier-seq init-declarator-list ;
attribute-specifier-seq_opt decl-specifier-seq ref-qualifier_opt [ identifier-list ] initializer ;
static_assert-declaration:
static_assert ( constant-expression ) ;
static_assert ( constant-expression , string-literal ) ;
empty-declaration:
;
attribute-declaration:
attribute-specifier-seq ;
```

[ Note: asm-definitions are described in 7.4, and linkage-specifications are described in 7.5. Function-definitions are described in 8.4 and template-declarations and deduction-guides are described in Clause 14. Namespace-definitions are described in 7.3.1, using-declarations are described in 7.3.3 and using-directives are described in 7.3.4. — end note ]

A simple-declaration or function-declaration of the form
attribute-specifier-seqopt decl-specifier-seqopt init-declarator-listopt ;
is divided into three parts. Attributes are described in 7.6. decl-specifiers, the principal components of a
decl-specifier-seq, are described in 7.1. declarators, the components of an init-declarator-list, are described
in Clause 8. The attribute-specifier-seq appertains to each of the entities declared by the declarators of the
init-declarator-list. [Note: In the declaration for an entity, attributes appertaining to that entity may appear
at the start of the declaration and after the declarator-id for that declaration. — end note ] [Example:
[[noreturn]] void f [[noreturn]] (); // OK
— end example ]

Except where otherwise specified, the meaning of an attribute-declaration is implementation-defined.

A declaration occurs in a scope (3.3); the scope rules are summarized in 3.4. A declaration that declares a
function or defines a class, namespace, template, or function also has one or more scopes nested within it.
These nested scopes, in turn, can have declarations nested within them. Unless otherwise stated, utterances
in Clause 7 about components in, of, or contained by a declaration or subcomponent thereof refer only to
those components of the declaration that are not nested within scopes nested within a declaration.

In a simple-declaration, the optional init-declarator-list can be omitted only when declaring a class (Clause 9)
or enumeration (7.2), that is, when the decl-specifier-seq contains either a class-specifier, an elaborated-
type-specifier with a class-key (9.1), or an enum-specifier. In these cases and whenever a class-specifier or
enum-specifier is present in the decl-specifier-seq, the identifiers in these specifiers are among the names being
declared by the declaration (as class-names, enum-names, or enumerators, depending on the syntax). In
such cases, the decl-specifier-seq shall introduce one or more names into the program, or shall redeclare a
name introduced by a previous declaration. [Example:
enum { }; // ill-formed
typedef class { }; // ill-formed
— end example ]

In a static_assert-declaration, the constant-expression shall be a contextually converted constant expression
of type bool (5.20). If the value of the expression when so converted is true, the declaration has no effect.
Otherwise, the program is ill-formed, and the resulting diagnostic message (1.4) shall include the text of the
string-literal, if one is supplied, except that characters not in the basic source character set (2.3) are not
required to appear in the diagnostic message. [Example:
static_assert(char(-1) < 0, "this library requires plain 'char' to be signed");
— end example ]

An empty-declaration has no effect.

A simple-declaration with an identifier-list is called a decomposition declaration (8.5). The decl-specifier-seq
shall contain only the type-specifier auto (7.1.7.4) and cv-qualifiers. The initializer shall be of the form "= assignment-expression", of the form "{ assignment-expression }", or of the form "( assignment-expression )",
where the assignment-expression is of array or non-union class type.

Each init-declarator in the init-declarator-list contains exactly one declarator-id, which is the name declared by
that init-declarator and hence one of the names declared by the declaration. The defining-type-specifiers (7.1.7)
in the decl-specifier-seq and the recursive declarator structure of the init-declarator describe a type (8.3),
which is then associated with the name being declared by the init-declarator.

If the decl-specifier-seq contains the typedef specifier, the declaration is called a typedef declaration and the
name of each init-declarator is declared to be a typedef-name, synonymous with its associated type (7.1.3). If
the decl-specifier-seq contains no typedef specifier, the declaration is called a function declaration if the type
associated with the name is a function type (8.3.5) and an object declaration otherwise.

11 Syntactic components beyond those found in the general form of declaration are added to a function declaration to make a function-definition. An object declaration, however, is also a definition unless it contains the extern specifier and has no initializer (3.1). A definition causes the appropriate amount of storage to be reserved and any appropriate initialization (8.6) to be done.

12 A function declaration shall declare a constructor, destructor, or conversion function.93) [Note: A function declaration can only be used in a template-declaration (Clause 14), explicit-instantiation (14.7.2), or explicit-specialization (14.7.3). — end note]

### 7.1 Specifiers

1 The specifiers that can be used in a declaration are

```
decl-specifier:
storage-class-specifier
defining-type-specifier
function-specifier
friend
typedef
constexpr
inline
```

```
decl-specifier-seq:
decl-specifier attribute-specifier-seqopt
decl-specifier decl-specifier-seq
```

The optional attribute-specifier-seq in a decl-specifier-seq appertains to the type determined by the preceding decl-specifiers (8.3). The attribute-specifier-seq affects the type only for the declaration it appears in, not other declarations involving the same type.

- 2 Each decl-specifier shall appear at most once in a complete decl-specifier-seq, except that long may appear twice.

- 3 If a type-name is encountered while parsing a decl-specifier-seq, it is interpreted as part of the decl-specifier-seq if and only if there is no previous defining-type-specifier other than a cv-qualifier in the decl-specifier-seq. The sequence shall be self-consistent as described below. [Example:

```
typedef char* Pc;
static Pc; // error: name missing
```

Here, the declaration static Pc is ill-formed because no name was specified for the static variable of type Pc. To get a variable called Pc, a type-specifier (other than const or volatile) has to be present to indicate that the typedef-name Pc is the name being (re)declared, rather than being part of the decl-specifier sequence. For another example,

```
void f(const Pc); // void f(char* const) (not const char*)
void g(const const Pc); // void g(const const int)
```

— end example]

- 4 [Note: Since signed, unsigned, long, and short by default imply int, a type-name appearing after one of these specifiers is treated as the name being (re)declared. [Example:

```
void h(unsigned Pc); // void h(unsigned int)
void k(unsigned int Pc); // void k(unsigned int)
```

— end example] — end note]

### 7.1.1 Storage class specifiers

1 The storage class specifiers are

(93) The "implicit int" rule of C is no longer supported.
