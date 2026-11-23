
In this example, the byte integer address is assigned a binary representation of the IP address, and the string ipString is assigned the text "234.56.78.9".

IPAddress also provides a number of constant static fields to return special addresses. For example, the Loopback address allows a machine to send messages to itself, whereas the Broadcast address allows multicasting to the local network:

```
// The following line will set loopback to "127.0.0.1".
// the loopback address indicates the local host.
string loopback = IPAddress.Loopback.ToString();

// The following line will set broadcast address to "255.255.255.255".
// the broadcast address is used to send a message to all machines on
// the local network.
string broadcast = IPAddress.Broadcast.ToString();
```

## IPHostEntry

The IPHostEntry class encapsulates information relating to a particular host computer. This class makes the host name available via the HostName property (which returns a string), and the AddressList property returns an array of IPAddress objects. You are going to use the IPHostEntry class in the next example: DnsLookupResolver.

## Dns

The Dns class is able to communicate with your default DNS server to retrieve IP addresses. The two important (static) methods are Resolve(), which uses the DNS server to obtain the details of a host with a given host name, and GetHostByAddress(), which also returns details of the host but this time using the IP address. Both methods return an IPHostEntry object:

```
IPHostEntry wroxhost = Dns.Resolve("www.wrox.com");
IPHostEntry wroxhostCopy = Dns.GetHostByAddress("208.215.179.178");
```

In this code, both IPHostEntry objects will contain details of the Wrox.com servers.

The Dns class differs from the IPAddress and IPHostEntry classes because it has the ability to actually communicate with servers to obtain information. In contrast, IPAddress and IPHostEntry are more along the lines of simple data structures with convenient properties to allow access to the underlying data.

## The DnsLookup Example

The DNS and IP-related classes are illustrated with an example that looks up DNS names: DnsLookup (see Figure 24-10).

This sample application simply invites the user to type in a DNS name using the main text box. When the user clicks the Resolve button, the sample uses the Dns.Resolve() method to retrieve an IPHostEntry reference and display the host name and IP addresses. Note how the host name displayed may be different from the name typed in. This can occur if one DNS name (www.microsoft.com) simply acts as a proxy for another DNS name (lb1.www.ms.akadns.net).

The DnsLookup application is a standard C# Windows application. The controls are added as shown in Figure 24-10, giving the names txtBoxInput, btnResolve, txtBoxHostName, and listBoxIPs, respectively. Then, you simply add the following method to the Form1 class as the event handler for the btnResolve Click event:

```
void btnResolve_Click(object sender, EventArgs e)
{
    try
    {
        IPHostEntry iphost = Dns.GetHostEntry(txtBoxInput.Text);
```

![](img/70ec1e507fa16a933b9a183760a019c9_716_0.png)

FIGURE 24-10

```
foreach (IPAddress ip in iphost.AddressList)
{
    string ipaddresses = ip.AddressFamily.ToString();
    listBoxIPs.Items.Add(ipaddresses);
    listBoxIPs.Items.Add(" * " + ip.ToString());
}
    txtBoxHostName.Text = iphost.HostName;
}
catch (Exception ex)
{
    MessageBox.Show("Unable to process the request because " +
    "the following problem occurred:\n" +
    ex.Message, "Exception occurred");
}
```

Notice that in this code you are careful to trap any exceptions. An exception might occur if the user types an invalid DNS name or if the network is down.

After retrieving the IPHostEntry instance, you use the AddressList property to obtain an array containing the IP addresses, which you then iterate through with a foreach loop. For each entry, you display the IP address as an integer and as a string, using the IPAddress.AddressFamily.ToString() method.

## LOWER-LEVEL PROTOCOLS

This section briefly discusses some of the .NET classes used to communicate at a lower level.

The System.Net.Sockets namespace contains the relevant classes. These classes, for example, allow you to directly send out TCP network requests or to listen to TCP network requests on a particular port. The following table explains the main classes:

| CLASS | PURPOSE |
| :--- | :--- |
| Socket | Deals with managing connections. Classes such as WebRequest, TcpClient, and UdpClient use this class internally. |
| NetworkStream | Derived from Stream. Represents a stream of data from the network. |
| SmtpClient | Enables you to send messages (mail) through the Simple Mail Transfer Protocol. |
| TcpClient | Enables you to create and use TCP connections. |
| TcpListener | Enables you to listen for incoming TCP connection requests. |
| UdpClient | Enables you to create connections for UDP clients. (UDP is an alternative protocol to TCP but is much less widely used, mostly on local networks.) |

Network communications work on several different levels. The classes you have seen in this chapter so far work at the highest level — the level at which specific commands are processed. It is probably easiest to understand this concept if you think of file transfer using FTP. Although today’s GUI applications hide many of the FTP details, it was not so long ago when you executed FTP from a command-line prompt. In this environment, you explicitly typed commands to send to the server for downloading, uploading, and listing files.

FTP is not the only high-level protocol relying on textual commands. HTTP, SMTP, POP, and other protocols are based on a similar type of behavior. Again, many of the modern graphical tools hide the transmission of commands from the user, so you are generally not aware of them. For example, when you type a URL into a web browser, and the web request goes off to a server, the browser is actually sending a (plain-text) GET command to the server, which fulfills a similar purpose as the FTP get command. It can also send a POST command, which indicates that the browser has attached other data to the request.

These protocols, however, are not sufficient by themselves to achieve communication between computers. Even if both the client and the server understand, for example, the HTTP protocol, it will still not be possible for them to understand each other unless there is also agreement on exactly how to transmit the characters — what binary format will be used? Moreover, getting down to the lowest level, what voltages will be used to represent 0s and 1s in the binary data? Because there are so many ways to configure and agree upon, developers and hardware engineers in the networking field often refer to a protocol stack. When you list all the various protocols and mechanisms required for communication between two hosts, you create a protocol stack with high-level protocols on the top and low-level protocols on the bottom. This approach results in a modular and layered approach to achieving efficient communication.

Luckily, for most development work, you do not need to go far down the stack or work with voltage levels. If you are writing code that requires efficient communication between computers, then it’s not unusual to write code that works directly at the level of sending binary data packets between computers. This is the realm of protocols such as TCP, and Microsoft has supplied a number of classes that allow you to conveniently work with binary data at this level.

## Using SmtpClient

The SmtpClient object allows you to send mail messages through the Simple Mail Transfer Protocol. A simple sample of using the SmtpClient object is illustrated here:

```
SmtpClient sc = new SmtpClient("mail.mySmtpHost.com");
sc.Send("evjen@yahoo.com", "editor@wrox.com",
    "The latest chapter", "Here is the latest.");
```

In its simplest form, you work from an instance of the SmtpClient object. In this case, the instantiation also provided the host of the SMTP server that is used to send the mail messages over the Internet. You could have also achieved the same task by using the Host property:

```
SmtpClient sc = new SmtpClient();
sc.Host = "mail.mySmtpHost.com";
sc.Send("evjen@yahoo.com", "editor@wrox.com",
    "The latest chapter", "Here is the latest.");
```

When you have the SmtpClient in place, it is simply a matter of calling the Send() method and providing the From address, the To address, and the Subject, followed by the Body of the mail message.

In many cases, you will have mail messages that are more complex than this. To work with this possibility, you can also pass in a MailMessage object into the Send() method:

```
SmtpClient sc = new SmtpClient();
sc.Host = "mail.mySmtpHost.com";
MailAddress from = new MailAddress("evjen@yahoo.com", "Bill Evjen");
mm.Sender = new MailAddress("evjen@yahoo.com", "Bill Evjen");
mm.To.Add(new MailAddress("editor@wrox.com", "Paul Reese"));
mm.To.Add(new MailAddress("marketing@wrox.com", "Wrox Marketing"));
mm.CC.Add(new MailAddress("publisher@wrox.com", "Barry Pruett"));
mm.Subject = "The latest chapter";
mm.Body = "<b>Hello</b> You can put a long message</b>";
mm.IsBodyHtml = true;
mm.Priority = MailPriority.High;
sc.Send(mm);
```

Using MailMessage allows you to really fine-tune how you build your mail messages. You are able to send HTML messages, add as many To and CC recipients as you wish, change the message priority, work with the message encodings, and add attachments. The ability to attach attachments is defined in the following code snippet:

```
SmtpClient sc = new SmtpClient();
sc.Host = "mail.mySmtpHost.com";
MailMessage mm = new MailMessage();
mm.Sender = new MailAddress("evjen@yahoo.com", "Bill Evjen");
```
