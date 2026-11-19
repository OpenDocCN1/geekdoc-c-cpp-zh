and display chat text coming from the server. Here is code that does that with a console interface.

```
package scalabook.chat

import java.net._
import java.io._
import actors.Actor.actor
import annotation.tailrec

/**
 * This application runs a server for a chat room that demonstrates the use of
 * socket based networking.
 */
object ChatClient {
  def main(args : Array[String]) {
    if(args.isEmpty) {
      println("Usage: scala ChatClient host [port]")
    } else {
      val port = if(args.length>1) args(1).toInt else 8000
      val sock = new Socket(args(0), port)
      val dis = new DataInputStream(new BufferedInputStream(sock.getInputStream()))
      val dos = new DataOutputStream(new
        BufferedOutputStream(sock.getOutputStream()))
      println("What is your handle for the chat room?")
      val name = readLine()
      dos.writeUTF(name)
      dos.flush()
      val response = dis.readUTF()
      if(response==":quit") {
        actor { incoming(dis) }
        println("Welcome! Begin chatting.")
        outgoing(dos)
      } else {
        println("The server has rejected you.")
      }
      sock.close()
      sys.exit(0)
    }
  }

  @tailrec private def incoming(dis:DataInputStream) {
    val line = dis.readUTF()
    println(line)
    incoming(dis)
  }

  @tailrec private def outgoing(dos:DataOutputStream) {
    print("> ")
    val input = readLine().trim
    dos.writeUTF(input)
    dos.flush()
    if(input!=":quit") outgoing(dos)
  }
}
```