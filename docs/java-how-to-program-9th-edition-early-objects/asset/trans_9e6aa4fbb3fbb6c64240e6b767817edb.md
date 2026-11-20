

```java
} // end anonymous inner class
); // end call to SwingUtilities.invokeLater
} // end method setMark

// send message to server indicating clicked square
public void sendClickedSquare( int location )
{
   // if it is my turn
   if ( myTurn )
   {
      output.format( "%d\n", location ); // send location to server
      output.flush();
      myTurn = false; // not my turn any more
   } // end if
} // end method sendClickedSquare

// set current Square
public void setCurrentSquare( Square square )
{
   currentSquare = square; // set current square to argument
} // end method setCurrentSquare

// private inner class for the squares on the board
private class Square extends JPanel
{
   private String mark; // mark to be drawn in this square
   private int location; // location of square

   public Square( String squareMark, int squareLocation )
   {
      mark = squareMark; // set mark for this square
      location = squareLocation; // set location of this square

      addMouseListener(
         new MouseAdapter()
         {
            public void mouseReleased( MouseEvent e )
            {
               setCurrentSquare( Square.this ); // set current square

               // send location of this square
               sendClickedSquare( getSquareLocation() );
            } // end method mouseReleased
         } // end anonymous inner class
      ); // end call to addMouseListener
   } // end Square constructor

   // return preferred size of Square
   public Dimension getPreferredSize()
   {
      return new Dimension( 30, 30 ); // return preferred size
   } // end method getPreferredSize
```

234
    // 返回 Square 的最小尺寸
    public Dimension getMinimumSize()
    {
       return getPreferredSize(); // 返回首选尺寸
    } // 结束方法 getMinimumSize

    // 为 Square 设置标记
    public void setMark( String newMark )
    {
       mark = newMark; // 设置方块的标记
       repaint(); // 重绘方块
    } // 结束方法 setMark

    // 返回 Square 位置
    public int getSquareLocation()
    {
       return location; // 返回方块位置
    } // 结束方法 getSquareLocation

    // 绘制 Square
    public void paintComponent( Graphics g )
    {
       super.paintComponent( g );

       g.drawRect( 0, 0, 29, 29 ); // 绘制方块
       g.drawString( mark, 11, 20 ); // 绘制标记
    } // 结束方法 paintComponent
  } // 结束内部类 Square
} // 结束类 TicTacToeClient

图 27.15 | 客户端/服务器井字棋程序的客户端部分。（第 6 部分，共 6 部分。）

```java
1 // Fig. 27.16: TicTacToeClientTest.java
2 // Test class for Tic-Tac-Toe client.
3 import javax.swing.JFrame;
4
5 public class TicTacToeClientTest
6 {
7    public static void main( String[] args )
8    {
9       TicTacToeClient application; // declare client application

      // if no command line args
      if ( args.length == 0 )
         application = new TicTacToeClient( "127.0.0.1" ); // localhost
      else
         application = new TicTacToeClient( args[ 0 ] ); // use args

      application.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
   } // end main
} // end class TicTacToeClient
```

图 27.16 | 井字棋客户端的测试类。

如果收到的消息是“Valid move.”，则第 134–135 行显示消息“Valid move, please wait.”并调用方法 setMark（第 173–184 行）在当前方块（用户单击的那个方块）中设置客户端的标记，使用 SwingUtilities 方法 invokeLater 以确保 GUI 更新在事件分派线程中发生。如果收到的消息是“Invalid move, try again.”，则第 139 行显示该消息，以便用户可以单击不同的方块。如果收到的消息是“Opponent move.”，则第 144 行从服务器读取一个整数，指示对手移动到了哪里，第 149–150 行在棋盘的该方块中放置一个标记（同样使用 SwingUtilities 方法 invokeLater 以确保 GUI 更新在事件分派线程中发生）。如果收到任何其他消息，则第 155 行仅显示该消息。

![](img/7bdfb16b216e105fe58410de9f72b932_1201_0.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1201_1.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1201_2.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1201_3.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1201_4.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1201_5.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1202_0.png)

![](img/7bdfb16b216e105fe58410de9f72b932_1202_1.png)

图 27.17 | 客户端/服务器井字棋程序的示例输出。（第 2 部分，共 2 部分。）

## 27.9 [网络奖励] 案例研究：DeitelMessenger

本案例研究可于 www.deitel.com/books/jhtp/ 查阅。聊天室提供了一个中心位置，用户可以通过短文本消息相互聊天。每个参与者都可以看到其他用户发布的所有消息，每个用户都可以发布消息。本案例研究整合了您迄今所学的许多 Java 网络、多线程和 Swing GUI 特性，以构建一个在线聊天系统。我们还介绍了多播，它使应用程序能够将 DatagramPackets 发送给客户端组。

DeitelMessenger 案例研究是一个重要的应用程序，它使用了许多中级 Java 特性，例如使用 Sockets、DatagramPackets 和 MulticastSockets 进行网络通信、多线程和 Swing GUI。本案例研究还通过将接口与实现分离，并使开发人员能够支持不同的网络协议和提供不同的用户界面，来展示良好的软件工程实践。阅读本案例研究后，您将能够构建更重要的网络应用程序。

## 27.10 总结

在本章中，您学习了 Java 网络编程的基础知识。我们从一个简单的小应用程序和应用程序开始，Java 在其中为您执行网络操作。然后，您学习了通过网络发送数据的两种不同方法——使用 TCP/IP 的基于流的网络和使用 UDP 的基于数据报的网络。我们展示了如何使用基于流和基于数据报的网络构建简单的客户端/服务器聊天程序。然后，您看到了一个客户端/服务器井字棋游戏，它使两个客户端能够通过与维护游戏状态和逻辑的多线程服务器交互来进行游戏。在下一章中，您将学习基本的数据库概念、如何使用 SQL 与数据库中的数据交互，以及如何使用 JDBC 使 Java 应用程序能够操作数据库数据。

## 摘要

### 第 27.1 节 简介

- Java 提供流套接字和数据报套接字（第 1119 页）。使用流套接字（第 1119 页）时，一个进程会与另一个进程建立连接（第 1119 页）。在连接建立期间，数据以流的形式在进程之间流动。流套接字被认为提供面向连接的服务（第 1119 页）。用于传输的协议是流行的 TCP（传输控制协议；第 1119 页）。

- 使用数据报套接字（数据报套接字）时，会传输单个信息包。UDP（用户数据报协议；第 1119 页）是一种无连接服务，不保证数据包不会丢失、重复或乱序到达。

### 第 27.2 节 操作 URL

- HTTP 协议（第 1120 页）使用 URL（第 1120 页）来定位 Internet 上的数据。常见的 URL 表示文件或目录，可以表示数据库查找和 Internet 搜索等复杂任务。表示网站或网页的 URL 称为 URL（第 1120 页）。

- Applet 方法 getAppletContext（第 1124 页）返回一个表示小应用程序正在运行的浏览器的 AppletContext（第 1120 页）。Applet 方法 showDocument（第 1120 页）接收一个 URL 并将其传递给 AppletContext，后者显示相应的 Web 资源。showDocument 的第二个版本使小应用程序能够指定显示 Web 资源的目标帧（第 1124 页）。

### 第 27.3 节 读取 Web 服务器上的文件

- JEditorPane（第 1125 页）的 setPage 方法（第 1127 页）下载其参数指定的文档并显示它。

- 通常，HTML 文档包含指向 Web 上其他文档的超链接。如果 HTML 文档显示在不可编辑的 JEditorPane 中，并且用户单击超链接（第 1127 页），则会发生 HyperlinkEvent（第 1125 页）并通知 HyperlinkListeners。

- HyperlinkEvent 方法 getEventType（第 1127 页）确定事件类型。HyperlinkEvent 包含嵌套类 EventType（第 1127 页），用于确定事件类型 ACTIVATED、ENTERED 和 EXITED。HyperlinkEvent 方法 getURL（第 1127 页）获取超链接表示的 URL。

### 第 27.4 节 使用流套接字建立简单服务器

- 基于流的连接（第 1119 页）使用 Socket 对象（第 1128 页）进行管理。

- ServerSocket 对象（第 1128 页）建立服务器（第 1119 页）等待客户端（第 1119 页）连接的端口（第 1128 页）。ServerSocket 方法 accept（第 1128 页）会无限期等待来自客户端的连接，并在建立连接时返回一个 Socket 对象。

- Socket 方法 getOutputStream 和 getInputStream（第 1129 页）分别获取 Socket 的 OutputStream 和 InputStream 的引用。方法 close（第 1129 页）终止连接。

### 第 27.5 节 使用流套接字建立简单客户端

- 在创建 Socket 对象时指定服务器名称和端口号（第 1128 页），以使其能够将客户端连接到服务器。失败的连接尝试会抛出 IOException。

- InetAddress 方法 getByName（第 1142 页）返回一个包含指定计算机 IP 地址的 InetAddress 对象（第 1136 页）。InetAddress 方法 getLocalHost（第 1142 页）返回一个包含执行程序的本地计算机 IP 地址的 InetAddress 对象。

### 第 27.7 节 数据报：无连接客户端/服务器交互

- 面向连接的传输类似于电话系统——您拨号并获得与您想通话的人的电话的连接。在通话期间，连接始终保持，即使您不说话。

- 使用数据报的无连接传输（第 1142 页）类似于邮政服务投递的邮件。一封无法装入一个信封的大消息可以分解为单独的消息片段，分别放入按顺序编号的不同信封中。然后所有信件一次性邮寄。它们可能按顺序到达、乱序到达或根本不到达。

