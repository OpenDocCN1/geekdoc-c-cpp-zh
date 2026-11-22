```
// Set/get the underlying SOCKET handle.
void set_handle (SOCKET h) { handle_ = h; }
SOCKET get_handle () const { return handle_; }

// Regular I/O operations.
ssize_t recv (void *buf, size_t len, int flags);
ssize_t send (const char *buf, size_t len, int flags);

// I/O operations for "short" receives and sends.
ssize_t recv_n (char *buf, size_t len, int flags);
ssize_t send_n (const char *buf, size_t len,
int flags);

// ... other methods omitted.

private:
// Socket handle for exchanging socket data.
SOCKET handle_;
};
```

As discussed in implementation activity 2.3 (55), this class leverages the semantics of C++ destructors to ensure that a socket handle is closed automatically when a SOCK_Stream object goes out of scope. In addition, the send_n () and recv_n () methods can handle networking idiosyncrasies, for example 'short' send and receive operations.

SOCK_Stream objects can be created via a connection factory, called SOCK_Acceptor, which encapsulates passive establishment of Socket connections. The SOCK_Acceptor constructor initializes the passive-mode acceptor socket to listen at the sock_addr address. The SOCK_Acceptor::accept () method is a factory that initializes the SOCK_Stream parameter with a socket handle to a new connection:

```
class SOCK_Acceptor {
public:
// Initialize a passive-mode acceptor socket.
SOCK_Acceptor (const INET_Addr &addr) {
// Create a local endpoint of communication.
handle_ = socket (PF_INET, SOCK_STREAM, 0);
// Associate address with endpoint.
bind (handle_, addr.addr (), addr.size ());
// Make endpoint listen for connections.
listen (handle_, 5);
};

// A second method to initialize a passive-mode
// acceptor socket, analogously to the constructor.
void open (const INET_Addr &sock_addr) { /* ... */ };
```