```
HopfieldPattern pattern = new HopfieldPattern();
pattern.InputNeurons = WIDTH * HEIGHT;
BasicNetwork hopfield = pattern.Generate();
```

If you would like to see the actual code necessary to create a Hopfield neural network, without a pattern, refer to Appendix C. This appendix shows every pattern that Encog supports, along with the actual code needed to create any of these neural network types.

Recall from Chapter 2, “The Parts of an Encog Neural Network” that Encog neural networks make use of a logic class to tell Encog how to process the neural network. Hopfield neural networks make use of the class **HopfieldLogic**.

```
HopfieldLogic hopfieldlogic = (HopfieldLogic)hopfield.Logic;
```

Next, we train the Hopfield neural network. Training a Hopfield neural network is very different from the sort of training that we performed with other network types in this book. Training a Hopfield neural network does not involve the many repetitions that other networks require. Due to the very simple, single-layer nature of the Hopfield neural network they are trained with a simple mathematical process. This is performed by the **AddPattern** method. The following lines of code do this.

```
for (int i = 0; i < PATTERN.Length; i++) {
    hopfieldLogic.AddPattern(ConvertPattern(PATTERN, i));
}
```

The **PATTERN** array contains the patterns on which the network will be trained. The **ConvertPattern** method converts the pattern strings into bipolar -1 and 1 values.

Finally, we call the **Evaluate** method twice to evaluate both the training patterns and the distorted patterns.

```
Evaluate(hopfield, PATTERN);
Evaluate(hopfield, PATTERN2);
}
```

The **Evaluate** method simply loops over an array and presents every pattern to the neural network. The **Evaluate** method is shown here.