

让我们再次运行程序，这次传入不会导致错误的参数，但仍然将标准输出重定向到文件中，如下所示：

```
$ cargo run to poem.txt > output.txt
```

我们不会在终端中看到任何输出，而 *output.txt* 将包含我们的结果：

| output.txt | |
| --- | --- |
| | 你也是个无名小卒吗？<br>做个大人物多么乏味！ |

这表明我们现在恰当地将标准输出用于成功输出，将标准错误用于错误输出。

## 总结

本章回顾了你到目前为止学到的一些主要概念，并介绍了如何在 Rust 中执行常见的 I/O 操作。通过使用命令行参数、文件、环境变量以及用于打印错误的 eprintln! 宏，你现在已经准备好编写命令行应用程序了。借助前面章节中的概念，你的代码将组织良好，能把数据有效地存储在合适的数据结构中，能妥善处理错误，并且经过良好的测试。

接下来，我们将探索一些受函数式语言影响的 Rust 特性：闭包与迭代器。

## 13

## 函数式语言特性：迭代器与闭包

![](img/bbd319a26287a2bfc6b979b7d4f184a4_294_0.png)

Rust 的设计从许多现有语言和技术中汲取了灵感，其中一个重要影响是*函数式编程*。以函数式风格进行编程通常包括把函数当作值来使用：将它们作为参数传递、从其他函数中返回它们、将它们赋值给变量以供稍后执行，等等。

在本章中，我们不会争论函数式编程是什么或不是什么，而是讨论 Rust 中一些与许多通常被称为函数式的语言中的特性相似的特性。

更具体地说，我们将涵盖：

-   *闭包*，一种可以存储在变量中的类函数构造
-   *迭代器*，一种处理一系列元素的方式
-   如何使用这两个特性来改进第 12 章中的 I/O 项目
-   这两个特性的性能（剧透警告：它们比你想象的更快！）

我们在其他章节中介绍过的其他 Rust 特性，例如模式匹配和枚举，也受到了函数式风格的影响。掌握闭包和迭代器是编写地道、快速的 Rust 代码的重要部分，因此我们将用整个一章来讨论它们。

## 闭包：可以捕获其环境的匿名函数

Rust 的闭包是匿名函数，你可以将其保存在变量中或作为参数传递给其他函数。你可以在一个地方创建闭包，然后在不同的上下文中调用该闭包对其进行求值。与函数不同，闭包可以捕获定义它们的作用域中的值。我们将演示这些闭包特性如何实现代码复用和行为定制。

### 使用闭包创建行为的抽象

让我们来看一个示例场景，其中存储一个稍后执行的闭包会很有用。在此过程中，我们将讨论闭包的语法、类型推断和 trait。

考虑这样一个假想情形：我们在一家初创公司工作，正在开发一个生成自定义健身计划的应用。后端用 Rust 编写，生成健身计划的算法会考虑许多因素，例如应用用户的年龄、身体质量指数、运动偏好、近期锻炼情况以及他们指定的强度数字。在这个示例中，实际使用的算法并不重要；重要的是这个计算需要几秒钟。我们只想在需要时调用这个算法，并且只调用一次，这样就不会让用户等待不必要的时间。

我们将使用清单 13-1 中所示的 simulated_expensive_calculation 函数来模拟调用这个假想算法，该函数将打印 calculating slowly...，等待 2 秒，然后返回我们传入的任何数字。

```
src/main.rs
use std::thread;
use std::time::Duration;

fn simulated_expensive_calculation(intensity: u32) -> u32 {
    println!("calculating slowly...");
    thread::sleep(Duration::from_secs(2));
    intensity
}
```

清单 13-1：一个用于替代某个大约需要 2 秒运行时间的假想计算的函数

接下来是 main 函数，它包含本示例中健身应用的重要部分。这个函数代表当用户请求健身计划时应用将调用的代码。由于与应用前端的交互与使用闭包无关，我们将硬编码代表程序输入的值，并打印输出。

所需的输入如下：

-   用户提供的强度数字，在请求健身时指定，用于表明他们想要低强度健身还是高强度健身
-   一个随机数，将为健身计划产生一些变化

输出将是推荐的健身计划。清单 13-2 展示了我们将要使用的 main 函数。

```rust
// src/main.rs
fn main() {
    let simulated_user_specified_value = 10;
    let simulated_random_number = 7;

    generate_workout(
        simulated_user_specified_value,
        simulated_random_number
    );
}
```

清单 13-2：一个带有硬编码值的 main 函数，用于模拟用户输入和随机数生成

为了简单起见，我们将变量 simulated_user_specified_value 硬编码为 10，将变量 simulated_random_number 硬编码为 7；在实际程序中，我们会从应用前端获取强度数字，并使用 rand crate 生成随机数，就像我们在第 2 章的猜谜游戏示例中所做的那样。main 函数使用模拟的输入值调用 generate_workout 函数。

现在我们已经有了上下文，让我们来看算法。清单 13-3 中的 generate_workout 函数包含本示例中我们最关心的应用业务逻辑。本示例中其余的代码更改都将针对这个函数进行。

```rust
// src/main.rs
fn generate_workout(intensity: u32, random_number: u32) {
    if intensity < 25 {
        println!(
            "Today, do {} pushups!",
            simulated_expensive_calculation(intensity)
        );
        println!(
            "Next, do {} situps!",
            simulated_expensive_calculation(intensity)
        );
    } else {
        if random_number == 3 {
            println!("Take a break today! Remember to stay hydrated!");
        } else {
            println!(
                "Today, run for {} minutes!",
                simulated_expensive_calculation(intensity)
            );
        }
    }
}
```

*清单 13-3：根据输入和对 `simulated_expensive_calculation` 函数的调用打印健身计划的业务逻辑*

清单 13-3 中的代码多次调用了这个缓慢的计算函数。第一个 if 块 ❶ 调用了两次 `simulated_expensive_calculation`，外层 else 内部的 if ❷ 根本没有调用它，而第二个 else 分支 ❸ 中的代码调用了一次。

`generate_workout` 函数期望的行为是首先检查用户想要低强度健身（由小于 25 的数字表示）还是高强度健身（25 或更大的数字）。

低强度健身计划将基于我们正在模拟的复杂算法推荐一定数量的俯卧撑和仰卧起坐。

如果用户想要高强度健身，还有一些额外的逻辑：如果应用生成的随机数的值恰好是 3，应用将建议休息和补充水分。如果不是，用户将获得基于复杂算法的若干分钟跑步。

这段代码现在按业务方期望的方式工作，但假设数据科学团队决定我们将来需要对调用 `simulated_expensive_calculation` 函数的方式做一些更改。为了在那些更改发生时简化更新，我们希望重构这段代码，使其只调用一次 `simulated_expensive_calculation` 函数。我们还希望去掉当前不必要地调用该函数两次的地方，同时在这个过程中不增加对该函数的任何其他调用。也就是说，如果不需要结果，我们就不想调用它，而且我们仍然只想调用它一次。

### 使用函数进行重构

我们可以通过多种方式重构这个健身程序。首先，我们将尝试把对 `simulated_expensive_calculation` 函数的重复调用提取到一个变量中，如清单 13-4 所示。

```rust
src/main.rs

fn generate_workout(intensity: u32, random_number: u32) {
    let expensive_result = simulated_expensive_calculation(intensity);

    if intensity < 25 {
        println!(
            "Today, do {} pushups!",
            expensive_result
        );
        println!(
            "Next, do {} situps!",
            expensive_result
        );
    } else {
```

