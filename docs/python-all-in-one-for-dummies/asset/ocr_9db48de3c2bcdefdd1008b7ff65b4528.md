It takes about one hour on a Raspberry Pi 4B (versus more than five hours on a Raspberry Pi 3B+) to generate 20 epochs of training and save the results into the CatsVersusDogs.training directory. A snapshot of the last epoch follows:

```
Epoch 26/20
128/128 [==============================] - 894s 7s/step - loss: 0.0996 -
acc: 0.9690 - val_loss: 1.1069 - val_acc: 0.7356
training finished!!
```

You can safely ignore these warnings from TensorFlow, such as:

```
UserWarning: 'Model.fit_generator' is deprecated and will be removed in a
future version. Please use 'Model.fit', which supports generators.
history = model.fit_generator(generator=train_generator,
WARNING:tensorflow:Found untraced functions such as _jit_compiled_convolution_op,
_jit_compiled_convolution_op, _jit_compiled_convolution_op while saving
(showing 3 of 3). These functions will not be directly callable after
loading.
```

These warnings will be fixed in an upcoming version.

In our example, after the one-hour-long training, we achieved an accuracy of
96 percent! Pretty good. Figure 4-1 shows how the accuracy improved during
training. Remember that test directory of images not used for training? You use
those unused but known images for testing how well you're doing.

![](bbox=[0.27, 0.59, 0.73, 0.86])

FIGURE 4-1: Cats and dogs
recognition accuracy
per epoch.