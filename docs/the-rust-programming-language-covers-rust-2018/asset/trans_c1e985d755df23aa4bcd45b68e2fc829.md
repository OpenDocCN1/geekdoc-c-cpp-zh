

```rust
pub fn eat_at_restaurant() {
    // Absolute path
    crate::front_of_house::hosting::add_to_waitlist();

    // Relative path
    front_of_house::hosting::add_to_waitlist();
}
```

清单 7-5：将 hosting 模块声明为 pub，以便从 eat_at_restaurant 中使用它

不幸的是，清单 7-5 中的代码仍然会导致错误，如清单 7-6 所示。

```console
$ cargo build
   Compiling restaurant v0.1.0 (file:///projects/restaurant)
error[E0603]: function `add_to_waitlist` is private
  --> src/lib.rs:9:37
   |
9  |     crate::front_of_house::hosting::add_to_waitlist();
   |                                     ^^^^^^^^^^^^^^^^^ private function

error[E0603]: function `add_to_waitlist` is private
  --> src/lib.rs:12:30
   |
12 |     front_of_house::hosting::add_to_waitlist();
   |                              ^^^^^^^^^^^^^^^^^ private function
```

清单 7-6：构建清单 7-5 中的代码时产生的编译器错误

发生了什么？在 mod hosting 前添加 pub 关键字会使该模块变为公有。经过此更改，如果我们能访问 front_of_house，就能访问 hosting。但 hosting 的内容仍然是私有的；将模块设为公有并不会使其内容变为公有。模块上的 pub 关键字只允许其祖先模块中的代码引用它。

清单 7-6 中的错误指出 add_to_waitlist 函数是私有的。隐私规则同样适用于结构体、枚举、函数和方法，以及模块。

让我们也通过在 add_to_waitlist 函数定义前添加 pub 关键字来将其设为公有，如清单 7-7 所示。

src/lib.rs

```rust
mod front_of_house {
    pub mod hosting {
        pub fn add_to_waitlist() {}
    }
}

pub fn eat_at_restaurant() {
    // Absolute path
    crate::front_of_house::hosting::add_to_waitlist();

    // Relative path
    front_of_house::hosting::add_to_waitlist();
}
```

*清单 7-7：为 mod hosting 和 fn add_to_waitlist 添加 pub 关键字，使我们能够从 eat_at_restaurant 调用该函数*

现在代码可以编译了！让我们看看绝对路径和相对路径，并再次确认为什么添加 pub 关键字后，我们就能根据隐私规则在 add_to_waitlist 中使用这些路径。

在绝对路径中，我们从 crate 开始，它是我们 crate 模块树的根。然后，front_of_house 模块定义在 crate 根中。front_of_house 模块不是公有的，但由于 eat_at_restaurant 函数与 front_of_house 定义在同一个模块中（也就是说，eat_at_restaurant 和 front_of_house 是兄弟），我们可以从 eat_at_restaurant 引用 front_of_house。接下来是标记为 pub 的 hosting 模块。我们可以访问 hosting 的父模块，因此可以访问 hosting。最后，add_to_waitlist 函数标记为 pub，并且我们可以访问其父模块，所以此函数调用有效！

在相对路径中，除了第一步外，逻辑与绝对路径相同：路径不是从 crate 根开始，而是从 front_of_house 开始。front_of_house 模块定义在与 eat_at_restaurant 相同的模块内，因此从定义 eat_at_restaurant 的模块开始的相对路径有效。然后，由于 hosting 和 add_to_waitlist 标记为 pub，路径的其余部分有效，并且此函数调用有效！

### 使用 super 开始相对路径

我们还可以通过在路径开头使用 super 来构造从父模块开始的相对路径。这类似于以 .. 语法开始文件系统路径。我们为什么要这样做呢？

考虑清单 7-8 中的代码，它模拟了厨师修正错误订单并亲自将其送给顾客的情况。fix_incorrect_order 函数通过指定以 super 开头的 serve_order 路径来调用 serve_order 函数。

`src/lib.rs`

```rust
fn serve_order() {}

mod back_of_house {
    fn fix_incorrect_order() {
        cook_order();
        super::serve_order();
    }

    fn cook_order() {}
}
```

*清单 7-8：使用以 super 开头的相对路径调用函数*

fix_incorrect_order 函数位于 back_of_house 模块中，因此我们可以使用 super 转到 back_of_house 的父模块，在此例中就是 crate，即根。从那里，我们查找 serve_order 并找到它。成功！我们认为，如果我们决定重组 crate 的模块树，back_of_house 模块和 serve_order 函数很可能会保持彼此之间的关系并一起移动。因此，我们使用 super，这样如果这段代码将来被移动到不同的模块，我们需要更新代码的地方就会更少。

### 将结构体和枚举设为公有

我们也可以使用 pub 将结构体和枚举指定为公有，但还有一些额外的细节。如果我们在结构体定义前使用 pub，会使该结构体变为公有，但该结构体的字段仍然是私有的。我们可以逐个地决定将每个字段设为公有还是不设为公有。在清单 7-9 中，我们定义了一个公有的 back_of_house::Breakfast 结构体，其中有一个公有的 toast 字段和一个私有的 seasonal_fruit 字段。这模拟了餐厅中的情况：顾客可以选择随餐提供的面包类型，但厨师会根据当季和库存情况决定哪种水果随餐提供。可用的水果变化很快，因此顾客无法选择水果，甚至无法看到他们将得到哪种水果。

`src/lib.rs`

```rust
mod back_of_house {
    pub struct Breakfast {
        pub toast: String,
        seasonal_fruit: String,
    }

    impl Breakfast {
        pub fn summer(toast: &str) -> Breakfast {
            Breakfast {
                toast: String::from(toast),
                seasonal_fruit: String::from("peaches"),
            }
        }
    }
}

pub fn eat_at_restaurant() {
    // Order a breakfast in the summer with Rye toast
    let mut meal = back_of_house::Breakfast::summer("Rye");
    // Change our mind about what bread we'd like
    meal.toast = String::from("Wheat");
    println!("I'd like {} toast please", meal.toast);

    // The next line won't compile if we uncomment it; we're not allowed
    // to see or modify the seasonal fruit that comes with the meal
    // meal.seasonal_fruit = String::from("blueberries");
}
```

*清单 7-9：一个具有一些公有字段和一些私有字段的结构体*

由于 back_of_house::Breakfast 结构体中的 toast 字段是公有的，在 eat_at_restaurant 中我们可以使用点表示法写入和读取 toast 字段。注意，我们不能在 eat_at_restaurant 中使用 seasonal_fruit 字段，因为 seasonal_fruit 是私有的。尝试取消注释修改 seasonal_fruit 字段值的行，看看会得到什么错误！

此外，请注意，由于 back_of_house::Breakfast 有一个私有字段，该结构体需要提供一个构造 Breakfast 实例的公有关联函数（我们在这里将其命名为 summer）。如果 Breakfast 没有这样的函数，我们就无法在 eat_at_restaurant 中创建 Breakfast 实例，因为我们无法在 eat_at_restaurant 中设置私有 seasonal_fruit 字段的值。

相比之下，如果我们将枚举设为公有，则其所有变体都会变为公有。我们只需在 enum 关键字前使用 pub，如清单 7-10 所示。

```rust
// src/lib.rs
mod back_of_house {
    pub enum Appetizer {
        Soup,
        Salad,
    }
}

pub fn eat_at_restaurant() {
    let order1 = back_of_house::Appetizer::Soup;
    let order2 = back_of_house::Appetizer::Salad;
}
```

由于我们将 Appetizer 枚举设为公有，我们可以在 eat_at_restaurant 中使用 Soup 和 Salad 变体。除非枚举的变体是公有的，否则枚举不太有用；如果每种情况下都必须用 pub 标注所有枚举变体，那会很烦人，因此枚举变体的默认是公有的。结构体通常在其字段不是公有的情况下也很有用，因此结构体字段遵循默认一切为私有、除非用 pub 标注的通用规则。

还有一个涉及 pub 的情况我们尚未涵盖，那就是我们最后一个模块系统特性：use 关键字。我们将先单独介绍 use，然后展示如何组合 pub 和 use。

### 使用 use 关键字将路径引入作用域

到目前为止，我们用于调用函数的路径似乎不方便地冗长且重复。例如，在清单 7-7 中，无论我们选择到 add_to_waitlist 函数的绝对路径还是相对路径，每次我们想调用 add_to_waitlist 时都必须同时指定 front_of_house 和 hosting。幸运的是，有一种方法可以简化这个过程。我们可以使用 use 关键字将路径引入作用域一次，然后像调用本地项一样调用该路径中的项。

