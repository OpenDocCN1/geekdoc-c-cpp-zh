

## 编写代码以通过测试

目前，我们的测试失败了，因为我们总是返回一个空向量。为了修复这个问题并实现搜索，我们的程序需要遵循以下步骤：

- 1. 遍历内容的每一行。
- 2. 检查该行是否包含我们的查询字符串。
- 3. 如果包含，就把它添加到我们要返回的值列表中。
- 4. 如果不包含，就什么也不做。
- 5. 返回匹配的结果列表。

让我们逐步完成每个步骤，从遍历各行开始。

### 使用 lines 方法遍历各行

Rust 有一个很有用的方法可以逐行处理字符串，它恰如其分地命名为 `lines`，其用法如示例 12-17 所示。注意，这段代码目前还无法编译。

```rust
// src/lib.rs
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<'a str> {
    for line in contents.lines() {
        // do something with line
    }
}
```

*示例 12-17：遍历 `contents` 中的每一行*

`lines` 方法返回一个迭代器。我们将在第 13 章深入探讨迭代器，但请回想一下，你在第 57 页的示例 3-5 中已经见过这种使用迭代器的方式，当时我们用一个 `for` 循环配合迭代器，对集合中的每个元素运行一些代码。

### 在每一行中搜索查询字符串

接下来，我们要检查当前行是否包含我们的查询字符串。幸运的是，字符串有一个名为 `contains` 的实用方法可以替我们完成这件事！在 `search` 函数中添加对 `contains` 方法的调用，如示例 12-18 所示。注意，这段代码仍然无法编译。

```rust
// src/lib.rs
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<'a str> {
    for line in contents.lines() {
        if line.contains(query) {
            // do something with line
        }
    }
}
```

*示例 12-18：添加用于查看该行是否包含 `query` 中字符串的功能*

### 存储匹配的行

我们还需要一种方法来存储包含查询字符串的行。为此，我们可以在 for 循环之前创建一个可变向量，并调用 push 方法把一行存入向量中。在 for 循环之后，我们返回这个向量，如示例 12-19 所示。

*src/lib.rs*

```rust
pub fn search<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    let mut results = Vec::new();

    for line in contents.lines() {
        if line.contains(query) {
            results.push(line);
        }
    }

    results
}
```

*示例 12-19：存储匹配的行，以便我们可以返回它们*

现在 search 函数应该只返回包含 query 的行，我们的测试应该能通过。让我们运行测试：

```text
$ cargo test
--snip--
running 1 test
test tests::one_result ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

我们的测试通过了，所以我们知道它是有效的！

此时，我们可以考虑在保持测试通过（以维持相同的功能）的前提下重构 search 函数实现的机会。search 函数中的代码还算不错，但它没有充分利用迭代器的一些有用特性。我们将在第 13 章回到这个例子，那时我们会详细探讨迭代器，并看看如何改进它。

### 在 run 函数中使用 search 函数

现在 search 函数已经可以工作并经过测试了，我们需要在 run 函数中调用 search。我们需要把 config.query 的值以及 run 从文件中读取的 contents 传给 search 函数。然后 run 会打印 search 返回的每一行：

*src/lib.rs*

```rust
pub fn run(config: Config) -> Result<(), Box<dyn Error>> {
    let contents = fs::read_to_string(config.filename)?;

    for line in search(&config.query, &contents) {
        println!("{}", line);
    }
}
```

我们仍然使用 for 循环来取得 search 返回的每一行并打印它。现在整个程序应该可以工作了！让我们试一下，先用一个应该只从艾米莉·狄金森的诗中返回一行的单词“frog”：

```text
$ cargo run frog_poem.txt
Compiling minigrep v0.1.0 (file:///projects/minigrep)
Finished dev [unoptimized + debuginfo] target(s) in 0.38 secs
Running `target/debug/minigrep frog_poem.txt`
How public, like a frog
```

太棒了！现在让我们试一个会匹配多行的单词，比如“body”：

```text
$ cargo run body_poem.txt
Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
Running `target/debug/minigrep body_poem.txt`
I’m nobody! Who are you?
Are you nobody, too?
How dreary to be somebody!
```

最后，让我们确认一下，当搜索一个诗中根本不存在的单词（比如“monomorphization”）时，我们不会得到任何行：

```text
$ cargo run monomorphization_poem.txt
Finished dev [unoptimized + debuginfo] target(s) in 0.0 secs
Running `target/debug/minigrep monomorphization_poem.txt`
```

太棒了！我们构建了自己版本的经典工具迷你版，并且学到了很多关于如何组织应用程序的知识。我们还了解了一些关于文件输入输出、生命周期、测试以及命令行解析的内容。

为了给这个项目收尾，我们将简要演示如何处理环境变量以及如何打印到标准错误，这两点在编写命令行程序时都很有用。

## 使用环境变量

我们将通过添加一个额外的功能来改进 minigrep：一个可由用户通过环境变量开启的大小写不敏感搜索选项。我们本可以把这个功能做成命令行选项，要求用户每次想启用时都输入它，但这次我们选择使用环境变量。这样做可以让用户只需设置一次环境变量，就能让该终端会话中的所有搜索都变为大小写不敏感。

### 为大小写不敏感的 search 函数编写一个失败的测试

我们想添加一个新的 search_case_insensitive 函数，当环境变量开启时就会调用它。我们将继续遵循 TDD 流程，所以第一步仍然是编写一个失败的测试。我们会为新的 search_case_insensitive 函数添加一个新测试，并把旧测试从 one_result 重命名为 case_sensitive，以明确两个测试之间的区别，如示例 12-20 所示。

*src/lib.rs*

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn case_sensitive() {
        let query = "duct";
        let contents = "\
Rust:
safe, fast, productive.
Pick three.
Duct tape.";

        assert_eq!(
            vec!["safe, fast, productive."],
            search(query, contents)
        );
    }

    #[test]
    fn case_insensitive() {
        let query = "rUsT";
        let contents = "\
Rust:
safe, fast, productive.
Pick three.
Trust me.";

        assert_eq!(
            vec!["Rust:", "Trust me."],
            search_case_insensitive(query, contents)
        );
    }
}
```

示例 12-20：为我们即将添加的大小写不敏感函数添加一个新的失败测试

注意，我们也修改了旧测试的内容。我们添加了一行文本为 "Duct tape" 的新内容，其中使用大写的 D，在大小写敏感搜索时它不应该匹配查询 "duct"。以这种方式修改旧测试有助于确保我们不会意外破坏已经实现的大小写敏感搜索功能。这个测试现在应该能通过，并且在我们开发大小写不敏感搜索的过程中也应该继续通过。

针对 case_insensitive 搜索的新测试使用 "rUsT" 作为查询。在我们即将添加的 search_case_insensitive 函数中，查询 "rUsT" 应该匹配包含 "Rust:"（大写 R）的行，也应该匹配 "Trust me." 这一行，尽管这两行的大小写都与查询不同。这就是我们失败的测试，它将会编译失败，因为我们还没有定义 search_case_insensitive 函数。你可以随意添加一个总是返回空向量的骨架实现，就像我们在示例 12-16 中为 search 函数所做的那样，以便看到测试编译并失败。

### 实现 search_case_insensitive 函数

示例 12-21 中所示的 search_case_insensitive 函数几乎与 search 函数相同。唯一的区别是，我们会把查询和每一行都转换为小写，这样无论输入参数的大小写如何，在我们检查该行是否包含查询时它们的大小写都相同。

*src/lib.rs*

```rust
pub fn search_case_insensitive<'a>(query: &str, contents: &'a str) -> Vec<&'a str> {
    let query = query.to_lowercase();
    let mut results = Vec::new();

    for line in contents.lines() {
        if line.to_lowercase().contains(&query) {
            results.push(line);
        }
    }

    results
}
```

*示例 12-21：定义 search_case_insensitive 函数，在比较之前将查询和行转换为小写*

首先，我们把查询字符串转换为小写，并存入一个同名的被遮蔽变量中。对查询调用 to_lowercase 是必要的，这样无论用户的查询是 "rust"、"RUST"、"Rust" 还是 "rust"，我们都会把查询当作 "rust" 来处理，从而对大小写不敏感。

注意，query 现在是一个 String 而不是字符串切片，因为调用 to_lowercase 会创建新数据，而不是引用已有数据。以查询为 "rust" 为例：那个字符串切片中并不包含小写的 u 或 t 供我们使用，所以我们必须分配一个新的包含 "rust" 的 String。

现在当我们把 query 作为参数传给 contains 方法时，需要加上一个 &，因为 contains 的签名被定义为接收一个字符串切片。

接下来，我们在检查每行是否包含 query 之前，先对每行调用 to_lowercase，把所有字符都转为小写。现在我们已经把 line 和 query 都转换为小写，无论查询的大小写如何，我们都能找到匹配。

让我们看看这个实现能否通过测试：

```text
running 2 tests
test tests::case_insensitive ... ok
test tests::case_sensitive ... ok
test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

