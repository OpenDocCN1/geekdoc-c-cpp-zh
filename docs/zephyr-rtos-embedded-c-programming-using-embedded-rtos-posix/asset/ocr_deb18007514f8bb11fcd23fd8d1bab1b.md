```
// Client socket creation
tcpClientSocket = socket( serverAddress.sin_family,
SOCK_STREAM, IPPROTO_TCP );
if ( tcpClientSocket < 0 ) {
    LOG_ERR( "TCP Client error: socket: %d\n", errno );
    k_sleep( K_FOREVER );
}
```

```
// Connect to TCP echo server
k_msleep( TCP_CLIENT_WAIT_TO_SEND_MS );
connectionResult = connect( tcpClientSocket,
    ( struct sockaddr * )&serverAddress,
    sizeof( serverAddress ) );
if ( connectionResult < 0 ) {
    LOG_ERR( "TCP Client error: connect: %d\n",
        errno );
    k_sleep( K_FOREVER );
}
```

```
LOG_INF( "TCP Client connected correctly" );
pTransmitterBuffer = TCPClientMessage;
do {
```

```
    sentBytes = send( tcpClientSocket,
        TCPClientMessage,
        sizeof( TCPClientMessage ), 0 );
    if ( sentBytes < 0 ) {
        LOG_ERR( "TCP Client error: send: %d\n",
            errno );
        close( tcpClientSocket );
        LOG_ERR( "TCP Client error Connection
        closed\n" );
    }
```

```
LOG_INF( "TCP Client mode. Sent: %d", sentBytes );
pTransmitterBuffer += sentBytes;
```