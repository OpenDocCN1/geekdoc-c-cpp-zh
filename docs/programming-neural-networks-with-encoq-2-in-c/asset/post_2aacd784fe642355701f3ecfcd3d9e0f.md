
```csharp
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

/// <summary>
/// Program entry point.
/// </summary>
/// <param name="args">Not used.</param>
public void Execute(IExampleInterface app)
{
    BasicNetwork network = new BasicNetwork();
    network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 2));
    network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 3));
    network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 1));
    network.Structure.FinalizeStructure();
    network.Reset();

    IDataSet trainingSet =
        new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);

    // train the neural network
    ITrain train =
        new Backpropagation(network, trainingSet,
            0.7, 0.8);

    int epoch = 1;

    do
    {
        train.Iteration();
        Console.WriteLine("Epoch #" + epoch + " Error:"
            + train.Error);
        epoch++;
    } while ((epoch < 5000) && (train.Error > 0.001));
    // test the neural network
    Console.WriteLine("Neural Network Results:");
    foreach (INeuralDataPair pair in trainingSet)
    {
        INeuralData output = network.Compute(pair.Input);
        Console.WriteLine(pair.Input[0] + ","
            + pair.Input[1] + ","
            + pair.Actual[0] + ",ideal="
            + pair.Ideal[0]);
    }
}
```

We will now examine the parts of the program necessary to implement the XOR backpropagation example.

## Truth Table Array

A truth table defines the possible inputs and ideal outputs for a mathematical operator. The truth table for XOR is shown below.

- 0 XOR 0 = 0
- 1 XOR 0 = 1
- 0 XOR 1 = 1
- 1 XOR 1 = 0

The backpropagation XOR example must store the XOR truth table as a 2D array. This will allow a training set to be constructed. We begin by creating XOR_INPUT, which will hold the input values for each of the rows in the XOR truth table.

```csharp
public static double[][] XOR_INPUT = {
    new double[2] { 0.0, 0.0 },
    new double[2] { 1.0, 0.0 },
    new double[2] { 0.0, 1.0 },
    new double[2] { 1.0, 1.0 } };
```

Next we create the array XOR_IDEAL, which will hold the expected output for each of the inputs previously defined.

```csharp
public static double[][] XOR_IDEAL = {
    new double[1] { 0.0 },
    new double[1] { 1.0 },
    new double[1] { 1.0 },
    new double[1] { 0.0 } };
```

You may wonder why it is necessary to use a 2D array for XOR_IDEAL. In this case it looks unnecessary, because the XOR neural network has a single output value. However, neural networks can have many output neurons. Because of this, a 2D array is used to allow each row to potentially have multiple outputs.

## Constructing the Neural Network

First, the neural network must now be constructed. First we create a BasicNetwork class. The BasicNetwork class is very extensible. It is currently the only implementation of the more generic INetwork interface needed by Encog.

```csharp
BasicNetwork network = new BasicNetwork();
```

This neural network will have three layers. The input layer will have two input neurons, the output layer will have a single output neuron. There will also be a three neuron hidden layer to assist with processing. All three of these layers can use the BasicLayer class. This implements a feedforward neural network, or a multilayer perceptron. Each of these layers makes use of the ActivationSigmoid activation function. Sigmoid is a good activation function for XOR because the Sigmoid function only processes positive numbers. Finally, the true value specifies that this network should have thresholds.

```csharp
network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 2));
network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 3));
network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 1));
```

Lastly, the neural network structure is finalized. This builds temporary structures to allow the network to be quickly accessed. It is very important that FinalizeStructure is always called after the network has been built.

```csharp
network.Structure.FinalizeStructure();
network.Reset();
```

Finally, the **Reset** method is called to initialize the weights and thresholds to random values. The training algorithm will organize these random values into meaningful weights and thresholds that produce the desired result.

## Constructing the Training Set

Now that the network has been created, the training data must be constructed. We already saw the input and ideal arrays created earlier. Now, we must take these arrays and represent them as **INeuralDataSet**. The following code does this.

```csharp
INeuralDataSet trainingSet = new BasicNeuralDataSet(
    XOR_INPUT, XOR_IDEAL);
```

A **BasicNeuralDataSet** is used, it is one of several training set types that implement the **INeuralDataSet** interface. Other implementations of **INeuralDataSet** can pull data from a variety of abstract sources, such as SQL, HTTP or image files.

## Training the Neural Network

We now have a **BasicNetwork** object and a **INeuralDataSet** object. This is all that is needed to train a neural network. To implement backpropagation training we instantiate a **Backpropagation** object, as follows.

```csharp
ITrain train = new Backpropagation(network, trainingSet,
    0.7, 0.8);
```

As previously discussed, backpropagation training makes use of a learning rate and a momentum. The value 0.7 is used for the learning rate, the value 0.8 is used for the momentum. Picking proper values for the learning rate and momentum is something of a trial and error process. Too high of a learning rate and the network will no longer decrease its error rate. Too low of a learning rate will take too long to train. If the error rate refuses to lower, even with a lower learning rate, the momentum should be increased to help the neural network get out of a local minimum.

Propagation training is very much an iterative process. The Iteration method is called over and over; each time the network is slightly adjusted for a better error rate. The following loop will loop and train the neural network until the error rate has fallen below one percent.

```csharp
do
{
    train.Iteration();
    Console.WriteLine("Epoch #" + epoch + " Error:"
        + train.Error);
    epoch++;
} while ((epoch < 5000) && (train.Error > 0.001));
```

Each trip through the loop is called an epoch, or an iteration. The error rate is the amount that the actual output from the neural network differs from the ideal output provided to the training set.

## Evaluating the Neural Network

Now that the neural network has been trained, it should be executed to see how well it functions. We begin by displaying a heading as follows:

```csharp
Console.WriteLine("Neural Network Results:");
```

We will now loop through each of the training set elements. A INeuralDataSet is made up of a collection of INeuralDataPair classes. Each INeuralDataPair class contains an input and an ideal property. Each of these two properties is a INeuralData object that essentially contains an array. This is how Encog stores the training data. We begin by looping over all of the INeuralDataPair objects contained in the INeuralDataSet object.

```csharp
foreach (INeuralDataPair pair in trainingSet)
{
```

For each of the INeuralDataPair objects, we compute the neural network's output using the input property of the INeuralDataPair object.

```csharp
INeuralData output = network.Compute(pair.Input);
```

We now display the ideal output, as well as the actual output for the neural network.

```csharp
Console.WriteLine(pair.Input[0] + ","
    + pair.Input[1]
    + ", actual=" + output[0] + ",ideal="
    + pair.Ideal[0]);
}
```

The output from this neural network is shown here.

```
Epoch #1 Error:0.504998283847474
Epoch #2 Error:0.504948046227928
Epoch #3 Error:0.5028968616826613
Epoch #4 Error:0.5034596686580215
Epoch #5 Error:0.5042340438643891
Epoch #6 Error:0.5034282078077391
Epoch #7 Error:0.501959999394481
Epoch #8 Error:0.5014532303103851
Epoch #9 Error:0.5016773751196401
Epoch #10 Error:0.5016348354128658
...
Epoch #3340 Error:0.01000800225100623
Epoch #3341 Error:0.010006374293649473
Epoch #3342 Error:0.01000474710532496
Epoch #3343 Error:0.010003120685432222
Epoch #3344 Error:0.010001495033371149
Epoch #3345 Error:0.009999870148542572
Neural Network Results:
0.0,0.0, actual=0.010977229866756638,ideal=0.0
1.0,0.0, actual=0.99056719667356761,ideal=1.0
0.0,1.0, actual=0.989931152973507,ideal=1.0
1.0,1.0, actual=0.009434016119752921,ideal=0.0
```

First, you will see the training epochs counting upwards and decreasing the error. The error starts out at 0.50, which is just above 50%. At epoch 3,345, the error has dropped below one percent and training can stop.

The program then evaluates the neural network by cycling through the training data and presenting each training element to the neural network. You will notice from the above data that the results do not exactly match the ideal results. For instance the value 0.0109 does not exactly match 0.0.
