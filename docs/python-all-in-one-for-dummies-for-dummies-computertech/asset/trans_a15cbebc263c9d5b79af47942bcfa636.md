

```python
model = tf.keras.Sequential()
model.add(Dense(4, input_dim=3, activation='relu',
use_bias=True))
model.add(Dense(4, activation='relu', use_bias=True))
model.add(Dense(1, activation='sigmoid', use_bias=True))
```

第 3 步，编译你的模型。我们使用的损失函数与纯 Python 实现中使用的相同，即均方误差（mean_squared_error）。对我们来说新的是优化器，ADAM（一种随机优化方法）是一个良好的默认优化器。它提供了一种有效下降应用于各层权重的梯度的方法。

```python
model.compile(loss="mean_squared_error",
optimizer="adam",
metrics=["binary_accuracy"])
```

这里我们打印出模型的所有初始权重。请注意，它们是使用默认随机方法分配的，你可以设置种子（以便每次运行都使用相同的初始权重），也可以更改它们的添加方式。

```python
print(model.get_weights())
```

第 4 步，拟合并训练你的模型。我们选择了 epoch 的数量，以便大多数时候能收敛到 1.0 的二元准确率。这里我们加载用于网络输入的 NumPy 数组（X）和网络的预期输出（y）。validation_data 参数用于在每个 epoch 中比较训练后网络的输出，并为你在每个 epoch 中生成 val_acc 和 val_loss 以供参考，这些信息存储在 history 变量中。

```python
history = model.fit(X, y, epochs=2000,
validation_data = (X, y))
```

这里我们打印模型的摘要，以便你可以确保它是按预期构建的。

```python
model.summary()
```

接下来，我们打印出 history 变量中我们想要绘制的值。

```python
# printing out to file
loss_history = history.history["loss"]
numpy_loss_history = np.array(loss_history)
np.savetxt("loss_history.txt", numpy_loss_history,
           delimiter="\n")

binary_accuracy_history = history.history["binary_accuracy"]
numpy_binary_accuracy = np.array(binary_accuracy_history)
np.savetxt("binary_accuracy.txt", numpy_binary_accuracy, delimiter="\n")
```

第 5 步，评估模型。这里我们运行模型来预测 X 中所有输入的输出，使用 round 函数将其变为 0 或 1。请注意，这取代了我们在纯 Python 模型中使用的标准，即 >0.1 = "0" 和 >0.9 = "1"。我们还计算了所有 epoch 中所有 binary_accuracy 值的平均值，但这个数字并不十分有用——除了它越接近 1.0，模型成功得越快。

```python
print(np.mean(history.history["binary_accuracy"]))

result = model.predict(X).round()
print(result)
```

现在让我们来看一些结果。

## 评估模型

警告 运行 TensorFlow 程序时，你可能会看到类似以下内容：

```
/usr/lib/python3.5/importlib/_bootstrap.py:222: RuntimeWarning: compiletime version 3.4 of module 'tensorflow.python.framework.fast_tensor_util' does not match runtime version 3.5
return f(*args, **kwds)

/usr/lib/python3.5/importlib/_bootstrap.py:222: RuntimeWarning: builtins.type size changed, may indicate binary incompatibility. Expected 432, got 412
return f(*args, **kwds)
```

这是因为 TensorFlow 针对你的机器构建的方式存在问题。这些警告可以安全忽略。TensorFlow.org 的好心人说这个问题将在下个版本中修复。

我们在终端窗口中输入 python3 TensorFlowKeras.py 来运行两层模型。在观看 epoch 推进后（你可以通过在 model.fit 命令中设置 Verbose 参数来更改此输出量），我们得到了以下结果：

```
...
Epoch 1999/2000
8/8 [==============================] - 0s 2ms/step - loss: 0.0367 - binary_accuracy: 1.0000 - val_loss: 0.0367 - val_binary_accuracy: 1.0000
Epoch 2000/2000
8/8 [==============================] - 0s 2ms/step - loss: 0.0367 - binary_accuracy: 1.0000 - val_loss: 0.0367 - val_binary_accuracy: 1.0000
```

| 层 (类型) | 输出形状 | 参数数量 |
|---|---|---|
| dense (Dense) | (None, 4) | 16 |
| dense_1 (Dense) | (None, 1) | 5 |

总参数: 21  
可训练参数: 21  
不可训练参数: 0  

```
0.8436875
[[1.]
 [0.]
 [0.]
 [0.]
 [0.]
 [0.]
 [0.]
 [1.]]
```

我们看到，到第 2,000 个 epoch 时，我们如愿达到了 1.0 的二元准确率，并且末尾 model.predict 函数调用的结果与我们的真值表相符。图 2-6 显示了训练过程中损失函数和二元准确率值随 epoch 数变化的结果。图 2-2 显示了我们在图形上实现的内容。

有几点需要注意。当损失函数成功时，它是一条更平滑的线性曲线。这与激活函数的选择（relu）和优化器函数（ADAM）有关。另一个需要记住的是，由于权重中的随机数初始值，每次运行你都会得到（有些）不同的曲线。为你的随机数生成器设置种子，以便每次运行都得到相同的结果。这使得优化性能更加容易。

在本章中，我们使用第一个神经网络时，大肆宣传了反向传播及其作为神经网络基本组成部分的作用。然而，现在我们已经转向 Keras/TensorFlow，却对此只字未提。原因在于，Keras/TensorFlow 中的反向传播是自动处理的。它为你完成了。如果你想修改其工作方式，最简单的方法是修改模型中的优化参数，即 compile 命令（我们使用了 ADAM）。在 Keras 中大幅修改反向传播算法需要相当多的工作，但这是可以做到的。

当你为网络运行训练时，你正在使用反向传播算法，并根据编译模型时指定的所选优化算法和损失函数对其进行优化。

![](img/dcee1ad8be3cf272156328b546ca6285_407_0.png)

图 2-6：两层训练的结果。

请注意当二元准确率达到 1.00 时（大约在第 1556 个 epoch）。在这种情况下，这时你的网络已经完全训练好了。

## 将 TensorFlow/Keras 中的神经网络更改为三层

现在让我们向神经网络添加另一层，如图 2-7 所示。在你喜欢的编辑器中打开 TensorFlowKeras.py 文件，并更改以下内容：

```python
model.add(Dense(4, input_dim=8, activation='relu'))
model.add(Dense(4, activation='relu'))
model.add(Dense(4, activation='sigmoid', input_dim=True))
```

删除中间层前面的注释字符，你现在就拥有了一个每层有四个神经元的三层神经网络。就这么简单。现在它应该是这样的：

```python
model.add(Dense(4, input_dim=8, activation='relu'))
model.add(Dense(4))
model.add(Dense(4, activation='relu', input_dim=True))
model.add(Dense(4, activation='sigmoid', input_dim=True))
```

运行程序，你现在将得到三层神经网络的结果，结果大致如下：

```
0.92 ... val_loss: 0.4950 ... val_binary_accuracy: 0.8000
Epoch ...
...
```

| 层 (类型) | 输出形状 | 参数数量 |
|---|---|---|
| dense_1 (Dense) | (None, 4) | 36 |
| dense_2 (Dense) | (None, 4) | 20 |
| dense_3 (Dense) | (None, 1) | 5 |

总参数: 61  
可训练参数: 41  
不可训练参数: 0  

```
0.92775
[[0. ]
 [0. ]
 [0. ]
 [0. ]
 [0. ]
 [0. ]
 [0. ]
 [0. ]
 [1. ]]
```

