```
{
    IPEndPoint hostEntry = await Dns.GetHostEntryAsync(hostName);
    IPAddress address = null;
    if (ipv6)
    {
        address = hostEntry.AddressList.Where(
            a => a.AddressFamily == AddressFamily.InterNetworkV6)
            .FirstOrDefault();
    }
    else
    {
        address = hostEntry.AddressList.Where(
            a => a.AddressFamily == AddressFamily.InterNetwork)
            .FirstOrDefault();
    }
    if (address == null)
    {
        Func<string, IPEndPoint> () => ipv6 ? "IPv6" : "IPv4";
        Console.WriteLine(*0 {invocation()} address for {hostname}*);
        return null;
    }
    endpoint = new IPEndPoint(address, port);
}
else if (groupAddress != null)
{
    endpoint = new IPEndPoint(IPAddress.Parse(groupAddress), port);
}
else
{
    throw new InvalidOperationException(*(nameof(hostName)), *
        *(nameof(broadcast)), or (nameof(groupAddress)) must be set*);
}
catch (SocketException ex)
{
    Console.WriteLine(ex.Message);
}
return endpoint;
}
```

Now, regarding the UDP protocol, the most important part of the sender follows. After creating a UdpClient instance and converting a string to a byte array, data is sent using the SendAsync method. Note that neither the receiver needs to listen, nor the sender needs to connect. UDP is really simple. However, in a case in which the sender sends the data to nowhere—nobody receives the data—you also don't get any error messages:

```
private async Task Sender(IPEndPoint endpoint, bool broadcast,
    string groupAddress)
{
    try
    {
        string localhost = Dns.GetHostName();
        using (var client = new UdpClient())
        {
            client.EnableBroadcast = broadcast;
            if (groupAddress != null)
            {
                client.JoinMulticastGroup(IPAddress.Parse(groupAddress));
            }
            bool completed = false;
            do
```