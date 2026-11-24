

让我们的代码充斥着大量的 if 语句。ViewPort 自带一个名为 fuzzy.spin 的模糊逻辑对象，它实现了一个完整的模糊逻辑引擎，还有一个控制面板，可以图形化地显示传递函数和规则映射。

现在我们已经对模糊逻辑有足够的了解以用于我们的应用，为了构建平衡机器人控制器，我们还需要理解一个概念：级联 PID 环路。基本 PID（比例-积分-微分）控制器试图通过计算并输出校正动作来纠正测量变量与所需设定点之间的误差，该动作调整过程以最小化误差。PID 控制器有三个部分相加以产生输出。比例部分根据误差进行变化。积分部分消除系统中的残余稳态误差，但可能导致超调。最后，微分部分减小超调幅度并提高稳定性，但对输入信号中的噪声敏感。

在级联 PID 控制中，两个 PID 排列，一个 PID 控制另一个的设定点。在我们的情况中，外环控制器将控制机器人的速度，而内环控制器（将外环控制器的输出作为设定点读取）控制驱动车轮的电机速度。这种控制逻辑将让我们的机器人实现两个目标：仅使用一个输出，就能驱动到指定位置并保持直立，以及以特定速度驱动车轮。有关控制逻辑的图示，请参见图 6-10。

The following Spin code implements the hybrid fuzzy logic cascading PID controller that keeps the bot balanced and allows us to steer and drive it like a car. It starts out by calculating the position error (posE) by subtracting the target position from the measured position. By minimizing this error with the top-level PID controller, we’ll keep the bot on the desired position. The posE is then fuzzified into five values stored in the A register of the fuzzy logic engine using the position error map. By defuzzifying this register with the velocity map, we get a target velocity (velT), which is proportional to

![](img/f49ac5502ff0e4268887508723e34748_268_0.png)

图 6-10 DanceBot 控制逻辑图，显示级联 PID 控制器。

位置误差。我们还使用倾斜图对 A 寄存器进行去模糊化。这会产生一个与位置误差成正比的角度，我们将稍后将其用作内环 PID 控制的微分信号。从测量速度和目标速度（velT）计算速度误差（velE）是一个简单的差值。我们使用速度图对该结果进行模糊化，并使用倾斜图对结果进行去模糊化以得到 t2。现在我们来到顶层 PID 控制器，在那里我们使用 t1、t2 和 tilt 来计算内环 PID 控制器的目标倾斜度。对于内环 PID 控制器，我们可以计算比例倾斜误差（tiltE）、积分倾斜误差（tiltI），并使用陀螺仪（turn）信号作为微分倾斜误差。最后，我们可以通过求和内部控制器的 PID 组件来计算驱动电机的输出。

```
posE:=-pos+posT 'posE=positive if on right of target
f.fuzzyf2(posE,f,posE) 'A=fuzzy posE
velE:=f.defuzzify2(f,velT) 'velE=positive if need to move right
tilE:=f.defuzzify2(f,tiltT) 'velE=positive if going slower than target
f.fuzzyf2(velE,f,velE) 'A=fuzzy velE
t2:=f.defuzzify2(f,tiltT)
'-t1:t2 is a pi controller, need d which is acceleration, use tilt
tilT:=t1-t2-tilt/6
f.share(@fuzz)
tilT:=tilt-tiltT 'tiltE=positive if tilted right of target
tilT:=tiltT/200 'tiltT=positive if tilted right for too long
tilI:=(tiltI<maxTI) #=maxTI
f.fuzzyf2(tiltE,f,tiltE) 'A=fuzzy tiltE
t1:=f.defuzzify2(f,motor)
f.fuzzyf2(turn,f,turn) 'A=fuzzy turn=positive if turning right
t2:=f.defuzzify2(f,motor)
motor:=-t1-t2/2 + tiltI/1500
```

## 使用 ViewPort 实现平衡

Parallax 开发了一个出色的工具，用于将用汇编语言或高级 Spin 语言编写的程序加载到 Propeller。这对于开始编写简单程序来说足够好，但我很快意识到，我需要一个更强大的调试工具来开发和配置我的机器人。这促使我开发了一个我现在称为 ViewPort 的应用程序。我首先将八个 cog 中的一个专门用于持续将 Propeller 内存中存储的数据与 PC 应用程序共享。这让我能够监控和更改变量，而其他七个 cog 则全速运行。当我添加一个以 80 MHz 采样所有 32 个 I/O 引脚的模块时，其他爱好者对使用我的应用程序调试其集成代码产生了兴趣，ViewPort 就这样诞生了。从那以后，我为 ViewPort 应用程序添加了其他功能，将其打造成一个完整的调试包。

在书的其他部分，你将看到如何使用 ViewPort 的可视化调试器调试 Spin 程序，如何流式传输视频以调试计算机视觉问题，以及如何使用虚拟仪器测量信号。在本节中，我们将使用

### ViewPort 调试器

![](img/f49ac5502ff0e4268887508723e34748_270_0.png)

- 监控/更改变量
- 分析数据
- OpenCV 视觉引擎
- PhysX 世界模拟
- 集成调试器

### 带有 8 个 Cog 的 Propeller

| 位置 | 编码脉冲长度/相位 |
|---|---|
| QuickSample | 以最高 80 MHz 采样 IO 引脚 |
| Kalman | 50 Hz 更新以消除漂移 |
| 模糊控制 | 测量倾斜、平衡并保持位置 |
| PWM | 正反转比例控制 |
| Conduit | 共享数据 |
| 未使用 | 未使用 |

### DanceBot

![](img/f49ac5502ff0e4268887508723e34748_270_1.png)

- 陀螺仪
- 加速度计
- 编码器
- 摄像头
- 电机

图 6-11 包含 ViewPort、DanceBot 和六个活动 cog 的系统图。

使用 ViewPort 确保在将所有部分组装起来开始平衡之前，机器人的所有部分都能正常工作。首先，请参阅图 6-11，了解所有部件如何组合在一起。该图显示 ViewPort 在 PC 上以图形方式显示系统状态。它通过串行连接与 Propeller 相连，数据可以从机器人发送或接收。Propeller 正在运行我们在本章中讨论的代码，使用八个可用 cog 中的六个。“Motor” cog 将方向和脉冲宽度调制数据持续输出到 H 桥以驱动电机，而“Position” cog 则持续运行 motor-spin 对象中的代码，通过监控正交编码器来跟踪机器人的位置。“Kalman” cog 持续读取加速度计，并使用卡尔曼滤波器将此测量值与陀螺仪读数融合，以产生干净且稳定的倾斜测量值。最后，“Conduit” cog 与 ViewPort 发送和接收数据，而“Spin” cog 执行主要模糊逻辑代码以保持机器人平衡。现在我们了解了系统，让我们进行一些测量。

让我们首先使用 ViewPort 的 LSA 视图查看 Propeller I/O 引脚的状态。由于 Propeller 的 I/O 引脚连接到传感器和执行器，查看它们的状态将告诉我们发送到和从 Propeller 发送的原始信号。请参阅图 6-12，查看 10 条痕迹，它们代表与加速度计、陀螺仪、电机和编码器的通信。加速度计时钟（acCL）痕迹显示了使用 FC 协议通过加速度计数据（acDT）线对加速度计的数据进行时钟同步的脉冲。请注意，多个字节被传输

![](img/f49ac5502ff0e4268887508723e34748_271_0.png)

图 6-12 ViewPort 输入/输出信号测量。

到/从加速度计，以先查询然后读取传感器的两个字节。陀螺仪输出（gyrOT）痕迹显示输出到陀螺仪的脉冲，该脉冲稍后在陀螺仪输入（gyrIn）痕迹中返回。当机器人旋转时，该信号会变长或变短。接下来的四条痕迹（m1p、m1r、m2p、m2r）是用于控制两个电机的方向和脉冲宽度调制线。最后，编码器（encA、encB）显示从正交编码器接收到的脉冲；请记住，它们的频率和相位告诉我们车轮转动的速度和方向。

请参阅图 6-13，观察传感器和卡尔曼滤波器的运行情况。ViewPort 示波器的屏幕截图显示了在我前后倾斜 DanceBot 时三个变量的值。蓝色痕迹显示来自陀螺仪的原始信号——这是一个干净的信号，指示我旋转机器人的速度——当机器人被转动时，信号最高。红色痕迹显示当我对信号进行积分时会发生什么

