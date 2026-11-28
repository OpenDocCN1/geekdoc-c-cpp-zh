```
/* create socket address structure to connect to */
memset(&addr_send, 0, sizeof (addr_send)); /* clr structure */
addr_send.sin_family = AF_INET; /* address family */
addr_send.sin_addr.s_addr = inet_addr(server_ip);
addr_send.sin_port = htons(server_port);
```

```
/* connect to the server */
i=connect(sock, (struct sockaddr *) &addr_send,
    sizeof (addr_send));
if (i < 0)
    printf("connect() failed\n");
```

In this example, the struct sockaddr_in is filled with information about the server to which the client wishes to connect. The connect() function is used to call the server in an attempt to establish a connection.

# 7.5.2.5 accept()

Once a server has received an incoming connect attempt, it can accept the connection. For example:

```
int i,sock,sock_recv,addr_size;
struct sockaddr_in recv_addr;
/* ... socket created, bound and listening ... */
/* incoming xion -- get new socket to receive data on */
addr_size=sizeof(recv_addr);
sock_recv=accept(sock, (struct sockaddr *) &recv_addr,
    &addr_size);
```

The accept() function returns a second socket (in this example, sock_recv) on which data will be transmitted. This allows the original socket (in this example, sock) to continue to listen for additional connections.

# 7.5.2.6 send() and recv()

After a connection has been established between the client and server, data can be transmitted and received. For example, the client could execute the following code:

```
int sock,bytes_sent;
char text[80];
/* ... socket has been created and connected ... */
```