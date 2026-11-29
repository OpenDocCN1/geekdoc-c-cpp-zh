

让我们更仔细地看看这里的函数调用：

```rust
let s1 = String::from("hello");

let len = calculate_length(&s1);
```

`s1` 的 `&s1` 语法让我们创建一个*指向* s1 的值的引用，但并不拥有它。因为它不拥有这个值，所以当引用离开作用域时，它所指向的值不会被释放。

同样，函数的签名使用 `&` 来表示参数 s 的类型是一个引用。让我们添加一些解释性的注释：

```rust
fn calculate_length(s: &String) -> usize { // s is a reference to a String
    s.len()
} // Here, s goes out of scope. But because it does not have ownership of
  // what it refers to, nothing happens.
```

变量 s 有效的作用域与任何函数参数的作用域相同，但当它离开作用域时，我们不会释放引用所指向的内容，因为我们并不拥有它。当函数以引用作为参数而不是实际的值时，我们不需要返回值来归还所有权，因为我们从未拥有过所有权。

我们把以引用作为函数参数称为*借用*。就像在现实生活中一样，如果某人拥有某样东西，你可以从他们那里借用它。当你用完后，你必须把它还回去。

那么，如果我们试图修改我们借用的东西会发生什么？试试清单 4-6 中的代码。剧透警告：它行不通！

src/main.rs

```rust
fn main() {
    let s = String::from("hello");

    change(&s);
}

fn change(some_string: &String) {
    some_string.push_str(", world");
}
```

*清单 4-6：尝试修改一个借用的值*

下面是错误信息：

```text
error[E0596]: cannot borrow immutable borrowed content `*some_string` as
mutable
 --> error.rs:8:5
  |
7 | fn change(some_string: &String) {
  |                           ------- use `&mut String` here to make mutable
8 |     some_string.push_str(", world");
  |     ^^^^^^^^^^^ cannot borrow as mutable
```

正如变量默认是不可变的，引用也是如此。我们不允许修改我们拥有引用的东西。

## 可变引用

我们可以通过一个小小的调整来修复清单 4-6 代码中的错误：

```rust
// src/main.rs
fn main() {
    let mut s = String::from("hello");

    change(&mut s);
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}
```

首先，我们必须把 s 改成 mut。然后我们必须用 `&mut s` 创建一个可变引用，并用 `some_string: &mut String` 接受一个可变引用。

但可变引用有一个很大的限制：在特定的作用域内，对特定数据只能有一个可变引用。这段代码会失败：

```rust
// src/main.rs
let mut s = String::from("hello");

let r1 = &mut s;
let r2 = &mut s;

println!("{}, {}", r1, r2);
```

下面是错误信息：

```text
error[E0499]: cannot borrow `s` as mutable more than once at a time
 --> src/main.rs:5:14
  |
4 |     let r1 = &mut s;
  |              -------- first mutable borrow occurs here
5 |     let r2 = &mut s;
  |              ^^^^^^^^ second mutable borrow occurs here
6 |
7 |     println!("{}, {}", r1, r2);
  |                       -- first borrow later used here
```

这个限制允许修改，但是以一种非常受控的方式。这是 Rust 新手们会感到困难的地方，因为大多数语言允许你随时进行修改。

这个限制的好处是，Rust 可以在编译时防止数据竞争。*数据竞争*类似于竞态条件，当以下三种行为发生时就会出现：

-   两个或更多指针同时访问相同的数据。
-   至少有一个指针被用于写入数据。
-   没有使用任何机制来同步对数据的访问。

数据竞争会导致未定义行为，当你在运行时试图追踪它们时，可能很难诊断和修复；Rust 通过阻止这种问题的发生来避免它，因为它甚至不会编译带有数据竞争的代码！

一如既往，我们可以使用花括号来创建一个新的作用域，从而允许多个可变引用，只是不能是*同时*的：

```rust
let mut s = String::from("hello");

{
    let r1 = &mut s;
} // r1 goes out of scope here, so we can make a new reference with no
// problems.

let r2 = &mut s;
```

对于组合可变引用和不可变引用，也存在类似的规则。这段代码会导致一个错误：

```rust
let mut s = String::from("hello");

let r1 = &s; // no problem
let r2 = &s; // no problem
let r3 = &mut s; // BIG PROBLEM

println!("{}, {}, and {}", r1, r2, r3);
```

下面是错误信息：

```text
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
 --> src/main.rs:6:14
  |
4 |     let r1 = &s; // no problem
  |              -- immutable borrow occurs here
5 |     let r2 = &s; // no problem
6 |     let r3 = &mut s; // BIG PROBLEM
  |              ^^^^^^ mutable borrow occurs here
7 | 
8 |     println!("{}, {}, and {}", r1, r2, r3);
  |                                -- immutable borrow later used here
```

呼！当我们持有一个不可变引用时，我们*也*不能拥有一个可变引用。不可变引用的使用者不希望这些值突然在他们脚下发生变化！然而，多个不可变引用是可以的，因为任何只是读取数据的人都没有能力影响其他人对数据的读取。

即使这些错误有时会让人感到沮丧，请记住，这是 Rust 编译器在及早（在编译时而不是运行时）指出一个潜在的 bug，并向你准确地展示问题所在。这样你就不必去追查为什么你的数据不是你以为的那样了。

### 悬垂引用

在具有指针的语言中，很容易错误地创建一个悬垂指针，即指向可能已被分配给其他人的内存位置的指针，方法是在释放某些内存的同时保留指向该内存的指针。相比之下，在 Rust 中，编译器保证引用永远不会是悬垂引用：如果你有一个指向某些数据的引用，编译器将确保数据不会在该引用之前离开作用域。

让我们尝试创建一个悬垂引用，Rust 将通过编译时错误来阻止它：

src/main.rs

```rust
fn main() {
    let reference_to_nothing = dangle();
}

fn dangle() -> &String {
    let s = String::from("hello");

    &s
}
```

下面是错误信息：

```text
error[E0106]: missing lifetime specifier
 --> main.rs:5:16
  |
5 | fn dangle() -> &String {
  |                 ^ expected lifetime parameter
  |
  = help: this function's return type contains a borrowed value, but there is
    no value for it to be borrowed from
  = help: consider giving it a 'static lifetime
```

这条错误信息提到了一个我们还没有介绍过的特性：生命周期。我们将在第 10 章中详细讨论生命周期。但是，如果你忽略关于生命周期的部分，这条信息确实包含了这段代码为什么有问题的关键：

> this function's return type contains a borrowed value, but there is
> no value for it to be borrowed from.

让我们更仔细地看看我们的悬垂代码在每个阶段究竟发生了什么：

src/main.rs

```rust
fn dangle() -> &String { // dangle returns a reference to a String

    let s = String::from("hello"); // s is a new String

    &s // we return a reference to the String, s
}
// Here, s goes out of scope, and is dropped. Its memory goes away.
// Dangle!
```

因为 `s` 是在 `dangle` 内部创建的，当 `dangle` 的代码执行完毕时，`s` 将被释放。但我们试图返回一个指向它的引用。这意味着这个引用将指向一个无效的 String。那可不行！Rust 不会让我们这样做。

这里的解决方案是直接返回 String：

src/main.rs

```rust
fn no_dangle() -> String {
    let s = String::from("hello");

    s
}
```

这样可以在没有任何问题的情况下工作。所有权被移出，没有任何东西被释放。

## 引用的规则

让我们回顾一下我们讨论过的关于引用的内容：

-   在任意给定时刻，你可以拥有以下两者之一，但不能同时拥有：一个可变引用*或*任意数量的不可变引用。
-   引用必须始终有效。

接下来，我们将看看另一种引用：切片。

## 切片类型

另一种没有所有权的数据类型是*切片*。切片让你可以引用集合中一段连续的元素序列，而不是整个集合。

这里有一个小小的编程问题：编写一个函数，它接受一个字符串并返回该字符串中找到的第一个单词。如果函数在字符串中没有找到空格，那么整个字符串必须是一个单词，因此应该返回整个字符串。

让我们思考一下这个函数的签名：

```rust
fn first_word(s: &String) -> ?
```

