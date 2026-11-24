# Breaking down the code

The first thing to note about our TensorFlow and Keras code is that it's much simpler and easier to understand than the two-layer model you wrote earlier in the chapter in Python using NumPy.

The following os.environ statement fixes an incompatibility with the protobuf library in some versions of TensorFlow. The library protobuf is used for serializing typed, structured data buried deep in the TensorFlow libraries. This incompatibility on some systems illustrates the complexity of installation of TensorFlow on some platforms. It may not be necessary for your computer, depending on how you installed TensorFlow. Next, you import all the libraries you need to run the example two-layer model. Note that TensorFlow includes Keras by default. And once again, we see our friend NumPy as the preferred way of handling matrices:

```
import os
os.environ["PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION"]="python"
import tensorflow as tf

from tensorflow.keras import layers

from tensorflow.keras.layers import Activation, Dense

import numpy as np
```

# Step 1: Load and format your data

In this case, you just set up the truth table for the XOR gate with NumPy arrays. Loading and formatting your data can get much more complex when you have large, diverse, cross-correlated sources of data:

```
# X = input of our 3 input XOR gate
# set up the inputs of the neural network (right from the table)
X = np.array([[0,0,0], [0,0,1], [0,1,0],
              [0,1,1], [1,0,0], [1,0,1], [1,1,0], [1,1,1]], dtype=float)
# y = our output of our neural network
y = np.array([[1], [0], [0], [0], [0],
              [0], [0], [1]], dtype=float)
```

# Step 2: Define your neural network model and layers

This step is where the power of Keras shines. Adding more neural layers and changing their size and activation functions are simple tasks. We use relu, which is a simple, general-purpose linear activation function. We also apply a bias