

## 卷积神经网络

CNN 的工作原理是扫描图像并逐块分析，例如使用 5x5 的窗口，每次移动两像素的步长，直到覆盖整个图像。这就像用显微镜观察图像；每次只能看到图像的一小部分，但最终你会看到整幅图像。每次遍历数据称为一个时代（epoch）。

在树莓派上运行 CNN 网络后，单个时代的时间从简单两层网络的 10 秒增加到了 1,000 秒。且 CPU 利用率为 352%，这意味着它正在使用树莓派上的 3.5 个核心，而该机器总共只有 4 个核心。这在树莓派 3B+ 上属于相当高的利用率。该小型板子的功耗从正常情况下的约 1.5W 增加到近 3.8W。

你可以通过查看 `model.summary()` 的结果来了解我们新网络的复杂度：

| 层 (类型) | 输出形状 | 参数数量 |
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

总参数: 1,355,938
可训练参数: 1,355,938
非可训练参数: 0

### 代码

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

将代码保存为名为 CatsVersusDogs.py 的文件。

### 检查代码

代码共有 93 行。用这么少的代码就能做到这些，真是令人惊叹。

如果你想了解更多关于神经网络和机器学习的内容，请回到第 4 本书。

首先，我们导入所有库：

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

接下来，我们将数据整理成张量（矩阵），以便通过神经网络进行训练。猫和狗的图像存储在 data 目录下的不同子目录中：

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

现在我们构建构成机器学习模型基础的神经网络。这是一个六层神经网络：

```python
# build model

model = tf.keras.Sequential()
```

第一层是一个 2D 卷积神经网络，开始从照片中提取特征。我们使用 RELU（整流线性单元）作为神经元激活函数。这非常常见：

```python
model.add(Conv2D(32, (3, 3), input_shape=(150, 150, 3), padding='same', activation='relu'))
```

接下来的这一层 MaxPooling2D 简化了前一层中发现的特征：

```python
model.add(MaxPooling2D(pool_size=(2, 2)))
```

接下来，又添加了两层卷积神经网络，每层后面都跟着一个池化层：

```python
model.add(Conv2D(32, (3, 3), padding='same', activation='relu'))
model.add(MaxPooling2D(pool_size=(2, 2)))

model.add(Conv2D(64, (3, 3), activation='relu', padding='same'))
model.add(MaxPooling2D(pool_size=(2, 2)))
```

神经网络的一个问题叫做“过拟合”——即机器过于紧密地匹配数据，以至于网络无法匹配任何新的、略有不同的图片。Dropout 层通过随机将输入单元设置为零来提供帮助。我们在此层中移除了 25% 的输入单元：

```python
model.add(Dropout(0.25))
```

现在我们将数据展平为一维数组，然后使用一个最终的全连接 64 神经元层：

```python
model.add(Flatten())
model.add(Dense(64, activation='relu'))
```

接下来，再丢弃 50% 的输入单元以帮助防止过拟合：

```python
model.add(Dropout(0.5))
```

最后，我们的输出层“猫或狗”：

```python
model.add(Dense(2, activation='softmax'))
model.compile(optimizer=tf.train.AdamOptimizer(),
                  loss='sparse_categorical_crossentropy',
                  metrics=['accuracy'])

print(model.summary())

# train model
```

在树莓派 3B+ 上对 1,000 张图片进行此训练大约需要五个小时：

```python
print('starting training...')
history = model.fit_generator(generator=train_generator,
                                  steps_per_epoch=2048 // 16, epochs=20,
                                  validation_data=validation_generator, validation_steps=832//16)

print('training finished!')
```

接下来这行代码保存系数以供以后使用。每次运行可节省五个小时！

```python
# save coefficients
model.save('CatsVersusDogs.trained')
```

最后，我们使用 MatPlotLib 生成一个图表，显示准确率如何随每个时代提高：

```python
# Get training and test loss histories
training_loss = history.history['loss']
accuracy = history.history['acc']
```

