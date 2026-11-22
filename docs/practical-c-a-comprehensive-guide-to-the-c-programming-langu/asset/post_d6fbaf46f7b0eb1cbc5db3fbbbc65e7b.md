
measure real time, consider using other functions such as `gettimeofday()` or `clock_gettime()`.

## 3.6 SOCKET PROGRAMMING: TCP/IP AND UDP

Transmission Control Protocol/Internet Protocol (TCP/IP) and User Datagram Protocol (UDP) are two of the most commonly used protocols in the realm of Internet communication. They both operate at the transport layer of the Internet Protocol Suite, often referred to as TCP/IP, and are used to send bits of data — known as packets — over the Internet. However, they do so in very different ways and are used for different types of communication.

### TCP/IP

TCP is a connection-oriented protocol, meaning it first establishes a connection with the recipient before sending any data. This connection ensures that all data packets arrive at the destination in the correct order. This is why TCP is used for tasks where order and reliability are important, such as loading a webpage or sending an email.

#### Key features of TCP:

- Reliability: TCP ensures that all packets arrive at the destination and in the correct order. If a packet is lost during transmission, TCP will retransmit the packet.
- Ordered Packets: TCP rearranges data packets in the order they were sent.
- Error Checking: TCP includes error checking and error recovery routines. Corrupted data is automatically retransmitted.
- Flow Control: TCP manages data transmission between devices to prevent receiver overflow.

### UDP

Unlike TCP, UDP is a connectionless protocol. It sends packets without establishing a connection, resulting in a faster transmission but with no guarantee that the packets will reach their destination or that they will do so in the correct order. This is why UDP is used for tasks where speed is more important than reliability, such as streaming live video or playing online games.

#### Key features of UDP:

- Speed: Without the need to establish a connection, UDP is faster and more efficient than TCP for many lightweight or time-sensitive applications.
- No Error Recovery: UDP does not provide error recovery. If a UDP packet is lost, it is lost forever.
- No Ordering of Packets: If order is important, you'll need to manage this at the application layer.
- Datagram Oriented: UDP is suitable for applications that need fast, efficient transmission, such as games. UDP's stateless nature is also useful for servers that answer small queries from huge numbers of clients.

#### Comparison

While both TCP and UDP are used for transmitting packets of data over the Internet, they are used in different scenarios due to their distinct characteristics. TCP is reliable and ensures that your data will arrive in order, but it is slower and requires more resources. On the other hand, UDP is not reliable, does not guarantee order, and does not establish a connection, but it is faster. The choice between TCP and UDP depends on what you need for your application.

In summary, understanding TCP/IP and UDP is crucial when working with network programming, as the choice of protocol can significantly impact the performance and reliability of your applications.

### 3.6.1 TCP/IP PROTOCOL

TCP/IP (Transmission Control Protocol/Internet Protocol) is the suite of communications protocols used to connect hosts on the Internet. TCP/IP uses several protocols, the two main ones being TCP and IP. TCP/IP is built into the UNIX operating system and is used by the Internet, making it the de facto standard for transmitting data over networks.

In this chapter, we will implement a simple TCP server-client program in C. The server will accept a message from the client, print it, and then send a response back.

#### 3.6.1.1 TCP SERVER

The server creates a socket and listens for a client to make a connection request. Once a client connects, the server receives data from the client and sends a response back to the client. Here is a simple implementation of a TCP server in C:

C:

```c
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
 if (strncmp("exit", buff, 4) == 0) {
 printf("Server Exit...\n");
 break;
 }
 }
}
int main(){
int sockfd, connfd, len;
struct sockaddr_in servaddr, cli;
sockfd = socket(AF_INET, SOCK_STREAM, 0);
if (sockfd == -1) {
printf("socket creation failed...\n");
exit(0);
}
else
printf("Socket successfully created..\n");
bzero(&servaddr, sizeof(servaddr));
servaddr.sin_family = AF_INET;
servaddr.sin_addr.s_addr = htonl(INADDR_ANY);
servaddr.sin_port = htons(PORT);
if ((bind(sockfd, (SA*)&servaddr, sizeof(servaddr))) != 0) {
printf("socket bind failed...\n");
exit(0);
}
else
printf("Socket successfully binded..\n");
if ((listen(sockfd, 5)) != 0) {
printf("Listen failed...\n");
exit(0);
}
else
printf("Server listening..\n");
len = sizeof(cli);
connfd = accept(sockfd, (SA*)&cli, &len);
if (connfd < 0) {
printf("server accept failed...\n");
	exit(0);
}
else
	printf("server accept the client...\n");
	func(connfd);
	close(sockfd);
}
```

#### 3.6.1.2 TCP CLIENT

The client creates a socket, makes a connection request to the server, sends data, and waits for a response. Here is a simple implementation of a TCP client in C:

C:

```c
#include <arpa/inet.h> // inet_addr()
#include <netdb.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <strings.h> // bzero()
#include <sys/socket.h>
#include <unistd.h> // read(), write(), close()

#define MAX 80
#define PORT 8080
#define SA struct sockaddr

void func(int sockfd)
{
char buff[MAX];
int n;
for (;;) {
bzero(buff, sizeof(buff));
printf("Enter the string : ");
n = 0;
while ((buff[n++] = getchar()) != '\n')
;
write(sockfd, buff, sizeof(buff));
bzero(buff, sizeof(buff));
read(sockfd, buff, sizeof(buff));
printf("From Server : %s", buff);
if ((strncmp(buff, "exit", 4)) == 0) {
printf("Client Exit...\n");
break;
}
}
}

int main(){
int sockfd, connfd;
struct sockaddr_in servaddr, cli;
sockfd = socket(AF_INET, SOCK_STREAM, 0);
if (sockfd == -1) {
printf("socket creation failed...\n");
exit(0);
}
else
printf("Socket successfully created..\n");
bzero(&servaddr, sizeof(servaddr));
servaddr.sin_family = AF_INET;
servaddr.sin_addr.s_addr = inet_addr("127.0.0.1");
servaddr.sin_port = htons(PORT);
if (connect(sockfd, (SA*)&servaddr, sizeof(servaddr))
!= 0) {
printf("connection with the server failed...\n");
exit(0);
}
else
printf("connected to the server..\n");
func(sockfd);
close(sockfd);
}
```

To compile and run these programs, you can use the following commands:

#### Server side:

bash:

```bash
gcc server.c -o server
./server
```

#### Client side:

bash:

```bash
gcc client.c -o client
./client
```

The server will print the messages it receives from the client and the client will print the responses it receives from the server. When the client sends the message "exit", both the client and the server will terminate.

This is a basic example of how to use the TCP/IP protocol in C. In real-world applications, you would need to handle errors and edge cases more robustly, and you might need to use additional features of the TCP/IP protocol, such as handling multiple clients simultaneously.

Above examples are using read() and write() methods which are general-purpose functions for reading from file descriptors and writing to file descriptors.

Let's try now to use the key functions like `send()`, and `recv()` which are specially designed for sockets. We will focus on how to handle sending and receiving messages that are larger than the buffer size.

#### Server-side implementation

Let's start with the server-side implementation:

C:
