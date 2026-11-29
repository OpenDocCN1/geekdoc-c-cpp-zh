Listing 15-14 shows a CustomSmartPointer struct whose only custom functionality is that it will print Dropping CustomSmartPointer! when the instance goes out of scope. This example demonstrates when Rust runs the drop function.

```
~~~rust
// src/main.rs
struct CustomSmartPointer {
    data: String,
}

❶ impl Drop for CustomSmartPointer {
    fn drop(&mut self) {
❷         println!("Dropping CustomSmartPointer with data `{}`!", self.data);
    }
}

fn main() {
❸     let c = CustomSmartPointer { data: String::from("my stuff") };
❹     let d = CustomSmartPointer { data: String::from("other stuff") };
❺     println!("CustomSmartPointers created.");
❻ }
~~~
```

*Listing 15-14: A CustomSmartPointer struct that implements the Drop trait where we would put our cleanup code*

The Drop trait is included in the prelude, so we don’t need to bring it into scope. We implement the Drop trait on CustomSmartPointer ❶ and provide an implementation for the drop method that calls println! ❷. The body of the drop function is where you would place any logic that you wanted to run when an instance of your type goes out of scope. We’re printing some text here to demonstrate when Rust will call drop.

In main, we create two instances of CustomSmartPointer ❸ and ❹ and then print CustomSmartPointers created. ❺. At the end of main ❻, our instances of CustomSmartPointer will go out of scope, and Rust will call the code we put in the drop method ❷, printing our final message. Note that we didn’t need to call the drop method explicitly.

When we run this program, we’ll see the following output:

```
~~~text
CustomSmartPointers created.
Dropping CustomSmartPointer with data `other stuff`!
Dropping CustomSmartPointer with data `my stuff`!
~~~
```

Rust automatically called drop for us when our instances went out of scope, calling the code we specified. Variables are dropped in the reverse order of their creation, so d was dropped before c. This example gives you a visual guide to how the drop method works; usually you would specify the cleanup code that your type needs to run rather than a print message.