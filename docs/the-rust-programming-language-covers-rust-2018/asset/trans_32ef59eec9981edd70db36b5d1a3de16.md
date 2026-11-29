

## 通过循环允许多次猜测

我们创建了一个名为 `guess` 的变量。但是等等，程序中不是已经有一个名为 `guess` 的变量了吗？是的，但 Rust 允许我们用一个新的值来“遮蔽”（shadow）之前 `guess` 的值。这个特性常用于将一个类型的值转换为另一种类型的情况。遮蔽让我们可以重用 `guess` 这个变量名，而无需被迫创建两个唯一的变量，例如 `guess_str` 和 `guess`。（第 3 章将更详细地讨论遮蔽。）

我们将 `guess` 绑定到表达式 `guess.trim().parse()`。表达式中的 `guess` 指的是原始的、包含输入的 `String` 类型的 `guess`。`String` 实例上的 `trim` 方法会去除首尾的空白字符。虽然 `u32` 只能包含数字字符，但用户必须按下 ENTER 键才能满足 `read_line` 的要求。当用户按下 ENTER 时，字符串中会添加一个换行符。例如，如果用户输入 5 并按下回车，`guess` 看起来是这样的：`5\n`。`\n` 代表“换行”，即按下 ENTER 的结果。`trim` 方法会消除 `\n`，结果只剩下 5。

字符串上的 `parse` 方法将字符串解析为某种数字。由于该方法可以解析多种数字类型，我们需要使用 `let guess: u32` 告诉 Rust 我们想要的确切数字类型。`guess` 后面的冒号 (:) 告诉 Rust 我们将标注变量的类型。Rust 有一些内置的数字类型；这里看到的 `u32` 是一个无符号的 32 位整数。它是小型正数的良好默认选择。你将在第 3 章了解其他数字类型。此外，本示例程序中的 `u32` 注释以及与 `secret_number` 的比较意味着 Rust 会推断 `secret_number` 也应该是 `u32` 类型。所以现在比较将在两个相同类型的值之间进行！

调用 `parse` 很容易导致错误。例如，如果字符串包含 `A%`，就没有办法将其转换为数字。因为它可能会失败，`parse` 方法返回一个 `Result` 类型，这与 `read_line` 方法的行为类似（在第 17 页的“使用 Result 类型处理潜在失败”中讨论过）。我们将再次使用 `expect` 方法以相同的方式处理这个结果。如果 `parse` 因为无法从字符串中创建数字而返回 `Err` 类型的 `Result` 变体，`expect` 调用将导致游戏崩溃并打印我们提供的信息。如果 `parse` 能成功将字符串转换为数字，它将返回 `Result` 的 `Ok` 变体，`expect` 将返回 `Ok` 值中我们想要的数字。

现在让我们运行程序！

```
$ cargo run
  Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished dev[unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 58
Please input your guess.
76
You guessed: 76
Too big!
```

不错！尽管在猜测之前添加了空格，程序仍然判断出用户猜测的是 **76**。运行程序几次以验证不同种类输入的不同行为：正确猜测数字，猜测一个过高的数字，以及猜测一个过低的数字。

现在游戏的大部分功能已经可以工作了，但用户只能猜一次。让我们通过添加一个循环来改变这一点！

*loop* 关键字创建一个无限循环。我们将立即添加它，以给用户更多猜测数字的机会：

```rust
// --snip--
    println!("The secret number is: {}", secret_number);

    loop {
        println!("Please input your guess.");

        // --snip--

        match guess.cmp(&secret_number) {
            Ordering::Less => println!("Too small!"),
            Ordering::Greater => println!("Too big!"),
            Ordering::Equal => println!("You win!"),
        }
    }
```

你可以看到，我们从猜测输入提示开始，将所有内容都移入了循环中。务必将循环内部的每一行再缩进四个空格，并再次运行程序。注意，出现了一个新问题，因为程序正在做我们告诉它做的事情：永远请求另一个猜测！似乎用户无法退出！

用户可以通过使用键盘快捷键 CTRL-C 来中断程序。但在第 23 页“比较猜测值与秘密数字”中关于 `parse` 的讨论中提到，还有另一种方法可以摆脱这个不吉利的怪物；如果用户输入非数字答案，程序将崩溃。用户可以利用这一点来退出，如下所示：

```
    $ cargo run
       Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
        Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
         Running `target/debug/guessing_game`
    Guess the number!
    The secret number is: 59
    Please input your guess.
    45
    You guessed: 45
    Too small!
    Please input your guess.
    60
    You guessed: 60
    Too big!
    Please input your guess.
    59
    You guessed: 59
    You win!
    Please input your guess.
    quit
    thread 'main' panicked at 'Please type a number!: ParseIntError { kind: InvalidDigit }', src/libcore/result.rs:785
    note: Run with `RUST_BACKTRACE=1` for a backtrace.
```

输入 `quit` 确实退出了游戏，但任何其他非数字输入也会这样做。然而，这至少可以说是次优的。我们希望游戏在猜对数字时自动停止。

## 在猜对后退出

让我们通过添加一个 `break` 语句来编程，使游戏在用户获胜时退出：

```rust
src/main.rs

    // --snip--

        match guess.cmp(&secret_number) {
            Ordering::Less => println!("Too small!"),
            Ordering::Greater => println!("Too big!"),
            Ordering::Equal => {
                println!("You win!");
                break;
            }
        }
    }
```

在 *You win!* 之后添加 `break` 行，使程序在用户正确猜测秘密数字时退出循环。退出循环也意味着退出程序，因为循环是 `main` 的最后部分。

## 处理无效输入

为了进一步完善游戏的行为，当用户输入非数字时，让我们让游戏忽略非数字，这样用户就可以继续猜测，而不是让程序崩溃。我们可以通过修改将 `guess` 从 `String` 转换为 `u32` 的那一行来实现，如清单 2-5 所示。

`src/main.rs`

```rust
// --snip--

io::stdin().read_line(&mut guess)
    .expect("Failed to read line");

let guess: u32 = match guess.trim().parse() {
    Ok(num) => num,
    Err(_) => continue,
};

println!("You guessed: {}", guess);

// --snip--
```

*清单 2-5：忽略非数字的猜测并请求另一个猜测，而不是让程序崩溃*

从 `expect` 调用切换到 `match` 表达式，通常是你从在错误时崩溃转变为处理错误的方式。请记住 `parse` 返回一个 `Result` 类型，而 `Result` 是一个具有 `Ok` 或 `Err` 变体的枚举。我们在这里使用 `match` 表达式，就像我们之前处理 `cmp` 方法的 `Ordering` 结果时那样。

如果 `parse` 能够成功将字符串转换为数字，它将返回一个包含结果数字的 `Ok` 值。该 `Ok` 值将匹配第一个分支的模式，`match` 表达式将只是返回 `parse` 产生并放入 `Ok` 值中的 `num` 值。该数字最终会进入我们正在创建的新 `guess` 变量中我们想要的位置。

如果 `parse` 无法将字符串转换为数字，它将返回一个包含更多错误信息的 `Err` 值。`Err` 值不匹配第一个 `match` 分支中的 `Ok(num)` 模式，但它匹配第二个分支中的 `Err(_)` 模式。下划线 `_` 是一个通配符值；在这个例子中，我们说的是希望匹配所有的 `Err` 值，不管它们内部包含什么信息。所以程序将执行第二个分支的代码 `continue`，这告诉程序进入循环的下一个迭代并请求另一个猜测。因此，实际上，程序忽略了 `parse` 可能遇到的所有错误！

现在程序中的所有内容都应该按预期工作了。让我们试试：

```console
$ cargo run
   Compiling guessing_game v0.1.0 (file:///projects/guessing_game)
    Finished dev [unoptimized + debuginfo] target(s) in 1.50 secs
     Running `target/debug/guessing_game`
Guess the number!
The secret number is: 61
Please input your guess.
```

