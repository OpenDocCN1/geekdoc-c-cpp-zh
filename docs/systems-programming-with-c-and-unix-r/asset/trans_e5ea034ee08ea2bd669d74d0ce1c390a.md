

```c
my_addr.sin_family = AF_INET; /* address family */
my_addr.sin_addr.s_addr = htonl(INADDR_ANY); /* current IP */
my_addr.sin_port = htons((unsigned short)LISTEN_PORT);
/* bind socket to the local address */
i=bind(sock_recv, (struct sockaddr *) &my_addr, sizeof (my_addr));
if (i < 0)
{
    printf("bind() failed\n");
    exit(0);
}

/* listen ... */
while (1)
{
    do
    {
        FD_ZERO(&readfds); /* zero out socket set */
        FD_SET(sock_recv,&readfds); /* add socket to listen to */
        select_ret=select(sock_recv+1,&readfds,NULL,NULL,&timeout);
        if (select_ret > 0) /* anything arriving on any socket? */
        {
            incoming_len=sizeof(remote_addr); /* who sent to us? */
            recv_msg_size=recvfrom(sock_recv, buf, BUF_SIZE,0,
                (struct sockaddr *)&remote_addr,&incoming_len);
            if (recv_msg_size > 0) /* what was sent? */
            {
                buf[recv_msg_size]='\0';
                printf("From %s received: %s\n",
                    inet_ntoa(remote_addr.sin_addr),buf);
            }
        }
    } while (select_ret > 0);
    if (strcmp(buf,"shutdown") == 0)
        break;
}

close(sock_recv);
```

除了允许多个客户端同时与服务器通信之外，此示例还演示了另一种类型的网络通信。在 socket() 系统调用中，通信类型为 SOCK_DGRAM，协议为 IPPROTO_UDP。这些值使通信稍微不可靠一些，但也更快，因为它使用的协议开销更少。这在本地网络中很有用，此时拥塞是已知且可控的，或者对于不需要完美数据传输的应用程序（例如流式多媒体）也很有用。

以下是客户端的代码：

```c
#include <stdio.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>

#define BUF_SIZE        1024
#define SERVER_IP       "130.127.24.92"
#define SERVER_PORT     60000

int main(int argc, char *argv[])
{
    int sock_send;
    struct sockaddr_in addr_send;
    char text[80], buf[BUF_SIZE];
    int send_len, bytes_sent;

    /* create socket for sending data */
    sock_send=socket(PF_INET, SOCK_DGRAM, IPPROTO_UDP);
    if (sock_send < 0)
    {
        printf("socket() failed\n");
        exit(0);
    }

    /* fill the address structure for sending data */
    memset(&addr_send, 0, sizeof(addr_send)); /* clr structure */
    addr_send.sin_family = AF_INET; /* address family */
    addr_send.sin_addr.s_addr = inet_addr(SERVER_IP);
    addr_send.sin_port = htons((unsigned short)SERVER_PORT);

    while(1)
    {
        printf("Send ");
        scanf("%s",text);
        if (strcmp(text,"quit") == 0)
            break;

        strcpy(buf,text);
        send_len=strlen(text);
        bytes_sent=sendto(sock_send, buf, send_len, 0,
            (struct sockaddr *) &addr_send, sizeof(addr_send));
    }

    close(sock_send);
}
```

客户端创建一个套接字，但不使用 connect() 系统调用与服务器通信。相反，它使用 sendto() 系统调用，配合一个适当填充的 struct sockaddr_in，其中包含要发送数据的 IP 和端口。客户端程序可以多次并发运行，每个实例都将同时与服务器通信。

## Questions and Exercises

- 1. 什么是系统调用？系统调用用于什么？

- 2. 为以下代码绘制内存映射，并给出执行结束时的所有值。可以使用多个映射或内存区域来编写，每个进程一个。该程序产生的精确输出是什么？

```c
#include <stdio.h>
#include <unistd.h>

main()
{
    int  i,j,k;

    k=0;
    for (j=0; j<4; j++)
        k=k+j;
    i=fork();
    if (i == 0)
        for (i=3; i<k; i++)
            j=j-i;
    else
        i=k*3;
    printf("%d %d %d\n",i,j,k);
}
```

- 3. 什么是信号？信号最常用于什么？

- 4. 以下代码的精确输出是什么？

```c
#include <stdio.h>
#include <unistd.h>

main()
{
    int     i,j;

    i=fork();
    for (j=0; j<3; j++)
    {
        if (i == 0  &&  j == 0)
        {
            sleep(3);
            printf("Cats\n");
        }
        else if (i == 0)
        {
            sleep(2);
            printf("Dogs\n");
        }
        else
        {
            sleep(2);
            printf("Raining\n");
        }
    }
}
```

- 5. 以下哪项是一组函数的代码，哪项不是？（a）库，（b）设备驱动程序，（c）应用程序编程接口（API）。

- 6. 以下代码的精确输出是什么？（提示：非法存储访问会生成 SIGSEGV。）

```c
#include <stdio.h>
#include <signal.h>

main()
{
    void f(int);
    int i;
    double *t,x[5];

    signal(SIGSEGV,f);
    x[0]=0.0;
    t=0;
    for (i=1; i<5; i++)
    {
        x[i]=(double)i+11.0;
        if (x[i-1] > 12.0)
            *t=42.3;
        printf("%0k\n");
    }
}

void f(int signum)
{
    printf("Bad!\n");
    exit(SIGSEGV);
}
```

- 7. 编写一个 C 程序，使用系统函数调用对自身进行排序，并将排序后的版本通过管道输出到名为 sorted-code 的文件。对于排序，系统调用应使用 sort 系统程序。假设您的代码保存在名为 code.c 的文件中。

- 8. 编写一个程序，生成并控制多个进程。该程序应使用 fork()、wait()、execvp() 等系统调用来管理进程。该程序应使用信号系统调用在进程之间进行通信。进程应协调一个简单的命令结构，其中主进程为“基地”，子进程为“飞机”。

基地进程是主进程。它应在一个简单的循环中运行，提示用户输入命令。有效的输入命令包括“launch”、“bomb N”、“status”、“refuel N”和“quit”。无效命令应生成合适的错误消息。在收到退出命令时，程序应结束。

launch 命令应启动一个子进程。所有子进程应执行相同的代码。子进程应执行一个简单的循环，以每秒 5 的速率从 100 开始向下计数“燃料”。每 3 秒，它应通过打印行“Bomber N to base, # fuel left,”来报告其燃料状态，其中 N 是子进程的进程 ID。在接收到信号 SIGUSR1 时，子进程应打印行“Bomber N to base, bombs away!”，其中 N 是子进程的进程 ID。在接收到信号 SIGUSR2 时，子进程应“加油”，将其燃料值重置为 100。在燃料耗尽时，子进程应向主进程发送信号 SIGUSR2，然后退出。

主进程必须维护子进程 ID 列表。给定 bomb N 命令，主进程应向子进程 ID = N 发送信号 SIGUSR1。给定 refuel N 命令，主进程应向子进程 ID = N 发送信号 SIGUSR2。给定 status 命令，主进程应列出子进程 ID。在接收到 SIGUSR2 信号时，主进程应打印“SOS! Plane has crashed!”。主进程不会知道哪个子进程发送了信号，因此如果发生这种情况，状态列表此后将出错。

- 9. 什么是套接字？绑定套接字是什么意思？

- 10. ntohs() 及相关函数转换多字节整数的字节序以用于网络传输，确保在网络一侧，它们始终以最高有效字节优先存储。编写一个程序，提示用户输入一个 32 位整数值。然后程序应打印出相同字节但按逆序排列的值。例如，如果用户输入 257，程序应打印出 16842752。（提示：如果用户输入 168427522，程序应该打印出什么？）

- 11. 编写两个程序，一个客户端和一个服务器，以通过网络实现文件传输。启动时，服务器应监听并等待客户端连接到它。客户端应连接到服务器，然后进入一个循环。在此循环中，用户应能够输入“get [file]”、“put [file]”或“quit”。第一个选项应导致服务器发送指定文件包含的字节。客户端应在本地打开同名文件并保存接收到的字节。第二个选项应以相反的方式以相同方式工作，导致文件副本保存在服务器上。第三个选项退出客户端。两个程序可以在同一系统上运行，并且它们的 IP 和端口可以硬编码，但它们应在不同目录中运行，以便可以测试文件操作。如果请求的文件不存在，或者无法连接到服务器，客户端应报告适当的错误消息。

