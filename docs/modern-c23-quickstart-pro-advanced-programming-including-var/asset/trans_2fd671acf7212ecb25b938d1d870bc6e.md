
buffer[bytesRead] = '\0';

std::cout << "Read from file2.txt: " << buffer << std::endl;

} else if (bytesRead == 0) {

    fd2_done = true; // End of file

    std::cout << "file2.txt is done." << std::endl;

} else {

    std::cerr << "Error reading from file2.txt" << std::endl;

}

}

// Clean up

close(fd1);

close(fd2);

return 0;
}
```

在上述代码片段中，

我们使用 `O_NONBLOCK` 标志以非阻塞模式打开两个文件。这样程序可以在不等待 `read()` 系统调用完成的情况下继续运行。如果没有可用数据，`read()` 会立即返回而不会阻塞。

然后我们使用 `select()` 系统调用来监控两个文件描述符，`select()` 允许我们检查任何文件描述符是否准备好进行读取、写入或是否遇到了错误。程序在 `select()` 上阻塞，直到其中一个文件描述符准备就绪。

接下来，在循环内部，我们使用 `FD_SET()` 将文件描述符添加到 `select()` 监控可读性的 `readfds` 集合中。当 `select()` 返回时，我们使用 `FD_ISSET` 检查哪个文件描述符准备就绪。如果 `fd1` 或 `fd2` 准备就绪，我们从中读取并处理数据。

最后，`read()` 系统调用尝试在不阻塞的情况下从文件读取数据。如果有数据可用，它将读取到缓冲区并打印结果。如果文件已读完（即没有更多数据可读），我们设置一个标志以停止监控该文件。

这种方法演示了如何在单线程中使用非阻塞 I/O 并发处理多个 I/O 任务，而在等待数据可用时不阻塞程序。这在服务器应用程序中特别有用，因为多个客户端可能同时连接，或者在对响应性要求严格的实时系统中。

## 示例程序：带网络套接字的非阻塞 I/O

前一个示例涉及文件，但非阻塞 I/O 在网络编程中特别有用，因为与客户端和服务器的通信可能涉及不可预测的延迟。在这里，我们将演示如何将非阻塞 I/O 与套接字一起使用，使服务器能够同时处理多个客户端。

```
#include
#include
#include
#include
#include
#include
#include
int main() {
  // Create a TCP socket
  int server_fd = socket(AF_INET, SOCK_STREAM, 0);

  if (server_fd == -1) {
      std::cerr << "Failed to create socket" << std::endl;
      return 1;
  }

  // Bind the socket to a port
  sockaddr_in server_addr{};

  server_addr.sin_family = AF_INET;
  server_addr.sin_port = htons(8080);
  server_addr.sin_addr.s_addr = INADDR_ANY;

  if (bind(server_fd, (struct sockaddr*)&server_addr, sizeof(server_addr))
  == -1) {
      std::cerr << "Failed to bind socket" << std::endl;
      close(server_fd);
      return 1;
  }

  // Listen for incoming connections

  if (listen(server_fd, 5) == -1) {

  std::cerr << "Failed to listen on socket" << std::endl;

  close(server_fd);

  return 1;

  }

  // Set the server socket to non-blocking mode

  fcntl(server_fd, F_SETFL, O_NONBLOCK);

  fd_set readfds;

  int max_fd = server_fd;

  sockaddr_in client_addr{};

  socklen_t client_len = sizeof(client_addr);

  std::cout << "Server is listening on port 8080..." << std::endl;

  // Main loop to handle incoming connections and data

  while (true) {
      FD_ZERO(&readfds);

      FD_SET(server_fd, &readfds);

      // Monitor the server socket for new connections

      int activity = select(max_fd + 1, &readfds, nullptr, nullptr, nullptr);

      if (activity == -1) {
          std::cerr << "Error with select()" << std::endl;

          break;
      }

      // Check if the server socket is ready to accept a new connection

      if (FD_ISSET(server_fd, &readfds)) {

      int client_fd = accept(server_fd, (struct sockaddr*)&client_addr,
      &client_len);

      if (client_fd == -1) {
          std::cerr << "Failed to accept connection" << std::endl;
      } else {
          // Set the client socket to non-blocking mode

          fcntl(client_fd, F_SETFL, O_NONBLOCK);

          std::cout << "New client connected" << std::endl;

          // Handle the client connection

          close(client_fd);

      }
      }
  }

  // Close the server socket

  close(server_fd);

  return 0;
}
```

在上述脚本中，

我们创建一个 TCP 服务器套接字，并使用带有 `O_NONBLOCK` 标志的 `fcntl()` 将其设置为非阻塞模式。这样服务器可以在不阻塞的情况下继续处理。类似于文件示例，我们使用 `select()` 监控服务器套接字的新连接。当客户端尝试连接时，`select()` 返回，我们调用 `accept()` 来建立连接。在非阻塞模式下，`accept()` 会立即返回，即使没有客户端在等待。一旦客户端连接，我们也可以将客户端的套接字设置为非阻塞模式，使服务器能够处理多个客户端，而不会在任何一个客户端的 I/O 上阻塞。

这种方法适用于可扩展的高性能服务器，能够并发处理多个客户端。使用非阻塞 I/O 和 `select()` 有助于管理多个连接，而无需为每个客户端专门分配一个线程或进程。

通过此，我们学会了设计能够并发处理多个 I/O 任务的系统，尤其是在高性能或实时环境中。这些技术构成了可扩展服务器、网络应用程序以及任何需要高效 I/O 管理的系统的基础。

## 使用 Direct IO 推动数据传输极限

### 什么是 Direct I/O？

在学习如何管理异步 I/O 之后，现在我们转向 Direct I/O 以及内存映射 I/O（MMIO）和零拷贝机制等高级技术，这些技术提供了更高效的数据传输方法。

在典型的 I/O 操作中，数据会经过操作系统的缓冲区缓存，在写入磁盘或从磁盘读取之前暂时存储在那里。虽然这对大多数通用应用程序很高效，但在某些情况下，绕过这些缓冲区并直接访问磁盘或设备可以显著提高性能。

Direct I/O 允许我们绕过操作系统的缓存机制，直接从磁盘写入或读取数据。这可以减少内存使用（因为不需要在内核缓冲区中额外复制数据），并提高性能，特别是在应用程序已经自行处理缓冲的情况下。

在 Linux 系统中，可以通过使用 `O_DIRECT` 标志打开文件来实现直接 I/O。但是，使用 `O_DIRECT` 有特定要求，例如确保缓冲区大小和对齐方式与设备的块大小匹配。

## 示例程序：在文件操作中使用 Direct I/O

我们将首先修改程序中的 I/O 操作以使用直接 I/O，绕过内核缓存。

```
#include

#include // For open() and O_DIRECT

#include // For read(), write(), close()

#include // For memset()

#include // For posix_memalign()

int main() {

const char* filename = "direct_io.test.bin";

// Open the file using O_DIRECT to enable Direct I/O

int fd = open(filename, O_RDWR | O_CREAT | O_DIRECT, 0644);

if (fd == -1) {

std::cerr << "Failed to open file with O_DIRECT" << std::endl;
return 1;
}

// Buffer size must be aligned to the file system's block size for
O_DIRECT
size_t block_size = 4096; // Assuming a 4KB block size
char* buffer;

// Allocate memory aligned to the block size
if (posix_memalign(reinterpret_cast<void**>(&buffer), block_size, block_size)
!= 0) {
std::cerr << "Failed to allocate aligned buffer" << std::endl;
close(fd);
return 1;
}

// Fill the buffer with some data

memset(buffer, 0xAB, block_size);

// Write data to the file using Direct I/O

ssize_t bytes_written = write(fd, buffer, block_size);

if (bytes_written == -1) {

std::cerr << "Failed to write using Direct I/O" << std::endl;

free(buffer);

close(fd);

return 1;

}

std::cout << "Wrote " << bytes_written << " bytes using Direct I/O" <<
std::endl;

// Reset file pointer

lseek(fd, 0, SEEK_SET);

// Read data from the file using Direct I/O
```
