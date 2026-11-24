
### Network Diagram

![](img/ca527e33755705ea7936d7eb25387bb5_466_0.png)

### Creating from a Pattern

```
ElmanPattern pattern = new ElmanPattern();
Pattern.ActivationFunction = new ActivationTANH();
pattern.InputNeurons = 1;
pattern.AddHiddenLayer( 2 );
pattern.OutputNeurons = 1;
return pattern.Generate();
```

### Creating from Scratch

```
ILayer input = new BasicLayer(activation, true,
inputNeurons);
ILayer hidden = new BasicLayer(activation, true,
hiddenNeurons);
ILayer output = new BasicLayer(activation, true,
outputNeurons);
ILayer context = new ContextLayer(outputNeurons);
BasicNetwork network = new BasicNetwork();
network.AddLayer( input );
network.AddLayer( hidden );
network.AddLayer( output );
output.AddNext( context, SynapseType.OneToOne );
context.AddNext(hidden);

network.Structure.FinalizeStructure();
network.Reset();
```

## Radial Basis Function Neural Network

The Radial Basis Function neural network contains a hidden layer based on radial basis functions (RBF). A radial basis function is a function that peaks in the center and rapidly falls off in each direction along an axis. One of the most common examples of a RBF is the Gaussian function. The hidden layer consists of one or more RBF’s. This allows for a complex function to be modeled inside of the hidden layers. RBF neural networks are used for a variety of purposes, such as function approximation and prediction. The Radial Basis Function network was covered in Chapter 14.

### Network Diagram

![](img/ca527e33755705ea7936d7eb25387bb5_467_0.png)

### Creating from a Pattern

```
RadialBasisPattern pattern = new RadialBasisPattern();
pattern.InputNeurons = 2;
pattern.AddHiddenLayer(4);
pattern.OutputNeurons = 1;
BasicNetwork network = pattern.Generate();
```

### Creating from Scratch

```
ILayer input = new BasicLayer(new ActivationLinear(), false,
inputNeurons);
ILayer output = new BasicLayer(new ActivationLinear(), true,
outputNeurons);
BasicNetwork network = new BasicNetwork();
RadialBasisFunctionLayer rbfLayer = new RadialBasisFunctionLayer(
hiddenNeurons);
network.AddLayer(input);
network.AddLayer(rbfLayer, SynapseType.Direct);
network.AddLayer(output);
network.Structure.FinalizeStructure();
network.Reset();
network.TagLayer(RBF_LAYER, rbfLayer);
rbfLayer.RandomizeGaussianCentersAndWidths(0, 1);
```

## Recurrent Self-Organizing Map

The recurrent self-organizing map (RSOM) is a self-organizing map that has a recurrent layer. This combines elements of the Jordan Neural Network with the Kohonen Self Organizing Map. RSOM's are good at classifying temporal sequences. For example, it is good at analyzing historical index information and determining whether we are in a period of economic growth or decline. The Recurrent Self Organizing Map was not covered in this book.

### Network Diagram

![](img/ca527e33755705ea7936d7eb25387bb5_468_0.png)

### Creating from a Pattern

```
RSOMPattern pattern = new RSOMPattern();
pattern.InputNeurons = inputNeurons;
pattern.OutputNeurons = outputNeurons;
BasicNetwork result = pattern.Generate();
```

### Creating from Scratch

```
ILayer output = new BasicLayer(new ActivationLinear(), false,
outputNeurons);
ILayer input = new BasicLayer(new ActivationLinear(), false,
inputNeurons);
BasicNetwork network = new BasicNetwork();
ILayer context = new ContextLayer(outputNeurons);
network.AddLayer(input);
network.AddLayer(output);

output.AddNext(context, SynapseType.OneToOne);
context.AddNext(input);

network.Structure.FinalizeStructure();
```

## Self-Organizing Map

The Self-Organizing Map (SOM) is a neural network type introduced by Teuvo Kohonen. SOM's are used to classify data into groups. The Self Organizing Map was covered in Chapter 9.

### Network Diagram

![](img/ca527e33755705ea7936d7eb25387bb5_469_0.png)

### Creating from a Pattern

```
SOMPattern pattern = new SOMPattern();
pattern.InputNeurons = 3;
pattern.OutputNeurons = WIDTH * HEIGHT;
result = pattern.Generate();
```

### Creating from Scratch

```
ILayer input = new BasicLayer(new ActivationLinear(), false,
inputNeurons);
ILayer output = new BasicLayer(new ActivationLinear(), false,
outputNeurons);

BasicNetwork network = new BasicNetwork();
network.AddLayer(input);
network.AddLayer(output);
network.Structure.FinalizeStructure();
```

## Glossary

- **Activation Function**: A function used to scale the output of a neural network layer. If this activation function has a derivative, then propagation training can be used on the neural network.

- **Adaptive Resonance Theory (ART1)**: A neural network architecture that learns to classify patterns as they are presented. (2, 14)

- **Annealing Cycles**: The number of cycles that the simulated annealing training method will use per iteration. (8)

- **Artificial Intelligence (AI)**: A branch of computer science that seeks to give machines human-like intelligence. Neural networks are one tool used in AI. (1)

- **Artificial Neural Network (ANN)**: See neural network.

- **Autoassociation**: A means of pattern recognition where the output of the neural network is the entire pattern it recognized. The network returns the same data with which it was trained. (2, 12)

- **Backpropagation**: A propagation algorithm where the error gradients are applied directly to the weight matrix, scaled only by a learning rate. (5)

- **Backward Pass**: One of two passes in propagation training where the error gradients are calculated and used to determine changes that should be made to the weight matrix of a neural network. (5)

- **Basic Layer**: A very versatile Encog neural network layer type that is used in many different neural networks. It has a number of neurons, an activation function and optional threshold values. (2)

- **Batch Training**: The accumulation of the weight matrix deltas from a number of training set elements before these deltas are actually applied to the weight matrix. (5)

- **Best Matching Unit (BMU)**: The neuron, in a Self Organizing Map (SOM), that had the shortest Euclidean distance to the training data element. (9) (BMU)

- **Bidirectional Associative Memory:** A neural network type that forms bidirectional associations between two layers. (2)

- **Biological Neural Network:** The actual neural network contained in humans and other animals. This is what an artificial neural network attempts to simulate to some degree. (1)

- **BiPolar: Activation Function:** An activation function to support bipolar numbers. This maps a true value to 1 and a false value to -1. (3)

- **Black Box:** A computer system where the inputs and outputs are well understood; however, the means to produce the output is not known. (1)

- **Boltzmann Machine:** A simple recurrent neural network that adds a temperature element that randomizes the output of the neural network. (2, 12)

- **Bounding Box:** A box that is drawn around the relevant part of an image. (11)

- **Competitive Activation Function:** An activation function where only a certain number of neurons are allowed to fire. These winning neurons were the ones with the highest activation. (3)

- **Competitive Training:** A training method, typically used by a Self Organizing Map, which chooses a best matching unit (BMU) and further strengthens that neuron's activation for the current training element. (9)

- **Context Layer:** An Encog layer type that remembers the input values from the last iteration and uses those values as the output for the current iteration. This layer type is used for simple, recurrent neural network types such as the Elman and Jordan neural networks. (1, 12)

- **Counter-Propagation Neural Network:** A hybrid neural network that combines elements of a regular feedforward neural network and a Self Organizing Map. Counter-Propagation Neural Networks use both supervised and unsupervised training, which are called outstar and instar training respectively. (14) (CPN)

- **Crop:** The process where irrelevant portions of an image are removed. (11)

- **Crossover:** A simulation of the biological mating process in a Genetic Algorithm where elements from two "parent" solutions are combined to
