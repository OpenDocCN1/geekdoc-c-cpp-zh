

指 Internet Protocol。IP 是 TCP 的基础，TCP 使用 IP 提供的功能。TCP 与 IP 之间差异的详细内容超出了本书的范围。两台机器要进行通信，必须相互认识。机器的网络身份通常表示为主机名或 IP 地址。例如，普渡大学的网站是 https://www.purdue.edu/；这是 Web 服务器的主机名。IP 地址是 128.210.7.200。域名服务器（DNS）在 IP 地址和主机名之间提供映射。主机名（或 IP 地址）可以被视为电话号码。如果一台机器想要与另一台机器通信，第一台机器必须连接到正确的 IP 地址（类似于拨打正确的电话号码）。每台机器都有许多端口，类似于同一电话号码的分机号。有效端口号在 0 到 65535 之间。0 到 1023 之间的端口保留给特定协议使用，例如，端口 80 用于万维网中使用的超文本传输协议（HTTP）。端口 25 保留给传送电子邮件所需的简单邮件传输协议（SMTP）。在 Linux 中，ifconfig 命令可以查找机器的 IP 地址。

在 Internet 上，机器通常被配置为服务器或客户端。当一个人访问网站时，此人的 Web 浏览器是客户端；网站托管在服务器上。我们可以将服务器视为接待员，等待客户端发起电话呼叫。服务器和客户端通过套接字通信；我们可以将套接字视为电话。要启动网络服务器，它必须有一部电话（套接字）、一个电话号码（主机名或 IP 地址）和一个分机号（端口号）。它们还必须说同一种语言（协议）。

## 25.5.1 服务器

本节创建一个通过网络提供数独谜题的服务器。客户端请求一个数独谜题并发送解答。服务器检查解答并告知客户端解答是否正确。www.kaggle.com 上的一百万个数独谜题存储在一个单一的 CSV（逗号分隔值）文件中。每行有两列，分别存储一个谜题和解答。未填充的单元格标记为 0。每行有 164 个字符：81 个字符用于谜题，1 个字符用于逗号，81 个字符用于解答，以及一个换行符 '\n'。

首先考虑如何读取这百万个数独谜题。程序需要一个输入参数（argv[1]）作为文件名。每行有 164 个字符（第 18 行）。程序使用 fseek（第 19 行）移动到文件末尾，并通过调用 ftell（第 20 行）查找文件大小。行数是文件长度与每行长度的比值（第 21 行）。

```
int main(int argc , char **argv)
{
    if (argc != 2) { return EXIT_FAILURE; }
    FILE * fptr = fopen(argv[1], "r");
    if (fptr == NULL) { return EXIT_FAILURE; }
    int width = 164; // puzzle (81) + comma + answer (81) + '\n'
    fseek(fptr, 0, SEEK_END);
    long loc = ftell(fptr);
    int numline = loc / width;
```

接下来，程序准备接收网络连接。程序首先获取一个网络套接字（第 23 行）；调用套接字类似于获取一部电话机。socket 函数有三个参数来指定通信类型。第一个参数选择通信域。在此示例中，AF_INET 表示使用 Internet Protocol（IP 协议）的第 4 版（IPv4）。第二个参数指定 *通信语义*；此处 SOCK_STREAM 表示可靠的、双向的连接。当第三个参数为零时，只使用一种协议。这些参数有许多可能的选项。由于本书篇幅有限，我们不会详细阐述所有可能性。socket 函数返回一个整数作为描述符。如果调用 socket 失败，描述符为 -1。

```
int descr;
descr = socket(AF_INET , SOCK_STREAM , 0); // IPv4, reliable, single
if (descr == -1) { return EXIT_FAILURE; }
```

下一步是通过调用 bind 函数将此套接字连接到特定的 *端口*。这类似于给电话机分配一个电话号码。bind 函数需要三个参数。第一个是来自套接字的描述符。第二个是一个 sockaddr 结构。第三个是第二个参数的大小。此示例中 server.sin.port 使用零。这告诉 bind 函数查找一个可用端口。如果 server.sin.port 的值不为零，则我们打算使用特定端口号。如果此端口已被另一程序占用，bind 将失败。

```
struct sockaddr_in server;
server.sin_family = AF_INET;
server.sin_addr.s_addr = INADDR_ANY;
server.sin_port = 0; // system assigns an available port
int rtv = bind (descr, (struct sockaddr *) &server , sizeof(server));
if (rtv < 0) { return EXIT_FAILURE; }
```

我们需要获取此服务器的 IP 地址和端口号，以便客户端程序可以连接：这包括以下步骤：（1）调用 getsockname 获取此机器的名称；（2）调用 uname 获取此机器操作系统的信息；（3）调用 gethostbyname 获取机器的 IP 地址。程序必须调用 inet_ntoa 和 ntohs 来转换此机器的字节序和 Internet 的字节序。这里，nto 表示 "network-to"。调用这些函数是必要的，因为某些机器采用大端字节序（包括 Internet 协议），而其他机器使用小端字节序（例如 Intel 的 i386 系列）。差异在图 27.7 中解释。调用这两个函数可确保字节序一致。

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

此时，服务器已准备就绪。它调用 listen 并等待客户端连接。调用 listen 类似于坐在电话机旁等待铃声响起。第二个参数（此示例中为 3）是等待队列的长度，即允许等待连接的客户端数量。

```
listen(descr, 3);
printf("Server ready\n");
```

接下来的几行创建了响应客户端连接所需的变量。

```
struct sockaddr_in client;
char message[1024];
int client_sock;
int client_size;
client_size = sizeof(struct sockaddr_in);
srand(time(NULL));
bool keeprun = true;
int whichline;
char oneline[256];
```

服务器的功能通过以下步骤连续运行：

- 1. 等待客户端连接。服务器调用 listen（第 45 行）后即准备就绪。当客户端意图连接时，accept 函数（第 58 行）会通知服务器。我们可以将 accept 视为响铃的电话。
- 2. 在 CSV 文件中随机选择一行（第 61 行）。
- 3. 从文件中读取此行。第 62 行移动到此行的开头；第 63 行从文件中读取此行。
- 4. 使用 write 将前 81 个字符发送到客户端（第 64 行）。write 函数有三个参数：套接字、数据数组和要发送的字节数。
- 5. 使用 recv 接收来自客户端的响应（第 65 行）。recv 函数需要四个参数：前三个参数是套接字、数据数组和数据长度。第四个参数是标志。当标志值为零时，recv 与 read 函数相同。
- 6. 将响应与正确答案进行比较。第 67-68 行设置两个字符数组的结束符 ('\0')，以便我们可以使用 strcmp 比较它们（第 69 行）。请记住，oneline 包含谜题和正确答案。答案从索引 82 开始（在 81 个字符的谜题和一个逗号之后）。
- 7. 告知客户端答案是否正确（第 73 行）。

```
while (keeprun)
{
    client_sock = accept(descr, (struct sockaddr *) &client,
                         (socklen_t*) &client_size);
    whichline = rand() % numline;
    fseek(fptr, whichline * width, SEEK_SET);
    fgets(oneline, 164, fptr);
```

