```
struct X { int a; };
struct Y { int a; };
X a1;
Y a2;
int a3;
```

declares three variables of three different types. This implies that

```
a1 = a2; // error: Y assigned to X
a1 = a3; // error: int assigned to X
```

are type mismatches, and that

```
int f(X);
int f(Y);
```

declare an overloaded (Clause 13) function f() and not simply a single function f() twice. For the same reason,

```
struct S { int a; };
struct S { int a; }; // error, double definition
```

is ill-formed because it defines S twice. — end example]

+   2 A class declaration introduces the class name into the scope where it is declared and hides any class, variable, function, or other declaration of that name in an enclosing scope (3.3). If a class name is declared in a scope where a variable, function, or enumerator of the same name is also declared, then when both declarations are in scope, the class can be referred to only using an elaborated-type-specifier (3.4.4). [ Example:

```
struct stat {
// ...
};
```

```
stat gstat; // use plain stat to define variable
```

```
int stat(struct stat*); // redeclare stat as function
```

```
void f() {
struct stat* ps; // struct prefix needed to name struct stat
stat(ps); // call stat()
}
```

— end example] A declaration consisting solely of class-key identifier ; is either a redeclaration of the name in the current scope or a forward declaration of the identifier as a class name. It introduces the class name into the current scope. [ Example:

```
struct s { int a; };
```

```
void g() {
struct s; // hide global struct s with a block-scope declaration
s* p; // refer to local struct s
struct s { char* p; }; // define local struct s
struct s; // redeclaration, has no effect
}
```

— end example] [ Note: Such declarations allow definition of classes that refer to each other. [ Example:

```
class Vector;
class Matrix {
// ...
friend Vector operator*(const Matrix&, const Vector&);
};
```