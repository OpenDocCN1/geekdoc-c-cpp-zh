further enhanced. Chapter 2, “The Parts of an Encog Neural Network”, discussed the various layer types that Encog can use.

```
<BasicLayer
id="1"
native="org.encog.neural.networks.layers.BasicLayer">
```

Next, some information about the layer is provided. For this layer there are two neurons. The x and y coordinates are both 50. These coordinates are not used by Encog for any type of neural network processing. However, the Encog Workbench does make use of them to determine where to display the layer.

```
<neurons>2</neurons>
<x>50</x>
<y>50</y>
```

Thresholds, along with weights, allow the neural network to learn. The threshold values are stored in the following list:

```
<threshold>
-0.580476979917228,
0.9035488954678172
</threshold>
```

Some layers make use of activation functions. This layer uses a sigmoid activation function.

```
<activation>
<ActivationSigmoid></ActivationSigmoid>
</activation>
</BasicLayer>
```

This completes this layer.

```
</layers>
```

However, there are still two more layers to the neural network. The layer that was just seen was the input layer. There is also a hidden layer and an output layer. These layers are very similar to the input layer in their XML format, so they will not be shown.

```
</layers>
```