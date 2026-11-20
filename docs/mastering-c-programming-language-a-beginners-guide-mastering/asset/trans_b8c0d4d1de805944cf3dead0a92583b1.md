

## 函数模板重载

### 什么是函数模板的合法重载？

非模板函数重载（同名，但参数类型不同）的规则可应用于函数模板，如果满足以下条件，则重载有效：

- 返回类型不同。
- 除了参数命名和默认参数的存在之外，模板参数列表不同。

编译器比较普通函数的两个参数类型很简单，因为它知道所有信息。另一方面，模板中的类型可能尚未确定。因此，判断两个参数类型相等的估计规则是：非依赖类型和值必须匹配，依赖类型和表达式必须拼写完全一致，但模板参数除外，它们可以重命名。然而，如果在这样的不同拼写下，类型中的两个值被视为不同，但始终实例化为相同的值，则重载是不正确的，但编译器不需要进行诊断。

### 语法：

```
template<typename T>
void f(T*) { }
```

```
template<typename T>
void f(T) { }
```

## Future 和 Promise

Promise 和 Future 用于在线程之间传输单个项目。

- 生成结果的线程设置一个 std::promise 对象。
- 可以使用 std::future 对象来获取值、测试可用性，或暂停执行直到值可用。
- std::promise 和 std::future

下面的示例创建一个由另一个线程消费的 promise：

### 示例：

```
{
    auto pro = std::promise<std::string>();
    auto prod = std::thread([&]
    {
        promise.set_value("Hello
Everyone");
    });
    auto fut = promise.get_future();
    auto cons = std::thread([&]
    {
        std::cout << future.get();
    });
```

```
prod.join();
cons.join();
}
```

- std::future 和 std::packaged_task

std::packaged_task 将函数与其返回类型关联的 promise 结合：

### 示例：

```
template<typename F>
auto async_deferred(F&& func) ->
std::future<decltype(func())>
{
    auto task = std::packaged_task<decltype(func())>()(std::forward<F>(func));

    auto fut = task.get_future();

    std::thread(std::move(task)).detach();

    return std::move(fut);
}
```

线程立即开始运行。我们可以将其分离，或让它在作用域结束时加入。当 std::thread 函数调用完成时，结果即可用。

- std::future_errc 和 std::future_error：如果不满足 std::promise 和 std::future 的限制，将产生 std::future_error 异常。

异常的错误代码组件类型为 std::future_errc，其值以及某些测试用例如下：

### 示例：

```
enum class fut_errc {
  broken_promise = /*
  task is no longer shared */,
  future_already_retrieved = /*
  answer was already retrieved */,
  promise_already_satisfied = /*
  answer was stored already */,
  no_state = /*
  access to a promise in non-shared
  state */
};
```

- 未激活的 promise：

### 示例：

```
int tt()
{
  std::promise<int> pr;
  return 0;
}
```

- 未使用的活跃 promise：

```
int t()
{
  std::promise<int> pr;
  auto futu = pr.get_future();
  //blocks
  return 0;
}
```

- std::async 和 std::future：std::async 用于在以下天真的并行归并排序示例中启动多个并行的 merge_sort 进程。std::future 用于同步并等待结果：

### 示例：

```
#include <iostream>
using namespace std;
void merge(int low, int mid, int high,
vector<int>&num)
{
vector<int> copy(num.size() );
int a,b,c,d;
a=low;
b=low;
c=mid+1;

while ((a<=mid) &&(c<=high))
{
if (num [a]<=num [c] )
{
copy [b] =num [a] ;
b++;
}
else
{
copy [b] = num [c] ;
c++;
b++;
}
if (a > mid)
{
    for (d = c; d <= high; d++)
    {
        copy [b] = num [d] ;
        b++;
    }
}
else
{
    for (d = a; d <= mid; d++)
    {
        copy [b] = num [d] ;
        b++;
    }
}
for (d = low; d <= high; d++)
    swap (num [d] , copy [d] ) ;
}
```

```
void merge_sort (int low, int
high, vector<int>& num)
{
    int mid;
    if (low < high)
    {
        mid = low + (high - low) / 2;
        auto fut1 = std::async(std::launch::deferred, [&] ()
        {
            merge_sort (low,mid,num);
        });
        auto fut2 = std::async(std::launch::deferred, [&] ()
        {
            merge_sort (mid+1, high,
            num);
        });
        fut1.get();
        fut2.get();
        merge(low,mid,high,num);
    }
}
```

## 异步操作类

- **std::async**：用于执行异步操作
- **std::future**：让你访问异步操作的结果
- 异步操作的结果通过 **std::promise** 封装
- **std::packaged_task** 将函数与其返回类型对应的 promise 结合

## C++ 高阶函数

将函数作为输入的函数称为高阶函数。它用于函数式语言，这些语言在 C++ 中未被使用，但随着 C++11 引入 lambda 和 std::function，情况正在慢慢改变……许多人还不知道“std::function”并非可在所有情况下使用的工具。我们将向你展示如何将函数作为参数传递给单独的调用函数。通用算法 std::transform() 和 std::accumulate() 在本书的众多示例中已被使用，例如创建字符串实用程序以生成字符串的大写或小写副本，或对范围内的值求和。这些本质上是 map 和 fold 的高阶函数实现。高阶函数将一个或多个其他函数作为参数，并使用它们从一组数据（列表、向量、映射、树等）中生成新的数据集或值。在本示例中，我们将探讨如何使用 C++ 标准容器实现 map 和 fold 方法。

### 语法：

```
return_type func_name(func<return_type func_name(arg_list), other function args)
```

在上面的示例中，函数名接受名为 fun name 的函数作为参数。可以将其他参数传递给函数名和 fun name。

### 示例：

```
#include <bits/stdc++.h>
using namespace std;

// The function that will be provided
// to the calling function as an argument
bool Parser(string y)
{
    // Check if string start
    // with alphabet 'P'
    return y[0] == 'P';
}
```

```
vector<string> Parse(vector<string> b,
function<bool(string)>
Parser)
{
    vector<string> ans;
    // Traverse the vector a
    for (auto str : b) {
        if (Parser(str)) {
            ans.push_back(str);
        }
    }
    // Return the resultant vector
    return ans;
}
```

```
// Driver Code
int main()
{
    vector<string> dict = { "hello",
    "hoop",
    "Hi", "for" };
    // Function Call for Higher
    // Functions Call Order
    vector<string> ans = Parse(dict,
    Parser);

    // Results print
    for (auto str : ans) {
        cout << str << " ";
    }
    return 0;
}
```

### 输出：

Hoop Hi

## 高阶函数提供的以下优势

可以使用高阶函数解决许多问题。例如，创建一个函数，它接受一个列表和另一个函数作为输入，将第二个函数应用于列表的每个项目，然后返回新列表。这可以通过使用 Haskell 的内置高阶函数 map 轻松实现。map 的定义如下：

### 语法：

```
map :: (c -> d) -> [c] -> [d]
map _ [ ] = [ ]
map f (y : ys) = f y : map f ys
```

### 函数初始化是第一行

“Is of the type” 由元素的符号表示。
[c] 表示由实体编写的相似元素列表，最后一个 -> 后面始终是函数的返回类型。
在 Haskell 中，函数始终只返回一个对象。

(c->d) 是一个从 c 到 d 的函数。我们使用递归定义了 map，其中 [] 是空列表，表示“任何东西”。

第二行显示，如果同时提供空列表和任何函数，结果将是空列表。

## Map 实现

Map 是一种关联容器，以映射顺序存储项目。每个元素都有一个键值和一个映射值。两个映射值的键值不能相同。

**使用的函数如下：**

- 如果在映射中发现键值为 “b” 的元素，m::find() 返回指向它的迭代器，否则返回指向 end 的迭代器。
- m::erase()：删除映射的键值。
- m::equal_range()：以迭代器形式返回一对列表。该对指的是包含容器中所有键等于给定键的元素的范围的边界。
- m::insert()：此函数用于向映射容器插入元素。
- m::size()：m::size() 返回映射容器中的项目数。
- m::count()：返回映射中键值为 “a” 或 “f” 的元素的匹配数。

