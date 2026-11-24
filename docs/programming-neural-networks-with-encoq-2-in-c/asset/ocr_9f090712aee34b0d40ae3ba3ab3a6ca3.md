```
using System.IO;
using Encog.Neural.Data;
using Encog.Neural.Data.Basic;
using Encog.Util.Simple;
using System.Drawing;
using Encog.Neural.Networks.Training.Propagation.Resilient;
using Encog.Neural.Networks.Training.Strategy;
using ConsoleExamples.Examples;
```

```
namespace Encog.Examples.Image

public class ImageNeuralNetwork : IExample
{
    public static ExampleInfo Info
    {
        get
        {
            ExampleInfo info = new ExampleInfo(
                typeof(ImageNeuralNetwork),
                "image",
                "Image Neural Networks",
                "Recognize images from a script.");
            return info;
        }
    }
```

```
    private IExampleInterface app;

    public void Execute(IExampleInterface app)
    {
        this.app = app;
        Logging.StopConsoleLogging();
        if (this.app.Args.Length < 1)
        {
            this.app.WriteLine(
                "Must specify command file.  See source for format.");
        }
        else
        {

            // Read the file and display it line by line.
            StreamReader file =
                new System.IO.StreamReader(this.app.Args[0]);
            while ((line = file.ReadLine()) != null)
```