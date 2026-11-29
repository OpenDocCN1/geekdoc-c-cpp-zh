
而不是重新做一遍确定版本的所有工作。这让你可以自动获得可复现的构建。换句话说，得益于 *Cargo.lock* 文件，你的项目将保持在 0.3.14，直到你显式升级。

## 更新 crate 以获取新版本

当你*确实*想要更新一个 crate 时，Cargo 提供了另一个命令 `update`，它会忽略 *Cargo.lock* 文件，并找出所有符合你在 *Cargo.toml* 中指定要求的最新版本。如果可行，Cargo 会将这些版本写入 *Cargo.lock* 文件。

但默认情况下，Cargo 只会查找大于 0.3.0 且小于 0.4.0 的版本。如果 `rand` crate 发布两个新版本 0.3.15 和 0.4.0，那么运行 `cargo update` 时你会看到以下内容：

```
$ cargo update
    Updating registry `https://github.com/rust-lang/crates.io-index`
    Updating rand v0.3.14 -> v0.3.15
```

此时，你还会注意到 *Cargo.lock* 文件发生变化，指出你现在使用的 `rand` crate 版本是 0.3.15。

如果你想使用 `rand` 0.4.0 版本或 0.4.x 系列中的任何版本，你必须改为更新 *Cargo.toml* 文件，使其如下所示：

`Cargo.toml`

```
[dependencies]

rand = "0.4.0"
```

下次运行 `cargo build` 时，Cargo 将更新可用 crate 的注册表，并根据你指定的新版本重新评估你的 `rand` 要求。

关于 Cargo 及其生态系统还有很多可说的内容，我们将在第 14 章中讨论，但目前你只需要知道这些。Cargo 使复用库变得非常容易，因此 Rust 开发者能够编写由许多包组装而成的较小项目。

## 生成随机数

现在你已经将 `rand` crate 添加到 *Cargo.toml*，让我们开始使用 `rand`。下一步是更新 *src/main.rs*，如清单 2-3 所示。

```rust
use std::io;
❶ use rand::Rng;

fn main() {
    println!("Guess the number!");

❷ let secret_number = rand::thread_rng().gen_range(1, 101);

    println!("The secret number is: {}", secret_number);

    println!("Please input your guess.");

    let mut guess = String::new();

    io::stdin().read_line(&mut guess)
        .expect("Failed to read line");

    println!("You guessed: {}", guess);
}
```

### 清单 2-3：添加生成随机数的代码

首先，我们添加一行 `use rand::Rng;` ❶。Rng trait 定义了随机数生成器实现的方法，并且我们必须将该 trait 引入作用域才能使用这些方法。第 10 章将详细介绍 trait。

接下来，我们在中间再添加两行 ❷。rand::thread_rng 函数将为我们提供将要使用的特定随机数生成器：一个与当前执行线程相关、由操作系统提供种子的生成器。然后我们在随机数生成器上调用 gen_range 方法。该方法由我们通过 use rand::Rng 语句引入作用域的 Rng trait 定义。gen_range 方法接受两个数字作为参数，并在它们之间生成一个随机数。它包含下界但不包含上界，因此我们需要指定 1 和 101 来请求 1 到 100 之间的数字。

> **注意** 你不可能凭空知道该使用哪些 trait，以及该调用某个 crate 中的哪些函数和方法。使用 crate 的说明位于每个 crate 的文档中。Cargo 的另一个实用功能是，你可以运行 cargo doc --open 命令，它会在本地构建所有依赖项提供的文档，并在浏览器中打开。例如，如果你对 rand crate 中的其他功能感兴趣，可以运行 cargo doc --open，然后单击左侧边栏中的 rand。

我们在代码中间添加的第二行会打印秘密数字。这在开发程序时便于测试，但我们会在最终版本中删除它。如果程序一启动就打印答案，那就没什么游戏性了！

尝试运行几次程序：

```
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 7
Please input your guess.
4
You guessed: 4
$ cargo run
Running `target/debug/guessing_game`
Guess the number!
The secret number is: 83
Please input your guess.
5
You guessed: 5
```

你应该会得到不同的随机数，并且它们都应该是 1 到 100 之间的数字。干得好！

## 将猜测与秘密数字进行比较

现在我们有了用户输入和随机数，就可以比较它们了。该步骤如清单 2-4 所示。注意，这段代码现在还无法编译，我们会稍后解释。

`src/main.rs`

```rust
use std::io;
❶ use std::cmp::Ordering;
use rand::Rng;

fn main() {
    // --snip--

    println!("You guessed: {}", guess);

    match ❷ guess.cmp(&secret_number) ❸ {
        Ordering::Less => println!("Too small!"),
        Ordering::Greater => println!("Too big!"),
        Ordering::Equal => println!("You win!"),
    }
}
```

*清单 2-4：处理比较两个数字时可能的返回值*

这里第一个新内容又是一个 use 语句 ❶，它从标准库中将一个名为 std::cmp::Ordering 的类型引入作用域。与 Result 一样，Ordering 也是另一个枚举，但 Ordering 的变体是 Less、Greater 和 Equal。这些是比较两个值时可能出现的三种结果。

然后我们在底部添加五行使用 Ordering 类型的新代码。cmp 方法 ❷ 比较两个值，并且可以在任何可比较的内容上调用。它接受一个指向你要与之比较的内容的引用：这里它将 guess 与 secret_number 进行比较。然后它返回我们通过 use 语句引入作用域的 Ordering 枚举的一个变体。我们使用 match 表达式 ❸ 来根据使用 guess 和 secret_number 中的值调用 cmp 后返回的 Ordering 变体决定接下来做什么。

match 表达式由多个分支组成。一个分支由模式和当提供给 match 表达式开头的值符合该分支的模式时应运行的代码组成。Rust 会取得提供给 match 的值，并依次查看每个分支的模式。match 构造和模式是 Rust 中强大的特性，让你能够表达代码可能遇到的各种情况，并确保你处理所有情况。这些特性将分别在第 6 章和第 18 章中详细介绍。

让我们通过一个示例来了解这里使用的 `match` 表达式会发生什么。假设用户猜了 50，而这次随机生成的秘密数字是 38。当代码将 50 与 38 比较时，`cmp` 方法将返回 `Ordering::Greater`，因为 50 大于 38。`match` 表达式获取 `Ordering::Greater` 值，并开始检查每个分支的模式。它查看第一个分支的模式 `Ordering::Less`，发现值 `Ordering::Greater` 不匹配 `Ordering::Less`，于是忽略该分支中的代码并转到下一个分支。下一个分支的模式 `Ordering::Greater` 确实匹配 `Ordering::Greater`！该分支中关联的代码将执行，并在屏幕上打印 `Too big!`。`match` 表达式结束，因为在这种情况下它无需查看最后一个分支。

然而，清单 2-4 中的代码现在还无法编译。让我们试试：

```text
$ cargo build
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
error[E0308]: mismatched types
 --> src/main.rs:23:21
   |
23 |     match guess.cmp(&secret_number) {
   |                     ^^^^^^^^^^^^^^ expected struct `std::string::String`,
found integral variable
   |
   = note: expected type `&std::string::String`
   = note:    found type `&{integer}`

error: aborting due to previous error
Could not compile `guessing_game`.
```

错误的核心指出存在*类型不匹配*。Rust 具有强静态类型系统。不过，它也有类型推断。当我们编写 `let mut guess = String::new()` 时，Rust 能够推断出 `guess` 应该是 `String`，并且没有让我们编写类型。另一方面，`secret_number` 是数字类型。有几种数字类型可以表示 1 到 100 之间的值：`i32`，32 位数字；`u32`，无符号 32 位数字；`i64`，64 位数字；以及其他类型。Rust 默认使用 `i32`，这就是 `secret_number` 的类型，除非你在其他地方添加了类型信息，使 Rust 推断出不同的数值类型。这里报错的原因是 Rust 无法比较字符串和数字类型。

最终，我们希望将程序读取的 `String` 输入转换为真正的数字类型，以便与秘密数字进行数值比较。我们可以通过在 `main` 函数体中添加以下两行来实现：

src/main.rs

```rust
// --snip--

let mut guess = String::new();
```
