

## 从其他语言调用 Rust 函数

我们还可以使用 extern 来创建一个接口，允许其他语言调用 Rust 函数。与使用 extern 块不同，我们在 fn 关键字之前添加 extern 关键字并指定要使用的 ABI。我们还需要添加 #[no_mangle] 注解，告诉 Rust 编译器不要对该函数的名称进行修饰。修饰是指编译器将我们给函数的名称更改为另一个名称，该名称包含编译过程其他部分所需的更多信息，但可读性较低。每种编程语言编译器对名称的修饰方式略有不同，因此为了让 Rust 函数能被其他语言调用，我们必须禁用 Rust 编译器的名称修饰。

```rust
#[no_mangle]
pub extern "C" fn call_from_c() {
    println!("Just called a Rust function from C!");
}
```

这种 extern 用法不需要 unsafe。

### 访问或修改可变静态变量

到目前为止，我们还没有讨论过 *全局变量*，Rust 确实支持全局变量，但它们可能与 Rust 的所有权规则产生问题。如果两个线程访问同一个可变全局变量，可能会导致数据竞争。

在 Rust 中，全局变量称为 *静态变量*。清单 19-9 展示了一个以字符串切片作为值的静态变量的声明和使用示例。

```rust
src/main.rs

static HELLO_WORLD: &str = "Hello, world!";

fn main() {
    println!("name is: {}", HELLO_WORLD);
}
```

> *清单 19-9：定义和使用不可变静态变量*

静态变量与常量类似，我们在第 34 页的“变量与常量的区别”中讨论过。按照惯例，静态变量的名称采用 SCREAMING_SNAKE_CASE，并且我们 *必须* 注明变量的类型，在本示例中为 &'static str。静态变量只能存储具有 'static 生命周期的引用，这意味着 Rust 编译器可以推断出生命周期；我们不需要显式注明。访问不可变静态变量是安全的。

常量和不可变静态变量看起来可能相似，但一个微妙的区别是，静态变量中的值在内存中具有固定地址。使用该值将始终访问相同的数据。另一方面，常量在每次使用时都允许复制其数据。

常量与静态变量之间的另一个区别是，静态变量可以是可变的。访问和修改可变静态变量是 *unsafe* 的。清单 19-10 展示了如何声明、访问和修改名为 `COUNTER` 的可变静态变量。

```rust
src/main.rs

static mut COUNTER: u32 = 0;

fn add_to_count(inc: u32) {
    unsafe {
        COUNTER += inc;
    }
}

fn main() {
    add_to_count(3);

    unsafe {
        println!("COUNTER: {}", COUNTER);
    }
}
```

> *清单 19-10：读取或写入可变静态变量是 unsafe 的。*

与普通变量一样，我们使用 `mut` 关键字指定可变性。任何读取或写入 `COUNTER` 的代码都必须位于 `unsafe` 块中。此代码按预期编译并打印 COUNTER: 3，因为它是单线程的。如果多个线程访问 `COUNTER`，可能会导致数据竞争。

对于全局可访问的可变数据，很难确保没有数据竞争，这就是为什么 Rust 认为可变静态变量是 *unsafe* 的。在可能的情况下，最好使用第 16 章中讨论的并发技术和线程安全智能指针，以便编译器检查不同线程访问的数据是否安全。

### 实现 unsafe trait

仅与 `unsafe` 一起使用的最后一个操作是实现 unsafe trait。当 trait 的至少一个方法具有编译器无法验证的不变量时，该 trait 是 *unsafe* 的。我们可以通过在 `trait` 之前添加 `unsafe` 关键字，并将 trait 的实现也标记为 `unsafe` 来声明 trait 是 *unsafe* 的，如清单 19-11 所示。

```rust
unsafe trait Foo {
    // methods go here
}

unsafe impl Foo for i32 {
    // method implementations go here
}
```

> *清单 19-11：定义和实现 unsafe trait*

通过使用 `unsafe impl`，我们承诺将维护编译器无法验证的不变量。

例如，回顾我们在第 368 页的“使用 Sync 和 Send trait 实现可扩展并发”中讨论的 `Sync` 和 `Send` 标记 trait：如果我们的类型完全由 `Send` 或 `Sync` 类型组成，编译器会自动实现这些 trait。如果我们实现一个包含不是 `Send` 或 `Sync` 的类型（如原始指针）的类型，并希望将该类型标记为 `Send` 或 `Sync`，则必须使用 `unsafe`。Rust 无法验证我们的类型是否遵守可以安全跨线程发送或从多个线程访问的保证；因此，我们需要手动执行这些检查，并使用 `unsafe` 进行标记。

### 何时使用 unsafe 代码

使用 `unsafe` 来执行刚才讨论的四个操作（超能力）之一并不是错误的，甚至不会被不齿。但是，编写正确的 unsafe 代码更棘手，因为编译器无法帮助维护内存安全。当你有理由使用 `unsafe` 代码时，可以使用它，并且显式的 `unsafe` 注解使得在出现问题时更容易追踪问题根源。

### 高级 trait

我们在第 182 页的“trait：定义共享行为”中首次介绍了 trait，但与生命周期一样，我们没有讨论更高级的细节。现在你对 Rust 了解更多，我们可以深入探讨细节了。

### 在 trait 定义中使用关联类型指定占位符类型

关联类型将类型占位符与 trait 关联，使得 trait 方法定义可以在其签名中使用这些占位符类型。trait 的实现者将为特定实现指定要用于此类型位置的具体类型。这样，我们可以定义一个使用某些类型的 trait，而无需在实现 trait 之前确切知道这些类型是什么。

我们将本章中大多数高级特性描述为很少需要。关联类型介于两者之间：它们比本书其余部分解释的特性使用得少，但比本章讨论的许多其他特性使用得多。

标准库提供的带有关联类型的 trait 的一个示例是 `Iterator` trait。关联类型名为 `Item`，代表实现 `Iterator` trait 的类型正在迭代的值的类型。在第 277 页的“`Iterator` trait 和 `next` 方法”中，我们提到 `Iterator` trait 的定义如清单 19-12 所示。

```rust
pub trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;
}
```

清单 19-12：带有关联类型 Item 的 Iterator trait 的定义

类型 Item 是一个占位符类型，next 方法的定义显示它将返回类型为 Option<Self::Item> 的值。Iterator trait 的实现者将为 Item 指定具体类型，next 方法将返回一个包含该具体类型值的 Option。

关联类型可能看起来与泛型相似，因为后者允许我们定义函数而无需指定它可以处理什么类型。那么为什么要使用关联类型呢？

让我们通过第 13 章中在 Counter 结构体上实现 Iterator trait 的示例来考察这两个概念之间的区别。在第 282 页的清单 13-21 中，我们指定 Item 类型为 u32：

```rust
impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        // --snip--
```

这种语法看起来与泛型类似。那么为什么不直接使用泛型定义 Iterator trait，如清单 19-13 所示？

```rust
pub trait Iterator<T> {
    fn next(&mut self) -> Option<T>;
}
```

清单 19-13：使用泛型的 Iterator trait 假设定义

区别在于，当使用泛型时，如清单 19-13 所示，我们必须在每个实现中注明类型；因为我们也可以为 Counter 或任何其他类型实现 Iterator<String>，因此我们可以为 Counter 拥有多个 Iterator 实现。换句话说，当 trait 具有泛型参数时，它可以针对同一类型实现多次，每次更改泛型类型参数的具体类型。当我们在 Counter 上使用 next 方法时，我们将不得不提供类型注解以指示我们想要使用哪个 Iterator 实现。

使用关联类型时，我们不需要注明类型，因为我们不能在同一类型上多次实现 trait。在使用关联类型定义的清单 19-12 中，我们只能选择 Item 的类型一次，因为只能有一个 impl Iterator for Counter。我们不必在每次在 Counter 上调用 next 时都指定我们想要 u32 值的迭代器。

