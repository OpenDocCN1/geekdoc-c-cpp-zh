```
# Import Fashion MNIST
fashion_mnist = input.data.read_data_sets('input/data',
one_hot=True)

fashion_mnist = tf.keras.datasets.fashion_mnist

(train_images, train_labels), (test_images, test_labels) \
= fashion_mnist.load_data()
```

```
class_names = ['T-shirt/top', 'Trouser',
'Pullover', 'Dress', 'Coat',
'Sandal', 'Shirt', 'Sneaker', 'Bag', 'Ankle boot']
```

```
train_images = train_images / 255.0

test_images = test_images / 255.0
```

```
model = tf.keras.Sequential()

model.add(tf.keras.layers.Flatten(input_shape=(28,28)))
model.add(tf.keras.layers.Dense(128, activation='relu'))
model.add(tf.keras.layers.Dense(10, activations='softmax'))
```

```
model.compile(optimizer=tf.train.AdamOptimizer(),
loss='sparse_categorical_crossentropy',
metrics=['accuracy'])
```

```
model.fit(train_images, train_labels, epochs=5)
```

```
# test with 10,000 images
test_loss, test_acc = model.evaluate(test_images, test_labels)

print('10,000 image Test accuracy:', test_acc)
```

# Breaking down the code

After you've read the description of the Tensform/Keras program in Chapter 2, this code should look much more familiar. In this section, we break it down into our five-step Keras process.