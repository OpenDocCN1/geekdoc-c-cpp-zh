Because the NamedPipeServerStream is a Stream, you can use StreamReader instead of reading from the byte array; this method simplifies the code:

```
var pipeReader = new NamedPipeServerStream(pipeName, PipeDirection.In);
using (var reader = new StreamReader(pipeReader))
{
    pipeReader.WaitForConnection();
    Console.WriteLine("reader connected");
    bool completed = false;
    while (!completed)
    {
        string line = reader.ReadLine();
        Console.WriteLine(line);
        if (line == "bye") completed = true;
    }
}
```

# Creating a Named Pipe Client

Now you need a client. As the server reads messages, the client writes them.

You create the client by instantiating a NamedPipeClientStream object. Because named pipes can com-
municate across the network, you need a server name in addition to the pipe name and the direction of the
pipe. The client connects by invoking the connect method. After the connection succeeds, messages are sent
to the server by powering up the StreamWriter. By default, messages are not sent immediately;
they are cached. The message is pushed to the server by invoking the Flush method. You can also immedi-
ately pass all the messages without invoking the Flush method. For this, you have to configure the option to
write through the cache on creating the pipe (code file PipesWriter/Program.cs):

```
public static void PipesWriter(string serverName, string pipeName)
{
    var pipeWriter = new NamedPipeClientStream(serverName,
        pipeName, PipeDirection.Out);
    using (var writer = new StreamWriter(pipeWriter))
    {
        pipeWriter.Connect();
        Console.WriteLine("writer connected");
        bool completed = false;
        while (!completed)
        {
            string input = ReadLine();
            if (input == "bye") completed = true;
            writer.WriteLine(input);
            writer.Flush();
        }
        Console.WriteLine("completed writing");
    }
}
```

For starting two projects from within Visual Studio, you can configure multiple startup projects with Project
➤ Set Startup Projects. When you run the application, input from one console is echoed in the other one.

# Creating Anonymous Pipes

Let's do something similar with anonymous pipes. With anonymous pipes two tasks are created that com-
municate with each other. For signaling the pipe creation, you use a ManualResetEventSlim object as
you did with the memory mapped files. In the Run method of the Program class, two tasks are created that
invoke the Reader and Writer methods (code file AnonymousPipes/Program.cs):

```
private string _pipeHandle;
private ManualResetEventSlim _pipeHandleSet;
```