# Figure 12.4: The Jordan Neural Network

![](bbox=[0.164, 0.143, 0.529, 0.453])

As you can see, a context layer is used. However, the output from the output layer is fed back to the context layer, rather than the hidden layer. This small change in the architecture can make the Jordan neural network better for certain temporal prediction tasks.

Short of trial and error, it can be difficult to determine if an Elman or Jordan neural network will perform better. For example, the Jordan neural network presented here does not work nearly as well as the Elman neural network with the XOR example from earlier in this chapter. However, for certain market simulations that I’ve worked with, the Jordan network sometimes delivered better results than Elman. It really comes down to trial and error.

To construct a Jordan neural network, the **JordanPattern** should be used. The following code demonstrates this.

```
JordanPattern pattern = new JordanPattern();
pattern.ActivationFunction = new ActivationTANH();
pattern.InputNeurons = 1;
pattern.AddHiddenLayer(2);
pattern.OutputNeurons = 1;
```