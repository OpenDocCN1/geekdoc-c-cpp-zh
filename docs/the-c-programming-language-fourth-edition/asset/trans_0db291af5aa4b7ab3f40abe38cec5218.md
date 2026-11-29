

```cpp
left_child = p;
else
// ...
}
// ...
};
```

```cpp
template<typename Val>
struct Node : Node_base<Node<Val>> {
// use derived class as part of its own base
Val v;
Node(Val vv);
// ...
};
```

这里，我们将派生类 `Node<Val>` 作为模板实参传递给其自身的基类（`Node_base`）。

这使得 `Node_base` 可以在其接口中使用 `Node<Val>`，甚至无需知道它的真实名称！

注意，`Node` 的布局是紧凑的。例如，`Node<double>` 大致等价于：

```cpp
struct Node_base_double {
double val;
Node_base_double* left_child;
Node_base_double* right_child;
};
```

不幸的是，采用这种设计，用户必须了解 `Node_base` 的操作以及所生成树的结构。例如：

```cpp
using My_node = Node<double>;
void user(const vector<double>& v)
{
My_node root;
int i = 0;
for (auto x : v) {
auto p = new My_node{x};
if (i++%2)
// choose where to insert
root.add_left(p);
else
root.add_right(p);
}
}
```

## 第 27.4.1 节

### 组合数据结构

然而，用户并不容易保持树的结构合理。通常，我们希望让树通过实现树平衡算法来自己处理这一点。然而，为了平衡树以便能够高效地搜索它，平衡器需要知道用户的值。

我们如何向设计中添加平衡器？我们可以将平衡策略硬编码到 `Node_base` 中，并让 `Node_base` “窥视”用户数据。例如，平衡树实现（如标准库 `map`）默认要求值类型提供小于运算。这样，`Node_base` 的操作就可以简单地使用 `<`：

```cpp
template<typename N>
struct Node_base {
static_assert(Totally_ordered<N>(), "Node_base: N must have a <");
N* left_child;
N* right_child;
Balancing_info bal;
Node_base();
void insert(N& n)
{
if (n<left_child)
// ... do something ...
else
// ... do something else ...
}
// ...
};
```

这样效果很好。事实上，我们在 `Node_base` 中内置的关于节点的信息越多，实现就越简单。特别地，我们可以用值类型而不是节点类型来参数化 `Node_base`（就像 `std::map` 所做的那样），这样树就会成为一个单一的紧凑包。然而，这样做并没有解决我们试图在这里解决的根本问题：如何组合来自多个分别指定的来源的信息。把所有内容写在一个地方回避了这个问题。

因此，让我们假设用户将希望操作节点（例如，将一个节点从一棵树移动到另一棵树），这样我们就不能简单地将用户数据存储到匿名节点中。让我们进一步假设，我们希望能够使用多种平衡算法，因此我们需要将平衡器作为参数。这些假设迫使我们面对根本问题。最简单的解决方案是让 `Node` 将值类型与平衡器类型组合起来。然而，`Node` 不需要使用平衡器，因此它只是将其传递给 `Node_base`：

## 模板与层次结构

# 第 27 章

```cpp
template<typename Val, typename Balance>
struct Search_node : public Node_base<Search_node<Val, Balance>, Balance>
{
Val val; // user data
search_node(Val v): val(v) {
};
};
```

`Balance` 在这里被提及两次，因为它既是节点类型的一部分，又因为 `Node_base` 需要创建 `Balance` 类型的对象：

```cpp
template<typename N, typename Balance>
struct Node_base : Balance {
N* left_child;
N* right_child;
Node_base();
void insert(N& n)
{
if (this->compare(n,left_child)) // use compare() from Balance
// ... do something ...
else
// ... do something else ...
}
// ...
};
```

我本可以使用 `Balance` 定义一个成员，而不是将其用作基类。然而，一些重要的平衡器不需要每节点数据，因此通过将 `Balance` 作为基类，我可以从空基类优化中受益。语言保证，如果基类没有非静态数据成员，那么在派生类对象中不会为其分配内存（§iso.1.8）。此外，这个设计与一个真实的二叉树框架 [Austern,2003] 相比只有细微的风格差异。我们可以这样使用这些类：

```cpp
struct Red_black_balance {
// data and operations needed to implement red-black trees
};

template<typename T>
using Rbnode = Search_node<T,Red_black_balance>; // type alias for red-black trees
Rbnode<double> my_root; // a red-black tree of doubles
using My_node = Rbnode<double>;
void user(const vector<double>& v)
{
for (auto x : v)
root.insert(*new My_node{x});
}
```

## 第 27.4.1 节

### 组合数据结构

节点的布局是紧凑的，我们可以轻松内联所有性能关键函数。我们通过稍微精细的定义集合所实现的是类型安全性和组合便利性。

与在数据结构或函数接口中引入 `void*` 的每种方法相比，这种精细设计都带来了性能优势。这样的 `void*` 用法会禁用有价值的基于类型的优化技术。在平衡二叉树实现的关键部分选择低级（C 风格）编程技术意味着显著的运行时开销。

我们将平衡器作为单独的模板实参传递：

```cpp
template<typename N, typename Balance>
struct Node_base : Balance {
// ...
};

template<typename Val, typename Balance>
struct Search_node
: public Node_base<Search_node<Val, Balance>, Balance>
{
// ...
};
```

有些人觉得这清晰、显式且通用；另一些人则觉得它冗长且令人困惑。另一种选择是将平衡器作为关联类型（`Search_node` 的成员类型）形式的隐式参数：

```cpp
template<typename N>
struct Node_base : N::balance_type {
// use N's balance_type
// ...
};

template<typename Val, typename Balance>
struct Search_node
: public Node_base<Search_node<Val,Balance>>
{
using balance_type = Balance;
// ...
};
```

这种技术在标准库中被大量使用，以最小化显式模板实参。

从基类派生的技术非常古老。它在 ARM（1989）中被提及，并且有时在早期数学软件 [Barton,1994] 中使用后被称为 *Barton-Nackman 技巧*。吉姆·科普利恩称其为 *奇异递归模板模式*（CRTP）[Coplien,1995]。

## 27.4.2 线性化类层次结构

§27.4.1 中的 `Search_node` 示例使用其模板来压缩其表示并避免使用 `void*`。这些技术通用且非常有用。特别是，许多处理树的程序依赖它来获得类型安全性和性能。例如，“内部程序表示”（IPR）[DosReis,2011] 是一种将 C++ 代码表示为带类型的抽象语法树的通用且系统化的表示。它大量使用模板参数作为基类，既作为实现辅助（实现继承），又以经典面向对象的方式提供抽象接口（接口继承）。该设计应对了一系列困难的标准，包括节点的紧凑性（可能有数百万个节点）、优化的内存管理、访问速度（不引入不必要的间接层或节点）、类型安全性、多态接口和通用性。

用户看到的是抽象类的层次结构，它提供了完美的封装和清晰的功能接口，表示程序的语义。例如，变量是声明，声明是语句，语句是表达式，表达式是节点：

`Var --> Decl --> Stmt --> Expr --> Node`

显然，IPR 的设计中已经做了一些泛化，因为在 ISO C++ 中语句不能用作表达式。

此外，还有一个并行的具体类层次结构，为接口层次结构中的类提供紧凑且高效的实现：

`impl::Var --> impl::Decl --> impl::Stmt --> impl::Expr --> impl::Node`

总的来说，大约有 80 个叶子类（如 `Var`、`If_stmt` 和 `Multiply`）和大约 20 个泛化类（如 `Decl`、`Unary` 和 `impl::Stmt`）。

设计的最初尝试是经典的多继承“菱形”层次结构（使用实线箭头表示接口继承

