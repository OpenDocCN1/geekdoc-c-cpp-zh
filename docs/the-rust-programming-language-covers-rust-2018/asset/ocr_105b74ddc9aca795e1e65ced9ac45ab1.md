```
// --snip--
impl ThreadPool {
    // --snip--
    pub fn execute<F>(&self, f: F)
    where
        F: FnOnce() + Send + 'static
    {
        let job = Box::new(f);
        self.sender.send(Message::NewJob(job)).unwrap();
    }
    // --snip--
}

impl Worker {
    fn new(id: usize, receiver: Arc<Mutex<mpsc::Receiver<Message>>) -> Worker {
        let thread = thread::spawn(move || {
            let message = receiver.lock().unwrap().recv().unwrap();

            match message {
                Message::NewJob(job) => {
                    println!("Worker {} got a job; executing.", id);
                    job.call_box();
                }
                Message::Terminate => {
                    println!("Worker {} was told to terminate.", id);

                    break;
                }
            }
        });

        Worker {
            id,
            thread: Some(thread),
        }
    }
}
```

> *Listing 20-24: Sending and receiving `Message` values and exiting the loop if a `Worker` receives `Message::Terminate`*

To incorporate the `Message` enum, we need to change `Job` to `Message` in two places: the definition of `ThreadPool` **1** and the signature of `Worker::new` **3**. The `execute` method of `ThreadPool` needs to send jobs wrapped in the `Message::NewJob` variant **2**. Then, in `Worker::new` where a `Message` is received