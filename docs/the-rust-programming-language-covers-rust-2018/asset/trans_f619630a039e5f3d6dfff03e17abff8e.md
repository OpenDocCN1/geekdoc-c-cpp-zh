
这显示了带有 `.rs` 扩展名的源代码文件、可执行文件（在 Windows 上是 `main.exe`，但在所有其他平台上都是 `main`），以及在使用 Windows 时，一个带有 `.pdb` 扩展名、包含调试信息的文件。从这里开始，你可以这样运行 `main` 或 `main.exe` 文件：

```console
$ ./main # or .\main.exe on Windows
```

如果 `main.rs` 是你的 `Hello, world!` 程序，那么这一行会将 `Hello, world!` 打印到你的终端。

如果你更熟悉动态语言，例如 Ruby、Python 或 JavaScript，你可能不习惯将编译和运行程序作为分开的步骤。Rust 是一种*提前编译*的语言，这意味着你可以编译一个程序，并把可执行文件交给别人，即使他们没有安装 Rust 也能运行它。如果你给别人一个 `.rb`、`.py` 或 `.js` 文件，他们需要分别安装 Ruby、Python 或 JavaScript 实现。但在那些语言中，你只需要一条命令就能编译并运行你的程序。语言设计中的一切都是权衡。

对于简单的程序，仅使用 `rustc` 编译就足够了，但随着项目增长，你会希望管理所有选项，并让代码易于分享。接下来，我们将向你介绍 Cargo 工具，它将帮助你编写实际的 Rust 程序。

## 你好，Cargo！

Cargo 是 Rust 的构建系统和包管理器。大多数 Rust 开发者使用这个工具来管理他们的 Rust 项目，因为 Cargo 会为你处理许多任务，例如构建你的代码、下载你的代码所依赖的库，以及构建这些库。（我们把你代码所需的库称为*依赖项*。）

最简单的 Rust 程序，就像我们目前编写的那个，没有任何依赖项。因此，如果我们用 Cargo 构建 `Hello, world!` 项目，它只会用到 Cargo 中负责构建代码的部分。随着你编写更复杂的 Rust 程序，你会添加依赖项，而如果你使用 Cargo 启动项目，添加依赖项会容易得多。

由于绝大多数 Rust 项目都使用 Cargo，本书其余部分假设你也使用 Cargo。如果你使用了第 1 页“安装”一节中讨论的官方安装程序，那么 Cargo 会随 Rust 一起安装。如果你通过其他方式安装了 Rust，可以通过在终端中输入以下内容来检查是否安装了 Cargo：

```console
$ cargo --version
```

如果你看到版本号，说明你已经安装了！如果你看到错误，例如 `command not found`，请查看你所使用的安装方式的文档，以确定如何单独安装 Cargo。

## 使用 Cargo 创建项目

让我们使用 Cargo 创建一个新项目，并看看它与我们最初的 Hello, world! 项目有何不同。返回你的 *projects* 目录（或你决定存储代码的任何位置）。然后，在任何操作系统上，运行以下命令：

```console
$ cargo new hello_cargo
$ cd hello_cargo
```

第一条命令创建了一个名为 *hello_cargo* 的新目录。我们将项目命名为 *hello_cargo*，而 Cargo 会在同名的目录中创建它的文件。

进入 *hello_cargo* 目录并列出文件。你会看到 Cargo 为我们生成了两个文件和一个目录：一个 *Cargo.toml* 文件，以及一个 *src* 目录，其中包含一个 *main.rs* 文件。它还初始化了一个新的 Git 仓库，并附带一个 *.gitignore* 文件。

> **注意：** Git 是一个常见的版本控制系统。你可以使用 `--vcs` 标志更改 `cargo new`，使其使用不同的版本控制系统或不使用版本控制系统。运行 `cargo new --help` 查看可用选项。

在文本编辑器中打开 *Cargo.toml*。它应该类似于清单 1-2 中的代码。

`Cargo.toml`

```toml
[package]
name = "hello_cargo"
version = "0.1.0"
authors = ["Your Name <you@example.com>"]
edition = "2018"

[dependencies]
```

*清单 1-2：由 cargo new 生成的 Cargo.toml 内容*

这个文件采用 *TOML*（*Tom 的显而易见、极简语言*）格式，这是 Cargo 的配置格式。

第一行 `[package]` 是一个节标题，表示接下来的语句正在配置一个包。随着我们向这个文件添加更多信息，我们还会添加其他节。

接下来的四行设置了 Cargo 编译你的程序所需的配置信息：名称、版本、编写者以及要使用的 Rust edition。Cargo 会从你的环境中获取你的姓名和电子邮件信息，因此如果这些信息不正确，请现在修正信息，然后保存文件。我们将在附录 E 中讨论 edition 键。

最后一行 `[dependencies]` 是一个节的开始，你可以在其中列出项目的任何依赖项。在 Rust 中，代码包被称为 *crates*。这个项目不需要任何其他 crate，但第 2 章中的第一个项目会需要，所以那时我们会使用这个 dependencies 节。

现在打开 `src/main.rs` 看看：

![](img/bbd319a26287a2bfc6b979b7d4f184a4_40_0.png)

```rust
fn main() {
    println!("Hello, world!");
}
```

Cargo 已经为你生成了一个 Hello, world! 程序，就像我们在清单 1-1 中编写的那个一样！到目前为止，我们之前的项目与 Cargo 生成的项目之间的区别在于，Cargo 将代码放在了 `src` 目录中，并且我们在顶级目录中有一个 `Cargo.toml` 配置文件。

Cargo 期望你的源文件位于 `src` 目录中。顶级项目目录只用于 README 文件、许可证信息、配置文件，以及任何与你的代码无关的内容。使用 Cargo 可以帮助你组织项目。每样东西都有其位置，每样东西也都在其位置上。

如果你启动了一个不使用 Cargo 的项目，就像我们对 Hello, world! 项目所做的那样，你可以将其转换为使用 Cargo 的项目。将项目代码移动到 `src` 目录中，并创建一个合适的 `Cargo.toml` 文件。

## 构建和运行 Cargo 项目

现在让我们看看使用 Cargo 构建和运行 Hello, world! 程序时有什么不同！在你的 `hello_cargo` 目录中，通过输入以下命令来构建你的项目：

```console
$ cargo build
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
 Finished dev [unoptimized + debuginfo] target(s) in 2.85 secs
```

这个命令会在 `target/debug/hello_cargo`（或在 Windows 上的 `target\debug\hello_cargo.exe`）中创建一个可执行文件，而不是在当前目录中。你可以使用以下命令运行该可执行文件：

```console
$ ./target/debug/hello_cargo # or .\target\debug\hello_cargo.exe on Windows
Hello, world!
```

如果一切顺利，Hello, world! 应该会打印到终端。第一次运行 `cargo build` 还会导致 Cargo 在顶级目录中创建一个新文件：`Cargo.lock`。这个文件会跟踪你项目中依赖项的确切版本。这个项目没有依赖项，所以文件内容有点稀疏。你不需要手动更改这个文件；Cargo 会为你管理其内容。

我们刚刚使用 cargo build 构建了一个项目，并使用 `./target/debug/hello_cargo` 运行了它，但我们也可以使用 cargo run 用一条命令编译代码，然后运行生成的可执行文件：

```console
$ cargo run
 Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
 Running `target/debug/hello_cargo`
Hello, world!
```

注意，这次我们没有看到表明 Cargo 正在编译 *hello_cargo* 的输出。Cargo 判断出文件没有变化，所以它只是运行了二进制文件。如果你修改了源代码，Cargo 会在运行之前重新构建项目，并且你会看到以下输出：

```console
$ cargo run
   Compiling hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.33 secs
     Running `target/debug/hello_cargo`
Hello, world!
```

Cargo 还提供了一个名为 `cargo check` 的命令。这个命令会快速检查你的代码，确保它可以编译，但不会生成可执行文件：

```console
$ cargo check
    Checking hello_cargo v0.1.0 (file:///projects/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.32 secs
```

为什么你可能不想要可执行文件？通常，`cargo check` 比 `cargo build` 快得多，因为它跳过了生成可执行文件的步骤。如果你在编写代码时不断检查工作，使用 `cargo check` 会加快这个过程！因此，许多 Rust 开发者会在编写程序时定期运行 `cargo check`，以确保它能够编译。然后，当他们准备好使用可执行文件时，再运行 `cargo build`。

让我们回顾一下到目前为止我们学到的关于 Cargo 的内容：

- 我们可以使用 `cargo build` 或 `cargo check` 构建项目。
- 我们可以使用 `cargo run` 一步构建并运行项目。
- Cargo 不会将构建结果保存在与代码相同的目录中，而是将其存储在 *target/debug* 目录中。

使用 Cargo 的另一个优点是，无论你在哪种操作系统上工作，命令都是相同的。因此，从现在开始，我们将不再分别提供 Linux 和 macOS 与 Windows 的具体说明。

### 构建发布版本

当你的项目最终准备好发布时，你可以使用 `cargo build --release` 进行带优化的编译。这个命令会在 *target/release* 中创建可执行文件，而不是在 *target/debug* 中。优化会使你的 Rust 代码运行得更快，但开启优化会延长程序编译所需的时间。这就是为什么有两种不同的配置：一种用于开发，此时你希望快速且频繁地重新构建；另一种用于构建最终提供给用户的程序，该程序不会反复重新构建，并且会尽可能快地运行。如果你要对代码的运行时间进行基准测试，请务必运行 `cargo build --release`，并使用 *target/release* 中的可执行文件进行基准测试。
