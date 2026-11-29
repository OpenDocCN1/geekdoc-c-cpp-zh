
printk("Starting with CPU frequency: %d MHz\n",
             SystemCoreClock/MHZ(1));
Task_Wifi_SetupInit();
Task_Toggle_Led_Init();
Task_TCP_Client_Init();
Task_TCP_Server_Init();
Task_UDP_Client_Init();
Task_UDP_Server_Init();
k_sleep( K_FOREVER );
}

## Project source code directory structure

In multithreaded applications, one way of structuring the code is to have the application main.c file in the project src directory and to put the various tasks and task-related .c and .h files in a task-related subdirectory called, for example, Task. Then, in CMakeLists.txt, there will be an entry such as

```
target_sources(app PRIVATE
                     src/main.c
                     src/Task/Led.c
                     src/Task/TCP_Client.c
                     src/Task/TCP_Server.c
                     src/Task/UDP_Client.c
                     src/Task/UDP_Server.c
                     src/Task/Wifi_Setup.c
                     )
```

Device-related configuration details can be placed in an appropriate header file called, for example, "deviceinformation.h" containing actual and default parameter values as #defines and a Wi-Fi connection context information data structure along the lines of the following struct:

```
typedef struct sContext{
    const struct shell *pShell;
    union {
        struct {
            uint8_t connected        ;
            uint8_t connect_result   ;
            uint8_t disconnect_requested;
            uint8_t _unused          ;
        };
        uint8_t all;
    };
} tContext;
```

Whether to place the code for setting up a Wi-Fi connection into the application's main() function or whether to run it as a separate thread is a design decision. In this example, the work is delegated to a separate thread, and the thread-related code is in the file WiFi_Setup.c. WiFi_Setup.c has the code for Wi-Fi event handling, utilities for printing out logging and error information as well as the details of DHCP interface configuration.

The initialization and creation of the thread that sets up and manages the Wi-Fi connection are carried out by the function Task_Wifi_Setup_Init(), the code for which is shown in the following code snippet:

```
void Task_Wifi_Setup_Init( void ){
    k_thread_create   (
                        \ &wifiThread,
                        \ WIFI_STACK,
                        \ WIFI_STACK_SIZE,
                        \ (k_thread_entry_t) Wifi_Setup,
                        \ NULL,
                        \ NULL,
                        \ NULL,
    
WIFI_PRIORITY,
    0,
    K_NO_WAIT);
k_thread_name_set(&wifiThread, "wifiSetup");
k_thread_start(&wifiThread);
}
```

The Wifi_Setup() function takes care of the details of setting up a connection with a Wi-Fi access point, setting up the various event handlers, and carrying out reporting and logging. In general, the details are application dependent. The implementation for this example is shown here:

```
void Wifi_Setup( void ) {
    int i;
    memset( &context, 0, sizeof( context ));
    net_mgmt_init_event_callback (
    &wifiEventsCallback,
    Handle_Wifi_Events,
    SHELL_EVENTS_FLAG );
    net_mgmt_add_event_callback( &wifiEventsCallback );
    net_mgmt_init_event_callback(
    &netEventsCallback,
    Handle_Net_Events,
    NET_EVENT_IPV4_DHCP_BOUND );
    net_mgmt_add_event_callback( &netEventsCallback );
    // to set the clock speed to 128 MHz
    nrfx_clock_divider_set(NRF_CLOCK_DOMAIN_HFCLK,
    NRF_CLOCK_HFCLK_DIV_1);
    LOG_INF( "Starting %s with CPU frequency: %d MHz",
    CONFIG_BOARD, SystemCoreClock/MHZ( 1 ));
    k_sleep( K_SECONDS( 10 ));
    LOG_INF( "Static IP address (overridable): %s/%s -> %s",
    CONFIG_NET_CONFIG_MY_IPV4_ADDR,
    CONFIG_NET_CONFIG_MY_IPV4_NETMASK,
    CONFIG_NET_CONFIG_MY_IPV4_GW );
    while ( 1 ) {
        Wifi_Connect();
        for ( i = 0; i < TIMEOUT_MS; i++ ) {
            k_sleep( K_MSEC( STATUS_POLLING_MS ));
            Cmd_Wifi_Status();
            if ( context.connect_result ) {
                break;
            }
        }
        if ( context.connected ) {
            LOG_INF( "==========" );
            k_sleep( K_FOREVER );
        }
        else if ( !context.connect_result ) {
            LOG_ERR( "Connection Timed Out" );
        }
    }
}
```

## The Led Toggling Task

The code for the thread work and for initializing and starting the thread is to be found in the file Led.c.

The function Task_Toggle_Led_Init( void ) creates and starts the thread.

The thread function Toggle_Led() blinks the LED when the board is ready to receive TCP or UDP connections. The code is shown in the following code snippet:

```
void Toggle_Led( void ) {
int returnCode;
if( !device_is_ready ( led.port ) ) {
LOG_ERR( "LED device is not ready" );
return;
}

returnCode = gpio_pin_configure_dt( &led, GPIO_OUTPUT_ACTIVE );

if( returnCode < 0 ) {
LOG_ERR( "Error %d: failed to configure LED pin",
returnCode );
return;
}

while( 1 ) {
if( context.connected ) {
gpio_pin_toggle_dt( &led );
k_msleep ( LED_SLEEP_TIME_MS );
} else {
gpio_pin_set_dt( &led, 0 );
k_msleep( LED_SLEEP_TIME_MS );
}
}
}
```

## UDP Server Task on Target Board

The UDP_Server.c file contains two functions: Task_UDP_Server_Init(), which creates and starts the UDP server thread, and UDP_Server(void), which contains the UDP server code. This server is a simple echo server that simply echoes back any messages it receives to the client that sent the message. The code shown in the following is a standard implementation using the BSD Sockets API as supported by Zephyr RTOS. Essentially it creates and initializes a socket, binds the socket, and waits for connections.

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

    udpServerSocket = socket(
    bindingAddress.sin_family,
    SOCK_DGRAM,
    IPPROTO_UDP);
if ( udpServerSocket < 0 ) {
    LOG_ERR( "UDP Server error: socket: %d\n", errno );
    k_sleep( K_FOREVER );
}

// Bind the socket
bindingResult = bind(
    udpServerSocket,
    ( struct sockaddr * )&bindingAddress,
    sizeof( bindingAddress ));
if ( bindingResult < 0 ) {
    LOG_ERR( "UDP Server error: bind: %d\n", errno );
    k_sleep( K_FOREVER );
}

// Server Sending/receiving loop
while ( 1 ) {
    LOG_INF( "UDP Server waiting for UDP packets on
    port %d...", \
    UDP_SERVER_PORT );
    do {
    // Receive
    clientAddressLength = sizeof( clientAddress );
    receivedBytes = recvfrom( \
    udpServerSocket, \
    receiverBuffer, \
    sizeof( receiverBuffer ), \
    0, \
    &clientAddress,
    &clientAddressLength );
if ( receivedBytes <= 0 ) {
    if ( receivedBytes < 0 ) {
        LOG_ERR( "UDP Server: Connection
error %d",
            errno );
        sentBytes = -errno;
    }
    break;
}

// Send the echo
pTransmitterBuffer = receiverBuffer;
sentBytes = sendto (
    udpServerSocket,
    receiverBuffer,
    receivedBytes,
    0,
    &clientAddress,
    clientAddressLength );
if ( sentBytes < 0 ) {
    LOG_ERR( "UDP Server: Failed to send
%d", errno );
    sentBytes = -errno;
    break;
} else {
    pTransmitterBuffer += sentBytes;
    receivedBytes -= sentBytes;
}
LOG_INF( "UDP Server mode: Received and
replied with %d " \
```
