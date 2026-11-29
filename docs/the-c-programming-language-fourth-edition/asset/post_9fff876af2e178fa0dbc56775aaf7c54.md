
and dotted arrows for implementation inheritance):

| Node | impl::Node |
|---|---|
| Expr | impl::Expr |
| Stmt | impl::Stmt |
| Decl | impl::Decl |
| Var | impl::Var |

That worked but led to excessive memory overhead: the nodes were too large because of data needed to navigate the virtual bases. In addition, programs were seriously slowed down by the many indirections to access the many virtual bases in each object (§21.3.5).

## Section 27.4.2

### Linearizing Class Hierarchies

Node

impl::Node

- Expr
- impl::Expr
- Stmt
- impl::Stmt
- Decl
- impl::Decl
- Var
- impl::Var

For the full set of classes the chain of derivation becomes:

- impl::Var ->
- impl::Decl<impl::Var> ->
- impl::Stmt<impl::Var> ->
- impl::Expr<impl::Var> ->
- impl::Node<impl::Var> ->
- ipr::Var ->
- ipr::Decl ->
- ipr::Stmt ->
- ipr::Expr ->
- ipr::Node

This is represented as a compact object with no internal “management data” except the single vptr (§3.2.3, §20.3.2).

I will show how that is done. The interface hierarchy, defined in namespace ipr is described first. Starting from the bottom, a Node holds data used to optimize traversal and Node type identification (the code_category) and to ease storage of IPR graphs in files (the node_id). These are fairly typical “implementation details” hidden from the users. What a user will know is that every node in an IPR graph has a unique base of type Node and that this can be used to implement operations using the visitor pattern [Gamma,1994] (§22.3):

```cpp
struct ipr::Node {
  const int node_id;
  const Category_code category;
  virtual void accept(Visitor&) const = 0; // hook for visitor classes

protected:
  Node(Category_code);
};
```

Node is meant to be used as a base class only, so its constructor is protected. It also has a pure virtual function, so it cannot be instantiated except as a base class.

An expression (Expr) is a Node that has a type:

```cpp
struct ipr::Expr : Node {
  virtual const Type& type() const = 0;

protected:
  Expr(Category_code c) : Node(c) { };
};
```

Obviously, this is quite a generalization of C++ because it implies that even statements and types have types: it is an aim of the IPR to represent all of C++ without implementing all of C++’s irregularities and limitations.

A statement (Stmt) is an Expr that has a source file location and can be annotated with various information:

```cpp
struct ipr::Stmt : Expr {
  virtual const Unit_location& unit_location() const = 0; // line in file
  virtual const Source_location& source_location() const = 0; // file
  virtual const Sequence<Annotation>& annotation() const = 0;

protected:
  Stmt(Category_code c) : Expr(c) { }
};
```

A declaration (Decl) is a Stmt that introduces a name:

```cpp
struct ipr::Decl : Stmt {
  enum Specifier { /* storage class, virtual, access control, etc. */ };
  virtual Specifier specifiers() const = 0;
  virtual const Linkage& lang_linkage() const = 0;
  virtual const Name& name() const = 0;
  virtual const Region& home_region() const = 0;
  virtual const Region& lexical_region() const = 0;
  virtual bool has_initializer() const = 0;
  virtual const Expr& initializer() const = 0;
  // ...

protected:
  Decl(Category_code c) : Stmt(c) { }
};
```

As you might expect, **Decl** is one of the central notions when it comes to representing C++ code.

This is where you find scope information, storage classes, access specifiers, initializers, etc.

Finally, we can define a class to represent a variable (**Var**) as a leaf class (most derived class) of our interface hierarchy:

```cpp
struct ipr::Var : Category<var_cat, Decl> {
};
```

Basically, **Category** is a notational aid with the effect of deriving **Var** from **Decl** and giving the **Category_code** used to optimize **Node** type identification:

```cpp
template<Category_code Cat, typename T = Expr>
struct Category : T {
protected:
  Category() : T(Cat) {}
};
```

Every data member is a Var. That includes global, namespace, local, and class static variables and constants.

Compared to representations you find in compilers, this interface is tiny. Except for some data for optimizations in Node, this is just a set of classes with pure virtual functions. Note that it is a single hierarchy with no virtual base classes. It is a straightforward object-oriented design. However, implementing this simply, efficiently, and maintainably is not easy, and IPR’s solution is certainly not what an experienced object-oriented designer would first think of.

For each IPR interface class (in ipr), there is a corresponding implementation class (in impl).

For example:

```cpp
template<typename T>
struct impl::Node : T {
  using Interface = T; // make the template argument type available to users
  void accept(ipr::Visitor& v) const override { v.visit(*this); }
};
```

The “trick” is to establish the correspondence between the ipr nodes and the impl nodes. In particular, the impl nodes must provide the necessary data members and override the abstract virtual functions in the ipr nodes. For impl::Node, we can see that if T is an ipr::Node or any class derived from ipr::Node, then the accept() function is properly overridden.

Now, we can proceed to provide implementation classes for the rest of the ipr interface classes:

```cpp
template<typename Interface>
struct impl::Expr : impl::Node<Interface> {
  const ipr::Type* constraint; // constraint is the type of the expression
  Expr() : constraint(0) { }
  const ipr::Type& type() const override { return *util::check(constraint); }
};
```

If the Interface argument is an ipr::Expr or any class derived from ipr::Expr, then impl::Expr is an implementation for ipr::Expr. We can make sure of that. Since ipr::Expr is derived from ipr::Node, this implies that impl::Node gets the ipr::Node base class that it needs.

In other words, we have managed to provide implementations for two (different) interface classes. We can proceed in this manner:

```cpp
template<typename S>
struct impl::Stmt : S {
  ipr::Unit_location unit_locus; // logical position in translation unit
  ipr::Source_location src_locus; // source file, line, and column
  ref_sequence<ipr::Annotation> notes;

  const ipr::Unit_location& unit_location() const override { return unit_locus; }
  const ipr::Source_location& source_location() const override { return src_locus; }
  const ipr::Sequence<ipr::Annotation>& annotation() const override { return notes; }
};
```

That is, impl::Stmt provides the three data items needed to implement ipr::Stmt's interface and overrides ipr::Stmt's three virtual functions to do so.

Basically, all impl classes follow Stmt's pattern:

```cpp
template<typename D>
struct impl::Decl : Stmt<Node<D>> {
  basic_decl_data<D> decl_data;
  ipr::Named_map* pat;
  val_sequence<ipr::Substitution> args;

  Decl() : decl_data(0), pat(0) {}

  const ipr::Sequence<ipr::Substitution>& substitutions() const { return args; }
  const ipr::Named_map& generating_map() const override { return *util::check(pat); }
  const ipr::Linkage& lang_linkage() const override;
  const ipr::Region& home_region() const override;
};
```

Finally, we can define the leaf class impl::Var:

```cpp
struct Var : impl::Decl<ipr::Var> {
  const ipr::Expr* init;
  const ipr::Region* lexreg;

  Var();

  bool has_initializer() const override;
  const ipr::Expr& initializer() const override;
  const ipr::Region& lexical_region() const override;
};
```

Note that Var is not a template; it is a user-level abstraction in our application. The implementation of Var is an example of generic programming, but its use is classical object-oriented programming.

The combination of inheritance and parameterization is powerful. This expressive power can lead to confusion for beginners and occasionally even for experienced programmers when faced with a new application area. However, the benefits of the combination are concrete: type safety, performance, and minimal source code size. The extensibility offered by class hierarchies and virtual functions is not compromised.
