
Connection-oriented transmission is like the telephone system in which you dial and are given a connection to the telephone of the person with whom you wish to communicate. The connection is maintained for your phone call, even when you’re not talking.

Connectionless transmission with datagrams is more like the way mail is carried via the postal service. If a large message will not fit in one envelope, you break it into separate pieces that you place in sequentially numbered envelopes. All of the letters are then mailed at once. The letters could arrive in order, out of order or not at all (the last case is rare). The person at the receiving end reassembles the pieces into sequential order before attempting to make sense of the message.

If your message is small enough to fit in one envelope, you need not worry about the “out-of-sequence” problem, but it’s still possible that your message might not arrive. One advantage of datagrams over postal mail is that duplicates of datagrams can arrive at the receiving computer.

Figures 27.9-27.12 use datagrams to send packets of information via the User Datagram Protocol (UDP) between a client application and a server application. In the Client application (Fig. 27.11), the user types a message into a text field and presses Enter. The program converts the message into a byte array and places it in a datagram packet that’s sent to the server. The Server (Figs. 27.9–27.10) receives the packet and displays the information in it, then echoes the packet back to the client. Upon receiving the packet, the client displays the information it contains.

## Server Class

Class Server (Fig. 27.9) declares two DatagramPackets that the server uses to send and receive information and one DatagramSocket that sends and receives the packets. The constructor (lines 19–37), which is called from main (Fig. 27.10, lines 7–12), creates the GUI in which the packets of information will be displayed. Line 30 creates the DatagramSocket in a try block. Line 30 in Fig. 27.9 uses the DatagramSocket constructor that takes an integer port-number argument (5000 in this example) to bind the server to a port where it can receive packets from clients. Clients sending packets to this Server specify the same port number in the packets they send. A SocketException is thrown if the DatagramSocket constructor fails to bind the DatagramSocket to the specified port.

Common Programming Error 27.2 Specifying a port that’s already in use or specifying an invalid port number when creating a DatagramSocket results in a SocketException.

```java
// Fig. 27.9: Server.java
// Server side of connectionless client/server computing with datagrams.
import java.io.IOException;
import java.net.DatagramPacket;
import java.net.DatagramSocket;
import java.net.SocketException;
import java.awt.BorderLayout;
import java.awt.event.ActionListener;
import javax.swing.JScrollPane;
import javax.swing.JTextArea;
```

Fig. 27.9 | Server side of connectionless client/server computing with datagrams. (Part 1 of 3.)

```java
import javax.swing.SwingUtilities;

public class Server extends JFrame {
    private JTextArea displayArea; // displays packets received
    private DatagramSocket socket; // socket to connect to client

    // set up GUI and DatagramSocket
    public Server() {
        super( "Server" );

        displayArea = new JTextArea(); // create displayArea
        add( new JScrollPane( displayArea ), BorderLayout.CENTER );
        setSize( 400, 300 ); // set size of window
        setVisible( true ); // show window

        try { // create DatagramSocket for sending and receiving packets
            socket = new DatagramSocket( 5000 );
        } // end try
        catch ( SocketException socketException ) {
            socketException.printStackTrace();
            System.exit( 1 ); // terminate the application
        } // end catch
    } // end Server constructor

    // wait for packets to arrive, display data and echo packet to client
    public void waitForPackets() {
        while ( true ) {
            try { // receive packet, display contents, return copy to client
                byte[] data = new byte[ 100 ]; // set up packet
                DatagramPacket receivePacket =
                    new DatagramPacket( data, data.length );

                socket.receive( receivePacket ); // wait to receive packet

                // display information from received packet
                displayMessage( "\nPacket received: " +
                    "\nFrom host: " + receivePacket.getAddress() +
                    "\nHost port: " + receivePacket.getPort() +
                    "\nLength: " + receivePacket.getLength() +
                    "\nContaining:\n" + new String( receivePacket.getData(),
                    0, receivePacket.getLength() ) );

                sendPacketToClient( receivePacket ); // send packet to client
            } // end try
            catch ( IOException ioException )
            {
                displayMessage( ioException + "\n" );
                ioException.printStackTrace();
            } // end catch
        } // end while
    } // end method waitForPackets

    // echo packet to client
    private void sendPacketToClient( DatagramPacket receivePacket )
    throws IOException
    {
        displayMessage( "\nEchoing data to client..." );

        // create packet to send
        DatagramPacket sendPacket = new DatagramPacket(
        receivePacket.getData(), receivePacket.getLength(),
        receivePacket.getAddress(), receivePacket.getPort() );

        socket.send( sendPacket ); // send packet to client
        displayMessage( "Packet sent\n" );
    } // end method sendPacketToClient

    // manipulates displayArea in the event-dispatch thread
    private void displayMessage( final String messageToDisplay )
      SwingUtilities.invokeLater(
      new Runnable()
      {
      public void run() // updates displayArea
      {
      displayArea.append( messageToDisplay ); // display message
      } // end method run
      } // end anonymous inner class
      ); // end call to SwingUtilities.invokeLater
    } // end method displayMessage
} // end class Server
```

Fig. 27.9 | Server side of connectionless client/server computing with datagrams. (Part 3 of 3.)

```java
// Fig. 27.10: ServerTest.java
// Class that tests the Server.

import javax.swing.JFrame;

public class ServerTest
{
public static void main( String[] args )
{
Server application = new Server(); // create server
application.setDefaultCloseOperation( JFrame.EXIT_ON_CLOSE );
application.run(); // run server application
} // end class ServerTest
```

Fig. 27.10 | Class that tests the Server. (Part 1 of 2.)

![](img/7bdfb16b216e105fe58410de9f72b932_1183_0.png)

Server window after packet of data is received from Client

Fig. 27.10 | Class that tests the Server. (Part 2 of 2)

### Method waitForPackets

Server method waitForPackets (Fig. 27.9, lines 40–68) uses an infinite loop to wait for packets to arrive at the Server. Lines 47–48 create a DatagramPacket in which a received packet of information can be stored. The DatagramPacket constructor for this purpose receives two arguments—a byte array in which the data will be stored and the length of the array. Line 50 uses DatagramSocket method receive to wait for a packet to arrive at the Server. Method receive blocks until a packet arrives, then stores the packet in its DatagramPacket argument. The method throws an IOException if an error occurs while receiving a packet.

### Method displayMessage

When a packet arrives, lines 53–58 call method displayMessage (declared at lines 86–97) to append the packet’s contents to the text area. DatagramPacket method getAddress (line 54) returns an InetAddress object containing the IP address of the computer from which the packet was sent. Method getPort (line 55) returns an integer specifying the port number through which the client sent the packet. Method getLength (line 56) returns an integer representing the number of bytes of data received. Method getData (line 57) returns a byte array containing the data. Lines 57–58 initialize a String object using a three-argument constructor that takes a byte array, the offset and the length. This String is then appended to the text to display.

### Method sendPacketToClient

After displaying a packet, line 60 calls method sendPacketToClient (declared at lines 71–83) to create a new packet and send it to the client. Lines 77–79 create a DatagramPacket and pass four arguments to its constructor. The first argument specifies the byte array to send. The second argument specifies the number of bytes to send. The third argument specifies the client computer’s IP address, to which the packet will be sent. The fourth argument specifies the port where the client is waiting to receive packets. Line 81 sends the packet over the network. Method send of DatagramSocket throws an IOException if an error occurs while sending a packet.

## Client Class

The Client Class (Figs. 27.11–27.12) works similarly to class Server, except that the Client sends packets only when the user types a message in a text field and presses the Enter key.
