```
```python
# The filter (kernel), used to find vertical lines.
K = np.array([[0, -1, 2 , -1, 0],
             [0 , -1, 2 , -1 , 0],
             [0 , -1, 2 , -1 , 0],
             [0 , -1, 2 , -1 , 0],
             [0 , -1, 2 , -1 , 0]])
C = np.zeros([5,5])
for i in range(5):
    for j in range(5):
        C[j,i] = np.sum(A[j : 5+j , i : 5+i] * K)
print(C)
```
```

The next section shows how Keras and TensorFlow can be used to build a CNN to recognize handwritten digits.

# ## 20.2 CNN ON THE MNIST DATASET

The MNIST (Modified National Institute of Standards and Technology) dataset consists of 60,000 training images and 10,000 testing images of the 10 digits 0 to 9. The images are all 28 x 28 pixels in size. More information can be found on the MNIST database homepage:

[http://yann.lecun.com/exdb/mnist/](http://yann.lecun.com/exdb/mnist/)

The data can be downloaded through the Keras datasets.

The softmax activation function normalizes input vectors into a probability distribution proportional to the exponentials of those vector values and is often used as the last activation function for CNNs. The softmax activation function is defined by:

\[ S(x_i) = \frac{e^{x_i}}{\sum_{j=1}^n e^{x_j}}, \quad (20.1) \]

where \(x_i\) are the values in an \(n\)-dimensional vector.

# ### Example 20.2.1. Use Keras and TensorFlow to build a CNN which classifies hand-written digits from the MNIST data set.

**Solution.** Program20b.ipynb lists the TensorFlow program. The output from the program lists the layers, their output shapes and the number of parameters involved in each layer. The total number of parameters is 253,130, and the accuracy is over 98 percent.

```
```python
# Program_20b.ipynb: CNN network for the MNIST data set.
import tensorflow as tf
import matplotlib.pyplot as plt
```
```