
这个函数 first_word 有一个 &String 类型的参数。我们不想要所有权，所以这样没问题。但我们该返回什么？我们其实没有办法表示字符串的一部分。不过，我们可以返回单词结束处的索引。让我们试试这种方法，如清单 4-7 所示。

src/main.rs

```rust
fn first_word(s: &String) -> usize {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return i;
        }
    }

    s.len()
}
```

清单 4-7。first_word 函数返回一个指向 String 参数的字节索引值

由于我们需要逐个遍历 String 的元素并检查某个值是否为空格，我们将使用 as_bytes 方法把 String 转换为字节数组 ❶。接下来，我们使用 iter 方法创建一个遍历字节数组的迭代器 ❷。

我们将在第 13 章中更详细地讨论迭代器。现在，只需知道 iter 是一个返回集合中每个元素的方法，而 enumerate 会包装 iter 的结果，并改为将每个元素作为元组的一部分返回。enumerate 返回的元组的第一个元素是索引，第二个元素是指向该元素的引用。这比我们自己计算索引要方便一些。

由于 enumerate 方法返回一个元组，我们可以像 Rust 中其他地方一样使用模式来解构该元组。因此在 for 循环中，我们指定一个模式，其中 i 表示元组中的索引，&item 表示元组中的单个字节 ❸。因为我们从 .iter().enumerate() 得到的是元素的引用，所以我们在模式中使用 &。

在 for 循环内部，我们使用字节字面量语法 ❹ 搜索表示空格的字节。如果找到空格，我们就返回该位置。否则，我们使用 s.len() 返回字符串的长度 ❺。

现在我们有了找出字符串中第一个单词结束索引的方法，但有一个问题。我们单独返回一个 usize，但它只有在 &String 的上下文中才是一个有意义的数字。换句话说，因为它是与 String 分离的值，所以无法保证它在未来仍然有效。请考虑清单 4-8 中的程序，它使用了清单 4-7 中的 first_word 函数。

src/main.rs

```rust
fn main() {
    let mut s = String::from("hello world");

    let word = first_word(&s); // word will get the value 5

    s.clear(); // this empties the String, making it equal to ""

    // word still has the value 5 here, but there's no more string that
    // we could meaningfully use the value 5 with. word is now totally
    // invalid!
}
```

*清单 4-8：存储调用 first_word 函数的结果，然后更改 String 内容*

这个程序可以无错误地编译，如果我们在调用 s.clear() 之后使用 word，它也能编译。因为 word 与 s 的状态完全没有关联，所以 word 仍然包含值 5。我们可以将值 5 与变量 s 一起使用，尝试提取第一个单词，但这会是一个 bug，因为自从我们将 5 保存到 word 中以来，s 的内容已经发生了变化。

不得不担心 word 中的索引与 s 中的数据不同步，这既乏味又容易出错！如果我们编写一个 second_word 函数，管理这些索引会更加脆弱。它的签名必须如下所示：

```rust
fn second_word(s: &String) -> (usize, usize) {
```

现在我们正在跟踪一个起始索引和一个结束索引，并且我们有更多根据特定状态中的数据计算出来的值，但这些值与那种状态完全无关。现在我们有三个互不相关的变量四处游荡，需要保持同步。

幸运的是，Rust 有解决这个问题的方案：字符串切片。

### 字符串切片

字符串切片是对 String 一部分的引用，它看起来像这样：

```rust
let s = String::from("hello world");

let hello = &s[0..5];
❶ let world = &s[6..11];
```

这类似于获取对整个 String 的引用，但多了一个 [0..5] 部分。它不是对整个 String 的引用，而是对 String 一部分的引用。

我们可以通过指定 [starting_index..ending_index] 在方括号内使用范围来创建切片，其中 starting_index 是切片中的第一个位置，ending_index 是切片中最后一个位置再加一。在内部，切片数据结构存储起始位置和切片的长度，这对应于 ending_index 减去 starting_index。因此在 ❶ 处，world 将是一个切片，它包含指向 s 的第 7 个字节的指针，长度值为 5。

图 4-6 用图示展示了这一点。

| 名称 | 值 |
|---|---|
| ptr | — |
| len | 5 |
| capacity | 5 |

| 索引 | 值 |
|---|---|
| 0 | h |
| 1 | e |
| 2 | l |
| 3 | l |
| 4 | o |
| 5 |  |
| 6 | w |
| 7 | o |
| 8 | r |
| 9 | l |
| 10 | d |

图 4-6：字符串切片引用 String 的一部分

使用 Rust 的 .. 范围语法，如果你想从第一个索引（零）开始，可以省略两个点之前的值。换句话说，以下写法是等价的：

```
let s = String::from("hello");
let slice = &s[0..2];
let slice = &s[..2];
```

同理，如果你的切片包含 String 的最后一个字节，可以省略末尾的数字。这意味着以下写法是等价的：

```
let s = String::from("hello");
let len = s.len();
let slice = &s[3..len];
let slice = &s[3..];
```

你也可以省略两个值，以截取整个字符串的切片。因此以下写法是等价的：

```
let s = String::from("hello");
let len = s.len();
let slice = &s[0..len];
let slice = &s[..];
```

> **注意** 字符串切片范围索引必须出现在有效的 UTF-8 字符边界处。如果你尝试在多字节字符中间创建字符串切片，你的程序将因错误而退出。为了介绍字符串切片，本节只假设使用 ASCII；关于 UTF-8 处理的更全面讨论见第 137 页的“使用 String 存储 UTF-8 编码文本”。

考虑到所有这些信息，让我们重写 `first_word` 使其返回一个切片。表示“字符串切片”的类型写作 `&str`：

src/main.rs

```rust
fn first_word(s: &String) -> &str {
    let bytes = s.as_bytes();

    for (i, &item) in bytes.iter().enumerate() {
        if item == b' ' {
            return &s[0..i];
        }
    }

    &s[..]
}
```

我们像清单 4-7 中那样，通过查找空格的第一次出现，以相同的方式获取单词结束的索引。当我们找到空格时，我们使用字符串的开始和空格的索引作为起始和结束索引，返回一个字符串切片。

现在，当我们调用 `first_word` 时，我们会得到一个与底层数据绑定的单个值。该值由一个指向字符串的指针和一个长度组成。我们不能再将第一个单词的索引与空字符串一起使用。切片使这种 bug 不可能发生，并让我们更早地知道代码有问题。使用 `first_word` 的切片版本会抛出编译时错误：

现在我们有一个直接的 API，它更难以弄错，因为编译器会确保对 `String` 的引用保持有效。还记得清单 4-8 程序中的 bug 吗？当时我们获取了第一个单词结束的索引，但随后清空了字符串，使我们的索引无效？那段代码在逻辑上是不正确的，但没有显示任何直接错误。如果我们继续尝试将第一个单词的索引与空字符串一起使用，问题稍后会显现出来。切片使这种 bug 不可能发生，并让我们更早地知道代码有问题。使用 `first_word` 的切片版本会抛出编译时错误：

src/main.rs

```rust
fn main() {
    let mut s = String::from("hello world");

    let word = first_word(&s);

    s.clear(); // error!

    println!("the first word is: {}", word);
}
```

以下是编译器错误：

```text
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
 --> src/main.rs:18:5
  |
16 |     let word = first_word(&s);
   |                ---- immutable borrow occurs here
17 |
18 |     s.clear(); // error!
   |     ^^^^^^^ mutable borrow occurs here
19 |
20 |     println!("the first word is: {}", word);
   |                                       ---- immutable borrow later used here
```

回想借用规则，如果我们要对某个东西拥有不可变引用，就不能同时获取可变引用。因为 clear 需要截断 String，它会尝试获取可变引用，而这会失败。Rust 不仅使我们的 API 更易于使用，还在编译时消除了一整类错误！

### 字符串字面量是切片

回想我们曾讨论过字符串字面量存储在二进制文件中。现在我们知道切片了，可以正确理解字符串字面量：

```rust
let s = "Hello, world!";
```

这里 `s` 的类型是 `&str`：它是一个指向二进制文件中特定位置的切片。这也是为什么字符串字面量是不可变的；`&str` 是不可变引用。

### 字符串切片作为参数

知道你可以对字面量和 `String` 值进行切片，这促使我们对 `first_word` 做出一项改进，那就是它的签名：

```rust
fn first_word(s: &String) -> &str {
```

更有经验的 Rust 程序员会改为编写清单 4-9 中所示的签名，因为它允许我们对 `String` 和 `&str` 值都使用同一个函数。

```rust
fn first_word(s: &str) -> &str {
```

*清单 4-9：通过使用字符串切片作为 `s` 参数的类型来改进 `first_word` 函数*
