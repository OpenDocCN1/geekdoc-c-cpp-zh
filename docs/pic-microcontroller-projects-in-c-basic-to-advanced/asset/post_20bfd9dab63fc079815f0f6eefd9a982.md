
```
char StrtPage[] =
 "<html><body>\n"
 "<form name="input" method="get"><table align=center width=500 \n bgcolor=Red border=4><tr><td align=center colspan=2><font size=7 \n color=white face="Verdana">LED CONTROL</font></td></tr>\n"
 "<tr><td align=center bgcolor=Blue><input name="TA" type="submit" \n value="TOGGLE LED A"></td><td align=center bgcolor=Green>\n"
 "<input name="TB" type="submit" value="TOGGLE LED B"></td></tr>\n"
 "</table></form></body></html>';
```

The connectivity of the system can be checked by using PING command to send packets from the PC to the Ethernet controller. If everything is working as expected, then PING replies should be displayed on the PC screen. To use the PING command, Click the START button (Windows 7) and type CMD, followed by the Enter key. Then enter the command

PING 192.168.1.15

You should get a response similar to the following lines:

```
Pinging 192.168.1.15 with 32 bytes of data:
Reply from 192.168.1.15: bytes = 32 time = 12 ms TTL = 128
Reply from 192.168.1.15: bytes = 32 time = 6 ms TTL = 128
Reply from 192.168.1.15: bytes = 32 time = 6 ms TTL = 128
Reply from 192.168.1.15: bytes = 32 time = 6 ms TTL = 128

Ping statistics for 192.168.1.15:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milliseconds:
    Minimum = 6 ms, Maximum = 12 ms, Average = 7 ms
```

The operation of the system is described below in steps:

- Compile and load the program to the microcontroller. Connect the Serial Ethernet board to PORTC of the development board. Connect the PC and the Serial Ethernet board together using a hub, switch, or router, or using a crossed network cable for local testing.
- Open a web browser on the PC (e.g. Microsoft Internet Explorer or Firefox) and send an HTTP request by entering the following url: http://192.168.1.15
- Upon receipt of this request, the Ethernet controller sends the HTML code shown in Figure 7.117 to the Web Browser, together with the HTTP header. The Content-Type field is used by the browser to tell which format the document it receives is in. HTML is identified with "text/html", and ordinary text is identified with "text/plain".
- The Web Browser then displays the form shown in Figure 7.118.
- The user can toggle LED A or LED B by clicking on the appropriate buttons. Assuming that button LED A is clicked, the Web Browser sends the following command to the Ethernet controller:

```
GET /?TA=TOGGLE_LED+A
```

Similarly, if button B is pressed, the Web Browser sends the following command to the Ethernet controller:

```
GET /?TB=TOGGLE_LED+B
```

- The Ethernet controller checks the received command (inside function TCP) and toggles LED A or LED B as required.

## Project 7.14—Using the Ethernet—UDP-Based Control

This is another project using the embedded Ethernet. In this project, communication is established between the PC and the microcontroller system using the UDP protocol. Eight LEDs are connected to PORTD of the microcontroller. A Graphical User Interface (GUI) program is developed on the PC using the Visual Studio, Visual Basic program (VB.NET). The user specifies which bits of PORTD should be turned ON by clicking the appropriate parts of a GUI form. The PC program establishes UDP communication with the microcontroller system and sends a packet about the PORTD bits that should be turned ON. The microcontroller system uses the UDP protocol to receive this packet and then turns ON the required bits of PORTD.

### The Hardware

The circuit diagram of the project is similar to the one given in Figure 7.112, but here, eight LEDs are connected to PORTD instead of just 2.

### The PC Program

The PC program is based on VB.NET. When the program is run, the form shown in Figure 7.119 is displayed. The form consists of 8 Textboxes (called TextBox0 to TextBox7) and 8 Buttons (called Button0 to Button7). The Textboxes correspond to the LEDs connected to the microcontroller, and they can take two values: ON or OFF. Clicking a button under a textbox toggles the contents of the Textbox from ON to OFF, or from OFF to ON. When in state ON, the corresponding LED is ON.

After selecting which bits of PORTD should be ON, the user should click the CONNECT button to establish UDP communication with the microcontroller system. After this, the SEND button should be clicked to send a packet to the microcontroller system so that the required LEDs can be turned ON. Byte array PortArray has elements as either 0 or 1, and it stores the required state of each individual bit. The UDP packet consists of 1 byte only which is the byte stored in variable PortValue, corresponding to

![](img/1211a917271e756b4192a7e17be95088_522_0.png)

Figure 7.119: The PC Form.

the PORTD bits to be turned ON. Function ClientSocket.Send is used to send this byte to the microcontroller.

The PC program listing is shown in Figure 7.120.

### The Microcontroller Program

mikroC Pro for PIC

The microcontroller program is shown in Figure 7.121 (MIKRO-UDP.C). At the beginning of the program, the connections between the Serial Ethernet board and the microcontroller are defined. Then the Ethernet board MAC address and the IP address to be used in the UDP communication are defined.

This program uses the UDP, but the function SPI_Ethernet_UserTCP must be declared with a return statement, even though the, TCP protocol is not used in the program.

The SPI_Ethernet_UserUDP is very simple. It checks the port number, and if the remote port number is invalid (i.e. is not 10001), then the function returns. Otherwise, the received packet is stored in array Txt using function SPI_Ethernet_getByte, and the contents of Txt[0], which is the byte corresponding to user's selection is sent to PORTD.

## Project 7.15—Digital Signal Processing—Low Pass FIR Digital Filter Project

Digital filters are very important in many digital signal processing applications. The theory of digital filters is complex and is beyond the scope of this book. It is assumed that the

```
Imports System.Net.Sockets
Imports System.Text
Imports System.Threading

Public Class Form1
    Public Text(1) As Byte
    Public PortArray(8) As New UdpClient
    Public ClientSocket

    Public ServerAddress As String = "192.168.1.15" ' Set the IP address of the server
    Public PortNumber As Integer = 10001 ' Set port number
```

```
Private Sub Button0_Click(sender As System.Object, e As System.EventArgs) Handles Button0.Click
    If TextBox0.Text = "OFF" Then
        TextBox0.Text = "ON"
        PortArray(0) = 1
    Else
        TextBox0.Text = "OFF"
        PortArray(0) = 0
    End If
End Sub
```

```
Private Sub Button1_Click(sender As System.Object, e As System.EventArgs) Handles Button1.Click
    If TextBox1.Text = "OFF" Then
        TextBox1.Text = "ON"
        PortArray(1) = 1
    Else
        TextBox1.Text = "OFF"
        PortArray(1) = 0
    End If
End Sub
```

```
Private Sub Button2_Click(sender As System.Object, e As System.EventArgs) Handles Button2.Click
    If TextBox2.Text = "OFF" Then
        TextBox2.Text = "ON"
        PortArray(2) = 1
    Else
        TextBox2.Text = "OFF"
        PortArray(2) = 0
    End If
End Sub
```

```
Private Sub Button3_Click(sender As System.Object, e As System.EventArgs) Handles Button3.Click
    If TextBox3.Text = "OFF" Then
        TextBox3.Text = "ON"
        PortArray(3) = 1
    Else
        TextBox3.Text = "OFF"
        PortArray(3) = 0
    End If
End Sub
```

```
Private Sub Button4_Click(sender As System.Object, e As System.EventArgs) Handles Button4.Click
    If TextBox4.Text = "OFF" Then
        TextBox4.Text = "ON"
        PortArray(4) = 1
    Else
        TextBox4.Text = "OFF"
        PortArray(4) = 0
    End If
End Sub
Private Sub Button5_Click(sender As System.Object, e As System.EventArgs) Handles Button5.Click
    If TextBox5.Text = "OFF" Then
        TextBox5.Text = "ON"
        PortArray(5) = 1
    Else
        TextBox5.Text = "OFF"
        PortArray(5) = 0
    End If
End Sub
Private Sub Button6_Click(sender As System.Object, e As System.EventArgs) Handles Button6.Click
    If TextBox6.Text = "OFF" Then
        TextBox6.Text = "ON"
        PortArray(6) = 1
    Else
        TextBox6.Text = "OFF"
        PortArray(6) = 0
    End If
End Sub
Private Sub Button7_Click(sender As System.Object, e As System.EventArgs) Handles Button7.Click
    If TextBox7.Text = "OFF" Then
        TextBox7.Text = "ON"
        PortArray(7) = 1
    Else
        TextBox7.Text = "OFF"
        PortArray(7) = 0
    End If
End Sub
Private Sub ButtonConnect_Click(sender As System.Object, e As System.EventArgs) Handles ButtonConnect.Click
    ClientSocket.Connect(ServerAddress, PortNumber)
End Sub
Private Sub ButtonSend_Click(sender As System.Object, e As System.EventArgs) Handles ButtonSend.Click
    Dim PortValue As Byte
    PortValue = 0
    For i = 0 To 7
        PortValue = PortValue + PortArray(i) * 2 ^ i
    Next
    Txt(0) = PortValue
    ClientSocket.Send(Txt, 1)
End Sub
```

Figure 7.120: The PC Program.
