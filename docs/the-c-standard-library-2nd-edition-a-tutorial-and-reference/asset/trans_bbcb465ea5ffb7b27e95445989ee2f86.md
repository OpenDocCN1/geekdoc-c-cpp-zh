

```cpp
int main()
{
// create a four-element tuple
// - elements are initialized with default value (0 for fundamental types)
tuple<string,int,int,complex<double>> t;

// create and initialize a tuple explicitly
tuple<int,float,string> t1(41,6.3,"nico");

// "iterate" over elements:
cout << get<0>(t1) << " ";
cout << get<1>(t1) << " ";
cout << get<2>(t1) << " ";
cout << endl;

// create tuple with make_tuple()
// - auto declares t2 with type of right-hand side
// - thus, type of t2 is tuple
auto t2 = make_tuple(22,44,"nico");

// assign second value in t2 to t1
get<1>(t1) = get<1>(t2);

// comparison and assignment
// - including type conversion from tuple<int,int,const char*>
// to tuple<int,float,string>
if (t1 < t2) { // compares value for value
    t1 = t2; // OK, assigns value for value
}
}
```

以下语句创建一个异构四元组：

```
tuple<string,int,int,complex<double>> t;
```

这些值使用其默认构造函数进行初始化。基本类型初始化为 0（此保证仅自 C++11 起适用）。

语句

```
tuple<float,float,string> t1(41,6.3,"nico");
```

创建并初始化一个异构三元组。

或者，你可以使用 make_tuple() 创建一个元组，其中的类型会自动从初始值推导。例如，你可以使用以下内容来创建并初始化相应类型 int、int 和 const char* 的元组：

```
make_tuple(22,44, "nico")
```

请注意，元组类型可以是引用。例如：

```
string s;
tuple<string&> t(s); // first element of tuple t refers to s
get<0>(t) = "hello"; // assigns "hello" to s
```

元组并非普通的容器类，你无法遍历其元素。相反，为了访问元素，提供了成员模板，因此你必须在编译时知道要访问的元素的索引。例如，你可以按以下方式访问元组 t1 的第一个元素：

```
get<0>(t1)
```

无法在运行时传递索引：

```
int i;
get<i>(t1) // compile-time error: i is no compile-time value
```

好消息是，传递无效索引也是编译时错误：

```
get<3>(t1) // compile-time error if t1 has only three elements
```

此外，元组提供了常见的复制、赋值和比较操作。对于所有这些操作，都可以进行隐式类型转换（因为使用了成员模板），但元素数量必须匹配。如果所有元素都相等，则元组相等。要检查一个容器是否小于另一个容器，会进行字典序比较（参见第 11.5.4 节，第 548 页）。

表 5.2 列出了元组提供的所有操作。

## 便利函数 make_tuple() 和 tie()

便利函数 make_tuple() 在不显式指定类型的情况下创建一个值元组。例如，表达式

```
make_tuple(22,44, "nico")
```

创建并初始化相应类型 int、int 和 const char* 的元组。

通过使用特殊的 reference_wrapper<> 函数对象及其便利函数 ref() 和 cref()（均自 C++11 起在 <functional> 中可用；参见第 15.4.3 节，第 132 页），你可以影响 make_tuple() 产生的类型。例如，以下表达式产生一个带有变量/对象 x 引用的元组：

```
string s;
make_tuple(ref(s)) // yields tuple<string&>, where the element refers to s
```

6 "nico" 的类型是 const char[5]，但它使用类型特征 std::decay() 衰减为 const char*（参见第 5.4.2 节，第 132 页）。

| Operation | Effect |
| :--- | :--- |
| `tuple<T1, T2, ..., Tn> t` | 创建一个带有 n 个指定类型元素的元组，使用其默认构造函数初始化（基本类型为 0） |
| `tuple<T1, T2, ..., Tn> t(v1, v2, ..., vn)` | 创建一个带有 n 个指定类型元素的元组，使用指定值初始化 |
| `tuple<T1, T2> t(p)` | 创建一个带有两个指定类型元素的元组，使用传递的 pair p 的值初始化（p 的类型必须匹配） |
| `t = t2` | 将 t2 的值赋给 t |
| `t = p` | 将 pair p 赋给一个两个元素的元组（pair p 的类型必须匹配） |
| `t1 == t2` | 返回 t1 是否等于 t2（如果所有元素的 == 比较都为 true，则返回 true） |
| `t1 != t2` | 返回 t1 是否不等于 t2 (!(t1==t2)) |
| `t1 < t2` | 返回 t1 是否小于 t2（使用字典序比较） |
| `t1 > t2` | 返回 t1 是否大于 t2 (t2<t1) |
| `t1 <= t2` | 返回 t1 是否小于或等于 t2 (!(t2<t1)) |
| `t1 >= t2` | 返回 t1 是否大于或等于 t2 (!(t1<t2)) |
| `t1.swap(t2)` | 交换 t1 和 t2 的数据（自 C++11 起） |
| `swap(t1, t2)` | 相同（作为全局函数，自 C++11 起） |
| `make_tuple(v1, v2, ...)` | 创建一个带有所有传递值的类型和值的元组，并允许从元组中提取值 |
| `tie(ref1, ref2, ...)` | 创建一个引用元组，允许从元组中提取（单个）值 |

### 表 5.2. 元组的操作

如果你想通过元组修改现有值，这可能很重要：

```
std::string s;
auto x = std::make_tuple(s); // x is of type tuple<string>
std::get<0>(x) = "my value"; // modifies x but not s
```

```
auto y = std::make_tuple(ref(s)); // y is of type tuple<string&>, thus y refers to s
std::get<0>(y) = "my value"; // modifies y
```

通过将引用与 make_tuple() 一起使用，你可以将元组的值提取回其他变量。考虑以下示例：

```
std::tuple<int,float,std::string> t(77,1.1,"more light");
int i;
float f;
std::string s;
// assign values of t to i, f, and s:
std::make_tuple(std::ref(i),std::ref(f),std::ref(s)) = t;
```

为了使在元组中使用引用更加方便，tie() 创建一个引用元组：

```
std::tuple<int,float,std::string> t(77,1.1,"more light");
int i;
float f;
std::string s;
std::tie(i,f,s) = t; // assigns values of t to i, f, and s
```

在这里，std::tie(i,f,s) 创建一个带有 i、f 和 s 引用的元组，因此 t 的赋值将 t 中的元素赋给 i、f 和 s。

使用 std::tie::ignore 允许在使用 tie() 解析时忽略元组元素。这可以用于部分提取元组值：

```
std::tuple<int,float,std::string> t(77,1.1,"more light");
int i;
std::string s;
std::tie(i,std::ignore,s) = t; // assigns first and third value of t to i and s
```

## 元组和初始化列表

用于以可变数量的参数初始化元组的构造函数被声明为 explicit：

```
namespace std {
template <typename... Types>
class tuple {
public:
explicit tuple(const Types&&...);
template <typename... UTypes> explicit tuple(UTypes&&...);
...
} };
```

原因是避免将单个值隐式转换为一个元素的元组：

```
template <typename... Args>
void foo (const std::tuple<Args...>& t);
```

```
foo(42); // ERROR: explicit conversion to tuple<> required
foo(make_tuple(42)); // OK
```

然而，这种情况在使用初始化列表定义元组值时会有后果。例如，你不能使用赋值语法来初始化元组，因为这被视为隐式转换：

```
std::tuple<int,double> t1(42,3.14); // OK, old syntax
std::tuple<int,double> t2{42,3.14}; // OK, new syntax
std::tuple<int,double> t3 = {42,3.14}; // ERROR
```

此外，你不能在期望元组的地方传递初始化列表：

```
std::vector<std::tuple<int,float>> v { {1,1.0}, {2,2.0} }; // ERROR
std::tuple<int,int,int> foo() {
    return { 1, 2, 3 }; // ERROR
}
```

请注意，这对 pair<> 和容器（array<> 除外）有效：

```
std::vector<std::pair<int,float>> v1 { {1,1.0}, {2,2.0} }; // OK
std::vector<std::vector<float>> v2 { {1,1.0}, {2,2.0} }; // OK
std::vector<int> foo2() {
    return { 1, 2, 3 }; // OK
}
```

但对于元组，你必须显式地将初始值转换为元组（例如，通过使用 make_tuple()）：

```
std::vector<std::tuple<int,float>> v { std::make_tuple(1,1.0),
                                       std::make_tuple(2,2.0) }; // OK
std::tuple<int,int,int> foo() {
    return std::make_tuple(1,2,3); // OK
}
```

## 其他元组特性

对于元组，声明了一些额外的辅助工具，特别是为了支持泛型编程：

- tuple_size<tupletype>::value 返回元素的数量。
- tuple_element<idx, tupletype>::type 返回索引为 idx 的元素的类型（这是 get() 返回的类型）。
- tuple_cat() 将多个元组连接为一个元组。

tuple_size<> 和 tuple_element<> 的使用显示如下示例：

```
typename std::tuple<int,float,std::string>::type TupleType;
std::tuple_size<TupleType>::value // yields 3
std::tuple_element<1,TupleType>::type // yields float
```

你可以使用 tuple_cat() 连接所有形式的元组，包括 pair<>：

```
int n;
auto tt = std::tuple_cat (std::make_tuple(42,7.7,"hello"),
                          std::tie(n));
```

在这里，tt 变成一个包含所有传递元组元素的元组，包括最后一个元素是 n 的引用这一事实。

