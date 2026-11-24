```
steps_per_epoch=2048 // 16, epochs=20,
validation_data=validation_generator, validation_steps=832//16)

print('training finished!!')

# save coefficients
model.save('CatsVersusDogs.trained')

# Get training and test loss histories
training_loss = history.history['loss']
accuracy = history.history['acc']

# Create count of the number of epochs
epoch_count = range(1, len(training_loss) + 1)

# Visualize loss history
plt.figure(0)
plt.plot(epoch_count, training_loss, 'r--')
plt.plot(epoch_count, accuracy, 'b--')
plt.legend(['Training Loss ', 'Accuracy'])
plt.xlabel('Epoch ')
plt.ylabel('History')
plt.grid(True)
plt.show(block=True);
```

Save the code in a file called CatsVersusDogsTrain.py.

# How the code works

The CatsVersusDogsTrain.py code has 93 lines, and it's surprising what you can do with so few lines of code. We examine each of the major blocks of code in the CatsVersusDogsTrain.py program in turn.

First, you import all the libraries:

```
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
from tensorflow.keras.preprocessing.image import ImageDataGenerator
from tensorflow.keras.layers import *
```