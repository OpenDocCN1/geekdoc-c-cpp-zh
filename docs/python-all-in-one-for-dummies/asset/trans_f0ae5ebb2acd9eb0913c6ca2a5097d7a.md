
model.add(tf.keras.layers.Dense(128, activation='relu'))
model.add(tf.keras.layers.Dense(10, activation='softmax'))

## 步骤 3：编译模型

当为每个服装类别分配单个整数时（如本示例所示），使用损失函数 sparse_categorical_crossentropy。ADAM（一种随机优化方法，详见第 4 册第 2 章）是一个很好的默认优化器，因为它非常适合数据量或参数量（或两者）很大的问题。

```
model.compile(optimizer=tf.train.AdamOptimizer(),
 loss='sparse_categorical_crossentropy',
 metrics=['accuracy'])
```

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_420_0.png)

sparse_categorical_crossentropy 损失函数衡量数据集中类别之间的误差。Categorical 指的是数据集中包含超过两个类别（二分类）的事实。Sparse 指的是使用单个整数来引用类别（在我们的示例中为 0–9）。Entropy（混乱度的一种度量）指的是类别之间数据的混合情况。

## 步骤 4：拟合并训练模型

由于运行示例模型所需的计算机时间，我们选择了 5 个 epoch。请随意增加 epoch 的数量。这里我们加载用于网络输入的 NumPy 数组（数据库 train_images）。

```
model.fit(train_images, train_labels, epochs=5)
```

## 步骤 5：评估模型

model.evaluate() 函数用于比较每个 epoch 中训练网络的输出，并为每个 epoch 的结果生成 test_acc 和 test_loss，并将其存储在 history 变量中。

```
# test with 10,000 images
test_loss, test_acc = model.evaluate(test_images, test_labels)
print('10,000 image Test accuracy:', test_acc)
```

## 检查训练和评估结果

我们在 Raspberry Pi 3B+ 上运行了我们的程序。（Raspberry Pi 4B 至少需要大约 90 秒。而我们全新的 Raspberry Pi 5 应该可以将其缩短到大约 30 秒。对于一台 50 美元的电脑来说，这相当不错！）此时，您可以安全地忽略代码不匹配警告和未来弃用公告。

以下是程序的结果：

```
Epoch 1/5
60000/60000 [==============================] - 44s 726us/step - loss:
0.5009 - acc: 0.8244
Epoch 2/5
60000/60000 [==============================] - 42s 708us/step - loss:
0.3751 - acc: 0.8652
Epoch 3/5
60000/60000 [==============================] - 42s 708us/step - loss:
0.3359 - acc: 0.8767
Epoch 4/5
60000/60000 [==============================] - 42s 707us/step - loss:
0.3124 - acc: 0.8839
Epoch 5/5
60000/60000 [==============================] - 42s 708us/step - loss:
0.2906 - acc: 0.8915
10000/10000 [==============================] - 4s 404us/step
10,000 image Test accuracy: 0.873
```

从根本上说，测试结果表明，使用我们的两层神经机器学习网络，我们正确分类了 10,000 张图像测试数据库中的 87%。当我们将 epoch 数量增加到 50 时，准确率仅提高到 88.7%——因此大量额外的计算时间带来的准确率提升很小。

### 测试单个测试图像

在回顾网络的训练和评估结果后，测试 Fashion_MNIST 数据库中的单个图像（如图 3-3 所示）是个好主意。这将使您对结果更有信心。将以下代码添加到程序末尾并重新运行软件：

```
#run test image from Fashion_MNIST data
img = test_images[15]
img = (np.expand_dims(img, 0))
singlePrediction = model_predict(img, steps=1)
print ("Prediction Output")
print (singlePrediction)
print()
NumberElement = singlePrediction.argmax()
Element = np.amax(singlePrediction)
print ("Our Network has concluded that the image number '15' is a "
+ class_names[NumberElement])
print (str(int(Element*100)) + "% Confidence Level")
```

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_422_0.png)

图 3-3：Fashion-MNIST 测试数据库中的图像 15。

以下是五个 epoch 运行的结果：

```
Prediction Output
[[1. 2.035169e-09 9.9 964070e-01 6. 2637120e-08 3.4126092e-04 4.4297972e-06
7.8450663e-10 6.2799432e-07 9.8717527e-12 1.2729948e-08 1.1002166e-09]]
Our Network has concluded that the image number '15' is a Trouser
99% Confidence Level
```

耶！成功了。它正确地将图片识别为裤子。但是请记住，测试数据的总体准确率仅为 87%，因此我们知道这张图片与训练好的神经网络匹配良好。这些百分比数字可能具有误导性，正如您稍后将看到的，当网络无法匹配连衣裙时，但它们仍然很自信。欢迎来到机器学习的奇妙世界。

## 在外部图片上进行测试

测试程序的另一种方法是使用您自己的图片。我们的测试图片（如图 3-4 所示）是用 iPhone 拍摄的。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_423_0.png)

图 3-4：挂在墙上的未分类连衣裙。

在 Mac 上使用“预览”应用，我们将图片分辨率从 3024x3024 像素转换为 28x28 像素，如图 3-5 所示。虽然 28x28 像素无法生成清晰的图片，但图 3-5 中的照片在清晰度上可与 Fashion-MNIST 数据库中图 3-1 的照片相媲美，但尺寸更大。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_423_1.png)

图 3-5：28x28 像素的连衣裙。

以下大部分代码用于整理原始 JPG 图片的数据，以符合 TensorFlow 所需的图片格式。您应该能够使用此代码轻松添加自己的图片进行更多实验：

```python
# read test dress image
imageName = "Dress28x28.JPG"

testImg = image.open(imageName)
testingLoad = []
data = np.asarray(testImg, dtype="float")

data = tf.image.rgb_to_grayscale(data)
data = data/255.0

data = tf.transpose(data, perm=[2,0,1])

singlePrediction = model.predict(data,steps=1)
print ("Prediction Output")
print (singlePrediction)
print()

NumberElement = singlePrediction.argmax()
Element = np.amax(singlePrediction)

print ("Our Network has concluded that the file '"
+imageName+"' is a "+class_names[NumberElement])
print (str(int(Element*100)) + '% Confidence Level')
```

## 结果，第一轮

结果并不让我们满意，您很快就会看到。我们将 Dress28x28.JPG 文件放在与程序相同的目录中，并运行了五个 epoch 的训练。以下是结果：

```
Prediction Output
[[1.2717753e-06 1.337902e-08 1.0487850e-06 3.3525557e-11 8.8031484e-99
7.1847245e-10 1.1177938e-04 8.832977e-12 9.998592e-01 3.2957085e-12]]

Our Network has concluded that the file 'Dress28x28.JPG' is a Bag
99% Confidence Level
```

我们的神经网络机器学习程序在对 60,000 张图片和 6,000 张连衣裙图片进行分类后，以 99% 的置信度得出结论……请等一下……Dress28x28.JPG 照片是一个袋子。我们通常不会对软件结果发笑，但读到这个结果时我们笑了。

因此，我们将训练 epoch 增加到 50 并重新运行了程序。以下是该运行的结果：

```
Prediction Output:

[[3.4407592e-33 0.0000000e+00 2.5598763e-33 0.0000000e+00 0.0000000e+00
 0.0000000e+00 2.9322066e-17 0.0000000e+00 1.0000000e+00 1.5202156e-39]]
Our Network concluded that the file 'Dress28x28.JPG' is a Bag
100% Confidence Level
```

连衣裙仍然是袋子，但现在我们的程序有 100% 的把握认为连衣裙是袋子。嗯。这说明了机器学习的一个问题。确信一张连衣裙的照片是袋子的照片，这仍然是 100% 错误的。

这里的真正问题是什么？神经网络配置可能不足以区分连衣裙和袋子。增加训练 epoch 似乎并没有提高准确率。哪里出了问题？嗯，是多种因素的组合。可能是网络大小，或者测试图像的光照条件（我在机器视觉应用中经常看到这一点）。我们的技术编辑 Rod Stephens 认为可能是图片的背景。问题是，所有 NIST 图像都有深色背景，而这张图片没有。当 Rod 将背景改为黑色后，经过五个 epoch 的训练，他得到的置信度约为 50%（取决于运行，可能是衬衫或连衣裙），经过 50 个 epoch，他得到的连衣裙置信度为 91%。这是一个显著的改进。

这种情况提出了关于机器学习的一个非常好的观点。网络永远只取决于训练数据的质量。您希望背景更灵活吗？您需要更多训练数据。顺便说一句，这并不意味着您一定要拍更多照片。在这种情况下，如果您编辑训练数据以使用较浅的背景，并将新数据纳入训练，您将获得更好的结果。这称为数据增强，非常有帮助。

接下来，我们将程序中的模型层更改为使用四层卷积层模型。我们喜欢使用 Keras 和 TensorFlow 时能够大幅改变神经网络的方式。

卷积神经网络（CNN）通过扫描图像并分块分析图像中的像素来工作，例如，使用一个 5x5 像素窗口，每次移动两像素的步长，直到覆盖整个图像。这就像使用显微镜观察图像一样；您一次只能看到图像的一小部分，但来回移动后，您最终会看到整个图像。在 Raspberry Pi 上使用 CNN 网络将单个 epoch 的时间从 10 秒增加到 1.5 小时，性能下降了 540 倍。CNN 使用大量计算能力。
