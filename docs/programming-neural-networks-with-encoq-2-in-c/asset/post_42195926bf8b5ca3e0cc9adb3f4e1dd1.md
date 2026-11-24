
## Understanding Encog Synapses

In the previous section you saw how neural networks are made up of layers. Synapses are used to connect these layers together. Encog supports a variety of different synapse types. Synapses are used to carry information between the levels of a neural network. The synapses differ primarily in how the neurons are connected and what processing should be done on the information as it flows between levels.

Some of the synapse types supported by Encog make use of weight matrices. A weight matrix allows the connections between each of the source layer neurons to have its connection weighted to the target neuron layer. By adjusting each of these weights, the neural network can learn.

In the next section you will learn about the synapse types that Encog supports. Any synapse that Encog makes use of must support the ISynapse interface. This interface is discussed in the next section.

## The Synapse Interface

The ISynapse interface defines all of the essential methods that a class must support to function as a synapse. The ISynapse interface is shown in Listing 2.2.

### Listing 2.2: The Synapse Interface

```
public interface ISynapse : IEncogPersistedObject
{
 INeuralData Compute(INeuralData input);

 ILayer FromLayer
 {
 get;
 set;
 }

 int FromNeuronCount
 {
 get;
 }

 Matrix.Matrix WeightMatrix
 {
 get;
 set;
 }

 int MatrixSize
 {
 get;
 }

 ILayer ToLayer
 {
 get;
 set;
 }

 int ToNeuronCount
 {
 get;
 }

 SynapseType SynapseType
 {
 get;
 }

 bool IsSelfConnected
 {
 get;
 }

 bool IsTeachable
 {
 get;
 }
}
```

As you can see there are a number of methods that must be implemented to create a synapse. We will now review some of the more important methods.

The **FromLayer** and **ToLayer** properties can be used to find the source and target layers for the neural synapse. The **IsSelfConnected** can also be used to determine if the synapse creates a self-connected layer. Encog also supports self-connected layers. A layer is self-connected if it has a self-connected synapse. A self-connected synapse is a synapse where the “from layer” and “to layer” are the same layer.

The WeightMatrix property allows access to the weight matrix for the neural network. A neural network that has a weight matrix is “teachable”, and the IsTeachable method will return true. The MatrixSize property can also be called to determine the size of the weight matrix.

Finally, the Compute method is provided that applies any synapse specific transformation, such as weight matrixes. You will not usually call Compute directly, rather you will call the Compute method on the INetwork that this layer is attached to, and it will call the appropriate Compute functions for its various synapses.

## Constructing Synapses

Often the synapses are simply created in the background and the programmer is not really aware of what type of synapse is even being created. The AddLayer method of the BasicNetwork class automatically creates a new WeightedSynapse every time a new layer is added to the neural network.

The AddLayer method of the BasicNetwork class hides quite a bit of complexity. However, it is useful to see what is actually going on, and how the synapses are created. The following lines of code will show how to create a neural network “from scratch”, where every object that is needed to create the neural network is created by hand. The first step is to create a BasicNetwork object to hold the layers.

```
network = new BasicNetwork();
```

Next, we create three layers. Hidden, input and output layers are all created.

```
ILayer inputLayer = new BasicLayer(new ActivationSigmoid(),
true,2);
ILayer hiddenLayer = new BasicLayer(
new ActivationSigmoid(),true,2);
ILayer outputLayer = new BasicLayer(
new ActivationSigmoid(),true,1);
```

Two synapses are needed to connect these three layers together. One synapse holds the input to the hidden layer. The second synapse holds the hidden to the output layer. The following lines of code create these synapses.

```
ISynapse synapseInputToHidden = new
WeightedSynapse(inputLayer,hiddenLayer);
ISynapse synapseHiddenToOutput = new
WeightedSynapse(hiddenLayer,outputLayer);
```

These synapses can then be added to the two layers they originate from.

```
inputLayer.Next.Add(synapseInputToHidden);
hiddenLayer.Next.Add(synapseHiddenToOutput);
```

The BasicNetwork object should be informed what the input and output layer. Finally, the network structure should be finalized and the weight matrix and threshold values reset.

```
network.TagLayer(BasicNetwork.TAG_INPUT, " inputLayer");
network.TagLayer(BasicNetwork.TAG_OUTPUT, outputLayer);
network.Structure.FinalizeStructure();
network.Reset();
```

This section will discuss the different types of synapses supported by Encog. We will begin with the weighted synapse.

## Using the WeightedSynapse Class

The weighted synapse is perhaps the most commonly used synapse type in Encog. The WeightedSynapse class is used by many different neural network architectures. Any place that a learning synapse is needed, the WeightedSynapse class is a good candidate. The WeightedSynapse connects every neuron in the source layer with every neuron in the target layer. Figure 2.3 shows a diagram of the weighted synapse.

### Figure 2.3: The Weighted Synapse

![](img/ca527e33755705ea7936d7eb25387bb5_68_0.png)

This is the default synapse type for Encog. To create a weighted synapse object usually you will simply add a layer to the network. The default synapse type is the weighted synapse. You can also construct a weighted synapse object with the following line of code.

```
ISynapse synapse = new WeightedSynapse(from,to);
```

Once the weighted synapse has been created, it can be added to the next collection on the source layer's target.

## Using the Weightless Synapse

The weightless synapse works very similar to the weighted synapse. The primary difference is that there are no weights in the weightless synapse. It provides a connection between each of the neurons in the source layer to every other neuron in the target layer. Figure 2.4 shows the weightless synapse.

### Figure 2.4: The Weightless Synapse

![](img/ca527e33755705ea7936d7eb25387bb5_68_1.png)

The weightless synapse is implemented inside of the WeightlessSynapse class. The following line of code will construct a weightless synapse.

```
ISynapse synapse = new WeightlessSynapse(from,to);
```

The weightless synapse is used when you would like to fully connect two layers, but want the information to pass through to the target layer untouched. The weightless synapse is unteachable.

## Using the OneToOne Synapse

The one to one synapse works very similar to the weightless synapse. Like the weightless synapse, the one to one synapse does not include any weight values. The primary difference is that every neuron in the source layer is connected to the corresponding neuron in the target layer. Each neuron is connected to only one other neuron. Because of this, the one to one synapse requires that the source and target layers have the same number of neurons. Figure 2.5 shows the one to one synapse.

### Figure 2.5: The One to One Synapse

![](img/ca527e33755705ea7936d7eb25387bb5_69_0.png)

The following code segment shows how to construct a neural network that makes use of a one to one layer. The one to one layer is used in conjunction with a context layer.

```
ILayer context = new ContextLayer(2);
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(1));
network.AddLayer(hidden = new BasicLayer(2));
hidden.AddNext(context, SynapseType.OneToOne);
context.AddNext(hidden);
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
```

The one to one synapse is generally used to directly feed the values from the output of a layer to a context layer. However, it can serve any purpose where you would like to send a copy of the output of one layer to another similarly sized layer.

## Using the Direct Synapse

The direct synapse is useful when you want to send a complete copy of the output from the source to every neuron in the target. Most layers are not designed to accept an array from every source neuron, so the number of layers that the direct synapse can be used with is limited. Currently, the only Encog layer type that supports the DirectSynapse is the RadialBasisFunctionLayer class. Figure 2.6 shows how the direct synapse works.

### Figure 2.6: The Direct Synapse

![](img/ca527e33755705ea7936d7eb25387bb5_70_0.png)

The following code segment shows how to use the DirectSynapse.

```
RadialBasisFunctionLayer rbfLayer;
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(
new ActivationLinear(), false, 2));
network.AddLayer(rbfLayer = new RadialBasisFunctionLayer(4),
SynapseType.Direct);
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
```
