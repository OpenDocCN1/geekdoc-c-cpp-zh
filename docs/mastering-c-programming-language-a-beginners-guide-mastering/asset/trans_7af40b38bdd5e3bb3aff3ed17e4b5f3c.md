

```cpp
std::vector<int> numb; // (1)
for (int c = begin; c < end; c +=
    inc) {
    numb.push_back(c);
}
return numb;
}
```

```cpp
int main() {
    std::cout << std::endl;
    const auto numb = getNumb(-10, 11);
    for (auto n: numb) std::cout << n << " ";
    std::cout << "\n\n";
    for (auto n: getNumb(0, 101, 5))
    std::cout << n << " ";
    std::cout << "\n\n";
}
```

## 惰性生成器

### 示例：

```cpp
#include <iostream>
#include <vector>
generator<int> generatorForNumb(int
begin, int inc = 2) {
for (int c = begin; c += inc) {
    co_yield c;
}
}
```

```cpp
int main() {
    std::cout << std::endl;
    const auto numb = generatorForNumb(-5);
    for (int c = 1; c <= 30; ++c)
    std::cout << numb << " ";
    std::cout << "\n\n";
    for (auto n: generatorForNumb(0,
    4)) std::cout << n << " ";
    std::cout << "\n\n";
}
```

## std::generator：范围同步协程生成器

### 示例：

```cpp
std::generator<int> fib(int maxi) {
    co_yield 0;
    auto c = 0, d = 1;
    for (auto n : std::views::iota(0, maxi))
    {
    auto next = c + d;
    c = d, d = next; co_yield next;
    }
}

int answer_to_the_universe() {
    auto coro = fib(6);
    return std::accumulate(coro |
    std::views::drop(4), 0);
}
```

## 动机

C++ 20 中的协程支持相当有限。同步生成器是协程的标准，如果没有本文所述的技术，这些协程将无法实现。编写高效且行为得当的递归生成器；因此，标准应该提供一个。

## 设计

虽然提议的 std::generator 接口很简单，但有几点值得注意。

- input_view：std::generator 的输入视图是一个不可复制的视图，它模拟 input_range 并生成仅移动迭代器。协程帧是一种独一无二的资源（即使协程句柄是可复制的）。不幸的是，某些生成器可以满足视图限制，但无法满足视图 O(1) 销毁要求：

```cpp
template <typename D>
std::generator<D> all(std::vector<D>
vec) { for(auto & e : vec) {
co_yield e;
}
}
```

## 头文件

生成器类可以放置在几个位置。

- <coroutine>，但 coroutine 是一个低级头文件，而 generator 依赖于 <type_traits> 和 <iterator> 部分。
- <ranges>
- 一个新的 <generator>

## 值类型可以单独指定

本提案允许我们定义“产出”类型（即迭代器的“引用”类型，不需要是引用）以及与之对应的值类型。这使得范围能够支持代理类型和包装引用，例如在以下 zip 实现中：

```cpp
template<std::ranges::input_range Rng1,
 std::ranges::input_range Rng2> generator<
 std::tuple<std::ranges::range_reference_t<Rng1>,
 std::ranges::range_reference_t<Rng2>>,
 std::tuple<std::ranges::range_value_type<Rng1>,
 std::ranges::range_value_type<Rng2>>>
 zip(Rng1 R1, Rng2 R2) {
 auto it1 = std::ranges::begin(R1);
 auto it2 = std::ranges::begin(R2);
 auto end1 = std::ranges::end(R1);
 auto end2 = std::ranges::end(R2); while
 (it1 != end1 && it2 != end2) {
     co_yield {*it1, *it2};
     ++it1; ++it2;
 }
}
```

在第二个示例中使用 string 作为值类型，可以保证调用代码采取必要的预防措施，以确保遍历生成器不会使任何返回值失效。

```cpp
// Yielding string literals
std::generator<std::string_view> string_views() {
    co_yield "foo";
    co_yield "bar";
}
```

```cpp
std::generator<std::string_view,
               std::string> strings() {
    co_yield "start";
    std::string stv;
    for (auto stv : string_views()) { st = stv;
        st.push_back('!'); co_yield st;
    }
    co_yield "end";
}
```

```cpp
auto v =
    std::to<std::vector>(strings());
```

## 递归生成器

“递归生成器”是一种协程，允许直接 co_yield 相同类型的生成器，以将其元素作为当前生成器的元素发出。

例如，生成器可以 co_yield 相同类型的其他生成器。

```cpp
generator<const std::string&> delete_rows(std::string table1, std::vector<int>
ids) {
    for (int Id : ids) {
        co_yield std::format("DELETE FROM
{0} WHERE id = {3}", table1, Id);
    }
}
```

```cpp
generator<const std::string&> all_queries() {
    co_yield elements_of(delete_rows("user", {3, 4, 7, 11}));
    co_yield elements_of(delete_rows("order", {10, 16}));
}
```

### 示例：

生成器的递归用法也是可能的。

```cpp
struct Trees {
    Trees* left; Trees* right; int val;
};
```

```cpp
generator<int> visit(Trees& trees) {
    if (trees.left) co_yield elements_of(visit(*trees.left)); co_yield trees.value;
    if (trees.right) co_yield elements_of(visit(*trees.right));
}
```

直接产出嵌套生成器的能力相较于遍历嵌套生成器的内容并手动产出其每个元素，提供了某些性能优势，并且更加简洁。

使用嵌套生成器时，顶层协程的消费者在递增迭代器时可以直接恢复当前叶子生成器，但手动遍历子生成器的元素每个序列元素需要 O(depth) 次协程恢复/挂起。

示例：非递归版本每个元素具有 O(depth) 次恢复/挂起，因此更难编写。

```cpp
generator<int> slow_visit(Trees& trees) {
    if (trees.left) {
        for (int y : elements_of(visit(*tree.left()))) co_yield y;
    }
    co_yield trees.value; if (trees.right) {
        for (int y : elements_of(visit(*trees.right())))
    }
    co_yield y;
}
```

来自嵌套生成器协程体的异常会从 co yield 表达式重新抛入父协程，而不是从顶层 "iterator::operator++()" 传播。这基于这样的心理模型："co_yield someGenerator" 在语义上等同于手动遍历元素并逐个产出。

### 例如，嵌套 ints() 和手动 ints() 在语义上相似

```cpp
generator<int> might_throw() {
    co_yield 0;
    throw some_error{};
}
```

```cpp
generator<int> nested_ints() {
    try
    {
        co_yield elements_of(might_throw());
    } catch (const some_error&) {}
    co_yield 1;
}
```

// nested_ints() 在语义上等效

```cpp
generator<int> manual_ints() {
    try {
        for (int y : might_throw()) { co_yield y;
        }
    } catch (const some_error&) { co_yield 1;
    }
}
```

```cpp
void consumer() {
    for (int y : nested_ints()) {
        std::cout << y << " ";
    }
}
```

```cpp
for (int y : manual_ints()) {
    std::cout << y << " ";
}
```

## elements_of

当嵌套生成器类型可转换为当前生成器的值类型时，elements_of 是一个防止歧义的实用函数。

### 示例：

```cpp
generator<int> g()
{
    co_yield 22;
}

generator<any> h()
{
    co_yield g();
}
```

- 为避免此问题：
  - co_yield 表达式应始终直接产出值以防止此问题。
  - co_yield elements_of(expression) 返回嵌套生成器的值。

我们还建议将 co_yield elements_of(x) 扩展为方便地产出除生成器之外的任意范围的值。

```cpp
generator<int> g()
{
    std::vector<int> y = /*...*/;
    co_yield elements_of(y);
}
```

## 对称传递

使用对称传递，递归形式可以快速实现。此功能之前在 [CppCoro] 中作为单独的 recursive_generator 类型提供。

然而，由于 HALO 改进和对称传递，单一类型看起来非常高效。该功能每个生成器需要三个额外指针的内存成本。鉴于当前编译器对协程的支持状态，估计我们方法的运行时成本具有挑战性。然而，我们的测试表明，生成器和 recursive_generator（有时称为 non_recursively）之间没有可辨别的差异。值得注意的是，所提方法确保了 HALO 优化的可能性。

虽然我们认为单一生成器类型足够且提供了更好的 API，但有三种替代方案：

- 单一生成器类型中支持递归调用（本提案）。
- 一种递归生成器类型，可以从递归生成器或生成器返回值。这可能会在使用相同内存量的情况下带来最小的性能提升。
- 一种只能从其他 recursive_generator 类型返回值的递归生成器类型。

如果选择第三种选项，以下代码将不合法：

```cpp
generator<int> g();
recursive_generator<int> h() {
    co_yield g(); // incompatible types
}
```

