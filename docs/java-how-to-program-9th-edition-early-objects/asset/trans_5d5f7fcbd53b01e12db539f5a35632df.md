

```java
23 super( "Simple Web Browser" );
24
25 // create enterField and register its listener
26 enterField = new JTextField( "Enter file URL here" );
27 enterField.addActionListener(
28 new ActionListener()
29 {
30 // get document specified by user
31 public void actionPerformed( ActionEvent event )
32 {
33 getThePage( event.getActionCommand() );
34 } // end method actionPerformed
35 } // end inner class
36 ); // end call to addActionListener
37
38 add( enterField, BorderLayout.NORTH );
39
40 contentsArea = new JEditorPane(); // create contentsArea
41 contentsArea.setEditable( false );
42 contentsArea.addHyperlinkListener(
43 new HyperlinkListener()
44 {
45 // if user clicked hyperlink, go to specified page
46 public void hyperlinkUpdate( HyperlinkEvent event )
47 {
48 if ( event.getEventType() ==
49 HyperlinkEvent.EventType.ACTIVATED )
50 getThePage( event.getURL().toString() );
51 } // end method hyperlinkUpdate
52 } // end inner class
53 ); // end call to addHyperlinkListener
54
55 add( new JScrollPane( contentsArea ), BorderLayout.CENTER );
56 setSize( 400, 300 ); // set size of window
57 setVisible( true ); // show window
58 } // end ReadServerFile constructor
59
60 // load document
61 private void getThePage( String location )
62 {
63 try // load document and display location
64 {
65 contentsArea.setPage( location ); // set the page
66 enterField.setText( location ); // set the text
67 } // end try
68 catch ( IOException ioException )
69 {
70 JOptionPane.showMessageDialog( this,
71 "Error retrieving specified URL", "Bad URL",
72 JOptionPane.ERROR_MESSAGE );
73 } // end catch
74 } // end method getThePage
75 } // end class ReadServerFile
```

```java
// Fig. 27.4: ReadServerFileTest.java
// Create and start a ReadServerFile.
import javax.swing.JFrame;

public class ReadServerFileTest
{
   public static void main( String[] args )
   {
      ReadServerFile application = new ReadServerFile();
      application.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
   } // end main
} // end class ReadServerFileTest
```

![](img/7bdfb16b216e105fe58410de9f72b932_1164_0.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1164_1.png)

图 27.4 ReadServerFile 的测试类。

应用程序类 ReadServerFile 包含 JTextField enterField，用户在其中输入要读取的文件的 URL，以及 JEditorPane contentsArea 用于显示文件内容。当用户在 enterField 中按下 Enter 键时，应用程序会调用方法 actionPerformed（第 31–34 行）。第 33 行使用 ActionEvent 方法 getActionCommand 获取用户在 JTextField 中输入的字符串，并将该字符串传递给实用方法 getThePage（第 61–74 行）。

第 65 行调用 JEditorPane 方法 setPage 以下载 location 指定的文档并在 JEditorPane 中显示它。如果下载文档时出错，方法 setPage 会抛出 IOException。此外，如果指定了无效 URL，则会发生 MalformedURLException（IOException 的子类）。如果文档加载成功，第 66 行会在 enterField 中显示当前位置。

通常，HTML 文档包含超链接，单击后可快速访问 Web 上的另一文档。如果 JEditorPane 包含 HTML 文档且用户单击超链接，则 JEditorPane 会生成一个 HyperlinkEvent（包 javax.swing.event），并通知所有已注册的 HyperlinkListener（包 javax.swing.event）该事件。第 42–53 行注册一个 HyperlinkListener 来处理 HyperlinkEvents。当发生 HyperlinkEvent 时，程序会调用方法 hyperlinkUpdate（第 46–51 行）。第 48–49 行使用 HyperlinkEvent 方法 getEventType 来确定 HyperlinkEvent 的类型。类 HyperlinkEvent 包含一个名为 EventType 的公共嵌套类，该类声明了三个静态 EventType 对象，用于表示超链接事件类型。ACTIVATED 表示用户单击了超链接以更改网页，ENTERED 表示用户将鼠标移到超链接上，EXITED 表示用户将鼠标从超链接上移开。如果超链接处于 ACTIVATED 状态，第 50 行使用 HyperlinkEvent 方法 getURL 来获取超链接表示的 URL。方法 toString 将返回的 URL 转换为可传递给实用方法 getThePage 的字符串。

**外观与风格观察 27.1**
仅当 JEditorPane 可编辑时，才会生成 HyperlinkEvents。

## 27.4 使用流套接字建立简单服务器

迄今讨论的两个示例使用高级 Java 网络功能在应用程序之间进行通信。在这些示例中，建立客户端与服务器之间的连接并非你的责任。第一个程序依赖 Web 浏览器与 Web 服务器通信。第二个程序依赖 JEditorPane 来执行连接。本节开始讨论创建可以相互通信的自定义应用程序。

### 步骤 1：创建 ServerSocket

在 Java 中建立简单服务器需要五个步骤。步骤 1 是创建 ServerSocket 对象。对 ServerSocket 构造函数的调用，例如

```
ServerSocket serverSocket = new ServerSocket( portNumber, queueLength );
```

注册一个可用的 TCP 端口号，并指定可以等待连接到服务器的客户端的最大数量（即队列长度）。客户端使用端口号在服务器计算机上定位服务器应用程序。这通常称为握手点。如果队列已满，服务器会拒绝客户端连接。构造函数建立服务器等待客户端连接的端口——这一过程称为将服务器绑定到端口。每个客户端都会请求通过此端口连接到服务器。同一时间只能有一个应用程序绑定到服务器上的特定端口。

**软件工程观察 27.1**
端口号可以在 0 到 65,535 之间。大多数操作系统将 1024 以下的端口号保留给系统服务（例如，电子邮件和万维网服务器）。通常，这些端口不应在用户程序中指定为连接端口。事实上，某些操作系统需要特殊访问权限才能绑定到 1024 以下的端口号。

### 步骤 2：等待连接

程序使用 Socket 对象管理每个客户端连接。在步骤 2 中，服务器会无限期（或阻塞）地监听客户端的连接尝试。要监听客户端连接，程序会调用 ServerSocket 方法 accept，如下所示

```
Socket connection = server.accept();
```

当与客户端建立连接时，这将返回一个 Socket。Socket 允许服务器与客户端交互。与客户端的交互实际上发生在与握手点不同的服务器端口上。这允许步骤 1 中指定的端口在多线程服务器中再次用于接受另一个客户端连接。我们将在第 27.8 节中演示此概念。

### 步骤 3：获取 Socket 的 I/O 流

步骤 3 是获取 OutputStream 和 InputStream 对象，这些对象使服务器能够通过发送和接收字节与客户端通信。服务器通过 OutputStream 向客户端发送信息，并通过 InputStream 从客户端接收信息。服务器在 Socket 上调用方法 getOutputStream 以获取 Socket 的 OutputStream 的引用，并在 Socket 上调用方法 getInputStream 以获取 Socket 的 InputStream 的引用。

流对象可以分别使用 OutputStream 的方法 write 和 InputStream 的方法 read 来发送或接收单个字节或字节序列。通常，发送或接收原始类型的值（例如，int 和 double）或 Serializable 对象（例如，Strings 或其他可序列化类型）比发送字节更有用。在这种情况下，我们可以使用第 17 章中讨论的技术，将其他流类型（例如，ObjectOutputStream 和 ObjectInputStream）包装在与 Socket 关联的 OutputStream 和 InputStream 之上。例如，

```
ObjectInputStream input =
    new ObjectInputStream( connection.getInputStream() );
ObjectOutputStream output =
    new ObjectOutputStream( connection.getOutputStream() );
```

建立这些关系的妙处在于，服务器写入 ObjectOutputStream 的任何内容都会通过 OutputStream 发送，并在客户端的 InputStream 中可用；客户端写入其 OutputStream（带有相应的 ObjectOutputStream）的任何内容都可以通过服务器的 InputStream 获得。网络上的数据传输是无缝的，并且完全由 Java 处理。

### 步骤 4：执行处理

步骤 4 是处理阶段，服务器和客户端在此阶段通过 OutputStream 和 InputStream 对象进行通信。

### 步骤 5：关闭连接

在步骤 5 中，传输完成后，服务器通过在流和 Socket 上调用 close 方法来关闭连接。

![](img/7bdfb16b216e105fe58410de9f72b932_1166_0.png)

**软件工程观察 27.2**

使用套接字时，网络 I/O 在 Java 程序中看起来类似于顺序文件 I/O。套接字隐藏了网络编程的大部分复杂性。

![](img/7bdfb16b216e105fe58410de9f72b932_1166_1.png)

**软件工程观察 27.3**

多线程服务器可以获取每次 accept 调用返回的 Socket，并创建一个新线程来管理该 Socket 上的网络 I/O。或者，多线程服务器可以维护一个线程池（一组已存在的线程），准备好在创建新 Socket 时管理其上的网络 I/O。这些技术使多线程服务器能够管理许多同时的客户端连接。

![](img/7bdfb16b216e105fe58410de9f72b932_1166_2.png)

**性能提示 27.2**

在内存充足的高性能系统中，多线程服务器可以创建一个线程池，以便在创建新 Socket 时快速分配线程来处理网络 I/O。因此，当服务器接收到连接时，无需承担线程创建开销。当连接关闭时，线程会返回到线程池以供重复使用。

