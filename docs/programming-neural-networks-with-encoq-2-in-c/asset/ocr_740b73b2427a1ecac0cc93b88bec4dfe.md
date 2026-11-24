Entire chapters could be written about RBF neural networks. This example shows the basics of how to use a RBF neural network.

# Adaptive Resonance Theory

Adaptive Resonance Theory (ART) is a form of neural network developed by Stephen Grossberg and Gail Carpenter. There are several versions of the ART neural network, which are numbered ART-1, ART-2 and ART-3. The ART neural network is trained using either a supervised or unsupervised learning algorithm, depending on the version of ART being used. ART neural networks are used for pattern recognition and prediction.

This section will focus on ART1 using unsupervised training. The ART1 example we will look at will function similar to the self-organizing map (SOM) seen in Chapter 9. The ART neural network will accept bipolar or binary patterns and then group them.

The ART network is a simple two-layer neural network. This network is shown in Figure 14.6.

# Figure 14.6: The Adaptive Resonance Theory 1 (ART1) Network

![](bbox=[0.09, 0.53, 0.22, 0.75])

As you can see, there is an input and an output layer. A pattern is presented to the input layer, and the winning output neuron determines the group to which the pattern has been assigned. This example can be seen in Listing 14.2.

# Listing 14.2: Adaptive Resonance Theory

```
using System;
```