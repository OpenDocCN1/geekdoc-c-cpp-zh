

这意味着。类似地，当我们在函数签名中使用类型参数名时，必须先声明该类型参数名，然后才能使用它。要定义泛型 largest 函数，请将类型名声明放在尖括号 <> 内，位于函数名和参数列表之间，如下所示：

```rust
fn largest<T>(list: &[T]) -> T {
```

我们将这个定义读作：函数 largest 在某个类型 T 上是泛型的。这个函数有一个名为 list 的参数，它是类型 T 的值的切片。largest 函数将返回一个相同类型 T 的值。清单 10-5 展示了合并后的 largest 函数定义，其签名中使用了泛型数据类型。该清单还展示了如何使用 i32 值的切片或 char 值的切片调用该函数。注意，这段代码还无法编译，但我们会在本章后面修复它。

`src/main.rs`

```rust
fn largest<T>(list: &[T]) -> T {
    let mut largest = list[0];

    for &item in list.iter() {
        if item > largest {
            largest = item;
        }
    }

    largest
}

fn main() {
    let number_list = vec![34, 50, 25, 100, 65];

    let result = largest(&number_list);
    println!("The largest number is {}", result);

    let char_list = vec!['y', 'm', 'a', 'q'];

    let result = largest(&char_list);
    println!("The largest char is {}", result);
}
```

*清单 10-5：一个使用泛型类型参数但还无法编译的 largest 函数定义*

如果我们现在编译这段代码，会得到如下错误：

```text
error[E0369]: binary operation `>` cannot be applied to type `T`
 --> src/main.rs:5:12
  |
5 |         if item > largest {
  |            ^^^^^^^^^^^^^^^^
  |
  = note: an implementation of `std::cmp::PartialOrd` might be missing for `T`
```

该注释提到了 std::cmp::PartialOrd，它是一个特征（trait）。我们将在第 182 页的“特征：定义共享行为”中讨论特征。目前，这个错误说明 largest 的函数体无法适用于 T 可能的所有类型。因为我们要在函数体中比较类型 T 的值，所以只能使用值可排序的类型。为了支持比较，标准库提供了 std::cmp::PartialOrd 特征，你可以在类型上实现它（有关该特征的更多信息，请参见附录 C）。你将在第 186 页的“特征作为参数”中了解如何指定泛型类型具有某个特定特征，但我们先来探索使用泛型类型参数的其他方式。

### 在结构体定义中

我们还可以使用 <T> 语法定义结构体，使其一个或多个字段使用泛型类型参数。清单 10-6 展示了如何定义 Point<T> 结构体来保存任意类型的 x 和 y 坐标值。

`src/main.rs`

```rust
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let integer = Point { x: 5, y: 10 };
    let float = Point { x: 1.0, y: 4.0 };
}
```

*清单 10-6：一个保存类型 T 的 x 和 y 值的 `Point<T>` 结构体*

在结构体定义中使用泛型的语法与函数定义中使用的语法类似。首先，我们在结构体名称之后的尖括号内声明类型参数的名称 1。然后，我们可以在结构体定义中使用该泛型类型，而原本需要指定具体数据类型的地方 2。

注意，因为我们只使用了一个泛型类型来定义 Point<T>，这意味着 Point<T> 结构体在某个类型 T 上是泛型的，并且字段 x 和 y 都是相同的类型，无论该类型可能是什么。如果我们创建一个 Point<T> 实例，其值具有不同的类型，如清单 10-7 所示，我们的代码将无法编译。

`src/main.rs`

```rust
struct Point<T> {
    x: T,
    y: T,
}

fn main() {
    let wont_work = Point { x: 5, y: 4.0 };
}
```

*清单 10-7：字段 x 和 y 必须是相同的类型，因为它们具有相同的泛型数据类型 T。*

在这个例子中，当我们把整数值 5 赋给 x 时，我们让编译器知道对于这个 Point<T> 实例，泛型类型 T 将是一个整数。然后，当我们为 y 指定 4.0 时，而我们已经定义 y 与 x 具有相同的类型，我们会得到如下类型不匹配错误：

```text
error[E0308]: mismatched types
--> src/main.rs:7:38
|
7 |     let wont_work = Point { x: 5, y: 4.0 };
  |                                  ^^^^^^ expected integral variable, found floating-point variable
|
= note: expected type `{integer}`
         found type `{float}`
```

要定义一个 Point 结构体，其中 x 和 y 都是泛型但可能具有不同的类型，我们可以使用多个泛型类型参数。例如，在清单 10-8 中，我们可以将 Point 的定义改为在类型 T 和 U 上是泛型的，其中 x 的类型是 T，y 的类型是 U。

```rust
struct Point<T, U> {
    x: T,
    y: U,
}

fn main() {
    let both_integer = Point { x: 5, y: 10 };
    let both_float = Point { x: 1.0, y: 4.0 };
    let integer_and_float = Point { x: 5, y: 4.0 };
}
```

*清单 10-8：一个在两种类型上泛型的 `Point<T, U>`，因此 x 和 y 可以是不同类型的值*

现在，所示的所有 Point 实例都是允许的！你可以在定义中使用任意多个泛型类型参数，但使用超过几个会使代码难以阅读。当你的代码需要大量泛型类型时，这可能表明你的代码需要重构为更小的部分。

### 在枚举定义中

与结构体一样，我们可以定义枚举，使其变体保存泛型数据类型。让我们再次看看标准库提供的 `Option<T>` 枚举，我们在第 6 章中用过它：

```rust
enum Option<T> {
    Some(T),
    None,
}
```

现在，这个定义应该对你更有意义了。正如你所见，Option<T> 是一个在类型 T 上泛型的枚举，它有两个变体：Some，保存一个类型 T 的值；以及 None 变体，不保存任何值。通过使用 Option<T> 枚举，我们可以表达拥有可选值的抽象概念，而且因为 Option<T> 是泛型的，无论可选值的类型是什么，我们都可以使用这种抽象。

枚举也可以使用多个泛型类型。我们在第 9 章中使用的 Result 枚举的定义就是一个例子：

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Result 枚举在两种类型 T 和 E 上是泛型的，并且有两个变体：Ok，保存一个类型 T 的值；Err，保存一个类型 E 的值。这个定义使得我们可以在任何可能成功（返回某个类型 T 的值）或失败（返回某个类型 E 的错误）的操作中使用 Result 枚举。事实上，这就是我们在第 156 页的清单 9-3 中打开文件时使用的，其中当文件成功打开时，T 被填入类型 std::fs::File；当打开文件出现问题时，E 被填入类型 std::io::Error。

当你发现代码中有多个结构体或枚举定义，它们仅在所保存值的类型上有所不同时，你可以改用泛型类型来避免重复。

### 在方法定义中

我们可以在结构体和枚举上实现方法（正如我们在第 5 章中所做的那样），也可以在它们的方法定义中使用泛型类型。清单 10-9 展示了我们在清单 10-6 中定义的 Point<T> 结构体，并在其上实现了一个名为 x 的方法。

`src/main.rs`

```rust
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn x(&self) -> &T {
        &self.x
    }
}

fn main() {
    let p = Point { x: 5, y: 10 };

    println!("p.x = {}", p.x());
}
```

*清单 10-9：在 Point<T> 结构体上实现一个名为 x 的方法，该方法将返回类型 T 的 x 字段的引用*

在这里，我们在 Point<T> 上定义了一个名为 x 的方法，它返回字段 x 中数据的引用。

注意，我们必须在 impl 之后声明 T，以便使用它来指定我们正在为类型 Point<T> 实现方法。通过在 impl 之后将 T 声明为泛型类型，Rust 可以识别出 Point 中尖括号内的类型是泛型类型，而不是具体类型。

例如，我们可以只在 Point<f32> 实例上实现方法，而不是在具有任意泛型类型的 Point<T> 实例上实现方法。在清单 10-10 中，我们使用了具体类型 f32，这意味着我们在 impl 之后不声明任何类型。

```rust
impl Point<f32> {
    fn distance_from_origin(&self) -> f32 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}
```

*清单 10-10：一个仅应用于为泛型类型参数 T 指定特定具体类型的结构体的 impl 块*

这段代码意味着类型 Point<f32> 将有一个名为 distance_from_origin 的方法，而其他 T 不是 f32 类型的 Point<T> 实例将不会定义此方法。该方法测量我们的点距离坐标 (0.0, 0.0) 处的点有多远，并使用仅适用于浮点类型的数学运算。

结构体定义中的泛型类型参数并不总是与你在该结构体方法签名中使用的那些相同。例如，清单 10-11 在清单 10-8 中的 Point<T, U> 结构体上定义了 mixup 方法。该方法接受另一个 Point 作为参数，该参数的类型可能不同于我们调用 mixup 的 self Point。该方法创建一个新 Point 实例，其 x 值来自 self Point（类型为 T），y 值来自传入的 Point（类型为 W）。

`src/main.rs`

```rust
struct Point<T, U> {
    x: T,
    y: U,
}

impl<T, U> Point<T, U> {
    fn mixup<V, W>(self, other: Point<V, W>) -> Point<T, W> {
        Point {
            x: self.x,
            y: other.y,
        }
    }
}

fn main() {
    let p1 = Point { x: 5, y: 10.4 };
    let p2 = Point { x: "Hello", y: 'c' };

    let p3 = p1.mixup(p2);
}
```

