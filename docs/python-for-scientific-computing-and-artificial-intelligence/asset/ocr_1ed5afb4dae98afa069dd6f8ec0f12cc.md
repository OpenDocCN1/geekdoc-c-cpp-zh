| Layer (type) | Output Shape | Param # |
| :--- | :--- | :--- |
| input_1 (InputLayer) | [(None, 28, 28, 1)] | 0 |
| conv2d (Conv2D) | (None, 12, 12, 64) | 1664 |
| conv2d_1 (Conv2D) | (None, 4, 4, 64) | 102464 |
| flatten (Flatten) | (None, 1024) | 0 |
| dense (Dense) | (None, 128) | 131200 |
| dense_1 (Dense) | (None, 128) | 16512 |
| dense_2 (Dense) | (None, 10) | 1290 |
| Total params: 253,130 | | |
| Trainable params: 253,130 | | |
| Non-trainable params: 0 | | |

```
Epoch 1/3: 24s, 12ms/step - loss: 0.1693 - accuracy: 0.9477

Epoch 2/3: 24s, 12ms/step - loss: 0.0584 - accuracy: 0.9822

Epoch 3/3: 24s, 12ms/step - loss: 0.0393 - accuracy: 0.9872
```

Figure 20.3 Typical output from Program_20b.ipynb.

# 20.3 TENSORBOARD

TensorBoard is a tool providing visualizations and measurements of your TensorFlow program. It includes scalars, graphs, distributions, histograms, and time series in its outputs. The scalars dashboard tracks scalar values including loss and accuracy metrics, training speed, and learning rate with each epoch. The graphs closely match the Keras model definition in pictorial form. The distributions and histograms give pictorial representations of the weights and the biases and shows their distribution over time. The example below shows how TensorBoard can be used to check the performance of a Keras-TensorFlow program used to classify handwritten digits without using CNNs. Instead, the reader is introduced to Keras dropout layer, where nodes that do not contribute much to the network are removed. In the program below, the dropout rate is set at 0.2, and helps to prevent overfitting.

Example 20.3.1. Run a TensorFlow program of your choice and evaluate its performance using TensorBoard.

Solution.