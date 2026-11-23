# Transmitting Data Using Bluetooth Sockets

Once a connection has been established, you will have a Bluetooth Socket on both the client and the server devices. From this point onward there is no significant distinction between them; you can send and receive data using the Bluetooth Socket on both devices.

Data transfer across Bluetooth Sockets is handled via standard Java InputStream and OutputStream objects, which you can obtain from a Bluetooth Socket using the appropriately named getInputStream and getOutputStream methods, respectively.

Listing 13-11 shows two simple skeleton methods, the first used to send a string to a remote device using an Output Stream, and the second to listen for incoming strings using an Input Stream. The same technique can be used to transfer any streamable data.

```
**LISTING 13-11: Sending and receiving strings using Bluetooth Sockets**

```java
private void sendMessage(String message) {
    OutputStream outStream;
    try {
        outStream = socket.getOutputStream();
    }
    // Add a stop character.
    message = (message + " *").getBytes();
    byteArray[byteArray.length - 1] = 0;
    outStream.write(byteArray);
} catch (IOException e) {
    return;
}
}

private String listenForMessage() {
    String result = "";
    int bufferSize = 1024;
    byte[] buffer = new byte[bufferSize];
    try {
        InputStream instream = socket.getInputStream();
        int bytesRead = -1;
        while (true) {
            bytesRead = instream.read(buffer);
            if (bytesRead == -1) {
                while ((bytesRead == bufferSize) && (buffer[bufferSize-1] != 0)) {
                    message = message + new String(buffer, 0, bytesRead);
                    bytesRead = instream.read(buffer);
                }
                message = message + new String(buffer, 0, bytesRead - 1);
                return result;
            }
        }
    }
}
```
```

![](bbox=[0.03, 0.34, 0.08, 0.39])