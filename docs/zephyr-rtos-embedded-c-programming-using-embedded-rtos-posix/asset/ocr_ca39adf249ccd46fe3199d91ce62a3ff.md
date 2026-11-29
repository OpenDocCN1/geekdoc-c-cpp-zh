```
} while (true);
return ret;
}
```

The UDP echo server service can be tested out by running a simple Python script such as the following on a PC:

```
import socket
testMessageStart = "Test message number"
serverAddressAndPort = ("192.0.2.1", 4242)
bufferSize = 1024
# Create a client side UDP socket
with socket.socket(family=socket.AF_INET, type=socket.SOCK_DGRAM)
as UDPClientSocket:
    # Send a few test messages to the Echo Server
    for num in ("1","2","3","4","5","6","7","8","9"):
        message = testMessageStart + " " + num
        messageSize = str.encode(message)
        UDPClientSocket.sendto(messageSize,
        serverAddressAndPort)
        serverResponse = UDPClientSocket.recvfrom(bufferSize)
        response = "Echo from UDP Server{}" \\
        .format(serverResponse[0].decode("utf-8"))
        print(response)
```

In the TCP echo server code, in the file tcp.c, the functions process_tcp4() and process_tcp6() follow the same pattern as process_udp4() and process_udp6() and ultimately end up calling the tcp processing function process_tcp(). Because TCP is a connection-oriented streaming protocol, reading and writing of data over TCP are analogous to reading and writing to a file. The code for process_tcp() is different to the code for process_udp().