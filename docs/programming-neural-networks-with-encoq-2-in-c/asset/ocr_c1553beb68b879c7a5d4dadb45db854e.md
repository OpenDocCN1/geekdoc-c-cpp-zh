you are willing to have, and how many hidden neurons you would like on each layer. We will look at the code necessary to make use of incremental pruning. The first step is to somehow obtain a training set.

```
NeuralDataSet training =
(NeuralDataSet)encog.Find( ...load training set... );
```

The above code loads a training set from an Encog EG file; however, it could be obtained by any valid method used for obtaining a training set in Encog. We also create a pattern. Here we create a pattern for a feedforward neural network. No hidden layers should be specified, as the incremental training algorithm will cycle through these.

```
FeedForwardPattern pattern = new FeedForwardPattern();
pattern.InputNeurons = training.getInputSize();
pattern.OutputNeurons = training.getIdealSize();
pattern.ActivationFunction = new ActivationTANH();
```

Next, we actually create the PruneIncremental object.

```
PruneIncremental prune = new PruneIncremental(
    training,
    pattern,
    100,
    new ConsoleStatusReportable());
```

The 100 parameter specifies that we will train each hidden layer combination for up 100 iterations. The ConsoleStatusReportable object specifies that all status reports should be sent to the console while the incremental pruning algorithm runs.

Next, we must specify how many hidden layers we wish and the valid range for neurons on each level. The following two lines do this:

```
prune.AddHiddenLayer(5, 50);
prune.AddHiddenLayer(0, 50);
```

The above lines specify that this neural network can have up to two hidden layers. The first hidden layer can have a minimum of five neurons and a maximum of 50 neurons. Because the minimum is not zero, the first hidden layer is required. The second hidden layer can have a minimum of zero neurons, or a maximum of 50 neurons. Because the minimum number of neurons is zero, the second hidden layer is not required.