not yet been used to place a call; the socket identifier has not yet been used to connect to anything. The following code demonstrates this first step:

```
```c
#include <sys/types.h>    /* system type definitions */
#include <sys/socket.h>   /* network system functions */
#include <netinet/in.h>   /* protocol & struct definitions */

int sock;

sock=socket(PF_INET, SOCK_STREAM, IPPROTO_TCP);
if (sock < 0)
    printf("socket() failed\n");
```
```

The socket() system call has three arguments: the domain, the type of communication, and the protocol. Together these three parameters describe how the socket will be used for communication. It is beyond the scope of this text to explain all possible values for these arguments; that would involve a detailed study of network protocols and layers. However, the values listed in this example provide the most common, stable connection for an IPv4 network communication.

# 7.5.2.2 bind()

The second step in establishing a network communication depends upon whether the process will act as a server or a client. A server will typically bind the socket, defining the IP and port on which it will listen for connections. For example:

```
```c
int                 i,sock;
struct sockaddr_in  my_addr;
unsigned short      listen_port=60000;

/* ... socket has been created ... */
```
```

```
```c
/* make local address structure */
memset(&my_addr, 0, sizeof (my_addr));   /* clr structure */
my_addr.sin_family   = AF_INET;          /* address family */
my_addr.sin_addr.s_addr = htonl(INADDR_ANY); /* my IP */
my_addr.sin_port     = htons(listen_port);
```
```

```
```c
/* bind socket to the local address */
i=bind(sock, (struct sockaddr *) &my_addr, sizeof (my_addr));
if (i < 0)
    printf("bind() failed\n");
```
```