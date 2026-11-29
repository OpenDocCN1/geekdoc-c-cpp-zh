

# 默认实现

有时，为 trait 中的某些方法或全部方法提供默认行为会很有用，而不是要求每个类型都实现所有方法。这样，当我们在某个特定类型上实现该 trait 时，就可以保留或覆盖每个方法的默认行为。

示例 10-14 展示了如何为 Summary trait 的 summarize 方法指定一个默认字符串，而不是像示例 10-12 中那样只定义方法签名。

```rust
pub trait Summary {
    fn summarize(&self) -> String {
        String::from("Read more...")
    }
}
```

> 示例 10-14：Summary trait 的定义，其中 summarize 方法有默认实现

若要使用默认实现来总结 NewsArticle 的实例，而不是定义自定义实现，我们可以指定一个空的 impl 块：`impl Summary for NewsArticle {}`。尽管我们不再直接在 NewsArticle 上定义 summarize 方法，但我们提供了默认实现，并指定了 NewsArticle 实现了 Summary trait。因此，我们仍然可以像下面这样在 NewsArticle 的实例上调用 summarize 方法：

```rust
let article = NewsArticle {
    headline: String::from("Penguins win the Stanley Cup Championship!"),
    location: String::from("Pittsburgh, PA, USA"),
    content: String::from("Iceburgh"),
    summary: String::from("The Pittsburgh Penguins once again are the best hockey team in the NHL."),
};

println!("New article available! {}", article.summarize());
```

> 这段代码会打印 New article available! (Read more...)。

为 summarize 创建默认实现并不要求我们对示例 10-13 中 Tweet 上 Summary 的实现做任何更改。原因是覆盖默认实现的语法与实现一个没有默认实现的 trait 方法的语法相同。

默认实现可以调用同一 trait 中的其他方法，即使那些其他方法没有默认实现。通过这种方式，trait 可以提供大量有用的功能，而只要求实现者指定其中一小部分。例如，我们可以定义 Summary trait 包含一个必须实现的 summarize_author 方法，然后定义一个 summarize 方法，它有默认实现，会调用 summarize_author 方法：

```rust
pub trait Summary {
    fn summarize_author(&self) -> String;

    fn summarize(&self) -> String {
        format!("(Read more from {...})", self.summarize_author())
    }
}
```

要使用这个版本的 Summary，我们在为某个类型实现该 trait 时只需定义 summarize_author：

```rust
impl Summary for Tweet {
    fn summarize_author(&self) -> String {
        format!("@{}", self.username)
    }
}
```

定义 summarize_author 之后，我们就可以在 Tweet 结构体的实例上调用 summarize，而 summarize 的默认实现会调用我们提供的 summarize_author 定义。由于我们实现了 summarize_author，Summary trait 就给了我们 summarize 方法的行为，而不需要我们编写更多代码。

```rust
let tweet = Tweet {
    username: String::from("horse_ebooks"),
    content: String::from("of course, as you probably already know, people"),
    reply: false,
    retweet: false,
};

println!("1 new tweet: {}", tweet.summarize());
```

这段代码会打印 1 new tweet: (Read more from @horse_ebooks...)。注意，无法从同一方法的覆盖实现中调用默认实现。

# 将 trait 用作参数

现在你已经知道如何定义和实现 trait 了，我们可以探讨如何使用 trait 来定义接受多种不同类型的函数。

例如，在示例 10-13 中，我们在 NewsArticle 和 Tweet 类型上实现了 Summary trait。我们可以定义一个 notify 函数，在其 item 参数上调用 summarize 方法，该参数是某个实现了 Summary trait 的类型。为此，我们可以使用 impl Trait 语法，如下所示：

```rust
pub fn notify(item: impl Summary) {
    println!("Breaking news! {}", item.summarize());
}
```

对于 item 参数，我们指定的是 `impl` 关键字和 trait 名称，而不是具体类型。该参数接受任何实现了指定 trait 的类型。在 `notify` 的函数体中，我们可以调用 `item` 上任何来自 `Summary` trait 的方法，例如 `summarize`。我们可以调用 `notify` 并传入任何 `NewsArticle` 或 `Tweet` 的实例。用任何其他类型（例如 `String` 或 `i32`）调用该函数的代码将无法编译，因为这些类型没有实现 `Summary`。

# trait 约束语法

`impl Trait` 语法适用于简单的情况，但它实际上是更长形式的语法糖，这种形式称为 *trait 约束*；它看起来像这样：

```rust
pub fn notify<T: Summary>(item: T) {
    println!("Breaking news! {}", item.summarize());
}
```

这种较长的形式与上一节中的示例等价，但更为冗长。我们把 trait 约束放在泛型类型参数声明之后，用冒号引出并放在尖括号内。

`impl Trait` 语法很方便，在简单情况下能让代码更简洁。trait 约束语法在其他情况下可以表达更复杂的内容。例如，我们可以有两个实现了 `Summary` 的参数。使用 `impl Trait` 语法看起来像这样：

```rust
pub fn notify(item: impl Summary, item2: impl Summary) {
```

如果我们希望这个函数允许 `item1` 和 `item2` 具有不同的类型，使用 `impl Trait` 是合适的（只要两种类型都实现了 `Summary`）。如果我们想强制两个参数具有相同的类型，那只能用 trait 约束来表达，如下所示：

```rust
pub fn notify<T: Summary>(item1: T, item2: T) {
```

将泛型类型 `T` 指定为 `item1` 和 `item2` 参数的类型，会约束该函数，使得作为 `item1` 和 `item2` 实参传入的值的具体类型必须相同。

# 使用 + 语法指定多个 trait 约束

我们还可以指定多个 trait 约束。假设我们希望 `notify` 除了使用 `summarize` 方法外，还要对 `item` 使用显示格式化：我们在 `notify` 的定义中指定 `item` 必须同时实现 `Display` 和 `Summary`。我们可以使用 `+` 语法来实现：

```rust
pub fn notify(item: impl Summary + Display) {
```

`+` 语法在泛型类型上的 trait 约束中同样有效：

```rust
pub fn notify<T: Summary + Display>(item: T) {
```

指定这两个 trait 约束后，notify 的函数体就可以调用 summarize，并使用 {} 来格式化 item。

### 使用 where 子句让 trait 约束更清晰

使用过多的 trait 约束有其缺点。每个泛型都有自己的 trait 约束，因此具有多个泛型类型参数的函数可能会在函数名和参数列表之间包含大量 trait 约束信息，使函数签名难以阅读。因此，Rust 提供了另一种语法，可以在函数签名之后的 where 子句中指定 trait 约束。所以，与其这样写：

```rust
fn some_function<T: Display + Clone, U: Clone + Debug>(t: T, u: U) -> i32 {
```

我们可以使用 where 子句，如下所示：

```rust
fn some_function<T, U>(t: T, u: U) -> i32
    where T: Display + Clone,
          U: Clone + Debug
{
```

这个函数的签名不那么杂乱：函数名、参数列表和返回类型靠得很近，类似于没有大量 trait 约束的函数。

### 返回实现了 trait 的类型

我们还可以在返回位置使用 impl Trait 语法，返回某个实现了 trait 的类型的值，如下所示：

```rust
fn returns_summarizable() -> impl Summary {
    Tweet {
        username: String::from("horse_ebooks"),
        content: String::from("of course, as you probably already know, people"),
        reply: false,
        retweet: false,
    }
}
```

通过在返回类型中使用 impl Summary，我们指定 returns_summarizable 函数返回某个实现了 Summary trait 的类型，而无需指明具体类型。在这种情况下，returns_summarizable 返回一个 Tweet，但调用该函数的代码并不知道这一点。

返回一个仅由其实现的 trait 来指定的类型的能力，在闭包和迭代器的上下文中尤其有用，我们将在第 13 章介绍这些内容。闭包和迭代器会创建只有编译器才知道的类型，或者非常长、难以指定的类型。impl Trait 语法让你可以简洁地指定函数返回某个实现了 Iterator trait 的类型，而无需写出一个非常长的类型。

