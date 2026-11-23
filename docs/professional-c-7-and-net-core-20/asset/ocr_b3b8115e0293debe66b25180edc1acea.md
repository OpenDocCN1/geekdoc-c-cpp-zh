> NOTE This example application makes use of tasks and the async and await keywords, which are explained in detail in Chapter 15. You can read more about threads, tasks, and synchronization in Chapter 21. File I/O is discussed in Chapter 22, “Files and Streams.”

The example writes information to the console using the ColoredConsole class. This class provides an easy way to change the color for console output and uses synchronization to avoid returning output with the wrong colors (code file PipelineSample/ColoredConsole.cs):

```
public static class ColoredConsole
{
    private static object syncOutput = new object();
    private static void WriteLine(string message)
    {
        lock (syncOutput)
        {
            Console.WriteLine(message);
        }
    }
    public static void WriteLine(string message, string color)
    {
        lock (syncOutput)
        {
            Console.ForegroundColor = (ConsoleColor)Enum.Parse(
                typeof(ConsoleColor), color);
            Console.WriteLine(message);
            Console.ResetColor();
        }
    }
}
```

# Using a BlockingCollection

Let's get into the first stage of the pipeline. ReadFilenamesAsync receives a BlockingCollection<T> where it can write its output. The implementation of this method uses an enumerator to iterate C# files within the specified directory and its subdirectories. The filenames are added to the BlockingCollection<T> with the Add method. After adding filenames is completed, the completeAdding method is invoked to inform all readers that they should not wait for any additional items in the collection (code file PipelineSample/PipelineStages.cs):

```
public static class PipelineStages
{
    public static Task ReadFilenamesAsync(string path,
        BlockingCollection<string> output)
    {
        return Task.Factory.StartNew(() =>
        {
            foreach (string fileName in Directory.EnumerateFiles(path, "*.cs",
                SearchOption.AllDirectories))
            {
                output.Add(fileName);
                ColoredConsole.WriteLine($"stage 1: added {fileName}");
            }
            output.CompleteAdding();
        }, TaskCreationOptions.LongRunning);
    }
    // ...
```