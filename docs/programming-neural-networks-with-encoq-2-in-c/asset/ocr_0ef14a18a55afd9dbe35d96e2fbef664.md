Jordan neural network the order becomes very important. The training set element previously supported is still affecting the neural network. This becomes very important for predictive neural networks.

This makes Elman neural networks very useful for temporal neural networks. Consider how the temporal neural network in Chapter 10, “Using Temporal Data”, was structured. We specified a window size and created input neurons to match this size and created the predictive window. An Elman neural network does not require this predictive window. There is usually a single input neuron for each piece of data used to predict, and a single output neuron for each piece of data predicted.

Dr. Jeffrey Elman created the Elman neural network. Dr. Elman used an XOR pattern to test his neural network. However, he did not use a typical XOR pattern like we’ve seen in previous chapters. He used a XOR pattern collapsed to just one input neuron. Consider the following XOR truth table.

```
1.0 XOR 0.0 = 1.0
0.0 XOR 0.0 = 0.0
0.0 XOR 1.0 = 1.0
1.0 XOR 1.0 = 0.0
```

We now wish to collapse this to a string of numbers. To do this simply read the numbers left-to-right, line-by-line. This produces the following:

```
1.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 1.0, 1.0, 1.0, 0.0
```

We will create a neural network that accepts one number from the above list, and should predict the next number. This same data will be used with a Jordan neural network later in this chapter. Sample input to this neural network would be as follows:

```
Input Neurons: 1.0 => Output Neurons: 0.0
Input Neurons: 0.0 => Output Neurons: 1.0
Input Neurons: 1.0 => Output Neurons: 0.0
Input Neurons: 0.0 => Output Neurons: 0.0
Input Neurons: 0.0 => Output Neurons: 0.0
Input Neurons: 0.0 => Output Neurons: 0.0
```

It would be impossible to train a typical feedforward neural network for this. The training information would be contradictory. Sometimes an input of 0 results in a 1; other times it results in a 0. An input of 1 has similar issues. The neural network needs context: it should look at what comes