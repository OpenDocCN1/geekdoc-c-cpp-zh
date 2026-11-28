

## 13.1.3 变体类型参数列表

变体类型参数列表只能出现在接口和委托类型上。它与普通类型参数列表的区别在于每个类型参数上可选的变差注解。

```
variant-type-parameter-list:
  < variant-type-parameters >
variant-type-parameters:
  attributes_opt variance-annotation_opt type-parameter
  variant-type-parameters , attributes_opt variance-annotation_opt type-parameter
variance-annotation:
  in
  out
```

如果变差注解是 out，则该类型参数被称为协变。如果变差注解是 in，则该类型参数被称为逆变。如果没有变差注解，则该类型参数被称为不变。

> **ERIC LIPPERT** 协变是指从类型参数到泛型类型的映射保留赋值兼容性的属性。例如，字符串可以赋值给类型为 object 的变量。从 `T` 到 `IEnumerable<T>` 的映射保留赋值兼容性；`IEnumerable<string>` 可以赋值给 `IEnumerable<object>` 类型的变量。因此，“类型参数是协变的”这一术语是一种简写，实际具有协变性的是类型参数与构造类型之间的关系。严格来说，我们应该说，“从任何引用类型 `T` 到 `IEnumerable<T>` 的映射在 `T` 上是协变的”，但与简单地说“`T` 是协变的”相比，这相当啰嗦，而后者也能让人理解前者所表达的意思。

在示例

```
interface Cout<X, in Y, Z>
{
    X M(Y y);
    Z P { get; set; }
}
```

X 是协变的，Y 是逆变的，Z 是不变的。

### 13.1.3.1 变差安全

类型参数列表中出现变差注解会限制类型在类型声明中可以出现的位置。

如果满足以下条件之一，则类型 T 是输出不安全的：

- T 是逆变类型参数。
- T 是具有输出不安全元素类型的数组类型。
- T 是从泛型类型 S<X1, ..., Xn> 构造的接口或委托类型 S<X1, ..., Xn>，其中至少有一个 A1，且满足以下条件之一：
  - X1 是协变或不变，且 A1 是输出不安全的。
  - X1 是逆变或不变，且 A1 是输入安全的。

如果满足以下条件之一，则类型 T 是输入不安全的：

- T 是协变类型参数。
- T 是具有输入不安全元素类型的数组类型。
- T 是从泛型类型 S<X1, ..., Xn> 构造的接口或委托类型 S<X1, ..., Xn>，其中至少有一个 A1，且满足以下条件之一：
  - X1 是协变或不变，且 A1 是输入不安全的。
  - X1 是逆变或不变，且 A1 是输出不安全的。

直观地讲，输出不安全的类型禁止出现在输出位置，输入不安全的类型禁止出现在输入位置。

如果类型不是输出不安全的，则它是输出安全的；如果不是输入不安全的，则它是输入安全的。

### 13.1.3.2 变差转换

变差注解的目的是为了允许对接口和委托类型进行更宽松（但仍然类型安全）的转换。为此，隐式转换（§6.1）和显式转换（§6.2）的定义使用了变差可转换性的概念，其定义如下：

如果 T 是带有变体类型参数 T<X1, ..., Xn> 的接口或委托类型，并且对于每个变体类型参数 X1 满足以下条件之一，则类型 T<A1, ..., An> 可以变差转换为类型 T<B1, ..., Bn>：

- X1 是协变的，并且存在从 A1 到 B1 的隐式引用转换或标识转换。
- X1 是逆变的，并且存在从 B1 到 A1 的隐式引用转换或标识转换。
- X1 是不变的，并且存在从 A1 到 B1 的标识转换。

> **JON SKEET** 我怀疑许多开发者永远不需要声明自己的变体接口或委托。事实上，我猜大多数时候我们甚至不会注意到自己在使用变差——这只会让我们直觉上期望能工作的代码现在真的能工作了，尽管它在 C# 3.0 中会编译失败。

## 13.1.4 基接口

接口可以继承自零个或多个接口类型，这些接口被称为该接口的*显式基接口*。当接口有一个或多个显式基接口时，在该接口的声明中，接口标识符后面跟一个冒号和一个逗号分隔的基接口类型列表。

```
interface-base:
    : interface-type-list
```

对于构造的接口类型，显式基接口是通过获取泛型类型声明上的显式基接口声明，并用构造类型的相应*类型实参*替换基接口声明中的每个*类型形参*来形成的。

接口的显式基接口的可访问性必须至少与该接口本身一样高（§3.5.4）。例如，在 `public` 接口的*基接口*中指定 `private` 或 `internal` 接口是编译时错误。

接口直接或间接继承自身是编译时错误。

> **VLADIMIR RESHETNIKOV** 出于此规则的目的，类型参数（如果有）将被忽略。例如，尽管 `I<T>` 和 `I<I<T>>` 是不同的类型，但以下声明仍然无效：

```
interface I<T> : I<I<T>> { }
```

相反，接口出现在其基接口的类型参数中是完全有效的：

```
interface IA<T> { }
interface IB : IA<IB[]> { } // Okay
```

接口的*基接口*是显式基接口及其基接口。换句话说，基接口集合是显式基接口、它们的显式基接口等等的完整传递闭包。接口继承其基接口的所有成员。在示例中

```
interface IControl
{
    void Paint();
}
interface ITextBox : IControl
{
    void SetText(string text);
}
interface IListBox : IControl
{
    void SetItems(string[] items);
}
interface IComboBox : ITextBox, IListBox { }
```

IComboBox 的基接口是 IControl、ITextBox 和 IListBox。

换句话说，上面的 IComboBox 接口继承了成员 SetText 和 SetItems 以及 Paint。

接口的每个基接口都必须是输出安全的（§13.3.1）。实现接口的类或结构也隐式实现该接口的所有基接口。

> **ERIC LIPPERT** “继承”对于接口来说是一个不幸的词语选择。人们通常认为从基类继承意味着共享实现，而接口显然不这样做。我更倾向于将接口视为可能指定其他也必须满足的合同，而不是“继承”其他合同的合同。

> **JESSE LIBERTY** 已经形成了一种命名约定，即为所有接口加前缀字母“I”（IControl、IWriteable、Iclaudius）。这样做没有充分理由，但它作为“匈牙利”表示法的最后残余，至少流行了十年。归根结底，去掉“I”会使代码更易读。

## 13.1.5 接口主体

接口的接口主体定义了接口的成员。

```
interface-body:
    { interface-member-declarations_opt }
```

## 13.2 接口成员

接口的成员是从基接口继承的成员和接口自身声明的成员。

```
interface-member-declarations:
interface-member-declaration
interface-member-declarations interface-member-declaration

interface-member-declaration:
interface-method-declaration
interface-property-declaration
interface-event-declaration
interface-indexer-declaration
```

接口声明可以声明零个或多个成员。接口的成员必须是方法、属性、事件或索引器。接口不能包含常量、字段、运算符、实例构造函数、析构函数或类型，也不能包含任何种类的静态成员。

所有接口成员都隐式具有公共访问权限。接口成员声明中包含任何修饰符都是编译时错误。特别是，接口成员不能使用 abstract、public、protected、internal、private、virtual、override 或 static 修饰符声明。

> **JON SKEET** 偶尔能够创建带有内部成员的内部接口，并由内部方法隐式实现，那将很好。目前，内部接口强制实现类型要么公开公共方法，要么使用显式接口实现；在某些情况下，这两种选择都不太理想。

示例

```
public delegate void StringListEvent(IStringList sender);
public interface IStringList
{
    void Add(string s);
    int Count { get; }
    event StringListEvent Changed;
    string this[int index] { get; set; }
}
```

声明了一个包含每种可能成员各一个的接口：一个方法、一个属性、一个事件和一个索引器。

