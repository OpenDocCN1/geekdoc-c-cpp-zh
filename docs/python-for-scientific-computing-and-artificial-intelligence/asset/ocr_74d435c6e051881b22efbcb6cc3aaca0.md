```
# Program_20c.ipynb: TensorBoard to Evaluate a Networks Performance.
try:
    %tensorflow_version 2.x
except Exception:
    pass
# Load the TensorBoard notebook extension
%load_ext tensorboard
import tensorflow as tf
import datetime
# Clear any logs from previous runs
!rm -rf ./logs/
# Load the MNIST data set.
mnist = tf.keras.datasets.mnist
(x_train, y_train),(x_test, y_test) = mnist.load_data()
# Normalize the data
x_train, x_test = x_train / 255.0, x_test / 255.0
# Create the ANN and use a dropout layer.
def create_model():
    return tf.keras.models.Sequential([
      tf.keras.layers.Flatten(input_shape=(28, 28)),
      tf.keras.layers.Dense(512, activation='relu'),
      tf.keras.layers.Dropout(0.2),
      tf.keras.layers.Dense(10, activation='softmax')])
model = create_model()
model.compile(optimizer='adam',
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])
log_dir="logs/fit/" + datetime.datetime.now().strftime("%Y%m%d-%H%M%S")
tensorboard_callback = tf.keras.callbacks.TensorBoard(log_dir=log_dir, \
    histogram_freq=1)
model.fit(x=x_train, y=y_train, epochs=16, validation_data = \
    (x_test, y_test), callbacks=[tensorboard_callback])
%tensorboard --logdir=logs
```

The graph output in Figure 20.5 gives a clue to what will appear in future editions of TensorFlow. Those readers familiar with MATLAB® may have heard of the Deep Learning Toolbox™. There is a Deep Network Designer app, where users simply click and drag ANN layers to interactively build their own ANN. A simple push of a button then generates the code to run to the ANN. A similar feature will undoubtedly appear in future releases of TensorFlow, and eventually ANNs will be used to optimize ANNs [1].