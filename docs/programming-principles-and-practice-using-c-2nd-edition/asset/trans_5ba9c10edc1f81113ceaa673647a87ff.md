

一个向量，但不进行内存管理。在概述这样的接口类之前，让我们考虑一下我们希望从中得到什么：

- 它是内存中对象的引用（它不拥有对象、不分配对象、不删除对象，等等）。
- 它“知道”自己的大小（因此可能进行范围检查）。
- 它“知道”其元素的确切类型（因此不能成为类型错误的来源）。
- 传递（复制）它的开销与 (pointer,count) 对一样低。
- 它不会隐式转换为指针。
- 很容易表示接口对象所描述的元素范围中的子范围。
- 它与内置数组一样易于使用。

我们只能近似实现“与内置数组一样易于使用”。我们不希望它使用起来太容易，以至于错误开始变得可能。

下面是这样一个类：

```
template<typename T>
class Array_ref {
public:
	Array_ref(T* pp, int s) :p(pp), sz(s) { }

	T& operator[](int n) { return p[n]; }
	const T& operator[](int n) const { return p[n]; }

	bool assign(Array_ref a)
	{
		if (a.sz!=sz) return false;
		for (int i=0; i<sz; ++i) { p[i]=a.p[i]; }
		return true;
	}

	void reset(Array_ref a) { reset(a.p,a.sz); }
	void reset(T* pp, int s) { p=pp; sz=s; }

	int size() const { return sz; }

	// default copy operations:
	// Array_ref doesn't own any resources
	// Array_ref has reference semantics

private:
	T* p;
	int sz;
};
```

Array_ref 接近最小化：

- 没有 push_back()（那将需要自由存储）和没有 at()（那将需要异常）。
- Array_ref 是一种引用形式，因此复制只是复制 (p, sz)。
- 通过用不同的数组初始化，我们可以拥有类型相同但大小不同的 Array_ref。
- 通过使用 reset() 更新 (p, sz)，我们可以更改现有 Array_ref 的大小（许多算法需要指定子范围）。
- 没有迭代器接口（但如果需要，可以轻松添加）。事实上，Array_ref 在概念上非常接近由两个迭代器描述的范围。

Array_ref 不拥有其元素；它不进行内存管理；它只是访问和传递元素序列的一种机制。在这方面，它与标准库 array（§20.9）不同。

为了方便创建 Array_ref，我们提供了一些有用的辅助函数：

```
template<typename T> Array_ref<T> make_ref(T* pp, int s)
{
    return (pp) ? Array_ref<T>(pp,s) : Array_ref<T>(nullptr,0);
}
```

如果用指针初始化 Array_ref，我们必须显式提供大小。这是一个明显的弱点，因为它给了我们提供错误大小的机会。它还给了我们使用指针的机会，该指针是派生类数组向基类指针的隐式转换的结果，例如 Polygon[40] 到 Shape*（§25.4.2 中的原始可怕问题），但有时我们只能信任程序员。

我们决定对空指针保持谨慎（因为它们是问题的常见来源），并且对空向量采取了类似的预防措施：

```
template<typename T> Array_ref<T> make_ref(vector<T>& v)
{
    return (v.size()) ? Array_ref<T>(&v[0],v.size()) : Array_ref<T>(nullptr,0);
}
```

其思想是传递向量的元素数组。我们在这里关注 vector，尽管它在 Array_ref 可能有用的那种系统中通常不合适。原因是它与可在那里使用的容器共享关键属性（例如，基于池的容器；参见 §25.3.3）。

最后，我们处理编译器知道大小的内置数组：

```
template <typename T, int s> Array_ref<T> make_ref(T (&pp)[s])
{
    return Array_ref<T>(pp,s);
}
```

奇怪的 T(&pp)[s] 记法将参数 pp 声明为类型 T 的 s 个元素的数组的引用。这允许我们用数组初始化 Array_ref，同时记住其大小。我们不能声明空数组，因此不需要测试零个元素：

```
Polygon ar[0]; // error: no elements
```

有了 Array_ref，我们可以尝试重写我们的示例：

```
void better(Array_ref<Shape> a)
{
    for (int i = 0; i<a.size(); ++i) a[i].draw();
}
```

```
void f(Shape* q, vector<Circle>& s0)
{
    Polygon s1[10];
    Shape s2[20];
    // initialize
    Shape* p1 = new Rectangle{Point{0,0},Point{10,20}};
    better(make_ref(s0)); // error: Array_ref<Shape> required
    better(make_ref(s1)); // error: Array_ref<Shape> required
    better(make_ref(s2)); // OK: no conversion required
    better(make_ref(p1,1)); // OK: one element
    delete p1;
    p1 = 0;
    better(make_ref(p1,1)); // OK: no elements
    better(make_ref(q,max)); // OK if max is OK
}
```

我们看到了改进：

- 代码更简单。程序员很少需要考虑大小，但当需要时，它们位于特定位置（Array_ref 的创建），而不是散布在代码中。
- Circle[] 到 Shape[] 和 Polygon[] 到 Shape[] 转换的类型问题被捕获。
- s1 和 s2 元素数量错误的问题被隐式处理。
- max（以及指针的其他元素计数）的潜在问题变得更加明显——这是我们必须显式指定大小的唯一位置。
- 我们隐式且系统地处理空指针和空向量。

## 25.4.4 继承与容器

但是，如果我们想将一组 Circle 视为一组 Shape，也就是说，如果我们真的希望 better()（我们的老朋友 draw_all() 的一个变体；参见 §19.3.2、§22.1.3）来处理多态性呢？嗯，基本上，我们不能。在 §19.3.3 和 §25.4.2 中，我们看到类型系统有非常充分的理由拒绝将 vector<Circle> 接受为 vector<Shape>。出于同样的原因，它拒绝将 Array_ref<Circle> 接受为 Array_ref<Shape>。如果你记不清为什么，重读 §19.3.3 可能是个好主意，因为这一点非常根本，尽管可能不方便。

此外，为了保留运行时多态行为，我们必须通过指针（或引用）来操作我们的多态对象；better() 中 all::draw() 中的点是一个明显的迹象。我们一看到那个点而不是箭头（->），就应该预料到多态性会有问题。

那么我们能做什么呢？首先，我们必须使用指针（或引用）而不是直接使用对象，因此我们将尝试使用 Array_ref<Circle*>、Array_ref<Shape*> 等，而不是 Array_ref<Circle>、Array_ref<Shape> 等。

然而，我们仍然无法将 Array_ref<Circle*> 转换为 Array_ref<Shape*>，因为我们可能随后会将不是 Circle* 的元素放入 Array_ref<Shape*> 中。但有一个漏洞：

- 在这里，我们不想修改我们的 Array_ref<Shape*>；我们只想绘制 Shapes！这是一个有趣且有用的特例：我们反对 Array_ref<Circle*> 到 Array_ref<Shape*> 转换的论点不适用于我们不修改 Array_ref<Shape*> 的情况。
- 所有指针数组都具有相同的布局（与它们指向的对象类型无关），因此我们不会遇到 §25.4.2 中的布局问题。

也就是说，将 Array_ref<Circle*> 视为不可变的 Array_ref<Shape*> 是没有问题的。因此，我们“只”需要找到一种方法将 Array_ref<Circle*> 视为不可变的 Array_ref<Shape*>。考虑：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_985_0.png)

将那个 Circle* 数组视为不可变的 Shape* 数组（来自 Array_ref）在逻辑上没有问题。

我们似乎已经进入了专家领域。事实上，这个问题确实很棘手，并且迄今为止所提供的工具无法解决。然而，让我们看看要生产一个接近完美的替代方案需要什么，以替代我们功能失调但却过于流行的接口风格（指针加元素计数；参见 §25.4.2）。请记住：不要仅仅为了证明自己有多聪明就进入“专家领域”。大多数时候，更好的策略是找到一个库，其中一些专家已经为你完成了设计、实现和测试。

首先，我们将 better() 重构为使用指针并保证我们不会“搞乱”参数容器的东西：

```
void better2(const Array_ref<Shape* const> a)
{
    for (int i = 0; i<a.size(); ++i)
        if (a[i])
            a[i]->draw();
}
```

现在我们处理的是指针，因此应该检查空指针。为了确保 better2() 不会通过 Array_ref 不安全地修改我们的数组和向量，我们添加了几个 const。第一个 const 确保我们不会对我们的应用修改（变异）操作，例如 assign() 和 reset()，在我们的

