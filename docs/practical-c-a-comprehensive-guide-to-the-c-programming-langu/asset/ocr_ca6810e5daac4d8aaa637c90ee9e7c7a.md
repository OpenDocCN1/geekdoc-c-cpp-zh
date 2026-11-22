# 3.6.1.1 TCP SERVER

The server creates a socket and listens for a client to make a connection request. Once a client connects, the server receives data from the client and sends a response back to the client. Here is a simple implementation of a TCP server in C:

C:

```
#include <stdio.h>
#include <netinet/in.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h> // read(), write(), close()

#define MAX 80
#define PORT 8080
#define SA struct sockaddr

void func(int connfd){
 char buff[MAX];
 int n;
 for (;;) {
 bzero(buff, MAX);
 read(connfd, buff, sizeof(buff));
 printf("From client: %s\t To client : ", buff);
 bzero(buff, MAX);
 n = 0;
 while ((buff[n++] = getchar()) != '\n')
 ;
 write(connfd, buff, sizeof(buff));
}
```