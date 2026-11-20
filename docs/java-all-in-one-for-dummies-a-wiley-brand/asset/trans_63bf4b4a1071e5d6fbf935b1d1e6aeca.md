

## 清单 2-4：BartClient 程序

```java
import java.net.*;
import java.util.*;
import java.io.*;

public class BartClient
{
    public static void main(String[] args)
    {
        int port = 1214;
        System.out.println("Welcome to the Bart Client\n");
        Socket s = getSocket(port);
        try
        {
            System.out.println("Connected on port " + port);
            Scanner in =
                new Scanner(s.getInputStream());
            PrintWriter out;
            out = new PrintWriter(s.getOutputStream(),
                true);
            // discard the welcome message
            in.nextLine();
            // discard the exit instructions
            in.nextLine();
            // get a quote
            out.println("get");
            String quote = in.nextLine();
            // disconnect from the server
            out.println("bye");
            s.close();
            // write the quote on the chalkboard
            for (int i = 0; i < 20; i++)
                System.out.println(quote);
        }
        catch (Exception e)
        {
            e.printStackTrace();
        }
    }

    private static Socket getSocket(int port)
    {
        Socket s;
        String host;
        InetAddress ip;
        Scanner sc = new Scanner(System.in);
        while (true)
        {
            System.out.print(
                "What server do you want to connect to?");
            host = sc.nextLine();
            try {
              ip = InetAddress.getByName(host);
              s = new Socket(ip, port);
              return s;
            }
            catch (UnknownHostException e) {
              System.out.println("The host is unknown.");
            }
            catch (IOException e) {
              System.out.println("Network error.");
            }
        }
    }
}
```

以下是对本程序中较为令人困惑之处的说明：

- 13 与服务器建立连接的过程足够复杂，因此我将其封装在一个名为 getSocket 的独立方法中。该方法会提示用户输入主机名，并且一直不返回，直到用户输入一个程序可以连接的主机名。端口号作为参数传递，返回值是一个已连接到服务器的 Socket 对象。（关于该方法工作原理的详细内容从第 50 行开始。）

- 20 该语句获取一个 Scanner 对象，可用于通过套接字的输入流从客户端读取数据。

- 23 该语句获取一个 PrintWriter 对象，可用于通过套接字的输出流向客户端发送数据。

- 26 连接建立后，服务器会发送一条欢迎消息。这条消息对通过 Telnet 连接的用户很有帮助，但对于像这样的客户端程序来说并不十分有用。因此，该语句仅使用 Scanner 对象从输入流读取该行并将其丢弃。

由于欢迎消息中包含服务器的版本号，程序可以读取该行并进行检查，以确保您连接的是当前版本的服务器。不过，我认为 BartServer 不太会对额外功能有太大需求，因此您无需担心版本检查问题。

- 29 服务器还会发送一行有用的说明，您需要从流中读取并丢弃它。

- 32 该行向服务器发送单词 get。客户端程序正是通过这种方式请求服务器返回一句随机选定的台词。

- 33 发送 get 请求后，客户端从套接字输入流读取下一行数据。请注意，如果由于网络缓慢导致延迟，nextLine 方法会一直等待，直到该行被发送。

![](img/a7a3ea72276c112c1453bb006c12f3e8_516_0.png)

- 36 拿到想要的东西（黑板台词）后，客户端程序向服务器发送 bye 命令。服务器会返回一条粗鲁的告别消息，但客户端程序对此不感兴趣，因此甚至懒得去读它。

- 37 与服务器的连接已关闭。

- 41 既然客户端程序有了写黑板台词的任务，它就使用 for 循环将该台词在黑板上写 20 次。

- 46 任何套接字 I/O 语句都可能抛出异常。这里将它们全部作为通用异常捕获，并将诊断信息发送到控制台，以便您调试可能出现的任何问题。

- 50 getSocket 方法接受端口号作为参数，并返回一个通过指定端口连接的套接字。该方法不会放弃，直到用户输入程序可以连接的主机名。

- 62 主机名从控制台读取。

- 65 调用 InetAddress 类的静态 getByName 方法，为用户输入的主机名获取 IP 地址。请注意，如果用户输入的主机名不存在，则会抛出 UnknownHostException。该异常在第 69 行捕获。

- 66 有了 IP 地址后，此行尝试使用指定的地址和端口创建一个 Socket 对象。如果无法连接到该 IP 地址和端口，此方法会抛出 IOException。

- 67 如果代码执行到此行，可以假设套接字已创建且已建立连接。因此，return 语句将套接字返回给调用者（第 13 行）。

## 使用 BartServer 2.0

上一节介绍的 BartServer 程序运作良好，但存在一个主要缺陷：它只能处理一个客户端的连接。更糟糕的是，当该客户端断开连接时，程序就会退出。这算不上一个合格的服务器。

在收到大量用户反馈后，我决定发布 BartServer 2.0，增加新功能并进行改进。BartServer 2.0 使用线程，允许多个客户端同时连接到服务器。每当有客户端连接时，就会启动一个线程来处理该客户端的任何请求。主线程继续运行，等待其他客户端连接。图 2-2 展示了 BartServer 2.0 的多线程功能。清单 2-5 显示了 BartServer 2.0 版本的代码。

![](img/a7a3ea72276c112c1453bb006c12f3e8_518_0.png)

图 2-2：BartClient 客户端众多！

## 清单 2-5：BartServer 2.0

```java
import java.net.*;
import java.io.*;
import java.util.*;

public class BartServer2
{
   public static void main(String[] args)
   {
      int port = 1234;

      BartQuote bart = new BartQuote();

      try
      {
         System.out.println("BartServer 2.0");
         System.out.println("Listening on port " + port);
         ServerSocket ss = new ServerSocket(port);

         while (true)
         {
            Socket s = ss.accept();
            System.out.println(
               "Connection established!");
            Thread t = new Thread(
               new BartThread(s, bart));
            t.start();
         }
      }
      catch (Exception e)
      {
         System.out.println("System exception!");
      }
   }
}

class BartThread implements Runnable
{
    private Socket s;
    private BartQuote bart;

    public BartThread(Socket socket, BartQuote bart)
    {
        this.s = socket;
        this.bart = bart;
    }

    public void run()
    {
        String client = s.getInetAddress().toString();
        System.out.println("Connected to " + client);
        try
        {
            Scanner in = new Scanner(s.getInputStream());
            PrintWriter out;
            out = new PrintWriter(s.getOutputStream(),
            true);

            out.println("Welcome to the Bart Server");
            out.println("Enter BYE to exit.");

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

                out.println("So long, suckers!");
                s.close();
            }
        }
        catch (Exception e)
        {
            e.printStackTrace();
        }
        System.out.println("Closed connection to " + client);
    }
}
```

