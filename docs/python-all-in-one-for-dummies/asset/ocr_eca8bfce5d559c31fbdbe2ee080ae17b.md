```
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import seaborn as sns
import tensorflow as tf
from tensorflow.python.framework import ops
from PIL import Image
```

# Step 1: Load and format the data

In contrast to the example in Chapter 2 of this minibook, this time we’re using the built-in dataset reading capability. The program knows what this data is because of the import statement from tensorflow.examples.tutorials.mnist in the preceding code:

```
# Import Fashion MNIST
fashion_mnist = tf.keras.datasets.fashion_mnist
(train_images, train_labels), (test_images, test_labels) \
= fashion_mnist.load_data()
```

Next, we give some descriptive names to the ten classes in the Fashion_MNIST data:

```
class_names = [’T-shirt/top’, ’Trouser’,
’Pullover’, ’Dress’, ’Coat’,
’Sandal’, ’Shirt’, ’Sneaker’, ’Bag’, ’Ankle boot’]
```

Then we change the grayscale values of each of the images’ pixels from 0–255 to 0.0–1.0 so that the network can work with values between 0 and 1:

```
train_images = train_images / 255.0
test_images = test_images / 255.0
```

# Step 2: Define the neural network model and layers

Keras makes it very easy to add neural layers and change their sizes and activation functions. In our example, we also apply a bias to our activation function (relu), in this case with softmax, for the final output layer:

```
model = tf.keras.Sequential()
model.add(tf.keras.layers.Flatten(input_shape=(28,28)))
```