matching entity, the program is ill-formed. Otherwise, if no matching entity is found, the block scope entity receives external linkage. [Example:

```
static void f();
static int i = 0;       // #1
void g() {
    extern void f();    // internal linkage
    int i;              // #2 i has no linkage
    {
        extern void f();  // internal linkage
        extern int i;     // #3 external linkage
    }
}
```

There are three objects named i in this program. The object with internal linkage introduced by the declaration in global scope (line #1), the object with automatic storage duration and no linkage introduced by the declaration on line #2, and the object with static storage duration and external linkage introduced by the declaration on line #3. — end example]

+   7 When a block scope declaration of an entity with linkage is not found to refer to some other declaration, then that entity is a member of the innermost enclosing namespace. However such a declaration does not introduce the member name in its namespace scope. [Example:

```
namespace X {
    void p() {
        q();            // error: q not yet declared
        extern void q();  // q is a member of namespace X
    }

    void middle() {
        q();            // error: q not yet declared
    }

    void q() { /* ... */ }  // definition of X::q
}

void q() { /* ... */ }    // some other, unrelated q
```

— end example]

+   8 Names not covered by these rules have no linkage. Moreover, except as noted, a name declared at block scope (3.3.3) has no linkage. A type is said to have linkage if and only if:

+   - it is a class or enumeration type that is named (or has a name for linkage purposes (7.1.3)) and the name has linkage; or
+   - it is an unnamed class or enumeration member of a class with linkage; or
+   - it is a specialization of a class template (14)33; or
+   - it is a fundamental type (3.9.1); or
+   - it is a compound type (3.9.2) other than a class or enumeration, compounded exclusively from types that have linkage; or

(33) A class template always has external linkage, and the requirements of 14.3.1 and 14.3.2 ensure that the template arguments will also have appropriate linkage.

# § 3.5