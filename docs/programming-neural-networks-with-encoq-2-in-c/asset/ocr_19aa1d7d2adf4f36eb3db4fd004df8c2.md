# Using Encog XML Persistence

Encog XML persistence files are the native file format for Encog. They are stored with the extension .EG, and are often called Encog EG files. The Encog EG format is the format in which the Encog Workbench processes files. This format can be exchanged over different operating systems and Encog platforms. The Encog EG format should be the format of choice for an Encog application.

We will begin this section by looking at an XOR example that makes use of Encog’s EG files. In a later section we will examine this same example and see how it would make use of .Net Serialization. We will begin with the Encog EG persistence example.

# Using Encog EG Persistence

It is very easy to use Encog EG XML persistence. The EncogPersistedCollection class is used to load and save objects from an Encog EG file. Listing 7.1 shows an example that trains an XOR network and then persists the trained neural network to an Encog EG file.

# Listing 7.1: Encog XML Persistence

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using ConsoleExamples.Examples;
using Encog.Neural.NeuralData;
using Encog.Neural.Data.Basic;
using Encog.Util.Simple;
using Encog.Neural.Networks;
using Encog.Persist;
using System.IO;
using Encog.Util;

namespace Encog.Examples.Persist
{
    public class PersistEncog : IExample ,
    {
        private IExampleInterface app;
        public static ExampleInfo Info
```