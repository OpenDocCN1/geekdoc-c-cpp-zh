Internet Protocol (IPv4). The second argument specifies the *communication semantics*; here SOCK_STREAM means reliable, two-way, connection. When the third argument is zero, only one protocol is used. There are many possible options for these arguments. Due to the limited space of this book, we will not elaborate all the possibilities. The socket function returns an integer as a descriptor. If calling socket fails, the descriptor is -1.

```
int descr;
descr = socket(AF_INET , SOCK_STREAM , 0); // IPv4, reliable, single
if (descr == -1) { return EXIT_FAILURE; }
```

The next step connects this socket to a particular *port* by calling the bind function. This is analogous to giving a telephone number to the telephone set. The bind function needs three arguments. The first is the descriptor from the socket. The second is a structure sockaddr. The third is the size of the second argument. This example uses zero for server.sin.port. This tells the bind function to find an available port. If server.sin.port's value is not zero, we intend to use a specific port number. If this port is already used by another program, bind fails.

```
struct sockaddr_in server;
server.sin_family = AF_INET;
server.sin_addr.s_addr = INADDR_ANY;
server.sin_port = 0; // system assigns an available port
int rtv = bind (descr, (struct sockaddr *) &server , sizeof(server));
if (rtv < 0) { return EXIT_FAILURE; }
```

We need to get this server's IP address and the port number so that a client program can connect to: This is composed of the following steps: (1) calling getsockname to obtain this machine's name; (2) calling uname to obtain information about this machine's operating system; (3) calling gethostbyname to obtain the machine's IP address. The program has to call inet_ntoa and ntohs to convert the byte orders of this machine and the byte orders of the Internet. Here, nto means "network-to". Calling these functions is necessary because some machines adopt big endian (including the Internet protocols) and the others use little endian (such as Intel's i386 family). The difference is explained in Figure 27.7. Calling these two functions ensure that the byte orders are consistent.

```
// get IP address and port
struct sockaddr_in serv_addr;
socklen_t servlen = sizeof(serv_addr);
rtv = getsockname(descr, (struct sockaddr *) &serv_addr, & servlen);
if (rtv < 0) { return EXIT_FAILURE; }
struct utsname unamestruct;
uname(& unamestruct);
struct hostent hostentry;
struct hostent * hostptr = & hostentry;
hostptr = gethostbyname(unamestruct.nodename);
char * hostip = inet_ntoa(*((struct in_addr *) hostptr -> h_addr_list[0]));
printf("host IP = %s\n", hostip);
printf("port number %d\n", ntohs(serv_addr.sin_port));
```