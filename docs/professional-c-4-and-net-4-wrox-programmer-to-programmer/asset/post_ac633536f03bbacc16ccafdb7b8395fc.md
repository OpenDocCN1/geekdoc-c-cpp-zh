
SocketType.Stream,
ProtocolType.Tcp);
listener.Bind(new IPEndPoint(IPAddress.Any, 2112));
listener.Listen(0);
Socket socket = listener.Accept();
Stream netStream = new NetworkStream(socket);
StreamReader reader = new StreamReader(netStream);
string result = reader.ReadToEnd();
Invoke(new UpdateDisplayDelegate(UpdateDisplay),
new object[] { result });
socket.Close();
listener.Close();
}

The Socket class requires a few more lines of code to complete the same task. For starters, the constructor arguments need to specify an IP addressing scheme for a streaming socket with the TCP protocol. These arguments are just one of the many combinations available to the Socket class. The TcpClient class can configure these settings for you. You then bind the listener socket to a port and begin to listen for incoming connections. When an incoming request arrives, you can use the Accept() method to create a new socket to handle the connection. You ultimately attach a StreamReader instance to the socket to read the incoming data, in much the same fashion as before.

The Socket class also contains a number of methods for asynchronously accepting, connecting, sending, and receiving. You can use these methods with callback delegates in the same way you used the asynchronous page requests with the WebRequest class. If you really need to dig into the internals of the socket, the GetSocketOption() and SetSocketOption() methods are available. These methods allow you to see and configure options, including timeout, time-to-live, and other low-level options. Next, this chapter looks at another example of using sockets.

## Building a Server Console Application

Looking further into the Socket class, the next example creates a console application that acts as a server for incoming socket requests. From there, a second example will be created in parallel (another console application), which sends a message to the server console application.

The first application you will build is the console application that acts as a server. This application will open a socket on a specific TCP port and listen for any incoming messages. The code for this console application is presented in its entirety here:

```
using System;
using System.Net;
using System.Net.Sockets;
using System.Text;

namespace SocketConsole
{
    class Program
    {
        static void Main()
        {
            Console.WriteLine("Starting: Creating Socket object");
            Socket listener = new Socket(AddressFamily.InterNetwork,
                SocketType.Stream,
                ProtocolType.Tcp);

            listener.Bind(new IPEndPoint(IPAddress.Any, 2112));
            listener.Listen(10);

            while (true)
            {
                Console.WriteLine("Waiting for connection on port 2112");
                Socket socket = listener.Accept();
                string receivedValue = string.Empty;

                while (true)
                {
                    byte[] receivedBytes = new byte[1024];
                    int numBytes = socket.Receive(receivedBytes);
                    Console.WriteLine("Received {0} bytes.", numBytes);
                    receivedValue += Encoding.ASCII.GetString(receivedBytes,
                        0, numBytes);

                    if (receivedValue.IndexOf("<FINAL>") > -1)
                    {
                        break;
                    }
                }

                Console.WriteLine("Received value: {0}", receivedValue);
                string replyMessage = "Message successfully received.";
                byte[] replyBytes = Encoding.ASCII.GetBytes(receivedValue);
                socket.Send(replyBytes);
                socket.Shutdown(SocketShutdown.Both);
                socket.Close();
            }

            listener.Close();
        }
    }
}
```

This example sets up a socket using the Socket class. The socket created uses the TCP protocol and is set up to receive incoming messages from any IP address using port 2112. Values that come through the open socket are written to the console screen. This consuming application will continue to receive bytes until the <FINAL> string is received. This <FINAL> string signifies the end of the incoming message, and the message can then be interpreted.

After the end of the message is received from a client, a reply message is sent to the same client. From there, the socket is closed using the Close() method, and the console application will continue to stay up until a new message is received.

## Building the Client Application

The next step is to build a client application that will send a message to the first console application. The client will be able to send any message that it wants to the server console application as long as it follows some rules that were established by this application. The first of these rules is that the server console application is listening only on a particular protocol. In the case of this server application, it is listening using the TCP protocol. The other rule is that the server application is listening only on a particular port — in this case, port 2112. The last rule is that in any message that is being sent, the last bits of the message need to end with the string <FINAL>.

The following client application follows all these rules:

```
using System;
using System.Net;
using System.Net.Sockets;
using System.Text;

namespace SocketConsoleClient
{
    class Program
    {
        static void Main()
        {
            byte[] receivedBytes = new byte[1024];
            IPEndPoint ipEnd = new IPEndPoint(IPAddress.Parse("127.0.0.1"),
                2112);
            IPEndPoint ipEndPoint = new IPEndPoint(IPAddress.Parse("127.0.0.1"), 2112);
            Console.WriteLine("Starting: Creating Socket object");
            Socket sender = new Socket(AddressFamily.InterNetwork,
                SocketType.Stream,
                ProtocolType.Tcp);
            sender.Connect(ipEndPoint);
            Console.WriteLine("Successfully connected to {0}",
                sender.RemoteEndPoint.ToString());
            string sendingMessage = "Hello World Socket Test";
            Console.WriteLine("Creating message: Hello World Socket Test");
            byte[] message = Encoding.ASCII.GetBytes(sendingMessage
                + "\r\n\r\n");
            sender.Send(message);
            int bytesRec = sender.Receive(receivedBytes);
            Console.WriteLine("Message received from server: {0}",
                Encoding.ASCII.GetString(receivedBytes, 0, bytesRec));
            sender.Shutdown(SocketShutdown.Both);
            sender.Close();
            Console.ReadLine();
        }
    }
}
```

In this example, an IPEndPoint object is created using the IP address of localhost as well as using port 2112 as required by the server console application. In this case, a socket is created and the Connect() method is called. After the socket is opened and connected to the server console application socket instance, a string of text is sent to the server application using the Send() method. Because the server application is going to return a message, the Receive() method is used to grab this message (placing it into a byte array). From there, the byte array is converted into a string and displayed in the console application before the socket is shut down.

Running this application will produce the results presented in Figure 24-13.

![](img/70ec1e507fa16a933b9a183760a019c9_725_0.png)

FIGURE 24-13

Reviewing the two console applications in the figure, you can see that the server application opens and awaits incoming messages. The incoming message is sent from the client application, and the string sent is then displayed by the server application. The server application waits for other messages to come in, even after the first message is received and displayed. You can see this for yourself by shutting down the client application and re-running the application. You will then see that the server application again displays the message received.

## SUMMARY

In this chapter, you reviewed the .NET Framework classes available in the System.Net namespace for communication across networks. You have seen some of the .NET base classes that deal with opening client connections on the network and Internet, and how to send requests to and receive responses from servers (the most obvious use of this being to receive HTML pages). By taking advantage of the WebBrowser control in .NET 4, you can easily make use of Internet Explorer from your desktop applications.

As a rule of thumb, when programming with classes in the System.Net namespace, you should always try to use the most generic class possible. For instance, using the TcpClient class instead of the Socket class isolates your code from many of the lower-level socket details. Moving one step higher, the WebRequest class allows you to take advantage of the pluggable protocol architecture of the .NET Framework. Your code will be ready to take advantage of new application-level protocols as Microsoft and other third-party developers introduce new functionality.

Finally, you learned how to use the asynchronous capabilities in the networking classes, which give a Windows Forms application the professional touch of a responsive user interface.

Now you move on to learning about Windows Services.
