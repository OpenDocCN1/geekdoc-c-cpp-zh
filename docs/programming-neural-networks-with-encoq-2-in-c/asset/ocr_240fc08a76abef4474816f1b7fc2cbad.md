# Understanding one-of-n Normalization

One-of-n is a very simple form of normalization. For an example, consider the forest cover example that we will examine in this chapter. The input to the neural network is statistics about a sample of forest region. The output signifies which of seven different tree types may be covering this land. The seven tree types are listed as follows:

+   - Spruce/Fir
+   - Lodgepole Pine
+   - Ponderosa Pine
+   - Cottonwood/Willow
+   - Aspen
+   - Douglas-fir
+   - Krummholz

If we were using one-of-n normalization, the neural network would have seven output neurons. Each of these seven neurons would represent one tree type. The tree type predicted by the neural network would correspond to the output neuron with the highest activation.

Generating training data for one-of-n is relatively easy. Simply assign a +1 to the neuron that corresponds to the tree that should have been chosen, and a '-1' to the remaining neurons. For example, the Spruce/Fir tree type “ideal output” would be encoded as follows.

```
1,-1,-1,-1,-1,-1,-1
```

Likewise, the Ponderosa Pine would be encoded as follows.

```
-1,1,-1,-1,-1,-1,-1
```

The OutputOneOf class performs this sort of normalization. The one-of-n encoding is usually a good choice for input neurons. The example shown later in this chapter uses one-of-n to normalize the soil types used to predict the tree cover.

# Understanding Equilateral Normalization

The output neurons are constantly checked against the ideal output values provided in the training set. The error between the actual output and the ideal output is represented by a percent. This can cause a problem for the