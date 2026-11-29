

> “依赖排序可能是最复杂的并发特性。当满足以下条件时，它确实值得使用：
>
> - 你有一台对此很重要的机器，
> - 你有一个非常高带宽的读多写少原子数据结构，并且
> - 你愿意花几周时间进行测试和外部审查。
>
> 这是真正的专家领域。”

你已被警告。

## 41.3.1 atomic 类型

一个*原子类型*是 **atomic** 模板的特化。对原子类型对象的操作是*原子的*。也就是说，它由单个线程执行，不受其他线程干扰。

对原子类型的操作非常简单：对简单对象（通常是一个内存位置；§41.2.1）进行加载和存储、交换、递增等。它们必须简单，否则硬件无法直接处理。

以下表格旨在给出初步印象和概览（仅概览）。除非明确说明，内存序为 **memory_order_seq_cst**（顺序一致）。

### atomic<T>（§iso.29.5）

x.val 表示原子 x 的值；所有操作都是 noexcept。

| Expression | Description |
|---|---|
| `atomic x;` | x 未初始化 |
| `atomic x {};` | 默认构造函数：x.val=T{}；constexpr |
| `atomic x {};` | 构造函数：x.val=t；constexpr |

### atomic<T>（续）（§iso.29.5）

x.val 表示原子 x 的值；所有操作都是 noexcept。

| Expression | Description |
|---|---|
| `x=t` | 赋值 T：x.val=t |
| `t=x` | 隐式转换为 T：t=x.val |
| `x.is_lock_free()` | 对 x 的操作是否无锁？ |
| `x.store(t)` | x.val=t |
| `x.store(t,order)` | x.val=t；内存序为 order |
| `t=x.load()` | t=x.val |
| `t=x.load(order)` | t=x.val；内存序为 order |
| `t2=x.exchange(t)` | 交换 x 和 t 的值；t2 是 x 的先前值 |
| `t2=x.exchange(t,order)` | 交换 x 和 t 的值；内存序为 order；t2 是 x 的先前值 |
| `b=x.compare_exchange_weak(rt,t)` | 如果 b=(x.val==rt)，则 x.val=t，否则 rt=x.val；rt 是 T& |
| `b=x.compare_exchange_weak(rt,t,o1,o2)` | b=x.compare_exchange_weak(rt,t)；当 b==true 时使用 o1 作为内存序；当 b==false 时使用 o2 作为内存序 |
| `b=x.compare_exchange_weak(rt,t,order)` | b=x.compare_exchange_weak(rt,t)；使用 order 作为内存序（见 §iso.29.6.1[21]） |
| `b=x.compare_exchange_strong(rt,t,o1,o2)` | 类似 b=x.compare_exchange_weak(rt,t,o1,o2) |
| `b=x.compare_exchange_strong(rt,t,order)` | 类似 b=x.compare_exchange_weak(rt,t,order) |
| `b=x.compare_exchange_strong(rt,t)` | 类似 b=x.compare_exchange_weak(rt,t) |

**原子类型**没有复制或移动操作。赋值运算符和构造函数接受所含类型 **T** 的值，并访问所含的值。

默认的 **原子**（没有显式 {}）未初始化，以允许与 C 标准库兼容。

**is_lock_free()** 操作的存在是为了让你可以测试这些操作是否无锁，或者它们是否使用锁实现。在所有主要实现中，对于整数类型和指针类型，**is_lock_free()** 返回 **true**。

**原子**设施旨在用于映射到简单内置类型的类型。如果 **T** 对象很大，可以预期 **atomic<T>** 会使用锁来实现。模板参数类型 **T** 必须是可平凡复制的（不得具有用户定义的复制操作）。

**原子**变量的初始化_不是_原子操作，因此初始化可能与来自另一个线程的访问发生数据竞争（§iso.29.6.5）。然而，与初始化相关的数据竞争很难实现。一如既往，保持非局部对象初始化的简单性，并优先使用常量表达式进行初始化（在程序开始之前不可能存在数据竞争）。

简单的 **原子**变量对于共享计数器来说接近理想，例如共享数据结构的使用计数。例如：

```cpp
template<typename T>
class shared_ptr {
public:
// ...
~shared_ptr()
{
if (--*puc) delete p;
}
private:
T* p; // pointer to shared object
atomic<int>* puc; // pointer to use count
};
```

这里，*puc 是一个原子（由 shared_ptr 构造函数在某处分配），因此递减操作（--）是原子的，并且新值会在销毁 shared_ptr 的线程中被正确报告。

比较并交换操作的第一个参数（表中的 rt）是一个引用，以便在操作未能更新其目标（表中的 x）时可以更新被引用的对象。

*compare_exchange_strong()* 与 *compare_exchange_weak()* 的区别在于，弱版本可能因“虚假原因”而失败。也就是说，硬件的某些特性或 x.*compare_exchange_weak*(rt,t) 的实现可能导致失败，即使 x.val==rt。允许此类失败使得 *compare_exchange_weak()* 能够在那些 *compare_exchange_strong()* 难以实现或相对昂贵的架构上实现。

经典的比较并交换循环可以写成这样：

```cpp
atomic<int> val = 0;
// ...
int expected = val.load();
// read current value
do {
int next = fct(expected); // calculate new value
} while (!val.compare_exchange_weak(expected,next)); // write next to val or to expected
```

原子 val.compare_exchange_weak(expected,next) 读取 val 的当前值并将其与 expected 比较；如果相等，则将 next 写入 val。如果在为更新做准备而读取 val 之后，其他线程已写入 val，我们必须重试。当我们重试时，我们使用从 compare_exchange_weak() 获得的 expected 的新值。最终，expected 值将被写入。

expected 的值是“此线程所看到的 val 的当前值”。因此，由于每次执行 compare_exchange_weak() 时 expected 都会更新为当前值，我们永远不会陷入无限循环。

类似 compare_exchange_strong() 的操作被广泛称为比较并交换操作（CAS 操作）。所有 CAS 操作（在任何语言和任何机器上）都有一个潜在的严重问题，称为 ABA 问题。考虑在一个非常简单的无锁单向链表的头部添加一个节点，条件是数据值小于头节点的数据：

```cpp
extern atomic<Link*> head; // the shared head of a linked list
Link* nh = new Link(data,nullptr); // make a link ready for insertion
Link* h = head.load(); // read the shared head of the list
do {
if (h->data<data) break;
// if so, insert t elsewhere
nh->next = h;
// next element is the previous head
} while (!head.compare_exchange_weak(h,nh));
// write nh to head or to h
```

这是将 **data** 插入有序链表中正确位置的代码的简化版本。我读取 **head**，将其用作我的新 **Link** 的 **next**，然后将指向我的新 **Link** 的指针写入 **head**。我反复执行该操作，直到在我准备 **nh** 的过程中没有其他线程成功更改 **head**。

让我们更详细地检查这段代码。将我所读取的 **head** 的值称为 **A**。如果在我执行我的 `compare_exchange_weak()` 之前没有其他线程更改 **head** 的值，它会在 **head** 中找到 **A**，并成功将其替换为我的 **nh**。如果在我读取 **A** 之后，某个其他线程将 **head** 的值更改为 **B**，我的 `compare_exchange_weak()` 将失败，我将再次绕循环读取 **head**。

这看起来是正确的。可能出什么问题呢？嗯，在我读取值 **A** 之后，某个其他线程将 **head** 的值更改为 **B** 并回收了 **Link**。然后，某个线程复用了节点 **A**，并将其重新插入到列表的 **head** 中。现在我的 `compare_exchange_weak()` 找到 **A** 并执行更新。然而，列表已经改变；**head** 的值从 **A** 变为 **B**，然后又回到 **A**。

该变化可能在许多不同方面都很重要，但在这个简化的示例中，A->**data** 可能已经改变，因此关键的 **data** 比较可能是错误的。ABA 问题可能非常微妙且难以检测。有多种方法可以处理 ABA 问题 [Dechev,2010]。我在这里提到它，主要是为了提醒无锁编程的微妙之处。

整数 **原子**类型提供原子算术和位操作：

