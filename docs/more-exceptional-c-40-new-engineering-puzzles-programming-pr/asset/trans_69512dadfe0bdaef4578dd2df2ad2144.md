

区别在于，对于完全正常的 C++ 代码，示例 9-2(a) 可能是合法的，而示例 9-2(b) 则不合法。这是因为在示例 9-2(a) 中，存在一段时间，对象与 a 的旧值和新值同时存在。在示例 9-2(b) 中，不存在这样的重叠。

考虑当我们将 f() 替换为 list::erase()，并将 a 替换为 list::iterator 时会发生什么。现在第一种形式是有效的：

```
// Example 9-3(a)
//
// l is a list<int>
// i is a valid non-end iterator into l
//
l.erase( i++ ); // OK, incrementing a valid iterator
```

但第二种形式无效：

```
// Example 9-3(b)
//
// l is a list<int>
// i is a valid non-end iterator into l
//
l.erase( i ); // error, i is not a valid iterator
i++;
```

示例 9-3(b) 不正确的原因是，对 l.erase( i ) 的调用使 i 失效，因此之后你无法再对 i 调用 operator++()。

警告：有些程序员确实会编写类似示例 9-3(b) 的代码，也许是因为编码准则中有一项一刀切的政策，即在函数调用语句中丢弃类似 ++ 的操作。编写类似示例 9-3(b) 代码的程序员甚至可能经常“侥幸逃脱”（而未意识到危险），仅仅是因为它在当前编译器和库版本上碰巧能工作。但让他们警惕：类似示例 9-3(b) 的代码不可移植；它未被标准认可，并且很可能在将其移植到另一个编译器平台，甚至只是升级当前正在使用的编译器时，反咬他们一口。当它真的反咬时，会咬得很狠，因为“使用无效迭代器”bug 可能非常难以查找——除非你在调试时有幸使用一个良好的检查库实现，但那样你早就已经被警告过此类错误了。

一些母亲（同时也是软件工程师）给出了以下三条良好建议，我们应当始终努力遵循，以造福自己：

- 1. 不要拿着剪刀奔跑。
- 2. 不要在交通中玩耍。
- 3. 不要使用无效迭代器。

## 条目 10: 模板特例化和重载
难度：6

如何特例化和重载模板？当你这样做时，如何确定哪个模板被调用？尝试分析这 12 个示例。

- 1. 什么是模板特例化？给出一个示例。
- 2. 什么是偏特例化？给出一个示例。
- 3. 考虑以下声明：

```
template<class T1, typename T2>
void g( T1, T2 ); // 1
template<typename T> void g( T ); // 2
template<class T> void g( T, T ); // 3
template<class T> void g( T* ); // 4
template<class T> void g( T*, T ); // 5
template<class T> void g( T, T* ); // 6
template<class T> void g( int, T* ); // 7
template<> void g<int>( int ); // 8
void g( int, double ); // 9
void g( int ); // 10
```

以下每个调用会调用上述哪个函数？在适当的地方识别模板参数类型。

```
int i;
double d;
float f;
complex<double> c;

g( i ); // a
g<int>( i ); // b
g( i, i ); // c
g( c ); // d
g( i, f ); // e
g( i, d ); // f
g( c, &c ); // g
g( i, &d ); // h
g( &d, &d ); // i
g( &d ); // j
g( d, &i ); // k
g( &i, &i ); // l
```

## 解答

模板提供了 C++ 最强大的泛型形式。它们允许你编写与多种不相关对象一起工作的泛型代码——例如，包含各种字符的字符串、可以容纳任意类型对象的容器，以及可以对任意类型序列进行操作的算法。

- 1. 什么是模板特例化？给出一个示例。

模板特例化让模板能够处理特殊情况。有时，泛型算法对于某一类序列（例如，当给定随机访问迭代器时）可以工作得高效得多，因此为该情况特例化它，而对所有其他情况使用较慢但更通用的方法是有意义的。性能是特例化的常见原因，但不是唯一原因。例如，你也可以特例化模板，使其适用于不符合泛型模板所期望的正常接口的某些对象。

这些特殊情况可以使用两种形式的模板特例化来处理：显式特例化和偏特例化。

### 显式特例化

显式特例化允许你为特定的模板参数组合编写特定实现。例如，考虑以下函数模板：

```
template<typename T> void sort( Array<T>& v ) { /* ... */ };
```

如果我们有一种更快（或其他专门化）的方式来处理 char* 的数组，我们可以为该情况显式特例化 sort()：

```
template<> void sort<char*>( Array<char*>& );
```

编译器随后会选择最合适的模板。例如：

```
Array<int> ai;
Array<char*> apc;
sort( ai ); // calls sort<int>
sort( apc ); // calls specialized sort<char*>
```

### 偏特例化

#### 2. 什么是偏特例化？给出一个示例。

仅对于类模板，你可以定义不必修正主（未特例化）类模板所有参数的偏特例化。

以下是 C++ 标准 [C++98] 中 14.5.4 [temp.class.spec] 的一个示例。第一个模板是主模板类：

```
template<typename T1, typename T2, int I>
class A
{ };        // #1
```

我们可以将其特例化为 T2 是 T1* 的情况：

```
template<typename T, int I>
class A<T, T*, I> { };        // #2
```

或者 T1 是任意指针的情况：

```
template<typename T1, typename T2, int I>
class A<T1*, T2, I> { };      // #3
```

或者 T1 是 int 且 T2 是任意指针且 I 是 5 的情况：

```
template<typename T>
class A<int, T*, 5> { };      // #4
```

或者 T2 是任意指针的情况：

```
template<typename T1, typename T2, int I>
class A<T1, T2*, I> { };      // #5
```

声明 2 到 5 声明了主模板的偏特例化。编译器随后会选择合适的模板。来自 [C++98] 第 14.5.4.1 节的以下内容：

```
A<int, int, 1> a1;     // uses #1
A<int, int*, 1> a2;    // uses #2,
                         // T is int,
                         // I is 1
A<int, char*, 5> a3;   // uses #4, T is char
A<int, char*, 1> a4;   // uses #5, T1 is int,
                         // T2 is char,
                         // I is 1
A<int*, int*, 2> a5;   // ambiguous:
                         // matches #3 and #5
```

### 函数模板重载

现在让我们考虑函数模板重载。它与特例化不同，但与之相关。

C++ 允许你重载函数，同时确保调用正确的函数：

```
int f( int );
long f( double );

int i;
double d;

f( i );   // calls f(int)
f( d );   // calls f(double)
```

同样，你也可以重载函数模板，这引出了最后一个问题：

#### 3. 考虑以下声明：

```
template<typename T1, typename T2>
void g( T1, T2 );        // 1
template<typename T> void g( T );    // 2
template<typename T> void g( T, T ); // 3
template<typename T> void g( T* );   // 4
template<typename T> void g( T*, T ); // 5
template<typename T> void g( T, T* ); // 6
template<typename T> void g( int, T* ); // 7
template<typename T> void g( int, T* ); // 8
void g( int, double ); // 9
void g( int ); // 10
```

首先，让我们通过注意到这里有两组 g() 重载来稍微简化事情：接受单个参数的和接受两个参数的。

```
template<typename T1, typename T2>
void g( T1, T2 );        // 1
template<typename T> void g( T );    // 3
template<typename T> void g( T*, T ); // 5
template<typename T> void g( T, T* ); // 6
template<typename T> void g( int, T* ); // 7
void g( int, double ); // 9

template<typename T> void g( T ); // 2
template<typename T> void g( T* ); // 4
template<typename T> void g( int, T* ); // 8
void g( int ); // 10
```

请注意，我故意没有通过包含第二个参数带有默认值的重载来搅浑水。如果有这样的函数，

