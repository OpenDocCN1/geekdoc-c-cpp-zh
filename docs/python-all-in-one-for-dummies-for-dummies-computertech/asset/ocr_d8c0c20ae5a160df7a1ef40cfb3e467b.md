# Building a Python Neural Network in TensorFlow

For our neural-network example in TensorFlow, we will use the same network that we used to implement an XOR gate with Python. Figure 2-1 shows the two-layer neural network we used; Figure 2-5 shows the new three-layer neural network. Refer to Table 2-1 for the truth table for both networks.

![](bbox=[0.21, 0.26, 0.75, 0.54])

FIGURE 2-5: Our TensorFlow three-layer neural network.

TensorFlow is a Python-friendly application framework and collection of functions designed for AI uses, especially with neural networks and machine learning. It uses Python to provide a user-friendly convenient front-end while executing those applications by high performance C++ code.

Keras is an open source neural-network library that enables fast experimentation with neural networks, deep learning, and machine learning. In 2017, Google decided to natively support Keras as the preferred interface for TensorFlow. Keras provides the excellent and intuitive set of abstractions and functions whereas TensorFlow provides the efficient underlying implementation.

The five steps to implementing a neural network in Keras with TensorFlow are

+   1. Load and format your data.
+   2. Define your neural network model and layers.
+   3. Compile the model.