

两侧都会尝试映射到正确的值。本书未介绍 BAM 神经网络。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_459_0.png)

### 从模式创建

```
BAMPattern pattern = new BAMPattern();
pattern.FNeurons = INPUT_NEURONS;
pattern.F2Neurons = OUTPUT_NEURONS;
BasicNetwork network = pattern.Generate();
```

### 从头开始创建

```
BasicNetwork network = new BasicNetwork(new BAMLogic());
ILayer f1layer = new BasicLayer(new ActivationBiPolar(), false,
f1Neurons);
ILayer f2layer = new BasicLayer(new ActivationBiPolar(), false,
f2Neurons);
ISynapse synapseInputToOutput = new WeightedSynapse(f1layer,
f2layer);
ISynapse synapseOutputToInput = new WeightedSynapse(f2layer,
f1layer);
f1layer.AddSynapse(synapseInputToOutput);
f2layer.AddSynapse(synapseOutputToInput);
network.TagLayer(BAMPattern.TAG_F1, f1layer);
network.TagLayer(BAMPattern.TAG_F2, f2layer);
network.Structure.FinalizeStructure();
```

## 玻尔兹曼机

玻尔兹曼机是由杰弗里·辛顿和特里·塞杰诺夫斯基开发的一种神经网络。它与霍普菲尔德神经网络外观相同，只是其输出具有随机性。存在一个温度值，它会影响神经网络的输出。随着温度降低，随机性也会降低。这称为模拟退火。玻尔兹曼网络通常以无监督模式训练。但是，可以使用有监督训练来改进玻尔兹曼机所识别的内容。玻尔兹曼机在第 12 章中介绍过。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_460_0.png)

### 从模式创建

```
BoltzmannPattern pattern = new BoltzmannPattern();
pattern.InputNeurons = NEURON_COUNT;
BasicNetwork network = pattern.Generate();
```

### 从头开始创建

```
final BasicNetwork result = new BasicNetwork(new BoltzmannLogic());
result.SetProperty(BoltzmannLogic.PROPERTY_ANNEAL_CYCLES, annealCycles);
result.SetProperty(BoltzmannLogic.PROPERTY_RUN_CYCLES, runCycles);
result.SetProperty(BoltzmannLogic.PROPERTY_TEMPERATURE, temperature);
result.AddLayer(layer);
layer.AddNext(layer);
result.Structure.FinalizeStructure();
```

## 反传播神经网络

反传播神经网络（CPN）由罗伯特·赫赫特-尼尔森教授于 1987 年开发。CPN 神经网络是混合神经网络，兼具前馈神经网络和自组织映射（SOM）的特性。CPN 由三层组成：输入层、星入层和星出层。从输入层到星入层的连接是竞争性的，只允许一个神经元获胜。星入层与星出层之间的连接是前馈的。各层分别进行训练，使用星入训练和星出训练。CPN 网络擅长分类。此网络类型在第 14 章中介绍过。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_461_0.png)

### 从模式创建

```
CPNPattern pattern = new CPNPattern();
pattern.setInputNeurons( inputNeurons );
pattern.setInstarCount( instarNeurons );
pattern.setOutstarCount( outstarNeurons );
BasicNetwork network = pattern.Generate();
```

### 从头开始创建

```
ILayer input, instar, outstar;

BasicNetwork network = new BasicNetwork();
network.AddLayer(input = new BasicLayer(new ActivationLinear(),
false,
inputCount));
network.AddLayer(instar = new BasicLayer(new
ActivationCompetitive(),
false,
instarCount));
network.AddLayer(outstar = new BasicLayer(new ActivationLinear(),
false,
outstarCount));
network.Structure.FinalizeStructure();
network.Reset();

network.TagLayer(BasicNetwork.TAG_INPUT, input);
network.TagLayer(BasicNetwork.TAG_OUTPUT, outstar);
network.TagLayer(CPNPattern.TAG_INSTAR, instar);
network.TagLayer(CPNPattern.TAG_OUTSTAR, outstar);
```

## 埃尔曼神经网络

埃尔曼神经网络是由杰弗里·L·埃尔曼于 1990 年开发的一种简单循环神经网络（SRN）。此网络类型由输入层、隐藏层和输出层组成。在这方面，它类似于三层前馈神经网络。但是，它还具有一个上下文层。该上下文层以无权重的方式接收来自隐藏层的输出。埃尔曼网络随后会记住这些值，并在神经网络的下一次运行中输出它们。然后，这些值通过可训练的加权连接发送回隐藏层。埃尔曼神经网络对于预测序列非常有用，因为它们具有有限的短期记忆。埃尔曼神经网络在第 12 章中介绍过。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_462_0.png)

### 从模式创建

```
ElmanPattern pattern = new ElmanPattern();
pattern.ActivationFunction = new ActivationTANH();
pattern.InputNeurons = 1;
pattern.AddHiddenLayer( 2 );
pattern.OutputNeurons = 1;
return pattern.Generate();
```

### 从头开始创建

```
ILayer context = new ContextLayer(hiddenNeurons);
BasicNetwork network = new BasicNetwork();

ILayer input = new BasicLayer(activation, true,
inputNeurons);
network.AddLayer(input);

ILayer hidden = new BasicLayer(activation, true,
hiddenNeurons);
network.AddLayer(hidden);
hidden.AddNext(context, SynapseType.OneToOne);
context.AddNext(hidden);

ILayer output = new BasicLayer(activation, true,
outputNeurons);
network.AddLayer(output);
network.Structure.FinalizeStructure();
```

## 前馈神经网络

前馈神经网络，或称感知机，是沃伦·麦卡洛克和沃尔特·皮茨在 20 世纪 40 年代首次描述的一种神经网络。前馈神经网络及其变体是最广泛使用的神经网络形式。前馈神经网络通常使用反向传播训练技术进行训练，但也有其他更先进的训练技术，例如弹性反向传播。前馈神经网络使用从输入层到零个或多个隐藏层，最后到输出层的加权连接。它适用于多种类型的问题。前馈神经网络在第 1 章中介绍，并在许多其他章节中介绍过。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_464_0.png)

### 从模式创建

```
FeedForwardPattern pattern = new FeedForwardPattern();
pattern.InputNeurons = input;
pattern.OutputNeurons = output;
pattern.ActivationFunction = new ActivationSigmoid();
pattern.AddHiddenLayer(hidden1);
pattern.AddHiddenLayer(hidden2);
BasicNetwork network = pattern.Generate();
```

### 从头开始创建

```
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(2));
network.AddLayer(new BasicLayer(3));
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
```

## 霍普菲尔德神经网络

约翰·霍普菲尔德博士于 1979 年开发了霍普菲尔德神经网络。霍普菲尔德网络是一种单层循环神经网络。霍普菲尔德网络始终维护一个“当前状态”，即神经网络的当前输出。霍普菲尔德神经网络还具有一个能量属性，其计算方式与玻尔兹曼机的温度属性完全相同。霍普菲尔德网络针对多个模式进行训练。霍普菲尔德网络的状态将朝向最接近的模式移动，从而“识别”该模式。随着霍普菲尔德网络朝向其中一个模式移动，能量会降低。霍普菲尔德神经网络在第 12 章中介绍过。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_465_0.png)

### 从模式创建

```
HopfieldPattern pattern = new HopfieldPattern();
pattern.InputNeurons = WIDTH*HEIGHT;
BasicNetwork hopfield = pattern.Generate();
```

### 从头开始创建

```
ILayer layer = new BasicLayer(new ActivationBiPolar(),
false, neuronCount);
BasicNetwork result = new BasicNetwork(
new HopfieldLogic());
result.AddLayer(layer);
layer.AddNext(layer);
result.Structure.FinalizeStructure();
```

## 乔丹神经网络

乔丹神经网络是由迈克尔·I·乔丹于 1986 年开发的一种简单循环网络（SRN）。上下文层保存来自输出层的先前输出，然后将该值回传到隐藏层的输入。随后，隐藏层始终接收来自上一次迭代输出层的输入。乔丹神经网络通常使用遗传算法、模拟退火或某种传播技术进行训练。乔丹神经网络通常用于预测。埃尔曼神经网络在第 12 章中介绍过。

