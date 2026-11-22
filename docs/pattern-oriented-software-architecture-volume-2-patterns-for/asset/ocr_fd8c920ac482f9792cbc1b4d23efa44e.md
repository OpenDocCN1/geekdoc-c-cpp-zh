handler's handle_event() method implementation, which
degrades its internal extensibility.

+   Multi-method dispatch interface strategy. A different strategy for
+   implementing the Completion_Handler interface is to define separate
+   hook methods for handling each type of event, such as
+   handle_read(), handle_write(), or handle_accept(). This
+   strategy can be more extensible than the single-method dispatch
+   interface because the demultiplexing is performed by a proactor
+   handler's handle_event() method implementation, rather than by a concrete event handler.

The following C++ abstract base class illustrates a multi-
method interface used by a proactor for network events in our
Windows NT-based Web server example:

```
class Completion_Handler {
public:
  // The <proactor> is cached to allow hook methods to
  // invoke asynchronous operations on <proactor>.
  Completion_Handler (Proactor *proactor):
    proactor_ (proactor) ()

  // Virtual destruction.
  virtual ~Completion_Handler ();

  // The next 3 methods use <Async_Result> to report
  // results of completed asynchronous operation.
  // Dispatched by <proactor> when an asynchronous
  // read operation completes.
  virtual void handle_read
    (HANDLE handle, const Async_Result &result) = 0;
    // DISPATCHED by <proactor> when an asynchronous
    // write operation completes.
  virtual void handle_write
    (HANDLE handle, const Async_Result &result) = 0;
    // DISPATCHED by <proactor> when an asynchronous
    // <accept> operation completes.
  virtual void handle_accept
    (HANDLE handle, const Async_Result &result) = 0;
    // DISPATCHED by <proactor> when a timeout expires.
  virtual void handle_timeout
    (const Time_Value &tv, const void *act) = 0;

  // Returns underlying I/O <HANDLE>.
  virtual HANDLE get_handle () const = 0;
}
```