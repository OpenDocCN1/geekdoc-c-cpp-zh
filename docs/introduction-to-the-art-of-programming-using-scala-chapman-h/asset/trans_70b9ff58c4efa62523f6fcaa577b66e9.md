

在聊天行中输入“quit”将终止聊天。请注意，传入消息在单独的线程中处理。该线程是使用 actor 快捷方式生成的。这样做的原因是，传入和传出消息处理都包含以 readUTF 和 readLine 形式的阻塞方法。要在单个线程中处理两者，我们将不得不编写更复杂的代码，仅在有内容可读时才读取，以防止阻塞。

传入和传出方法中包含一种我们以前未见过的新内容，即名为 @tailrec 的注解。此注解告诉 Scala 编译器，特定的递归方法应针对尾递归进行优化。如果无法做到，编译器应生成错误。这是什么意思？尾递归是一个术语，用于描述仅包含一个递归调用且在调用返回后不执行大量工作的递归函数。这类递归函数通常可以转换为 while 循环。这样，你既可以获得 while 循环的效率，又能获得递归的编程优势。如果 Scala 编译器无法将函数转换为循环，@tailrec 注解将强制报错。这一点很重要，因为你可能记得，递归调用会占用栈内存，如果递归太深，就会耗尽内存，程序会因栈溢出而崩溃。

服务器的代码稍微复杂一些，因为它有更多工作要做。它需要一个正在接受新连接的 ServerSocket、用于每个套接字以接收聊天消息的代码，以及允许运行服务器的人输入命令来停止它的代码。与客户端一样，其中一些操作涉及阻塞调用，因此多线程可能很有帮助。以下是编写代码的一种方法。

```scala
package scalabook.chat

import java.net._
import java.io._
import actors.Actor._
import annotation.tailrec
import collection.mutable
```

/**
 * 此应用程序运行一个聊天室服务器，演示基于套接字的网络的使用。
 */

```scala
object ChatServer {
  def main(args : Array[String]) {
    val port = if(args.isEmpty) 8000 else args(0).toInt
    actor { startServer(port) }
    checkQuit
    sys.exit(0)
  }
}
```

```scala
private case class User(name:String, sock:Socket, dis:DataInputStream,
dos:DataOutputStream)
private val users = new mutable.HashMap[String,User] with
mutable.SynchronizedMap[String,User] {}
```

```scala
private def startServer(port: Int) {
  val ss = new ServerSocket(port)
  while(true) {
    val sock = ss.accept()
    actor { addUser(sock) }
  }
}
```

```scala
private def addUser(sock:Socket) {
    val dis = new DataInputStream(new BufferedInputStream(sock.getInputStream()))
    val dos = new DataOutputStream(new BufferedOutputStream(sock.getOutputStream()))
    val name = dis.readUTF()
    if(users.contains(name)) {
        dos.writeUTF(":quit")
        dos.flush()
        sock.close()
    } else {
        dos.writeUTF(":accept")
        dos.flush()
        val user = User(name,sock,dis,dos)
        users += name -> user
        doChat(user)
    }
}
```

```scala
@tailrec private def doChat(user:User) {
    val input = user.dis.readUTF().trim
    if(input==":quit") {
        val index = input.indexOf("<--")
        if(index>0) {
            val oname = input.take(index).trim
            if(users.contains(oname)) {
                users(oname).dos.writeUTF(user.name+" --> "+input.drop(index+2).trim)
                users(oname).dos.flush()
            } else {
                user.dos.writeUTF(oname+" is not a valid handle.")
                user.dos.flush()
            }
        } else {
            val output = user.name+" : "+input
            for((name,user) <- users; if name!=user.name) {
                user.dos.writeUTF(output)
                user.dos.flush()
            }
        }
        doChat(user)
    } else {
        users.remove(user.name)
    }
}
```

```scala
@tailrec private def checkQuit() {
    if(readLine() != ":quit") checkQuit()
}
```

main 方法获取一个端口号，然后在单独的线程中启动服务器。主线程等待用户输入。

创建 ServerSocket 的函数会进入一个无限循环，在其中接受连接，并在使用 actor 创建的新线程中调用 addUser。这意味着每个客户端可能都在单独的线程中。实际上，actor 库处理线程，我们无法确定它会创建多少个线程来执行处理。

addUser 方法从套接字获取流并将其包装在数据流中。然后它读取一个字符串，该字符串应为该客户端的名称/句柄。请注意，服务器定义了一个名为 User 的 case class，并保留一个将名称与用户关联的可变映射。此可变映射是同步的，因此不会在涉及多个线程时出现问题。此映射使我们可以轻松确保永远不会有两个用户使用相同的句柄。它还使发送私人消息变得更加容易。读取的名称会与映射进行检查。如果映射中已将其作为键，则在关闭套接字之前告诉客户端终止。否则，它会告诉客户端已被接受，将新 User 添加到映射中，并继续执行 doChat 方法。

doChat 方法是另一个尾递归方法。它从该用户的输入流中读取并检查是否已断开连接。如果没有断开，它要么向正确的用户发送私人消息，要么遍历所有用户向每个人发送消息。如果用户退出，该用户名会从映射中移除，且不会进行递归调用。你还会看到，私人消息在此方法中处理。它在文本中查找 <-，并假设其前面的内容是用户句柄，后面的内容是要发送的消息。

在客户端和服务器的多个地方，你会看到输出流被刷新。事实上，每次写入后都会进行刷新。原因是大多数写入都很小，如果不刷新，整个内容都会留在缓冲区中。

输入这些文件并检查它们是否正常工作。如果将 "localhost" 用作机器名，你可以在单台计算机上与自己对话。使用一段时间后，你可能会注意到一些不足之处。首先，它不够美观。控制台中是纯文本。传入的聊天消息会打印在你正在输入的内容中间，这不仅会让界面有些难看，还会让使用变得困难，因为你无法跟踪自己正在写什么。

还有一些问题不仅仅是外观问题。目前允许使用任何内容作为句柄。只要你的用户不试图破坏系统，这不会造成问题。但是，有些名称可能导致不理想的行为。仅包含空白字符或在开头或结尾包含空白字符的字符串将阻止私人消息的发送。服务器在接收名称时应加入更多检查，以拒绝任何会导致问题的内容。

你可能注意到的另一个问题是，如果客户端在未输入 "quit" 的情况下断开连接，服务器中会出现异常。网络代码抛出的异常比使用文件的代码更多。此代码从不包含 try/catch，但在每次调用 readUTF 或 writeUTF 周围添加它们可能很有用。如果客户端不正常断开连接，会导致异常的是 doChat 中的第一行以及用于发送消息的 writeUTF 调用。解决办法是添加一个 try/catch 来检测链接何时失败。此时，它应停止该用户的 doChat 并将其从 users 映射中移除。此任务留作练习。

## 网络安全

计算领域中安全与信息保障的主题范围极其广泛，在我们现代的计算机驱动世界中至关重要。处理机密信息的程序需要采取措施来保护该信息。

