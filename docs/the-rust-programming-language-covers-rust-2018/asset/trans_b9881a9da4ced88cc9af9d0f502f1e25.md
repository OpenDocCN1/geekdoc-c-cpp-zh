

name。你甚至可以进行一些类似常规宏工作方式的重复。查看 quote crate 的文档，网址为 https://docs.rs/quote，以获取详细介绍。

我们希望我们的过程宏为用户标注的类型生成我们的 `HelloMacro` trait 的实现，我们可以通过使用 `#name` 来获取该类型。该 trait 实现有一个函数 `hello_macro`，其主体包含我们想要提供的功能：打印 `Hello, Macro! My name is`，然后是标注类型的名称。

此处使用的 `stringify!` 宏是 Rust 内置的。它接受一个 Rust 表达式，例如 `1 + 2`，并在编译时将表达式转换为字符串字面量，例如 `"1 + 2"`。这与 `format!` 或 `println!` 宏不同，后者会对表达式求值，然后将结果转换为 `String`。`#name` 输入可能是一个要原样打印的表达式，因此我们使用 `stringify!`。使用 `stringify!` 还可以通过在编译时将 `#name` 转换为字符串字面量来节省一次分配。

此时，cargo build 应该可以在 `hello_macro` 和 `hello_macro_derive` 中都成功完成。让我们将这些 crate 与清单 19-30 中的代码连接起来，看看过程宏的实际效果！在你的 `projects` 目录中使用 `cargo new panicles` 创建一个新的二进制项目。我们需要在 panicles crate 的 `Cargo.toml` 中将 `hello_macro` 和 `hello_macro_derive` 添加为依赖项。如果你将 `hello_macro` 和 `hello_macro_derive` 的版本发布到 https://crates.io/，它们将是常规依赖项；否则，你可以按如下方式将它们指定为路径依赖项：

```
[dependencies]
hello_macro = { path = "../hello_macro" }
hello_macro_derive = { path = "../hello_macro/hello_macro_derive" }
```

将清单 19-30 中的代码放入 `src/main.rs`，并运行 `cargo run`：它应该打印 `Hello, Macro! My name is Panicles!` 过程宏中的 `HelloMacro` trait 实现已被包含，而无需 panicles crate 自行实现；`#[derive(HelloMacro)]` 添加了该 trait 实现。

接下来，让我们探讨其他类型的过程宏与自定义派生宏有何不同。

## 属性类宏

属性类宏与自定义派生宏类似，但它们不是为 `derive` 属性生成代码，而是允许你创建新属性。它们也更灵活：`derive` 仅适用于结构体和枚举；属性也可以应用于其他项目，例如函数。以下是使用属性类宏的示例：假设你有一个名为 `route` 的属性，在使用 Web 应用程序框架时用于标注函数：

```rust
#[route(GET, "/")]
fn index() {
```

这个 `#[route]` 属性将由框架定义为过程宏。宏定义函数的签名如下所示：

```rust
#[proc_macro_attribute]
pub fn route(attr: TokenStream, item: TokenStream) -> TokenStream {
```

这里，我们有两个 `TokenStream` 类型的参数。第一个用于属性的内容：即 `GET` 和 `"/"` 部分。第二个是属性所附加项目的主体：在此例中，即 `fn index() { }` 以及函数其余部分的主体。

除此之外，属性类宏的工作方式与自定义派生宏相同：你创建一个 `proc-macro` crate 类型的 crate，并实现一个生成所需代码的函数！

## 函数类宏

函数类宏定义看起来像函数调用的宏。与 `macro_rules!` 宏类似，它们比函数更灵活；例如，它们可以接受未知数量的参数。但是，`macro_rules!` 宏只能使用我们在“使用 `macro_rules!` 进行通用元编程的声明式宏”中讨论的类 match 语法定义，该内容在第 446 页。函数类宏接受一个 `TokenStream` 参数，其定义使用 Rust 代码操作该 `TokenStream`，方式与其他两种过程宏相同。函数类宏的一个示例是 `sql!` 宏，其调用方式可能如下：

```rust
let sql = sql!(SELECT * FROM posts WHERE id=1);
```

该宏将解析其中的 SQL 语句并检查其语法是否正确，这比 `macro_rules!` 宏能做的要复杂得多。`sql!` 宏的定义如下：

```rust
#[proc_macro]
pub fn sql(input: TokenStream) -> TokenStream {
```

此定义与自定义派生宏的签名类似：我们接收括号内的标记，并返回我们想要生成的代码。

## 总结

好了！现在你的工具箱里有一些 Rust 特性，虽然你不会经常使用，但会知道在非常特定的情况下它们是可用的。我们介绍了几个复杂主题，以便当你在错误消息建议或他人代码中遇到它们时，能够识别这些概念和语法。请将本章作为参考，指导你找到解决方案。

接下来，我们将把本书中讨论的所有内容付诸实践，再做一个项目！

## 20

## 最终项目：构建多线程 Web 服务器

![](img/bbd319a26287a2bfc6b979b7d4f184a4_488_0.png)

这是一段漫长的旅程，但我们已到达本书的末尾。在本章中，我们将一起构建另一个项目，以演示我们在最后几章中介绍的一些概念，同时回顾一些早期的课程。

对于我们的最终项目，我们将构建一个 Web 服务器，它会说“Hello！”，并在 Web 浏览器中如图 20-1 所示。

![](img/bbd319a26287a2bfc6b979b7d4f184a4_488_1.png)

*图 20-1：我们的最终共享项目*

构建 Web 服务器的计划如下：

- 1. 了解一些 TCP 和 HTTP 的知识。
- 2. 在套接字上监听 TCP 连接。
- 3. 解析少量 HTTP 请求。
- 4. 创建适当的 HTTP 响应。
- 5. 使用线程池提高服务器的吞吐量。

但在开始之前，我们应该提及一个细节：我们将使用的方法不是使用 Rust 构建 Web 服务器的最佳方式。https://crates.io/ 上有许多可用于生产的 crate，它们提供的 Web 服务器和线程池实现比我们构建的更完整。

然而，本章的目的是帮助你学习，而不是走捷径。因为 Rust 是一种系统编程语言，我们可以选择想要使用的抽象级别，并可以进入比其他语言可能或实际更低的层级。我们将手动编写基本的 HTTP 服务器和线程池，以便你了解未来可能使用的 crate 背后的通用思想和技术。

## 构建单线程 Web 服务器

我们将先让单线程 Web 服务器运行起来。在开始之前，让我们快速概览一下构建 Web 服务器所涉及的协议。这些协议的细节超出了本书的范围，但简要概述将为你提供所需的信息。

Web 服务器涉及的两个主要协议是超文本传输协议（HTTP）和传输控制协议（TCP）。这两个协议都是请求-响应协议，这意味着客户端发起请求，服务器监听请求并向客户端提供响应。这些请求和响应的内容由协议定义。

TCP 是较低级别的协议，描述了信息如何从一个服务器传输到另一个服务器的细节，但不指定该信息是什么。HTTP 在 TCP 之上构建，通过定义请求和响应的内容。从技术上讲，可以将 HTTP 与其他协议一起使用，但在绝大多数情况下，HTTP 通过 TCP 发送其数据。我们将使用 TCP 和 HTTP 请求及响应的原始字节。

## 监听 TCP 连接

我们的 Web 服务器需要监听 TCP 连接，因此这是我们要处理的第一部分。标准库提供了一个 `std::net` 模块，允许我们执行此操作。让我们按常规方式创建一个新项目：

```
$ cargo new hello
Created binary (application) `hello` project
$ cd hello
```

