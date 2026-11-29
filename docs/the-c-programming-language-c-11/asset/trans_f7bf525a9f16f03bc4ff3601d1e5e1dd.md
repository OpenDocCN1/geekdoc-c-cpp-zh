

带类型的抽象语法树。它大量使用模板参数作为基类，既作为实现辅助（实现继承），也以经典面向对象的方式提供抽象接口（接口继承）。该设计解决了一组困难的标准，包括节点的紧凑性（可能有数百万个节点）、优化的内存管理、访问速度（不要引入不必要的间接或节点）、类型安全、多态接口和通用性。

用户看到一组抽象类的层次结构，提供完美的封装和干净的功能接口，表示程序的语义。例如，一个变量是一个声明，它是一个语句，它是一个表达式，它是一个节点：

```
Var -> Decl -> Stmt -> Expr -> Node
```

显然，在IPR的设计中已经进行了一些泛化，因为在ISO C++中，语句不能用作表达式。

此外，还有一个具体类的并行层次结构，为接口层次结构中的类提供紧凑高效的实现：

```
impl::Var -> impl::Decl -> impl::Stmt -> impl::Expr -> impl::Node
```

总共有大约80个叶子类（例如 Var、If_stmt 和 Multiply）和大约20个泛化（例如 Decl、Unary 和 impl::Stmt）。

第一个设计尝试是经典的多重继承“菱形”层次结构（使用实箭头表示接口继承，使用虚箭头表示实现继承）：

![](img/998771956065977f4779cce408a47b13_786_0.png)

这可行，但导致了过大的内存开销：节点太大，因为需要导航虚基类的数据。此外，程序因访问每个对象中众多虚基类的多重间接而严重减慢（§21.3.5）。

解决方案是将双层次结构线性化，以便不使用虚基类：

![](img/998771956065977f4779cce408a47b13_787_0.png)

对于完整的类集，派生链变为：

```
impl::Var ->
    impl::Decl::impl::Var ->
    impl::Stmt::impl::Var ->
    impl::Expr::impl::Var ->
    impl::Node::impl::Var ->
    ipr::Var ->
    ipr::Decl ->
    ipr::Stmt ->
    ipr::Expr ->
    ipr::Node
```

这表示为一个紧凑对象，除了单个vptr（§3.2.3，§20.3.2）外没有内部“管理数据”。

我将展示如何实现这一点。首先描述在命名空间 ipr 中定义的接口层次结构。从底部开始，Node 保存用于优化遍历和节点类型识别（“code_category”）的数据，并用于方便将 IPR 图存储在文件中（node_id）。这些相当典型的“实现细节”对用户隐藏。用户知道的是，IPR 图中的每个节点都有一个类型为 Node 的唯一基类，并且可以使用访问者模式 [Gamma,1994]（§22.3）来实现操作：

```cpp
struct ipr::Node {
    const int node_id;
    const Category_code category;
    virtual void accept(Visitor&) const = 0; // hook for visitor classes
protected:
    Node(Category_code);
};
```

Node 仅旨在作为基类使用，因此其构造函数是受保护的。它还有一个纯虚函数，因此除非作为基类，否则无法实例化。

表达式（Expr）是具有类型的 Node：

```cpp
struct ipr::Expr : Node {
    virtual const Type& type() const = 0;
protected:
    Expr(Category_code c) : Node(c) {}
};
```

显然，这对 C++ 来说是一种相当大的泛化，因为它暗示即使语句和类型也有类型：IPR 的目标是表示所有 C++，而不必实现 C++ 的所有不规则性和限制。

语句（Stmt）是具有源文件位置并可以用各种信息进行注释的 Expr：

```cpp
struct ipr::Stmt : Expr {
    virtual const Unit_location& unit_location() const = 0; // line in file
    virtual const Source_location& source_location() const = 0; // if file
    virtual const Sequence<Annotation>& annotation() const = 0;
protected:
    Stmt(Category_code c) : Expr(c) {}
};
```

声明（Decl）是引入名称的 Stmt：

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
    Decl(Category_code c) : Stmt(c) {}
};
```

如您所料，Decl 是表示 C++ 代码时的核心概念之一。这里包含作用域信息、存储类、访问说明符、初始化器等。

最后，我们可以定义一个类来表示变量（Var），作为我们接口层次结构的叶子类（最派生类）：

```cpp
struct ipr::Var : Category<var_cat, Decl> {
};
```

基本上，Category 是一种记号辅助工具，其效果是将 Var 从 Decl 派生，并提供用于优化节点类型识别的 Category_code：

```cpp
template<Category Cat, typename T>
struct Category : T {
protected:
    Category() : T(Cat) { }
};
```

每个数据成员都是一个 Var。这包括全局、命名空间、局部和类静态变量及常量。

与编译器中常见的表示相比，这个接口非常小。除了 Node 中用于优化的一些数据外，这只是一组带有纯虚函数的类。请注意，这是一个没有虚基类的单一层次结构。这是一种直接的面向对象设计。然而，以简单、高效且易于维护的方式实现它并不容易，IPR 的解决方案当然不是经验丰富的面向对象设计师首先想到的方案。

对于每个 IPR 接口类（在 ipr 中），都有一个相应的实现类（在 impl 中）。例如：

```cpp
template<typename T>
struct impl::Node : T {
    using Interface = T; // I make the template argument type available to users
    void accept(ipr::Visitor& v) const override { v.visit(*this); }
};
```

“诀窍”是建立 ipr 节点和 impl 节点之间的对应关系。特别是，impl 节点必须提供必要的数据成员并覆盖 ipr 节点中的抽象虚函数。对于 impl::Node，我们可以看到，如果 T 是 ipr::Node 或任何从 ipr::Node 派生的类，那么 accept() 函数会被正确覆盖。

现在，我们可以继续为其余的 ipr 接口类提供实现类：

```cpp
template<typename Interface>
struct impl::Expr : impl::Node<Interface> {
    const ipr::Type* constraint; // The constraint is the type of the expression

    Expr() : constraint(0) { }

    const ipr::Type& type() const override { return *util::check(constraint); }
};
```

如果 Interface 参数是 ipr::Expr 或任何从 ipr::Expr 派生的类，那么 impl::Expr 就是 ipr::Expr 的一个实现。我们可以确保这一点。由于 ipr::Expr 派生自 ipr::Node，这意味着 impl::Node 获得了它需要的 ipr::Node 基类。

换句话说，我们已经成功为两个（不同的）接口类提供了实现。我们可以按此方式继续：

```cpp
template<typename S>
struct impl::Stmt : S {
  impl::Unit_location unit_locus;    // logical position in translation unit
  impl::Source_location src_locus;   // source file, line, and column
  ref<sequence<ipr::Annotation>> notes;

  const impl::Unit_location& unit_location() const override { return unit_locus; }
  const impl::Source_location& source_location() const override { return src_locus; }
  const impl::Sequence<ipr::Annotation>& annotation() const override { return notes; }
};
```

也就是说，impl::Stmt 提供了实现 impl::Stmt 接口所需的三个数据项，并覆盖了 impl::Stmt 的三个虚函数以实现此功能。

基本上，所有 impl 类都遵循 Stmt 的模式：

```cpp
template<typename D>
struct impl::Decl : Stmt<Node<D>> {
  basic_decl_data<> decl_data;
  impl::Named_map pat;
  val<sequence<ipr::Substitution>> args;

  Decl() : decl_data(0), pat(0) { }

  const impl::Sequence<ipr::Substitution>& substitutions() const { return args; }
  const impl::Named_map& generating_map() const override { return util::check(pat); }
  const impl::Linkage& lang_linkage() const override;
  const impl::Region& home_region() const override;
};
```

最后，我们可以定义叶子类 impl::Var：

```cpp
struct Var : impl::Decl<impl::Var> {
  const impl::Expr* init;
  const impl::Region& lexreg;

  Var();

  bool has_initializer() const override;
  const impl::Expr& initializer() const override;
  const impl::Region& lexical_region() const override;
};
```

请注意，Var 不是模板；它是我们应用程序中的用户级抽象。Var 的实现是泛型编程的示例，但其使用是经典的面向对象编程。

继承与参数化的结合是强大的。这种表达能力可能会让初学者感到困惑，偶尔甚至会让面对新应用领域的有经验的程序员感到困惑。然而，这种结合的好处是具体的：类型安全、性能和最小的源代码大小。类层次结构和虚函数提供的可扩展性并未受到影响。

