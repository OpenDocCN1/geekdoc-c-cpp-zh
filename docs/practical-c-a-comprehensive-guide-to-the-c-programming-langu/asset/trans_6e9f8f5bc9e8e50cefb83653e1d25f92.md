

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

#define PORT 8080
#define BUFFER_SIZE 1024

int main() {
    int server_fd, new_socket;
    struct sockaddr_in address;
    int opt = 1;
    int addrlen = sizeof(address);
    char buffer[BUFFER_SIZE] = {0};

    if ((server_fd = socket(AF_INET, SOCK_STREAM, 0)) == 0) {
        perror("socket failed");
        exit(EXIT_FAILURE);
    }

    if (setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR | SO_REUSEPORT, &opt, sizeof(opt))) {
        perror("setsockopt");
        exit(EXIT_FAILURE);
    }

    address.sin_family = AF_INET;
    address.sin_addr.s_addr = INADDR_ANY;
    address.sin_port = htons(PORT);

    if (bind(server_fd, (struct sockaddr *)&address, sizeof(address)) < 0) {
        perror("bind failed");
        exit(EXIT_FAILURE);
    }

    if (listen(server_fd, 3) < 0) {
        perror("listen");
        exit(EXIT_FAILURE);
    }

    if ((new_socket = accept(server_fd, (struct sockaddr *)&address, (socklen_t*)&addrlen)) < 0) {
        perror("accept");
        exit(EXIT_FAILURE);
    }

    int valread;
    while ((valread = recv(new_socket, buffer, BUFFER_SIZE, 0)) > 0) {
        buffer[valread] = '\0'; // Ensure null-termination for string processing
        printf("%s\n", buffer);
    }

    if (valread < 0) {
        perror("recv");
        exit(EXIT_FAILURE);
    }

    char *large_message = "A really large message that exceeds the buffer size...";
    int total_sent = 0;
    int length = strlen(large_message);
    while (total_sent < length) {
        int sent = send(new_socket, large_message + total_sent, length - total_sent, 0);
        if (sent < 0) {
            perror("send");
            exit(EXIT_FAILURE);
        }
        total_sent += sent;
    }

    printf("Large message sent\n");
    return 0;
}
```

该服务器使用围绕 `recv()` 的 while 循环读取传入消息，并使用围绕 `send()` 的 while 循环发送大消息。

## 客户端实现

现在，让我们来看看客户端实现：

C:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

#define PORT 8080
#define BUFFER_SIZE 1024

int main() {
    struct sockaddr_in address;
    int sock = 0;
    struct sockaddr_in serv_addr;
    char *large_message = "A really large message that exceeds the buffer size..";
    char buffer[BUFFER_SIZE] = {0};

    if ((sock = socket(AF_INET, SOCK_STREAM, 0)) < 0) {
        printf("\n Socket creation error \n");
        return -1;
    }

    memset(&serv_addr, 0, sizeof(serv_addr));

    serv_addr.sin_family = AF_INET;
    serv_addr.sin_port = htons(PORT);

    if (inet_pton(AF_INET, "127.0.0.1", &serv_addr.sin_addr) <= 0) {
        printf("\nInvalid address/ Address not supported \n");
        return -1;
    }

    if (connect(sock, (struct sockaddr *)&serv_addr, sizeof(serv_addr)) < 0) {
        printf("\nConnection Failed \n");
        return -1;
    }

    int total_sent = 0;
    int length = strlen(large_message);
    while (total_sent < length) {
        int sent = send(sock, large_message + total_sent, length - total_sent, 0);
        if (sent < 0) {
            perror("send");
            exit(EXIT_FAILURE);
        }
        total_sent += sent;
    }

    printf("Large message sent\n");

    int valread;
    while ((valread = recv(sock, buffer, BUFFER_SIZE, 0)) > 0) {
        buffer[valread] = '\0'; // Ensure null-termination for string processing
        printf("%s\n", buffer);
    }

    if (valread < 0) {
        perror("recv");
        exit(EXIT_FAILURE);
    }

    return 0;
}
```

客户端使用围绕 `send()` 的 while 循环向服务器发送大消息，并使用围绕 `recv()` 的 while 循环从服务器接收大消息。

## `read()` 和 `recv()`

`read()` 和 `recv()` 函数都用于从文件描述符接收数据，但由于它们使用的上下文不同，两者之间存在一些差异。

- 1. 针对不同接口设计：`read()` 函数是一种系统调用，旨在从各种文件描述符（包括文件、管道和套接字）读取数据。另一方面，`recv()` 专门用于套接字文件描述符。
- 2. 标志参数：`recv()` 函数有一个 `read()` 函数没有的 `flags` 参数。该参数可用于修改 `recv()` 的行为，例如在不从队列中删除数据的情况下窥视传入数据（`MSG_PEEK`），或等待直到可以返回完整数据量（`MSG_WAITALL`），等等。
- 3. 连接关闭时的返回：如果 TCP 连接的另一端正常关闭且没有更多数据可读，`read()` 将返回 0，表示文件结束条件。在同一场景中，`recv()` 也将返回 0。
- 4. 错误处理：如果发生错误，`read()` 和 `recv()` 都将返回 -1，但由于它们使用的上下文不同，可能遇到的错误类型也不同。

尽管存在这些差异，但在许多常见场景中，`read()` 和 `recv()` 可以互换使用。在 `read()` 和 `recv()` 之间的选择通常取决于代码的具体要求。如果您正在使用套接字并需要使用 `flags` 参数，或者正在编写仅应用于套接字而非其他类型文件描述符的代码，那么 `recv()` 是合适的选择。另一方面，如果您正在编写应适用于任何类型文件描述符的代码，或者不需要 `recv()` 提供的额外功能，那么 `read()` 是一个更简单、更通用的解决方案。

## `send()` 和 `write()`

`send()` 和 `write()` 都是用于通过连接发送数据的函数。然而，它们在略有不同的上下文中使用，功能上也存在一些差异。

- 1. 针对不同接口设计：`write()` 是一种系统调用，旨在将数据写入各种文件描述符，包括文件、管道和套接字。另一方面，`send()` 专门用于套接字文件描述符。
- 2. 标志参数：`send()` 函数有一个 `write()` 函数没有的 `flags` 参数。该参数可用于修改 `send()` 的行为。例如，`MSG_NOSIGNAL` 标志可用于防止 `send()` 在连接另一端关闭时引发 `SIGPIPE` 信号。`MSG_DONTROUTE` 标志可用于绕过标准路由设施。`MSG_CONFIRM` 标志告诉链路层已发生前向进展：您已从另一端收到成功响应。如果链路层未收到此信息，它将定期重新探测邻居（例如，通过单播 ARP）。
- 3. 错误处理：如果发生错误，`send()` 和 `write()` 都将返回 -1。然而，由于它们使用的上下文不同，可能遇到的错误类型也不同。
- 4. 连接关闭时的返回：如果 TCP 连接的另一端正常关闭，`write()` 将返回 -1 并将 `errno` 设置为 `EPIPE`。在同一场景中，`send()` 将返回 -1 并将 `errno` 设置为 `ECONNRESET`，或者如果设置了 `MSG_NOSIGNAL` 标志，它将返回已发送的字节数。

尽管存在这些差异，但在使用 TCP 套接字时，`send()` 和 `write()` 在许多情况下可以互换使用。在 `send()` 和 `write()` 之间的选择通常取决于代码的具体要求。如果您需要 `flags` 参数提供的额外功能，那么 `send()` 是合适的选择。否则，`write()` 可以是一个更简单的解决方案。

这些示例演示了如何在 C 中使用 TCP/IP 套接字处理大消息。请记住，TCP 不保留消息边界，因此如果您需要在应用程序中保留单个消息，则有必要实现某种消息帧协议。

## 3.6.2 UDP 协议

在本章中，我们将演示用户数据报协议（UDP），它是 Internet 协议套件的核心成员之一。它使用一种简单的无连接通信模型，协议机制最少。UDP 提供校验和以保证数据完整性，并提供端口号以寻址数据报源端和目的端的不同功能。

我们将创建一个简单的 UDP 客户端和服务器。客户端将发送一条消息，服务器将接收并打印它。

