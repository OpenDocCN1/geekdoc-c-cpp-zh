

与隐式多态函数的类型中使用的类型参数表示法相同，'a、'b、'c 可用于数据结构声明中以表示任意类型。以下是 ML 中模仿上述 C 声明的 Stack 声明，但带有显式类型参数：

```
datatype 'a Stack = EmptyStack
| Stack of 'a * ('a Stack);
```

首先，请注意这是一种不寻常的语法，即类型参数 'a 写在类型名称（Stack）之前，而不是之后（可能是模仿没有参数时的做法，即定义各种堆栈，如 IntStack、CharStack、StringStack 等）。其次，此声明通过将堆栈表示为空堆栈与包含一对组件的堆栈的并集，来体现 C 中指针的效果——第一个组件是数据（类型为 'a），第二个组件是另一个堆栈（原始堆栈的尾部或其余部分）。我们现在可以按如下方式编写 Stack 类型的值：

```
val empty = EmptyStack; (* empty has type 'a Stack *)
val x = Stack(3, EmptyStack); (* x has type int Stack *)
```

请注意，EmptyStack 没有值，因此它仍然是多态类型，而包含单个值 3 的 x 则被此值特化为 int Stack。

显式参数多态不会为 Hindley-Milner 类型检查带来特殊的新问题。它可以以与对隐式参数化函数相同的方式对显式参数化数据进行操作。确实，可以使用显式参数化类型声明多态函数，例如：

```
fun top (Stack p) = #1(p);
```

这（部分）将 top 定义为函数 'a Stack -> 'a，通过在对 p 上使用投影函数 #1 来提取其第一个组件，即数据。因此，对于先前定义的 x，top x = 3。

显式参数化多态数据类型非常适合具有 Hindley-Milner 多态类型检查的语言，但实际上它们只不过是创建用户定义类型构造函数的一种机制。

请回顾，类型构造函数（如 array 或 struct）是从类型到类型的函数，即将类型作为参数值提供（这些是组件类型），并返回一个新类型。例如，C 中的数组构造函数由括号 [ ] 表示，它将组件类型（例如 int）作为参数并构造一个新类型（int 数组）。此构造函数可以直接在 C 中作为 typedef 表达，其中类型参数和返回类型的语法顺序与函数不同，但完全类似。参见图 8.19。

![](img/85124354cf8e5cf8b578cdba2a298d9b_382_0.png)

在 ML 中使用类型构造函数 Stack 的类型声明本质上是同一种构造，如图 8.20 所示。

```
type IntStack = int Stack;
```

![](img/85124354cf8e5cf8b578cdba2a298d9b_383_0.png)

图 8.20：ML 中类型定义的组件

在将 ML 中的显式参数化多态类型构造（如 Stack）与 C 或其他语言中的等效构造进行比较时，我们确实需要意识到在如下声明中名称 Stack 的不同用法之间的差异：

```
datatype 'a Stack = EmptyStack
                   | Stack of 'a * ('a Stack);
```

第一个出现的 Stack（= 号左侧）定义了 Stack 类型构造函数，而第二个出现的 Stack（| 之后）定义了数据或值构造函数 Stack（第三个出现的 Stack 是对 Stack 类型构造函数含义的递归使用）。值构造函数精确对应面向对象语言中的构造函数；为值和类型构造函数重用相同名称是许多语言中的标准做法。例如，在 C++ 和 Java 中，构造函数始终与其关联的类（和类型）具有相同的名称。更多详情请参见第 5 章。

事实上，C++ 是一种具有显式参数多态但没有相关隐式 Hindley-Milner 类型检查的语言示例。显式多态的机制是模板，我们在第 5 章中介绍过。模板可以与函数或 class 或 struct 类型构造函数一起使用（因此，与 ML 不同，函数和数据结构都具有显式类型参数）。

例如，以下是使用显式 C++ 类型参数 T 的第 5 章中介绍的 Stack 类的一个版本：

```
template <typename T>
struct StackNode{
    T data;
    StackNode<T> * next;
};
template <typename T>
struct Stack{
    StackNode<T> * theStack;
};
```

25 实际上，ML 函数可以使用显式类型参数编写（例如，ident (x : 'a) = x），但这样做不常见，因为 Hindley-Milner 类型检查会自动引入它们。

26 在旧版 C++ 中使用了关键字 class 而不是 typename；新关键字更清楚地表示 T 作为类型参数的实际含义。

请注意，我们还必须在 C++ 中使用 struct 定义来获得指向 StackNode 的 Stack 类型——C++ 中没有模板 typedef。

现在我们可以定义一个与先前 ML 定义等效的显式参数化 top 函数，如下所示：

```cpp
template <typename T>
T top (Stack<T> s){
    return s.theStack->data;
}
```

我们可以在一些示例代码中使用这些定义，如下所示：

```cpp
Stack<int> s;
s.theStack = new StackNode<int>;
s.theStack->data = 3;
s.theStack->next = 0;

int t = top(s); // t is now 3
```

请注意，对 top(s) 的调用不需要显式给出 top 的类型参数——编译器会从 s 的类型推断出类型参数为 int。另一方面，每当定义 Stack 变量时，必须将实际（非参数化）类型写为类型参数。编写如下定义：

```cpp
Stack s; // illegal C++
```

在 C++ 中是不允许的。

也可以在 C++ 中编写一个与隐式参数化 ML 版本等效的显式参数化 max 函数：

```cpp
template <typename T>
T max (T x, T y, bool (*gt)(T, T)){
    return gt(x,y) ? x : y ;
}
```

要使用此函数，我们可以定义一个如下函数：

```cpp
bool gti(int x, int y){
    return x > y;
}
```

然后我们可以按如下方式调用 max 函数：

```cpp
int larger = max(2,3,gti); // larger is now 3
```

事实上，我们还可以定义一个隐式依赖于其类型参数 T 上 > 运算符存在的 max 函数：

```
template <typename T>
T max(T x, T y){
    return x > y ? x : y ;
}
```

我们可以使用任何存在 > 运算符的类型的值来调用此函数：

```
int larger_i = max(2,3); // larger_i is now 3
double larger_d = max(3.1,2.9); // larger_d is now 3.1
Stack<int> s,t,u;
u = max(s,t);
// Error! operator > not defined for Stack types
```

这种参数多态形式称为（隐式）受限参数多态，因为它隐式地对类型参数 T 应用了一个约束——即，只有其值上定义了 > 运算符的类型才能替换为类型参数 T。Java 集合类提供了类似的功能，如第 5 章所讨论。这是 ML 不具备的一种参数多态形式。25

25 一种确实具有隐式受限参数多态的函数式语言是 Haskell（参见第 4 章）。

