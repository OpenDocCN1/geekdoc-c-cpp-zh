The Info class represents items that are maintained by the pipeline (code file PipelineSample/Info.cs):

```
public class Info
{
    public Info(string word, int count)
    {
        Word = word;
        Count = count;
    }

    public string Word { get; }
    public int Count { get; }

    public override string ToString() => $"{Count} times: {Word}";
}
```

The PipelineSample makes use of the following namespaces:

+   - System
+   - System.Collections.Generic
+   - System.Collections.Concurrent
+   - System.IO
+   - System.Linq
+   - System.Threading.Tasks

Looking at the code of this sample application, the complete pipeline is managed within the method StartPipeline(). Here, the collections are instantiated and passed to the various stages of the pipeline. The first stage is processed with ReadFileNamesAsync and the second and third stages, LoadContentAsync and ProcessContentAsync, are running simultaneously. The fourth stage, however, can only start when the first three stages are completed (code file PipelineSample/Program.cs):

```
public static async Task StartPipelineAsync()
{
    var fileNames = new BlockingCollection<string>();
    var lines = new BlockingCollection<string>();
    var words = new ConcurrentDictionary<string, int>();
    var items = new BlockingCollection<Info>();
    var coloredItems = new BlockingCollection<Info>();
    Task t1 = PipelineStages.ReadFileNamesAsync(".", ".", ".", fileNames);
    Task t2 = PipelineStages.LoadContentAsync(fileNames, lines);
    ConsoleHelper.WriteLine("started stage 2");
    Task t3 = PipelineStages.ProcessContentAsync(lines, words);
    Task t4 = PipelineStages.TransferContentAsync(words, items);
    ConsoleHelper.WriteLine("stages 1, 2, 3 completed");
    Task t5 = PipelineStages.AddColorAsync(items, coloredItems);
    Task t6 = PipelineStages.ShowContentAsync(coloredItems);
    ConsoleHelper.WriteLine("stages 4, 5, 6 started");
    await Task.WhenAll(t4, t5, t6);
    ColoredConsole.WriteLine("all stages finished");
}
```