We can test by making a **vector of pairs** of pointers to ensure that run-time type resolution is used:

```
```cpp
void test(Expr& e, Stmt& s)
{
    vector<pair<Node*,Visitor*>> vn {(&e,&do1), {&s,&do1}, {&e,&do2}, {&s,&do2}};
    for (auto p : vn)
        p.first->accept(*p.second);
}
```
```

We get:

+   - do1 to Expr
+   - do1 to Stmt
+   - do2 to Expr
+   - do2 to Stmt

As opposed to the simple double dispatch, the visitor pattern is heavily used in real-world program-
ming. It is only mildly intrusive (the accept() function), and many variations on the basic idea are
used. However, many operations on class hierarchies are hard to express as visitors. For example,
an operation that needs access to multiple nodes of different types in a graph cannot be trivially
implemented as a visitor. So, I consider the visitor pattern an inelegant workaround. Alternatives
exist, for example, [Solkidky,2012], but not in plain C++11.

Most alternatives to visitors in C++ are based on the idea of explicit iteration over a homoge-
neous data structure (e.g., a vector or a graph of nodes containing pointers to polymorphic types).
At each element or node, a call of a virtual function can perform the desired operation, or some
optimization based on stored data can be applied (e.g., see §27.4.2).

# ## 22.4 Construction and Destruction

A class object is more than simply a region of memory (§6.4). A class object is built from “raw
memory” by its constructors, and it reverts to “raw memory” as its destructors are executed. Con-
struction is bottom-up, destruction is top-down, and a class object is an object to the extent that it
has been constructed or destroyed. This order is necessary to ensure that an object is not accessed
before it has been initialized. It is unwise to try to access base and member objects early or out of
order through “clever” pointer manipulation (§17.2.3). The order of construction and destruction
is reflected in the rules for RTTI, exception handling (§13.3), and virtual functions (§20.3.2).