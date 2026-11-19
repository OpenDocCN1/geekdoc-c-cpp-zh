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
```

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
                ouser.dos.writeUTF(output)
                ouser.dos.flush()
            }
        }
        doChat(user)
    } else {
        users.remove(user.name)
    }
}
```
```

```
```scala
@tailrec private def checkQuit() {
    if(readline() != ":quit") checkQuit()
}
```
```

The main method gets a port number, then starts the server in a separate thread. The main thread waits for input from the user.