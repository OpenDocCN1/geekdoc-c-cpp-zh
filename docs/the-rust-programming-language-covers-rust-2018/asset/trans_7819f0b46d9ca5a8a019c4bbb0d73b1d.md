
## 使用 String 存储 UTF-8 编码的文本

我们在第 4 章中讨论过字符串，但现在我们会更深入地研究它们。Rust aceans 新手常常在字符串上卡住，原因有三个方面的组合：Rust 倾向于暴露可能的错误、字符串是比许多程序员所认为的更复杂的数据结构，以及 UTF-8。当你从其他编程语言转过来时，这些因素以某种方式组合在一起，可能会显得困难。

在集合的上下文中讨论字符串很有用，因为字符串被实现为字节集合，外加一些方法，当这些字节被解释为文本时提供有用的功能。在本节中，我们将讨论每种集合类型都有的对 `String` 的操作，例如创建、更新和读取。我们还将讨论 `String` 与其他集合的不同之处，即由于人和计算机解释 `String` 数据的方式不同，对 `String` 进行索引会变得复杂。

### 什么是字符串？

我们首先定义我们所说的*字符串*这个术语。Rust 核心语言中只有一种字符串类型，即字符串切片 `str`，它通常以借用形式 `&str` 出现。在第 4 章中，我们讨论过*字符串切片*，它们是对存储在别处的某些 UTF-8 编码字符串数据的引用。例如，字符串字面量存储在程序的二进制文件中，因此是字符串切片。

`String` 类型由 Rust 标准库提供，而不是编码在核心语言中，它是一种可增长、可变、拥有所有权、UTF-8 编码的字符串类型。当 Rust aceans 在 Rust 中谈到“字符串”时，他们通常指的是 `String` 和字符串切片 `&str` 类型，而不仅仅是其中一种类型。尽管本节主要讨论 `String`，但这两种类型在 Rust 标准库中都大量使用，并且 `String` 和字符串切片都是 UTF-8 编码的。

Rust 标准库还包含许多其他字符串类型，例如 `OsString`、`OsStr`、`CString` 和 `CStr`。库 crate 可以提供更多存储字符串数据的选项。注意这些名称都以 `String` 或 `Str` 结尾吗？它们指的是拥有所有权和借用的变体，就像你之前见过的 `String` 和 `str` 类型一样。例如，这些字符串类型可以以不同的编码存储文本，或以不同的方式在内存中表示。我们不会在本章中讨论这些其他字符串类型；有关如何使用它们以及何时适合使用每种类型的更多信息，请参阅它们的 API 文档。

### 创建新字符串

许多可用于 `Vec<T>` 的相同操作也可用于 `String`，首先是从清单 8-11 中所示的 `new` 函数开始，用于创建字符串。

```rust
let mut s = String::new();
```

清单 8-11：*创建一个全新的空 String*

这一行创建了一个名为 `s` 的全新空字符串，然后我们可以向其中加载数据。通常，我们会有一些初始数据，希望以它们作为字符串的开头。为此，我们使用 `to_string` 方法，它可用于任何实现了 `Display` trait 的类型，字符串字面量也是如此。清单 8-12 展示了两个示例。

```rust
let data = "initial contents";
let s = data.to_string();
// The method also works on a literal directly:
let s = "initial contents".to_string();
```

这段代码创建了一个包含初始内容的字符串。

我们还可以使用 `String::from` 函数从字符串字面量创建 String。清单 8-13 中的代码等效于清单 8-12 中使用 `to_string` 的代码。

```rust
let s = String::from("initial contents");
```

由于字符串用于如此多的场景，我们可以使用许多不同的泛型 API 来处理字符串，这为我们提供了大量选项。其中一些可能看起来是多余的，但它们都有各自的用途！在这种情况下，`String::from` 和 `to_string` 做的是同一件事，因此你选择哪一个取决于风格。

请记住，字符串是 UTF-8 编码的，因此我们可以在其中包含任何正确编码的数据，如清单 8-14 所示。

```rust
let hello = String::from("مكتبة مَلاسِل");
let hello = String::from("Dobrý den");
let hello = String::from("Hello");
let hello = String::from("你好");
let hello = String::from("नमस्ते");
let hello = String::from("こんばんは");
let hello = String::from("안녕하세요");
let hello = String::from("你好");
let hello = String::from("Olá");
let hello = String::from("Здравствуйте");
let hello = String::from("Hola");
```

所有这些都是有效的 `String` 值。

### 更新字符串

String 可以增长大小，其内容也可以改变，就像 `Vec<T>` 的内容一样，如果你向其中推送更多数据。此外，你可以方便地使用 `+` 运算符或 `format!` 宏来连接 `String` 值。

### 使用 push_str 和 push 向 String 追加内容

我们可以使用 push_str 方法追加字符串切片来增长 String，如清单 8-15 所示。

```rust
let mut s = String::from("foo");
s.push_str("bar");
```

*清单 8-15：使用 push_str 方法将字符串切片追加到 String*

在这两行之后，s 将包含 foobar。push_str 方法接受字符串切片，因为我们不一定想要获取参数的所有权。例如，清单 8-16 中的代码表明，如果我们在将其内容追加到 s1 后无法使用 s2，那将是不幸的。

```rust
let mut s1 = String::from("foo");
let s2 = "bar";
s1.push_str(s2);
println!("s2 is {}", s2);
```

*清单 8-16：在将其内容追加到 String 后使用字符串切片*

如果 push_str 方法获取了 s2 的所有权，我们就无法在最后一行打印它的值。然而，这段代码按我们预期的方式工作！

push 方法接受单个字符作为参数，并将其添加到 String 中。清单 8-17 展示了使用 push 方法将字母 l 添加到 String 的代码。

```rust
let mut s = String::from("lo");
s.push('l');
```

*清单 8-17：使用 push 向 String 值添加一个字符*

这段代码的结果是，s 将包含 lol。

### 使用 + 运算符或 format! 宏进行连接

通常，你会想要组合两个现有的字符串。一种方法是使用 + 运算符，如清单 8-18 所示。

```rust
let s1 = String::from("Hello, ");
let s2 = String::from("world!");
let s3 = s1 + &s2; // note s1 has been moved here and can no longer be used
```

*清单 8-18：使用 + 运算符将两个 String 值组合成一个新的 String 值*

这段代码的结果是，字符串 s3 将包含 Hello, world!。s1 在相加后不再有效的原因，以及我们使用 s2 的引用的原因，与我们在使用 + 运算符时调用的方法的签名有关。+ 运算符使用 add 方法，其签名如下所示：

```rust
fn add(self, s: &str) -> String {
```

这不是标准库中的确切签名：在标准库中，`add` 是使用泛型定义的。这里，我们查看的是将具体类型替换泛型后的 `add` 签名，这正是我们用 `String` 值调用此方法时发生的情况。我们将在第 10 章中讨论泛型。这个签名给了我们理解 `+` 运算符棘手之处的线索。

首先，`s2` 有一个 `&`，这意味着由于 `add` 函数中的 `s` 参数，我们正在将第二个字符串的*引用*添加到第一个字符串：我们只能将 `&str` 添加到 `String`；我们不能将两个 `String` 值相加。但等等——`&s2` 的类型是 `&String`，而不是 `add` 的第二个参数中指定的 `&str`。那么为什么清单 8-18 能编译通过？

我们能够在对 `add` 的调用中使用 `&s2` 的原因是，编译器可以将 `&String` 参数*强制转换*为 `&str`。当我们调用 `add` 方法时，Rust 使用*解引用强制转换*，这里它将 `&s2` 转换为 `&s2[..]`。我们将在第 15 章中更深入地讨论解引用强制转换。因为 `add` 不会获取 `s` 参数的所有权，所以在此操作之后 `s2` 仍将是有效的 `String`。

其次，我们可以从签名中看到 `add` 获取了 `self` 的所有权，因为 `self` *没有* `&`。这意味着清单 8-18 中的 `s1` 将被移动到 `add` 调用中，之后不再有效。因此，尽管 `let s3 = s1 + &s2;` 看起来会复制两个字符串并创建一个新字符串，但这条语句实际上获取了 `s1` 的所有权，追加了 `s2` 内容的副本，然后返回结果的所有权。换句话说，它看起来像是在做很多复制，但实际上并没有；其实现比复制更高效。

如果我们需要连接多个字符串，`+` 运算符的行为会变得笨拙：

```rust
let s1 = String::from("tic");
let s2 = String::from("tac");
let s3 = String::from("toe");

let s = s1 + "-" + &s2 + "-" + &s3;
```

此时，`s` 将为 `tic-tac-toe`。由于有这么多 `+` 和 `"` 字符，很难看清发生了什么。对于更复杂的字符串组合，我们可以使用 `format!` 宏：

```rust
let s1 = String::from("tic");
let s2 = String::from("tac");
let s3 = String::from("toe");

let s = format!("{}-{}-{}", s1, s2, s3);
```

这段代码也将 `s` 设置为 `tic-tac-toe`。`format!` 宏的工作方式与 `println!` 相同，但它不是将输出打印到屏幕上，而是返回一个包含内容的 `String`。使用 `format!` 的代码版本更易读，并且不会获取其任何参数的所有权。
