```
```cpp
virtual const Region& home_region() const = 0;
ptg10564057
virtual const Region& lexical_region() const = 0;
virtual bool has_initializer() const = 0;
virtual const Expr& initializer() const = 0;
// ...
```
```

```
```cpp
protected:
Decl(Category y_code c) : Stmt(c) { }
};
```
```

As you might expect, **Decl** is one of the central notions when it comes to representing C++ code.

This is where you find scope information, storage classes, access specifiers, initializers, etc.

Finally, we can define a class to represent a variable (**Var**) as a leaf class (most derived class) of our interface hierarchy:

# Section 27.4.2

# Linearizing Class Hierarchies

```
```cpp
struct ipr::Var : Category<var_cat, Decl> {
};
```
```

Basically, **Category** is a notational aid with the effect of deriving **Var** from **Decl** and giving the **Category_code** used to optimize **Node** type