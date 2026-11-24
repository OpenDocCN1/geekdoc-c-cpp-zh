

- 作为 NTTPs 的浮点类型按位进行相等比较。

## 第 10 章

## 新的 STL 元素

本章中，我们将探讨 C++20 如何为我们带来各种较小的库改进。我们将看到可靠的方法，在不改变底层位表示的情况下将一种类型按位转换为另一种类型；一种现代的方式来检索源位置信息，取代我们大多数人习惯使用的 `__FUNCTION__` 和 `__LINE__` 的旧方式；当我们想知道某个键是否存在时，容器的一个不错的改进；以及对 `std::string` 的添加，最终允许我们检查一个字符串是否以另一个字符串开头或结尾。

### 10.1 bit_cast：重新解释你的对象

当我们使用底层代码时，我们会遇到这样的需求：在不改变底层位表示的情况下，将一种类型按位转换为另一种类型。一个示例是网络数据的序列化，其中数据以字节流形式传入，我们需要将数据转换回对象，或者反之亦然。我们有时也需要将一种类型转换为另一种类型。一个示例是显示 `float` 的位表示。在那里，我们将 `float` 转换为 `int` 以显示底层表示。以下清单展示了 C++20 之前我们可用的选项：

```
float pi = 3.14f;
```

```
uint32_t a = static_cast<uint32_t>(pi);  ① Does not do what we want
//uint32_t b = reinterpret_cast<uint32_t>(pi);  ② Does not compile
③ Uses type-punning, can result in UB
uint32_t c = *reinterpret_cast<uint32_t*>(&pi);

union FloatOrInt {
    float f;
    uint32_t i;
};

FloatOrInt u(pi);

uint32_t d = u.i;  ④ A lot of code just for a simple cast

uint32_t f();
memcpy(&f, &pi, sizeof(f));  ⑤ Copying the value
```

乍一看，它们都很好。我们从工具箱中最安全的转换开始，即 4 中的 static_cast。看起来不错的东西在这里并不能按我们想要的方式工作。static_cast 从 float 到 int 进行了正确的转换，在此示例中，这意味着转换后 a 包含值 3，而不是 pi 的浮点表示。

下一个逻辑选择是 3，其中使用 reinterpret_cast 将一个值转换为另一个值。但是，这段代码甚至无法编译，因为在此处使用 reinterpret_cast 是无效的。

这引出了尝试 2，其中我们对 pi 的指针使用 reinterpret_cast，然后对结果进行解引用。不好的一点是，这种方法似乎有效。但是，取决于编译器和编译器的优化级别，结果可能不是我们想要的。使用这种转换，我们探讨了类型擦写（type-punning），即通过另一种类型的指针对一种类型的指针进行别名。编译器可能会将其优化掉，最终我们会得到一个意外的结果。如果警告级别足够高，编译器确实会对此发出警告。

是的，在 C++ 中可靠地完成这项任务很困难。那么，让我们看看方法 1，它需要最多的代码。我们使用一个包含 float 和 int 成员的 union。然后我们用 pi 设置 float 成员，并读回 int 成员。对于如此简单的任务来说，代码量很大，而且我们仍然处于 UB-land！在 C 中有效且取决于优化级别的东西在 C++ 中是不允许的。在 C++ 中，我们只允许读取 union 的 *活跃的* 成员。因此，在我们的例子中，我们只能读回 f，而不能读回 i。

这让我们只能选择看似不可行的方案，即使用 `memcpy` 将 float 复制到 int 中，如 ⑤ 所示。这实际上可以可靠地工作，并且是定义良好的行为。只是代码看起来不太吸引人。互联网上的搜索表明，其他人也遇到了这种情况，并围绕该 `memcpy` 编写了一个名为 `bit_cast` 的函数包装器。当然，`bit_cast` 然后会执行一些额外的检查，例如确保源和目标的大小相同。

在 C++20 中，我们无需自己实现 `bit_cast`，因为标准现在在头文件 `<bit>` 中提供了该类型：

```cpp
const float pi = 3.14f;
const uint32_t pii = std::bit_cast<uint32_t>(pi);
```

除了我们不需要实现和维护 `bit_cast` 之外，这种新类型确保执行各种检查以确保转换有效。两种类型不仅需要大小相同，还需要是平凡可复制的。保持不变的是，`bit_cast` 不执行任何类型的舍入。在示例中，.14 被截断，只有 3 最终出现在 `pii` 中。

对于那些拥有大量 `constexpr` 代码的人来说，好消息是 STL 的 `bit_cast` 是 `constexpr`，前提是两种类型及其子对象具有：

- 无 union
- 无指针或成员指针
- 无 volatile
- 无为引用的非静态数据成员

C++20 首次使我们能够使用 `bit_cast`，以一种标准化的方式将一种类型的位值转换为另一种类型，前提是类型满足上述要求。作为额外福利，`bit_cast` 也是 `constexpr`。

![](img/635f34fb26e1a64d26e9e1f28a5b522d_268_0.png)

图 10.1：数字 1 在小端和大端格式中的布局可视化。

### 10.2 endian：编译时字节序检测

当你使用传输数据或需要保存到磁盘的文件格式的网络代码时，你可能已经不得不调整数据的字节。例如，网络流量被定义为网络字节序，即大端。但是，今天，大多数计算机使用小端作为字节序。例如，虽然 Motorola 使用大端芯片，但 Intel 和 ARM 芯片是小端。为了能够从小端主机向大端主机传输数据，小端主机必须将数据交换为大端字节序。在 Linux 上，我们有 C 函数 htons 和 htonl，分别用于交换 uint16_t 或 uint32_t 值的字节序。让我一直感到困扰的是，我必须根据相应的类型记住并应用正确的函数。例如，我可以轻松使用 htons 交换 uint32_t，只交换 uint32_t 的一半字节。在重构或协议更改期间，这尤其痛苦，因为对我们来说，仅更改数据的类型是不够的，我们还需要仔细查看所有字节交换。

hton

该名称代表主机到网络。这些函数也有反向版本，通常用于 Linux 或其他类 POSIX 系统。

出于这个原因，我们通常在这两个 C 函数周围编写一个 C++ 包装函数，并让它们在类型上重载。但还有另一个缺点。C 函数不是 constexpr。大部分需要交换的数据确实是动态的，在编译时未知，但有些数据在编译时是已知的。例如，协议修订版或类似的静态内容。能够在编译时交换此类数据将很好。

编写我们自己的 hton 函数并不难。每次编写 hton 时麻烦的部分是找出是否需要在特定机器上进行交换。hton 的作用是在小端主机上交换，但在大端主机上不执行任何操作。我们需要使用一些预定义的编译器常量来在编译时获取此信息。当然，它们在不同编译器之间可能略有不同。

C++20 将类枚举 std::endian 添加到 <bit> 头文件中。很棒的是，由于类枚举的特性，std::endian 是一个编译时值。这现在允许我们例如实现一个 ByteSwap 函数，使用 if constexpr，如果我们手动实现交换逻辑，则可以使整个函数成为 constexpr：

```cpp
constexpr auto ByteSwap(std::integral auto value)
{
    if constexpr((std::endian::native == std::endian::big) ||
        (sizeof(value) == 1)) {  // chars don't need swapping
            return value;
        } else {
            return ReverseBytes(value);
        }
}
```

该实现假设存在一个实际执行交换的 ReverseBytes 函数。这样，例如，可以为 8、16、32 和 64 位提供四个不同的重载。我们将 if constexpr 与 std::endian 一起使用，仅在我们处于小端机器且类型大小大于一时才调用 ReverseBytes。否则，ByteSwap 返回传递给它的值。ByteSwap 使用我们在 §1.9 第 34 页中已经讨论过的简写函数模板语法。通过 concept std::integral，我们确保仅交换整数类型。我更喜欢这种方式，因为这样我们就可以围绕 ByteSwap 编写泛型代码。我们也可以将 uint8_t 传递给 ByteSwap，实现确保此类类型永远不会被交换。

std::endian 有三个枚举值：

- little

