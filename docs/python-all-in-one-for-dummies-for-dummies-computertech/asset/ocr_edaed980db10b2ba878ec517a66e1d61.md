Here are the results:

```
import complete
WARNING:tensorflow:No training configuration found in save file: the model was not compiled. Compile it manually

Layer (type)                 Output Shape              Param #
=================================================================
conv2d (Conv2D)              (None, 150, 150, 32)      896
_____
max_pooling2d (MaxPooling2D) (None, 75, 75, 32)        0
_____
conv2d_1 (Conv2D)            (None, 75, 75, 32)        9248
_____
max_pooling2d_1 (MaxPooling2 (None, 37, 37, 32)        0
_____
conv2d_2 (Conv2D)            (None, 37, 37, 64)        18496
_____
max_pooling2d_2 (MaxPooling2 (None, 18, 18, 64)        0
_____
dropout (Dropout)            (None, 18, 18, 64)        0
_____
flatten (Flatten)            (None, 20736)             0
_____
dense (Dense)                (None, 64)                1327168
_____
dropout_1 (Dropout)          (None, 64)                0
_____
dense_1 (Dense)              (None, 2)                 130
=================================================================
Total params: 1,355,938
Trainable params: 1,355,938
Non-trainable params: 0
_________________________________________________________________
None
1
1.0
[[ 0.  1.]]
Our Network has concluded that the file 'Cat150x150.jpeg' is a Cat
100% Confidence Level
0
1.0
[[ 1.  0.]]
Our Network has concluded that the file 'Dog150x150.JPG' is a Dog
100% Confidence Level
```

Well, this network worked very well. It identified both the cat and dog as their respective species. See the 100 percent confidence intervals? It is actually like