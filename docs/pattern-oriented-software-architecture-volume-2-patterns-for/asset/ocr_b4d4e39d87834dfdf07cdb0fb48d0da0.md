A concrete completion handler, such as an HTTP handler, can pass itself to open(), together with the handle on which the Async_Stream::async_read() and async_write() methods are invoked:

```
void Async_Stream::open (Completion_Handler *handler,
                         HANDLE handle,
                         Proactor *proactor) {
  completion_handler_ = handler;
  handle_ = handle;
  proactor_ = proactor;

  // Associate handle with <proactor>'s completion
  // port, as shown in implementation activity 4.
  proactor_->register_handle (handle);
}
```

To illustrate the use of asynchronous completion tokens (ACTs), consider the following implementation of the Async_Stream::async_read() method. It uses the Win32 ReadFile() function to read up to n_bytes asynchronously and store them in its buf parameter:

```
void Async_Stream::read (void *buf, u_long n_bytes) {
  u_long bytes_read;

  OVERLAPPED *act = new // Create the ACT.
    Async_Stream_Read_Result (completion_handler_);

  ReadFile (handle_, buf, n_bytes, &bytes_read, act);
}
```

The ACT passed as a pointer to ReadFile() is a dynamically allocated instance of the Async_Stream_Read_Result class below:

```
class Async_Stream_Read_Result : public Async_Result {
public:
  // Constructor caches the completion handler.
  Async_Stream_Read_Result (
    Completion_Handler *completion_handler) :
    completion_handler_ (completion_handler) { }

  // Adapter that dispatches the <handle_event>
  // hook method on cached completion handler.
  virtual void complete ();

private:
  // Cache a pointer to a completion handler.
  Completion_Handler *completion_handler_;
};
```

This class plays the role of an ACT and an adapter [GoF95]. It inherits from Async_Result, which itself inherits from the Win32