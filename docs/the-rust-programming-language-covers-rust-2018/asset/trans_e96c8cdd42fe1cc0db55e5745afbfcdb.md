

## 清单 18-15：解构持有不同类型值的枚举变体

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}

fn main() {
    let msg = Message::ChangeColor(0, 160, 255);
    match msg {
        Message::Quit => {
            println!("The Quit variant has no data to destructure.")
        },
        Message::Move { x, y } => {
            println!(
                "Move in the x direction {} and in the y direction {}",
                x,
                y
            );
        },
        Message::Write(text) => println!("Text message: {}", text),
        Message::ChangeColor(r, g, b) => {
            println!(
                "Change the color to red {}, green {}, and blue {}",
                r,
                g,
                b
            )
        }
    }
}
```

这段代码将打印 Change the color to red 0, green 160, and blue 255。尝试更改 msg ① 的值，以查看其他分支中的代码运行。

对于不带任何数据的枚举变体，例如 Message::Quit ②，我们无法再进一步解构该值。我们只能匹配字面量 Message::Quit 值，且该模式中没有变量。

对于类结构体的枚举变体，例如 Message::Move ③，我们可以使用与匹配结构体时指定的模式相似的模式。在变体名称之后，我们放置花括号，然后列出带有变量的字段，以便拆分各个部分以在此分支的代码中使用。这里我们使用了与清单 18-13 中相同的简写形式。

对于类元组的枚举变体，例如持有一个元素元组 ⑤ 的 Message::Write ④ 和持有三个元素元组 ⑥ 的 Message::ChangeColor，该模式与我们用于匹配元组时指定的模式相似。模式中的变量数量必须与我们匹配的变体中的元素数量相匹配。

## 解构嵌套结构体和枚举

到目前为止，我们所有的示例都是匹配只有一层深度的结构体或枚举。匹配也可以用于嵌套项！

例如，我们可以重构清单 18-15 中的代码，以在 ChangeColor 消息中支持 RGB 和 HSV 颜色，如清单 18-16 所示。

```rust
enum Color {
    Rgb(i32, i32, i32),
    Hsv(i32, i32, i32)
}

enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(Color),
}

fn main() {
    let msg = Message::ChangeColor(Color::Hsv(0, 160, 255));

    match msg {
        Message::ChangeColor(Color::Rgb(r, g, b)) => {
            println!(
                "Change the color to red {}, green {}, and blue {}",
                r,
                g,
                b
            )
        }
        Message::ChangeColor(Color::Hsv(h, s, v)) => {
            println!(
                "Change the color to hue {}, saturation {}, and value {}",
                h,
                s,
                v
            )
        }
        _ => ()
    }
}
```

## 清单 18-16：匹配嵌套枚举

`match` 表达式中第一个分支的模式匹配包含 `Color::Rgb` 变体的 `Message::ChangeColor` 枚举变体；然后该模式绑定到三个内部 `i32` 值。第二个分支的模式也匹配 `Message::ChangeColor` 枚举变体，但内部枚举匹配的是 `Color::Hsv` 变体。尽管涉及两个枚举，我们仍可以在一个 match 表达式中指定这些复杂条件。

## 解构结构体和元组

我们可以以更复杂的方式混合、匹配和嵌套解构模式。以下示例展示了一个复杂的解构，其中我们将结构体和元组嵌套在元组内部，并解构出所有原始值：

```rust
let ((feet, inches), Point(x, y)) = ((3, 10), Point{ x: 3, y: -10 });
```

这段代码让我们将复杂类型拆分为组成部分，以便我们可以单独使用感兴趣的值。

使用模式进行解构是一种方便的方式，用于分别使用值的各个部分，例如结构体中每个字段的值。

## 在模式中忽略值

你已经看到，在模式中忽略值有时很有用，例如在 `match` 的最后一个分支中，以获得一个实际上不做任何事情但涵盖所有剩余可能值的兜底分支。在模式中忽略整个值或值的一部分有几种方法：使用 `_` 模式（你已经见过）、在另一个模式中使用 `_` 模式、使用以下划线开头的名称，或使用 `..` 来忽略值的其余部分。让我们探讨如何以及为何使用每种模式。

## 使用 _ 忽略整个值

我们已将下划线（`_`）用作通配符模式，它会匹配任何值但不绑定到该值。尽管 `_` 模式作为 `match` 表达式中的最后一个分支特别有用，但我们可以在任何模式中使用它，包括函数参数，如清单 18-17 所示。

```rust
src/main.rs

fn foo(x: i32, y: i32) {
    println!("This code only uses the y parameter: {}", y);
}

fn main() {
    foo(3, 4);
}
```

*清单 18-17：在函数签名中使用 `_`*

这段代码将完全忽略作为第一个参数传递的值 3，并将打印 *这段代码仅使用 y 参数：4*。

在大多数情况下，当你不再需要某个特定的函数参数时，你会修改签名，使其不包含未使用的参数。在某些情况下，忽略函数参数可能 *特别* 有用，例如，在实现 trait 时，你需要某种类型签名，但你的实现中的函数体不需要其中一个参数。编译器随后不会警告未使用的函数参数，就像如果你使用了名称一样。

## 使用嵌套 _ 忽略值的一部分

我们还可以在另一个模式中使用 `_` 来仅忽略值的一部分，例如，当我们想要测试值的一部分但对要运行的相应代码中的其他部分没有用处时。清单 18-18 显示了负责管理设置值的代码。业务要求是，用户不应被允许覆盖设置的现有自定义，但可以取消设置，并在设置当前未设置时为其赋值。

```rust
let mut setting_value = Some(5);
let new_setting_value = Some(10);

match (setting_value, new_setting_value) {
    (Some(_), Some(_)) => {
        println!("Can’t overwrite an existing customized value");
    }
    _ => {
        setting_value = new_setting_value;
    }
}

println!("setting is {:?}", setting_value);
```

> *清单 18-18：在匹配 Some 变体的模式中使用下划线，当我们不需要使用 Some 内部的值时*

这段代码将打印 `Can’t overwrite an existing customized value`，然后打印 `setting is Some(5)`。在第一个 match 分支中，我们不需要匹配或使用任一 `Some` 变体内部的值，但我们需要测试 `setting_value` 和 `new_setting_value` 都是 `Some` 变体的情况。在这种情况下，我们打印不更改 `setting_value` 的原因，并且它不会被更改。

在所有其他情况下（如果 `setting_value` 或 `new_setting_value` 之一为 `None`），由第二个分支中的 `_` 模式表示，我们希望允许 `new_setting_value` 成为 `setting_value`。

我们还可以在一个模式的多个位置使用下划线来忽略特定值。清单 18-19 展示了忽略五个元素元组中第二个和第四个值的示例。

```rust
let numbers = (2, 4, 8, 16, 32);

match numbers {
    (first, _, third, _, fifth) => {
        println!("Some numbers: {}, {}, {}", first, third, fifth)
    },
}
```

> *清单 18-19：忽略元组的多个部分*

这段代码将打印 `Some numbers: 2, 8, 32,`，并且值 4 和 16 将被忽略。

## 通过以下划线开头的名称忽略未使用的变量

如果你创建了一个变量但在任何地方都不使用它，Rust 通常会发出警告，因为这可能是一个错误。但有时创建一个你暂时不会使用的变量很有用，例如在进行原型设计或刚开始一个项目时。在这种情况下，你可以通过将变量名以下划线开头来告诉 Rust 不要警告未使用的变量。在清单 18-20 中，我们创建了两个未使用的变量，但当我们运行这段代码时，我们应该只收到关于其中一个变量的警告。

```rust
fn main() {
    let _x = 5;
    let y = 10;
}
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_442_0.png)

这里我们会收到关于未使用变量 y 的警告，但不会收到关于未使用以下划线开头的变量的警告。

请注意，仅使用 _ 与使用以下划线开头的名称之间存在微妙的区别。语法 _x 仍然将值绑定到变量，而 _ 根本不绑定。为了展示这种区别重要的情况，清单 18-21 将为我们提供一个错误。

```rust
let s = Some(String::from("Hello!"));

if let Some(_s) = s {
    println!("found a string");
}

println!("{:?}", s);
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_442_1.png)

我们会收到一个错误，因为 s 值仍然会被移动到 _s，这阻止我们再次使用 s。然而，单独使用下划线永远不会绑定到值。清单 18-22 将在没有任何错误的情况下编译，因为 s 没有被移动到 _。

```rust
let s = Some(String::from("Hello!"));

if let Some(_) = s {
    println!("found a string");
}

println!("{:?}", s);
```

![](img/bbd319a26287a2bfc6b979b7d4f184a4_442_2.png)

这段代码工作正常，因为我们从未将 s 绑定到任何东西；它没有被移动。

