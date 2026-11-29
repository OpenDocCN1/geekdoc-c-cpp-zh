# # UDP Echo Client Task on Target Board

The client task thread is created in the same way as the other application work threads. The thread function that executes the client code is shown as follows:

```
void UDP_Client() {
    struct sockaddr_in serverAddress;
    int connectionResult;
    int sentBytes = 0;
    int errorCode = 0;
    // Starve the thread until a DHCP IP is assigned to
    // the board
    while( !context.connected ) {
        k_msleep( UDP_CLIENT_SLEEP_TIME_MS );
    }

    // Server IPv4 address configuration
    serverAddress.sin_family = AF_INET;
    //serverAddress.sin_port = htons( UDP_CLIENT_PORT );
    // port number and ip address should be altered as
    // necessary
    serverAddress.sin_port = htons( 31337 );
    errorCode = inet_pton( AF_INET, "192.168.1.86", \
        &serverAddress.sin_addr );

    // Create client socket
    udpClientSocket = socket( serverAddress.sin_family,
        SOCK_DGRAM,
        IPPROTO_UDP );
    if ( udpClientSocket < 0 ) {
        LOG_ERR( "UDP Client error: socket: %d\n", errno );
        k_sleep( K_FOREVER );
    }
}
```