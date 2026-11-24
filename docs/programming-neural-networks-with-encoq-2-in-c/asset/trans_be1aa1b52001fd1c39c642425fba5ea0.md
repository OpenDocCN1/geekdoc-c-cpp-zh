

| 模式 | 组 |
|---------|-------|
| O | 0 |
| O O | 1 |
| O | 1 |
| O O | 2 |
| O | 2 |
| O O | 2 |
| O | 1 |
| OO | 3 |
| OO | 3 |
| OO | 4 |
| OO | 3 |
| OOOO | 5 |
| OO | 5 |
| OO | 5 |
| OO | 6 |
| OOOO | 7 |
| OOOO | 8 |
| OOOOO | 9 |
| O | 5 |
| O | 3 |
| O | 2 |
| O | 0 |
| O | 1 |
| OO | 4 |
| OO | 9 |
| OO | 7 |
| OO | 8 |
| OO | 6 |
| OOOO | 新输入且所有类别已耗尽 |
| OOOOO | 新输入且所有类别已耗尽 |

上文说明了正在添加到各组的新模式。左侧显示模式，右侧显示组号。某些模式会重复，其他模式足够接近以至于组号会重复。最后，一旦所有组都被用完，就无法再学习新模式了。

这与自组织映射非常相似，因为模式是在没有实际监督的情况下学习的。网络被告知模式是什么，但被留给自己对其进行分组。

然而，SOM与ART网络之间存在一些重要差异。ART网络没有明确的训练阶段。它表现出可塑性。它在使用过程中被塑造和建模。网络在提供并分组第一个模式后立即开始学习。随着更多模式的提供，它继续学习。

此示例介绍了ART1网络。Encog目前仅支持自适应谐振理论的ART1结构。Encog的未来版本可能会扩展此功能。更高级的ART变体可以接受双极以外的输入，并使用更复杂的学习算法。

## 反传播神经网络

迄今为止，本书已将神经网络训练分为两类：受监督或无监督。并非所有网络架构都完全是受监督或无监督的。有时，神经网络既可以是受监督的，也可以是无监督的。反传播神经网络（CPN）就是这样的情况。

图 14.7：反传播神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_424_0.png)

上面的网络与我们之前见过的一些前馈神经网络非常相似。但是，你会注意到有一些额外的标签。和其他神经网络类型一样，它有一个输入层。但是，隐藏层被称为instar层，输出层被称为outstar层。

然而，实际上并没有隐藏层。最好将此网络视为两个神经网络的组合。第一个网络从输入层延伸到instar层。这是一个以无监督方式训练的竞争网络，类似于SOM。还有一个从instar层延伸到outstar层的2层前馈神经网络。这个第二个神经网络采用类似于反向传播的方法进行训练。

我们将查看一个示例，该示例采用小型火箭的图像，并试图确定火箭飞行的角度。

## 清单 14.3：反传播神经网络

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Neural.NeuralData;
using Encog.Neural.Data;
using Encog.Neural.Networks.Pattern;
using Encog.Neural.Networks.Training;
using Encog.Neural.Networks.Training.CPN;
using Encog.Neural.Data.Basic;
using ConsoleExamples.Examples;

namespace Encog.Examples.CPN
{
    public class RocketCPN : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(RocketCPN),
                    "cpn",
                    "Counter Propagation Neural Network (CPN)",
                    "CPN neural network that learns to determine at which angle a rocket is traveling.");
                return info;
            }
        }

        public const int WIDTH = 11;
        public const int HEIGHT = 11;

        public String[][] PATTERN1 = { new String[WIDTH] {
            "       ",
            "   O   ",
            "  O O  ",
            " OOOO  ",
            "  OOO  ",
            "  OOO  ",
            " OOOOO ",
            "OOOOOOO",
            "       ",
            "       ",
            "       "
        },
        new String[WIDTH] {
            "       ",
            "       ",
            "       ",
            "     O ",
            "    OO ",
            "   OOO ",
            "  OOOO ",
            " OOOOO ",
            "OOOOOOO",
            "       ",
            "       "
        },
        new String[WIDTH] {
            "       ",
            "       ",
            "   OO  ",
            "  OOOO ",
            " OOOOOO",
            "OOOOOOO",
            " OOOOO ",
            "   OO  ",
            "       ",
            "       "
        } };

        public String[][] PATTERN2 = { new String[WIDTH] {
            " ",
            " ",
            "OOOOO",
            "OOOOO",
            " OOO ",
            "  OO  ",
            "   O   ",
            "    O    ",
            " ",
        },
        new String[WIDTH] {
            " ",
            " ",
            " OOOO ",
            "OOOOOO",
            "OOOOOO",
            " OOOO ",
            "  OO  ",
            "   O   ",
            "    O    ",
            " ",
        },
        new String[WIDTH] {
            " ",
            " ",
            "   OOOOO",
            "  OOOOOO",
            "  OOOOO ",
            "   OOOO ",
            "    OO  ",
            "   OO   ",
            "  O     ",
            " ",
        },
        new String[WIDTH] {
            " ",
            " ",
            "    OO",
            "   OOO",
            "  OOOOOO",
            " OOOOOOOO",
            " ",
        },
        new String[WIDTH] {
            "       OOOOO",
            "        OO",
        },
        new String[WIDTH] {
            "       O",
            "      OOO",
            "     OOOO",
            "    OOOOO",
            "   OOOOOO",
            "  OOOOOOO",
        } };
        new String[WIDTH] {
            "       O",
            "      O O",
            "     O   O",
            "    O     O",
            "   O       O",
            "  O         O",
        },
        new String[WIDTH] {
            "",
            "",
            "",
            "",
            "",
            " o ",
            " ooo ",
            " ooo ",
            " ooo ",
            " ooooo ",
            "",
            "",
            "",
        },
        new String[WIDTH] {
            "",
            "",
            "",
            "",
            "",
            " o ",
            "",
            " o ",
            "",
            " ooo ",
            "",
            "",
            "",
        },
        new String[WIDTH] {
            "",
            "",
            " o ",
            "",
            " o ",
            "",
            " ooo ",
            "",
            " ooo ",
            "",
            " ooo " O",
            "",
            " ooooo ",
            "",
            " ooooo ",
            "",
            " O ",
            "",
        },
        new String[WIDTH] {
            "",
            "",
            "",
            "",
            "",
            " O ",
            "",
            " o ",
            "",
            " ooo ",
            "",
        },
        " 000 ",
        " 000 ",
        "00000",
        "00000",
        " 000 ",
        },
        new String[WIDTH] {
            "   o",
            "  000",
            " 00000",
            "0000000",
            "0000000",
            " 00000",
        },
        new String[WIDTH] {
            "   o",
            "  000",
            " 00000",
            "0000000",
            "0000000",
            " 00000",
            "0000000"
        } };
        ```

        public const double HI = 1;
        public const double LO = 0;

        private double[][] input1;
        private double[][] input2;
        private double[][] ideal1;

        private int inputNeurons;
        private int instarNeurons;
        private int outstarNeurons;

        private IExampleInterface app;

        public void PrepareInput()
        {
            int n, i, j;

            this.inputNeurons = WIDTH * HEIGHT;
            this.instarNeurons = PATTERN1.Length;
            this.outstarNeurons = 2;

            this.input1 = new double[PATTERN1.Length][];
            this.input2 = new double[PATTERN2.Length][];
            this.ideal = new double[PATTERN1.Length][];

            for (n = 0; n < PATTERN1.Length; n++)
            {
                input1[n] = new double[this.inputNeurons];
                input2[n] = new double[this.inputNeurons];
                ideal[n] = new double[this.instarNeurons];
                for (i = 0; i < HEIGHT; i++)
                {
                    for (j = 0; j < WIDTH; j++)
                    {
                        input1[n][i * WIDTH + j] =
                        (PATTERN1[n][i][j] == 'O') ? HI : LO;
                        input2[n][i * WIDTH + j] =
                        (PATTERN2[n][i][j] == 'O') ? HI : LO;
                    }
                }
            }
            NormalizeInput();
            for (n = 0; n < PATTERN1.Length; n++)
            {
                this.ideal[n][0] = Math.Sin(n * 0.25 * Math.PI);
                this.ideal[n][1] = Math.Cos(n * 0.25 * Math.PI);
            }
        }

        public double Sqr(double x)
        {
            return x * x;
        }

        void NormalizeInput()
        {
            int n, i;
            double length1, length2;

            for (n = 0; n < PATTERN1.Length; n++)
            {
                length1 = 0;
                length2 = 0;
                for (i = 0; i < this.inputNeurons; i++)
                {
                    length1 += Sqr(this.input1[n][i]);
                    length2 += Sqr(this.input2[n][i]);
                }
                length1 = Math.Sqrt(length1);
                length2 = Math.Sqrt(length2);

                for (i = 0; i < this.inputNeurons; i++)
                {
                    input1[n][i] /= length1;
                    input2[n][i] /= length2;
                }
            }
        }

        public BasicNetwork CreateNetwork()
        {
            CPNPattern pattern = new CPNPattern();
            pattern.InputNeurons = this.inputNeurons;
            pattern.InstarCount = this.instarNeurons;
            pattern.OutstarCount = this.outstarNeurons;

            BasicNetwork network = pattern.Generate();
            network.Reset();

            return network;
        }

        public void TrainInstar(BasicNetwork network,
            INeuralDataSet training)
        {
            int epoch = 1;

            ITrain train = new TrainInstar(network,
                training, 0.1);
            for (int i = 0; i < 1000; i++)
            {

