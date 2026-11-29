

```
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn it_works() {
        assert_eq!(3, add_one(2));
    }
}
```

现在在顶层 add 目录中运行 cargo test：

```
$ cargo test
    Compiling add-one v0.1.0 (file:///projects/add/add-one)
    Compiling adder v0.1.0 (file:///projects/add/adder)
    Finished dev [unoptimized + debuginfo] target(s) in 0.27 secs
     Running target/debug/deps/add_one-f02515919f77f841

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

     Running target/debug/deps/adder-f88a9fd2cc175a5e

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Doc-tests add-one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

输出的第一部分显示，`add-one` crate 中的 `it_works` 测试已通过。下一部分显示在 `adder` crate 中未找到任何测试，最后一部分显示在 `add-one` crate 中未找到任何文档测试。在结构如本工作区中运行 `cargo test` 将运行工作区中所有 crate 的测试。

我们也可以使用 `-p` 标志并指定要测试的 crate 名称，从顶层目录运行工作区中某个特定 crate 的测试：

```
$ cargo test -p add-one
    Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
     Running target/debug/deps/add_one-b3235fea9156f7f4

running 1 test
test tests::it_works ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Doc-tests add-one

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

此输出显示 cargo test 仅运行了 add-one crate 的测试，未运行 adder crate 的测试。

如果将工作区中的 crate 发布到 https://crates.io/，工作区中的每个 crate 都需要单独发布。`cargo publish` 命令没有 `--all` 标志或 `-p` 标志，因此必须切换到每个 crate 的目录，并在工作区中的每个 crate 上运行 `cargo publish` 来发布这些 crate。

作为额外练习，请以类似 `add-one` crate 的方式，向此工作区添加一个 `add-two` crate！

随着项目的增长，考虑使用工作区：理解较小的独立组件比理解一大块代码更容易。此外，如果这些 crate 经常同时更改，将它们保留在工作区中可以使它们之间的协调更加容易。

## 使用 `cargo install` 从 Crates.io 安装二进制文件

`cargo install` 命令允许你在本地安装和使用二进制 crate。这并非旨在替换系统软件包；其目的是为 Rust 开发者提供一种便捷方式，以安装其他人在 https://crates.io/ 上共享的工具。请注意，你只能安装带有二进制目标的包。*二进制目标*是如果 crate 具有 `src/main.rs` 文件或另一个指定为二进制的文件时创建的可运行程序，这与库目标不同，库目标本身不可运行，但适合包含在其他程序中。通常，crate 在 *README* 文件中会有关于该 crate 是库、二进制目标还是两者兼有的信息。

使用 `cargo install` 安装的所有二进制文件都存储在安装根目录的 *bin* 文件夹中。如果你使用 *rustup* 安装了 Rust 且没有任何自定义配置，此目录将是 `$HOME/.cargo/bin`。请确保该目录在你的 `$PATH` 中，以便运行使用 `cargo install` 安装的程序。

例如，在第 12 章中我们提到，有一个名为 `ripgrep` 的 Rust 实现的 `grep` 工具用于搜索文件。如果我们想安装 `ripgrep`，可以运行以下命令：

```
$ cargo install ripgrep
Updating registry `https://github.com/rust-lang/crates.io-index`
Downloading ripgrep v0.3.2
  -snip-
   Compiling ripgrep v0.3.2
    Finished release [optimized + debuginfo] target(s) in 97.91 secs
     Installing ~/.cargo/bin/rg
```

输出的最后一行显示已安装二进制文件的位置和名称，在 ripgrep 的情况下为 `rg`。只要安装目录在你的 `$PATH` 中（如前所述），你就可以运行 `rg --help` 并开始使用一个更快、更 Rust 风格的文件搜索工具了！

## 使用自定义命令扩展 Cargo

Cargo 的设计允许你通过新子命令扩展它，而无需修改 Cargo。如果 `$PATH` 中的二进制文件名为 `cargo-something`，你可以通过运行 `cargo something` 将其作为 Cargo 子命令来运行。运行 `cargo --list` 时也会列出此类自定义命令。能够使用 `cargo install` 安装扩展，然后像内置 Cargo 工具一样运行它们，是 Cargo 设计的一项超级便捷的优势！

## 总结

使用 Cargo 和 *https://crates.io/* 共享代码，是 Rust 生态系统对许多不同任务有用的一部分。Rust 的标准库虽小且稳定，但 crate 易于共享、使用和改进，其时间表与语言本身不同。不要害羞，在 *https://crates.io/* 上共享对你有用的代码；它很可能也会对其他人有用！

## 15

## 智能指针

![](img/bbd319a26287a2bfc6b979b7d4f184a4_342_0.png)

*指针*是一个通用概念，指包含内存地址的变量。该地址引用或“指向”其他一些数据。Rust 中最常见的指针类型是引用，你在第 4 章中学习过。引用由 & 符号表示，并借用它们指向的值。除了引用数据外，它们没有任何特殊功能。此外，它们没有任何开销，是我们最常使用的指针类型。

另一方面，*智能指针*是不仅表现得像指针，还具有额外元数据和功能的数据结构。智能指针的概念并非 Rust 所独有：智能指针起源于 C++，也存在于其他语言中。在 Rust 中，标准库中定义的不同智能指针提供了超出引用所提供的功能。本章将探讨的一个示例是 *引用计数* 智能指针类型。该指针通过跟踪所有者数量，使你能够拥有数据的多个所有者，并在没有所有者剩余时清理数据。

在 Rust 中（使用所有权和借用概念），引用与智能指针之间的另一个区别在于：引用是仅借用数据的指针；相比之下，在许多情况下，智能指针 *拥有* 它们指向的数据。

我们在本书中已经遇到过一些智能指针，例如第 8 章中的 `String` 和 `Vec<T>`，尽管当时我们没有称它们为智能指针。这两种类型都算作智能指针，因为它们拥有一些内存并允许你操作它。它们还具有元数据（例如容量）和额外功能或保证（例如 `String` 确保其数据始终是有效的 UTF-8）。

智能指针通常使用结构体实现。区分智能指针与普通结构体的特征在于，智能指针实现了 `Deref` 和 `Drop` 特性。`Deref` 特性允许智能指针结构体的实例表现得像引用一样，因此你可以编写同时适用于引用和智能指针的代码。`Drop` 特性允许你自定义智能指针实例超出作用域时运行的代码。本章将讨论这两个特性，并演示它们对智能指针的重要性。

鉴于智能指针模式是 Rust 中经常使用的通用设计模式，本章不会涵盖每个现有的智能指针。许多库都有自己的智能指针，你甚至可以编写自己的。我们将介绍标准库中最常见的智能指针：

- `Box<T>` 用于在堆上分配值
- `Rc<T>`，一种引用计数类型，支持多重所有权
- `Ref<T>` 和 `RefMut<T>`，通过 `RefCell<T>` 访问，这是一种在运行时而非编译时强制执行借用规则的类型

此外，我们将介绍 *内部可变性* 模式，其中不可变类型公开用于变更内部值的 API。我们还将讨论 *引用循环*：它们如何导致内存泄漏以及如何防止。

让我们深入了解！

### 使用 `Box<T>` 指向堆上的数据

最简单的智能指针是 *盒子*，其类型写作 `Box<T>`。盒子允许你将数据存储在堆上而不是栈上。保留在栈上的是指向堆数据的指针。请参阅第 4 章以回顾栈和堆之间的区别。

