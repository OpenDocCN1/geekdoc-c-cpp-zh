# Listing 14.1: An XOR Radial Basis Function

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Util.Logging;
using Encog.Neural.Networks.Layers;
using Encog.Neural.Networks;
using Encog.Neural.NeuralData;
using Encog.Neural.Data.Basic;
using Encog.Neural.Networks.Training.Propagation.Resilient;
using Encog.Neural.Activation;
using Encog.Neural.Networks.Synapse;
using Encog.Neural.Networks.Training;
using Encog.Neural.Data;
using ConsoleExamples.Examples;
using Encog.Neural.Networks.Pattern;

namespace Encog.Examples.XOR.Radial
{
    public class XorRadial : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(XorRadial),
                    "xor-radial",
                    "XOR Operator with a RBF Network",
                    "Use a RBF network to learn the XOR operator.");
                return info;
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
```