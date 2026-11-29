that simply echoes back any messages it receives to the client that sent the message. The code shown in the following is a standard implementation using the BSD Sockets API as supported by Zephyr RTOS. Essentially it creates and initializes a socket, binds the socket, and waits for connections.

For each connection, it extracts the sent data and sends it back to the client. The following code shows the implementation used in the example, here. At the start of the function, the code polls (waits) till a connection is established with the access point and DHCP assigns an IP address to the board.

```
void UDP_Server(void) {
    int udpServerSocket;
    struct sockaddr_in bindingAddress;
    int bindingResult;
    struct sockaddr_in clientAddress;
    socklen_t clientAddressLength;
    int receivedBytes;
    int sentBytes = 0;
    uint8_t *pTransmitterBuffer;
    // Poll intermittently till a DHCP IP address is
    // assigned to the board
    while ( !context.connected ) {
        k_msleep( UDP_SERVER_SLEEP_TIME_MS );
    }

    // Create the server side socket
    ( void ) memset( &bindingAddress, 0, sizeof
    ( bindingAddress ));
    bindingAddress.sin_family = AF_INET;
    //bindingAddress.sin_port = htons( UDP_SERVER_PORT );
    bindingAddress.sin_port = htons( 31337 );
```