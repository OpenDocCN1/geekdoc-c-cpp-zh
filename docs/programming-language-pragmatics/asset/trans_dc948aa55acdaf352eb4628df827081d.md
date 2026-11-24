

## 7.3.1 泛型子程序和类

Scheme、Smalltalk、Ruby 等语言中多态的缺点在于需要进行运行时检查，这会带来不小的开销，并延迟错误的报告。ML 家族语言的隐式多态避免了这些缺点，但需要高级类型推断。对于其他编译型语言，显式参数化多态（也称为泛型）允许程序员在声明子程序或类时指定类型参数。编译器随后在静态类型检查过程中使用这些参数。

### 示例 7.47
Ada 中的泛型 min 函数

提供泛型的语言包括 Ada、C++（称为模板）、Eiffel、Java、C# 和 Scala。作为具体示例，请考虑图 7.2 左侧的重载 min 函数。这里，整数版本和浮点数版本仅在参数和返回值的类型上有所不同。我们可以利用这种相似性来定义一个单一版本，它不仅适用于整数和实数，还适用于任何其值完全有序的类型。此代码出现在图 7.2 的右侧。min 的初始（无函数体）声明前面有一个泛型子句，指定要创建最小函数的具体实例需要两样东西：一种类型 T 和一个相应的比较例程。该声明后面跟着 min 的实际代码，以及针对整数和浮点类型的此代码的实例化。给定适当的比较例程（未显示），我们还可以为 string 和 date 等类型实例化版本，如最后两行所示。（string_min 定义中提到的“<”操作大概是重载的；编译器通过查找接受类型 T 参数的“<”版本来解析重载；此时 T 已知为 string。）

### 示例 7.48
C++ 中的泛型队列

在面向对象语言中，泛型最常用于参数化整个类。除其他用途外，此类类可充当容器——即数据抽象，其实例持有其他对象的集合，但其操作通常不关心所包含对象的类型。容器示例包括栈、队列、堆、集合和字典（映射）抽象，可实现为列表、数组、树或哈希表。在没有泛型的情况下，某些语言（C 是一个明显的示例，早期的 Java 和 C# 版本也是如此）可以定义指向任意对象的引用队列，但使用此类队列需要进行放弃编译时检查的类型转换（练习 7.8）。C++ 中的简单泛型队列如图 7.3 所示。

### 示例 7.49
泛型参数

我们可以将泛型参数视为支持编译时定制，允许编译器为参数化子程序或类创建适当的版本。在某些语言（例如 Java 和 C#）中，泛型参数必须始终是类型。其他语言则更通用。例如，在 Ada 和 C++ 中，泛型可以由值以及类型进行参数化。我们可以在图 7.3 中看到一个示例，其中整数参数已被用于指定

```
function min(x, y : integer)
return integer is
begin
if x < y then return x;
else return y;
end if;
end min;

function min(x, y : long_float)
return long_float is
begin
if x < y then return x;
else return y;
end if;
end min;
```

```
generic
type T is private;
with function "<"(x, y : T) return Boolean;
function min(x, y : T) return T
function min(x, y : T) return T is
begin
if x < y then return x;
else return y;
end if;
end min;

function int_min is new min(integer, "<");
function real_min is new min(long_float, "<");
function string_min is new min(string, "<");
function date_min is new min(date, date_precedes);
```

图 7.2 Ada 中的重载（左侧）与泛型（右侧）。

队列的最大长度。在 C++ 中，此值必须是编译时常量；在 Ada 中，Ada 支持动态大小数组（第 8.2.2 节），其求值可以推迟到展开时间。

## 实现选项

泛型可以有多种实现方式。在 Ada 和 C++ 的大多数实现中，它们是纯粹的静态机制：创建和使用泛型代码多个实例所需的所有工作都在编译时完成。在通常情况下，编译器为每个实例创建单独的代码副本。（C++

## 设计与实现

## 7.9 ML 中的泛型

也许出人意料的是，鉴于类型推断附带“免费”的隐式多态，OCaml 和 SML 也提供显式多态——即泛型，形式为称为函子的参数化模块。与隐式多态不同，函子允许 OCaml 或 SML 程序员指示一组函数和其他值（即模块的内容）共享一组通用的泛型参数。编译器随后强制执行这种共享。此外，函子调用（泛型实例化）导出的任何类型都保证是不同的，即使它们的签名（接口）相同。与 Ada 和 C++ 一样，ML 中的泛型参数可以是值，也可以是类型。

注：虽然 Haskell 也提供一种称为 Functor 的东西（具体来说，是支持映射函数的类型类），但该术语的用法与 OCaml 和 SML 中的用法几乎没有共同之处。

```
template<class item, int max_items = 100>
class queue {
item items[max_items];
int next_free, next_full, num_items;
public:
queue() : next_free(0), next_full(0), num_items(0) { }
bool enqueue(const item& it) {
if (num_items == max_items) return false;
++num_items; items[next_full] = it;
next_free = (next_free + 1) % max_items;
return true;
}
bool dequeue(item* it) {
if (num_items == 0) return false;
--num_items; *it = items[next_full];
next_full = (next_free + 1) % max_items;
return true;
}
};
...
queue<process> ready_list;
queue<int, 50> int_queue;
```

图 7.3 C++ 中基于数组的泛型队列。

并更进一步，安排对每个实例进行独立的类型检查。）如果使用同一组参数实例化多个队列，则编译器可以在它们之间共享入队和出队例程的代码。如果两种类型恰好大小相同，聪明的编译器可能会安排共享整数队列的代码与浮点数队列的代码，但这种优化不是必需的，如果没有发生，程序员也不应感到惊讶。

相比之下，Java 保证给定泛型的所有实例在运行时共享相同的代码。实际上，如果 T 是 Java 中的泛型类型参数，那么类 T 的对象被视为标准基类 Object 的实例，区别在于程序员不必插入显式转换来将其用作类 T 的对象，并且编译器在静态上保证省略的转换永远不会失败。C# 采取中间路线。与 C++ 类似，它会为不同的原始类型或值类型创建泛型的专用实现。然而，与 Java 类似，它要求泛型代码本身必须可证明是类型安全的，与任何特定实例化中提供的参数无关。我们将在 C-7.3.2 节中更详细地探讨 C++、Java 和 C# 泛型之间的权衡。

## 泛型参数约束

因为泛型是一种抽象，所以其接口（声明的标头）提供抽象的用户必须知道的所有信息非常重要。包括 Ada、Java、C#、Scala、OCaml 和 SML 在内的多种语言，

### 示例 7.50
带约束的 Ada

试图通过约束泛型参数来强制执行此规则。具体来说，它们要求对泛型参数类型允许的操作必须显式声明。

在 Ada 中，程序员可以通过尾随 with 子句指定泛型类型参数的操作。我们在图 7.2（右侧）的“最小”函数中看到了一个简单的示例。Ada 中泛型排序例程的声明可能类似于：

```
generic
   type T is private;
   type T_array is array (integer range <>) of T;
   with function "<"(a1, a2 : T) return boolean;
procedure sort(a : in out T_array);
```

没有 with 子句，sort 过程将无法对 A 的元素进行排序比较，因为类型 T 是私有的——它仅支持赋值、相等和不等性测试以及少数其他标准属性（例如，大小）。

Java 和 C# 采用一种特别简洁的约束方法，利用面向对象类型从父类型或接口继承方法的能力。我们将继承的完整讨论推迟到第 10 章。目前，我们注意到它允许 Java 或 C# 程序员要求泛型参数支持特定的一组方法，这很类似于 Haskell 的类型类如何约束隐式多态函数可接受参数的类型。在 Java 中，我们可以按如下方式声明和使用排序例程：

### 示例 7.51
Java 中的泛型排序例程

## 设计与实现

## 7.10 重载与多态

鉴于编译器通常会为泛型子程序创建多个针对特定泛型参数集专门化的实例，有人可能会原谅自己想知道：图 7.2 左侧和右侧到底有什么区别？答案在于多态代码的通用性。使用重载时，程序员必须为每种类型编写单独的 min 例程，虽然编译器会自动在这些例程中进行选择，但它们对参数执行类似操作的事实纯粹是一种约定。另一方面，泛型允许编译器为每个需要的类型创建适当的版本。调用语法的相似性（以及遵循约定时生成的代码）导致一些作者将重载称为 ad hoc（特例）多态。然而，程序员没有特别的理由从多个副本的角度来考虑多态：从语义（概念）角度来看，重载子程序使用一个名称表示多个事物；多态子程序是一个单一事物。

