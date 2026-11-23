```
+ " [FINAL] ");
            sender.Send(encodedMessage);
            int totalBytes = 0;
            Console.WriteLine("Message provided from server: {0}",
                Encoding.ASCII.GetString(receivedBytes,
                0, totalBytesReceived);
            sender.Shutdown(SocketShutdown.Both);
            sender.Close();
            Console.ReadLine();
        }
    }
}
```

In this example, an IPEndPoint object is created using the IP address of *localhost* as well as port 2112 as required by the server console application. In this case, a socket is created and the `Connect` method is called. After the socket is opened and connected to the server console application socket instance, a string of text is sent to the server application using the `Send` method. Because the server application is going to return a message, the `Receive` method is used to grab this message (placing it in a byte array). From there, the byte array is converted into a string and displayed in the console application before the socket is shut down. Running this application produces the results shown in Figure 26-13.

![](bbox=[0.13, 0.39, 0.73, 0.7])

# FIGURE 26-13

Reviewing the two console applications in the figure, you can see that the server application opens and awaits incoming messages. The incoming message is sent from the client application, and the string sent is then displayed by the server application. The server application waits for other messages to come in, even after the first message is received and displayed. To confirm this, shut down the client application and rerunning the server application. You will see that the server application again displays the message received.

# WebSockets

The WebSocket protocol is used for full duplex, bidirectional communication. Typically this communication would be between a browser and a web server, but just about any client could support the use of WebSockets. The WebSocket API is being standardized by the W3C and the protocol has been standardized by the IETF (Internet Engineering Task Force) in RFC 6455.