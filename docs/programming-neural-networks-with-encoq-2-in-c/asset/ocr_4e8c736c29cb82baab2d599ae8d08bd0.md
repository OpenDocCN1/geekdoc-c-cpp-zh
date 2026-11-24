same layer. However, no two neurons are connected to themselves. Figure 2.8 shows a Hopfield neural network diagramed in the Encog Workbench.

# Figure 2.8: The Hopfield Neural Network

![](bbox=[0.13, 0.19, 0.29, 0.27])

Listing 2.4 shows a simple example of a Hopfield neural network learning to recognize various patterns.

# Listing 2.4: Hopfield Neural Network

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using ConsoleExamples.Examples;
using Encog.Neural.NeuralData.Bipolar;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Logic;
using Encog.Neural.Networks.Pattern;

namespace Encog.Examples.Hopfield.Associate
{
    public class HopfieldAssociate : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(HopfieldAssociate),
                    "hopfield-associate",
                    "Hopfield Associate Patterns",
                    "Simple Hopfield neural network that learns to associate patterns.");
                return info;
            }
        }

        public const int HEIGHT = 10;
```