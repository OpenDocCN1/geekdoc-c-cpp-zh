```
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
```

Here's an explanation of the more confusing aspects of this program:

+   -> 13 Connecting to a server is a complicated enough procedure that I baked it in a separate method named getSocket. This method prompts the user for a host name and doesn't return until the user enters one that the program can connect to. The port number is passed as a parameter, and the return value is a Socket object that's connected to the server. (The nitty-gritty details about how this method works start with line 50.)

+   -> 20 This statement gets a Scanner object that can be used to read data from the client via the socket's input stream.

+   -> 23 This statement gets a PrintWriter object that can be used to send data to the client via the socket's output stream.

+   -> 26 After it's connected, the server sends a welcome message. This message is helpful to users connected via telnet, but it isn't very useful for a client program such as this one. So this statement simply uses the Scanner object to read the line from the input stream and discards it.

Because the welcome message includes the version number for the server, the program could read the line and check it to make sure you're connected to a current version of the server. I don't think there will be much demand for additional features in BartServer, though, so you don't have to worry about version checking.

+   -> 29 The server also sends a line of helpful instructions that you need to read from the stream and discard.

+   -> 32 This line sends the word get to the server. That's how the client program asks the server to send back a randomly selected sentence.

+   -> 33 After sending the get request, the client reads the next line of data from the socket input stream. Note that if delays occur because the network is slow, the nextLine method simply waits until the line has been sent.

![](bbox=[0.13, 0.73, 0.2, 0.81])