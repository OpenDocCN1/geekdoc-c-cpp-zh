classes derived from class `Visitor`. The nodes are a hierarchy of classes with a virtual function `accept()` that takes `Visitor`s. For this example, I use a hierarchy of `Node`s that describe language constructs, as is common in tools based on abstract syntax trees (ASTs):

```
```cpp
class Visitor;

class Node {
public:
    virtual void accept(Visitor&) = 0;
};

class Expr : public Node {
public:
    void accept(Visitor&) override;
};

class Stmt : public Node {
public:
    void accept(Visitor&) override;
};
```
```

So far, so good: the `Node` hierarchy simply provides a virtual function `accept()` that takes a `Visitor&` argument representing what should be done to a `Node` of a given type.

I do not use `const` here, because in general an operation from a `Visitor` may update either the `Node` “visited” or the `Visitor` itself.

Now the `Node`’s `accept()` performs the double-dispatch trick and passes the `Node` itself to the `Visitor`’s `accept()`:

```
```cpp
void Expr::accept(Visitor& v) { v.accept(this); }
void Stmt::accept(Visitor& v) { v.accept(this); }
```
```

The `Visitor` declares a set of operations:

```
```cpp
class Visitor {
public:
    virtual void accept(Expr&) = 0;
    virtual void accept(Stmt&) = 0;
};
```
```

We can then define sets of operations by deriving from `Visitor` and overriding its `accept()` functions. For example:

```
```cpp
class Do1_visitor : public Visitor {
    void accept(Expr&) { cout << "do1 to Expr\n"; }
    void accept(Stmt&) { cout << "do1 to Stmt\n"; }
};

class Do2_visitor : public Visitor {
    void accept(Expr&) { cout << "do2 to Expr\n"; }
    void accept(Stmt&) { cout << "do2 to Stmt\n"; }
};
```
```