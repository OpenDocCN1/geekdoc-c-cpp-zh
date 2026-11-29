We’ve added some documentation for our `ThreadPool` with doc com-ments. Note that we followed good documentation practices by adding a section that calls out the situations in which our function can panic **1**, as discussed in Chapter 14. Try running `cargo doc --open` and clicking the `ThreadPool` struct to see that the generated docs for `new` look nice!

Instead of adding the `assert!` macro as we’ve done here **2**, we could make `new` return a `Result` as we did with `Config::new` in the *I/O* project in Listing 12-9 on page 245. But we’ve decided in this case that trying to create a thread pool without any threads should be an unrecoverable error. If you’re feeling ambitious, try to write a version of `new` with the following signature to compare both versions:

```
pub fn new(size: usize) -> Result<ThreadPool, PoolCreationError> {
```

# ### Creating Space to Store the Threads

Now that we have a way to know we have a valid number of threads to store in the pool, we can create those threads and store them in the `ThreadPool` struct before returning it. But how do we “store” a thread? Let’s take another look at the thread::spawn signature:

```
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static
```

The `spawn` function returns a `JoinHandle<T>`, where `T` is the type that the closure returns. Let’s try using `JoinHandle` too and see what happens. In our case, the closures we’re passing to the thread pool will handle the connec-tion and not return anything, so `T` will be the unit type `()`.

The code in Listing 20-14 will compile but doesn’t create any threads yet. We’ve changed the definition of `ThreadPool` to hold a vector of `thread::JoinHandle<()>` instances, initialized the vector with a capacity of `size`, set up a `for` loop that will run some code to create the threads, and returned a `ThreadPool` instance containing them.

```
src/lib.rs
**1** `use std::thread;`

`pub struct ThreadPool {`
**2** `    threads: Vec<thread::JoinHandle<()>>,`
`}`

`impl ThreadPool {`
`    // --snip--`
`    pub fn new(size: usize) -> ThreadPool {`
`        assert!(size > 0);`

**3** `        let mut threads = Vec::with_capacity(size);`

`        for _ in 0..size {`
`            // create some threads and store them in the vector`
```