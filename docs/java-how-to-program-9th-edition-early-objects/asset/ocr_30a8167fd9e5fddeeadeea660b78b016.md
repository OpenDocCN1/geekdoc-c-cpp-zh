![](bbox=[0.156, 0.106, 0.52, 0.278])

Client window after sending packet to Server and receiving packet back from Server

Fig. 27.12 | Class that tests the Client. (Part 2 of 2)

# Method waitForPackets

Client method waitForPackets (lines 81–107) uses an infinite loop to wait for packets from the server. Line 91 blocks until a packet arrives. This does not prevent the user from sending a packet, because the GUI events are handled in the event-dispatch thread. It only prevents the while loop from continuing until a packet arrives at the Client. When a packet arrives, line 91 stops it in receivePacket, and lines 94–99 call method displayMessage (declared at lines 110–121) to display the packet’s contents in the text area.

# 27.8 Client/Server Tic-Tac-Toe Using a Multithreaded Server

This section presents the popular game Tic-Tac-Toe implemented by using client/server techniques with stream sockets. The program consists of a TicTacToeServer application (Figs. 27.13–27.14) that allows two TicTacToeClient applications (Figs. 27.17–27.16) to connect to the server and play Tic-Tac-Toe. Sample applications are shown in Fig. 27.17.

# TicTacToeServer Class

As the TicTacToeServer receives each client connection, it creates an instance of inner-class Player (Fig. 27.13, lines 182–304) to process the client in a separate thread. These threads enable the clients to play the game independently. The first client to connect to the server is player X and the second is player O. Player X makes the first move. The server maintains the information about the board so it can determine if a player’s move is valid.

```
1 // Fig. 27.13: TicTacToeServer.java
2 // Server side of client/server Tic-Tac-Toe program.
3 import java.awt.BorderLayout;
4 import java.net.ServerSocket;
5 import java.net.Socket;
6 import java.io.*;
7 import java.util.concurrent.*;
8 import java.util.Formatter;
9 import java.util.Scanner;
10 import java.util.concurrent.ExecutorService;
```

Fig. 27.13 | Server side of client/server Tic-Tac-Toe program. (Part 1 of 7.)