

## 将猫和狗带到我们的机器人上

是时候为上一章的机器人添加新体验了。我们将把训练好的猫狗神经网络安装到 PiCar-B 机器人上，并使用机载 LED 显示机载 Pi 摄像头正在看猫还是狗。

如前所述，我们的神经网络将几乎所有东西都分类为猫或狗。因此，我们要做的是在超声波传感器变化时触发神经网络分类，例如当一只狗或猫可能走到机器人前面时。

我们的测试设置（因为 John 的猫不肯配合）如图 4-5 所示。它让机器人盯着屏幕（触发超声波传感器），屏幕上显示着各种猫和狗的 PowerPoint 演示文稿。

![](img/dcee1ad8be3cf272156328b546ca6285_657_0.png)

图 4-5：机器人视觉神经网络测试设置。

### 代码

```
#!/usr/bin/python3

using a neural network with the Robot

import libraries
import numpy as np
import tensorflow as tf
```

```
from tensorflow.python.framework import ops
from PIL import Image

import RobotInterface
import time
import picamera

print("import complete")
RI = RobotInterface.RobotInterface()

# load neural network model
img_width = 150
img_height = 150

class_names = ["Dog", "Cat"]
model = tf.keras.models.load_model("CatsVersusDogs_trained",compile=True)

RI.centerAllServos()
RI.allLEDSoff()

# ignore distances greater than one meter
DISTANCE_TO_IGNORE = 1000.0
# How many times before the robot gives up
DETECT_DISTANCE = 60

def bothFrontLEDson(color):
    RI.allLEDSoff()
    if (color == "RED"):
        RI.set_Front_LED_On(RI.right_R)
        RI.set_Front_LED_On(RI.left_R)
        return
    if (color == "GREEN"):
        RI.set_Front_LED_On(RI.right_G)
        RI.set_Front_LED_On(RI.left_G)
        return
    if (color == "BLUE"):
        RI.set_Front_LED_On(RI.right_B)
        RI.set_Front_LED_On(RI.left_B)
    return
```

```
def check_image_for_cat(text):
    data = np.expand_dims(text, axis=0)
    single_prediction = model.predict(data, verbose=1)
    print("Single Prediction: ", single_prediction)
    NamesElements = np.argmax(single_prediction)
    Element = class_names[NamesElements]
    print("The network concluded that the image is " + class_names[NamesElements])
    return class_names[NamesElements]
```

```
try:
    print("Starting Sensing")
    Quit = False
    trigger_count = 0
    textToSpeech.LEDOn("RED")
    ev3.HeadL1().ledColor(16)
    camera = picamera.PiCamera()
    camera.resolution = (1024, 1024)
    camera.start_preview(fullscreen=False, window=(100, 100, 1000, 1000))
    time.sleep(2)
    while (Quit == False):
        current_distance = dist.check_distance_sensor()
        print("Current_distance = ", current_distance)
        if (current_distance <= DETECT_DISTANCE):
            trigger_count = trigger_count + 1
            print("Classifying Image")
            camera.capture("F:/iot/img.jpg")
            imagefile = "F:/iot/img.jpg"
            catdog = Image.open(imagefile)
            new_image = catdog.resize((100, 100))
            new_image.save("F:/iot/LEGO5708_img")
```

```
if (checkImageForCat(new_image) == "Cat"):
    bothFrontLEDson("GREEN")
else:
    bothFrontLEDson("BLUE")

time.sleep(2.0)
bothFrontLEDson("RED")
time.sleep(7.0)

except KeyboardInterrupt:
    print("program interrupted")

print("program finished")
```

### 工作原理

前面的大部分代码都非常简单直接，与本章前面介绍的机器人大脑软件类似。然而，有一部分确实值得讨论，那就是我们的分类器函数：

```
def checkImageForCat(testImg):
    # check dog single image
    data = np.asarray( testImg, dtype="float" )

    data = np.expand_dims(data, axis=0)
    singlePrediction = model.predict(data, steps=1)

    print( "Single Prediction : ", singlePrediction)
    NumberElement = singlePrediction.argmax()
    Element = np.amax(singlePrediction)

    print( "Our Network has concluded that the file " + testImg + " is a " + class_names[NumberElement])

    return class_names[NumberElement]
```

该函数接收传入的测试视觉（来自 Pi 摄像头，然后调整为 150 x 150 像素图像——这是我们的神经网络所需的格式）。

### 结果

将程序保存为名为 robotVision.py 的文件并运行程序 — sudo python3 robotVision.py — 以让您的机器开始寻找猫。您真的应该在树莓派 GUI 上运行此程序，以便您可以在屏幕上看到小型摄像头预览。

以下是我们图 4-5 测试设置的一些结果：

```
current_distance = 20.05481719970783
classifying image
single Prediction = [ [ 0. 1. ]]
Our Network has concluded that the file 'FrontView.jpg' is a Cat
100.00% Confidence Level
current_distance = 20.8036604736328125
classifying image
single Prediction = [ [ 1. 0. ]]
Our Network has concluded that the file 'FrontView.jpg' is a Dog
100.00% Confidence Level
current_distance = 19.977887996657227
```

总体而言，结果相当不错。我们发现由于光线原因，识别结果存在差异，这并不意外。然而，网络始终将一张实际上是猫的图片识别为狗。（参见图 4-6。）

我们怀疑是因为耳朵下垂，但要弄清楚这种神经网络机器学习模型哪里出错，真正困难的一点在于无法真正知道机器是如何做出决策的。查看网络时，你可以查看 130 万个参数和权重，但无法判断它哪里出错了。过一段时间，你会对机器学习中什么有效、什么无效有所了解，但就弄清楚这个网络到底错在哪里而言，你就没辙了。

![](img/dcee1ad8be3cf272156328b546ca6285_661_0.png)

我们未来对这种神经网络的一个变体有一个不怀好意的计划。我们将在一个新项目——基于树莓派的 MouseAir 上使用它，当摄像头发现猫时发射玩具老鼠，但发现狗时不发射。您可以在图 4-7 的右上角看到 Pi 摄像头。这肯定会很有趣。

![](img/dcee1ad8be3cf272156328b546ca6285_662_0.png)

图 4-7：MouseAir，一款 AI 发射老鼠的猫玩具。

## 使用 AI 技术和机器人可以做的其他事情

作为 PiCar-B 上高级 Python 大脑的一部分，您可以使用神经网络和其他 AI 技术做很多事情。以下是一些示例：

### 猫/非猫

重新训练我们的猫/狗网络以仅关注猫；它将其他所有东西都归类为“非猫”。您可以用当前网络大致做到这一点，因为这个训练集倾向于将任何不像猫的东西都分类为狗。不过，它并不总是这样做。还记得图 4-4 中的那张连衣裙照片吗（被我们的网络分类为猫）？

### 圣诞老人/非圣诞老人

从我们的树莓派获取流视频，不时抓取一帧，并使用神经网络（在圣诞老人图像上训练）来检查圣诞老人是否来过圣诞节。不可能！不，等等。这里有一系列非常酷的文章已经做到了：[https://www.pyimagesearch.com/2017/12/18/keras-deep-learning-raspberry-pi/](https://www.pyimagesearch.com/2017/12/18/keras-deep-learning-raspberry-pi/)。

### 跟随球

您可以使用名为 OpenCV（开源计算机视觉）的库对树莓派进行编程，以在摄像头流中检测球并为您提供图像坐标。然后您可以朝它驱动。您还可以转动头部并改变倾斜度来寻找它。此项目的一个版本是 PiCar-B 附带的 Adept 软件的一部分。您可以在 server 目录下的 server.py 中查看源代码。

### 使用 Alexa 控制您的机器人

您可以使用 Amazon Alexa 程序的功能来命令您的机器人做事情。如果您想了解如何将树莓派连接到 Alexa 来做这类项目，请查看 John Shovic 编写的电子书《Voice Time：将您的树莓派连接到 Amazon Alexa》。

### AI 与机器人技术的未来

在我们看来，人工智能是机器人技术的未来。随着硬件变得越来越便宜，软件技术变得更容易获得，机器人的用途将越来越多，不仅限于制造业，还将延伸到家庭和道路上。

我们预计在未来几年会在许多新消费品中看到新的人工智能。我们唯一的问题是：“我的烤面包机什么时候才能有 AI？”一旦推出，我们就会买一个。

