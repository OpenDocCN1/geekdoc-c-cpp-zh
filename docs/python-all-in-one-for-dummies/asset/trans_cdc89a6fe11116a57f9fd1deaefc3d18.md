

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_387_0.png)

如你可能记得，我们在本章前面讨论过神经元偏置。如果你在图 2-3 的曲线上应用 1.0 值的偏置，曲线将向右移动，使 (0,0.5) 点移动到 (1,0.5)。偏置会在激活函数上将激活函数向左或向右移动。

## 损失函数

损失函数是需要解释的最后一块拼图。_损失函数_将我们神经网络的结果与期望结果进行比较。换句话说，损失函数告诉我们当前结果有多好。使用损失函数是避免神经网络_过拟合_的好方法，在这种情况下，网络最终只能在训练数据上运行。

除了使用损失函数来减少过拟合之外，我们还将损失函数的结果传输到我们的反向传播通道，以改进我们的神经网络。

在我们的示例网络中，我们将使用一个函数来查找损失函数的导数，该导数显示了我们结果的质量（曲线的斜率是第一个导数，微积分爱好者们），以确定如何处理我们的神经元权重。从损失函数计算中改变偏置和权重是网络学习活动的主要部分。

你已经了解了我们神经网络的所有部分，是时候构建一个示例了。

## 在 Python 中构建简单的神经网络

在构建神经网络之前，你需要决定你希望它学习什么。对于我们的示例，我们选择一个简单的目标：实现一个三输入 XNOR 门（异或非门），输入为 X1、X2 和 X3，结果为 Y1。XNOR 门是一种执行逻辑相等的数字逻辑门，这意味着 XNOR 门的输出仅在所有输入都为真（1）或所有输入都为假（0）时才为真（1）。表 2-1 以表格形式显示了我们想要实现的 XNOR 函数，显示了图 2-6 中介绍的神经网络的输入和期望输出。请注意，异或（XOR）函数仅在所有输入均为 0 或 1 时才返回 1。

### 表 2-1 神经网络的真值表（三输入 XNOR 门）

| X1 | X2 | X3 | Y1 |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

### 神经网络 Python 代码

要构建我们的神经网络，我们使用名为 NumPy 的 Python 库，它提供了一组出色的函数，帮助我们组织神经网络并简化计算。

虽然 NumPy 旨在简化线性代数中矩阵数学（矩阵也称为张量）的代码编写，但它还包括许多对各种类型的人工智能有用的高级数学函数。NumPy 现在是用于矩阵操作（即人工智能！）的首选库，也是 SciPy 和 Matplotlib 的一部分，这两个是常用的数据分析和可视化科学包。

## XNOR 函数的用途

XNOR 门用于许多应用，无论是软件还是硬件。你可以将 XNOR 门用作一位加法器的一部分，该加法器将一位加到另一位上（并提供进位输出，允许你将它们串联起来构建大型加法器），或者将这些位串联起来构建伪随机数生成器。

我们听说过的最酷的 XNOR 门应用涉及编码算法和 Reed-Solomon 纠错算法。Reed-Solomon 算法通过使用 XNOR 门和一些额外数据（冗余数据）来混淆你的数据，从而产生更强健的数据以进行长距离传输（例如从冥王星，我们以前的第九行星）。长距离传输可能会发生各种导致数据噪声的事件，从而损坏比特和字节。

当你接收到数据时，你会再次使用 XNOR 门来重建原始数据，纠正任何错误（在一定范围内），以便你拥有良好的数据。你可以用更少的功率传输数据更远的距离，因为 Reed-Solomon 代码使传输更容错。

我们为什么了解这些？John 在 1980 年代于爱达荷大学为 NASA 与一个团队合作开发 Reed-Solomon 代码芯片。我们的芯片及其衍生产品最终用于诸如哈勃空间望远镜和 John 的个人最爱——新地平线号空间探测器等项目，该探测器访问了奥尔特云中的冥王星和 Ultima Thule。这些空间探测器的令人难以置信的图片都要经过所有这些小小的 XNOR 门。

以下是使用 NumPy 的两层神经网络的 Python 代码（请参阅图 2-2）。使用 nano（或你喜欢的文本编辑器），创建一个名为“2LayerNeuralNetwork.py”的文件并输入以下代码：

```
# 2 Layer Neural Network in NumPy
import numpy as np

# X = input of our 3 input XOR gate
# set up the inputs of the neural network (right from the table)
X = np.array(([0,0,0], [0,0,1], [0,1,0], \
              [0,1,1], [1,0,0], [1,0,1], [1,1,0], [1,1,1]), dtype=float)

# y = our output of our neural network
y = np.array(([1], [0], [0], [0], [0], \
             [0], [0], [1]), dtype=float)

# what value we want to predict
xPredicted = np.array(([0,0,1]), dtype=float)

X = X / np.amax(X, axis=0) # maximum of X input array
# maximum of xPredicted (our input data for the prediction)
xPredicted = xPredicted / np.amax(xPredicted, axis=0)

# set up our Loss file for graphing
lossFile = open("SumSquaredLossList.csv", "w")

class Neural_Network (object):
    def __init__(self):
        # parameters
        self.inputLayerSize = 3 # X1,X2,X3
        self.outputLayerSize = 1 # Y1
        self.hiddenLayerSize = 4 # Size of the hidden layer

        # build weights of each layer
        # set to random values
        # look at the interconnection diagram to make sense of this
        # 3x4 matrix for input to hidden
        self.W1 = np.random.randn(self.inputLayerSize, self.hiddenLayerSize)
        # 4x1 matrix for hidden layer to output
        self.W2 = np.random.randn(self.hiddenLayerSize, self.outputLayerSize)

    def feedForward(self, X):
        # feedForward propagation through our network
        # dot product of X (input) and first set of 3x4 weights
        self.z = np.dot(X, self.W1)
        # the activationSigmoid activation function - neural magic
        self.z2 = self.activationSigmoid(self.z)

        # dot product of hidden layer (z2) and second set of 4x1 weights
        self.z3 = np.dot(self.z2, self.W2)
        # final activation function - more neural magic
        o = self.activationSigmoid(self.z3)
        return o

    def backwardPropagate(self, X, y, o):
        # back propagate through the network
        # calculate the error in output
        self.o_error = y - o

        # apply derivative of activationSigmoid to error
        self.o_delta = self.o_error*self.activationSigmoidPrime(o)

        # a2 error: how much our hidden layer weights contributed to output
        self.a2_error = self.o_delta.dot(self.W2.T)

        # applying derivative of activationSigmoid to a2 error
        self.a2_delta = self.a2_error * self.activationSigmoidPrime(self.a2)

        # adjusting first set (inputLayer --> hiddenLayer) weights
        self.W1 += X.T.dot(self.a2_delta)

        # adjusting second set (hiddenLayer --> outputLayer) weights
        self.W2 += self.a2.T.dot(self.o_delta)

    def trainNetwork(self, X, y):
        # feed forward the loop
        o = self.feedForward(X)

        # and then back propagate the values (feedback)
        self.backwardPropagate(X, y, o)

    def activationSigmoid(self, s):
        # activation function
        # simple activationSigmoid curve as in the AIO Python book
        return 1 / (1 + np.exp(-s))

    def activationSigmoidPrime(self, s):
        # First derivative of activationSigmoid
        # calculus time!
        return s * (1 - s)

    def saveSumsquaredLoss(self, i, error):
        lossFile.write(str(i) + "," + str(error.tolist()) + "\n")

    def saveWeights(self):
        # save this in order to reproduce our cool network
        np.savetxt("weightsLayer1.txt", self.W1, fmt="%s")
        np.savetxt("weightsLayer2.txt", self.W2, fmt="%s")

    def predictOutput(self):
        print ("Predicted XOR output data based on trained weights: ")
        print ("Expected (X1-X3): " + str(xPredicted))
        print ("Output (Y1) : " + str(self.feedForward(xPredicted)))

myNeuralNetwork = Neural_Network()
trainingEpochs = 1000
trainingEpochs = 1000000
for i in range(trainingEpochs): # train myNeuralNetwork 1,000 times
    print ("Epoch " + str(i) + " : ")
    print ("Network Input : " + str(X))
```

