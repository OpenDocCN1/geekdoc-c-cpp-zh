
What other things could you try to improve the accuracy of this machine-learning program? You could use data augmentation (increasing the training samples by rotating, shifting, and zooming the pictures) and a variety of other techniques that are beyond the scope of this introduction to machine learning.

## The CNN model code

The following code has the same overall structure as the last program. The only significant change is the addition of the new layers for the CNN network (fWTensorflow.py):

```python
# import libraries
import os
os.environ["PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION"]="python"
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import seaborn as sns
import tensorflow as tf
from tensorflow.python.framework import ops
from PIL import Image

# Import Fashion MNIST
fashion_mnist = tf.keras.datasets.fashion_mnist

(train_images, train_labels), (test_images, test_labels) \
= fashion_mnist.load_data()

class_names = ["T-shirt/top", "Trouser",
'Pullover', "Dress", "Coat",
'Sandal', "Shirt", "Sneaker", "Bag", "Ankle boot"]

train_images = train_images / 255.0

test_images = test_images / 255.0

# Prepare the training images
train_images = train_images.reshape(train_images.shape[0], 28, 28, 1)

# Prepare the test images
test_images = test_images.reshape(test_images.shape[0], 28, 28, 1)

model = tf.keras.Sequential()

input_shape = (28, 28, 1)
model.add(tf.keras.layers.Conv2D(32, kernel_size=(3, 3), activation='relu',
input_shape=input_shape))
model.add(tf.keras.layers.BatchNormalization())

model.add(tf.keras.layers.Conv2D(32, kernel_size=(3, 3), activation='relu'))
model.add(tf.keras.layers.BatchNormalization())
model.add(tf.keras.layers.MaxPooling2D(pool_size=(2, 2)))
model.add(tf.keras.layers.Dropout(0.25))

model.add(tf.keras.layers.Conv2D(64, kernel_size=(3, 3), activation='relu'))
model.add(tf.keras.layers.BatchNormalization())
model.add(tf.keras.layers.Dropout(0.25))

model.add(tf.keras.layers.Conv2D(128, kernel_size=(3, 3), activation='relu'))
model.add(tf.keras.layers.BatchNormalization())
model.add(tf.keras.layers.MaxPooling2D(pool_size=(2, 2)))
model.add(tf.keras.layers.Dropout(0.25))

model.add(tf.keras.layers.Flatten())

model.add(tf.keras.layers.Dense(512, activation='relu'))
model.add(tf.keras.layers.BatchNormalization())
model.add(tf.keras.layers.Dropout(0.5))

model.add(tf.keras.layers.Dense(128, activation='relu'))
model.add(tf.keras.layers.BatchNormalization())
model.add(tf.keras.layers.Dropout(0.5))

model.add(tf.keras.layers.Dense(10, activation='softmax'))

model.compile(optimizer=tf.optimizers.Adam(),
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])

model.fit(train_images, train_labels, epochs=5)

# test with 10,000 images
test_loss, test_acc = model.evaluate(test_images, test_labels)
print('10,000 image Test accuracy:', test_acc)

# run test image from Fashion_MNIST data

img = test_images[15]
img = (np.expand_dims(img,0))
singlePrediction = model.predict(img,steps=1)
print("Prediction Output")
print(singlePrediction)
print()
NumberElement = singlePrediction.argmax()

Element = np.amax(singlePrediction)

print ("Our Network has concluded that the image number '15' is a "
      +class_names[NumberElement])
print (str(int(Element*100)) + "% Confidence Level")
```

## The results, round 2

The run on the Raspberry Pi 3B+ took about seven hours to complete and about 1.5 hours on the Raspberry Pi 4B+. It will take about 40 minutes on a Raspberry Pi 5. The results follow:

```
10,000 image Test accuracy: 0.8601
[Prediction Output]
[5.9128129e-06 9.9997270e-01 1.5681641e-06 8.1399973e-06 1.5611777e-06
 7.0504885e-07 5.514642e-06 2.2484977e-07 3.0450330e-06 5.6885598e-07]]
Our Network has concluded that the image number '15' is a Trouser
```

The key number here is the 10,000-image test accuracy, which at 86 percent is lower than the accuracy of our previous, simpler machine-learning neural network (87 percent). Why did this happen?

I originally thought that might be the common problem of *overfitting* the training data. The lower accuracy could have been from *overfitting* the training data, in which the trained network recognizes the training set better but loses the capability to recognize new test data. This type of issue again highlights the fact that using machine-learning programs is an art and a science. I decided to run another test using 20 epochs (taking about four hours on my Raspberry Pi 4B+) and the accuracy increased to 93.5 percent, so it wasn't overfitted at five epochs.

Choosing which machine-learning neural network to use to work with your data is one of the major decisions you will make in your design. However, understanding activation functions, dropout management, and loss functions will also deeply affect the performance of your machine-learning program. Dropouts especially can be important in managing overfitting and overtraining. Dropout layers randomly “drop out” nodes, thus temporarily creating a different network. Optimizing all these parameters simultaneously is a difficult task that requires research and experience. Some of this really is rocket science!

## Visualizing with Matplotlib

Now that we've moved to a GUI-based development environment, we're going to run our base code again and analyze the run by using Matplotlib. We're using a Raspberry Pi for these experiments, but you can use a Mac, a PC, or another Linux system. If you can install TensorFlow, Matplotlib, and Python on your computer system, you can do these experiments.

To install Matplotlib on your Raspberry Pi, type `pip3 install matplotlib`.

We add the `history` variable to the output of `model.fit` to collect data. Next, we add Matplotlib commands to graph the loss and the accuracy from our epochs and then to add figure displays for our two individual image tests.

Using nano (or your favorite text editor), create the `FashionMLPlot.py` file and enter the following code:

```python
# import libraries
import os
os.environ["PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION"]="python"
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import seaborn as sns
import tensorflow as tf
from tensorflow.python.framework import ops

from PIL import Image

# Import Fashion MNIST
fashion_mnist = tf.keras.datasets.fashion_mnist

(train_images, train_labels), (test_images, test_labels) = \
    fashion_mnist.load_data()

class_names = ['T-shirt/top', 'Trouser', 'Pullover', 'Dress', 'Coat',
               'Sandal', 'Shirt', 'Sneaker', 'Bag', 'Ankle boot']

train_images = train_images / 255.0

test_images = test_images / 255.0

model = tf.keras.Sequential()
model.add(tf.keras.layers.Flatten(input_shape=(28,28)))
model.add(tf.keras.layers.Dense(128, activation='relu' ))
model.add(tf.keras.layers.Dense(10, activation='softmax' ))

model.compile(optimizer=tf.optimizers.Adam(),
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])

history = model.fit(train_images, train_labels, epochs=2)

# Get training and test loss histories
training_loss = history.history['loss']
accuracy = history.history['accuracy']

# Create count of the number of epochs
epoch_count = range(1, len(training_loss) + 1)

# Visualize loss history
plt.figure(0)
plt.plot(epoch_count, training_loss, 'r--')
plt.plot(epoch_count, accuracy, 'b--')
plt.legend(['Training Loss', 'Accuracy'])
plt.ylabel('Epoch')
plt.xlabel('Training Loss', 'Accuracy')
plt.ylim([0,0.01])

test_loss, test_acc = model.evaluate(test_images, test_labels)

#run test image from Fashion_MNIST data

img = test_images[15]

plt.figure(1)
plt.imshow(img)
plt.show(block=False)
plt.pause(0.001)

img = np.expand_dims(img,0)
singlePrediction = model.predict(img,steps=1)

print ("Prediction Output")

print(singlePrediction)

print()

NumberElement = singlePrediction.argmax()

Element = np.amax(singlePrediction)
```
