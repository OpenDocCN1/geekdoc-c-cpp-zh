
## Chapter 7: Encog Persistence

- Encog XML Persistence
- Encog Serialization
- Encog XML Format

It can take considerable time to train a neural network. You do not want to lose all of this work once the network has been trained. Encog provides several means for this data to be saved. There are two primary ways that you can store Encog data objects. You can use Encog XML persistence, or you can use .Net’s own persistence.

.Net provides its own means to serialize objects, known as .Net serialization. .Net Serialization allows many different object types to be written to a stream, such as a disk file. .Net Serialization for Encog works the same way that you would save any .Net object using .Net Serialization. Every important Encog object that should supports serialization uses the **Serializable** annotation.

.Net Serialization is a quick way to store an Encog object. However, it has some important limitations. The files that you create with .Net Serialization can only be used by Encog for .Net. They will be incompatible with Encog for Java. Further, .Net Serialization is directly tied to the underlying objects. As a result, future versions of Encog may not be compatible with your serialized files.

To create universal files that will work with all Encog platforms you should consider the Encog XML format. Extensible Markup Language (XML) is a standard way to represent data in a human-readable text file. There are many tools for processing XML. Encog XML files, which end in the extension .EG, are stored in a very human readable XML format. It is intended that .EG files could be used by programs other than Encog, as they are relatively simple XML files. Further, Encog .EG files are interchangeable between Encog for Java and Encog for .Net.

This chapter will introduce both methods of Encog persistence. We will begin with Encog XML persistence. The chapter will end by exploring how a neural network is saved in an Encog persistence file.

### Using Encog XML Persistence

Encog XML persistence files are the native file format for Encog. They are stored with the extension .EG, and are often called Encog EG files. The Encog EG format is the format in which the Encog Workbench processes files. This format can be exchanged over different operating systems and Encog platforms. The Encog EG format should be the format of choice for an Encog application.

We will begin this section by looking at an XOR example that makes use of Encog’s EG files. In a later section we will examine this same example and see how it would make use of .Net Serialization. We will begin with the Encog EG persistence example.

### Using Encog EG Persistence

It is very easy to use Encog EG XML persistence. The EncogPersistedCollection class is used to load and save objects from an Encog EG file. Listing 7.1 shows an example that trains an XOR network and then persists the trained neural network to an Encog EG file.

### Listing 7.1: Encog XML Persistence

```csharp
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
    public class PersistEncog : IExample
    {
        private IExampleInterface app;
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(PersistEncog),
                    "persist-encog",
                    "Persist using .Net Serialization",
                    "Create and persist a neural network using .Net serialization.");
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
        /// </summary>
        public static double[][] XOR_IDEAL = {
            new double[1] { 0.0 },
            new double[1] { 1.0 },
            new double[1] { 1.0 },
            new double[1] { 0.0 } };

        public void Execute(IExampleInterface app)
        {
            this.app = app;
            INeuralDataSet trainingSet =
                new BasicNeuralDataSet(XOR_INPUT,XOR_IDEAL);
            BasicNetwork network =
                EncogUtility.SimpleFeedForward(2, 6, 0, 1, false);
            EncogUtility.TrainToError(network,
                trainingSet, 0.01);
            double error = network.CalculateError(trainingSet);
            EncogPersistedCollection encog =
                new EncogPersistedCollection("saved.eg",
                FileMode.Create);
            encog.Add("test", network);
            network = (BasicNetwork)encog.Find("test");
            double error2 = network.CalculateError(trainingSet);
            app.WriteLine("Error before save to EG: "
                + Format.FormatPercent(error));
            app.WriteLine("Error after save to EG: "
                + Format.FormatPercent(error2));
        }
    }
}
```

This example begins by creating a training set with XOR data.

```csharp
INeuralDataSet trainingSet =
new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);
```

A neural network is created that has 2 input neurons, 6 hidden neurons and a single output neuron. It will use the sigmoid activation function.

```csharp
BasicNetwork network =
EncogUtility.SimpleFeedForward(2, 6, 0, 1, false);
```

The neural network is trained until its error rate is around 1%.

```csharp
EncogUtility.TrainToError(network,
trainingSet, 0.01);
```

We obtain error. We will obtain the error again, after the network has been saved, and then reloaded.

```csharp
double error = network.CalculateError(trainingSet);
```

An Encog file is created to store the network.

```csharp
EncogPersistedCollection encog =
new EncogPersistedCollection("saved.eg",
FileMode.Create);
```

The network is saved to the file.

```csharp
encog.Add("test", network);
```

The network is reloaded from the file.

```csharp
network = (BasicNetwork)encog.Find("test");
```

The error is checked again. This should be the same error from before.

```csharp
double error2 = network.CalculateError(trainingSet);
```

```csharp
app.WriteLine("Error before save to EG: "
+ Format.FormatPercent(error));
app.WriteLine("Error after save to EG: "
+ Format.FormatPercent(error2));
```

This error is displayed. It should be the same as before the network was saved.

### Encog EG-Compatible Objects

Any class that implements the **IEncogPersistedObject** interface can be saved to an Encog EG file. There are a number of useful objects that persist and are already built into Encog. These objects will be discussed in the next section. The general form for saving any Encog object is as follows.

```csharp
encogCollection.Add("resource_name", encogObject);
```

The general form for loading an Encog object is as follows:

```csharp
BasicNetwork network =
(BasicNetwork)encog.Find("resource_name");
```

This code assumed that you were using a **BasicNetwork**. Simply replace **BasicNetwork** with the class type you wish to load.

### Using BasicNetwork Objects

**BasicNetwork** objects can be saved to an Encog EG file. These are the neural networks used by Encog. Examples of loading and saving **BasicNetwork** objects were given earlier in this chapter. Every Encog persistable object will follow this same format.

### Using NeuralDataSet Objects

The **BasicNeuralDataSet** object holds a training set in memory. This is the only type of dataset that can be persisted to Encog. If you attempt to persist any other **INeuralDataSet** derived class, the class will be loaded into memory first and then converted to a **BasicNeuralDataSet** object. For example, if you persisted a SQL dataset, the connection information would not be persisted. Rather the data would be exported from the SQL database and saved.

### Using PropertyData Objects

It might be useful to save configuration information to an Encog EG file. The **PropertyData** object works something like a hash map, in that it can store a series of name-value pairs. You can create these name value pairs in a **PropertyData** object and store it in your EG files. Encog does not use **PropertyData** objects directly; they are simply ways for you to store configuration information that your program might need.

### Using TextData Objects

Text files can also be stored inside of Encog. The **TextData** allows a string to be stored in the Encog EG file. This string can be long. It is often used to attach “readme.txt” type information to an Encog .EG file.

### Other Useful EG File Operations

There are other useful classes and methods that can be used with the Encog persisted collection class. These will be covered in the following sections.

### Memory-Based Encog Collections

The **EncogMemoryCollection** works similarly to a C# Collection object. It allows the entire contents of an Encog EG file to be loaded into memory. Using the regular **EncogPersistedCollection** object, which was just discussed, will allow your application to support very large Encog EG files. However, for short files it may be easier to simply load and save the entire file at once.

The **EncogMemoryCollection** provides **Load** and **Save** methods. The **Load** method will read the entire contents of an Encog EG file into memory. The **Save** method will save the contents of the collection to an Encog EG file on disk.
