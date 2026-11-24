```
app.WriteLine("Error before save to EG: "
+ Format.FormatPercent(error));
app.WriteLine("Error before after to EG: "
+ Format.FormatPercent(error2));
```

This error is displayed. It should be the same as before the network was saved.

# Encog EG-Compatible Objects

Any class that implements the **IEncogPersistedObject** interface can be saved to an Encog EG file. There are a number of useful objects that persist and are already built into Encog. These objects will be discussed in the next section. The general form for saving any Encog object is as follows.

```
encogCollection.Add("resource_name", encogObject);
```

The general form for loading an Encog object is as follows:

```
BasicNetwork network =
(BasicNetwork)encog.Find("resource_name");
```

This code assumed that you were using a **BasicNetwork**. Simply replace **BasicNetwork** with the class type you wish to load.

# Using BasicNetwork Objects

**BasicNetwork** objects can be saved to an Encog EG file. These are the neural networks used by Encog. Examples of loading and saving **BasicNetwork** objects were given earlier in this chapter. Every Encog persistable object will follow this same format.

# Using NeuralDataSet Objects

The **BasicNeuralDataSet** object holds a training set in memory. This is the only type of dataset that can be persisted to Encog. If you attempt to persist any other **INeuralDataSet** derived class, the class will be loaded into memory first and then converted to a **BasicNeuralData** set object. For example, if you persisted a SQL dataset, the connection information would not be persisted. Rather the data would be exported from the SQL database and saved.