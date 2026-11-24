convert the above array into an **INeuralData** object with the following line of code.

```
INeuralData data = new BasicNeuralData(input);
```

The interface **INeuralData** defines any “array like” data that may be presented to Encog. You must always present the input to the neural network inside of an **INeuralData** object. The class **BasicNeuralData** implements the **INeuralData** interface. The class **BasicNeuralData** is not the only way to provide Encog with data. There are other implementations of **INeuralData**, as well. We will see other implementations later in the book.

The **BasicNeuralData** class simply provides a memory-based data holder for the neural network. Once the neural network processes the input, an **INeuralData** based class will be returned from the neural network’s output layer. The output layer is discussed in the next section.

# Understanding the Output Layer

The output layer is the final layer in a neural network. The output layer provides the output after all of the previous layers have had a chance to process the input. The output from the output layer is very similar in format to the data that was provided to the input layer. The neural network outputs an array of doubles.

The neural network wraps the output in a class based on the **INeuralData** interface. Most of the built in neural network types will return a **BasicNeuralData** class as the output. However, future, and third party, neural network classes may return other classes based other implementations of the **INeuralData** interface.

Neural networks are designed to accept input, which is an array of doubles, and then produce output, which is also an array of doubles. Determining how to structure the input data, and attaching meaning to the output, are two of the main challenges to adapting a problem to a neural network. The real power of a neural network comes from its pattern recognition capabilities. The neural network should be able to produce the desired output even if the input has been slightly distorted.