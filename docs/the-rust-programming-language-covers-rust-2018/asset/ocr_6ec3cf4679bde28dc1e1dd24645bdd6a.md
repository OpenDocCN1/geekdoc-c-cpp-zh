```
// --snip--

impl ThreadPool {
    // --snip--
    pub fn new(size: usize) -> ThreadPool {
        assert!(size > 0);

        let (sender, receiver) = mpsc::channel();

        ① let receiver = Arc::new(Mutex::new(receiver));

        let mut workers = Vec::with_capacity(size);

        for id in 0..size {
            workers.push(Worker::new(id, Arc::clone(&receiver)②));
        }

        ThreadPool {
            workers,
            sender,
        }
    } // --snip--

} // --snip--

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Job>>>) -> Worker {
        // --snip--
    }
}
```

# Listing 20-18: Sharing the receiving end of the channel among the workers using Arc and Mutex

In ThreadPool::new, we put the receiving end of the channel in an Arc and a Mutex ①. For each new worker, we clone the Arc to bump the reference count so the workers can share ownership of the receiving end ②. With these changes, the code compiles! We're getting there!

# Implementing the execute Method

Let's finally implement the execute method on ThreadPool. We'll also change Job from a struct to a type alias for a trait object that holds the type of closure that executes receives. As discussed in “Creating Type Synonyms with Type Aliases” on page 438, type aliases allow us to make long types shorter. Look at Listing 20-19.

```
// --snip--

type Job = Box<FnOnce() + Send + 'static>;

impl ThreadPool {
    // --snip--
```