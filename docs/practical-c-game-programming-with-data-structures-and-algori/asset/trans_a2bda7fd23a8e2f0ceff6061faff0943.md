

```cpp
float _Isloaded; //The cannon is loaded or not
SceneActor* _Fireball; //The Fireball actor
float _FireballDuration = 1.5f; //The fireball's lifetime
float FireballSpeed = 15.0f; //The fireball's speed
public:
int Trained = 0; //Indicates whether the ANN is trained
public:
TurretController(Scene* Scene, SceneActor* Cannon);
~TurretController();
void InitANN(int Method); //1-shadow learning, 2-deep learning
void Train(int Method, int SampleCount = 100000, int epochs = 1);
void Update(float DeltaTime);
};
```

上面的代码片段定义了 TurretController 类，包括其变量和成员函数，如构造函数、析构函数以及 InitANN 和 Train 方法。

现在，让我们来查看 InitANN 函数，以了解它如何为影子学习和 DL 方法初始化网络模型：

```cpp
void TurretController::InitANN(int Method) {
srand(time(NULL));
if (Method == 1) {
vector<size_t> layerSizes;
layerSizes.push_back(2); //Input Layers: 2 inputs
layerSizes.push_back(1); //Hidden layer: 1 neuron
layerSizes.push_back(1); //Output Layer: 1 neuron
_ANN = new NeuralNetwork(layerSizes, 0.3f, false);
}
else if (Method == 2) {
vector<size_t> layerSizes;
layerSizes.push_back(2); //Input Layers: 2 inputs
layerSizes.push_back(3); //Hidden layer 1: 3 neurons
layerSizes.push_back(3); //Hidden layer 2: 3 neurons
layerSizes.push_back(2); //Output Layers: 2 outputs
_ANN = new NeuralNetwork(layerSizes, 0.1f, true);
}
}
```

InitANN 函数根据所选方法初始化网络模型：

- Method == 1：这将创建一个具有 2 个输入、1 个输出以及仅包含 1 个神经元的单个隐藏层的影子学习模型。
- Method == 2：这将生成一个具有 2 个输入、2 个输出以及两个隐藏层（每个隐藏层包含 3 个神经元）的深度学习模型。

此外，NeuralNetwork 类的构造函数接受以下三个参数：

- LayersSizes：指定每一层的大小和每层中的神经元数量，用于定义网络架构。
- LearningRate：控制模型适应问题的速度。我们将在下一节进一步讨论。
- MinusActivation：指的是应用于网络的激活函数。它决定输入和输出范围应该是 [0,1]（如果设置为 false）还是 [-1,1]（如果设置为 true）。

虽然 Sigmoid 激活函数非常适合 0 到 1 范围的输出，但某些场景需要 [-1 到 1] 范围的输出。在这种情况下，会使用 TanH 及其导数 TanHDerivative 等激活函数：

```cpp
static float TanH(float x) {
    return tanh(x);
}

static float TanHDerivative(float x) {
    return 1.0f - x * x;
}
```

图 10.7 显示了 TanH 激活函数的曲线。如图所示，当输入值（x）小于 -0.25 时，输出接近 -1。相反，当 x 超过 0.25 时，输出接近 +1。该函数将线性输入信号转换为介于 -1 和 +1 之间的非线性输出。它显示了 TanH 激活函数的曲线。

![](img/175d555d71dc6eb73bedfa229b3f8dfe_364_0.png)

图 10.7 - TanH 激活函数图

在完成所有 TurretController 成员函数的实现后，我们准备开始训练 AI 模型。但是，在开始训练过程之前，有必要讨论如何使用适当的学习率来控制训练和评估结果。我们将在下一节探讨此话题。

## 了解学习率、时代和训练成本

DL 神经网络使用梯度下降法进行训练，这是一种迭代学习算法，使用训练数据集更新模型。

学习率是神经网络训练中的关键超参数，通常在 0.0 到 1.0 之间。它决定模型适应问题的速度。选择合适的学习率是训练 DL 模型中最关键的挑战之一，因为它对模型性能有重大影响。

在选择学习率时，还需要进一步了解和理解两个相关概念——批次和时代：

- 批次大小：这是一个超参数，表示在更新权重之前处理的训练样本数量。
- 时代数量：这是一个超参数，表示学习过程将遍历整个训练数据集的总次数。

较小的学习率会导致每个步骤中权重的更新量较小，需要更多的时代进行训练。相比之下，较大的学习率会导致权重快速更新，这可能导致模型过快收敛甚至错过最优解，尽管它通常需要较少的训练时代。

现在你了解了调整学习率、批次大小和时代以训练模型的概念，下一步是学习如何有效地评估和评价训练过程。因此，了解如何以最优成本实现目标至关重要。这引入了训练成本和梯度下降的概念。

## 了解训练成本和梯度下降

在神经网络模型训练的反向传播过程中，学习涉及一种称为梯度下降的技术。该方法通过最小化成本来优化权重和偏差，成本衡量实际输出和预测输出之间的差异。

以下公式常用于计算权重更新的一次训练迭代的成本，引导模型实现最小化成本的目标：

```
C = \sum_{i=1}^{n} \frac{(\hat{y}_i - y_i)^2}{2}
```

其中：

- C 是总成本
- \hat{y} 是实际目标值
- y 是预测输出值

图 10.8 说明训练迭代如何逐步下降（反复沿着每个点的斜率或切线移动到较低点）以达到所需目标：

![](img/175d555d71dc6eb73bedfa229b3f8dfe_365_0.png)

图 10.8 - 梯度下降方法

在对模型训练有扎实理解后，让我们现在探讨 TurretController 如何生成训练数据集并利用它们来训练模型。

## 训练模型

要训练模型，第一步是获取训练数据。由于炮塔的控制逻辑可以通过编程方式定义，我们编写代码随机生成两个示例训练数据集，涵盖各种场景，确保炮塔遵守以下规则：

- 对于方法 1 和方法 2，只有当玩家在其攻击范围和射击弧度内时，炮塔才会向玩家开火。
- 对于方法 2，当玩家在其视野范围内时，炮塔还会转身瞄准玩家。

首先，让我们仔细看看传递给 TurretController 类 Train 函数的参数：

```cpp
void Train(int Method, int SampleCount, int epochs);
```

让我们按如下方式分解这些元素：

- Method：一个标志，设置为 1 或 2，指示将训练和使用影子学习模型还是 DL 模型
- SampleCount：指定为训练生成的示例数据点数量
- Epochs：定义用于训练模型的时代数量

对于影子学习模型的训练，每个训练数据样本包含两个输入和一个输出：

- Distance 输入是归一化的距离值，范围从 0 到 1：
- 例如，如果炮塔的视野范围是 30，攻击范围是 15，那么在 0 到 15 之间随机生成的距离将被归一化为 0 到 0.5 之间的值。
- 如果距离在 15 到 30 之间（或更远），归一化值将在 0.5 到 1 之间。
- Angle Error 输入是归一化的角度误差：
- 例如，如果炮塔的射击弧度是 20 度，那么在 0 到 20 之间随机生成的角度将具有 0 到 0.11 之间的归一化值（计算为 20/180）。
- 此范围外的任何角度将具有大于 0.11 且最高为 1 的归一化值。
- 输出有两个可能的值：1 或 0：
- 值为 1 表示炮塔应该开火，而 0 表示不应该开火。
- 此输出是通过评估随机生成的距离和角度误差是否满足开火条件来确定的。

首先，让我们看看 Train 函数实现的整体结构：

```cpp
void Train(int Method, int SampleCount, int epochs) {
vector<float> inputs;
vector<float> targets;
vector<float> sampleData;
vector<vector<float>> dataset;
InitANN(Method);
if (Method == 1) {
//Methods 1 process
}
else if (Method == 2) {
//Method 2 process
}
Trained = Method;
}
```

Train 函数执行三项主要任务：

1. 它首先定义四个用于构建神经网络的向量数据集，并通过调用 InitANN 函数初始化网络。
2. 然后它检查 Method 的值，以确定是使用影子学习（当 Method == 1）还是 DL（当 Method == 2）来训练模型。
3. 最后，它将 Trained 标志设置为训练方法的值，指示模型已成功训练。

