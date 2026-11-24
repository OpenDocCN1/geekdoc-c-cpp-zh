```
binary_accuracy: 1.0000 - val_loss: 0.0153 - val_binary_accuracy: 1.0000
Layer (type)                 Output Shape         Param #
=================================================================
dense (Dense)                (None, 4)            16
=================================================================
dense_1 (Dense)              (None, 4)            20
=================================================================
dense_2 (Dense)              (None, 1)            5
=================================================================
Total params: 41
Trainable params: 41
Non-trainable params: 0
_________________________________________________________________
0.998375
[[1.]
 [0.]
 [0.]
 [0.]
 [0.]
 [0.]
 [0.]
 [0.]
 [0.]
 [0.1]]
```

You can see that you have three layers in the neural network. The capability to change the neural network quickly and efficiently is one reason the TensorFlow/Keras software is so powerful. It's easy to tinker with parameters and make changes.

The three-layer run converges to a binary accuracy of 1.00 at about epoch 1170, much faster than epoch 1520 in the two-layer run. In addition, the loss function is slightly more sloped than the two-layer example (refer to Figure 2-6).

Just for fun, we ran this program again and changed the number of neurons to 100 per each hidden layer. As expected, the program converged to a binary accuracy of 1.00 much faster than in the previous run (epoch 65 versus epoch 416). Run your own experiments to get a feel for the way the results vary with different parameters, layers, and neuron counts.

Believe it or not, you now understand a great deal about how neural networks and machine learning works. Go forth and train those neurons!