
## 错误传播的捷径：`?` 运算符

清单 9-7 展示了一个 `read_username_from_file` 的实现，其功能与清单 9-6 中的实现相同，但这个实现使用了 `?` 运算符。

```rust
use std::io;
use std::io::Read;
use std::fs::File;

fn read_username_from_file() -> Result<String, io::Error> {
    let mut f = File::open("hello.txt")?;
    let mut s = String::new();
    f.read_to_string(&mut s)?;
    Ok(s)
}
```

清单 9-7 一个使用 `?` 运算符将错误返回给调用代码的函数

放在 `Result` 值后面的 `?` 被定义为几乎以与清单 9-6 中我们定义的用于处理 `Result` 值的 `match` 表达式相同的方式工作。如果 `Result` 的值是 `Ok`，那么 `Ok` 内部的值将从此表达式返回，程序将继续执行。如果值是 `Err`，那么 `Err` 将从整个函数返回，就像我们使用了 `return` 关键字一样，从而将错误值传播给调用代码。

清单 9-6 中的 `match` 表达式与 `?` 运算符所做的事情有一个区别：对其调用 `?` 运算符的错误值会经过 `from` 函数，该函数定义在标准库的 `From` trait 中，用于将错误从一种类型转换为另一种类型。当 `?` 运算符调用 `from` 函数时，接收到的错误类型会被转换为当前函数返回类型中定义的错误类型。当函数返回一种错误类型来表示函数可能失败的所有方式时，这很有用，即使某些部分可能出于许多不同原因而失败。只要每种错误类型都实现了 `from` 函数来定义如何将其自身转换为返回的错误类型，`?` 运算符就会自动处理转换。

在清单 9-7 的上下文中，`File::open` 调用末尾的 `?` 会将 `Ok` 内部的值返回给变量 `f`。如果发生错误，`?` 运算符将提前从整个函数返回，并将任何 `Err` 值交给调用代码。同样的情况也适用于 `read_to_string` 调用末尾的 `?`。

`?` 运算符消除了大量样板代码，使这个函数的实现更简单。我们甚至可以通过在 `?` 之后立即链式调用方法来进一步缩短这段代码，如清单 9-8 所示。

```rust
use std::io;
use std::io::Read;
use std::fs::File;

fn read_username_from_file() -> Result<String, io::Error> {
    let mut s = String::new();

    File::open("hello.txt").read_to_string(&mut s)?;

    Ok(s)
}
```

*清单 9-8。在 ? 运算符后链式调用方法*

我们已经将 `s` 中新建 `String` 的操作移到了函数开头；这部分没有改变。我们不再创建变量 `f`，而是将 `read_to_string` 的调用直接链接到 `File::open("hello.txt")?` 的结果上；我们仍然在 `read_to_string` 调用末尾保留一个 `?`，并且当 `File::open` 和 `read_to_string` 都成功而不是返回错误时，我们仍然返回一个包含 `s` 中用户名的 `Ok` 值。其功能再次与清单 9-6 和清单 9-7 中的相同；这只是编写它的另一种不同且更顺手的方式。

说到编写这个函数的不同方式，清单 9-9 展示了一种可以让它更短的方法：

src/main.rs

```rust
use std::io;
use std::fs;

fn read_username_from_file() -> Result<String, io::Error> {
    fs::read_to_string("hello.txt")
}
```

*清单 9-9。使用 fs::read_to_string 而不是先打开再读取文件*

将文件读取到字符串中是一种常见操作，因此 Rust 提供了方便的 `fs::read_to_string` 函数，它会打开文件、创建一个新的 `String`、读取文件内容、将内容放入该 `String` 并返回它。当然，使用 `fs::read_to_string` 没有给我们机会解释所有错误处理，所以我们先用了更长的方式。

### `?` 运算符只能用于返回 `Result` 的函数

`?` 运算符只能用于返回类型为 `Result` 的函数，因为它被定义为以与清单 9-6 中我们定义的 `match` 表达式相同的方式工作。`match` 中要求返回类型为 `Result` 的部分是 `return Err(e)`，因此函数的返回类型必须是 `Result`，才能与此返回兼容。

让我们看看如果在 `main` 函数中使用 `?` 运算符会发生什么，你应该记得 `main` 的返回类型是 `()`：

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt")?;
}
```

当我们编译这段代码时，会得到以下错误信息：

```text
error[E0277]: the `?` operator can only be used in a function that returns `Result` or `Option` (or another type that implements `std::ops::Try`)
  --> src/main.rs:4:13
   |
 4 |     let f = File::open("hello.txt")?;
   |             ^^^^^^^^^^^^^^^^^^^^^^^^ cannot use the `?` operator in a function that returns `()`
   |
   = help: the trait `std::ops::Try` is not implemented for `()`
   = note: required by `std::ops::Try::from_error`
```

这个错误指出，我们只允许在返回 `Result<T, E>` 的函数中使用 `?` 运算符。当你在一个不返回 `Result<T, E>` 的函数中编写代码，并且想在调用其他返回 `Result<T, E>` 的函数时使用 `?` 时，你有两个选择来解决这个问题。一种技术是在没有限制阻止的情况下，将函数的返回类型改为 `Result<T, E>`。另一种技术是使用 `match` 或 `Result<T, E>` 的某个方法，以任何合适的方式处理 `Result<T, E>`。

`main` 函数是特殊的，其返回类型必须是什么有限制。`main` 的一个有效返回类型是 `()`，并且方便的是，另一个有效返回类型是 `Result<T, E>`，如下所示：

```rust
use std::error::Error;
use std::fs::File;

fn main() -> Result<(), Box<dyn Error>> {
    let f = File::open("hello.txt")?;

    Ok(())
}
```

`Box<dyn Error>` 类型被称为 trait 对象，我们将在第 375 页的“使用允许不同类型值的 trait 对象”中讨论它。现在，你可以将 `Box<dyn Error>` 理解为“任何类型的错误”。在具有此返回类型的 `main` 函数中使用 `?` 是允许的。

既然我们已经讨论了调用 `panic!` 或返回 `Result` 的细节，让我们回到如何决定在哪些情况下适合使用哪一个的话题。

## 要 panic! 还是不要 panic！

那么，你如何决定何时应该调用 `panic!`，何时应该返回 `Result`？当代码 panic 时，没有办法恢复。你可以对任何错误情况调用 `panic!`，无论是否有恢复的可能，但这样你就是代表调用你代码的代码做出决定，认为某种情况不可恢复。当你选择返回 `Result` 值时，你是在给调用代码提供选项，而不是替它做决定。调用代码可以选择以适合其情况的方式尝试恢复，或者它可以决定在这种情况下 `Err` 值是不可恢复的，因此它可以调用 `panic!`，将你可恢复的错误变成不可恢复的错误。因此，当你定义一个可能失败的函数时，返回 `Result` 是一个好的默认选择。

在少数情况下，编写会 panic 的代码而不是返回 `Result` 更合适。让我们探讨为什么在示例、原型代码和测试中 panic 是合适的。然后我们将讨论编译器无法判断失败不可能发生，但作为人类你可以判断的情况。本章将以一些关于如何决定是否在库代码中 panic 的一般性指南作为结尾。

### 示例、原型代码和测试

当你编写示例来说明某个概念时，在示例中也包含健壮的错误处理代码可能会使示例不够清晰。在示例中，人们理解对 `unwrap` 这类可能 panic 的方法的调用只是占位符，表示你希望应用程序处理错误的方式，而这种方式可能因代码其余部分所做的事情而有所不同。

类似地，在原型设计阶段，在你准备好决定如何处理错误之前，`unwrap` 和 `expect` 方法非常方便。它们会在你的代码中留下清晰的标记，供你准备好让程序更健壮时使用。

如果测试中某个方法调用失败，你会希望整个测试失败，即使该方法不是被测功能。因为 `panic!` 是测试被标记为失败的方式，所以调用 `unwrap` 或 `expect` 正是应该发生的事情。

### 你比编译器拥有更多信息的情况

当你有一些其他逻辑确保 `Result` 将具有 `Ok` 值，但该逻辑不是编译器能理解的东西时，调用 `unwrap` 也是合适的。你仍然会有一个需要处理的 `Result` 值：无论你调用什么操作，它总体上仍然有可能失败，尽管在你的特定情况下这在逻辑上是不可能的。如果你可以通过手动检查代码来确保你永远不会遇到 `Err` 变体，那么调用 `unwrap` 是完全可接受的。下面是一个例子：

```rust
use std::net::IpAddr;

let home: IpAddr = "127.0.0.1".parse().unwrap();
```

我们通过解析一个硬编码字符串来创建 `IpAddr` 实例。我们可以看到 `127.0.0.1` 是一个有效的 IP 地址，因此在这里使用 `unwrap` 是可以接受的。然而，拥有一个硬编码的有效字符串并不会改变 `parse` 方法的返回类型：我们仍然会得到一个 `Result` 值，并且编译器仍然会让我们处理这个 `Result`，就好像 `Err` 变体是一种可能性一样，因为编译器不够聪明，无法看出这个字符串始终是一个有效的 IP 地址。
