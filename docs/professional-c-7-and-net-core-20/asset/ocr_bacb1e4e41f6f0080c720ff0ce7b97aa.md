```
Task t = RunClientRequest(client);
}
catch (Exception ex)
{
    Console.WriteLine($"Exception of type {ex.GetType().Name}, Message: {ex.Message}");
}
```

To read and write from and to the client, the GetStream method of the TcpClient returns a NetworkStream. First you need to read the request from the client. You do this by using the ReadAsync method. The ReadAsync method fills a byte array. This byte array is converted to a string using the Encoding class. The information received is written to the console and passed to the ParseRequest helper method. Depending on the result of the ParseRequest method, an answer for the client is created and returned to the client using the WriteAsync method.

```
private Task RunClientRequestAsync(TcpClient client)
{
    return Task.Run(async () =>
    {
        try
        {
            using (client)
            {
                Console.WriteLine("* client connected*");
                using (NetworkStream stream = client.GetStream())
                {
                    bool completed = false;
                    do
                    {
                        byte[] readBuffer = new byte[1024];
                        int read = await stream.ReadAsync(readBuffer, 0, readBuffer.Length);
                        string request = Encoding.ASCII.GetString(readBuffer, 0, read);
                        Console.WriteLine($"Received a request:*");

                        byte[] writeBuffer = null;
                        string response = string.Empty;
                        ParseResponse resp = ParseRequest(request, out string sessionId,
                            out string result);
                        switch (resp)
                        {
                            case ParseResponse.OK:
                                string content = $"${"(SESSIONID)::(sessionId)*";
                                if (IsNullOrEmpty(result))
                                {
                                    content += $"${"(SEPARATOR)(result)*";
                                }
                                response = $"${"(STATUSOK)(SEPARATOR)(SESSIONID)(SEPARATOR)" +
                                    $"${"(sessionId)(SEPARATOR)(content)*";
                                break;
                            case ParseResponse.CLOSE:
                                response = $"${"(STATUSCLOSED)*";
                                completed = true;
                                break;
                            case ParseResponse.TIMEOUT:
                                response = $"${"(STATUSTIMEOUT)*";
                                break;
                            case ParseResponse.ERROR:
                                response = $"${"(STATUSINVALID)*";
                                break;
                        }
                    } while (!completed);
                }
            }
        }
    });
}
```