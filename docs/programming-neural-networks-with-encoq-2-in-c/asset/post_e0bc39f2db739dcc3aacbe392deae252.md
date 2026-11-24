
## Understanding one-of-n Normalization

One-of-n is a very simple form of normalization. For an example, consider the forest cover example that we will examine in this chapter. The input to the neural network is statistics about a sample of forest region. The output signifies which of seven different tree types may be covering this land. The seven tree types are listed as follows:

- Spruce/Fir
- Lodgepole Pine
- Ponderosa Pine
- Cottonwood/Willow
- Aspen
- Douglas-fir
- Krummholz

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

## Understanding Equilateral Normalization

The output neurons are constantly checked against the ideal output values provided in the training set. The error between the actual output and the ideal output is represented by a percent. This can cause a problem for the one-of-n normalization method. Consider whether the neural network predicted a Spruce/Fir tree, when it should have predicted a Ponderosa Pine. We would have output and ideal as follows:

```
Ideal Output: 1,-1,-1,-1,-1,-1,-1
Actual Output: -1,1,-1,-1,-1,-1,-1
```

The problem is that only two output neurons are incorrect. We would like to spread the “guilt” for this error over more of the neurons. To do this, we must come up with a unique set of values for each. Each set of values should have an equal Euclidean distance from the others. The equal distance makes sure that incorrectly choosing tree 3 for tree 4 has the same error weight as choosing tree 5 for tree 1.

The following code segment shows how to use the Equilateral class to generate these values.

```
Equilateral eq = new Equilateral(7,-1,1);
for(int i=0;i<7;i++)
{
 StringBuilder line = new StringBuilder();
 line.Append(i);
 line.Append(':');

 double[] d = eq.Encode(i);

 for(int j=0;j<d.Length;j++)
 {
 if (j>0 )
 {
 line.Append(',');
 line.Append(d[j]);
 }
 Console.WriteLine(line.ToString());
}
```

This would produce the following output.

```
0:0.7637,0.4409,0.3118,0.2415,0.1972,0.1666
1:-0.7637,0.4409, 0.3118, 0.2415, 0.1972, 0.1666
2:0.0,-0.8819, 0.3118, 0.2415, 0.1972, 0.1666
3:0.0,0.0,-0.9354, 0.2415, 0.1972, 0.1666 ,
4:0.0,0.0,0.0,-0.9660, 0.1972, 0.1666
5:0.0,0.0,0.0,0.0,0,-0.9860,0.1666
6:0.0,0.0,0.0,0.0,0.0,0.0,-1.0
```

These are the values that would be used for tree types 0 through 6. As you can see the difference between each of these usually involves more than one neuron. This will spread the training more effectively. Equilateral normalization requires that there be at least three sets. If there are only two sets, simply use one-of-n encoding, as the error will have to be equally spread over the two output neurons, as there are only two.

The Euclidean normalization technique produces one fewer output neurons than one-of-n. Notice that each of the above sets contains only six numbers. This is a side effect of finding values that are equal in distance.

What is meant by each of the sets being equal in distance from each other? It means that their Euclidean distance is equal. The Euclidean distance can be calculated using Equation 6.2.

### Equation 6.2: Euclidean Distance

![](img/ca527e33755705ea7936d7eb25387bb5_168_0.png)

In the above equation the variable “l” represents the ideal output value, the variable “a” represents the actual output value. There are “n” sets of ideal and actual. Every set of values in the above listing will produce a Euclidean distance of 0.623. Euclidean normalization is implemented using the Equilateral class in Encog.

## Using the DataNormalization Class

Encog supports normalization using the DataNormalization class. The normalization class works by accepting data through input fields and processing them into output fields. There are really two ways to use the DataNormalization class. They are summarized as follows:

- Batch processing
- Single record processing

In single record processing, you provide a set of numbers to be normalized. These numbers are normalized and returned to you. Batch processing accepts a data source and data target. All records are read from the data source, then normalized, and written to the data target. Often you will batch process data from one CSV file to another. Batch processing is particularly useful when training a neural network. Single record processing is very useful for when you are actually using the neural network.

## Using Normalization in Batch Mode

The general format for using the **DataNormalization** class in batch mode is as follows.

```
DataNormalization norm = new DataNormalization();

norm.Report = this;
norm.Target = ...data target...;
norm.AddInputField(... Input Field 1 ...);
norm.AddInputField(... Input Field 2 ...);
norm.AddInputField(... Input Field 3 ...);

norm.AddOutputField(... Output Field 1 ...);
norm.AddOutputField(... Output Field 2 ...);
norm.AddOutputField(... Output Field 3 ...);

norm.AddSegregator(... Segregator 1...);

norm.Process();
```

First, a new **DataNormalization** object is created. Then a reporting object is specified. The reporting object will receive status updates as normalization progresses. A normalization job can take some time to process when dealing with large data sets.

Next, the input and output fields are added. The input fields specify the data sources to use. The data may come from one single source, or it may come from several to be aggregated together. The output fields specify how the data should be normalized. Segregators can also be added to trim some of the data. Segregators can be very useful for separating the data into groups. One group might be used to train the network, a second might be used to evaluate the network after it has been trained. The forest cover example, shown later in this chapter, will expand upon batch normalization processing.

## Using Normalization in Single Record Mode

Using a **DataNormalization** object in single record mode is a simplified form of batch mode. There is no need to specify a reporting object, segregators or data target. The results for a single record will be calculated very quickly and returned in an **INeuralData** object.

```
DataNormalization norm = new DataNormalization();

norm.AddInputField( ... Input Field 1 ... );
norm.AddInputField( ... Input Field 2 ... );
norm.AddInputField( ... Input Field 3 ... );

norm.AddOutputField(... Output Field 1 ... );
norm.AddOutputField(... Output Field 2 ... );
norm.AddOutputField(... Output Field 3 ... );

NeuralData input = norm.BuildForNetworkInput(data);
NeuralData output = this.network.Compute(input);
```

As you can see, the input and output fields are created, and added, just as before. However, rather than calling **Process**, we call **BuildForNetworkInput**. This method will create input suitable for the **Compute** method of the **BasicNetwork** class.

### Specifying the Input Fields

Input fields map to the individual elements from the raw data. Output fields specify the normalized fields that are produced by the normalization class. However, these "output fields" will then become the input to the neural network. There is not necessarily a one-to-one correspondence between the normalization input fields and output fields. Some of the raw data may be ignored, or used to filter the rest of the data.

There are several different types of input fields that the Encog normalization class can work with. All input fields must implement the interface **InputField**. Input fields simply specify where to get a value from; they do not specify how to normalize it. The output fields will specify how fields are to be normalized. Input can be taken from a number of different sources. The different input field types are covered in the next sections.
