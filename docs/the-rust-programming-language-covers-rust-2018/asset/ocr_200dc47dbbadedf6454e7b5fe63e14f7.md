```
use crate::List::{Cons, Nil};

fn main() {
    let list = Cons(1,
        Box::new(Cons(2,
            Box::new(Cons(3,
                Box::new(Nil))))));
}
```

Listing 15-5: Definition of List that uses Box<T> in order to have a known size

The Cons variant will need the size of an 132 plus the space to store the box's pointer data. The Nil variant stores no values, so it needs less space than the Cons variant. We now know that any List value will take up the size of an 132 plus the size of a box's pointer data. By using a box, we've broken the infinite, recursive chain, so the compiler can figure out the size it needs to store a List value. Figure 15-2 shows what the Cons variant looks like now.

![](bbox=[0.75, 0.25, 0.95, 0.35])

Boxes provide only the indirection and heap allocation; they don't have any other special capabilities, like those we'll see with the other smart pointer types. They also don't have any performance overhead that these special capabilities incur, so they can be useful in cases like the cons list where the indirection is the only feature we need. We'll look at more use cases for boxes in Chapter 17, too.

The Box<T> type is a smart pointer because it implements the Deref trait, which allows Box<T> values to be treated like references. When a Box<T> value goes out of scope, the heap data that the box is pointing to is cleaned up as well because of the Drop trait implementation. Let's explore these two traits in more detail. These two traits will be even more important to the functionality provided by the other smart pointer types we'll discuss in the rest of this chapter.

# ### Treating Smart Pointers Like Regular References with the Deref Trait

Implementing the Deref trait allows you to customize the behavior of the dereference operator, * (as opposed to the multiplication or glob operator). By implementing Deref in such a way that a smart pointer can be treated like a regular reference, you can write code that operates on references and use that code with smart pointers too.

Let's first look at how the dereference operator works with regular references. Then we'll try to define a custom type that behaves like Box<T>, and see why the dereference operator doesn't work like a reference on our newly defined type. We'll explore how implementing the Deref trait makes it possible for smart pointers to work in a similar way as references. Then we'll look at Rust's deref coercion feature and how it lets us work with either references or smart pointers.