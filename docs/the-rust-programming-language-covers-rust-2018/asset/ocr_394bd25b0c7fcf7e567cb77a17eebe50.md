```
--> src/bin/main.rs:13:16
13 |     let pool = ThreadPool::new(4);
   |        ^^^^^^^^^^^^^^^ function or associated item not found in
   | `hello::ThreadPool`
```

This error indicates that next we need to create an associated function named `new` for `ThreadPool`. We also know that `new` needs to have one parameter that can accept `4` as an argument and should return a `ThreadPool` instance. Let’s implement the simplest `new` function that will have those characteristics:

```
pub struct ThreadPool {

impl ThreadPool {
    pub fn new(size: usize) -> ThreadPool {
        ThreadPool
    }
}
```

We chose `usize` as the type of the size parameter, because we know that a negative number of threads doesn’t make any sense. We also know we’ll use this `4` as the number of elements in a collection of threads, which is what the `usize` type is for, as discussed in “Integer Types” on page 36.

Let’s check the code again:

```
$ cargo check
   Compiling hello v0.1.0 (file:///projects/hello)
warning: unused variable: `size`
 --> src/lib.rs:4:16
4 |     pub fn new(size: usize) -> ThreadPool {
  |                ^^^^
= note: `#[warn(unused_variables)]` on by default
= note: to avoid this warning, consider using `_size` instead

error[E0599]: no method named `execute` found for type `hello::ThreadPool` in
 the current scope
 --> src/bin/main.rs:18:14
18 |         pool.execute(|| {
   |                ^^^^^^^
```

Now we get a warning and an error. Ignoring the warning for a moment, the error occurs because we don’t have an `execute` method on `ThreadPool`. Recall from “Creating a Similar Interface for a Finite Number of Threads” on page 470 that we decided our thread pool should have an interface similar to `thread::spawn`. In addition, we’ll implement the `execute` function so it takes the closure it’s given and gives it to an idle thread in the pool to run.

We’ll define the `execute` method on `ThreadPool` to take a closure as a parameter. Recall from “Storing Closures Using Generic Parameters and