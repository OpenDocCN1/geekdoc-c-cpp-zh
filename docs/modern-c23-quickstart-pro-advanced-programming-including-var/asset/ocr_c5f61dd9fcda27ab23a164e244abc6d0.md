# Sample Program: Non-blocking I/O with Network Sockets

The previous example dealt with files, but non-blocking I/O is particularly useful in networking, where communication with clients and servers can involve unpredictable delays. Here, we will demonstrate how to use non-blocking I/O with sockets, allowing a server to handle multiple clients simultaneously.

```
#include
#include
#include
#include
#include
#include
#include
int main() {
  // Create a TCP socket
```