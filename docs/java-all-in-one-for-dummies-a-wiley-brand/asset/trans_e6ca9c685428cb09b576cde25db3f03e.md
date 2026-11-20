

## 清单 2-2: BartQuote 类

```java
import java.util.ArrayList;

public class BartQuote
{
    ArrayList<String> q = new ArrayList<String>();

    public BartQuote()
    {
        q.add("I will not waste chalk.");
        q.add("I will not skateboard in the halls.");
        q.add("I will not burp in class.");
        q.add("I will not instigate a revolution.");
        q.add("It's potato, not potate.");
        q.add("I will not encourage others to fly.");
        q.add("Tar is not a plaything.");
        q.add("I will not sell school property.");
        q.add("I will not conduct my own fire "
            + "drills.");
        q.add("I will not get very far with this "
            + "attitude.");
        q.add("I will not sell land in Florida.");
        q.add("I will not grease the monkey bars.");
        q.add("I will not hide behind the Fifth "
            + "Amendment.");
        q.add("I am not a dentist.");
        q.add("I will finish what I sta");
        q.add("I will not fly.");
        q.add("I will not aim for the head.");
        q.add("I will not expose the ignorance "
            + "of the faculty.");
        q.add("I will not conduct my own fire "
            + "drills.");
        q.add("I will not fake seizures.");
        q.add("This punishment is not boring "
            + "and meaningless.");
    }

    public String getQuote()
    {
        int i = (int) (Math.random() * q.size());
        return q.get(i);
    }
}
```

此类的关键点如下：

- 句子存储在名为 q 的 ArrayList 对象中。如果你还没有阅读过 ArrayList 类的内容，请立即（马不停蹄地）去阅读 Book IV，第 3 章。
- BartQuote 构造函数使用 ArrayList 类的 add 方法将 20 个句子添加到列表中。
- getQuote 方法从列表中随机返回一个句子。Math.random 用于计算随机数。（有关 Math.random 的更多信息，请参阅 Book II，第 3 章。）

## BartServer 程序

BartServer 程序是在服务器计算机上运行的程序，用于为需要的客户端提供随机选取的黑板句子。该程序如清单 2-3 所示。

## 清单 2-3: BartServer 程序

```java
import java.net.*;
import java.util.*;
import java.io.*;

public class BartServer
{
    public static void main(String[] args)
    {
        int port = 1234;
        BartQuote bart = new BartQuote();
        try
        {
            System.out.println("BartServer 1.0");
            System.out.println("Listening on port " + port);
            ServerSocket ss;
            ss = new ServerSocket(port);
            Socket s;
            s = ss.accept();

            String client;
            client = s.getInetAddress().toString();
            System.out.println("Connected to " + client);

            Scanner in;
            in = new Scanner(s.getInputStream());
            PrintWriter out;
            out = new PrintWriter(s.getOutputStream(),
                    true);

            out.println("Welcome to BartServer 1.0");
            out.println("Enter GET to get a quote "
                    + "or BYE to exit.");

            while (true)
            {
            String input = in.nextLine();
            if (input.equalsIgnoreCase("bye"))
                break;
            else if (input.equalsIgnoreCase("get"))
            {
                out.println(bart.getQuote());
                System.out.println("Serving " + client);
            }
            else
                out.println("Huh?");
            }
            out.println("So long, suckers!");
            s.close();
            System.out.println(
                "Closed connection to " + client);
        }
        catch (Exception e)
        {
            e.printStackTrace();
        }
    }
}
```

以下段落将带你了解此程序的关键部分：

- 此程序以 import 语句开头，用于导入 java.net 包。还要注意，已导入 java.io 包。稍后在本程序中，你会看到该程序使用了 PrintWriter 类。你已经熟悉这个类：System.out 是一个 PrintWriter 对象。
- port 变量存储服务器通信所用的端口。该变量被硬编码为值 1234，但你也可以同样轻松地要求用户输入端口号，或从配置文件中读取它。
- 此行创建 BartQuote 类的新实例，并将其赋给名为 bart 的变量。
- 此行和下一行声明一个 ServerSocket 变量，并使用 port 变量创建一个新的 ServerSocket 对象。因此，此 ServerSocket 对象可用于在端口 1234 上建立客户端连接。
- 此行声明一个 Socket 变量。然后下一行使用 ServerSocket 对象的 accept 方法等待客户端连接到端口 1234。当客户端连接时，会创建一个 Socket 对象并将其赋给变量 s。
- 此语句使用 Socket 对象的 getInetAddress 方法获取表示客户端 IP 地址的 InetAddress 对象。然后它使用 InetAddress 对象的 toString 方法创建一个显示客户端地址的字符串。此字符串保存到 client 变量中。
- BartServer 程序使用 Scanner 对象读取通过套接字从客户端发送的数据。在此行中，它使用套接字的 getInputStream 方法获取套接字的标准输入流。接下来，它将此输入流作为参数传递给 Scanner 构造函数，从而创建一个在套接字输入流上工作的 Scanner 对象。然后你可以使用由 in 变量引用的 Scanner 对象来获取客户端发送到服务器的命令。
- 你执行类似的操作来获取一个 PrintWriter 对象，该对象可以通过套接字向客户端发送数据。getOutputStream 方法获取一个标准输出流，该流用作 PrintWriter 构造函数的参数。然后将此 PrintWriter 赋给名为 out 的变量。
- 这些行将问候消息发送到客户端。
- while 循环处理来自客户端的命令，直到输入 bye 命令。这样，客户端可以请求任意数量的黑板句子。
- Scanner 对象用于从客户端获取一行输入。然后使用嵌套 if 语句检查客户端输入。如果客户端发送了 bye，break 语句将跳出 while 循环。如果客户端发送了 get，则调用 BartQuote 对象的 getQuote 方法获取随机引语，并通过 println 命令将引语发送到客户端。如果用户输入其他内容，服务器将返回 Huh?。
- 当循环结束时，程序显示告别消息并关闭套接字连接。
- Socket 类的大多数方法在套接字连接出错时会抛出异常。这就是为什么 main 方法中的大多数语句都包含在 try 块中的原因。如果抛出异常，将调用 e.printStackTrace 以在控制台上打印有关异常的详细信息。

你可能已经注意到，BartServer 程序在运行时会在其控制台窗口中显示各种状态消息。当客户端连接时，它会显示一条显示客户端 IP 地址的消息；当客户端请求引语时，它会在控制台上显示一条消息。以下是 BartServer 的典型控制台屏幕，显示客户端连接、请求三条引语，然后断开连接：

```
BartServer 1.0
Listening on port 1234
Connected to /127.0.0.1
Serving /127.0.0.1
Serving /127.0.0.1
Serving /127.0.0.1
Closed connection to /127.0.0.1
```

作为网络服务器程序，这个程序相当简单。不过，它说明了网络服务器编程的基本技术。许多服务器程序主要由一个大的 while 循环组成，该循环获取来自客户端的输入，检查输入以查看客户端想要做什么，执行客户端要求的操作，然后将一些输出发送回客户端。

注意：运行此程序时，您可能会收到防火墙警告消息。如果运行 BartServer 程序时收到防火墙警告，可以安全地忽略该警告消息。

## BartClient 程序

前一部分向你展示了如何使用 telnet 连接到 BartServer 程序以与服务器交互。本部分介绍了一个与 BartServer 服务器通信的客户端程序。该程序首先询问用户主机名；然后连接到该主机上的 BartServer，请求一个引语，并在计算机控制台上显示该结果 20 次（仿佛控制台就是一块黑板）。

图 2-1 显示了此程序的典型执行情况。此处我输入了 localhost 作为 BartServer 主机。localhost 在同一计算机系统上一起测试客户端和服务器时很有用。此程序的 Java 代码如清单 2-4 所示。

![](img/a7a3ea72276c112c1453bb006c12f3e8_514_0.png)

图 2-1: 运行 BartClient 程序。

