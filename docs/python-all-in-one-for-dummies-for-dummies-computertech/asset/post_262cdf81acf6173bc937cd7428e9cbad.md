
## CONVOLUTIONAL NEURAL NETWORKS

CNNs work by scanning images and analyzing them chunk by chunk, say at a 5x5 window that moves by a stride length of two pixels each time until it spans the entire message. It’s like looking at an image using a microscope; you see only a small part of the picture at any one time, but eventually you see the whole picture. Every time we loop through the data is called an epoch.

Going to a CNN network on a Raspberry Pi increased the single epoch time to 1,000 seconds from the 10-second epoch we had on the simple two-layer network. And it has a CPU utilization of 352 percent, which means it is using 3.5 cores on the Raspberry Pi, a machine that only has a total of 4. This amounts to a pretty high utilization of the Raspberry Pi 3B+. The little board is using almost 3.8W up from about 1.5W normally.

You can see the complexity of our new network by looking at the `model.summary()` results:

| Layer (type) | Output Shape | Param # |
|---|---|---|
| conv2d (Conv2D) | (None, 150, 150, 32) | 896 |
| max_pooling2d (MaxPooling2D) | (None, 75, 75, 32) | 0 |
| conv2d_1 (Conv2D) | (None, 75, 75, 32) | 9248 |
| max_pooling2d_1 (MaxPooling2D) | (None, 37, 37, 32) | 0 |
| conv2d_2 (Conv2D) | (None, 37, 37, 64) | 18496 |
| max_pooling2d_2 (MaxPooling2D) | (None, 18, 18, 64) | 0 |
| dropout (Dropout) | (None, 18, 18, 64) | 0 |
| flatten (Flatten) | (None, 20736) | 0 |
| dense (Dense) | (None, 64) | 1327168 |
| dropout_1 (Dropout) | (None, 64) | 0 |
| dense_1 (Dense) | (None, 2) | 130 |

Total params: 1,355,938
Trainable params: 1,355,938
Non-trainable params: 0

### The code

```python
import libraries

import numpy as np
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import seaborn as sns
import tensorflow as tf
from tensorflow.python.framework import ops
from tensorflow.examples.tutorials.mnist import input_data
from PIL import Image
from tensorflow.keras.preprocessing.image import ImageDataGenerator

from tensorflow.keras.layers import *

# Load data

img_width = 150
img_height = 150
train_data_dir = 'data/train'
valid_data_dir = 'data/validation'

datagen = ImageDataGenerator(rescale = 1./255)

train_generator = datagen.flow_from_directory(
    directory=train_data_dir,
    target_size=(img_width, img_height),
    classes=['dogs', 'cats'],
    class_mode='binary',
    batch_size=16)

validation_generator = datagen.flow_from_directory(directory=valid_data_dir,
    target_size=(img_width, img_height),
    classes=['dogs', 'cats'],
    class_mode='binary',
    batch_size=32)

# build model

model = tf.keras.Sequential()

model.add(Conv2D(32, (3, 3), input_shape=(150, 150, 3), padding='same',
    activation='relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))

model.add(Conv2D(32, (3, 3), padding='same', activation='relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))

model.add(Conv2D(64, (3, 3), activation='relu', padding='same'))
model.add(MaxPooling2D(pool_size=(2, 2)))

model.add(Dropout(0.25))
model.add(Flatten())
model.add(Dense(64, activation='relu'))
model.add(Dropout(0.5))
model.add(Dense(2, activation='softmax'))

model.compile(optimizer=tf.train.AdamOptimizer(),
               loss='sparse_categorical_crossentropy',
               metrics=['accuracy'])

print(model.summary())

# train model

print('starting training...')
history = model.fit_generator(generator=train_generator,
                              steps_per_epoch=2048 // 16, epochs=20,
                              validation_data=validation_generator, validation_steps=832//16)

print('training finished!')

# save coefficients

model.save("CatsVersusDogs.trained")

# Get Training and test loss histories
training_loss = history.history['loss']
accuracy = history.history['acc']
# Create count of the number of epochs
epoch_count = range(1, len(training_loss) + 1)

# Visualize loss history
plt.figure(0)
plt.plot(epoch_count, training_loss, 'r--')
plt.plot(epoch_count, accuracy, 'b--')
plt.legend(['Training loss', 'Accuracy'])
plt.xlabel('Epoch')
plt.ylabel('History')
plt.grid(True)
plt.show(block=True)
```

Save the code into a file called CatsVersusDogs.py.

### Examining the code

The code has 93 lines. It's pretty amazing what we can do with so few lines of code.

If you want to learn more about neural networks and machine learning, refer back to Book 4.

First, we import all the libraries:

```python
import libraries
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.image as mpimg
import seaborn as sns
import tensorflow as tf
from tensorflow.python.framework import ops
from tensorflow.examples.tutorials.mnist import input_data
from PIL import Image
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.layers import *
```

Next, we massage the data into tensors (matrices) for training through our neural network. The cat and dog images are stored under separate directories under data:

```python
# load data
img_width = 150
img_height = 150
train_data_dir = 'data/train'
valid_data_dir = 'data/validation'
datagen = ImageDataGenerator(rescale = 1./255)
train_generator = datagen.flow_from_directory(
    directory=train_data_dir,
    target_size=(img_width, img_height),
    classes=['dogs', 'cats'],
    class_mode='binary',
    batch_size=16)
validation_generator = datagen.flow_from_directory(directory=valid_data_dir,
    target_size=(img_width, img_height),
    classes=['dogs', 'cats'],
    class_mode='binary',
    batch_size=32)
```

Now we build the neural network that forms the basis of the machine-learning model. It is a six-layer neural network:

```python
# build model

model = tf.keras.Sequential()
```

The first layer is a 2D convolutional neural network that starts to extract features from the photograph. We are using the RELU (rectified linear unit) as the neuron activation function. This is quite common:

```python
model.add(Conv2D(32, (3, 3), input_shape=(150, 150, 3), padding='same', activation='relu'))
```

This next layer, MaxPooling2D, simplifies the features found in the previous layer:

```python
model.add(MaxPooling2D(pool_size=(2, 2)))
```

Next, another two layers of convolutional neural networks are added, each followed by a pooling layer:

```python
model.add(Conv2D(32, (3, 3), padding='same', activation='relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))

model.add(Conv2D(64, (3, 3), activation='relu', padding='same'))
model.add(MaxPooling2D(pool_size=(2, 2)))
```

One of the problems with neural networks is called “overfitting” — when the machine matches the data too closely such that the network won’t match any new, slightly different pictures. Dropout layers help here by randomly setting input units to zero. We are removing 25 percent of the input units in this layer:

```python
model.add(Dropout(0.25))
```

Now we flatten the data into a one-dimensional array and then use a final densely connected 64-neuron layer:

```python
model.add(Flatten())
model.add(Dense(64, activation='relu'))
```

Next, drop out another 50 percent of the input units to help with overfitting:

```python
model.add(Dropout(0.5))
```

And finally, our output layer “Cat or Dog”:

```python
model.add(Dense(2, activation='softmax'))
model.compile(optimizer=tf.train.AdamOptimizer(),
                  loss='sparse_categorical_crossentropy',
                  metrics=['accuracy'])

print(model.summary())

# train model
```

This training on 1,000 pictures takes about five hours on a Raspberry Pi 3B+:

```python
print('starting training...')
history = model.fit_generator(generator=train_generator,
                                  steps_per_epoch=2048 // 16, epochs=20,
                                  validation_data=validation_generator, validation_steps=832//16)

print('training finished!')
```

This next line of code saves the coefficients for use later. This saves five hours per run!

```python
# save coefficients
model.save('CatsVersusDogs.trained')
```

Finally, we generate a graph using MatPlotLib that shows how the accuracy improves with each epoch:

```python
# Get training and test loss histories
training_loss = history.history['loss']
accuracy = history.history['acc']
```
