an asynchronous WriteFile() operation to transfer the file data via the connection (6). The HTTP handler passes an ACT that identifies itself as a completion handler to WriteFile(), so that the proactor can notify it after the asynchronous WriteFile() operation finishes.

+   After the asynchronous WriteFile() operation finishes the operating system inserts a write completion event into the completion port. The proactor uses GetQueuedCompletionStatus() again to dequeue the completion event (7). It uses its associated ACT to demultiplex to the HTTP handler, then dispatches its handle_event() hook method (8) to process the write completion event results. Steps (6) through (8) continue asynchronously until the entire file has been delivered to the Web browser.

Below we illustrate how the HTTP handler in our Web server can be written using the Completion_Handler class defined in the Implementation section.

```
class HTTP_Handler : public Completion_Handler {
// Implements HTTP using asynchronous operations.
```

HTTP_Handler inherits from the 'single-method' dispatch interface variant of the Completion_Handler base class defined in implementation activity 2.3 (228). This design enables the proactor singleton to dispatch its handle_events() hook method when asynchronous ReadFile() and WriteFile() operations finish. The following data members are contained in each HTTP_Handler object:

```
private:
    Cached <Proactor>.
    Proactor *proactor_;
    // Memory-mapped file,
    Mem_Map file_;
    // Socket endpoint, initialized into "async-mode."
    SOCK_Stream *sock_;
    // Hold the HTTP Request while its being processed.
    HTTP_Request request_;
    // Read/write asynchronous socket I/O.
    Async_Stream;
```

The constructor caches a pointer to the proactor used by the HTTP_Handler:

```
public:
    HTTP_Handler (Proactor *proactor);
    : proactor_ (proactor) { }
```