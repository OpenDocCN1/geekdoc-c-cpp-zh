```
// Accept a connection and initialize the <stream>.
void accept (SOCK_Stream &s) {
 s.set_handle (accept_handle_ (0, 0));
}
private:
 SOCKET handle_; // Socket handle factory.
};
```

Note how the constructor for the SOCK_Acceptor applies the strategy discussed in implementation activity 2.2 (55) to ensure that the low-level socket(), bind(), and listen() functions are always called together and in the correct order.

A complete set of Socket [Sch97] wrapper facades would also include a SOCK_Connector that encapsulates the logic for establishing connections actively. The SOCK_Acceptor and SOCK_Connector classes are concrete IPC mechanisms that can be used to instantiate the generic acceptor and connector classes described in the Acceptor-Connector pattern (285) to perform connection establishment.

Thread wrapper facade. Our final wrapper facade encapsulates operating system threading APIs that are available on different operating system platforms, including Solaris threads, POSIX Pthreads, and Win32 threads. These APIs exhibit subtle syntactic and semantic differences. For example, Solaris and POSIX threads can be spawned in 'detached' mode, whereas Win32 threads cannot. It is possible, however, to provide a Thread_Manager wrapper facade that encapsulates these differences in a uniform manner. The Thread_Manager wrapper facade below, which is a Singleton [GoF95], illustrates the spawn method implemented for Solaris threads:

```
class Thread_Manager {
public:
 // Singleton access point.
 Thread_Manager *instance ();

 // Spawn a thread.
 void spawn (void *(*entry_point_function) (void *),
 void *arg = 0, long flags = 0,
 long stack_size = 0,
 void **stack_pointer = 0,
 thread_t *t_id = 0) {
 thread_t t;
 if (t_id == 0)
 t_id = &t;
```