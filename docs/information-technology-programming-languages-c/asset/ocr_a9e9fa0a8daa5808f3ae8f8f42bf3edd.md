storage-class-specifier:
static
thread_local
extern
mutable

At least one *storage-class-specifier* shall appear in a given *decl-specifier-seq*, except that *thread_local* may appear with *static* or *extern*. If *thread_local* appears in any declaration of a variable it shall be present in all declarations of that entity. If a *storage-class-specifier* appears in a *decl-specifier-seq*, there can be no *typedef* specifier in the same *decl-specifier-seq* and the *init-declarator-list* or *member-declarator-list* of the declaration shall not be empty (except for an anonymous union declared in a named namespace or in the global namespace, which shall be declared *static* (12.3.1)). The *storage-class-specifier* applies to the name declared by each *init-declarator* in the list and not to any names declared by other specifiers. A *storage-class-specifier* other than *thread_local* shall not be specified in an explicit specialization (17.7.3) or an explicit instantiation (17.7.2) directive.

2 [Note: A variable declared without a *storage-class-specifier* at block scope or declared as a function parameter has automatic storage duration by default (6.7.3). — *end note*]

3 The *thread_local* specifier indicates that the named entity has thread storage duration (6.7.2). It shall be applied only to the names of variables of namespace or block scope and to the names of static data members. When *thread_local* is applied to a variable of block scope the *storage-class-specifier* *static* is implied if no other *storage-class-specifier* appears in the *decl-specifier-seq*.

4 The *static* specifier can be applied only to names of variables and functions and to anonymous unions (12.3.1). There can be no *static* function declarations within a block, nor any *static* function parameters. A *static* specifier used in the declaration of a variable declares the variable to have static storage duration (6.7.1), unless accompanied by the *thread_local* specifier, which declares the variable to have thread storage duration (6.7.2). A *static* specifier can be used in declarations of class members; 12.2.3 describes its effect. For the linkage of a name declared with a *static* specifier, see 6.5.

5 The *extern* specifier can be applied only to the names of variables and functions. The *extern* specifier cannot be used in the declaration of class members or function parameters. For the linkage of a name declared with an *extern* specifier, see 6.5. [Note: The *extern* keyword can also be used in explicit *instantiations* and *linkage-specifications*, but it is not a *storage-class-specifier* in such contexts. — *end note*]

6 The linkages implied by successive declarations for a given entity shall agree. That is, within a given scope, each declaration declaring the same variable name or the same overload of a function name shall imply the same linkage. Each function in a given set of overloaded functions can have a different linkage, however. [Example:

```
static char* f();        // f() has internal linkage
char* f()                // f() still has internal linkage
{ /* ... */ }

char* g();               // g() has external linkage
static char* g()         // error: inconsistent linkage
{ /* ... */ }

void h();                // external linkage
inline void h();         // external linkage

void l();                // external linkage
inline void l();         // external linkage

inline void n();         // external linkage
extern void n();         // external linkage
```