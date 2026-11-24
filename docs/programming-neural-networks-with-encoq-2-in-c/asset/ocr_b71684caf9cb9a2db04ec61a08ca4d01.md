```
using Encog.Neural.Networks.Layers;
using Encog.Neural.NeuralData;
using Encog.Neural.Data.Basic;
using Encog.Neural.Networks.Training.Genetic;
using Encog.Util.Randomize;
using Encog.Neural.Data;
using Encog.Neural.Networks.Training;
using ConsoleExamples.Examples;
```

```
namespace Encog.Examples.XOR.Genetic
{
    /// <summary>
    /// Learn to recognize the XOR pattern using a genetic
    /// training algorithm.
    /// </summary>
    public class XorGenetic : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    Typeof(XorGenetic),
                    "xor-genetic",
                    "XOR Operator with a Genetic Algorithm",
                    "Use a Genetic Algorithm to learn the XOR operator.");
                    return info;
                }
            }
        }

        /// <summary>
        /// Input for the XOR function.
        /// </summary>
        public static double[][] XOR_INPUT = {
            new double[2] { 0.0, 0.0 },
            new double[2] { 1.0, 0.0 },
            new double[2] { 0.0, 1.0 },
            new double[2] { 1.0, 1.0 } };

        /// <summary>
        /// Ideal output for the XOR function.
        /// </summary>
        public static double[][] XOR_IDEAL = {
            new double[1] { 0.0 },
            new double[1] { 1.0 },
            new double[1] { 1.0 },
            new double[1] { 1.0 },
```