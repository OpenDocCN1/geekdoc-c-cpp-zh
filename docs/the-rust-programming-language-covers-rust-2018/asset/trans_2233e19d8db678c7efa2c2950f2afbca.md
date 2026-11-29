
## tests 目录

我们在项目目录的顶层创建一个 `tests` 目录，与 `src` 并列。Cargo 知道要在此目录中查找集成测试文件。然后我们可以在此目录中创建任意多个测试文件，Cargo 会将每个文件作为单独的 crate 进行编译。

让我们创建一个集成测试。在 `src/lib.rs` 文件中保留清单 11-12 中的代码，创建一个 `tests` 目录，创建一个名为 `tests/integration_test.rs` 的新文件，并输入清单 11-13 中的代码。

```rust
use adder;

#[test]
fn it_adds_two() {
    assert_eq!(4, adder::add_two(2));
}
```

**清单 11-13：`adder` crate 中某个函数的集成测试**

我们在代码顶部添加了 `use adder`，这是单元测试中不需要的。原因是 `tests` 目录中的每个测试都是一个单独的 crate，因此我们需要将库引入每个测试 crate 的作用域。

我们不需要用 `#[cfg(test)]` 标注 `tests/integration_test.rs` 中的任何代码。Cargo 会特殊处理 `tests` 目录，并且只在我们运行 `cargo test` 时编译该目录中的文件。现在运行 cargo test：

```bash
$ cargo test
   Compiling adder v0.1.0 (file:///projects/adder)
    Finished dev [unoptimized + debuginfo] target(s) in 0.31 secs
     Running target/debug/deps/adder-abcdabcd

running 1 test
test tests::internal ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

     Running target/debug/deps/integration_test-ce99bcc2479f4607

running 1 test
test it_adds_two ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Doc-tests adder

running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

输出的三个部分包括单元测试、集成测试和文档测试。单元测试的第一部分与我们之前看到的一样：每个单元测试一行（其中一个名为 `internal`，是我们在清单 11-12 中添加的），然后是单元测试的汇总行。

集成测试部分以 `Running target/debug/deps/integration_test-ce99bc2479f4607` 这一行开始（你输出末尾的哈希会不同）。接下来，该集成测试中的每个测试函数各占一行，而在 Doc-tests adder 部分开始之前，还有一行该集成测试结果的汇总行。

与向单元测试部分添加更多单元测试函数会增加更多结果行类似，向集成测试文件添加更多测试函数会增加该集成测试文件部分的结果行。每个集成测试文件都有自己的部分，因此如果我们在 `tests` 目录中添加更多文件，就会有更多集成测试部分。

我们仍然可以通过将测试函数的名称作为参数传递给 `cargo test` 来运行特定的集成测试函数。要运行特定集成测试文件中的所有测试，请使用 `cargo test` 的 `--test` 参数，后跟文件名：

```bash
$ cargo test --test integration_test
   Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
    Running target/debug/integration_test-952a27e0126bb565

running 1 test
test it_adds_two ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

此命令仅运行 `tests/integration_test.rs` 文件中的测试。

### 集成测试中的子模块

随着添加更多集成测试，你可能希望在 `tests` 目录中创建多个文件来帮助组织它们；例如，你可以按测试功能对测试函数进行分组。如前所述，`tests` 目录中的每个文件都会作为其自己的独立 crate 进行编译。

将每个集成测试文件视为其自己的 crate 有助于创建更接近最终用户使用你的 crate 的方式的独立作用域。然而，这意味着 `tests` 目录中的文件不像 `src` 中的文件那样共享相同的行为，正如你在第 7 章中关于如何将代码分离到模块和文件中所学到的那样。

`tests` 目录中文件的不同行为在你有一组可在多个集成测试文件中使用的辅助函数，并尝试按照第 127 页“将模块分离到不同文件”中的步骤将它们提取到一个公共模块时最为明显。例如，如果我们创建 `tests/common.rs` 并在其中放置一个名为 `setup` 的函数，我们就可以向 `setup` 添加一些代码，这些代码我们希望从多个测试文件中的多个测试函数调用：

**tests/common.rs**

```rust
pub fn setup() {
    // setup code specific to your library's tests would go here
}
```

当我们再次运行测试时，即使该文件不包含任何测试函数，我们也没有从任何地方调用 setup 函数，我们仍会在测试输出中看到 `common.rs` 文件的新部分：

```bash
running 1 test
test tests::internal ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Running target/debug/deps/common-b880b7b6f1be2bd70

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Running target/debug/deps/integration_test-d993c68b431d39df

running 1 test
test it_adds_two ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out

Doc-tests adder

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

让 `common` 出现在测试结果中并显示 **运行 0 个测试** 并不是我们想要的。我们只是想与其他集成测试文件共享一些代码。

为了避免 `common` 出现在测试输出中，我们将不创建 `tests/common.rs`，而是创建 `tests/common/mod.rs`。这是 Rust 也能理解的另一种命名约定。以这种方式命名文件会告诉 Rust 不要将 `common` 模块视为集成测试文件。当我们把 setup 函数代码移动到 `tests/common/mod.rs` 并删除 `tests/common.rs` 文件后，测试输出中的该部分将不再出现。`tests` 目录子目录中的文件不会被编译为单独的 crate，也不会在测试输出中有对应的部分。

创建 `tests/common/mod.rs` 后，我们可以将其作为模块在任何集成测试文件中使用。下面是从 `tests/integration_test.rs` 中的 `it_adds_two` 测试调用 setup 函数的示例：

```rust
use adder;
mod common;

#[test]
fn it_adds_two() {
    common::setup();
    assert_eq!(4, adder::add_two(2));
}
```

请注意，`mod common;` 声明与我们在第 128 页清单 7-21 中演示的模块声明相同。然后在测试函数中，我们可以调用 `common::setup()` 函数。

## 二进制 crate 的集成测试

如果我们的项目是一个仅包含 `src/main.rs` 文件而没有 `src/lib.rs` 文件的二进制 crate，我们就无法在 `tests` 目录中创建集成测试，也无法通过 `use` 语句将 `src/main.rs` 文件中定义的函数引入作用域。只有库 crate 会暴露其他 crate 可以使用的函数；二进制 crate 旨在独立运行。

这是提供二进制的 Rust 项目通常有一个简单的 `src/main.rs` 文件来调用位于 `src/lib.rs` 文件中的逻辑的原因之一。使用这种结构，集成测试可以通过 `use` 测试库 crate，以验证重要功能。如果重要功能正常工作，那么 `src/main.rs` 文件中的少量代码也会正常工作，而这少量代码不需要测试。

## 总结

Rust 的测试功能提供了一种指定代码应如何工作的方式，以确保即使在你进行更改时，代码仍能按预期工作。单元测试分别测试库的不同部分，并且可以测试私有实现细节。集成测试检查库的许多部分是否正确协同工作，并且它们使用库的公开 API 以与外部代码使用它的相同方式来测试代码。尽管 Rust 的类型系统和所有权规则有助于防止某些类型的错误，但测试对于减少与代码预期行为相关的逻辑错误仍然很重要。

让我们结合本章和前面章节中学到的知识来完成一个项目！
