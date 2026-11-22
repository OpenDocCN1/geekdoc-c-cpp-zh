differences by inserting conditional compilation directives, such as C/C++ #ifdefs, throughout their code. For instance, the following code illustrates a logging server that has been implemented using #ifdefs to run on Solaris and Windows NT:

```
#if defined (_WIN32)
#include <windows.h>
#define
typedef unsigned int WIN32;
#endif /* _WIN32 */
// Keep track of number of logging requests.
static int request_count_ = 0;
// Look up the service...
#if defined (_WIN32)
HANDLE REQUEST_REPLY_LOCK;
#else
sigset_t signal_set_;
#endif /* _WIN32 */
// Maximum size of a logging record
enum { MAX_LOGGING_RECORD = 1024; }
// Port number to listen on for requests.
static const int LOGGING_PORT = 10000;
// Entry point that writes logging records...
int main (int argc, char *argv[])
{
    // Entry point that processes logging records...
    static int svc (void)
    {
        // One client connection.
        HANDLE h = INVALID_HANDLE_VALUE;
        // ...
        if (n <= 0) return (-1);
    }
}
```

```
#if defined (_WIN32)
HANDLE REQUEST_REPLY_LOCK;
#else
sigset_t signal_set_;
#endif /* _WIN32 */
// Maximum size of a logging record
enum { MAX_LOGGING_RECORD = 1024; }
// Port number to listen on for requests.
static const int LOGGING_PORT = 10000;
// Main driver function for the server.
int main (int argc, char *argv[])
{
    // Make the server a "daemon" process...
    if (daemon (...) == -1)
    // ...
    // Create a local endpoint of communication.
    Logging_Acceptor logging_acceptor;
    // ...
    // Main server event loop.
    for (;;)
    logging_acceptor.handle_events ();
    // ...
    #if defined (_WIN32)
    Logging_Handler *logging_handler);
    #else
    Logging_Handler *logging_handler);
    #endif
    // ...
    // Spawn a new thread that runs the server
    Logging_Handler *logging_handler =
    new Logging_Handler (LOGGING_PORT);
    // ...
    return 0;
}
```