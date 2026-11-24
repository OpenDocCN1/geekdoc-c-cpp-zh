# 科学计算与人工智能的 Python






![](img/ec6a40196ba6c0ab28d228afc7eab7d9_0_0.png)

































献给我的家人，
我的兄弟 Mark 和我的妹妹 Jacqueline，
我的妻子 Gaynor，
以及我们的孩子 Sebastian 和 Thalia，
感谢他们持续的爱、灵感和支持。





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_12_0.png)

## Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

## 前言

我是通过作者的前一部著作：使用 Python 的动态系统与应用（Dynamical Systems with Applications using Python, Springer International Publishing (2018)）认识他的。我非常喜欢这本书，因为它帮助我提升了 Python 和动态系统方面的知识。我对这本书非常满意，因此与一位动态系统领域的资深同事合作，开发了一套与本书同名的两学期课程。我们还邀请 Stephen 为我们开设一门关于 Python 科学计算和 TensorFlow 人工智能（AI）的短期课程。他接受了我们的邀请，我们非常高兴，因为他一直受邀在世界各地开设这些课程。对于匹兹堡大学，他首先在 2021 年夏天因新冠疫情在线开设了这门课程，随后在 2022 年夏天于匹兹堡大学校园内进行了面对面授课。这两门课程每次都有几百名参与者，取得了巨大成功。这些代表来自各种不同背景：来自工业界和政府实验室广泛学科的教授、科学家和工程师，以及广泛学科的研究生和本科生。优秀的教材加上 Stephen 天生的教学才能使课程非常受欢迎。只要 Stephen 愿意，我们计划定期开设这门课程。

基于这些经验，我自然非常渴望且兴奋地想要阅读 Stephen 最新的（当前）这本书，看到这卷书也是一部杰作，我一点也不惊讶！本书的主题和方法确实独树一帜！第一部分为完全的新手介绍 Python，并展示如何将其用于高中数学教学。读者将学习如何通过 IDLE 平台、Spyder 以及通过 Anaconda 的 Jupyter Notebooks 访问 Python，以及使用 Google Colab 进行云计算。第二部分涵盖了生物学、化学、数据科学、经济学、工程学、分形与多分形、图像处理、常微分方程和偏微分方程的数值方法、物理学和统计学等科学领域的大量示例。每章涵盖该领域的多个示例，每章末尾还有包含更多示例的习题。最后一部分涵盖人工智能，其中受大脑启发的计算、神经动力学和神经网络紧承第二部分。最后几章分别介绍 TensorFlow 和 Keras，以及循环神经网络和卷积神经网络。对于对网络安全、AI 伦理、物联网、自然语言处理和强化学习感兴趣的读者，还有进一步阅读材料。

所有 Python 和 TensorFlow 程序均可通过 GitHub 下载，所有习题的完整详解均可在网上查阅。总体而言，本书将吸引非常广泛的读者群体，从高中生，到科学与工程领域的本科生和研究生，再到工业界的学者和研究人员。无论是编程新手还是经验丰富的程序员，都能从本书中有所收获。

Lynch 教授最近被授予英国国家教学奖。我不太熟悉英国的制度。但据我所知，该奖学金是“……为了表彰和庆祝在学生学习成果和教学职业方面产生卓越影响的个人。”基于他的其他著作和课程，我可以轻易看出 Stephen 当然当之无愧地获得这一认可。他是一位优秀的作家，拥有非凡的教学天赋。

我希望读者能像我当初一样，对开始阅读本书感到兴奋。

Givi Peyman 教授，匹兹堡大学 Swanson 工程学院机械工程杰出教授和 James T. MacLeod 教授。

## 前言

本书源自我过去二十余年举办的一系列大学、全国和国际研讨会。它基于 Python 编程语言，Python 是一种高级编程语言，支持函数式、命令式、面向对象和过程式编程风格。Python 最重要的特点可能是它是开源的，并且对用户完全免费。Python 目前是世界上 600 多种编程语言中最流行的编程语言，也是一种相对用户友好的语言。本书分为三个部分。在第 1 部分，读者将了解 Python 编程语言，并了解 Python 如何帮助理解 A-Level（或高中）数学。在第 2 部分，读者将了解如何使用 Python 解决广泛科学学科中的现实问题；在第 3 部分，读者将了解神经网络，并了解如何使用用 Python 编写的 TensorFlow 解决人工智能（AI）中的大量问题。除了学习世界上最流行的编程语言之外，读者还将了解如何使用 Python 进行计算数学以解决现实问题。读完本书后，读者将能够在无需学习任何数学理论的情况下，解决大量数学问题。读者应注意，本书的重点在于编程和计算建模，而非数学理论。对于那些想了解数学方方面面的读者——关于高中数学，第 1 部分列出了推荐书籍；对于第 2 部分和第 3 部分，我推荐我的另一本书《使用 Python 的动态系统与应用》[1]，该书详细介绍了数学理论。为了保持本书相对简洁，未包含代码语法的解释。相反，读者将获得完整的可运行程序，语法解释可以在网上轻松找到。第 1 章从 Python 集成开发学习环境（IDE）开始，可从以下网址下载：

https://www.python.org.

在第 1.1 节中，读者将了解 iPython 控制台窗口，用户可以在那里将 Python 用作强大的计算器。由于每位读者都已经熟悉计算器，我认为这是介绍 Python 的最佳方法。介绍了 Math 库（或模块），可使用 IDLE 中的 Help 功能查找可用函数。接下来，读者将了解如何在 Python 中定义自己的函数——可以把它想象成给计算器添加按钮。For 和


while 循环通过简单示例介绍，随后讨论 if、elif、else 结构。借助这三种编程结构，可以编写本书中列出的任何程序！为了进一步帮助理解程序的工作原理，在第 1.3 节中介绍了 turtle 模块。读者可能听说过 Scratch 编程语言：

https://scratch.mit.edu

该语言在 MIT 开发，是全球最大的面向儿童的免费编程社区。嗯，turtle 模块与 Scratch 类似，为编程提供了图形化表示，这也是它深受儿童欢迎的原因。在本书中，我使用 turtle 通过迭代绘制简单的彩色分形，读者可以通过减慢 turtle 速度、绘制早期分形以及通过画小图来跟随代码，从而理解程序的工作原理——这在学习编程时非常有帮助。第 1 章以一些练习和简短的参考书目结束，感兴趣的读者可以在其中找到更多 Python 入门教材。强烈建议读者在进入第 2 章之前先尝试第 1 章末尾的练习。请注意，练习的解答（如同其他所有章节一样）可以在网上查看，相应的 URL 将出现在每章末尾。IDE 不适合科学计算，为此您需要 Anaconda 或 Google Colab。在第 2 章中，读者将学习如何下载 Anaconda，即世界上最流行的数据科学平台：

https://www.anaconda.com/products/individual,

只需下载适用于 Linux、Mac 或 Windows 的 Anaconda 安装程序。在此框架内，我们可以启动 Spyder（Scientific Python Development Environment）或 Jupyter 笔记本。熟悉 MATLAB® 的读者会发现与 Spyder 有相似之处，如果有读者使用过 Mathematica®，则会注意到两组笔记本之间的相似性。请注意，Anaconda 中还有其他可用工具，包括用于统计的 R Studio、以及用于数据可视化和数据分析的 Orange 3 和 Glueviz。在本书中，我将仅使用 Anaconda 中的 Spyder 和 Jupyter 笔记本。请注意，虽然 Anaconda 以数据科学闻名，但它远比这更灵活，非常适合科学计算和 AI。第 2.1 节涉及使用 numpy 库（或模块）的数值 Python：

https://numpy.org,

其中介绍了列表、数组、向量、矩阵和张量。这些概念在神经网络、机器学习和深度学习中至关重要，这些内容都将在本书的第三部分中介绍。本章以矩阵绘图库 matplotlib 的教程式介绍结束：

https://matplotlib.org.

用于在 Python 中创建静态、动画和交互式可视化。除了生成彩色图表外，读者还将学习如何将图表保存为任意格式的文件（eps、jpeg、png、tiff 等），并使用 dpi（每英寸点数）更改图形分辨率。他们还将学习如何使用 LaTeX 符号为坐标轴和图形添加标签：

https://www.caa.m.rice.edu/~heinken/latex/symbols.pdf.

在第 2.2 节中，介绍了符号库（或模块）sympy：

https://www.sympy.org/,

通过示例进行说明。Sympy 是 Python 的一个强大符号计算库，它使读者能够执行一些复杂的数学运算。在此，读者将学习如何在不需要了解所有数学规则的情况下进行求导和积分。这里将介绍矩阵和简单的矩阵代数。

第 3 章介绍了通过 Anaconda 访问的 Jupyter 笔记本，以及通过云计算访问的 Google Colab Jupyter 笔记本。当您将 Anaconda 下载到本机时，会占用计算机的内存。这种方法的主要好处是，使用 Spyder 运行 Python 代码时不需要访问网络。另一方面，Google Colab 是云计算，您的计算通过 Google 在云端执行：

https://colab.research.google.com/.

请注意，您需要 Google 账户才能访问 Google Colab。这种方法的主要好处是，运行 Python 代码时不会占用您自己计算机的内存。

第 3.1 节展示了 Jupyter 笔记本界面，读者将学习如何使用 Markdown 在笔记本中插入标题、文本、HTML 代码和 LaTeX 数学公式。代码单元用于插入 Python 代码。单元通过在单元中按 SHIFT + ENTER 或使用小播放按钮运行单元来编译。

在第 3.2 节中，读者将学习如何将文件和图形加载到笔记本中。此处将列出演示动画和交互式图表的示例。笔记本可以保存为 Python 笔记本（filename.ipynb）、Python 文件（filename.py）或 HTML 文件（filename.html），以便笔记本可以在网上发布。

在第 3.3 节中，将介绍 Google Colab 和 GitHub，这同样将是本书第三部分即将内容的有用材料。

第 4–5 章展示了如何使用 Python 更深入地理解 2017 年在英国引入的新 A-Level 数学大纲。此处涵盖的大多数主题也被世界各地的许多高中所涵盖，并且再次展示了如何使用 Python 在不理解所有数学定理和规则的情况下解决数学问题。A-Level（及高中）学生会发现这些章节对于提供更深入的数学理解非常有用。

本书第 2 部分涵盖科学计算，并紧承第 1 部分。第 6 章从生物学领域开始介绍示例，首先是使用逻辑模型和迭代的简单单种群昆虫模型。介绍了固定点、稳定性和分叉图。在下一节中绘制相平面肖像，并讨论相互作用物种的行为。接下来介绍了使用分室模型在学校中流感的传播。在第 6.4 节中，读者可以复制最近期刊论文的结果，该论文使用弹簧-阻尼模型模拟单纤维肌肉中的滞后（系统具有历史依赖性）。第 7 章涵盖化学，包括平衡化学反应方程式、求解微分方程以模拟化学动力学，以及研究氯化银在氯化钾溶液中的溶解度。第 8 章涵盖数据科学这一热门领域的一些主题。介绍了 Pandas 包用于创建数据帧以进行数据操作和分析。引入了线性规划来解决优化问题，包括单纯形法。无监督学习在第三部分用于聚类数据，最后一部分介绍决策树。数据科学领域非常广阔，读者应注意，本书后面将介绍的统计学、机器学习和深度学习也都包含在数据科学之中。在第 9 章中，读者将看到经济学领域的许多示例，包括产量的微观经济模型、经济增长的宏观经济模型、Markowitz 模型（一种投资组合优化模型）以及 Black-Scholes 模型（用于基于四个变量的函数计算看涨期权或看跌期权的公平价格或理论价值）。在工程领域，第 10 章前半部分介绍了线性和非线性电路（包括 Chua 电路），然后对耦合振荡器和非线性单摆的机械系统进行建模。第 11 章涉及分形、多分形及其实际应用。第 12 章介绍图像处理，研究了灰度图像和彩色图像，并介绍了寻找特征、边缘检测和图像统计分析的方法。本章以医学成像示例结束，包括使用脊滤波器绘制人眼视网膜图像的血管结构，以及使用掩码和分割识别脑图像中的肿瘤。在第 13 章前半部分，介绍了常微分方程（ODEs）的数值方法，包括欧拉方法、四阶龙格-库塔方法和 Adams-Bashforth 方法。第 13 章后半部分介绍了偏微分方程（PDEs）的数值方法，特别是有限差分法。包括杆和扁平板中的热扩散、一维通道中的对流以及弦的振动在内的标准示例均已包含。第 14 章涉及物理学领域，示例取自信号处理（使用快速傅里叶变换 FFTs）和非线性光学，其中 Ikeda 映射用于模拟光波通过简单光纤环（SFR）谐振器的传播。讨论了约瑟夫森结（一种像生物神经元一样工作但振荡速度快 1 亿倍的超导器件）以及行星天体（地球-月球-彗星系统）


也有涉及。第15章展示了如何使用Python进行统计，包括线性回归、学生t检验、马尔可夫链和蒙特卡洛模拟等。

本书的最后一部分涉及神经网络和人工智能。为了承接第2节，科学计算被应用于详细建模神经元和简单神经网络。机器学习、深度学习和TensorFlow（使用Python编写）将在后面介绍。第16章介绍了作者（及其一位同事）的一项发明，称为脑启发计算。第一节介绍了20世纪50年代的Hodgkin-Huxley模型，然后再转到几十年来开发的后续模型。使用阈值振荡器逻辑，在第16.2节中模拟了用于逻辑计算的二进制振荡器半加器，在下一节中，使用基于振荡器的置位复位触发器对存储器组件进行建模。本章以应用和未来工作结束。第17章介绍神经网络和神经动力学。简单神经网络用于建模逻辑AND、OR或XOR门。第17.2节介绍反向传播算法，并简单解释其工作原理，然后将其应用于波士顿房价数据的神经网络模型以估算房屋价值。最后一节介绍了一个双神经元模块的简单模型。进行稳定性分析以确定系统表现出滞后、不稳定行为和准周期（近周期）行为的参数边界。第18章介绍TensorFlow和Keras应用程序编程接口（API）。然后使用TensorFlow构建用于线性回归、XOR门以及最后波士顿房价估算的网络。第19章介绍循环神经网络（RNN），从离散和连续Hopfield模型开始，这些模型用作联想记忆RNN。长短期记忆RNN网络在第三和第四节中应用于预测混沌和金融时间序列。第20章介绍卷积神经网络（CNN）的一个示例。一个说明卷积和池化的简单示例开启本章，然后在MNIST手写数据集上使用CNN来预测0-9的数字。在下一节中，TensorFlow的可视化工具包TensorBoard被用来查看神经网络的表现如何。最后一节涵盖进一步阅读，自然语言处理（NLP）、强化学习、人工智能伦理、网络安全和物联网（IoT）被简要讨论。第21章提供本书中所有练习的答案或提示。

第1、2和3节练习的完整解答可在以下网址中找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_1.html.

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

https://drstephenlynch.github.io/webpages/Solutions_Section_3.html.

最后，所有IDLE、Python和Jupyter笔记本可以通过GitHub下载：

https://github.com/proflync/CRC-Press/.

[1] Lynch, S. (2018). 使用Python的动态系统及其应用. Springer International Publishing, New York.

# I

## Python简介

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_22_0.png)

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

## IDLE集成开发学习环境

**Python**目前是世界上最流行的编程语言；它是开源且免费可用的，这使其成为支持A-Level（高中）数学学习、在科学计算中解决现实问题以及应对人工智能的理想软件包。Python是由Guido van Rossum开发的高级语言，最初于1991年发布。Python 2.0于2000年发布，但作为2.7.18版本在2020年停止维护。Python 3.0最初于2008年发布，Python的最新版本3.11.0于2022年10月发布。

请注意，随书附带的所有Python程序都将通过GitHub提供，读者可以下载所有Python和笔记本文件。这意味着本书不会过时，因为Python的任何变化都可以通过这些媒体传播。

在本章中，读者首先将学习如何将Python用作强大的计算器——所有读者在学校都应该用过计算器，我发现这种方法深受学生欢迎。接下来，将讨论简单的编程结构。定义函数——读者可以将此视为为Python计算器添加按钮。接着通过简单示例介绍for和while循环，if、then、else结构结束本节。最后，读者将学习如何使用turtle模块绘制简单的分形（在不断缩小的尺度上重复的图像）。通过这种方式，读者能够通过绘制简单图片来理解编程结构。

本章以一些简单的练习和一份简短的进一步阅读书目结束。

### 目标与宗旨：

- 介绍使用Python进行编程。
- 提供Python模块的教程指南。
- 为有经验的用户提供简洁的参考来源。

本章结束时，读者应该能够

- 将Python用作强大的计算器；
- 定义函数并构建包含循环和条件语句的简单程序；
- 使用turtle库（模块）构建简单的分形。

### 1.1 简介

图1.1显示了Python的主页，读者可以点击下载选项卡（位于网页底部）下载最新版本的Python。可以在Mac、Windows或Linux计算机上下载。读者首先将了解IDLE（集成开发学习环境），可以在此处下载：

https://www.python.org.

启动Python IDLE的图标显示在图1.2的左侧。读者可以使用shell窗口或编辑器窗口。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_24_0.png)

图1.1 Python官方编程主页。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_25_0.png)

图1.2 在MacBook上首次打开时的IDLE Shell窗口。箭头提示符>>>表示Python正在等待输入。IDLE快捷方式图标显示在IDLE Shell窗口的左侧。

#### 1.1.1 教程一：将Python用作强大的计算器（30分钟）

读者应复制IDLE Shell中箭头提示符>>>后面的命令（参见图1.2）。无需复制注释；它们是为了帮助你。请注意，Python中运算符之间留有空格；这只是为了让Python代码看起来更美观。此处未包含输出，但可以在本章的Jupyter笔记本中查看。请注意，help(math)将列出math库中的所有函数。基本上，这向你展示了强大的Python计算器上的按钮（函数）。本章稍后，我将向你展示如何在Python中定义自己的函数（按钮）。

| Python 命令行 | 注释 |
|---|---|
| >>> # This is a comment. | # 在Python中编写注释。 |
| >>> 4 + 5 - 3 | # 加法和减法。 |
| >>> 2 * 3 / 6 | # 乘法和除法。 |
| >>> 2**8 | # 幂运算。 |
| >>> import math | # 导入math库（或模块）。 |
| >>> help(math) | # 列出函数。 |
| >>> math.sqrt(9) | # 为平方根加前缀math。 |
| >>> from math import * | # 导入所有math函数。 |
| >>> sin(0.5) | # 正弦函数（弧度）。 |
| >>> asin(0.4794) | # 反正弦函数。 |

```
>>> degrees(pi)                 # Convert radians to degrees.
>>> radians(90)                 # Convert degrees to radians.
>>> log(2)                      # Natural logarithm.
>>> log10(10)                   # Logarithm base 10.
>>> exp(2)                      # Exponential function.
>>> e**2                        # Exponential function using e.
>>> cosh(0.3)                   # Hyperbolic cosine function.
>>> fmod(13, 6)                 # Modulo arithmetic.
>>> 13 % 6                      # Returns the remainder.
>>> gcd(123, 321)               # Greatest common divisor.
>>> 1 / 3 + 1 / 4               # Floating point arithmetic.
>>> from fractions import Fraction  # Load the fractions function Fraction.
>>> Fraction(1, 3) + Fraction(1, 4) # Symbolic computation.
>>> pi                          # The number π.
>>> round(_, 5)                 # Round last output to 5 decimal places.
>>> factorial(52)               # Gives 52!
>>> ceil(2.5)                   # Ceiling function.
>>> floor(2.5)                  # Floor function.
>>> trunc(-2.5)                 # Truncates nearest integral to zero.
>>> quit()                      # Quit Python IDE.
```

大多数读者对math模块中的大多数函数都很熟悉，但是，阶乘、上取整、下取整和截断函数值得进一步讨论。数字52! = 52 x 51 x 50 x ... x 3 x 2 x 1等于：

52! = 30414093201713378043612608166064768844377641568960512000000000000，

这是一副普通扑克牌的排列数。因此，如果你把一副牌彻底洗好，牌的顺序很可能是独一无二的。请注意，没有普通计算器能处理这个数字。

上取整、下取整和截断函数对大多数读者来说可能是新的。函数ceil(n)给出大于或等于n的最小整数，其中n是实数。函数floor(n)给出小于或等于n的最大整数，其中n是实数。函数truncate(n)给出实数轴上最接近零的整数。鼓励读者尝试自己的示例，以便更深入地理解。




#### 1.1.2 教程二：列表（20 分钟）

列表是所有函数式编程语言中最通用的数据类型。本书后面将向读者介绍数组、向量、矩阵和张量。列表只是一种存储数据的工具。在本教程中，读者将学习如何定义列表以及如何访问列表中的元素。

| Python 命令行 | 注释 |
|---|---|
| `>>> a = [1, 2, 3, 4, 5]` | `# 一个简单的列表。` |
| `>>> type(a)` | `# a 是列表类。` |
| `>>> a[0]` | `# 第 1 个元素，基于零的索引。` |
| `>>> a[-1]` | `# 最后一个元素。` |
| `>>> len(a)` | `# 元素的数量。` |
| `>>> min(a)` | `# 最小的元素。` |
| `>>> max(a)` | `# 最大的元素。` |
| `>>> 5 in a` | `# True，5 在 a 中。` |
| `>>> 2 * a` | `# [1, 2, 3, 4, 5, 1, 2, 3, 4, 5]。` |
| `>>> a.append(6)` | `# 现在 a=[1, 2, 3, 4, 5, 6]` |
| `>>> a.remove(6)` | `# 删除第一个 6。` |
| `>>> print(a)` | `# a=[1, 2, 3, 4, 5]。` |
| `>>> a[1:3]` | `# 切片得到 [2, 3]。` |
| `>>> list(range(5))` | `# [0, 1, 2, 3, 4]。` |
| `>>> list(range(4, 9))` | `# [4, 5, 6, 7, 8]。` |
| `>>> list(range(2, 10, 2))` | `# [2, 4, 6, 8]。` |
| `>>> list(range(10, 5, -2))` | `# [10, 8, 6]。` |
| `>>> A = [[1, 2], [3, 4]]` | `# 列表的列表。` |
| `>>> A[0][1]` | `# 列表一中的第二个元素。` |
| `>>> names = ["Jon", "Seb", "Liz"]` | `# 名称列表。` |
| `>>> names.index("Seb")` | `# 返回 1。` |
| `>>> names.pop(1)` | `# 返回 'Seb' 并从 names 中删除。` |
| `>>> quit()` | `# 退出 Python IDLE。` |

请注意，Python 使用基于零的索引，因此第一个项目的索引为零，而命令 range(n) 从零开始，列出不包括 n 在内的整数。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_28_0.png)

图 1.3 从 IDLE 点击“文件”和“新建文件”以在右侧获得无标题编辑器窗口。

### 1.2 Python 中的简单编程

有大量关于 Python 的入门书籍出版；例如，读者可能对 [1]、[3]、[4]、[5]、[6] 和 [8] 感兴趣。本书这一节将向读者介绍三种简单的编程结构：定义函数、for 和 while 循环以及 if、elif、else 构造。要打开新文件，只需在计算机上点击“文件”和“新建文件”，参见图 1.3。在列出简单示例之前，以下编程提示很重要：

- 缩进：Python 代码中的缩进级别很重要。
- 常见输入错误：包括所有运算符，确保括号正确成对匹配，使用 help 命令检查语法，并注意 Python 区分大小写。
- 续行：使用反斜杠将代码分割到多行。
- 预分配数组：使用 zeros 命令节省内存。
- 阅读 Python 提供的警告消息。
- 检查是否使用了正确的库（模块）。
- 保持程序尽可能简单。
- 寻求帮助时使用万维网。

我们将使用以下编程构造来构建示例：

| def | for | while | if, elif, else |
|---|---|---|---|
| def name(parameters): statement(s) | for item in object: statement(s) | while expression: statement(s) | if expression: body of if |
| | | | elif expression: body of elif |
| | | | else: body of else |

请注意，Python 中的缩进级别对程序的成功运行至关重要。在冒号后按 RETURN 键，Python 会自动为您缩进。

#### 1.2.1 教程三：定义函数（30 分钟）

读者可以将此视为在前面章节讨论的强大 Python 计算器上添加按钮。通常，首先定义函数，运行模块，然后在 IDLE Shell 或另一个程序中调用新函数。

#### 示例 1.2.1. 定义 sqr 函数。

在 Python 中定义函数时，使用 def 命令。图 1.4 显示了第一个已保存为 sqr.py 的函数。请注意，注释显示为红色文本，三引号对之间的绿色文本可用于提供更多信息。就像井号一样，Python 忽略三引号对之间的文本。读者输入 def sqr(x)，后跟一个冒号。按 RETURN 键后，Python 会自动缩进到下一行，读者在该行输入 return x * x。请注意，Python 中的缩进级别至关重要，更多示例将随后出现。

图 1.5 显示了在编辑器窗口中运行模块并在 IDLE Shell 窗口中输入 >>> sqr(-9) 后的输出。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_29_0.png)

图 1.4 返回数字平方的函数 sqr。要调用函数，需要运行模块（或按 F5）。

```
# The square function - save file as sqr.py.
# Run the Module (or type F5).
...
This is our first Python program.
Think of adding a square button onto your
Python calculator.
...
def sqr(x):
    return x * x

>>> sqr(-9)
81
```

图 1.5 在 IDLE shell 中调用函数之前运行模块。

图 1.6 显示了定义逻辑映射函数的程序，该函数是两个变量 \(\mu\) 和 \(x\) 的函数。请注意，输出略有错误，因为 \(4 \times 0.2 \times (1 - 0.2) = 0.64\)。错误是由于浮点运算引起的。在计算中，浮点数在计算机硬件中表示为基数 2 的二进制分数。八分之一可以表示为精确的二进制小数。例如，在二进制中，\(0.001 = \frac{0}{2} + \frac{0}{4} + \frac{1}{8}\)。然而，十分之一 \(\frac{1}{10}\) 无法精确表示为基数 2 小数。例如，在 \(\frac{1}{10}\) 的情况下，Python 使用二进制分数 \(\frac{1}{10} \approx 3602879701896397/2^{55}\) 进行近似。本书后面，读者将发现这些小的舍入错误会极大地影响数值计算的结果，导致错误结果。克服这些错误的一种方法是使用 sympy 进行符号计算（参见第 2 章）。

#### 示例 1.2.3. 将华氏度转换为开尔文的函数。

图 1.7 列出了 Python 代码。定义一个名为 F2K() 的函数，其中空括号表示这是一个带有空占位符的函数，并记住在行尾加上冒号。Python 会缩进，我们将 F 赋值为 float 类，然后 IDLE 将使用 input 命令提示用户输入。

```
# The logistic function - save file as f_mu.py.
# Run the Module (or type F5).
def f_mu(mu, x):
    return mu * x * (1 - x)

>>> f_mu(4, 0.2)
0.6400000000000001
```

图 1.6 在 IDLE Python shell 中调用函数之前运行模块。由于浮点运算，存在轻微错误。

```
# A function to convert degrees Fahrenheit to Kelvin.
# Save file as F2K.py.
# Run the Module (or type F5).
def F2K():
    F = int(input("Enter temperature in degrees Fahrenheit: "))
    K = (F + 459.67) * 5 / 9
    # Format the output to eight digits with 4 decimal places.
    print("Temperature in Kelvin is %08.4f K" % K)
```

```
>>> F2K()
Enter temperature in degrees Fahrenheit: 100
Temperature in Kelvin is 310.9278 K
```

图 1.7 在调用函数之前运行模块。输入和输出在 IDLE Python Shell 中显示。

下一行计算开尔文温度，最后，使用格式 %08.4f 打印输出，该格式提供八个占位符和四位小数。

#### 1.2.2 教程四：For 和 While 循环（20 分钟）

#### 示例 1.2.4. 使用 for 循环打印斐波那契数列的前 n 项。

图 1.8 列出了 IDLE Shell 中的 Python 代码和输出。请注意，在 Python 中可以在一行中赋多个值，例如 a, b = 0, 1。此程序定义了一个名为 Fibonacci 的函数。

#### 示例 1.2.5. 使用 while 循环编写程序求前 N 个自然数之和。

图 1.9 列出了 IDLE Python Shell 中的 Python 代码和输出。请注意，可以使用 i += 1 递增计数器，这等同于 i = i + 1。

#### 1.2.3 教程五：If、elif、else 构造（10 分钟）

#### 示例 1.2.6. 使用 if、elif、else 编写程序对学生成绩进行评分。

图 1.10 列出了 IDLE Shell 中的 Python 代码和输出。此程序提供了一个名为 Grade 的函数。

### 1.3 龟绘图模块与分形

关于龟绘图模块有几本独立出版的书籍，例如 [2] 和 [7]。前一节介绍的三种编程构造将现在用于使用龟绘图模块绘制简单的分形。使用





# 列出斐波那契数列前 n 项的函数。
# 将文件另存为 Fibonacci.py。
def Fibonacci(n):
    a, b = 0, 1
    print(a), print(b)
    for i in range(n-3):
        a, b = b, a + b
        print(a + b)

>>> Fibonacci(10)
0
1
1
2
3
5
8
13
21
34

图 1.8 在 IDLE Python Shell 中调用函数之前先运行模块。列出斐波那契数列前 n 项的程序。

迭代过程将使读者更清楚地理解编程。更多示例可在 IDLE 窗口的“帮助”选项卡下找到（参见图 1.2），只需单击“海龟演示”。

#### 示例 1.3.1. 康托尔分形是通过取零阶的一条直线段并去除中间三分之一线段来得到一阶。在随后的每个阶段，都会去除中间三分之一线段，因此一阶有两条线段，二阶有四条线段，依此类推。使用 turtle 模块将康托尔集绘制至第 4 阶。

# 对自然数求和至 N 的程序。
# 将文件另存为 sumN.py。
def sumN(n):
    sum , i = 0 , 1
    while i <= n:
        sum += i      # sum = sum + i
        i += 1        # Update counter.
    print("The sum is", sum)

>>> sumN(100)
The sum is 5050

图 1.9 在 IDLE shell 中调用函数之前先运行模块。对前 N 个自然数求和的程序。

# 成绩评分程序。
# 将文件另存为 Grade.py。
# 运行模块 (F5) 或输入 F5。
def Grade(score):
    if score >= 70:
        letter = "A"
    elif score >= 60:
        letter = "B"
    elif score >= 50:
        letter = "C"
    elif score >= 40:
        letter = "D"
    else:
        letter = "F"
    return letter

>>> Grade(85)
'A'

图 1.10 在 IDLE shell 中调用函数之前先运行模块。对学生成绩进行评分的程序。

图 1.11 列出了 Python 代码和图 1.12 中绘制的分形。

要理解程序的工作原理，建议逐行仔细阅读代码，并手动绘制分形，在过程中计算 x 和 y 值。因此，将分形绘制至第 2 阶，并将海龟速度更改为 speed(1)，即最慢速度。

# 康托尔分形。
# 运行模块并在 Python Shell 中输入 >>> cantor(-400 , 200 , 4)。
from turtle import *    # Load functions from turtle module.
speed(0)                # Fastest speed of turtle.
def cantor(x, y, length):
    if length <= 5:     # Stop when length < 5.
        penup()
        pensize(3)
        pencolor("blue")
        setpos(x, y)
        pendown()
        fd(length)
    y = 60              # Height difference.
    cantor(x , y, length / 3)
    cantor(x + 2 * length / 3, y, length / 3)
    setpos(x , y + 60)

>>> cantor(-400 , 200 , 729)

图 1.11 在 IDLE shell 中调用函数之前先运行模块。绘制康托尔集的程序。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_34_0.png)

图 1.12 在 Python 中绘制的康托尔集。

#### 示例 1.3.2. 科赫曲线分形是使用图 1.13 中列出的程序绘制的。要查看分形集一级的图案，该图案应用于越来越小的线段以得到分形。因此，在每个阶段，一条线段被替换为四条线段，每条线段的长度都是前一段长度的三分之一。

图 1.13 列出了 Python 代码和图 1.14 中绘制的分形。同样，为了理解程序的工作原理，鼓励读者逐行阅读程序并手动绘制分形。如果你先设置 speed(1)，使海龟以最慢速度移动，这将有所帮助。

#### 示例 1.3.3. 使用 turtle 模块绘制一棵彩色分叉分形树。

# 科赫曲线分形。
# 运行模块并在 Python Shell 中输入 >>> KochCurve(300,4)。
from turtle import *
speed(0) # Fastest speed.
def KochCurve(length,level):
    if level==0:
        fd(length)
        return
    KochCurve(length/3,level-1)
    lt(60) # Left turn 60 degrees.
    KochCurve(length/3,level-1)
    rt(120) # Right turn 120 degrees.
    KochCurve(length/3,level-1)
    lt(60)
    KochCurve(length/3,level-1)
>>> KochCurve(300 , 4)

图 1.13 在 IDLE shell 中调用函数之前先运行模块。绘制科赫曲线分形的程序。上图显示了将阶数设置为 1 时得到的图案。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_35_0.png)

图 1.14 使用 Python 绘制的科赫曲线。要获取图案，请在 Python shell 中输入 KochCurve(300 , 1)。

图 1.15 列出了 Python 代码，图 1.16 显示了在 Python 海龟图形窗口中绘制的分形。

#### 示例 1.3.4. 西尔宾斯基三角形分形是通过取一个等边三角形并在每个阶段去除中间倒置三角形得到的。使用 turtle 模块将西尔宾斯基三角形绘制至第 4 阶。

# 绘制彩色分形树的程序。
# 运行模块并在 Python Shell 中输入 >>> FractalTreeColor(200,10)。
from turtle import *
setheading(90) # The turtle points straight up.
penup() # Lift the pen.
setpos(0,-250) # Set initial point.
pendown() # Pen down.
def FractalTreeColor(length, level):
    pensize(level/10) # Thickness of lines.
    if length < 20:
        pencolor("green")
    else:
        pencolor("brown")
    speed(0)
    if length > 0:
        fd(length) # Forward.
        rt(30) # Right turn 30 degrees.
        FractalTreeColor(length*0.7, level-1)
        lt(90) # Left turn 90 degrees.
        FractalTreeColor(length*0.5, level-1)
        rt(60) # Right turn 60 degrees.
        penup()
        bk(length) # Backward.
        pendown()

>>> FractalTreeColor(200 , 10)

图 1.15 在 IDLE shell 中调用函数之前先运行模块。绘制分叉树的程序。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_36_0.png)

图 1.16 一棵彩色分叉树。

图 1.17 列出了 Python 代码，分形在图 1.18 的 Python 海龟图形窗口中绘制。

# 西尔宾斯基三角形 - 将文件另存为 Sierpinski.py。
# 运行模块 (或按 F5)。
# 在 Python shell 中，输入 >>> Sierpinski(400 , 5)。
from turtle import *
def Sierpinski(length, level):
    speed(0) # Fastest speed.
    if level==0:
        return
    begin_fill() # Fill shape.
    color("red")
    for i in range(3):
        Sierpinski(length/2,level-1)
        fd(length)
        lt(120) # Left turn 120 degrees.
    end_fill()

>>> Sierpinski(400 , 5)

图 1.17 在 IDLE shell 中调用函数之前先运行模块。绘制红色西尔宾斯基三角形的程序。注意，要得到第 4 阶，需要在此程序的控制台窗口中输入 Sierpinski(200, 5)。

### Python 海龟图形

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_37_0.png)

图 1.18 西尔宾斯基三角形分形。

分形将在本书后面章节中更详细地讨论。

### 练习

- 1.1 使用 IDLE Shell 将 Python 作为强大的计算器，计算：
  - (a) 2 x (3 - 4 x (5 - 8));
  - (b) e^(sin(30°));
  - (c) floor(π) - ceil(e);
  - (d) 3602879701896397 / 2^52，作为浮点数；
  - (e) 1/5 - 1/7 - 1/3，作为分数。

- 1.2 列表：
  - (a) 构建一个从 4 到 400 的偶数整数列表。
  - (b) 构建一个形式为 [-9, -5, -1, ..., 195, 199] 的列表。
  - (c) 给定列表 A = [[1,2,3],[4,5,6],[7,8,9]]，如何访问第二个列表中的第三个元素？
  - (d) 给定列表 a = [10,3,4,7.8,2,5,3,4,12]，使用 sum 和 len 函数确定该列表的平均值。

### 1.3 简单 Python 编程：

- (a) 编写一个将华氏度转换为摄氏度的函数。
- (b) 编写一个 Python 程序，对小于等于某个自然数 n 的素数子集求和。
- (c) 编写一个交互式 Python 程序来玩“猜数字”游戏。计算机应在 1 到 20 之间随机选取一个整数，用户（玩家）需要在六次尝试内猜出该数字。程序应告知玩家猜测的数字是太高还是太低。读者需要 random 模块中的 randint 函数，示例和语法可在互联网上找到。
- (d) 考虑勾股数，即正整数 a、b、c，使得 a^2 + b^2 = c^2。假设 c 由 c = b + n 定义，其中 n 也是整数。编写一个 Python 程序，对于给定的 n 值，找出所有这样的三元组，其中 a 和 b 均小于或等于某个最大值 m。对于 n = 1，找出所有满足 1 <= a <= 100 和 1 <= b <= 100 的三元组。对于 n = 3，找出所有满足 1 <= a <= 200 和 1 <= b <= 200 的三元组。
- (e) 编写一个程序，从输入句子中输出长度大于给定数字 n 的单词列表。例如，单词 apple 的长度为五。

### 1.4 使用 turtle 模块绘制分形：

- (a) 修改康托尔集程序，绘制康托尔分形的一个变体，在每个阶段去除两个中间线段，每个长度为五分之一。因此，第一阶将有三条线段，每条长度为五分之一；第二阶将有九条线段，每条长度为 1/25。
- (b) 修改科赫曲线 Python 程序，绘制科赫正方形曲线，其中每个线段被替换为 5 个线段，每个长度为前一段长度的三分之一。
- (c) 将绘制分叉树的程序修改为三叉树，在构造的每个阶段形成三个分支。
- (d) 修改 sierpinski.py Python 程序以构建西尔宾斯基正方形分形，在每个阶段去除中心正方形，长度比例减小为三分之一。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_1.html。





### 进一步阅读

- [1] Ceder, N. (2018). *Python 快速指南*. Manning Publications, 纽约.
- [2] Farrell, P.A. (2015). *用 Python 黑客数学课：通过计算机编程探索数学*. CreateSpace 独立出版平台.
- [3] Ledger, L.J. (2022). *Python 编程入门*. 独立出版.
- [4] Mathes, E. (2019). *Python 编程快速上手：实战项目式编程入门 第2版*. No Starch Press.
- [5] Ozoemena, S. (2021). *Python 初学者指南：7 天零编程基础学习 Python 编程*. 独立出版.
- [6] Shovic, J.C. 和 Simpson, A. (2021). *Python 全能入门 For Dummies（For Dummies（计算机/技术））第2版*. For Dummies.
- [7] Vashishtha, T. (2021). *我的 Python 海龟*. 独立出版.
- [8] Venkitachalam, M. (2023). *Python 游乐场 第2版*. No Starch Press.

## Taylor & Francis

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_40_0.png)

Taylor & Francis Group

http://taylorandfrancis.com

## Anaconda、Spyder 以及 NumPy、Matplotlib 和 SymPy 库

Anaconda 个人版目前是世界上最流行的 Python 发行平台。要下载适用于 Windows、Mac 或 Linux 的 Anaconda，请使用此 URL：https://www.anaconda.com/products/individual.

Anaconda Navigator 是一个图形用户界面（GUI），用户可以从中启动应用程序。图 2.1 显示了 Anaconda GUI，其中显示的应用程序包括 JupyterLab、jupyter Notebook、IPython Qt Console、Spyder、Glueviz、Orange 3 和 RStudio。在本书中，我们将仅使用 Spyder 和 jupyter Notebook。JupyterLab 是下一代用户界面，最终将取代 jupyter Notebook；Qt Console 是一个非常轻量的应用程序，外观类似终端；Glueviz 是一个用于探索相关数据集内部及之间关系的界面；Orange 3 是一个数据可视化和数据分析工具箱，而 RStudio 是统计软件包 R 的集成开发环境（IDE）。

要启动 Spyder，只需单击图 2.1 中所示的 Launch 按钮。图 2.2 显示了 Spyder 的集成开发环境（IDE）。Spyder 是 "Scientific PYthon Development Environment" 的缩写。编辑器窗口（左侧）用于编写代码（程序）并保存到文件。IPython 控制台窗口（右下角）是用户可以使用 Python 作为强大绘图计算器的地方。命令提示符 "In [1]:" 表示控制台正在等待您输入命令。变量资源管理器/帮助/图表/文件窗口（右上角）可以显示有关变量或文件的详细帮助，调试时非常有用，您的图表也将在此显示。随时，用户可以通过单击窗口右上角的三个水平条来取消停靠任何窗口。您还可以在 Spyder 中设置首选项，例如字体大小和样式，并可以选择以深色模式或浅色模式工作。本书中我使用了浅色模式。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_42_0.png)

图 2.1 Anaconda 用户界面。本文中我们将仅使用 Spyder 和 jupyter Notebook。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_42_1.png)

图 2.2 浅色模式下的 Spyder 集成开发环境（IDE）。熟悉 MATLAB 的读者会在此看到相似之处。

### 目标与宗旨：

- 使用 Anaconda 进行 Python 编程。
- 介绍数值 Python 包 NumPy（或 numpy）。
- 介绍 MatPlotLib（或 matplotlib）绘图包。
- 介绍使用 SymPy（或 sympy）进行符号计算。

本章结束时，读者应能够

- 安装 Anaconda 并启动 Spyder 和 jupyter Notebook；
- 操作列表、数组、向量、矩阵和张量；
- 绘制简单曲线并添加注释；
- 执行简单的符号计算。

### 2.1 NumPy 教程介绍

NumPy 是一个允许 Python 使用列表、数组、向量、矩阵和张量进行计算的库。回顾一下，列表在第 1 章中已介绍。有关更多详细信息，读者可参阅 [1] 和以下 URL：

https://docs.scipy.org/doc/numpy/reference/.

#### 2.1.1 教程一：NumPy 和数组简介（30 分钟）

读者应复制控制台窗口中提示符 In [n]: 之后的命令（参见图 2.2）。无需复制注释，它们旨在帮助您。鼓励读者自行编写示例，以充分理解下面的命令行。重要说明列在命令行列表下方。

| Python 命令行 | 注释 |
|---|---|
| In [1]: import numpy as np | # 将 numpy 导入 np 命名空间。 |
| In [2]: A = np.arange(5) | # 一个数组，A=[0 1 2 3 4 ]。 |
| In [3]: print(A) | # 打印数组。注意，没有逗号。 |
| In [4]: A.tolist() | # 将数组转换为列表。 |
| In [5]: print(Out[4]) | # 您可以使用之前的输出。 |
| In [6]: u = np.array([1 , 2 , 3]) | # 一个 3D 向量和一阶张量。 |
| In [7]: v = np.array([4 , 5 , 6]) | # 一个 3D 向量。 |
| In [8]: np.dot(u , v) | # 两个向量的点积。 |
| In [9]: np.cross(u , v) | # 两个向量的叉积。 |

```
In [10]: B = np.array([[1,1],[0,1]])    # A 2D array, rank 2 tensor.
In [11]: C = np.array([[2,0],[3,4]])    # A 2D array.
In [12]: B * C                          # Elementwise product.
In [13]: np.dot(B , C)                  # Matrix product.
In [14]: D=np.arange(9).reshape(3,3)    # A 2D array.
In [15]: D.sum(axis = 0)              # Sum columns. vectorized computation.
In [16]: D.max(axis = 0)              # The maximum of each column.
In [17]: D.min(axis = 1)              # The minimum of each row.
In [18]: D.cumsum(axis = 1)           # Cumulative sum of each row.
In [19]: type(D)                      # numpy.ndarray
In [20]: D.ndim                       # The tensor rank of D is 2.
In [21]: E = np.zeros((3 , 3))        # Creates a 3x3 array of zeros.
In [22]: np.ones((3 , 3))             # Creates a 3x3 array of ones.
In [23]: np.full((3 , 3) , 7)         # Creates a 3x3 array of 7s.
In [24]: I = np.eye(3)                # Creates a 3x3 identity matrix.
In [25]: M=np.arange(12).reshape(3,4) # A 3x4 array.
In [26]: M[1 , 3]                     # The element in row 2 column 4.
In [27]: M[: , 1]                     # Column 2, array([1,5,9]).
In [28]: N = M[ 2 , 1 : 3]            # Slice to get subarray.
In [29]: print(N)                     # First 2 rows, and cols 2 and 3.
In [30]: quit                         # Restart the kernel.
```

### 重要说明：

- NumPy 库（或模块）使用别名 np 调用。这样做的简单原因是所有 Python 程序员都使用此别名。
- Python 使用基于零的索引。
- 在 Python 中，列表中的元素由逗号分隔。
- 在 Python 中，数组中的元素由空格分隔。
- 自行编写示例以更好地理解切片的工作原理。在向量化程序时也会使用切片（参见第 12 章）。
- 命令 ndim 用于查找数组的张量秩。张量将在本书后面部分详细说明（参见用于机器学习和深度学习的 TensorFlow）。
- 与 IDLE 一样，用户可以使用上下箭头键返回以前输入的命令行。

**NumPy 中的向量化操作。** NumPy 数组中只有一种数据类型，这允许进行向量化。就读者而言，程序中可能占用大量内存的 for 循环可以替换为向量化形式。举个简单的例子，考虑数字列表 $a = [1, 2, 3, ..., 100]$，假设我们希望计算 $\sum_{i=1}^{100} (a_i^2 + 1)$。那么，使用 for 循环时，代码将如下：

```
sum = 0
a= [i for i in range(101)]
for j in range(101):
    sum += a[j]**2 + 1
print(sum)
```

等效的向量化形式是：

```
import numpy as np
a=np.arange(101)
print("The sum is" , np.sum(a**2+1))
```

第 12 章列出了更多向量化程序示例。对于大型数据集，向量化可以使程序速度提高几个数量级。

### 2.2 Matplotlib 教程介绍

Matplotlib 是 MATrix PLOTting LIBrary 的缩写，是一个用于在 Python 中创建动画、静态以及最近交互式可视化的全面库。有关更多信息，读者可参阅以下 URL：

https://matplotlib.org/

#### 2.2.1 教程二：使用 Spyder 编辑器窗口绘制简单图表（30 分钟）

只需将命令复制到编辑器窗口，并像保存任何 Windows 文档一样保存文件。要运行文件，请单击选项卡栏中的绿色播放按钮（或按 F5）。图表将出现在 IDE 右上角的图表窗口中。

### 重要说明：

- matplotlib.pyplot 库（或模块）始终使用别名 plt 调用。
- 函数 np.linspace 创建一个域值向量。





- LaTeX 用于获取 $y = x^2$ 标题。LaTeX 将在下一章中讨论。
- 你可以使用 savefig 函数中的 dpi 来更改图形的分辨率（dpi=每英寸点数（像素））。参见示例 2.2.1.1。
- 始终使用 plt.show() 来显示你的图表。

#### 示例 2.2.1.1. 绘制曲线 $y = x^2$。参见 plot1.py。

```python
# Save file as plot1.py.
import numpy as np
import matplotlib.pyplot as plt
x = np.linspace(-2, 2, 100)
y = x**2
plt.xlabel("x")
plt.title("y=x**2")
plt.savefig("Parabola.png", dpi = 400)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_46_0.png)

#### 示例 2.2.1.2. 绘制由 $y(t) = 0.7\sin(t+1)\sin(5t)$ 和 $x(t) = 0.7\cos(t+1)\sin(5t)$ 给出的参数曲线。参见 plot2.py。

```python
# Save file as plot2.py.
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(0, 2*np.pi, 1000)
x = 0.7 * np.cos(t+1)*np.sin(5*t)
y = 0.7 * np.sin(t+1)*np.sin(5*t)
plt.xlabel("x(t)")
plt.title("Parametric Plot")
plt.plot(x, y, color = "red")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_46_1.png)

#### 示例 2.2.1.3. 在同一网格图上绘制曲线 $c = 1+\cos(2\pi t)$ 和 $s = 1+\sin(2\pi t)$。注意 savefig 用于将图表保存到你的计算机上。文件将出现在与 plot3.py 相同的文件夹中。参见 plot3.py。

**子图。** 下一个示例说明如何获得子图。subplot 命令的语法是 subplot(m, n, i)，其中 m 是行数，n 是列数，i 是图号。在示例 2.2.1.4 中，子图中有两行一列。

```python
# Save as plot3.py.
# Voltage-Time Plot.
import numpy as np
import matplotlib.pyplot as plt
t = np.arange(0., 2., 0.01)
c = 1 + np.cos(2 * np.pi * t)
s = 1 + np.sin(2 * np.pi * t)
p = plt.plot(t, c, t, s, c, "b--")
p[0].set_label("Time (s)")
p[1].set_label("Voltage (mV)")
plt.title("Voltage-Time Plot")
plt.xlabel("Time (s)")
plt.ylabel("Voltage (mV)")
plt.savefig("Voltage-Time Plot.png")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_47_0.png)

#### 示例 2.2.1.4. 使用 subplot 函数绘制阻尼和非阻尼摆的解。

```python
# Save as plot4.py.
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import pyplot as plt

def f(t):
    s1 = np.exp(-t) * np.cos(2 * np.pi * t)
    s2 = np.cos(2 * np.pi * t)
    return s1, s2

t1 = np.arange(0., 5, 0.1)
plt.figure(1)
plt.subplot(211) # subplot(num rows, num cols, fig num)
plt.plot(t1, f(t1), "bo", t1, f(t1), "k--", label="damping")
plt.legend()
plt.title("Time (s)")
plt.ylabel("Amplitude (cm)")
plt.subplot(212)
plt.plot(t1, f(t1)[1], "r-", label="undamped")
plt.legend()
plt.title("Damped Pendulum")
plt.ylabel("Amplitude (cm)")
plt.xlabel("Time (s)")
plt.subplots_adjust(hspace = 0.8)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_47_1.png)

#### 示例 2.2.1.5. 从 Excel 电子表格加载数据。绘制电压对电流的图表，并确定数据的最佳拟合多项式（20 次）。参见 plot5.py。

Excel 电子表格 Kam_Data_nA.xlsx 必须与 Python 文件 plot5.py 在同一文件夹中。Pandas 是一个用于 Python 的快速、强大、灵活且易于使用的开源数据分析和处理工具。xs 值取自标题为 Volt 的列，ys 值取自标题为 nAJ 的列，均来自 Excel 电子表格。使用 numpy 库中的 polyfit 函数来寻找多项式（在此例中为 20 次）。运行程序时将打印最佳拟合多项式。鼓励读者将多项式和数据点绘制在同一图表上，以查看多项式拟合数据的程度。数据文件可以通过本书的 GitHub 仓库下载。

```python
# Save as plot5.py
# The data file Kam_Data_nA.xlsx must be in the same directory.
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
df = pd.read_excel("Kam_Data_nA.xlsx", sheet_name="Sheet1")
x = df.values
y = df["nAJ"]
xp = np.polyfit(x, y, 20)
# Fit a polynomial of degree 20.
yp = np.polyval(xp, x)
print("polynomial = ", xp)
print("RMS error = %10.6e" % np.sqrt(3001))
plt.xlabel("Voltage V", fontsize = 15)
plt.ylabel("Current mA", fontsize = 15)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_48_0.png)

### 2.3 SymPy 教程简介

SymPy 是一个计算机代数系统，也是一个完全用 Python 编写的用于符号数学的 Python 库。有关更多信息，请参见 [3] 和 sympy 帮助页面：

https://docs.sympy.org/latest/index.html。

#### 2.3.1 教程三：SymPy 简介（30 分钟）

读者应复制控制台窗口中提示符 In [n]: 后面的命令（参见图 2.2）。无需复制注释；它们旨在帮助你。

| Python 命令行 | 注释 |
|---|---|
| In[1]: from sympy import * | # 导入所有函数。 |
| In[2]: n , x , y = symbols("n x y") | # 声明 n, x, y 为符号。 |
| In[3]: factor(x**2 - y**2) | # 因式分解。 |
| In[4]: solve(x**2 - 4 * x - 3 , x) | # 求解代数方程。 |
| In[5]: apart(1 / ((x+2) * (x+1))) | # 部分分式分解。 |
| In[6]: trigsimp(cos(x) - cos(x)**3) | # 简化三角表达式。 |
| In[7]: limit(x / sin(x) , x , 0) | # 极限。 |
| In[8]: diff(x**2 - 7 * x + 8 , x) | # 微分。 |
| In[9]: diff(5 * x**7 , x , 3) | # 第三阶导数。 |
| In[10]: diff(3*x**x+4*y**7,x,2,y,1) | # 偏微分。 |
| In[11]: (exp(x)*cos(x)).series(x,0,10) | # 泰勒级数展开。 |
| In[12]: integrate(x**4 , x) | # 不定积分。 |
| In[13]: integrate(x**4 , (x,1,3)) | # 定积分。 |
| In[14]: integrate(1 / x**2, (x,1,oo)) | # 广义积分。 |
| In[15]: summation(1/n**2,(n,1,oo)) | # 无穷求和。 |
| In[16]: solve([x-y,2*t+5],[x,y]) | # 线性联立方程。 |
| In[17]: solve([x-y,x**2+y**2-1],[x,y]) | # 非线性联立方程。 |
| In[18]: N(pi , 500) | # pi 的 500 位小数。 |
| In[19]: A = Matrix([[-1,-1],[2,3]]) | # 一个 2x2 矩阵。 |
| In[20]: B = Matrix([(0,2),(3,3)]) | # 一个矩阵。 |
| In[21]: 2 * A + 3 * B | # 矩阵代数。 |
| In[22]: A * B | # 矩阵乘法。 |
| In[23]: A.row(0) | # 访问 A 的第 1 行。 |
| In[24]: A.col(1) | # 访问 A 的第 2 列。 |
| In[25]: A[0 , 1] | # 第 1 行第 2 列的元素。 |
| In[26]: A.T | # 转置矩阵。 |
| In[27]: A.inv() | # 逆矩阵（如果存在）。 |
| In[28]: A.det() | # 行列式。 |
| In[29]: zeros(5,5) | # 一个 5x5 的零矩阵。 |
| In[30]: ones(1 , 5) | # 一个 1x5 的全一矩阵。 |
| In[31]: eye(10) | # 10x10 单位矩阵。 |
| In[32]: M = Matrix([[-1,-1],[2,4]]) | # 一个 2x2 矩阵。 |
| In[33]: M.eigenvals() | # M 的特征值为 {2: 1, 3: 1}。 |
| In[34]: z1 , z2 = 3 + 1j , 5 - 4j | # 复数。参见下方注释。 |
| In[35]: 2 * z1 + z1 * z2 | # 复数代数。 |
| In[36]: abs(z1) | # 模。 |
| In[37]: re(z1) , im(z1) | # 实部和虚部。 |
| In[38]: arg(z1) | # 辐角。 |
| In[39]: exp(1j*z1).expand(complex=True) | # 表示为 x+yj 形式。 |
| In[40]: quit | # 重启内核。 |

#### 重要说明：

- 使用 sympy 时，惯例是加载所有函数。
- 有关微积分（微分和积分）以及线性代数和矩阵的更多信息，读者可参见本章末尾的书籍，分别参见 [2] 和 [4]。
- 矩阵 M 的特征值形式为 {2: 1, 3: 1}，这意味着特征值 2 的重数为 1，特征值 3 的重数为 1。特征值可用于确定固定点（离散系统）和临界点（连续系统）的稳定性。





- 在 sympy 中，$j = \sqrt{-1}$。关于复数和一般纯数学的介绍，读者请参阅 [5]。
- 符号计算正在迅速成为这个时代最重要和最具定义性的技术之一。

### 练习

#### 2.1 使用命令 `A = np.arange(100).reshape(10, 10)`，创建一个 $10 \times 10$ 数组。

- (a) 确定 A 中每一行的和。非向量化程序会是什么样子？
- (b) 找出 A 中每一行的最大值。
- (c) 找出 A 中各列的累积和。
- (d) 确定 A 中第 10 行第 5 列的元素。
- (e) 创建一个秩为 3 的张量，即你选择的一个 $2 \times 2 \times 2$ 数组。可以将其视为两个 $2 \times 2$ 数组。张量将在本书后面部分详细讨论。

#### 2.2 使用 matplotlib 绘制以下函数：

- (a) $y = x^2 - 3x - 18$；
- (b) $y = \cos(2x)$；
- (c) $y = \sin^2(x)$；
- (d) $y = 4x^3 - 3x^4$；
- (e) $y = \cosh(x)$。

#### 2.3 使用 sympy：

- (a) 因式分解 $x^3 - y^3$；
- (b) 求解 $x^2 - 7x - 30 = 0$；
- (c) 将 $\frac{2x}{(x-1)(x+2)(x-5)}$ 拆分为部分分式；
- (d) 化简 $\sin^4(x) - 2 \cos^2(x) \sin^2(x) + \cos^4(x)$；
- (e) 展开 $(y + x - 3) (x^2 - y + 4)$。

#### 2.4 使用 sympy 确定：

- (a) $\lim_{n \to \infty} (1 + \frac{1}{n})^n$；
- (b) $\frac{d}{dx} (3x^4 - 6x^3)$；
- (c) \(\frac{d^n}{dx^n} (3x^4 - 6x^3)\);
- (d) \(\int_{x=0}^1 x^2 - 2x - 3 dx\);
- (e) 关于 \(x = 1\) 的 \(e^x \sin(x)\) 泰勒级数的前 10 项。

#### 2.5 使用 sympy：

- (a) 求和 \(\sum_{n=1}^\infty \frac{1}{n}\);
- (b) 求解联立方程，\(x - y = 2\) 和 \(x + y = 1\);
- (c) 求解联立方程，\(x^2 - y = 2\) 和 \(x + y = 1\);
- (d) 求等差级数和，\(\sum_{n=1}^{20} 2 + 3(n - 1)\);
- (e) 求等比级数和，\(\sum_{n=1}^{20} 2 \times 3^n\)。

#### 2.6 已知：

\(A = \begin{pmatrix} -1 & 2 & 4 \\ 0 & 3 & 2 \\ 1 & 4 & 6 \end{pmatrix}, \quad B = \begin{pmatrix} 1 & -1 & 1 \\ 2 & 0 & -1 \\ 1 & -1 & 1 \end{pmatrix},\)

求：

- (a) \(3A - 5B\);
- (b) \(A \times B\);
- (c) \(A\) 的逆矩阵（如果存在）;
- (d) \(A^8$ 的第一列;
- (e) \(B$ 的特征值。

#### 2.7 给定复数 \(z_1 = 1 - 4j\)、\(z_2 = 5 + 6j\)，其中 \(j = \sqrt{-1}\)，确定：

- (a) \(3z_1 - 5z_2\);
- (b) 绝对值，\(|z_1 z_2|\);
- (c) \(z_1 e^{z_2}$，形式为 \(x + jy\);
- (d) \(\sin(z_1)$，形式为 \(x + jy\);
- (e) \(z_2$ 的极坐标形式。

练习的解答可在此处找到：

### 进一步阅读

- [1] Johansson, R. (2018). 《数值 Python：基于 NumPy、SciPy 和 Matplotlib 的科学计算与数据科学应用》. Apress（第 2 版）。
- [2] Ryan, M. (2016). 《傻瓜书：微积分》第 2 版. For Dummies.
- [3] Sandona, D. (2021). 《使用 Python 和 SymPy 进行符号计算》. 独立出版.
- [4] Sterling, M.J. (2009). 《傻瓜书：线性代数》. For Dummies.
- [5] Warner, S. (2018). 《初学者的纯数学：逻辑、集合论、抽象代数、数论、实分析、拓扑学、复分析和线性代数的严谨介绍》. Amazon.

## Jupyter Notebooks 和 Google Colab

Jupyter Notebooks 是基于 Web 的交互式平台，用于通过 Anaconda 启动的 Python 编程。Notebook 是人类可读的文档，包含富文本（Markdown）和可执行代码。当你打开一个 Notebook 时，会自动启动关联的内核，使你能够使用 Python 进行计算。有关 Jupyter Notebooks 的更深入介绍，请参见 [3]。Google Colab Notebooks 是由 Google 托管的 Jupyter Notebooks。要在 Google Colab 中运行 Jupyter Notebook，你必须拥有一个 Google 账户。这意味着你可以在不在计算机上安装任何软件的情况下执行 Python 程序。

### 目标与宗旨：

- 使用 Jupyter Notebooks 编写 Python 代码。
- 使用 Google Colab 进行云计算。
- 将 Notebook 保存在计算机上并通过 GitHub 保存。

本章结束时，读者应该能够：

- 在 Jupyter Notebooks 中运行 Python 代码；
- 在 Markdown 单元格中插入文本、HTML 代码、图形和 LaTeX 方程；
- 创建动画和交互式图表；
- 创建用于在 Web 上发布的 HTML 页面。

### 3.1 Jupyter Notebooks、单元格、代码和 Markdown

要加载 Jupyter Notebook，只需通过 Anaconda 点击 Launch（参见图 2.1）。图 3.1 显示启动 Jupyter Notebook 时打开的页面。点击 New，然后选择 Python 3 以打开一个新 Notebook。图 3.2 显示一个空白 Notebook。带箭头的方框指示用户如何保存文件、更改文件名、运行

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_54_0.png)

图 3.1 从 Anaconda 启动 Jupyter Notebook 后打开的页面。

单元格（也可以在单元格窗口中按 SHIFT + ENTER），中断内核并在 Code 和 Markdown 之间切换。可以将文件保存为多种格式，包括 Jupyter Notebook（_filename.ipynb_）、Python 文件（_filename.py_）或 HTML（_filename.html_）。如果以 HTML 格式保存文件，则可以将文件发布到 Web 上。

#### 示例 3.1.1. 插入文本和图形。

图 3.3 向读者展示如何插入标题以及从本地计算机文件导入图形。在第一个单元格中输入 # Inserting Titles，在单元格中按 SHIFT + ENTER（或点击 Run 按钮），标题将出现在 Jupyter Notebook 中。要编辑

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_54_1.png)

图 3.2 一个空白、无标题的 Jupyter Notebook。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_55_0.png)

图 3.3 使用 Markdown 单元格插入标题和图形。确保图形与 Jupyter Notebook 在同一文件夹中。

单元格，只需双击该单元格。在第二个单元格中有一些用于显示图形的 HTML 代码。要从本地计算机将图形导入 Notebook，可以使用 HTML 代码，确保图形文件与保存 ipynb Notebook 的文件夹在同一位置。顺便说一句，这些单元格让读者有机会学习一些用于编写网页的基本 HTML。

#### 示例 3.1.2. 使用 LaTeX 插入方程并解析求解一阶和二阶常微分方程（ODE）。

图 3.4 在第一个单元格中显示 LaTeX 命令。第二个单元格显示求解一阶微分方程（ODE）的 Python 代码，第三个单元格列出求解二阶 ODE 的代码。术语 dx/dt 是一阶的，读作 x 相对于 t 的变化率。读者会熟悉速度（或速率），即距离相对于时间的变化率。术语 d^2x/dt^2 是二阶的，读者同样会熟悉加速度，即速度相对于时间的变化率，或者距离相对于时间的二阶变化率。求解微分方程所用的数学方法超出了本书的范围。我们只是使用 Python 来求解它们。对于有兴趣了解求解微分方程方法的读者，我推荐 Schaum's Differential Equations 书籍 [1]。使用 Python，第一个 ODE 的解为：

```
\frac{dx}{dt} + x = 1,
```

是

```
x(t) = C1e^{-t} + 1,
```

其中 C1 是一个常数。第二阶 ODE 的解为：

```
\frac{d^2y}{dt^2} + \frac{dy}{dt} + y = e^t,
```

#### 求解一阶和二阶 ODE

```
Solve the 1st order ODE:
$\frac{dx}{dt}+x=1$
Solve the 2nd order ODE:
$\frac{d^2y}{dt^2}+\frac{dy}{dt}+y=e^t$

Solve the 1st order ODE:
\(\frac{dx}{dt} + x = 1\)
Solve the 2nd order ODE:
\(\frac{d^2y}{dt^2} + \frac{dy}{dt} + y = e^t\)
```

```
# Solve the 1st order ODE.
from sympy import *
t = symbols('t')
x = symbols('x', cls = Function)
ODE1 = Eq(x(t).diff(t) , 1 - x(t)) # dx/dt=1-x.
sol1 = dsolve(ODE1 , x(t))
print(sol1)
```

Eq(x(t), C1*exp(-t) + 1)

```
# Solve the 2nd order ODE.
y = symbols('y', cls = Function)
ODE2 = Eq(y(t).diff(t,t) + y(t).diff(t) + y(t), exp(t))
sol2 = dsolve(ODE2 , y(t))
print(sol2)
```

Eq(y(t), (C1*sin(sqrt(3)*t/2) + C2*cos(sqrt(3)*t/2))*exp(-t/2) + exp(t)/3)

图 3.4 使用 LaTeX 和 Markdown 插入方程（顶部单元格）。标记为 In [1]: 和 In [2]: 的单元格是使用 Python 解析求解简单 ODE 的代码单元格。

是

\(y(t) = C1 \sin \left(\frac{\sqrt{3}t}{2}\right) + C2 \cos \left(\frac{\sqrt{3}t}{2}\right) e^{-\frac{t}{2}} + \frac{e^t}{3}\)

其中 C1 和 C2 是常数。

在书的第二部分中，将在建模现实世界系统时讨论更多微分方程。不幸的是，其中许多系统没有优美的解析解，必须采用数值方法才能取得任何进展。

LaTeX 是一种用于高质量排版的文档准备系统。我建议通过 Overleaf（一个在线 LaTeX 编辑器）学习 LaTeX：

https://www.overleaf.com.

使用 Overleaf 需要注册，但无需安装。有数百个 LaTeX 模板，例如，作业、简历、求职信、期刊论文、信件、演示文稿和论文。表 3.1 列出了一些常用的 LaTeX 符号



### 表 3.1 Jupyter Notebooks 常用 LaTeX 符号表。

| 希腊字母 | LaTeX | 数学 | LaTeX |
|---|---|---|---|
| \(\alpha\) | \alpha | \(\frac{df}{dt}\) | \frac{df}{dt} |
| \(\beta\) | \beta | \(\dot{x}\) | \dot{x} |
| \(\gamma, \Gamma\) | \gamma, \Gamma | \(\ddot{x}\) | \ddot{x} |
| \(\delta\) | \delta | \(\sin(x)\) | \sin(x) |
| \(\epsilon\) | \epsilon | \(\cos(x)\) | \cos(x) |
| \(\theta\) | \theta | \(\le\) | \leq |
| \(\lambda, \Lambda\) | \lambda, \Lambda | \(\ge\) | \geq |
| \(\mu\) | \mu | \(x^2\) | x^2 |
| \(\sigma, \Sigma\) | \sigma, \Sigma | \(\in\) | \in |
| \(\tau\) | \tau | \(\pm\) | \pm |
| \(\phi\) | \phi | \(\rightarrow\) | \rightarrow |
| \(\omega, \Omega\) | \omega, \Omega | \(\int\) | \int |

在 Jupyter Notebooks 中。在 LaTeX 中，命令必须位于美元符号之间。如需更全面的列表，读者可参考：

https://oeis.org/wiki/List_of_LaTeX_mathematical_symbols.

### 3.2 动画与交互式图表

下面的程序展示了如何使用 Jupyter Notebook 在 Python 中制作动画的示例，图 3.5 显示了输出。这为高中生和教师提供了极佳的资源。向左或向右移动滑块，可以显示当参数（在此例中为频率）变化时曲线如何变化。您可以以一次、循环或反射方式显示动画。反射选项在动态系统领域非常有用，因为它显示了当参数增加然后在连续循环中再次减少时会发生什么。许多现实世界系统都是周期性驱动的，因为我们生活在一个周期性的太阳系中，而最常见的解的形式是周期性的。本章末尾有练习，可让读者更多地练习制作动画。要编辑程序，只需编辑定义域、值域和 animate 函数。

#### 示例 3.2.1. 使用 Python 制作正弦曲线 \(y = \sin(\omega t)\) 的动画，当参数 \(\omega\) 在 \(0 \le \omega \le 5\) 之间变化时。

程序如下所示。

```
# Program_3a.ipynb: Animation of a Sine Curve.
# Run notebook in Google Colab.
import numpy as np
import matplotlib.pyplot as plt
from matplotlib import animation, rc
from IPython.display import HTML

# Set up figure.
fig, ax = plt.subplots()
plt.title("Animation of a Sine Wave")
plt.close()

# Set domain and range.
ax.set_xlim((0, 2 * np.pi))
ax.set_ylim((-1.2, 1.2))

# Set line width.
line, = ax.plot([], [], lw=2)

# Initialization function: plot the background of each frame.
def init():
    line.set_data([], [])
    return (line,)

# Animation function. This is called sequentially.
def animate(n):
    x = np.linspace(0, 2 * np.pi, 100)
    y = np.sin(0.05 * n * x)
    line.set_data(x, y)
    return (line,)

# Animate, interval sets the speed of animation.
anim = animation.FuncAnimation(fig, animate, init_func=init,
                               frames=101, interval=100, blit=True)

# Note: below is the part which makes it work on Colab.
rc('animation', html='jshtml')
anim
```

本章的最后一个程序列出了一个用于生成交互式图表的程序，这是 Python 中相对较新的功能。

#### 示例 3.2.2. 使用 Python 制作正弦曲线 y = A sin(Bt + C) + D 的交互式图表，当参数变化时：0 <= A <= 5，0 <= B <= 2π，0 <= C <= 2π，且 -3 <= D <= 3。

程序如下所示。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_59_0.png)

图 3.5 参数变化时曲线 $y = \sin(\omega t)$ 的动画，$0 \le \omega \le 5$。

```
# Program_3b.ipynb: Interactive plots with Python.
# Run notebook in Google Colab.
from __future__ import print_function
from ipywidgets import interact, interactive, fixed, interact_manual
import ipywidgets as widgets

%matplotlib inline
from ipywidgets import interactive
import matplotlib.pyplot as plt
import numpy as np
# Interactive plot showing amplitude, frequency, phase and vertical shift.
def f(A, B, C, D):
    plt.figure(2)
    t = np.linspace(-10, 10, num=1000)
    plt.plot(t, A * np.sin(B * (t + C)) + D)
    plt.ylim(-8, 8)
plt.show()
interactive_plot = interactive(f, A=(0, 5 , 0.2), B = (0, 2 * np.pi), \\
C = (0, 2 * np.pi), D = (-3, 3, 0.5))
output = interactive_plot.children[-1]
output.layout.height = "350px"
interactive_plot
```

图 3.6 显示了输出。在此例中，我们绘制曲线 \(y = A \sin(Bt+C) + D\)，其中 \(A\) 是振幅，\(B\) 是频率，\(C\) 是相位移，\(D\) 是垂直移动。参数 \(A\) 从 0 变化到 5，步长为 0.2。参数 \(B, C\) 从 0 变化到 \(2\pi\)，而 \(D\) 从 \(-3\) 变化到 3，步长为 0.5。

- A [滑块] 2.00
- B [滑块] 3.10
- C [滑块] 3.10
- D [滑块] 0.00

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_60_0.png)

图 3.6 \(y = A \sin(Bt + C) + D\) 的交互式图表。

### 3.3 Google Colab 和 GitHub

Google Colab（Colaboratory）允许用户在浏览器中编写和执行 Python 代码，无需任何配置，可免费访问图形处理单元（GPU）和张量处理单元（TPU），并可通过 GitHub 轻松共享文件。使用 Colab 必须拥有 Google 账户，您可以在此处创建 Google 账户：

https://support.google.com/accounts/.

要使用 Google Colab，请点击链接：

https://colab.research.google.com/.

当您首次点击上述 Google Colab URL 时，将打开一个实时 Jupyter Notebook，如图 3.7 所示。

图 3.8 显示了登录 Google 账户后的网页。只需点击“新建笔记本”即可打开 Jupyter Notebook。图 3.9 显示了新的 Jupyter Notebook。有多种保存笔记本的选项。点击“文件”可在 Drive 中保存副本或在 GitHub 中保存副本。您也可以通过“文件”并下载为 .ipynb 或 .py。要注册 GitHub（世界构建软件的地方），请点击此处：

https://github.com.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_61_0.png)

图 3.7 点击 Google Colab 链接后打开的网页。该网页是一个带有活动单元格的实时 Jupyter Notebook。向下滚动页面以查看一些精彩示例。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_62_0.png)

图 3.8 登录 Google Colab 以获取此网页。打开之前的笔记本或点击“新建笔记本”。

2021 年 11 月，GitHub 报告称拥有超过 7300 万开发者和超过 2 亿个仓库，使其成为世界上最大的源代码托管平台。它通常用于托管开源项目。就读者而言，它允许您与合作伙伴协作处理 Python 代码。如需 GitHub 的温和入门指南，读者可参考 [2]。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_62_1.png)

图 3.9 通过 Google Colab 打开的 Jupyter Notebook。用户现在可以通过连接到托管运行时来执行云计算。

### 练习

- 3.1 使用 Python 求解以下微分方程：
  - (a) dy/dx = -y/x。
  - (b) dy/dx = x^2/y。
  - (c) dy/dx + x^2 = 1。
  - (d) dy/dt + x = sin(t)。
  - (e) d^2y/dt^2 + 5 dy/dt + 6y = 10 sin(t)。

- 3.2 使用 Python 制作曲线 y = x^3 + bx + 1 的动画，其中 -4 <= b <= 2。

- 3.3 制作由 x(t) = cos(t), y(t) = sin(t) 定义的参数曲线的动画，n 从 n = 0 到 n = 4，当 0 <= t <= 2pi。

- 3.4 使用 Python 生成 y = Ae^{Bx} + C 的交互式图表，其中 -2 <= A <= 2，-1 <= B <= 1，且 -3 <= C <= 3。

- 3.5 使用 Python 生成 x(t) = A sin(Bt), y(t) = C cos(Dt) 的交互式参数图，其中 -2 <= A, C <= 2，0 <= B, D <= 2pi，且 0 <= t <= 8pi。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_1.html.

### 延伸阅读

- [1] Costa G.B. 和 Bronson R. (2014). 《微分方程》（SCHAUM），第 4 版。McGraw-Hill Education。
- [2] Guthals, S. 和 Haack, P. (2019). 《GitHub 傻瓜书》。For Dummies。
- [3] Driscoll, M. (2018). 《Jupyter Notebook 101》。Bowker。





## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Python for AS-Level (High School) 数学

全球高中生学习数学时使用的技术手段较少；然而，越来越多的国家现在将其纳入教学大纲。英国在2017年引入的新A-Level数学大纲也是如此；不幸的是，在该国，这仅扩展到图形计算器。本章向A-Level（高中）数学的学生和教师展示了如何使用Python来深入学习该学科，同时学习编程。作者今后将仅提及A-Level数学，因为本章内容取自英国大纲。A-Level数学的学生和教师在开始本章之前应阅读第2.2节和第2.3节。第3.2节展示了如何使用动画和交互式图表来获得更深入的理解。

关于数学理论，请参见[1]，如需访问数千道A-Level数学练习题，读者请参阅[2]。关于AS Level，请参见[3]。关于高中数学，请参见[5]和[6]。Conrad Wolfram为AI时代提供了一份教育蓝图，[7]，将数学作为一门计算学科。

### 目标与宗旨：

- 使用Python辅助学习AS-Level数学。

本章结束时，读者应能够

- 解决AS-Level大纲中的问题；
- 使用Python检查手写解答；
- 创建新问题以进行额外练习；
- 深入理解数学。

本章涵盖的主题包括：

### AS-Level数学主题

- 1. 指数与根式
- 2. 二次方程
- 3. 方程与不等式
- 4. 解析几何
- 5. 三角学
- 6. 多项式
- 7. 图像与变换
- 8. 二项式展开
- 9. 微分
- 10. 积分
- 11. 向量
- 12. 指数与对数
- 13. 数据收集
- 14. 数据处理
- 15. 概率
- 16. 二项分布
- 17. 假设检验
- 18. 运动学
- 19. 力与牛顿定律
- 20. 变加速度
- 21. 证明

### 4.1 AS-Level数学（第一部分）

历史上，在A-Level数学课程的第一年，学生学习AS-Level内容，第二年则进入A-Level内容。本节通过示例涵盖AS-Level大纲的内容。

#### 1. 指数与根式：

- (a) 求解x：8^x = 0.8。
- (b) 化简 (i) (2 + 2√2)(-√2 + 4); (ii) 6/√72; (iii) (1 + √3)^4。

```
from sympy import *
x = symbols("x")
solve(8**x - 0.8 , x)
simplify((2 + 2 * sqrt(2))*(-sqrt(2) + 4))
simplify(6 / (5 * sqrt(2)))
expand((1 + sqrt(3))**4)
```

解答：

- (a) x = -0.107039364962454; (b) (i) 4 + 6√2; (ii) 2√2/5; (iii) 16√3 + 28。

#### 2. 二次方程：求解二次方程：3x^2 - 4x - 5 = 0。

```
from sympy import *
x = symbols("x")
solve(3 * x**2 - 4 * x - 5 , x)
```

解答：

[\frac{2}{3} + \frac{\sqrt{79}}{3}, -\frac{\sqrt{79}}{3}].

#### 3. 联立方程与不等式：

- (a) 求解联立方程：2x + y = 4 和 x^2 - y = 4。
- (b) 求解不等式：x^2 - 4x + 1 >= x - 3。

```
from sympy import *
x , y = symbols("x y")
solve((2 * x + y - 4 , x**2 - y - 4) , x , y)
solve((x**2 - 4 * x + 1 >= x - 3) , x)
```

解答：

- (a) [(-4, 12], (2, 0)]; (b) {4 <= x /\ x < \infty} \/ \sqrt{x} <= 1 /\ -\infty < x}.

#### 4. 解析几何：在同一图上绘制圆 x^2 + y^2 - 2x - 2y - 23 = 0 和切线 4x - 3y - 26 = 0。参见图4.1。

```
import numpy as np
import matplotlib.pyplot as plt
# Set the dimensions of the figure.
fig = plt.figure(figsize = (6, 6))
x, y = np.mgrid[-6:8:100j, -6:8:100j]
z = x**2 + y**2 - 2 * x - 2 * y
# You can plot multiple contours if desired.
plt.contour(x, y, z, levels = [23])
x = np.linspace(2, 8, 100)
y = (4 * x - 26) / 3
plt.plot(x, y)
plt.xlabel("x")
plt.ylabel("y")
plt.show()
```

#### 5. 三角学：在同一图上绘制函数 y = 2sin(3t) 和 y = 3cos(2t - \pi)。参见图4.2。

```
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(-2 * np.pi, 2 * np.pi, 100)
# LaTeX code in labels.
plt.plot(t, 2 * np.sin(3 * t), label = "$2\sin(3t)$")
plt.plot(t, 3 * np.cos(2 * t - np.pi), label = "$3\cos(2t-\pi)$")
legend = plt.legend()
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_68_0.png)

图4.1 圆 \(x^2 + y^2 - 2x - 2y - 23 = 0\) 和切线 \(4x - 3y - 26 = 0\)。

#### 6. 多项式：

- (a) 因式分解：\(2x^4 - x^3 - 4x^2 - 5x - 12\)。
- (b) 展开：\((x^2 - x + 1)(x^3 - x^2 + x)\)。

```
from sympy import *
x = Symbol("x")
p1 = factor(2 * x**4 - x**3 - 4*x**2 - 5 * x - 12)
p2 = expand((x**2 - x + 1) * (x**3 - x^2 + x))
print(p1)
print(p2)
```

解答：

\(p1 = (2*x+3)((x**3-2*x**2+2x-4); p2 = x**5-2*x**4+4+3*x**3-2*x**2+2x.\)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_68_1.png)

图4.2 函数 \(y = 2 \sin(3t)\) 和 \(y = 3 \cos(2t - \pi)\)。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_69_0.png)

图4.3 函数 $y = 2\sin(3t)$ 和 $y = 3\cos(2t - \pi)$。

#### 7. 图像与变换：在同一图上绘制函数 $y_1 = 2sin(t)$ 和 $y_2 = 2 + 2sin(3t + \pi)$。参见图4.3。

```
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(-2 * np.pi, 2 * np.pi, 100)
plt.plot(t, np.sin(t), t, 2 + 2 * np.sin(3 * t + np.pi))
plt.xlabel("t")
plt.ylabel("$y_1, y_2$")
plt.show()
```

#### 8. 二项式展开：

- (a) 展开 $(1 - 2x)^6$。
- (b) 绘制 $B(n) = (1 + \frac{1}{n})^n$ 的图像。参见图4.4。

```
from sympy import expand, Symbol
import numpy as np
import matplotlib.pyplot as plt
x = Symbol("x")
p1 = expand((1 - 2 * x)**6)
print("(1 - 2 * x)**6 =", p1)
n = np.linspace(1, 100, 100)
plt.plot((1 + 1 / n)**n)
plt.xlabel("n")
plt.ylabel("B(n)")
plt.show()
```

解答：

- (a) $64 * x ** 6 - 192 * x ** 5 + 240 * x ** 4 - 160 * x ** 3 + 60 * x ** 2 - 12 * x + 1$。

#### 9. 微分：确定 $y = x^7 - 4x^5$ 的一阶和二阶导数。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_70_0.png)

```
from sympy import diff, Symbol
x = Symbol("x")
dy = diff(x**7 - 4 * x**5 , x)
print(dy)
d2y = diff(x**7 - 4 * x**5 , x , 2)
print(d2y)
```

解答：

$dy = 7 * x ** 6 - 20 * x ** 4; d2y = 2 * x ** 3 * (21 * x ** 2 - 40)$。

#### 10. 积分：

- (a) 积分 $I_1 = \int x^4 + 3x^3 - 8 dx$。
- (b) 积分 $I_2 = \int_{x=0}^{\pi} \sin(x) \cos(x) dx$。

```
from sympy import *
x = Symbol("x")
i1 = integrate(x**4 + 3 * x**3 - 8)
print("I_1 =", i1, "+ C")
i2 = integrate(sin(x) * cos(x), (x, 0, pi))
print("I_2 =", i2)
```

解答：

$(a) I_1 = x ** 5/5 + 3 * x ** 4/4 - 8 * x + c; (b) I_2 = 0$。

### 4.2 AS-Level数学（第二部分）

本节通过示例涵盖第一年AS-Level大纲的更多内容。

#### 11. 向量：已知 $\underline{u} = (1, 3)$ 和 $\underline{v} = (3, -5)$，确定

- (a) $\underline{w} = 2\underline{u} + 3\underline{v}$；
- (b) $\underline{u}$ 与 $\underline{v}$ 之间的距离。

```
from sympy import *
import numpy as np
u = np.array([1, 3])
v = np.array([3, -5])
w = 2 * u + 3 * v
print('w =', w)
print('v =', v)
d = np.linalg.norm(u - v)
print('norm(u-v) =', d)
```

解答：

(a) w = [11; -9]; (b) norm(u - v) = 8.246211251235321。

#### 12. 指数与对数：

- (a) 确定 e^10 和 log10(22026.4658)。
- (b) 求解方程 7^(x-3) = 4。

```
import numpy as np
from sympy import *
exp10 = np.exp(10)
print('exp(10) =', exp10)
log10 = np.log(22026.4658)
print('log(22026.4658) =', log10)
x = Symbol('x')
sol = solve(7**(x-3) - 4)
print("The solution to ", "7**(x-3)=4 is", sol)
```

解答：

(a) e^10 = 22026.465794806718, log(22026.4658) ≈ 10.0; (b) x = log(1372)/log(7)。

#### 13. 数据收集：

- (a) 从前25个自然数列表中选择10个随机数的列表。
- (b) 从前100个偶数自然数列表中选择10个随机数的列表。

```
import math, random, statistics
a = list(range(1, 26))
data1 = random.sample(a, 10)
print('d1 =', data1)
b = list(range(2, 102, 2))
data2 = random.sample(b, 10)
print('d2 =', data2)
```



解答：
(a) d1 = [22, 15, 21, 4, 5, 25, 9, 20, 19, 23]；(b) d2 = [88, 22, 10, 34, 100, 58, 56, 42, 48, 24]。

#### 14. 数据处理：确定数据集的均值、中位数、众数、方差和标准差，[43, 39, 41, 48, 49, 56, 55, 44, 44, 32, 20, 44, 44, 48, 2, 98]。

```
import statistics as stats
data1 = [43, 39, 41, 48, 49, 56, 55, 44, 44, 32, 20, 44, 44, 48, 2, 98]
mean_datal = stats.mean(data1)
print("mean_datal = ", mean_datal)
median_datal = stats.median(data1)
print("median_datal = ", median_datal)
mode_datal = stats.mode(data1)
print("mode_datal = ", mode_datal)
var_datal = stats.variance(data1)
print("var_datal = ", var_datal)
stdev_datal = stats.stdev(data1)
print("stdev_datal = ", stdev_datal)
```

解答：
均值 = 44.2；中位数 = 44；众数 = 44；方差 = 411.17；标准差 = 20.28。

#### 15. 概率：以下显示了对100名小学生进行的锻炼类型调查结果：65人跑步，48人游泳，60人骑自行车，40人既跑步又游泳，30人既游泳又骑自行车，35人既跑步又骑自行车，25人三项都做。绘制维恩图来表示这些数据。设A表示跑步的学生集合，B表示游泳的学生集合，C表示骑自行车的学生集合。参见图4.5。

```
# Venn Diagram.
# Install the matplotlib-venn library on to your computer.
# In the Terminal type: conda install -c conda-forge matplotlib-venn
# Alternatively, run the code in Google Colab.
import matplotlib.pyplot as plt
import numpy as np
from matplotlib_venn import venn3
fig, ax = plt.subplots(facecolor="lightgray")
ax.axis([0, 1, 0, 1])
v = venn3(subsets = (15, 3, 15, 20, 10, 5, 25))
ax.text(1, 1, "7")
plt.show()
```

#### 16. 二项分布：二项分布是离散概率分布函数的一个示例。
给定X ~ B(n, p)，则P(X = r) = (nCr)p^r(1-p)^(n-r)，其中X是二项随机变量，p是n次独立试验中r次成功的概率。注意：(i) 期望，E(X) = np；(ii) 方差，var(X) = np(1 - p)；(iii) 标准差，std = √np(1 - p)。

糖果袋制造商声称，袋子里含有太妃糖的概率为90%。如果选取20袋，那么：

- (a) 所有袋子都含有太妃糖的概率是多少？
- (b) 超过18袋含有太妃糖的概率是多少？

```
from scipy.stats import binom
import matplotlib.pyplot as plt

n , p = 20 , 0.9
r_values = list(range(n+1))
dist = [binom.pmf(r , n , p) for r in r_values]
plt.bar(r_values , dist)
plt.show()
print("Mean = ", binom.mean(n = 20 , p = 0.9))
print("Variance = ", binom.var(n = 20 , p = 0.9))
print("Standard Deviation = ", binom.std(n = 20 , p = 0.9))

PXis20 = binom.pmf(20 , n , p)      # Probability mass function.
print("P(X=20)=", PXis20)
PXTG18 = 1 - binom.cdf(18 , n , p)  # Cumulative distribution function.
print("P(X >18)=", PXTG18 )         # P(X>18)=1-P(X<=18).
```

解答：
均值 = 18；方差 = 11.8；标准差 = 11.3416。(a) P(X = 20) = 0.1216；
(b) P(X > 18) = 0.3917。注意使用累积分布函数（CDF）。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_73_0.png)

图4.5 维恩图。

#### 17. 假设检验：示例：认为患者服药后从疾病中康复的概率为0.85。从30名患病患者的试验中，29人服药后康复。在10%的显著性水平下检验该概率是否不同于0.85。

因此，原假设为，$H_0 = 0.85$，

$H_1 \neq 0.85$。（双尾检验）

下面的程序给出$P(X \ge 29) = 0.0480 < 0.05$。因此，结果显著，所以我们拒绝$H_0$。有证据表明，服药后从疾病中康复的概率不同于0.85。参见图4.7。

```
from scipy.stats import binom
import matplotlib.pyplot as plt
n , p = 30 , 0.85
r_values = list(range(n+1))
dist = [binom.pmf(r , n , p) for r in r_values]
plt.bar(r_values , dist)
plt.show()
print("Mean = ", binom.mean(n = 30 , p = 0.85))
print("Variance = ", binom.var(n = 30 , p = 0.85))
print("Standard Deviation = ", binom.std(n = 30 , p = 0.85))
PXGE29 = 1 - binom.cdf(28, n, p) # Cumulative distribution function.
print("P(X>=29)=", PXGE29 ) # P(X>=29)=1-P(X<=28) .
```

解答：均值 = 25.5；方差 = 3.825；标准差 = 1.9558；$P(X \ge 29) = 0.04803$。

#### 18. 运动学：绘制速度-时间图。参见图4.8。

```
import matplotlib.pyplot as plt
xs = [0, 3, 9, 15]
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_75_0.png)

图4.7 服药后患者康复数据的柱状图。

```
ys = [14, 8, 8, -4]
plt.axis([0, 15, -4, 14])
plt.plot(xs, ys)
plt.xlabel("time(s)")
plt.ylabel("velocity (m/s)")
plt.show()
```

#### 19. 力与牛顿定律：绘制受力图。参见图4.9。

```
import matplotlib.pyplot as plt
import matplotlib.pyplot as plt
ax = plt.axes()
plt.axis([-2, 2, -2, 2])
ax.arrow(0,0,0,1.5,head_width=0.05,head_length=0.1,fc="k",ec="k")
ax.arrow(0,0,1.5,0,head_width=0.05,head_length=0.1,fc="r",ec="r")
ax.arrow(0,0,-1.5,-1.5,head_width=0.05,head_length=0.1,fc="b",ec="b")
plt.text(0,1.15,"$F_1$",fontsize=15)
plt.text(1.5,0.1,"$F_2$",{"color":"red","fontsize":15})
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_75_1.png)

图4.8 绘制速度-时间图的数据点。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_76_0.png)

```
plt.text(-1.5, -1.2, "$F_3$", {"color": "blue", "fontsize": 15})
plt.show()
```

#### 20. 变加速度：使用数组绘制速度-时间图。参见图4.10。

```
import numpy as np
import matplotlib.pyplot as plt
pts = np.array([[0,1,2,3,3,3,2,1,3,6,10,15]])
fig = plt.figure()
plt.plot(pts)
plt.plot(pts)
plt.xlabel("time(s)")
plt.ylabel("velocity (m/s)")
plt.show()
```

#### 21. 证明：

(a) 对于不超过100的自然数，探究$2n^2$何时接近一个完全平方数。这将给出$\sqrt{2}$的一个良好近似。你能解释为什么吗？

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_76_1.png)

(b) 通过消元法证明方程\(m^2 - 17n^2 = 1\)只有一个解，其中\(m\)和\(n\)是自然数，且\(1 \le m \le 500, 1 \le n \le 500\)。

```
# Part (a).
import numpy as np
for n in range(1, 101):
    num1 = np.sqrt(2 * n**2)
    num2 = int(np.round(np.sqrt(2 * n**2)))
    if abs(num1 - num2) < 0.01:
        print(num2, "divided by", n, "is approximately sqrt(2)")
```

```
# Part (b).
# An example of a program with for loops and if statements.
# The final value, 501, is not included in range in Python.
for m in range(1, 501):
    for n in range(1, 501):
        if m**2 - 17 * n**2 == 1:      # Note the Boolean ==.
            print("The unique solution is, m =",m, "and n =",n)
```

解答：
(a) \(\sqrt{2}\)的近似值为\(\frac{99}{70}\)和\(\frac{140}{99}\)，(b) 唯一解为，\(m = 33, n = 8\)。

此时，值得指出的是，世界各地有数学研究团队正在尝试使用AI进行数学证明。例如，参见最近的一篇《自然》杂志文章，标题为“Advancing mathematics by guiding human intuition with AI” [4]。AI在本书第三部分中有详细讨论。

### 练习

#### 4.1 使用Python：

- (a) 化简\((2 - \sqrt{5})^4\)。
- (b) 求解\(2x^2 - 3x - 2 = 0\)。
- (c) 求解联立方程组，\(y - x = 1, x^2 + y^2 = 2\)。
- (d) 确定在点\(P(3, 4)\)处与圆\(x^2 + y^2 - 10x - 10y + 45 = 0\)相切的直线方程。将曲线绘制在同一图上。
- (e) 绘制曲线\(y = 2\sin(2\pi t)\)。

#### 4.2 使用Python：

- (a) 因式分解\(x^4 - 2x^3 - 6x^2 + 6x + 9\)。
- (b) 在同一图上绘制\(y = \cos(x)\)和\(y = 1 - 2\cos(x - \pi)\)。
- (c) 展开\((1 - 2x)^5\)。
- (d) 确定\(y = 4x^8 - 3x^2\)的一阶和二阶导数。
- (e) 求\(I = \int_{x=0}^3 3x^4 - x^3 \, dx\)。

#### 4.3 使用Python：

- (a) 已知\(\underline{u} = (2, -3), \underline{v} = (1, 4)\)，确定\(\underline{w} = 5\underline{u} - 6\underline{v}\)。
- (b) 求解方程\(5^{2x+3} = 10\)。
- (c) 从前500个自然数的列表中打印20个随机数的列表。
- (d) 从列表中确定均值、中位数、众数、方差和标准差：\([2, 3, 5, 67, 46, 33, 34, 18, 4, 54, 24, 34, 56, 35, 66]\)。
- (e) 绘制表示以下数据的维恩图。四人骑自行车上班，5人既骑自行车又坐火车，3人乘坐火车，7人步行，6人不骑自行车、不坐火车也不步行。

#### 4.4 使用Python回答以下问题。

- (a) 当\(n = 25\)且\(p = 0.3\)时，绘制二项分布的概率质量函数。计算均值、方差和标准差。
- (b) 塔莉亚在学校买午餐时，食堂有她最喜欢的三明治库存的概率为0.6。在过去五天里只有一天有三明治库存，她确信三明治有库存的概率已经下降。在5%的显著性水平下检验塔莉亚是否正确。
- (c) 使用数据点绘制速度-时间图：\(xs = [0, 4, 6, 10, 16]\)和\(ys = [2, 6, 2, 2, 14, 18]\)。
- (d) 力\(\mathbf{F}_1 = 2\mathbf{i} + 3\mathbf{j}\)，\(\mathbf{F}_2 = 4\mathbf{i} - \mathbf{j}\)，\(\mathbf{F}_3 = -3\mathbf{i} + 2\mathbf{j}\)和\(\mathbf{F}_4 = a\mathbf{i} + b\mathbf{j}\)作用于一处于平衡状态的粒子。确定\(a\)和\(b\)的值，并绘制作用于粒子的力的示意图。
- (e) 使用数组绘制速度-时间图：\([0\ 2\ 3\ 4\ 4\ 4\ 6\ 1\ 3\ 5\ 7\ 7\ 1\ 0]\)。
- (f) 证明对于\(0 \le n \le 100\)，\((2n + 3)^2 - (2n - 3)^2\)是6的倍数。你能证明它对所有\(n\)都成立吗？

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_1.html。





### FURTHER READING

- [1] Attwood, G. (2017). 埃德克塞尔 AS 和 A 级数学、统计与力学。皮尔逊教育。
- [2] CGP Books. (2021). A-Level 数学教材：第 1 年和第 2 年：完整课程的数千道练习题。协调集团出版有限公司。
- [3] CGP Books. (2017). AQA A-Level 数学：第 1 年和 AS 完整复习与练习（含在线版）。协调集团出版有限公司。
- [4] Davies, A., Velickovic, P., Buesing, L. 等人。(2021). 通过 AI 引导人类直觉推进数学。Nature 600, 70–74。
- [5] Dillon, F.L. 和 Martin W.G. (2017). 共同核心数学伴侣。Corwin。
- [6] Martin, J. (2020). 高中数学变得易懂第 3 册：数学 9、10、11 和 12。独立出版。
- [7] Wolfram, C. (2020). 数学修复：人工智能时代的教育蓝图。Wolfram 媒体。

## Taylor & Francis

Taylor & Francis 集团
http://taylorandfrancis.com

## Python 面向 A-Level（高中）数学

A-Level 数学目前是英国最受欢迎的高中科目。有关理论和示例，请参见 [1] 和 [2]。

### 目标与宗旨：

- 使用 Python 辅助学习 A-Level 数学。

本章结束时，读者应能够

- 解决 A-Level 大纲中的问题；
- 使用 Python 检查手写解答；
- 创建新问题以进行额外练习；
- 深入理解数学。

本章涵盖的主题包括：

### A-Level 数学主题

- 22. 三角函数与级数
- 24. 函数
- 26. 三角函数
- 28. 三角恒等式
- 30. 进一步积分
- 32. 3D 向量
- 34. 数值方法
- 36. 概率分布

- 23. 数列与级数
- 25. 微分
- 27. 代数
- 29. 进一步微分
- 31. 参数方程
- 33. 微分方程
- 35. 概率
- 37. 假设检验

- 38. 运动学 (SUVAT)
- 39. 力与运动
- 40. 力矩
- 41. 抛体运动
- 42. 摩擦力

### 5.1 A-Level 数学（第 1 部分）

本节首先通过示例介绍 A-Level 第二年大纲的内容。

#### 22. 三角函数与级数：参见图 5.1。通过绘制曲线，证明：

- (a) sin(t) ≈ t，在 t = 0 附近；
- (b) cos(t) ≈ 1 - t²/2，在 t = 0 附近。

```python
import numpy as np
import matplotlib.pyplot as plt

plt.figure(1)
plt.subplot(121)
t = np.linspace(-2, 2, 100)
plt.plot(t, np.sin(t), t, t)
plt.xlabel("t")
plt.ylabel("f(t)")
plt.subplot(122)
t = np.linspace(-2, 2, 100)
plt.plot(t, np.cos(t), t, 1 - t**2 / 2)
plt.xlabel("t")
plt.ylabel("f(t)")
plt.subplots_adjust(wspace=1)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_82_0.png)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_82_1.png)

图 5.1 t = 0 附近 sin(t) 和 cos(t) 的近似多项式。

#### 23. 数列与级数：等差数列 \(a_n = a + (n - 1)d\) 的和为

\(S_n = \sum_{i=1}^n a_n = \frac{n}{2}(2a + (n-1)d),\)

等比数列 \(g_n = ar^{n-1}\) 的和为

\(S_n = \sum_{i=1}^n g_n = \frac{a(r^n - 1)}{r - 1}, r \neq 1.\)

求：

- (a) 当 \(a = 3\) 且 \(d = 6\) 时，求 \(a_{20}\) 和 \(S_{20}\)；
- (b) 当 \(a = 4\) 且 \(r = 2\) 时，求 \(g_{30}\) 和 \(S_{30}\)。

```python
# Arithmetic Series
def nthterm(a, d, n):
    term = a + (n - 1) * d
    return(term)
def sumofAP(a, d, n):
    sum, i = 0, 0
    while i < n:
        sum += a
        a = a + d
        i += 1      # i = i + 1.
    return sum
a, d, n = 3, 6, 20
print("The", n, "th", "term is", nthterm(a, d, n))
print("The sum of the", n, "terms is", sumofAP(a, d, n))
# Geometric Series, given a=4 and r=2.
print("'G(30) = ", 4 * 2**29)
print("'S(30) = ", 4 * (2**30 - 1) / (2 - 1))
```

#### 解答：

(a) \(a_{20} = 117, S_{20} = 1200\)；(b) \(g_{30} = 2147483648, S_{30} = 4294967292\)。

#### 24. 函数：已知 \(f(x) = 1 - x^2\)，确定：

- (a) \(f(2)\)；
- (b) \(f(f(f(x)))\)。

```python
from sympy import expand, Symbol
x = Symbol("x")
def f(x):
    return(1 - x**2)
print("f(x) = ", f(x))
print("f(2) = ", f(2))
print("f(f(f(f(x)))) = ", expand(f(f(f(f(x))))))
```

#### 解答：

(a) f(2) = -3；(b) f(f(f(f(x)))) = -x^8 + 4x^6 - 4x^4 + 1。

#### 25. 微分：已知 \(f(x) = \frac{x}{\sqrt{2x-1}}\)，确定 \(\frac{df}{dx}|_{x=5}\)。

```python
from sympy import diff, sqrt, Symbol
x = Symbol("x")
df = diff(x / sqrt(2 * x - 1), x)
print("df/dx = ", df)
dfx = df.subs(x, 5)
print("Gradient at x = 5 is", dfx)
```

#### 解答：

(a) \(\frac{df}{dx} = -\frac{x}{(2x-1)^{3/2}} + \frac{1}{\sqrt{2x-1}}\)；(b) \(\frac{df}{dx}|_{x=5} = \frac{4}{27}\)。

#### 26. 三角函数：

(a) 绘制曲线 \(\sec(t) = \frac{1}{\cos(t)}\)。参见图 5.2。
(b) 求解三角方程 \(2 \cos(x) + 5 \sin(x) = 3\)。

```python
# Part (a).
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(-2 * np.pi, 2 * np.pi, 1000)
plt.axis([-2 * np.pi, 2 * np.pi, -10, 10])
plt.plot(t, 1 / np.cos(t))
plt.xlabel("t")
plt.ylabel("sec(t)")
plt.show()
```

```python
# Part (b).
from sympy import *
x = Symbol("x")
solve(2 * cos(x) + 5 * sin(x) - 3)
```

#### 解答：

(b) [2 * atan(1 - 2 * sqrt(5)/5), 2 * atan(2 * sqrt(5)/5 + 1)]。

#### 27. 代数：

(a) 将 \(\frac{(2x+3)}{(x-2)(x-3)(x-4)}\) 分拆为部分分数；
(b) 确定 \(\frac{1}{2-x}\) 在 \(x = 0\) 处的 \(\mathcal{O}(x^{10})\) 泰勒级数展开；

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_85_0.png)

```python
from sympy import *
x = Symbol("x")
apart((2 * x + 3) / ((x - 2) * (x - 3) * (x - 4)))
```

```python
x = Symbol("x")
Taylor_series = series(1 / (2 - x) , x , 0 , 10)
print("The Taylor series of 1/(2-x) is ", Taylor_series)
```

#### 解答：

- (a) 2/(x-2) - 9/(x-3) + 11/(x-4)；
- (b) 1/2 + x/4 + x^2/8 + x^3/16 + x^4/32 + x^5/64 + x^6/128 + x^7/256 + x^8/512 + x^9/1024 + O(x^10)。

#### 28. 三角恒等式：参见图 5.3。证明曲线 f(t) = √2cos(t) + sin(t) 和 g(t) = √3cos(t - α) 是等价的，其中 α = tan⁻¹(1/√2)。

```python
import numpy as np
from sympy import sqrt
from math import atan
import matplotlib.pyplot as plt
alpha = atan(1/sqrt(2))
t = np.linspace(-2 * np.pi, 2 * np.pi, 100)
plt.plot(t, sqrt(2) * np.cos(t) + np.sin(t), "r-", linewidth = 10)
plt.plot(t, sqrt(3) * np.cos(t - alpha), "b-", linewidth = 4)
plt.xlabel("t")
plt.ylabel("f(t)")
plt.show()
```

#### 29. 进一步微分：A-Level 的微分规则如下：

乘积法则：

$$ \frac{d}{dx}(uv) = u \frac{dv}{dx} + v \frac{du}{dx}. $$

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_86_0.png)

图 5.3 f(t)（红色曲线）和 g(t)（蓝色曲线）的图像。

链式法则：

\(\frac{d}{dx}(g(u(x))) = \frac{dg}{du}\frac{du}{dx}\)

商法则：

\(\frac{d}{dx} \left( \frac{u}{v} \right) = \frac{vdu - udv}{v^2}\)

求导：

- (a) \(f(x) = 3x^2 e^{-3x}\)，
- (b) \(g(x) = \cos(3x^3 - x)\)；
- (c) \(h(x) = \frac{3\sin(x)}{\ln(7x)}\)。

```python
from sympy import diff, exp, log, sin, cos, Symbol
x = Symbol("x")
print("df = ", diff(3 * x**2 * exp(-3 * x) , x))
print("dg = ", diff(cos(3 * x**3 - x) , x))
print("dh = ", diff(3 * sin(x) / log(7 * x) , x))
```

#### 解答：

(a) \(df = -9x^2 e^{-3x} + 6x e^{-3x}\)；(b) \(dg = -(9x^2 - 1) \sin(3x^3 - x)\)；(c) \(dh = \frac{3\cos(x)}{\ln(7x)} - \frac{3\sin(x)}{x(\ln(7x))^2}\)。

#### 30. 进一步积分：A-Level 的积分规则如下：

代换法：

\(\int f(u(x))u'(x)dx = \int f(u)du.\)

分部积分法：

\(\int udv = uv - \int vdu.\)

积分：

- (a) \( I_1 = \int (2x^3 + 1)^7 x^2 dx \)；
- (b) \( I_2 = \int x \cos(3x) dx \)。

```python
from sympy import *
x = Symbol("x")
I_1 = integrate((2 * x**3 + 1)**7 * x**2, x)

print("I_1=", I_1, "+ c")
I_2 = integrate(x * cos(3 * x), x)
print("I_2=", I_2, "+ k")
```

#### 解答：

(a) \( I_1 = \frac{16}{3}x^{24} + \frac{64}{3}x^{21} + \frac{112}{3}x^{18} + \frac{112}{3}x^{15} + \frac{70}{3}x^{12} + \frac{28}{3}x^9 + \frac{7}{3}x^6 + \frac{1}{3}x^3 + c \)；(b) \( I_2 = \frac{x\sin(3x)}{3} + \frac{\cos(3x)}{9} + k \)。

#### 31. 参数方程：参见图 5.4。绘制由方程 \( x(t) = 1 - \cos(t), y(t) = \sin(2t) \) 定义的参数曲线，其中 \( 0 \le t \le 2\pi \)。

```python
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(0, 2 * np.pi, 100)
x = 1 - np.cos(t)
y = np.sin(2 * t)
plt.plot(x, y)
plt.xlabel("x")
plt.ylabel("y")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_87_0.png)

图 5.4 一个参数曲线。





#### 32. 三维向量：给定 \(\underline{u} = (1, -1, 4)\) 和 \(\underline{v} = (2, -1, 9)\)，确定：

- (a) \(5\underline{u} - 6\underline{v}\);
- (b) \(\underline{u} \cdot \underline{v}\);
- (c) \(\underline{u} \times \underline{v}\);
- (d) \(\underline{u}\) 与 \(\underline{v}\) 之间的夹角。

```
import numpy as np
from math import acos
u = np.array([1, -1, 4])
v = np.array([2, -1, 9])
w = 5 * u - 6 * v
print("w = ", w)
print("dot(u,v)=", np.dot(u , v))
print("cross(u,v)=", np.cross(u , v))
theta = acos(np.dot(u,v)/np.linalg.norm(u) * np.linalg.norm(v)))
print("theta = ", theta, "radians")
```

解答：(a) [-7 1 -34]; (b) dot(u,v) = 39; (c) cross(u,v) = [-5 -1 1]; (d) \(\theta = 0.1325\) 弧度。

### 5.2 A-LEVEL 数学（第二部分）

#### 33. 微分方程：参见图 5.5。简单微分方程（ODEs）在第 3.1 节中介绍过。这里我们展示如何绘制初值问题（IVP）的解曲线。其他 ODEs 将在本书后面求解。

大湖中鱼群数量 \(P(t)\) 可用以下 ODE 建模：

\(\frac{dP}{dt} = P(1 - 0.001P),\)

其中 \(P(0) = 80 (\times 10^6)\)。绘制 \(0 \le t \le 10\)（年）的解曲线。

```
import numpy as np
from sympy import dsolve, Function, symbols
import matplotlib.pyplot as plt
P = Function("P")
t = symbols("t")
ODE = P(t).diff(t) - P(t) * (1 - 0.01 * P(t))
print("P(t) =", dsolve(ODE, ics = {P(0):80}))
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_89_0.png)

图 5.5 显示大湖中鱼群数量的解曲线。物理解释是：最初湖中有 80 × 10^6 条鱼，在 10 年的时间间隔内，该数量缓慢增加到 100 × 10^6（湖的承载能力）。

```
t = np.linspace(0, 10, 100)
# Plot the solution to the ODE, P(t).
plt.plot(t, 100.0/(1.0 + 0.25*np.exp(-t)))
plt.xlabel("t")
plt.ylabel("P(t) $(10^6)$")
plt.show()
```

#### 34. 数值方法：使用牛顿-拉夫逊法求解 x^3 - 0.9x^2 + 2 = 0 的根，初始点为 x0 = 2。全程保留 8 位小数。回顾：

$x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$

其中 f'(x) 是 f(x) 的导数。

```
def fn(x):
    return x**3 - 0.9 * x**2 + 2

def dfn(x):
    return 3 * x**2 - 1.8 * x

def NewtonRaphson(x):
    i=0
    h = round(fn(x) / dfn(x) , 8)
    while abs(h) >= 0.0001:
        h = round(fn(x) / dfn(x) , 8)
        x = x - h
        i += 1
        print("x(", i , ")=", round(x , 8))
# Start at x(0 ) = 2.
NewtonRaphson(2)
```

解答：
x( 1 ) 为 1.23809524
x( 2 ) 为 0.17556905
x( 3 ) 为 9.02219202
x( 4 ) 为 6.11314524
:
x( 19 ) 为 -1.07224453
x( 20 ) 为 -1.02251451
x( 21 ) 为 -1.02049367
x( 22 ) 为 -1.02049041

#### 35. 概率：参见图 5.6。在 Python 中生成一些随机数据，并将直方图与正态概率分布函数进行比较。确定数据的均值和标准差。

```
from scipy import stats
import numpy as np
import matplotlib.pyplot as plt
data = 50 * np.random.rand() * np.random.normal(10, 10, 100) + 20
plt.hist(data, density = True)
xt = plt.xticks()[0]
xmin, xmax = min(xt), max(xt)
lnspc = np.linspace(xmin, xmax, len(data))
m, s = stats.norm.fit(data)
pdf_g = stats.norm.pdf(lnspc, m, s)
plt.plot(lnspc, pdf_g)
print("Mean = ", m)
print("Standard Deviation = ", s)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_90_0.png)

图 5.6 随机数据的直方图和概率密度函数。

#### 36. 概率分布：正态概率密度函数（PDF）是连续 PDF 的一个示例。正态分布的一般形式为：

$f(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{1}{2}(\frac{x-\mu}{\sigma})^2}$

其中 \(\mu\) 是分布的均值或期望，\(\sigma^2\) 是方差，\(\sigma\) 是标准差。标准正态分布，也称为 z-分布，是均值为零、标准差为一的特殊正态分布。它允许你比较不同分布上的得分，为决策归一化得分，并判断样本均值的概率是否与总体均值有显著差异，例如。

假设 \(X\) 服从均值为 80、标准差为 4 的正态分布。因此，\(X \sim N(80,16)\)。绘制钟形曲线并确定：

- (a) \(P(X > 75)\);
- (b) \(P(X > 83)\);
- (c) \(P(72 < X < 76)\)。

```
import matplotlib.pyplot as plt
import numpy as np
import scipy.stats as stats
import math

mu , variance = 80 , 4**2
sigma = math.sqrt(variance)
x = np.linspace(mu - 3*sigma, mu + 3*sigma, 100)
plt.plot(x, stats.norm.pdf(x, mu, sigma))
plt.show()

sola = stats.norm.cdf(75, loc=mu, scale=sigma)
print("P(X<75)=", sola)
solb = 1 - stats.norm.cdf(83, loc=mu, scale=sigma)
print("P(X>83)=", solb)
solc = stats.norm.cdf(76, loc=mu, scale=sigma) - \
       stats.norm.cdf(72, loc=mu, scale=sigma)
print("P(72<X<76)=", solc)
```

#### 解答：

(a) \(P(X < 75) = 0.1056; (b) P(X > 83) = 0.2266; (c) P(72 < X < 76) = 0.1359\)。

#### 37. 假设检验：某机器生产的圆形纸板饮料包装直径服从正态分布，均值为 9cm，标准差为 0.15cm。机器保养后，随机选取 30 个垫子的样本并测量其直径，以查看平均直径是否发生变化。样本均值为 8.95cm。在 5% 的显著性水平下，检验是否有足够证据表明机器生产的垫子平均直径发生了变化。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_92_0.png)

图 5.7 正态概率密度函数。

现在，原假设为 \( H_0 : \mu = 9 \)，

备择假设为 \( H_1 : \mu \neq 9 \)。（双尾检验）

见下文。由于 \( P(X \le 8.95) = 0.0339 > 0.025 \)，接受 \( H_0 \)。

没有足够证据表明机器生产的垫子平均直径发生了变化。

```
import matplotlib.pyplot as plt
import numpy as np
import scipy.stats as stats
import math

mu , variance = 9 , 0.15**2 / 30
sigma = math.sqrt(variance)
x = np.linspace(mu - 3*sigma, mu + 3*sigma, 100)
plt.plot(x, stats.norm.pdf(x, mu, sigma))
plt.show()
sol = stats.norm.cdf(8.95, loc=mu, scale=sigma)
print("P(X<=8.95)=", sol)
```

#### 解答：

\( P(X \le 8.95) = 0.0339 \)。

#### 38. 运动学（SUVAT）：回顾 SUVAT 方程：

\(\underline{v} = \underline{u} + \underline{a}t,\)

\(\underline{v}^2 = \underline{u}^2 + 2\underline{a}.\underline{s},\)

$$s = ut + \frac{1}{2}at^2,$$
$$s = (u+v)t/2,$$

其中 $s$ 是行进距离，$u$ 是初速度，$v$ 是速度，$a$ 是加速度，$t$ 是时间。

已知 $u = 2i + 9j \text{ms}^{-1}, a = -9.8j \text{ms}^{-2}$ 和 $t = 0.2 \text{s}$，求行进距离。

```
import numpy as np
u = np.array([2, 9])
a = np.array([0, -9.8])
t = 0.2
s = u * t + a * t**2 / 2
print("Distance travelled = ", s, "m")
```

#### 解答：

(a) 行进距离为 [0.4 1.604]m。

#### 39. 力与运动：已知 $F_A = -20j \text{ N}$ 和 $F_B = -16i - 16j \text{ N}$，求合力。

```
import numpy as np
FAx , FAy = 0 , -20
FBx = -16 * np.sin(np.radians(40.8))
FBy = -16 * np.cos(np.radians(40.8))
FR = np.array([FAx + FBx, FAy + FBy])
FR_norm = np.linalg.norm(FR)
FR_angle = np.degrees(np.arctan(FR[1] / FR[0]))
print("FR =", FR_norm, "N")
print("FR Angle =", FR_angle, "degrees.")
```

#### 解答：

$F_R = 33.777095 \text{ N}; F_R \text{ 角度} = 71.96622 \text{ 度}$。

#### 40. 力矩：参见图 5.7。已知 $F_1 = 5 \text{ N}, F_2 = 2 \text{ N}$，需要将 $F_3 = 3 \text{ N}$ 的力放在何处才能使梁平衡？

```
import matplotlib.pyplot as plt
ax = plt.axes()
plt.plot([-10, 10], [0, 0])
plt.axis([-11, 11, -10, 10])
plt.plot([0], marker = "^d")
ax.arrow(-5, 0, 0, -4, head_width = 1, head_length = 1, fc = "k", ec = "k")
ax.arrow(2.5, 0, 0, -1, head_width = 1, head_length = 1, fc = "r", ec = "r")
```



![](img/ec6a40196ba6c0ab28d228afc7eab7d9_94_0.png)

图 5.8 梁上的受力。

```python
plt.text(-7, -5, "$F_1$", fontsize = 15)
plt.text(0.5, -2, "$F_2$", {"color": "red", "fontsize":15})
print("x=", (5 * 5 - 2 * 2.5 / 3, "m"))
plt.show()
```

#### 41. 抛体：参见图 5.9。绘制从悬崖顶部抛出的球的轨迹。球从高度为 10 米的悬崖顶部抛出，初速度为 $\underline{u} = 20\sqrt{5}\hat{i} + 20\hat{j} \text{ms}^{-1}。

```python
import numpy as np
import matplotlib.pyplot as plt
x0, y0, sy, g, dt, t = 0, 10, 0, 9.8, 0.01, 0
vx0 = 20 * np.sqrt(5)
vy0 = 20
while sy >= 0:
    sx = vx0 * t
    sy = vy0 * t - g * t**2 / 2 + y0
    t = t + dt
    plt.plot(sx, sy, "r.")
plt.xlabel("Range")
plt.ylabel("Height")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_94_1.png)

图 5.9 从悬崖顶部抛出的球的轨迹。

#### 42. 摩擦：参见图 5.10。证明粒子沿斜面向上的加速度为 6.005454 ms$^{-2}$，已知摩擦系数 $\mu$ 为 $\mu = \frac{1}{4}。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_95_0.png)

图 5.10 斜面上的受力图。

```python
import numpy as np
# Resolve forces normal to slope.
R = 25 * 9.8 * np.cos(np.radians(25)) - 300 * np.sin(np.radians(15))
print("R =", R, "N")
# Since particle is moving.
F = (1 / 4) * R
print("F =", F, "N")
# Resolve forces parallel to slope.
a_num = 300 * np.cos(np.radians(15)) - F - 25 * 9.8 * \
    np.sin(np.radians(25))
a = a_num / 25
print("a =", a, "m/s/s.")
```

### 练习

#### 5.1 使用 Python：

- (a) 证明 \(\sec(x) \approx 1 + \frac{x^2}{2} + \frac{5x^4}{24}\)。

- (b) 已知 \(a = 2\) 且 \(r = 3\)，确定等比数列的第 50 项及前 50 项之和。

#### 5.2 使用 Python：

- (a) 将 \( \frac{3x}{(x+1)(x-1)(2x-5)} \) 分拆为部分分数。

- (b) 证明曲线 \( f(t) = \tan(2t) \) 和 \( g(t) = \frac{2\tan(t)}{1-\tan^2(t)} \) 是等价的。

- (c) 对 \( y = \frac{xe^{\sin(x)}}{\cos(x)} \) 求导。

- (d) 对 \( I = \int x^3 \sin(3x) \, dx \) 积分。

- (e) 绘制参数曲线 \( C \)，其参数方程为 \( x(t) = 4 \cos(t + \frac{\pi}{9}) \)，\( y(t) = 2 \sin(t) \)，\( 0 \le t < 2\pi \)。

#### 5.3 使用 Python：

- (a) 已知 \( \underline{u} = (-1, 2, 3) \) 和 \( \underline{v} = (9, 0, -2) \)，求向量 \( 2\underline{u} - 3\underline{v} \) 的模。

- (b) 患者体内药物量在 \( t \) 小时后为 \( N \) mg。建模该系统的常微分方程为：\( \frac{dN}{dt} = -\frac{1}{8}N(t+1) \)。初始时，患者体内有 30 mg 药物。求 8 小时后体内的药物量，并为此问题绘制解曲线。

- (c) 使用牛顿-拉夫逊法求方程 \( x^2 \ln(x) = 5 \) 的一个根，取 \( x_0 = 2 \)。

- (d) 连续随机变量 \( X \) 的概率密度函数为：\( f(x) = \begin{cases} kx^3 & 1 \le x \le 4 \\ 0 & \text{otherwise.} \end{cases} \) 确定 \( k \) 的值和 \( P(1 < X < 2) \)。

- (e) 连续随机变量 \( X \) 的概率密度函数（PDF）为：\( f(x) = \begin{cases} \frac{3}{8}x^2 & 0 \le x \le 2 \\ 0 & \text{otherwise.} \end{cases} \) 求相关的累积分布函数（CDF）\( F(x) \)。在同一张图上绘制 PDF 和 CDF。

- (f) 一份报告指出，员工平均每个工作日花 80 分钟在互联网的个人使用上。一家公司随机抽取 100 名员工，发现其个人互联网使用的平均时间为 83 分钟，标准差为 15 分钟。该公司总经理声称，其员工在互联网个人使用上的平均时间比报告所述更多。在 5% 的显著性水平下，检验总经理的说法。

#### 5.4 使用 Python 回答这些问题。

- (a) 一块石头从桥上静止释放，垂直落入湖中。石头进入湖中时的速度为 14 ms⁻¹。计算石头在进入湖中之前落下的距离，以及释放后进入湖中的时间。

- (b) $F_1 = 2\vec{i} - 3\vec{j}$、$F_2 = -4\vec{i} + 5\vec{j}$ 和 $F_3 = 6\vec{i} + 3\vec{j}$ 的合力是多少？求合力的大小。

- (c) 一根长 6m、重 40N 的均匀梁 AB，在 A = 0m 处由垂直反作用力 R 支撑。梁由一根连接在距 A 5m 处的 C 点的垂直钢丝保持水平。一个重 30N 的粒子放置在距 A 2m 处。绘制表示该问题的图形。求钢丝中的拉力 T 以及力 R。

- (d) 一个抛体从地面发射，必须越过高度为 10 米、距离 100 米处的墙。已知水平方向的初速度为 20 ms⁻¹，抛体要越过墙，垂直方向所需的最小初速度是多少？

- (e) 一个 2kg 的质量处于极限平衡状态，静止在与水平面倾斜 30 度的粗糙斜面上。证明质量与斜面之间的摩擦系数为 $\mu = \frac{1}{\sqrt{3}}$。如果斜面倾斜角为 40 度，质量沿斜面向下加速的速度是多少？

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_1.html.

### 延伸阅读

- [1] CGP Books. (2022). 新 A-Level 数学 AQA 完整复习与练习（含在线版）。Coordination Group Publications Ltd.

- [2] CGP Books. (2017). AQA A-Level 数学：第二年学生用书（含在线版）。Coordination Group Publications Ltd.

Taylor & Francis Group
http://taylorandfrancis.com

# II

# 用于科学计算的 Python

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_100_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 生物学

**生物学** 是主要涉及生物体结构、功能、生长、进化和分布的科学分支。第一个例子是昆虫物种的简单离散种群模型。涵盖了固定点、稳定性和分叉图。第二个例子是捕食者-猎物物种相互作用的连续种群模型。介绍了临界点、稳定性和相位肖像。第三个例子是学校中流感传播的连续模型。使用隔室模型来模拟病毒的传播，时间序列图显示种群如何变化。最后一个例子取自最近的一篇研究论文，展示了单纤维肌肉中的滞后现象。

### 目标与宗旨：

- 使用 Python 研究生物学中的示例。

本章结束时，读者应该能够：

- 求周期为一的固定点并确定其稳定性；
- 绘制分叉图；
- 求临界点并确定其稳定性；
- 绘制相位肖像；
- 在模型中使用数据；
- 用现实世界的术语解释解。

### 6.1 一个简单的种群模型

1976 年，Robert May [3] 表明一个简单的非线性离散动力学方程能够表现出复杂的混沌行为。May 的逻辑映射写作：

```
$x_{n+1} = \mu x_n (1 - x_n) ,$ (6.1)
```

其中 $x_n$ 表示单一物种的种群数量，通过设置参数 $\mu, 0 \le \mu \le 4$ 将其缩放至零到一之间。该方程包含一个简单的繁殖率（正项）和一个饥饿率（负项）。方程 (6.1) 是一个离散、非线性、一维方程。要找到时间 t = n + 1 时的种群数量，只需代入时间 t = n 时的种群数量。从物理上讲，可以想象一个大水箱，里面装有一种昆虫，食物充足，时间以天为单位。种群数量在零和一之间缩放，空水箱对应种群数量为零，满水箱对应种群数量为一。对于昆虫，参数 μ 可用于测量水箱中的缩放温度。

#### 示例 6.1.1. 已知 x0 = 0.2 且 t = 50 天，使用 Python 研究当 (i) μ = 0.5、(ii) μ = 1.5、(iii) μ = 3.1 和 (iv) μ = 4 时种群数量如何变化。

解答。下面的 Python 程序用于绘制逻辑映射的时间序列解。图 6.1 显示了时间序列解。当 μ = 0.5 时，水箱中的温度过低，无法维持生命，因此昆虫不繁殖，种群数量减少到零。随着缩放温度升高到 μ = 1.5，种群稳定到周期一解，xn = xs = 2/3。当 μ = 3.1 时，种群在 x1 = 0.5580 和 x2 = 0.7646 之间振荡，形成稳定的两天周期。最后，当 μ = 4 时，时间序列看起来是混沌的，或不可预测的。

```python
# Program_6a.py: Iteration of the logistic map function.
import numpy as np
import matplotlib.pyplot as plt
mu , x = 4 , 0.2     # For case (iv).
xs = [0.2]          # Initially, 20% of the tank is full.
for i in range(50):
    x = mu * x * (1 - x)
    xs = np.append(xs , x)
#print(x)            # Print the x values if you like.
plt.plot(xs)
plt.xlabel("n")
plt.ylabel("$x_n$")
plt.show()
```

#### 示例 6.1.2. 已知 μ = 4，(i) x0 = 2，通过设置 (ii) x0 = 0.2001 来检查对初始条件的敏感性。

解答。图 6.2 显示了 x0 = 0.2 和 x0 = 0.2001 时的时间序列解。大约 10 天后，显然存在对初始条件的敏感性。

#### 定义 6.1.1. 映射 xn+1 = f(xn) 具有一个周期为一的固定点，记为 xS，它满足方程：

xS = f(xS). (6.2)

周期为一的固定点稳定的充要条件是：

| df/dx |xS| < 1. (6.3)





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_103_0.png)

图 6.1 逻辑映射函数 (6.1) 的时间序列，当 (a) \(\mu = 0.5\)，周期一行为；(b) \(\mu = 1.5\)，周期一行为；(c) \(\mu = 3.1\)，周期二行为；以及 (d) \(\mu = 4\)，混沌行为。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_103_1.png)

图 6.2 逻辑映射函数 (6.1) 的时间序列，当 \(\mu = 4\)，且 (i) \(x_0 = 0.2\) 和 (ii) \(x_0 = 0.2001\)。该系统对初始条件敏感，这是混沌的一个标志。

这被称为稳定性条件。求解方程 (6.2) 得到周期一的不动点，方程 (6.3) 用于确定其稳定性。

#### 示例 6.1.3. 使用 Python 绘制逻辑映射方程 (6.1) 的分岔图。

```python
# Program_6b.py: A bifurcation diagram.
import numpy as np
import matplotlib.pyplot as plt
def f(x, mu):
    return mu * x * (1-x)
xs , mus = [] , np.linspace(0, 4, 40000)
for mu in mus:
    x = 0.1
    for i in range(500):
        x = f(x, mu)
    for i in range(50):
        x = f(x, mu)
        xs.append([mu, x])
xs = np.array(xs)
plt.plot(xs[:, 0] , xs[:, 1] , "r,") # Pixel points.
plt.xlabel("$\mu$" , fontsize = 15)
plt.ylabel("x" , fontsize = 15)
plt.tick_params(labelsize = 15)
plt.show()
```

解答。图 6.3 显示了分岔图，它总结了动态系统随参数 \(\mu\) 变化而表现出的行为，\(0 \le \mu \le 4\)。当 \(0 \le \mu \le 1\) 时，在 \(x_s = 0\) 处有一个稳定不动点。从物理上讲，水箱温度过低，无法维持生命。当缩放温度在 \(1 \le \mu \le 3\) 之间增加时，系统表现出周期一或稳态行为，昆虫种群缓慢增加。当 \(\mu > 3\) 时，发生分岔至稳定的周期二行为。随后还会发生进一步的分岔至周期-4、周期-8 等。大约 \(3.5 < \mu \le 4\) 的混沌区域中夹杂着周期窗口。图 6.3 具有一些分形结构，读者可以通过编辑 Program_6b.py 放大图片。

### 6.2 捕食者-猎物模型

1975年，Tanner 发表了一篇关于捕食者和猎物种群内禀增长率的论文 [5]。捕食者-猎物模型被列为一个二维微分方程组：

\(\frac{dx}{dt} = P(x, y) = rx \left(1 - \frac{x}{K}\right) - \frac{mx}{A+x}y, \quad \frac{dy}{dt} = Q(x, y) = sy \left(1 - h\frac{y}{x}\right), \quad (6.4)\)

其中 $x(t)$ 是猎物种群，$y(t)$ 是捕食者种群。参数 $m$、$K$ 和 $A$ 是常数，猎物和捕食者分别以内禀强度 $r$ 和 $s$ 按逻辑增长，而 $h$ 是平衡时维持一个捕食者所需的猎物数量。该模型在文献中通常称为 Holling-Tanner 模型。

#### 定义 6.2.1. 系统 (6.4) 的临界点通过求解联立方程 $\dot{x} = 0$ 和 $\dot{y} = 0$ 得到，其中 $\dot{x} = \frac{dx}{dt}$。用 $(x^*, y^*)$ 表示一个临界点。

#### 定义 6.2.2. 系统 (6.4) 的雅可比矩阵定义为：
$$J = \begin{pmatrix} \frac{\partial P}{\partial x} & \frac{\partial P}{\partial y} \\ \frac{\partial Q}{\partial x} & \frac{\partial Q}{\partial y} \end{pmatrix},$$

其中 $\frac{\partial P}{\partial x}$ 是对 $x$ 的偏导数。

#### 定义 6.2.3. 系统 (6.4) 的一个临界点（例如 $(x^*, y^*)$）当且仅当雅可比矩阵 $J(x^*, y^*)$ 的所有特征值的实部严格为负时才稳定。否则，该临界点不稳定。

#### 示例 6.2.1. 确定系统 (6.4) 的临界点及其稳定性，当 $r = 1, K = 7, m = \frac{1}{9}, A = 1, s = 0.2$ 和 $h = 0.5$ 时。使用 Python 绘制解曲线的时间序列和相位肖像，已知初始缩放种群为 $(x_0, y_0) = (7, 0.1)$。给出结果的物理解释。

解答。要找到临界点，设 \(\dot{x} = \dot{y} = 0\)，并使用 Python 中的 solve 命令：

```python
from sympy import *
x , y = symbols('x y')
solve([x*(1-x/7)-6*x*y/(7+7*x),0.2*y*(1-0.5*y/x)] , [x,y])
```

解为 \(A = (1, 2)\)，\(B = (7, 0)\) 和 \(C = (-7, -14)\)。我们可以立即舍弃临界点 \(C\)，因为种群只能大于或等于零。

可以使用下面的程序在 Python 中计算雅可比矩阵。

```python
# Program_6c.py: Determining the stability of critical points.
from sympy import symbols , diff , Matrix
x , y = symbols("x y")
P , Q = x*(1-x/7)-6*x*y/(7+7*x) , 0.2*y*(1-0.5*y/x)
J = Matrix([ [diff(P,x),diff(P,y)] , [diff(Q,x),diff(Q,y)] ])
JA=J.subs([(x,1),(y,2)])
eigJA=JA.eigenvals()
print(eigJA)
JB=J.subs([(x,7),(y,0)])
eigJB=JB.eigenvals()
print(eigJB)
```

因此，临界点 \(A\) 的特征值为：\(\lambda_1 = 0.0429 - 0.3353i\)，实部为 \(0.0429\)，以及 \(\lambda_2 = 0.0429 + 0.3353i\)，实部为 \(0.0429\)，临界点 \(A\) 不稳定。临界点 \(B\) 的特征值为：\(\lambda_1 = -1\)，以及 \(\lambda_2 = 0.2\)，临界点 \(B\) 不稳定。

```python
# Program_6d.py: Plot time series and a phase portrait.
import numpy as np
from scipy import integrate
import matplotlib.pyplot as plt
# The Holling-Tanner model.
def Holling_Tanner(X, t=0):
    # here X[0] = x and X[1] = y
    return np.array([ X[0]*(1-X[0]/7)-6*X[0]*X[1]/(7+7*X[0]) , \\
    0.2*X[1]*(1-0.5*X[1]/X[0]) ])
t = np.linspace(0, 200, 1000)
Sys0 = np.array([7, 0.1]) # Initial values: x0 = 7, y0 = 0.1.
X, infodict = integrate.odeint(Holling_Tanner,Sys0,t,full_output=True)
x,y = X.T
fig = plt.figure(figsize=(15,5))
fig.subplots_adjust(wspace = 0.5, hspace = 0.3)
ax1 = fig.add_subplot(1,2,1)
ax2 = fig.add_subplot(1,2,2)
ax1.plot(t,x, "r-", label="prey")
ax1.plot(t,y, "b-", label="predator")
ax1.set_title("Time Series")
ax1.set_xlabel("Time")
ax1.grid()
ax1.legend(loc="best")
ax2.plot(x, y, color="blue")
ax2.set_xlabel("x")
ax2.set_ylabel("y")
ax2.set_title("Phase portrait")
ax2.grid()
plt.show()
```

图 6.4 显示了系统 (6.4) 的时间序列和相位肖像。存在周期性行为，种群彼此同相位振荡。相位肖像右侧的解曲线是一个孤立的周期轨迹，称为极限环。在现实世界中对二维系统进行建模时，这是最常见的解的形式。作为物理模型的一个例子，该系统可应用于加拿大猞猁（捕食者）和雪鞋兔（猎物）的种群。

### 6.3 简单流行病模型

[1] 中介绍了一个简单的 COVID-19 模型，作者考虑了易感、潜伏感染、有症状和无症状传染以及移除个体（SLIAR）分室模型。更多细节请参见本章末尾的练习。在本节中，我们将考虑一个更简单的 SIR 模型，其描述如下：

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_107_0.png)

图 6.4 捕食者-猎物系统 (6.4) 的时间序列和相位肖像。

由以下微分方程描述：

$$\frac{dS}{dt} = -\frac{\beta SI}{N}, \quad \frac{dI}{dt} = \frac{\beta SI}{N} - \gamma I, \quad \frac{dR}{dt} = \gamma I, \quad (6.5)$$

其中 \(S(t)\) 是易感人群，\(I(t)\) 是感染人群，\(R(t)\) 是康复-免疫人群，\(N\) 是总人口，\(\beta\) 是疾病接触率，\(\gamma\) 是平均康复率。

#### 练习 6.3.1. 使用 Python 绘制 \(S(t)\)、\(I(t)\)、\(R(t)\) 的解曲线，已知 \(N = 1000\)，\(S(0) = 999\)，\(I(0) = 1\)，\(R(0) = 0\)，\(\beta = 0.5\) 和 \(\gamma = 0.1\)。这可以作为学校中流感传播的一个简单模型。

#### 解答。Program_6e.py 用于绘制图 6.5。

```python
# Program_6e.py: SIR Epidemic model.
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint
# Set the parameters.
beta, gamma = 0.5, 0.1
S0, I0, R0, N = 999, 1, 0, 1000
tmax, n = 100, 1000
def SIR_Model(X, t, beta, gamma):
    S, I, R = X
    dS = - beta * S * I / N
    dI = beta * S * I / N - gamma * I
    dR = gamma * I
    return(dS, dI, dR)
t = np.linspace(0, tmax, n)
f = odeint(SIR_Model, (S0, I0, R0), t, args = (beta, gamma))
S, I, R = f.T
plt.figure(1)
plt.xlabel("Time (days)")
plt.ylabel("Populations")
plt.title("Susceptible-Infected-Recovered (SIR) Epidemic Model")
plt.plot(t, S, label = "S")
plt.plot(t, I, label = "I")
plt.plot(t, R, label = "R")
legend = plt.legend(loc = "best")
plt.show()
```



![](img/ec6a40196ba6c0ab28d228afc7eab7d9_109_0.png)

图 6.5 易感-感染-康复（SIR）流行病模型（6.5）的时间序列解。

### 6.4 单纤维肌肉中的滞后

2017 年，Ramos 等人[4]在伸长、保持和缩短条件下研究了小鼠单纤维肌肉。结果表明，系统中存在滞后现象。

**定义 6.4.1.** 滞后是系统状态对其历史的依赖。

**示例 6.4.1.** 复现论文[4]中的结果，以获取该论文中的图 20。

**解.** 用于创建肌肉长度分数随时间变化的数据的程序如下所示，参见图 6.6。该程序还求解 Hill 的常微分方程，得到图 6.7。

```python
# Program_6f.py: Hysteresis in Single Fiber Muscle.
# Create data for muscle model.
import numpy as np
import matplotlib.pyplot as plt
Length, a, b = 1200, 380*0.098, 0.325
F0 = a / 0.257     # Initial force.
vm, alpha, LSE0, k = F0*b/a, F0/0.1, 0.3, a/25

t = [0+0.01*i for i in range(1201)]   # Time.
A = [1.001+0.001*i for i in range(100)]
B = [1.099-0.001*i for i in range(100)]
C = np.ones(100).tolist()
D = [0.999-0.001*i for i in range(100)]
E = [0.901+0.001*i for i in range(100)]
F = np.ones(100).tolist()
G = [1.001+0.001*i for i in range(100)]
H = [1.099-0.001*i for i in range(100)]
HH = np.ones(100).tolist()
J = [0.999-0.001*i for i in range(100)]
K = [0.901+0.001*i for i in range(100)]
KK = np.ones(100).tolist()
L = A+B+C+D+E+F+G+H+HH+J+K+KK
plt.figure()
plt.plot(L)
plt.xlabel("Time (s)", fontsize=12)
plt.ylabel("Fraction of Muscle Length (L)", fontsize=12)
plt.tick_params(labelsize=12)
plt.show()
# Solve Hill's ODEs.
LSE = np.zeros(1200).tolist()   # Length series element.
LCE = np.zeros(1200).tolist()   # Length contractile element.
F = np.zeros(1201).tolist()
for i in range(1200):   # Hill's ODEs.
    LSE[i] = 0.3 + F[i]/alpha
    LCE[i] = L[i] - LSE[i]
    dt = t[i+1] - t[i]
    dL = L[i+1] - L[i]
    dF = alpha*((dL/dt)+b*((F0-F[i])/(a+F[i])))*dt
    F[i+1] = F[i] + dF
F = np.array(F)
FF = (F0/100)*np.random.randn(1201)
F = F + FF
F = F.tolist()
plt.figure()
plt.plot(L,F)
plt.xlabel("Fraction of Muscle Length", fontsize=12)
plt.ylabel("Force ($N/mm^2$)", fontsize=12)
plt.tick_params(labelsize=12)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_110_0.png)

图 6.6 使用 Python 生成的数据。时间对肌肉长度分数 (L)。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_110_1.png)

图 6.7 肌肉长度分数对力的图。解曲线显示出滞后现象。

图 6.6 显示，单纤维肌肉在 \(0 \le t \le 200\) 秒内被伸长（离心收缩），然后在 \(200 \le t \le 300\) 秒内保持（等长收缩），在 \(300 \le t \le 500\) 秒内缩短（向心收缩），然后在 \(500 \le t \le 600\) 秒内保持。该循环在 \(600 \le t \le 1200\) 秒内重复。

图 6.7 显示，单纤维肌肉在周期性伸长、保持和缩短过程中发生滞后。数学模型的结果与实验结果非常吻合。

### 练习

6.1 体内的血细胞不断产生和销毁。考虑由以下公式描述的血细胞种群模型：

\(c_{n+1} = (1-a)c_n + bc_ne^{-sc_n}\),

其中 \(c_n\) 是血细胞计数，\(0 < a \le 1\)，且 \(b, r, s > 0\)。假设 \(b = 1.1 \times 10^6\)，\(r = 8\) 和 \(s = 16\)，证明当 \(a = 0.2\) 时存在 (i) 三个固定点，其中两个稳定、一个不稳定；当 \(a = 0.3\) 时存在 (ii) 三个固定点，其中两个不稳定、一个稳定。有关临床示例，请阅读作者关于血细胞种群模型分析的论文 [2]。

6.2 捕食者-猎物系统使用以下微分方程建模：

\(\dot{x} = 4x - x^2 - xy, \quad \dot{y} = -y - y^2 + 3xy\),

其中 \(x(t)\) 是猎物种群，\(y(t)\) 是捕食者种群。确定临界点的数量和位置，并绘制带有若干条自选解曲线的相位肖像。你将如何用物理术语描述相位肖像？

6.3 曼彻斯特冠状病毒传播的简单 SLIAR 模型可以由图 6.8 所示的分室模型描述。对于该模型，\(\beta\) 是

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_112_0.png)

图 6.8 曼彻斯特冠状病毒传播的分室模型。在此情况下，\(\Phi = \beta(I_1 + I_2 + \xi(A_1 + A_2) + \eta L_2)\) 是感染力，\(S\) 是易感人群，\(L_1, L_2\) 是潜伏期传染性个体，\(I_1, I_2\) 是传染性个体，\(A_1, A_2\) 是无症状感染者，\(R\) 是移除人群。

传播系数，\(\eta\) 和 \(\xi\) 分别是潜伏期和无症状病例传播的衰减因子，\(\pi\) 表示传染性个体和无症状个体之间的划分，\(\epsilon\) 和 \(\gamma\) 分别描述潜伏期和传染性结束的速率。

- (a) 写出描述该模型的微分方程（参见 [1]）。

- (b) 使用 Python 绘制时间序列解曲线，给定 \(\beta = 10^{-4}\)，\(\eta = 0.2\)，\(\xi = 0.1\)，\(\pi = 0.1\)，\(\epsilon = 0.01\)，\(\gamma = 0.15\)，\(S(0) = 2,700,000\)，\(I_1(0) = 1\)，\(L_1(0) = L_2(0) = A_1(0) = A_2(0) = I_2(0) = R(0) = 0\) 且 \(0 \le t \le 1000\) 天。

- (c) 确定 \(I_1\) 和 \(A_1\) 的最大值。

6.4 修改程序 6f 和 6g，以显示如果单纤维肌肉仅被伸长和缩短而不保持时会发生什么。绘制肌肉长度分数对力的图。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

### 进一步阅读

- [1] Arino, J. 和 Portet, S. (2020). COVID-19 的简单模型. Infect. Dis. Model. 5, 309–315.

- [2] Lynch, S. (2005). 血细胞种群模型分析. Int. J. of Bifurcation and Chaos 15, 2311–2316.

- [3] May, R. (1976). 具有非常复杂动力学的简单数学模型. Nature 261(5560), 459–467.

- [4] Ramos, J., Lynch, S., Jones, D.A. 和 Degens, H. (2017). 肌肉中的滞后（专题文章）. Int. J. of Bifurcation and Chaos 27(5560) 1730003, 1–16.

- [5] Tanner, J.T. (1975). 猎物和捕食者种群的稳定性及内禀增长率. Ecology 56, 855–867.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_114_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 化学

化学是科学的一个分支，涉及元素和化合物的性质、组成和结构，它们如何变化，以及它们变化时释放或吸收的能量。第一个示例使用矩阵和零空间向量来确定平衡化学反应方程式的系数。第二和第三个示例取自化学动力学，使用微分方程来确定给定时间后反应物和生成物的量。最后一个示例涵盖了氯化钾溶液中氯化银的溶解度中的共同离子效应。

### 目标与宗旨：

- 使用 Python 研究化学示例。

本章结束时，读者应能够

- 平衡化学反应方程式；
- 使用数值方法求解化学动力学问题；
- 绘制常见离子的溶解度曲线；
- 用现实世界的术语解释解。

### 7.1 平衡化学反应方程式

2010 年，Thorne [8] 演示了一种使用矩阵零空间方法的创新方法，该方法适用于所有化学反应方程式。我们将使用 Thorne 使用的相同简单示例来说明该方法，然后展示如何借助 Python 解决该问题。考虑以下化学反应方程式：

$x_1 \text{KI} + x_2 \text{KClO}_3 + x_3 \text{HCl} \rightleftharpoons x_4 \text{I}_2 + x_5 \text{H}_2\text{O} + x_6 \text{KCl}, \quad (7.1)$

其中 \(x_1\) 到 \(x_6\) 是待求系数，元素组成为：K 是钾，I 是碘，O 是氧，H 是氢，Cl 是氯。





#### 示例 7.1.1. 使用矩阵零空间法确定方程 (7.1) 中的系数 $x_1$ 至 $x_6$

解答。首先，我们为方程 (7.1) 构建一个化学成分表，指示构成反应物（方程左侧）和生成物（方程右侧）的每种化学元素的原子数量。

#### 表 7.1 化学成分表

| 元素 | KI | KClO3 | HCl | I2 | H2O | KCl |
|---|---|---|---|---|---|---|
| K | 1 | 1 | 0 | 0 | 0 | 1 |
| I | 1 | 0 | 0 | 2 | 0 | 0 |
| O | 0 | 3 | 0 | 0 | 1 | 0 |
| H | 0 | 0 | 1 | 0 | 2 | 0 |
| Cl | 0 | 1 | 1 | 0 | 0 | 1 |

我们可以将化学成分表（见表 7.1）中的数字写成矩阵形式。化学成分矩阵，简称 CCM，写成如下：

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_116_0.png)

为了使矩阵成为方阵，我们构建一个增广化学成分矩阵，简称 ACCM，如下所示：

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_116_1.png)

使用 Python，我们可以求出该矩阵的逆矩阵，然后利用零空间向量（来自最后一列）来确定系数 $x_1$ 至 $x_6$，如 Program_7a.py 所示。请注意，每个向量元素都按绝对值最小的元素进行缩放（或除法），使得零空间向量中最小的数为一。负值和正值分别对应化学反应方程式左侧和右侧的系数。

```
# Program_7a.py: Compute the matrix null-space vector.
from sympy import Matrix
# Construct the augmented matrix.
ACCM=Matrix([[1,1,0,0,0,1],\
[1,0,0,2,0,0],\
[0,3,0,0,1,0],\
[0,0,1,0,2,0],\
[0,1,1,0,0,1],\
[0,0,0,0,0,1]])
print(ACCM)
invACCM=ACCM.inv() # Find the inverse matrix.
print(invACCM)
Nullv=invACCM.col(5) / min(abs(invACCM.col(5))) # Last column.
print(Nullv) # Scaled null-space vector.
```

解为，Nullv = Matrix([[-6], [-1], [-6], [3], [3], [7]])，得出

$x_1 = 6, x_2 = 1, x_3 = 6, x_4 = 3, x_5 = 3, x_6 = 7,$

平衡的化学反应方程式为

$6\text{KI} + \text{KClO}_3 + 6\text{HCl} \rightleftharpoons 3\text{I}_2 + 3\text{H}_2\text{O} + 7\text{KCl}.$

### 7.2 化学动力学

化学动力学是物理化学的一个分支，旨在理解反应速率。即使是最简单的化学反应也可能非常复杂且难以建模，物理状态、表面积、浓度、温度、压强、光吸收和催化剂的使用等因素，例如，都会影响反应速率。不幸的是，我们不能仅根据反应速率方程来写出化学反应的微分方程。有关更多信息，读者可参阅书籍 [5] 和 [6]。在本章中，我们将仅关注用于建模化学反应的微分方程。

#### 示例 7.2.1. 一氧化二氮与氧气在 25°C 下反应生成二氧化氮的化学方程式为

$2\text{NO} + \text{O}_2 \rightleftharpoons 2\text{NO}_2,$ (7.2)

该反应遵循质量作用定律。速率方程由下式给出

$\frac{dc}{dt} = k(a_0 - c)^2 \left(b_0 - \frac{c}{2}\right),$

其中 $c = [\text{NO}_2]$ 为二氧化氮的浓度，$k$ 为速率常数，$a_0$ 为 NO 的初始浓度，$b_0$ 为 $\text{O}_2$ 的初始浓度。已知 $k = 0.00713 \text{M}^{-1}\text{s}^{-1}$，$a_0 = 4\text{M}^{-1}$，$b_0 = 1\text{M}^{-1}$ 且 $c_0 = 0\text{M}^{-1}$，求时间 $t = 100$ 秒后二氧化氮的浓度。绘制解曲线。

解答。用于求解 100 秒后浓度并绘制解曲线的程序如下。我们使用 odeint 求解器对微分方程进行数值求解。

```
# Program_7b.py: Production of Nitrogen Dioxide.
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint
k , a0 , b0 , c0 = 0.00713 , 4 , 1 , 0
def ode(c , t):
    dcdt = k * (a0 - c)**2 * (b0 - c / 2)
    return dcdt
t = np.linspace(0 , 400 , 401) # t=[0,1,2,...,400]
c = odeint(ode , c0 , t)
plt.xlabel("Time (s)")
plt.ylabel("c(t) (M l^(-1))")
plt.title("Production of Nitrogen Dioxide")
plt.plot(t , c)
print("c(100) = ", c[100], "Moles per litre")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_118_0.png)

图 7.1 ODE 化学反应方程 (7.2) 的解曲线。该程序给出 c(100) = 1.828819 摩尔每升。

### 7.3 别洛乌索夫-扎布京斯基反应

振荡化学反应，如布雷-利夫哈夫斯基反应 [2]、布里格斯-劳彻反应 [3] 和别洛乌索夫-扎布京斯基（BZ）反应 [7]，为科学中的弛豫振荡提供了绝佳示例。BZ 反应的首次实验由鲍里斯·别洛乌索夫在 20 世纪 50 年代进行，其结果直到 1968 年才由扎布京斯基证实。遵循 Field 和 Noyes [4] 的方法，振荡 BZ 反应的化学速率方程写成如下：

| 反应 | 速率 |
| :--- | :--- |
| \(BrO_3^- + Br^- \rightarrow HBrO_2 + HOBr,\) | \(Rate = k_1[BrO_3^-][Br^-]\) |
| \(HBrO_2 + Br^- \rightarrow 2HOBr,\) | \(Rate = k_2[HBrO_2][Br^-]\) |
| \(BrO_3^- + HBrO_2 \rightarrow 2HBrO_2 + 2MOx,\) | \(Rate = k_3[BrO_3^-][HBrO_2]\) |
| \(2HBrO_2 \rightarrow BrO_3^- + HOBr,\) | \(Rate = k_4[HBrO_2]^2\) |
| \(OS + MOx \rightarrow \frac{1}{2}CBr^-,\) | \(Rate = k_5[OS][MOx]\) |

其中 OS 代表所有可氧化的有机物种，C 为常数。请注意，在第三个方程中，物种 HBrO2 促进其自身的生成，这一过程称为自催化。中间物种 x = [HBrO2]、y = [Br-] 和 z = [MOx] 浓度的反应速率方程为

$$
\begin{aligned}
\frac{dx}{dt} &= k_1ay - k_2xy + k_3ax - 2k_4x^2, \\
\frac{dy}{dt} &= -k_1ay - k_2xy + \frac{1}{2}Ck_5bz, \\
\frac{dz}{dt} &= 2k_3ax - k_5bz.
\end{aligned}
\tag{7.3}
$$

其中假设 $a = [\text{BrO}_3^-]$ 和 $b = [\text{OS}]$ 为常数，$[\text{MOx}]$ 代表氧化态的金属离子催化剂。采用变换

$$
X = \frac{2k_4x}{k_5a}, \quad Y = \frac{2ky}{k_3a}, \quad Z = \frac{k_5k_5bz}{(k_3a)^2}, \quad \tau = k_3bt,
$$

系统 (7.3) 变为

$$
\begin{aligned}
\frac{dX}{d\tau} &= \frac{qY - XY + X(1 - X)}{\epsilon_1}, \\
\frac{dY}{d\tau} &= \frac{-qY - XY + CZ}{\epsilon_2}, \\
\frac{dZ}{d\tau} &= X - Z.
\end{aligned}
\tag{7.4}
$$

其中 X、Y、Z 分别为亚溴酸、溴离子和铈离子的浓度，$\epsilon_1 = \frac{k_b}{k_5 a}$，$\epsilon_2 = \frac{2 k_b k_5}{k_2 k_5 a}$，且 $q = \frac{2 k_b k_4}{k_2 k_5}$。

#### 示例 7.3.1. 使用无量纲系统 (7.4)，在 0 <= t <= 50 范围内绘制相对浓度 X、Y、Z，已知 X(0) = 0，Y(0) = 0，Z(0) = 0.1，$\epsilon_1 = 0.0099$，$\epsilon_2 = 2.4802 \times 10^{-5}$，$q = 3.1746 \times 10^{-5}$ 且 C = 1。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_120_0.png)

图 7.2 刚性 BZ ODE (7.4) 的周期性行为。从物理上看，澄清的溶液会变成深粉色，然后在接下来的 10 秒内变得越来越清澈，然后又突然变成深粉色。这一过程以振荡方式持续进行。它常在大学化学实验室的开放日上展示。

解答。这是一个刚性 ODE 系统（该系统包含大参数和小参数），解析方法难以处理。求解该系统的唯一方法是使用 Python 等软件包的数值方法。下面列出了 Python 程序，振荡解如图 7.2 所示。

```
# Program_7c.py: The Belousov-Zhabotinski Reaction.
import numpy as np
from scipy.integrate import odeint
import matplotlib.pyplot as plt
# B_Z parameters and initial conditions.
q, f, eps1, eps2 = 3.1746e-5, 1, 0.0099, 2.4802e-5
x0, y0, z0 = 0, 0.1
# Maximum time point and total number of time points.
tmax, n = 50, 10000
def B_ZReaction(X,t,q,f,eps1,eps2):
    x, y, z = X
    dx = (q*y - x*y + x*(1 - x))/eps1
    dy = ( - q*y - x*y + f*z)/eps2
    dz = x - z
    return dx, dy, dz
t = np.linspace(0, tmax, n)
f = odeint(B_ZReaction, (x0, y0, z0), t, args=((q,f,eps1,eps2)))
x, y, z = f.T
# Plot time series.
fig = plt.figure(figsize=(10,3))
fig.subplots_adjust(wspace = 0.5, hspace = 0.3)
ax1 = fig.add_subplot(1,3,1)
ax1.set_title("Relative concentration bromous acid", fontsize=10)
ax2 = fig.add_subplot(1,3,2)
ax2.set_title("Relative concentration bromide ions", fontsize=10)




```
ax3 = fig.add_subplot(1,3,3)
ax3.set_title("Relative concentration cerium ions", fontsize=10)
ax1.plot(t, x, "-b")
ax2.plot(t, y, "-r")
ax3.plot(t, z, "-m")
plt.show()
```

### 7.4 溶解度中的同离子效应

氯化银（AgCl）是一种重要的感光无机材料，用于摄影，也用于解毒剂、抗菌剂、个人除臭剂、伤口愈合材料和水处理等。在自然界中，它以角银矿形式存在，然而，在实验室中可以通过沉淀和同离子效应轻松制备。氯化银是一种白色结晶固体，溶解度较低。它在水溶液中电离较弱，并存在平衡：

$$ \text{AgCl}(s) \rightleftharpoons \text{Ag}^+(aq) + \text{Cl}^-(aq) $$

其中 \((s)\) 表示固态，\((aq)\) 表示水溶液态。该反应的溶度积平衡常数 \(K_{SP}\) 为：

$$ K_{SP} = [\text{Ag}^+] \times [\text{Cl}^-] \qquad \text{(7.5)} $$

如果只考虑此反应，则我们预测沉淀的溶解度 \(S_{\text{AgCl}}\) 由以下公式给出：

$$ S_{\text{AgCl}} = [\text{Ag}^+] = \frac{K_{SP}}{[\text{Cl}^-]} \qquad \text{(7.6)} $$

#### 定义 7.4.1.
勒夏特列原理指出，如果对处于平衡状态的反应体系施加应力，净反应将朝着缓解应力的方向进行。

#### 示例 7.4.1.
确定 AgCl 在 0.1 M 氯化钾 KCl(aq) 中的摩尔溶解度，设为 \(x\)。

**解答。** KCl 是一种易溶盐，会完全溶解为 \(\text{K}^+(aq)\) 和 \(\text{Cl}^-(aq)\)，每种离子的浓度均为 0.1 M。我们使用初始-变化-平衡（ICE）表，见表 7.2。

表 7.2 AgCl 在 0.1M KCl 中的解离

| | [Ag⁺] | [Cl⁻] |
|---|---|---|
| 初始 (I) | 0 | 0.1 |
| 变化 (C) | +x | +x |
| 平衡 (E) | x | 0.1 + x |

AgCl 的 \(K_{SP}\) 为常数 \(1.82 \times 10^{-10}\)，因此，在平衡时：

$K_{SP} = [Ag^+][Cl^-] = x(0.1+x)$

该二次方程的一个解为

$x = 1.82 \times 10^{-9} M.$

AgCl 在 0.1M KCl(aq) 中的摩尔溶解度远低于纯水中的溶解度（\(1.33 \times 10^{-5}\) M），这符合勒夏特列原理的预测。

由这些方程可得出三个联立方程：

- 第一个方程：\([Ag^+] \times [Cl^-] = K_{SP}\)。
- 第二个方程：\([Ag^+] + [K^+] = [Cl^-]\)。
- 第三个方程：\([K^+] = [K^+]\)。

这些方程可以使用 Python 中的 fsolve 函数求解。

#### 示例 7.4.2.
假设氯化银浸没在氯化钾溶液中。使用 Python 绘制 \(\log(S_{\text{AgCl}})\) 随氯化钾浓度变化的图表，范围为 \(0 \le [KCl] \le 0.1\) 莫尔/升。

解答。绘制图 7.3 的程序如下所示。

```
# Program_7d.py: Common Ion Effect Silver Chloride and Potassium Chloride.
import numpy as np
import matplotlib.pyplot as plt
import scipy.optimize as opt
numpoints = 100
Ag_0 , AgCl2_0 , Cl_0 , K_0 = 0 , 0 , 0.1 , 0.1
initparams = (Ag_0 , Cl_0 , K_0)
def AgCl_sol(concentrations):
    (Ag, Cl, K) = concentrations
    firstEq = Ag * Cl - 1.82E-10
    secondEq = Ag + K - Cl
    thirdEq = K - K
    return[firstEq, secondEq, thirdEq]
solution = opt.fsolve(AgCl_sol,initparams)
solubility = "{:.2E}".format(solution[0])
print("When [KCl] is", K_0, "M, AgCl solubility is", solubility)
logxrange = np.logspace(-5, -1 , num = numpoints)
#Below are the starting points, with Ag+ = 0, K+ and Cl- = x-range
guess_array = tuple(zip(np.zeros(numpoints),logxrange,logxrange))
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_123_0.png)

图 7.3 AgCl 溶解度随 KCl 浓度的变化。

```
out_array , Ag_conc , Cl_conc , K_conc = [] , [] , [] , []
for num in range(0 , numpoints):
    out_array.append(list(opt.fsolve(AgCl_sol, guess_array[num])))
    Ag_conc.append(out_array[num][0])
    Cl_conc.append(out_array[num][1])
    K_conc.append(out_array[num][2])
plt.plot(K_conc,np.log10(Ag_conc),"r.")
plt.title("AgCl solubility vs KCl concentration")
plt.xlabel("KCl concentration (Moles per litre)")
plt.ylabel("Log(AgCl) solubility")
plt.show()
```

方程 (7.6) 表明，通过加入大量过量的 Cl⁻ 离子可以最大限度地减少溶解度损失。事实上，加入大量过量的氯离子实际上会增加沉淀的溶解度。其原因是银离子也会形成一系列可溶的银-氯金属-配体络合物。通过添加一个方程，见 (7.7)，溶解度曲线的真实图像开始形成，如图 7.4 所示。

Ag⁺(aq) + 2Cl⁻(aq) ⇌ AgCl₂⁻(aq),
(7.7)

其中 \(K_F = 1.78 \times 10^{-5}\)。读者将在下一节的练习中被要求证明这一点。关于同离子效应及其在化学中的应用的最新综述文章，读者可参阅 [1]。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_124_0.png)

图 7.4 AgCl 溶解度随 KCl 浓度变化的真实图像。

### 练习

#### 7.1
使用矩阵零空间法确定化学反应方程式中的系数 \(x_1\) 到 \(x_5\)：

\(x_1\text{NaHCO}_3 + x_2\text{H}_3\text{C}_6\text{H}_5\text{O}_7 \rightleftharpoons x_3\text{Na}_3\text{C}_6\text{H}_5\text{O}_7 + x_4\text{H}_2\text{O} + x_5\text{CO}_2\).

列出涉及的化学元素。

#### 7.2
模型催化反应的常微分方程组为：

\(\text{A} + \text{X} \xrightarrow{k_1} \text{R} + \text{Y} \quad \text{B} + \text{Y} \xrightarrow{k_2} \text{S} + \text{X} \quad \Rightarrow \text{A} + \text{B} \rightarrow \text{R} + \text{S},\)

给出如下

\(\frac{da}{dt} = -k_1 ax, \frac{db}{dt} = -k_2 by, \frac{dx}{dt} = -k_1 ax + k_2 by, \frac{dy}{dt} = k_1 ax - k_2 by,\)

其中 \(A\) 和 \(B\) 为反应物，\(X\) 和 \(Y\) 为催化剂，浓度分别为 \(a, b, x\) 和 \(y\)。生成物为 \(R\) 和 \(S\)。已知 \(k_1 = 0.1, k_2 = 0.05, a_0 = b_0 = x_0 = 1\) 且 \(y_0 = 0\)，绘制 \(0 \le t \le 250\) 的解曲线。关于长期浓度 \(x\) 和 \(y\)，你可以说些什么？

#### 7.3
模拟臭氧生成的 Chapman 循环的化学速率方程为

O2 + hv → O + O, 速率 = k1,
O2 + O + M → O3 + M, 速率 = k2,
O3 + hv → O2 + O, 速率 = k3,
O + O3 → O2 + O2, 速率 = k4，

其中 O 为单线态氧，O2 为氧气，O3 为臭氧。物种 \(x = [O]\), \(y = [O2]\) 和 \(z = [O3]\) 的反应速率方程为

ẋ = 2k1y + k3z - k2xy[M] - k4xz,
ẏ = k2z + 2k4xz - k1y - k2xy[M],
ż = k2xy[M] - k3z - k4xz.

这是另一个刚性常微分方程组。已知 \([M] = 9e17\), \(k1 = 3e-12\), \(k2 = 1.22e-33\), \(k3 = 5.5e-4\), \(k4 = 6.86e-16\), \(x(0) = 4e16\), \(y(0) = 2e16\) 和 \(z(0) = 2e16\)，证明达到的稳态为 \([O] = 4.6806e7\), \([O2] = 6.999e16\) 和 \([O3] = 6.5339e12\)。

#### 7.4
通过添加方程 (7.7) 使用 Python 复现图 7.4。

读者应注意，还需要考虑其他化学离子方程式。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

### 延伸阅读

- [1] Ayugo, P.C., Ezungwu, M.I. 和 Eze, F.I. (2020). 化学中同离子效应原理及其应用. J. Chem. Lett. 1(3), 77-83.
- [2] Bray, W.C. 和 Liebhafsky, H.A. (1931). 涉及过氧化氢和碘离子的反应. J. of the Amer. Chem. Soc. 53, 38-44.
- [3] Briggs, T.S. 和 Rauscher W.C. (1976). 一个振荡碘时钟. J. Chem. Ed. 50, 496.
- [4] Field, R. 和 Burger, M. (1985). 化学系统中的振荡与行波. Wiley, New York.
- [5] Houston, P.L. (2006). 化学动力学与反应动力学. Independently published.
- [6] Patil, M.K. 和 Patil, S.S.M. (2020). 化学动力学与光化学. Dover Publications, New York.
- [7] Scott, S.K. (1994). *化学动力学中的振荡、波与混沌*. Oxford University Press, Oxford.
- [8] Thorne, L.R. (2010). 平衡化学反应方程的一种创新方法：确定矩阵零空间的简化矩阵反演技术. *Chem. Educator* 15, 304-308.





## 数据科学

数据科学是结合编程、统计学、数学和领域专业知识来处理数据的研究领域。有许多优秀的 Python 书籍涵盖了该主题，例如 [5]、[7]、[9] 和 [12]。请注意，数据科学还涵盖机器学习和深度学习，这些内容在本书的最后部分介绍。读者首先了解用于处理数据帧的 Pandas 库，然后介绍线性规划的优化问题，在第三部分中介绍 k-means 聚类作为一种无监督学习形式。最后一部分介绍用于对数据进行预测的分类决策树，章节末尾的练习中还有一个回归决策树的示例。

### 目标与目的：

- 使用 Pandas 中的数据帧显示和处理数据。
- 介绍线性规划，包括单纯形法。
- 使用无监督学习对数据进行聚类。
- 介绍决策树。

本章结束时，读者应能够

- 使用 Pandas 创建用于数据科学的数据帧。
- 在线性规划中绘制可行域并求解优化问题。
- 使用 k-means 聚类对数据进行排序。
- 创建决策树以进行预测。

### 8.1 PANDAS 简介

Pandas（Python 数据分析）是一个开源 Python 包，用于解决数据科学中的广泛问题。有关更详细的信息，读者可参阅以下 URL：

https://pandas.pydata.org。

为了说明 Pandas 的多种用途，请考虑以下示例。

**示例 8.1.1.** 一家制药公司正在使用 20 名志愿者，在一个月的时间里评估一种减肥药物的疗效。药物在一天给 10 名志愿者服用，另一天给另外 10 名志愿者服用。图 8.1 显示了数据帧，第 1 列给出药物给药日期，第 2 列显示药物剂量（毫克），第 3 列列出志愿者的性别，第 4 列列出他们的体重（千克），最后一列显示药物的疗效，目标是一个月内减轻一千克体重。使用 Pandas 创建此数据帧。

**解答。** 图 8.1 显示了运行下面列出的 Program_8a.py 生成的数据帧。请注意，有两个数据帧被连接在一起。该程序展示了如何创建可转换为类似系列格式的对象字典。字典由键值对组成，例如，在第 0 行中，键“Date”（2022-01-10）有一个值对“Dosage (mg)”。数据帧的列具有不同的数据类型，下面的示例中说明了数据的操作。

```
# Program_8a.py: Create a data frame for drug efficacy.
import numpy as np
import pandas as pd
df1=pd.DataFrame({
    "Date": pd.Timestamp("20220125"),
    "Dosage (mg)": np.array(list(range(2,22,2))),
    "Sex" : pd.Categorical(["F","F","F","M","F","M","M",
    "M","F","F","F","F","M","M"]),
    "Weight (Kg)" : pd.Series([52.2,65.8,80.7,53.5,40.9,
    52.2,64.4,61.7,53.5,61.2],
    dtype="float32"),
    "Efficacy (%)" : pd.Series([0,0,0,0,5,
    20,90,100,100,100],dtype="int32")
})
df2=pd.DataFrame({
    "Date": pd.Timestamp("20220126"),
    "Dosage (mg)": np.array(list(range(22,42,2))),
    "Sex" : pd.Categorical(["M","M","F","M","M",
    "F","M","F","F","F","M"]),
    "Weight (Kg)" : pd.Series([61.2,72.6,59.0,67.1,56.2,
    61.2,78.0,45.3,54.4,88.9],
    dtype="float32"),
    "Efficacy (%)" : pd.Series([
```

|   | 日期       | 剂量 (mg) | 性别 | 体重 (Kg) | 疗效 (%) |
|---|------------|-----------|------|-----------|----------|
| 0 | 2022-01-25 | 2         | F    | 52.200001 | 0        |
| 1 | 2022-01-25 | 4         | F    | 65.800003 | 0        |
| 2 | 2022-01-25 | 6         | M    | 80.699997 | 0        |
| 3 | 2022-01-25 | 8         | F    | 53.500000 | 0        |
| 4 | 2022-01-25 | 10        | M    | 40.900002 | 5        |
| 5 | 2022-01-25 | 12        | M    | 52.200001 | 20       |
| 6 | 2022-01-25 | 14        | F    | 64.400002 | 90       |
| 7 | 2022-01-25 | 16        | F    | 61.700001 | 100      |
| 8 | 2022-01-25 | 18        | F    | 53.500000 | 100      |
| 9 | 2022-01-25 | 20        | M    | 61.200001 | 100      |
| 10| 2022-01-26 | 22        | M    | 86.199997 | 70       |
| 11| 2022-01-26 | 24        | M    | 72.599998 | 65       |
| 12| 2022-01-26 | 26        | F    | 59.000000 | 55       |
| 13| 2022-01-26 | 28        | M    | 67.099998 | 50       |
| 14| 2022-01-26 | 30        | M    | 56.200001 | 50       |
| 15| 2022-01-26 | 32        | F    | 61.200001 | 45       |
| 16| 2022-01-26 | 34        | M    | 78.000000 | 10       |
| 17| 2022-01-26 | 36        | F    | 45.299999 | 0        |
| 18| 2022-01-26 | 38        | F    | 54.400002 | 0        |
| 19| 2022-01-26 | 40        | M    | 88.900002 | 0        |

图 8.1 药物疗效的 Pandas 数据帧。该数据帧是使用 Program_8a.py 生成的。

```
70,65,55,50,50,
45,10,0,0,0],dtype="int32")
})
df = pd.concat([df1 , df2] , ignore_index = True)
df
```

将通过示例说明 Pandas 的一些基本功能。读者应按顺序执行命令，以充分理解函数的作用。

| Python 命令行 | 注释 |
|---|---|
| In[1]: df.dtypes | # 列出列的数据类型。 |
| In[2]: df.head() | # 列出 df 的前 5 行。 |
| In[3]: df.head(10) | # 列出 df 的前 10 行。 |
| In[4]: df.tail(3) | # 列出 df 的最后 3 行。 |
| In[5]: df.index | # 列出范围索引。 |
| In[6]: df.columns | # 列出列标题。 |
| In[7]: df.describe | # 数值列的统计信息。 |
| In[8]: df["Dosage (mg)"] | # 选择单列。 |
| In[9]: df.sort_values(by="Weight (Kg)") | # 按一列对数据进行排序。 |
| In[10]: df.loc[ : 3 ] | # 切片行。 |
| In[11]: df[12 : ] | # 切片行。 |
| In[12]: df.iloc[19] | # 列出索引 19 的数据。 |
| In[13]: df.iloc[1 : 3 , 0 : 2] | # 使用索引切片行和列。 |
| In[14]: df.iat[2 , 2] | # 第 3 行，第 3 列的数据。 |
| In[15]: df[df["Weight (Kg)"]>60] | # 体重大于 60kg。 |
| In[16]: df.to_csv("Drug_Trial.csv") | # 写入 csv 文件。 |
| In[17]: pd.read_csv("Drug_Trial.csv") | # 加载 csv 文件。 |
| In[18]: df.to_excel("Drug_Trial.xlsx") | # 写入 excel 文件。 |
| In[19]: df.T | # 转置数据。 |
| In[20]: df.dropna() | # 删除包含 NaN 条目的行。 |

### 8.2 线性规划

线性规划是数学中的一种优化技术，其中线性函数受到某些约束。这些方法在制造、工程、金融、食品和农业、运输以及能源等领域被大量使用，例如。

有关更多详细信息，读者可参阅 [8] 和 [11]。一些使用的方法可以通过简单示例来说明。

Example 8.2.1. 一家电子制造商库存有 1500 个电容器、2000 个电阻器和 1200 个晶体管。他们生产两种类型的电路。电路 A 需要 10 个电容器、20 个电阻器和 10 个晶体管，而电路 B 需要 30 个电容器、10 个电阻器和 20 个晶体管。一个电路 A 的利润为 5 美元，一个电路 B 的利润为 12 美元。绘制可行域，并确定公司应生产多少个每种电路以最大化利润？

Solution. 假设 A 型和 B 型电路的数量分别为 $x$ 和 $y$。那么，利润或目标函数 $P$（以美元计）可以表示为：

$P = 5x + 12y.$ (8.1)

由于电容器、电阻器和晶体管数量的限制，约束方程为

$10x + 30y \le 1500, \quad 20x + 10y \le 2000, \quad 10x + 20y \le 1200,$ (8.2)

以及

$x \ge 0, \quad y \ge 0.$ (8.3)

Program_8b.py 用于绘制可行域，指示所有可能的可行解集合，使用方程 (8.2) 和 (8.3)。图 8.2 显示了用灰色阴影表示的可行域，顶点位于 $A = (0, 50), B = (60, 30), C = (93\frac{1}{3}, 13\frac{1}{3})$ 和 $D = (100, 0)$。这些点可以在 Python 中轻松计算。为了最大化方程 (8.1) 中的利润函数 $P$，只需检查当直线 $P = 5x + 12y$ 经过顶点 $A, B, C$ 和 $D$ 时 $P$ 的值。当直线经过点 $B$ 时，利润最大，其值为 $P_{max} = 5(60) + 12(30) = 660$ 美元。

```
# Program_8b.py: Plotting the feasibility region and maximizing profit.
# Maximize P = 5x+12y, given 20x+10y<=2000, 10x+20y<=1200,10x+30y<=1500.
# x,y >= 0.
import numpy as np
import matplotlib.pyplot as plt
m = np.linspace(0,200,200)
x , y = np.meshgrid(m , m)
plt.imshow(((x==0) & (y>=0)) & (20*x+10*y<=2000) & (10*x+20*y<=1200) \
& (10*x+30*y<=1500)).astype(int) , extent=(x.min(),x.max(), \
y.min(),y.max()),origin="lower",cmap="Greys",alpha=0.3)

# Plot the constraint lines.
x = np.linspace(0, 200, 200)
y1 = (-20*x+2000) / 10
```



![](img/ec6a40196ba6c0ab28d228afc7eab7d9_132_0.png)

图 8.2 线性规划，绘制示例 8.2.1 的可行域。在此例中，顶点 A-D 指示边界线的交点，并用于确定最大值。

```python
y2 = (-10*x+1200) / 20
y3 = (-10*x+1500) / 30
plt.rcParams["font.size"] = "14"
plt.plot(x, y1, label=r"$20x+10y \leq 2000$", linewidth = 4)
plt.plot(x, y2, label=r"$10x+20y \leq 1200$", linewidth = 4)
plt.plot(x, y3, label=r"$10x+30y \leq 1500$", linewidth = 4)
# The maximum profit line.
# plt.plot(x , (-5 * x + 660) / 12 , label = r"$P_{max}=5x+12y$")
plt.xlim(0,150)
plt.ylim(0,100)
plt.xlabel("x")
plt.ylabel("y")
plt.legend()
plt.show()
```

单纯形法由 George Dantzig 于 20 世纪 40 年代末发明 [2]，用于求解线性规划问题。这些问题可以通过松弛变量、单纯形表和主元变量手工求解，更多详情见 [3] 等。在 Python 中，可以使用 scipy 库中的 linprog 函数求解这些问题。第一个示例是一个最小化问题。

#### 示例 8.2.2

一家小型石油公司拥有两家炼油厂。炼油厂 A 和 B 的运营成本分别为每天 20,000 美元和 25,000 美元。炼油厂 A 分别生产 400、300 和 200 桶高级、中级和低级油。炼油厂 B 的相应数值为 300、400 和 500 桶。公司的订单总量分别为 25,000、27,000 和 30,000 桶高级、中级和低级油。编写一个 Python 程序来计算最小成本，并指出任何过剩产量。

解。假设 $x$ 和 $y$ 分别为运行炼油厂 A 和 B 的天数。对于此问题，我们需要最小化成本（或目标）函数：$C = 20,000x + 25,000y,$ (8.4)

受约束条件限制：$400x + 300y \ge 25000, \quad 300x + 400y \ge 27000, \quad 200x + 500y \ge 30000, \quad (8.5)$

且 $x \ge 0, \quad y \ge 0. \quad (8.6)$

Program_8c.py 列出了解决此优化问题的代码。请注意，linprog 函数仅求解最小化问题，其中约束仅涉及小于或等于的不等式。请注意：$400x + 300y \ge 25000$ 等效于 $-400x - 300y \le -25000$，例如。使用方程 (8.4) 至 (8.6)，程序输出如下。当炼油厂 A 和 B 分别运行 25 天和 50 天时（参见 x: array），可实现 1,750,000 美元的最小成本（参见 fun:）。有 500 桶中级油的过剩产量（参见 slack）。

```python
# from Program_8c.py: Simplex Method to Minimize Cost.
from scipy.optimize import linprog
obj = [20000, 25000]  # Minimize C = 20000x + 25000y.
lhs_ineq = [[-400, -300], # 400x + 300y.
            [-300, -400], # 300x + 400y
            [-200, -500]] # 200x + 500y.
rhs_ineq = [-25000, # Constraint inequality 1.
            -27000,
            -30000] # Constraint inequality 2.
bnd = [(0, float("inf")), (0, float("inf"))] # Bounds.
opt = linprog(c=obj, A_ub=lhs_ineq, b_ub=rhs_ineq, bounds=bnd,
              method="revised simplex")
opt
```

```
Solution output:
con: array([], dtype=float64)
fun: 1750000.0
message: 'Optimization terminated successfully.'
nit: 3
slack: array([ 0., 500., 0.])
status: 0
success: True
x: array([25., 50.])
```

#### 示例 8.2.3

使用 linprog 函数求解以下优化问题。

最大化目标函数：

$z = x_1 - x_2 + 3x_3.$ (8.7)

受约束条件限制：

$x_1 + x_2 \le 20, \quad x_2 + x_3 \ge 10, \quad x_1 + x_3 = 5,$ (8.8)

且

$x_1 \ge 0, \quad x_2 \ge 0, \quad x_3 \ge 0.$ (8.9)

解。最大化方程 (8.7) 中的 $z$ 等价于最小化 $-z = -x_1 + x_2 - 3x_3$。Program_8d.py 列出了求解此优化问题的程序，约束条件列于方程 (8.8) 和 (8.9) 中。输出列于程序下方。$z$ 的最大值为 $z=10$，当 $x_1 = 0$、$x_2 = 5$ 和 $x_3 = 5$ 时发生此情况。

```python
# Program_8d.py: Simplex method for a maximize problem.
from scipy.optimize import linprog
obj = [-1, 1, -3]    # Maximize -P = -x1 + x2 - 3x3.
                     # Maximize P = x1 - x2 + 3x3.
lhs_ineq = [[ 1,  1,  0],  # x1 + x2.
            [ 0, -1, -1]]  # -x2 - x3.
rhs_ineq = [20,      # Constraint inequality 1.
            -10]     # Constraint inequality 2.
lhs_eq = [[1, 0, 1]]  # x1 + x3.
rhs_eq = [5]         # Constraint equation.
# Bounds of x1, x2, x3.
bnd = [(0, float("inf")), (0, float("inf")) , (0, float("inf"))]
opt = linprog(c=obj, A_ub=lhs_ineq, b_ub=rhs_ineq,
              A_eq=lhs_eq, b_eq=rhs_eq, bounds=bnd,
              method="revised simplex")
opt
```

解输出：

```
con: array([0.])
fun: -10.0
message: 'Optimization terminated successfully.'
nit: 2
slack: array([15., 0.])
status: 0
success: True
x: array([0., 5., 5.])
```

### 8.3 K-均值聚类

K-均值聚类是一种无监督学习方法，属于 Python 中的 scikit-learn (sklearn) 数据分析库的一部分。scikit-learn 的 URL 为 https://scikit-learn.org。

众多应用包括分类、回归、聚类、降维、模型选择和预处理等。本章节将探讨使用 k-均值算法的单一聚类应用，其中数据被分割为 k 个非重叠子组（簇），数据点到簇质心的距离最小。读者可参考书籍 [1] 和 [4] 了解理论、算法和应用。

#### 示例 8.3.1

通过 Keras 加载 Boston 房价数据，并探讨数据第五列前 100 个数据点（氧化氮浓度）的聚类情况。

解。Program_8e.ipynb 从第五列加载 Boston 房价数据，并应用肘部法来确定数据中关于平方误差之和的可能簇数量。图 8.3(a) 显示数据点的分布，图 8.3(b) 显示簇数与平方误差之和的关系。

```python
# Program_8e.ipynb: K-means clustering and the elbow method.
# Run program in Google Colab.
import tensorflow as tf
from tensorflow import keras
import numpy as np
import matplotlib.pyplot as plt
from keras.datasets import boston_housing
(x_train,y_train)=boston_housing.load_data(path="boston_housing.npz",\
test_split=0.2,seed=113)
num_houses , datacol = 100 , 5
plt.scatter(x_train[0][:,datacol][1:num_houses],y_train[1][1:\
num_houses],marker="+")
plt.rcParams["font.size"] = "18"
plt.xlabel("Nitrous Oxide Concentration (Column 5)")
plt.ylabel("Value of Houses")
plt.show()
X = np.vstack((x_train[0][:,datacol][1:num_houses] , y_train[1]\
[1:num_houses])).T
import seaborn as sns
from sklearn.cluster import KMeans
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_136_0.png)

图 8.3 (a) Boston 房价数据第五列的数据。(b) 用于确定簇数量的肘部法。

```python
elbow=[]
for i in range(1, 20):
    kmeans = KMeans(n_clusters=i,init="k-means++",random_state=101)
    kmeans.fit(X)
    elbow.append(kmeans.inertia_)
sns.lineplot(range(1, 20), elbow,color="blue")
plt.rcParams.update({"figure.figsize":(10,7.5), "figure.dpi":100})
plt.title("ELBOW METHOD")
plt.xlabel("Numbers of Clusters")
plt.ylabel("Sum of Squared Errors")
plt.show()
```

Program_8f.ipynb 列出了用于确定簇数量的均值漂移聚类算法程序，图 8.4(a) 显示了 6 个簇集。Program_8g.ipynb 绘制了经验协方差、稳健协方差和单类支持向量机 (OCSVM) 的包络曲线，以检测罕见事件。图 8.4(b) 显示了 Boston 房价数据第五列真实数据集上的异常值检测。

```python
# Program_8f.ipynb: Mean Shift Clustering Algorithm.
import tensorflow as tf
from tensorflow import keras
import numpy as np
import matplotlib.pyplot as plt
from keras.datasets import boston_housing
from sklearn.cluster import MeanShift, estimate_bandwidth
from sklearn.datasets import make_blobs
(x_train,y_train)=boston_housing.load_data(path="boston_housing.npz", \
test_split=0.2,seed=113)
num_houses , datacol = 100 , 5
plt.scatter(x_train[0:,:datacol][1:num_houses],y_train[1][1: \
num_houses],marker="+")
```





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_137_0.png)

图 8.4 (a) 均值漂移聚类算法的六个聚类集。 (b) 用于检测罕见事件的经验协方差、稳健协方差和 OCSVM 的包络曲线。

```python
# The following bandwidth can be automatically detected using
X = np.vstack((x_train[0][:, datacol][1:num_houses]) , \
    y_train[1][1:num_houses])).T
bandwidth = estimate_bandwidth(X, quantile=0.2, n_samples=100)
ms = MeanShift(bandwidth=bandwidth, bin_seeding=True)
ms.fit(X)
labels = ms.labels_
cluster_centers = ms.cluster_centers_
labels_unique = np.unique(labels)
n_clusters_ = len(labels_unique)
print("number of estimated clusters : %d" % n_clusters_)
import matplotlib.pyplot as plt
from itertools import cycle
plt.figure(1)
plt.clf()
colors = cycle("bgrcmykbgrcmykbgrcmykbgrcmyk")
for k, col in zip(range(n_clusters_), colors):
    my_members = labels == k
    cluster_center = cluster_centers[k]
    plt.plot(X[my_members, 0], X[my_members, 1], col + ".")
    plt.plot(
    cluster_center[0],
    cluster_center[1],
    "o",
    markerfacecolor=col,
    markeredgecolor="k",
    markersize=14)
fs = 20
plt.title("Estimated number of clusters: %d" % n_clusters_,fontsize=fs)
plt.xlabel("Numbers of Clusters",fontsize = fs)
plt.ylabel("Sum of Squared Errors",fontsize = fs)
plt.show()
```

```python
# Program_8g.ipynb: Elliptic envelopes and OCSVM.
# Run Program_8f.ipynb in same notebook first.
import numpy as np
from sklearn.covariance import EllipticEnvelope
from sklearn.svm import OneClassSVM
import matplotlib.pyplot as plt
import matplotlib.font_manager
# Define "classifiers" to be used
classifiers = {
    "Empirical Covariance": EllipticEnvelope(support_fraction=1.0, \\
    contamination=0.25),
    "Robust Covariance (Minimum Covariance Determinant)": \\
    EllipticEnvelope(contamination=0.25),
    "OCSVM": OneClassSVM(nu=0.25, gamma=0.35),
}
colors = ["r", "g", "b"]
legend1 = {}
legend2 = {}
# Get data
X1 = np.vstack((x_train[0][:, datacol[1:num_houses] , \\
    y_train[1][1:num_houses]]).T
# Learn a frontier for outlier detection with several classifiers
xx1, yy1 = np.meshgrid(np.linspace(4,10,500), np.linspace(0,50,500))
for i, (clf_name, clf) in enumerate(classifiers.items()):
    plt.figure(i)
    clf.fit(X1)
    Z1 = clf.decision_function(np.c_[xx1.ravel(), yy1.ravel()])
    Z1 = Z1.reshape(xx1.shape)
    legend1[clf_name] = plt.contour(
    xx1, yy1, Z1, levels=[0], linewidths=2, colors=colors[i]
    )
legend1_values_list = list(legend1.values())
legend1_keys_list = list(legend1.keys())
# Plot the results (= shape of the data points cloud)
plt.figure() # two clusters
plt.title("Outlier detection on a real data set (Boston Housing)")
plt.scatter(X1[:, 0], X1[:, 1], color="black")
bbox_args = dict(boxstyle="round", fc="0.8")
arrow_args = dict(arrowstyle="->")
plt.annotate(
    "outlying points",
    xy=(5, 2),
    xycoords="data",
    textcoords="data",
    xytext=(5, 2),
    bbox=bbox_args,
    arrowprops=arrow_args,
)
plt.xlim((xx1.min(), xx1.max())))
plt.ylim((yy1.min(), yy1.max())))
plt.legend(
    legend1_values_list[0].collections[0],
    legend1_values_list[1].collections[0],
    legend1_values_list[2].collections[0],
    ),
(legend1_keys_list[0],legend1_keys_list[1],legend1_keys_list[2]),
loc="upper left",
prop=matplotlib.font_manager.FontProperties(size=11),
)
fs = 20
plt.title("Outlier detection on a real data set", fontsize=fs)
plt.xlabel("Attribute 5. Nitrous Oxide",fontsize = fs)
plt.ylabel("Mean Value",fontsize = fs)
plt.show()
```

### 8.4 决策树

决策树具有树状结构（倒置），可用于进行预测。在下面的简单示例中，分类决策树用于根据花瓣长度和花瓣宽度预测鸢尾花的物种。鸢尾花数据集中有三个物种，包括山鸢尾（setosa）、变色鸢尾（versicolor）和维吉尼亚鸢尾（virginica）。请注意，数据集还包括萼片长度和萼片宽度的数据，但包含这些数据将会产生一个大得多的决策树。

示例 8.4.1. 为 scikit-learn 鸢尾花数据集构建一个简单的决策树，并展示如何根据某些长度特征预测鸢尾花的物种。通过绘制混淆矩阵来说明决策树的效果。

解答。Program_8h.ipynb 用于绘制图 8.5 中的决策树。请注意，真值始终向左，假值始终向右。不等式中的数字是使用优化算法计算的。使用决策树，根据某些数据预测鸢尾花的物种非常容易。例如，给定 [萼片长度, 萼片宽度, 花瓣长度, 花瓣宽度] = [6.4, 4, 0.4]。从第一层（根节点）开始，因为花瓣长度大于 2.45 厘米，所以向右走。接下来，因为花瓣长度小于 4.75 厘米，所以走真值路径（向左）。花瓣宽度小于 1.65 厘米，因此我们再次向左，最终到达类别为 versicolor 的树叶。基尼指数范围从零到一。零值表示分类的纯度。从数学上讲，基尼指数（记为 gi）定义为 gi = 1 - \(\sum_{i=1}^k (p_i)^2\)，其中 p_i 是元素被分类为某个不同类别的概率。有关决策树的初学者指南，请参见 [10]，有关随机森林和决策树机器学习的可视化指南，请参见 [6]。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_140_0.png)

图 8.5 sklearn 鸢尾花数据集的决策树。可以仅使用花瓣长度和花瓣宽度对鸢尾花进行分类。

```python
# Program_8h.ipynb: Creating decision trees from a data frame and
# predicting output. Plotting a confusion matrix.
# Run the program in Google Colab.
import pandas as pd
import numpy as np
from sklearn import tree
from sklearn.datasets import load_iris
import graphviz
from sklearn import metrics
import seaborn as sns
import matplotlib.pyplot as plt

data = load_iris()
df = pd.DataFrame(data.data, columns = data.feature_names)
df["Species"] = data.target
target = np.unique(data.target)
target_names = np.unique(data.target_names)
targets = dict(zip(target, target_names))
df["Species"] = df["Species"].replace(targets)
x = df.drop(columns=["Species"])
y = df["Species"]
feature_names = x.columns
labels = y.unique()
# Create training and testing data.
from sklearn.model_selection import train_test_split
X_train, test_x, y_train, test_lab = \
train_test_split(x,y,test_size = 0.2,random_state = 42)
clf = tree.DecisionTreeClassifier(max_depth = 3, random_state = 42)
clf.fit(X_train, y_train)
dot_data = tree.export_graphviz(clf, out_file=None, \
    feature_names=data.feature_names, \
    class_names=data.target_names, \
    filled=True, rounded=True, \
    special_characters=True)
DTclf=clf.fit(X_train, y_train)
prediction = DTclf.predict([[6,4,4,0.4]])
print("Prediction for input [6,4,4,0.4] : ", prediction)
graph = graphviz.Source(dot_data)
# Plot a Confusion Matrix.
plt.figure(figsize=(10,6))
test_pred_DT = clf.predict(test_x)
confusion_matrix = metrics.confusion_matrix(test_lab, test_pred_DT)
matrix_df = pd.DataFrame(confusion_matrix)
ax = plt.axes()
sns.set(font_scale=2)
sns.heatmap(matrix_df, annot=True, fmt="g", ax=ax, cmap="viridis")
ax.set_title("Confusion Matrix - Decision Tree")
ax.set_xlabel("Predicted label", fontsize =20)
ax.set_xticklabels([""]+labels)
ax.set_ylabel("True label", fontsize=20)
ax.set_yticklabels(list(labels), rotation = 0)
plt.show()
# Plot the decision tree.
graph
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_142_0.png)

图 8.6 (a) 我女儿 Thalia Lynch 手绘的三种鸢尾花图片。 (b) 图 8.5 中绘制的决策树的混淆矩阵。混淆矩阵是一个用于定义分类算法性能的表格。在此示例中，性能看起来完美。

### 练习

8.1 使用 Python 为图 8.7 中体育馆的出勤人数和满意度评分创建一个数据框。将“日期”列设为索引。

8.2 (a) 使用示例 8.2.2 中的相同参数，绘制此优化问题的可行域。

(b) 使用 Python 和 linprog 函数来最大化函数：

```python
z = 20x_1 + 10x_2 + 15x_3,
```

受以下约束条件限制：

- $-3x_1 + 2x_2 + 5x_3 \le 55,$
- $-2x_1 + x_2 + x_3 \le 26,$
- $-x_1 + x_2 + 3x_3 \le 30,$
- $-5x_1 + 2x_2 + 4x_3 \le 57,$

其中

```python
x_1, x_2, x_3 \ge 0.
```





| Date | Day | Member Numbers | Staff Numbers | Member/Staff Ratio | Satisfaction (*1) |
|---|---|---|---|---|---|
| 2022-01-09 | 星期日 | 126 | 12 | 10.5 | 34.0 |
| 2022-01-10 | 星期一 | 34 | 6 | 5.7 | 58.0 |
| 2022-01-11 | 星期二 | 42 | 6 | 7.0 | 74.0 |
| 2022-01-12 | 星期三 | 100 | 12 | 8.3 | 54.0 |
| 2022-01-13 | 星期四 | 54 | 6 | 9.0 | 85.0 |
| 2022-01-14 | 星期五 | 41 | 6 | 6.8 | 88.0 |
| 2022-01-15 | 星期六 | 105 | 12 | 8.8 | 45.0 |

图 8.7 为期一周体育馆满意度评分的 Pandas 数据帧。“Date”列充当索引。

8.3 对波士顿房价数据中第 12 列（按城镇划分的师生比）数据，执行与示例 8.3.1 中相同的 k-means 聚类方法。你可以得出什么结论？

8.4 从 GitHub 加载 csv 文件“possum.csv”。仅使用标题为“hdlngth”（头长）、“skullw”（头骨宽）和“totlngth”（总长）的列，创建回归决策树以预测负鼠的年龄。决策树的最大深度为三，并按 70:30 的比例划分训练数据和测试数据。

练习题的解答可在此处找到：
https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

### 延伸阅读

- [1] Aggarwal, C.C. 和 Reddy, C.K.（编辑）。(2013)。数据聚类：算法与应用。CRC Press，博卡拉顿，佛罗里达州。
- [2] Dantzig, G.B. (1948)。线性规划，载于《未来数值分析问题》，现代计算机械与数值方法研讨会论文集，UCLA（7 月 29-31 日）；Appl. Math. 15，国家标准局 (1951)：18-21。
- [3] Ficken, F.A. (2015)。线性规划的单纯形法。Dover Publications，纽约。
- [4] Gan, G., Ma, C. 和 Wu, J. (2020)。数据聚类：理论、算法与应用，第 2 版。SIAM，费城。
- [5] Grus, J. (2019)。从零开始学数据科学：使用 Python 的原理，第 2 版。O’Reilly Media，塞巴斯托波尔，加利福尼亚州。
- [6] Hartsborn, S. (2016)。使用随机森林和决策树进行机器学习：初学者的可视化指南。Kindle 商店。
- [7] Klosterman, S. (2021)。使用 Python 进行数据科学项目：通过机器学习从真实数据中获得有价值的见解的案例研究方法，第 2 版。Packt Publishing，伯明翰。
- [8] Matousek, J. 和 Gartner, B. (2006)。理解和使用线性规划。Springer，纽约。
- [9] McKinney, W. (2017)。使用 Python 进行数据分析：使用 Pandas、NumPy 和 IPython 进行数据处理，第 2 版。O'Reilly Media，塞巴斯托波尔，加利福尼亚州。
- [10] Smith, C. 和 Koning, M. (2017)。决策树和随机森林：初学者的可视化介绍：使用决策树进行机器学习的简单指南。Blue Windmill Media。
- [11] Vanderbei, R.J. (2020)。线性规划：基础与扩展。Springer，纽约。
- [12] VanderPlas, J. (2017)。Python 数据科学手册：处理数据的基本工具。O'Reilly Media，塞巴斯托波尔，加利福尼亚州。

## 经济学

**经济学**是研究财富生产、消费和转移的科学。单个因素及个人决策影响的经济学归类为微观经济学，而通货膨胀、利率、国民生产率和失业率等大规模因素则归类为宏观经济学，并从整体上研究经济。第一个示例来自微观经济学，介绍了产量的一个简单示例。我们使用拉格朗日乘数法在成本限制条件下最大化产出。第二个示例取自宏观经济学，称为索洛-斯旺外生增长模型，用于监测经济产出随时间的变化。该模型由一个单一常微分方程组成，用于建模人均资本存量的演变。创建了一个交互式图表，以查看当模型参数变化时解曲线如何变化。第三个模型取自现代组合理论（MPT），马科维茨模型用于根据资产的预期收益（均值）和标准差（方差）分析随机组合组合，以提取有效组合。最后一个示例介绍了用于确定金融市场动态（特别是期权随时间变化的价格）的 Black-Scholes 模型。希腊字母是表示衍生品（例如期权）价格相对于基础股票价格、到期时间和基础股票隐含波动率的敏感性的量。该模型从头开始创建，结果可以与在线模型进行比较。

最近，经济学和金融数学领域出现了新的和令人兴奋的进展，2020 年，Bukhari 等人 [3] 报告使用基于长短期记忆的深度学习的人工智能（AI）使预测提高了 80%，2018 年，Drozdz 等人 [6] 使用多重分形曲线的多样性来显示股票之间不同程度的相关性。

### 目标与目的：

- 提供经济学中数学模型的示例。
- 使用拉格朗日乘数求解优化问题，
- 使用交互式图表查看参数如何影响模型；
- 使用 Black-Scholes 模型根据基础股票价格、到期时间和基础股票隐含波动率，确定看涨期权或看跌期权的公平价格或理论价值。

### 9.1 科布-道格拉斯产量模型

1928 年，科布和道格拉斯 [5] 为制造商建立了产量与成本之间关系的模型。考虑以下简单示例：

$Q(L, K) = AL^\alpha K^{1-\alpha}, \quad C(L, K) = wL + rK,$

其中，Q 是基于 L 和 K 的产品产量，L 和 K 分别代表劳动和资本，\(\alpha\) 和 \((1 - \alpha)\) 分别是劳动和资本的产出弹性，C 是建设成本，其中 w 是每小时劳动成本，r 是每吨产品成本。科布和道格拉斯描述了如何在给定成本下最大化产量，等价地，给定函数 Q(L, K)，你可以最小化 C(L, K)。这是一个可以使用拉格朗日乘数法 [8] 求解的优化问题，其定义如下。

定义 9.1.1. 要最大化（或最小化）多变量函数 f(x1, x2, ..., xn)，并受约束 g(x1, x2, ..., xn) = 0 限制，设置拉格朗日函数：

$L(x_1, x_2, ..., x_n, \lambda) = f(x_1, x_2, ..., x_n) - \lambda g(x_1, x_2, ..., x_n),$

并求解以下 n+1 个未知数的 n+1 个联立方程组：

\(\frac{\partial L}{\partial x_1} = \frac{\partial L}{\partial x_2} = \dots = \frac{\partial L}{\partial x_n} = 0, \quad g(x_1, x_2, ..., x_n) = 0.\)

这些方程的解决定了你所寻求的最大值（或最小值）。

示例 9.1.1. 考虑一家美国钢罐制造商，函数 Q(L, K) 和 C(L, K) 由以下给出：

$Q(L, K) = 200 L^{\frac{2}{3}} K^{\frac{1}{3}}, \quad C(L, K) = 20L + 750K, \quad (9.1)$

其中，劳动成本 w 为每小时 20 美元，钢材成本 r 为每吨 750 美元。绘制一张图，显示等成本线（显示总成本相同的所有投入组合）和等产量曲线（通过在改变 L 和 K 数量的同时产生相同产量的点集绘制的等高线），针对成本函数 (i) C1：20L + 750K = 10000，和 (ii) C2：20L + 750K = 20000。

解答。程序 9a.py 生成图 9.1 所示的等成本-等产量图。它使用拉格朗日乘数法确定切点。通过切点的曲线称为扩张路径。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_147_0.png)

图 9.1 产品科布-道格拉斯模型 (9.1) 的等成本-等产量图。给定的成本约束为 C1：20L + 750K = 10000，和 C2：20L + 750K = 20000。扩张路径是一条连接生产规模扩大时最优组合的曲线。对于科布-道格拉斯模型，该曲线是一条过原点的直线。

```python
# Program_9a.py: Cobb-Douglas Model of Production.
import numpy as np
import matplotlib.pyplot as plt
from sympy import symbols, diff, solve
L, K, lam = symbols("L K lam")
Lmax, Kmax = 2000, 200
w, r = 20, 170
Y = 200*L**(2/3)*K**(1/3)
C = 10000
Lagrange = Y - lam*(w*L + r*K - C)
L1 = diff(Lagrange, L)
L2 = diff(Lagrange, K)
L3 = w*L + r*K - C
sol = solve([L1, L2, L3], [L, K, lam])
Y1 = 200*sol[0][0]**(2/3)*sol[0][1]**(1/3)
C = 20000
Lagrange = Y - lam*(w*L + r*K - C)
L1 = diff(Lagrange, L)
L2 = diff(Lagrange, K)
```





```
L3 = w*L+r*K-C
sol=solve([L1,L2,L3],[L,K,lam])
Y2 = 200*sol[0][0]**(2/3)*sol[1]**(1/3)
Llist = np.linspace(0,Lmax, 1000)
Klist = np.linspace(0, Kmax, 120)
L, K = np.meshgrid(Llist, Klist)
plt.figure()
Z = 200*L**(2/3)*K**(1/3)
plt.contour(L,K,Z,[Y1,Y2],colors="red")
Z = 20*L+170*K
plt.contour(L,K,Z,[100000,20000],colors="blue")
plt.xlabel("L",fontsize=15)
plt.ylabel("K",fontsize=15)
plt.tick_params(labelsize=15)
plt.show()
```

### 9.2 索洛-斯旺经济增长模型

新古典索洛-斯旺增长模型用于研究资本份额、折旧率、人口增长率、储蓄率、技术变化和劳动参与率对经济增长的外生影响。ODE 为

\(\frac{dk(t)}{dt} = s(f(k(t))) - (n + \delta + g)k(t), \quad (9.2)\)

其中 \(k(t)\) 是资本密集度（单位有效劳动的资本存量），术语 \(s(f(k(t))\) 是单位有效劳动的实际投资，\(s\) 是储蓄率，第二项 \((n + \delta + g)k(t)\) 是盈亏平衡投资，表示防止 \(k\) 下降所需的投资额，而 \(n,\delta,g\) 分别代表人口增长、折旧和技术进步。在本模型中，我们采用标准的 Cobb-Douglas 生产函数 \(f(k(t)) = k(t)^\alpha\)，其中 \(0 < \alpha < 1\) 是资本份额。在最近的一篇论文中，Cassyials 和 Picasso [4] 通过纳入内生人口的动态，改进了 1950 年代的索洛和斯旺模型 [10]、[11]。

Example 9.2.1. Create an interactive plot (see Program.9b.py) for the solution curves of ODE (9.1) for parameter values, \(0 < \alpha < 1\), \(0 < \delta < 1\), \(0 < g < 0.1\), \(0 < n < 0.1\) and \(0 < s < 0.5\).

Solution. Program.9b.py produces the interactive plot shown in Figure 9.2.

```
# Program_9b.ipynb: The Solow-Swan Model of Economic Growth.
# Run program in Google Colab.
from __future__ import print_function
from ipywidgets import interact, interactive, fixed, interact_manual
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_149_0.png)

Figure 9.2 An interactive plot for the ODE (9.1) when \(\alpha = 0.7, \delta = 0.1, g = 0.04, n = 0.02\) and \(s = 0.3\). As the parameters vary, the capital intensity \(k(t)\) reaches different steady-states.

```
import ipywidgets as widgets
%matplotlib inline
from ipywidgets import interactive
import matplotlib.pyplot as plt
import numpy as np
from scipy.integrate import odeint

Tmax , Ylim = 100 , 10
def f(alpha , delta , g , n , s):
    def Solow_Swan(k,t):
        dkdt = s * k**alpha - (n + delta + g) * k
        return dkdt
k0 = 1
t = np.linspace(0,Tmax)
y = odeint(Solow_Swan,k0,t)
plt.ylim((0,Ylim))
```

```
plt.plot(t,y)
plt.xlabel("Time")
plt.ylabel("K(t)")
plt.show()
interactive_plot=interactive(f,alpha=(0,1,0.1),delta = (0,1,0.1), \
g = (0,0.1,0.01), n = (0,0.1,0.01),\
s=(0,0.5,0.1))
output = interactive_plot.children[-1]
output.layout.height = "350px"
interactive_plot
```

### 9.3 现代投资组合理论（MPT）

1952 年，Markowitz [9] 引入了 MPT，即均值-方差分析，作为一种数学工具，用于构建资产组合，使得在给定风险水平下预期收益最大化。建议读者阅读 Elton 等人 [7] 的优秀著作《现代投资组合理论与投资分析》，以获取更详细的介绍。我们首先使用 Python 中的 Yahoo Finance yfinance 下载金融数据集。在 Google Colab 中，我们执行 !pip install yfinance。在 Program.9c.py 中，分别使用股票代码 AAPL、CAT 和 GOOG 加载苹果、卡特彼勒和谷歌三只股票的金融数据。接下来，数据被标准化，然后作为 csv 文件导出到 Google Colab 文件夹。读者随后可以在没有互联网访问的情况下在 Spyder 中使用这些数据（如果他们希望的话）。

任何人都可以投资股票（代表公司部分所有权的证券）、债券（投资者向借款人提供的贷款）、交易所交易基金（ETF）（像共同基金一样运作的集合投资证券）等。另一种更短期的投资形式是看涨期权和看跌期权，它们是一种衍生品（金融合同），赋予期权持有者在未来某一时间以选定价格购买或出售证券的权利（但不是义务）。

对于包含 \(n\) 种资产的投资组合，其预期收益（记为 \(R_P\)）定义为：

$E(R_P) = \sum_{i=1}^n w_i E(R_i)$

其中 \(w_i\) 和 \(R_i\) 分别是资产 \(i\) 的权重和收益。权重向量，记为 **w**，中所有单独分量的总和为 1，因为它们是所投资总资本的百分比：

$\sum_{i=1}^n w_i = 1.$

投资组合的方差为：

\(\sigma_P^2 = \mathbf{w}^T M \mathbf{w} = (w_1 w_2 \dots w_n) \begin{pmatrix} \sigma_1^2 & \sigma_{12} & \dots & \sigma_{1n} \\ \sigma_{21} & \sigma_2^2 & \dots & \sigma_{2n} \\ \vdots & \vdots & \vdots & \vdots \\ \sigma_{n1} & \sigma_{n2} & \dots & \sigma_n^2 \end{pmatrix} \begin{pmatrix} w_1 \\ w_2 \\ \vdots \\ w_n \end{pmatrix},\)

其中 \(M\) 是协方差矩阵，是对称的，对角元素代表 \(n\) 只股票的方差。投资组合的标准差为

\(\sigma_P = \sqrt{\sigma_P^2}.\)

**Definition 9.3.1.** 夏普比率，记为 \(SR\)，是每单位波动率或总风险所获得的超过无风险利率的平均超额收益。其定义为

\(SR = \frac{R_P - R_f}{\sigma_P},\)

其中 \(R_P\) 和 \(R_f\) 分别是投资组合收益和无风险利率。

通过使用随机数，可以通过改变投资组合中股票的资本权重来构建各种投资组合。

**Example 9.3.1.** Using the data downloaded above, plot a graph of 500 random portfolios for \(\sigma_P\) (risk) versus \(R_P\) (return). On the graph, indicate the portfolio with the least risk and the highest Sharpe Ratio.

**Solution.** Program_9c.py produces the plot shown in Figure 9.3. If you are a pension fund manager trying to minimize risk, you would choose the portfolio highlighted by the red circle—the minimum risk portfolio. A hedge fund manager would choose the red star portfolio, attempting to achieve the best risk-reward combination. The red-dashed curve is known as the efficient frontier, the curve indicates the combination of investments that will provide the highest level of return for the lowest level of risk and is known to be part of a hyperbola.

```
```python
# Program_9c.py: Modern Portfolio Theory.
!pip install yfinance
import yfinance as yf
import numpy as np
import matplotlib.pyplot as plt
df=yf.download(["AAPL", "CAT", "GOOG"],start="2000-12-01",\
               end="2020-12-01")
df=np.log(1+df["Adj Close"]).pct_change()
df.to_csv("Portfolio_Data.csv")
def PR(weights): # Portfolio Return
    return np.dot(df.mean(),weights)
```
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_152_0.png)

Figure 9.3 The efficient frontier (part of a hyperbola) on a RISK-RETURN graph. In this case, the Sharpe-Ratio is simply \(SR = \frac{R_p}{\sigma_p}\).

```
def PSTD(weights): # Portfolio STD
    return (np.dot(np.dot(df.cov(),weights),weights))**(1/2)*
np.sqrt(250)
# Annualize STD, 250 trading days.
def RW(df): # Random Weights
    rand=np.random.random(len(df.columns))
    rand /= rand.sum()
    return rand
returns , stds , w , SharpeArr = [],[],[],[]
for i in range(500):
    weights=RW(df)
    returns.append(PR(weights))
    stds.append(PSTD(weights))
    w.append(weights)
    SharpeArr.append(returns[i]/stds[i])
print("Max Sharpe: {}".format(max(SharpeArr)))
print("Loc SA: {}".format(np.argmax(SharpeArr)))
argmaxSA=np.argmax(SharpeArr)
maxsa=returns[np.argmax(SharpeArr)]
maxstds=stds[np.argmax(SharpeArr)]
```

```
plt.scatter(stds,returns,c=SharpeArr,cmap="viridis",s=10)
plt.colorbar(label="Sharpe Ratio")
plt.scatter(stds[argmaxSA],returns[argmaxSA],c="r",s=70,marker=(5, 2))
plt.scatter(min(stds),returns[stds.index(min(stds))],c="r",s=70)
plt.xlabel("Portfolio Standard Deviation (RISK)")
plt.ylabel("Expected RETURN")

a , h=min(stds) , returns[stds.index(min(stds))]
xx , yy = stds[argmaxSA] , returns[argmaxSA]
b=np.sqrt(((a**2*(yy-h)**2)/((xx**2-a**2)))

xlist = np.linspace(0.25,0.38, 1000)
yllist = np.linspace(h, 0.0015, 120)
x, y1 = np.meshgrid(xlist, yllist)
y2list = np.linspace(0.0004, h, 120)
x, y2 = np.meshgrid(xlist, y2list)
Z = x**2/a**2-2-(y1-h)**2/b**2
plt.contour(x,y1,Z,[1],colors="red",linestyles="dashed")
#Z = x**2/a**2-(y2-h)**2/b**2
#plt.contour(x,y2,Z,[1],colors="blue")
plt.savefig("Fig9.3.eps" , dpi = 400)
plt.show()
```

### 9.4 黑-斯科尔斯模型

黑-斯科尔斯方程于 1973 年开发 [2]，长期以来一直被视为定价期权合同的最佳方法之一，然而，随着人工智能的出现，新的和改进的模型现在正在涌现 [1]。这个二阶偏微分方程写为：

\(\frac{\partial V}{\partial t} + \frac{1}{2}\sigma^2 S^2 \frac{\partial^2 V}{\partial S^2} + rS\frac{\partial V}{\partial S} - rV = 0,\)

其中 \(V(S,t)\) 是期权价格，\(\sigma\) 是股票收益的标准差，是波动率的衡量指标，\(S(t)\) 是时间 \(t\)（以年为单位）时标的资产的价格，\(r\) 是连续复利的年化无风险利率。

Black 和 Scholes 通过应用边界条件 \(C(0,t) = 0\)（对所有 \(t\) 成立）、\(C(S,t) \rightarrow S\)，当 \(S \rightarrow \infty\) 时，以及 \(C(S,t) = \max(S - K, 0)\)，其中 \(C(S,t)\) 是欧洲看涨期权的价格，\(K\) 是期权的行权价，找到了解。他们写道：

\(\text{Call} = S_0 N(d_1) - N (d_2) Ke^{-rT},\)
\(\text{Put} = N(-d_2) Ke^{-rT} - N (-d_1) S_0,\)
\(d_1 = \frac{1}{\sigma\sqrt{T}} \left( \ln \left( \frac{S}{K} \right) + \left( r + \frac{\sigma^2}{2} \right) T \right),\)
\(d_2 = d_1 - \sigma\sqrt{T},\)



其中，$S_0$ 是时间零时看涨期权的价值，$T$ 是距离期权到期的时间，$N(x)$ 是标准正态分布的累积分布函数。

与 Black-Scholes 解相关的是欧洲期权的希腊字母（Greeks），它们衡量期权价格对上述一些参数的敏感性。有关深入指南，请参见 [12]。它们定义为

```
\(\delta = \frac{\partial V}{\partial S}, \gamma = \frac{\partial^2 V}{\partial S^2}, \theta = \frac{\partial V}{\partial t}, \nu = \frac{\partial V}{\partial \sigma}.\)
```

对于看涨期权，德尔塔（$\delta$）是

```
\(\delta_C = N(d_1), \quad 0 \le \delta_C \le 1,\)
```

而看跌期权的 $\delta$ 是

```
\(\delta_P = N(d_1) - 1, \quad -1 \le \delta_P \le 0.\)
```

$\delta$ 衡量如果基础股票变动一个点，期权价格会变化多少。

对于看涨和看跌期权，我们有伽马（$\gamma$）：

```
\(\gamma = \frac{N'(d_1)}{S\sigma\sqrt{T}},\)
```

其中，$N'(x)$ 是概率分布函数。$\gamma$ 衡量股票变动一个点时 $S$ 会变化多少。

对于看涨和看跌期权，我们有维加（$\nu$）：

```
\(\nu = 0.01 S N'(d_1) \sqrt{T}.\)
```

$\nu$ 衡量如果隐含波动率增加一个百分点，期权价格会变化多少。

对于看涨期权，西塔（$\theta$）是

```
\(\theta_C = \frac{-S N'(d_1) \sigma}{365 \left( 2\sqrt{T} - r K e^{-rT} N(d_2) \right)},\)
```

而看跌期权的 $\theta$ 是

```
\(\theta_P = \frac{-S N'(d_1) \sigma}{365 \left( 2\sqrt{T} - r K e^{-rT} N(-d_2) \right)},\)
```

其中，$\theta$ 衡量一天过去后期权价格会变化多少。

#### 示例 9.4.1. 使用 Program_9d.py 计算看涨和看跌期权合约以及希腊字母（Greeks），当 $r = 0.01, S = 30, K = 40, T = 240/365$ 且 $\sigma = 0.3$ 时。

**解答。** Program_9d.py 给出的输出为：

r = 0.01 S= 30 K= 40 T= 0.6575342465753424 sigma= 0.3
看涨期权（CALL）价格为：0.51
看跌期权（PUT）价格为：10.25
看涨期权 delta 为：0.1506
看跌期权 delta 为：-0.8494
看涨/看跌期权 gamma 为：0.032
看涨/看跌期权 vega 为：0.0569
看涨期权 theta 为：-0.0037
看跌期权 theta 为：-0.0045

```
# Program_9d.py: Black-Scholes Option Prices for Call/Put.
# Computing the Black-Scholes Greeks.
import numpy as np
from scipy.stats import norm
# Parameters: r=interest rate,S=underlying price ($),Strike price ($),
#T=240/365 days, sigma=volatility, C=CALL, P=PUT.
r , S , K , T , sigma = 0.01 , 30 , 40 , 240/365 , 0.3
def Black_Scholes(r,S,K,T,sigma,type="C"):
    d1 = (np.log(S/K)+(r+sigma**2/2)*T)/(sigma*np.sqrt(T))
    d2 = d1 - sigma*np.sqrt(T)
    try:
        if type=="C":
            price=S*norm.cdf(d1,0,1)-K*np.exp(-r*T)*norm.cdf(d2,0,1)
            delta_calc=norm.cdf(d1,0,1)
            gamma_calc=norm.pdf(d1,0,1)/(S*sigma*np.sqrt(T))
            vega_calc=S*norm.pdf(d1,0,1)*np.sqrt(T)*0.01
            theta_calc=(-S*norm.pdf(d1,0,1)*sigma/(2*np.sqrt(T))-\
            r*K*np.exp(-r*T)*norm.cdf(d2,0,1)) / 365
            rho_calc=K*T*np.exp(-r*T)*norm.cdf(d2,0,1)*0.01
        elif type=="P":
            price=K*np.exp(-r*T)*norm.cdf(-d2,0,1)-S*norm.cdf(-d1,0,1)
            delta_calc=-norm.cdf(-d1,0,1)
            gamma_calc=norm.pdf(d1,0,1)/(S*sigma*np.sqrt(T))
            vega_calc=S*norm.pdf(d1,0,1)*np.sqrt(T) * 0.01
            theta_calc=(-S*norm.pdf(d1,0,1)*sigma/(2*np.sqrt(T))-\
            r*K*np.exp(-r*T)*norm.cdf(-d2,0,1)) / 365
            rho_calc=-K*T*np.exp(-r*T)*norm.cdf(-d2,0,1) * 0.01
        return [price,delta_calc,gamma_calc,vega_calc,theta_calc,rho_calc]
    except:
        print("Please input correct parameters")
BS_Call=Black_Scholes(r,S,K,T,sigma,type="C")
BS_Put=Black_Scholes(r,S,K,T,sigma,type="P")
print("r=",r,"S=",S,"K=",K,"T=",T,"sigma=",sigma)
print("Option CALL price is: ", round(BS_Call[0],2))
print("Option PUT price is: ", round(BS_Put[0],2))
print("delta Call is ", round(BS_Call[1],4))
print("delta Put is: ", round(BS_Put[1],4))
print("gamma Call/Put is: ", round(BS_Call[2],4))
print("vega Call/Put is: ", round(BS_Call[3],4))
print("theta Call is: ", round(BS_Call[4],4))
print("theta Put is: ", round(BS_Put[4],4))
```

### 练习

- 9.1 修改 Program_9a.py，为 C3：20L+750K = 30000 添加等成本线 C3 和等产量线 Q3 曲线，绘制至图 9.1 上。确定扩张路径线的斜率。

- 9.2 考虑与方程 (9.2) 相同参数的 Solow-Swan 模型：

\frac{dk(t)}{dt} = s(t)k(t)^\alpha - (n + \delta + g)k(t),

其中 s(t) 现在随时间变化。使用 Python 在以下情况绘制交互式图表：(i) s(t) = 0.3 + 0.2 (1 - e^{-0.1t})，以及 (ii) s(t) = 0.3 + 0.2 sin(t)。描述物理上发生了什么。

- 9.3 修改 Program_9c.py 以绘制图 9.3 中显示的有效前沿曲线。

- 9.4 在互联网上查找关于向量化 py_vollib 包的信息，这是一个用于对数千份期权合约进行定价并计算 Greeks 的简便直观接口。使用 Google Colab，pip 安装此包并检查 Program_9d.py 提供的结果。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

### 延伸阅读

- [1] Barrau, T. 和 Douady, R. (2022). 金融市场人工智能：多项式方法. Springer, 纽约.

- [2] Black, F. 和 Scholes, M. (1973). 期权与公司负债定价. 政治经济学杂志 81(3), 637–654.

- [3] Bukhari, A.H., Raja, M.A.Z. Sulaiman, M. 等 (2020). 用于金融市场预测的分数神经序列 ARFIMA-LSTM. IEEE Access 8(3), 71326–71338.

- [4] Cayssials, G. 和 Picasso, S. (2020). 具有内生人口增长的 Solow-Swan 模型. 动态与博弈杂志 7(3), 197–208.

- [5] Cobb, C.W. 和 Douglas, P.H. (1928). 生产理论. *美国经济评论* **18**(3), 139-165.

- [6] Drozdz, S., Kowalski, R. Oswiecima P. 等 (2018). 金融多重分形中形状的动态多样性. *复杂性* 70157271, 637-654.

- [7] Elton, E.J., Gruber, M.J., Brown, S.J. 和 Goetzmann, W.N. (2014). 现代组合理论与投资，第 9 版. Wiley, 纽约.

- [8] Lasdon, L.S. (2000). 大型系统优化理论. Dover Publications, 纽约.

- [9] Markowitz, H.M. (1952). 投资组合选择. *金融杂志* **7**(1), 77–91.

- [10] Solow, R.M. (1956). 对经济增长理论的贡献. *经济学季刊* **70**(1), 65–94.

- [11] Swan, T.W. (1956). 经济增长与资本积累. *经济纪事* **32**(2), 334–361.

- [12] Ursonew, P. (2015). 如何计算期权价格及其希腊字母：从 Delta 到 Vega 探索 Black-Scholes 模型. Wiley, 纽约.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_158_0.png)

# Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 工程

工程是应用数学和科学来建造结构和机器。它包括建筑、化工、土木、计算机、电气和机械等子类别，例如。本章将仅专注于电气工程和机械工程。电气工程涉及使用电力、电子学和电磁学的设备和系统——有兴趣的读者请参阅 [1] 和 [5]。机械工程是研究运动中的物体和系统——如需更详细的信息，读者请参阅 [3] 和 [6]。第一部分是关于由电阻器、电感器、电容器和电压源组成的线性电气电路，并介绍了一种称为忆阻器的第四种基本元件，该元件于 1970 年被发现，2008 年首次制造。第二部分向读者介绍了 Chua 的非线性电气电路，并列出了一个用于生成动画的程序。第三部分和第四部分分别通过耦合振荡器和周期强制机械系统的简单示例介绍机械工程。

### 目标：

- 提供电气工程示例。

- 调查机械工程示例。

本章结束时，读者应能够：

- 求解简单线性电气电路的常微分方程并绘制解曲线；

- 理解非线性电气电路的输出；

- 建模耦合振荡器和周期强制机械系统。

### 10.1 线性电气电路与忆阻器

线性电气电路包含其值不随电路中的电压或电流水平变化的元件。它们在实际应用中很重要，因为它们可以在不失真的情况下放大和处理电子信号。电阻-电感-电容（RLC）电路可以以多种不同的配置组合，以及



![](img/ec6a40196ba6c0ab28d228afc7eab7d9_160_0.png)

图 10.1 (a) 简单串联电阻-电感-电容（RLC）电路。(b) 方程 (10.1) 在 i(0) = di/dt(0) = 0, R = 5 (Ω), L = 1 H, C = 1/6 F 且施加电压为 dE/dt = 10 cos(t) 伏特时电路中的电流。

具有调谐、滤波（低通、高通、带通、带阻）等应用，例如，还可充当振荡器、电压倍增器和脉冲放电电路。用于建模图 10.1(a) 所示简单串联 RLC 电路的微分方程由

L d²i/dt² + R di/dt + i/C = dE/dt, (10.1)

给出，其中 i(t) 为电流，RLC 分别表示电阻、电感和电容，E 为电动势（电压源）。

### 示例 10.1.1. 已知 R = 5 欧姆 (Ω), L = 1 亨利 (H), C = 1/6 法拉 (F), 施加的电动势 (EMF) 为 dE/dt = 10 cos(t) 伏特，且 i(0) = di/dt(0) = 0，在方程 (10.1) 中，使用 Python 求解 ODE 并绘制电路中电流的解曲线。

**解答。** Program_10a.py 用于求解 ODE (10.1)，并绘制如图 10.1(b) 所示的解曲线。注意使用 ggplot 绘制网格图，使其看起来像示波器上的输出。

```
# Program_10a.py: Current in a Resistor-Inductor-Capacitor circuit.
from sympy import symbols , diff , Eq , Function , dsolve , cos , plot
from matplotlib.pyplot import style
t=symbols("t")
i=symbols("i",cls=Function)
deqn1=Eq(i(t).diff(t,t) + 5*i(t).diff(t) + 6*i(t), 10*cos(t))
odesol1=dsolve(deqn1, i(t),ics={i(0): 0, diff(i(t), t).subs(t,0): 0})
print("i(t)=",odesol1.rhs)
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_161_0.png)

图 10.2. (a) 电压 \(v\)、磁通 \(\phi\)、电流 \(i\) 和电荷 \(q\) 之间的关系。(b) 当 \(\omega_0 = 0.6\) 时的钳形滞后曲线。

```
style.use("ggplot")
plot(odesol1.rhs , (t , 0 , 20),xlabel = "Time", ylabel = "Current")
```

几十年来，电气工程师一直认为电路理论中只有三种基本元件（RLC）。1970 年，非线性电路理论之父 Leon Chua 证明了第四种元件 [4] 的存在，他将其命名为忆阻器，该元件关联电荷和磁通，见图 10.2(a)。忆阻器的符号如图 10.2(a) 所示，它表现为一种具有记忆的非线性电阻。2008 年，HP 实验室制造了二氧化钛忆阻器 [11]，其建模使用如下 ODE：

\[\frac{dw}{dt} = \frac{\eta f(w(t),p)v_0 \sin(\frac{2\pi t}{T})}{w R_{\text{ON}} + (1-w) R_{\text{OFF}}},\] (10.2)

其中 \(\eta\) 是忆阻器的极性（如果 \(\eta = +1\)，则 \(w\) 随正电压增加），\(v_0\) 是电压幅值，函数 \(f(w(t), p) = 1 - (2w(t) - 1)^{2p}\) 是非线性掺杂漂移的窗函数。该微分方程的初始条件为 \(w_0 = w(0)\)。可使用 Python 求解微分方程 (10.2) 并绘制电压对电流的钳形滞后回线，见图 10.2(b)。

### 示例 10.1.2. 使用方程 (10.2) 绘制 HP 实验室二氧化钛忆阻器的钳形滞后曲线，条件为 \(\eta = 1\)、\(L = 1\)、\(R_{\text{OFF}} = 70\)、\(R_{\text{ON}} = 1\)、\(p = 10\)、\(T = 20\) 和 \(\omega_0 = 0.6\)。

**解答。** Program_10b.py 用于绘制 HP 实验室忆阻器的钳形滞后曲线。

```
# Program_10b.py: Pinched hysteresis in the memristor.
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint
from matplotlib.pyplot import style
eta, L, Roff, Ron, p, T, w0 = 1.0, 1.0, 70.0, 1.0, 10.0, 20.0, 0.6
t=np.arange(0.0, 40.0, 0.01)
def memristor(X, t):
    w = X
    dwdt = ((eta * (1 - (2*w - 1) ** (2*p)) * np.sin(2*np.pi * t/T))
            / (Roff - (Roff - Ron) * w))
    return dwdt
X = odeint(memristor, [w0], t, rtol=1e-12)
w = X[:, 0]
style.use('ggplot')
plt.plot(np.sin(2*np.pi * t/T), np.sin(2*np.pi * t/T)
         / (Roff - (Roff - Ron) * X[:, 0]), "g")
plt.xlabel("Voltage", fontsize=15)
plt.ylabel("Current", fontsize=15)
plt.tick_params(labelsize=15)
plt.grid(True)
plt.show()
```

### 10.2 Chua 的非线性电路

Chua 的非线性电路如图 10.3(a) 所示，由线性 RLC 元件和一个标记为 $N_R$ 的非线性电阻组成。Chua 电路表现出许多有趣的现象，包括周期倍增、间歇性和准周期通向混沌的路径 [8]。在实验室中搭建简单，将电路连接到示波器会产生非常有趣的结果，如图 10.3 所示。建模该电路的微分方程以无量纲形式写为：

$\dot{x} = a(y - g(x)), \quad \dot{y} = x - y + z, \quad \dot{z} = -by, \quad (10.3)$

其中 $a$ 和 $b$ 是无量纲参数。函数 $N_R(x)$ 具有非线性形式：

$N_R(x) = m_1 x + \frac{1}{2}(m_0 - m_1) (|x+1| - |x-1|),$

其中 $a, b, m_0$ 和 $m_1$ 是常数。参数 $x, y, z$ 分别对应电压 $v_1, v_2$ 和电流 $i$。

#### 示例 10.2.1. 使用 Python 为 Chua 电路制作动画，已知 $b = 15, m_0 = -\frac{8}{7}, m_1 = \frac{2}{7}$ 且 $x_0 = 1.96, y_0 = -0.0519, z_0 = -3.077$，当参数 $a$ 从 $a = 8$ 增加到 $a = 11$ 时。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_163_0.png)

图 10.3 Chua 电路及动画静帧。(a) 带有非线性电阻元件 \(N_R\) 的 RLC 电路。(b) 周期一行为。(c) 单卷曲混沌吸引子。(d) 双卷曲混沌吸引子。

**解答。** Program_10c.py 求解这组三个 ODE 并绘制 _x_ 对 _y_ 的动画，当参数 _a_ 从 _a_ = 8 增加到 _a_ = 11 时。观看动画，读者将看到单个周期解、周期倍增至单卷曲混沌吸引子，然后是双卷曲混沌吸引子。本示例生动地说明了数学与电气工程之间的紧密联系。鼓励读者在 YouTube 上搜索视频，以了解该模型多好地模拟现实世界。2002 年，我的一名毕业设计学生 Jon Borresen 第一次发现了 Chua 电路中的滞后现象 [2]。

```
# Program_10c.py: An animation of Chua's circuit in Google Colab.
from matplotlib import pyplot as plt
from matplotlib import animation
from matplotlib import style
import numpy as np
from scipy.integrate import odeint
fig=plt.figure()
myimages=[]
```

```
m0 , m1 , Tmax = -1/7 , 2/7 , 50
def Chua(x, t):
    return [x*(x[1]-(m1*x[0]+(m0-m1)/2*(np.abs(x[0]+1)-\
    np.abs(x[0]-1)))),x[0]-x[1]+x[2] ,-15*x[1]]
style.use('ggplot')
time = np.arange(0, Tmax, 0.1)
x0=[1.96,-0.0519,-3.077]
for a in np.arange(6, 11, 0.1):
    xs = odeint(Chua, x0, time)
    imgplot = plt.plot(xs[:,0], xs[:,1], "g-")
    myimages.append(imgplot)
anim=animation.ArtistAnimation(fig,myimages,interval=500,\
blit=False,repeat_delay=500)
plt.close()
from IPython.display import HTML
HTML(anim.to_jshtml())
```

### 10.3 耦合振荡器：质量-弹簧机械系统

耦合振荡器在机械工程中很重要，事实上，所有固体都可以用耦合振荡来描述。

#### 示例 10.3.1. 考虑图 10.4(a) 所示的两质量三弹簧系统。使用牛顿第二定律 $F = ma$，两个质量的运动方程为

$m_1 \frac{d^2 x_1}{dt^2} = -k_1 x_1 - k_2 (x_1 - x_2), \quad m_2 \frac{d^2 x_2}{dt^2} = -k_2 (x_2 - x_1) - k_3 x_2, \quad (10.4)$

其中 $m_1, m_2$ 为质量，$k_1, k_2, k_3$ 称为弹簧常数，$x_1(t), x_2(t)$ 为相对于平衡位置的位移。通过设定速度 $\dot{x}_1 = y_1$ 和 $\dot{x}_2 = y_2$，两个二阶 ODE 系统 (10.4) 可以改写为四个一阶 ODE 系统

$\dot{x}_1 = y_1,$

$\dot{y}_1 = -\frac{1}{m_1} (k_1 x_1 + k_2 (x_1 - x_2)),$

$\dot{x}_2 = y_2,$

$\dot{y}_2 = \frac{1}{m_2} (k_2 (x_2 - x_1) + k_3 x_2), \quad (10.5)$

其中 $\dot{y}_1 = \ddot{x}_1$ 且 $\dot{y}_2 = \ddot{x}_2$。已知 $m_1 = 1\text{kg}, m_2 = 2\text{kg}, k_1 = 1\text{N/m}, k_2 = 2\text{N/m}, k_3 = 3\text{N/m}, x_1(0) = 0\text{m}, x_2(0) = 1\text{m}, y_1(0) = 0\text{m/s}$ 和 $y_2(0) = 0\text{m/s}$，在系统 (10.5) 中，使用 Python 绘制 $x_1(t)$ 和 $x_2(t)$ 的解曲线。





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_165_0.png)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_165_1.png)

图 10.4 (a) 两质量三弹簧系统。(b) \(x_1(t)\) 和 \(x_2(t)\) 的位移，单位为米。

**解答。** Program_10d.py 求解该由四个常微分方程组成的系统，并在同一图上绘制 \(x_1(t), x_2(t)\) 的解曲线。

```python
# Program 10d.py: Two-mass, three-spring system.
import numpy as np
from scipy.integrate import odeint
import matplotlib.pyplot as plt
# Set parameters and initial conditions
m1 , m2 , k1 , k2 , k3 = 1 , 2 , 1 , 2 , 3
x10, y10, x20, y20 = 0, 0, 1, 0
# Maximum time point and total number of time points
tmax, n = 20, 1001
def Mass_Spring(X, t, m1, m2, k1, k2, k3):
    #The Differential Equations
    x1, y1, x2, y2 = X
    dx1 = y1
    dy1 = -(k1 * x1 + k2 * (x1 - x2)) / m1
    dx2 = y2
    dy2 = -(k2*(x2 - x1) + k3 * x2) / m2
    return (dx1, dy1, dx2, dy2)
# Integrate differential equations on the time grid t.
t = np.linspace(0, tmax, n)
f = odeint(Mass_Spring, (x10, y10, x20, y20), t, args=(m1,m2,k1,k2,k3))
x1, y1, x2, y2 = f.T
plt.figure(1)
plt.xlabel("Time")
plt.ylabel("Displacement")
plt.title("Two-Mass, Three-Spring")
plt.plot(t, x1, label = "x1")
plt.plot(t, x2, label = "x2")
legend = plt.legend(loc = "best")
plt.show()
```

### 10.4 周期强迫机械系统

两个磁铁之间（或摆）的周期强迫钢梁可使用 [7] 给出的达芬方程进行建模：

\(\ddot{x} + k\dot{x} + \beta x + \alpha x^3 = \Gamma \cos(\omega t), \quad (10.6)\)

其中，在物理模型中，\(x\) 为位移，\(\dot{x}\) 表示速度，\(k \ge 0\) 为阻尼系数，\(\beta\) 为刚度，\(\alpha\) 为非线性刚度参数，\(\Gamma\) 为力振幅，\(\omega\) 为驱动力频率。当 \(\beta < 0\) 时，达芬方程模拟两个磁铁之间偏转的周期强迫钢梁 [10]，见图 10.5(a)。当 \(\beta > 0\) 时，达芬方程模拟周期强迫摆，如图 10.5(b) 所示。当 \(\alpha > 0\) 时，弹簧称为硬化弹簧，当 \(\alpha < 0\) 时，弹簧称为软化弹簧。令 \(\dot{x} = y\)；则达芬方程可写成如下形式的系统：

\(\dot{x} = y, \quad \dot{y} = -\beta x - ky - \alpha x^3 + \Gamma \cos(\omega t). \quad (10.7)\)

#### 示例 10.4.1。

使用 Python 为周期强迫达芬系统生成带反馈的分叉图，已知 \(\alpha = 1, \beta = -1, k = 0.1, \omega = 1.25\)，且 \(0 \le \Gamma \le 0.4\)。由于 \(\beta < 0\)，该系统模拟图 10.5(a) 所示的系统。

**解答。** Program_10e.py 展示了如何为达芬方程 (10.7) 绘制带反馈的分叉图。振幅先增加后再减小。在约 \(0.04 \le \Gamma \le 0.08\) 处存在顺时针滞后环，在约 \(0.21 \le \Gamma \le 0.23\) 处发生分叉进入周期二行为，且当 \(\Gamma \ge 0.23\) 时，系统似乎呈现带周期窗口的混沌行为。需要注意的是，在此情况下，稳态行为是周期一循环。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_167_0.png)

图 10.5 (a) 两磁铁之间的钢梁，\(\beta < 0\)。(b) 周期强迫摆，\(\beta > 0\)。

```python
# Program_10e.py: Bifurcation diagram of the forced Duffing equation.
import matplotlib.pyplot as plt
import numpy as np
from scipy.integrate import odeint
alpha , beta , k , omega = 1 , -1 , 0.1 , 1.25
rs_up , rs_down = [] , []
def Duffing(x, t):
    return [x[1],
    - k*x[1]-beta*x[0]-alpha*x[0]**3+gamma*np.cos(omega*t)]
num_steps , step = 20000 , 0.00002
interval = num_steps * step
x0, y0 = 1, 0
ns = np.linspace(0, num_steps, num_steps)
for n in ns: # Ramp up.
    gamma = step * n
    t = np.linspace(0, (4*np.pi) / omega, 200)
    xs = odeint(Duffing, [x0, y0], t)
    for i in range(2):
        x0, y0 = xs[100, 0] , xs[100, 1]
        r = np.sqrt(x0**2 + y0**2)
        rs_up.append((n, r))
rs_up = np.array(rs_up)
for n in ns: # Ramp down.
    gamma = interval - step * n
    t = np.linspace(0, (4*np.pi) / omega, 200)
    xs = odeint(Duffing, [x0, y0], t)
    for i in range(2):
        x0 , y0 = xs[100, 0] , xs[100, 1]
        r = np.sqrt(x0**2 + y0**2)
        rs_down.append([num_steps - n, r])
rs_down = np.array(rs_down)
fig, ax = plt.subplots()
ax = plt.subplot()
xtick_labels = np.linspace(0, interval, 5)
ax.set_xticks([x / interval * num_steps for x in xtick_labels])
ax.set_xticklabels(['{:.1f}'.format(xtick) for xtick in xtick_labels])
plt.plot(rs_up[:, 0], rs_up[:,1], "r.", markersize=0.1)
plt.plot(rs_down[:, 0], rs_down[:, 1], "b.", markersize=0.1)
plt.xlabel(r"$\Gamma$", fontsize=15)
plt.ylabel(r"$r$", fontsize = 15)
plt.tick_params(labelsize = 15)
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_168_0.png)

图 10.6 当 \(\alpha = 1, \beta = -1\)、\(k = 0.1\)、\(\omega = 1.25\) 且 \(0 \le \Gamma \le 0.4\) 时，达芬方程 (10.7) 的分叉图。注意 \(r = \sqrt{x^2 + y^2}\)。红点表示增加过程（\(0 \le \Gamma \le 0.4\)），蓝点表示减小过程（\(\Gamma\) 从 \(\Gamma = 0.4\) 降至零）。在约 \(0.04 \le \Gamma \le 0.08\) 处存在顺时针滞后环，且系统具有路径依赖性。

读者可能对我们关于在三维射频四极离子陷阱中悬浮的耦合振荡子（离子）的近期出版物 [9] 感兴趣。

### 练习

- 10.1 已知 \( R = 1 \, \Omega \)，\( L = 1 \, \text{H} \)，\( C = \frac{1}{4} \, \text{F} \)，施加的电动势（EMF）为 \( \frac{d\mathcal{E}}{dt} = 5e^{-t} \) 伏特，且 \( i(0) = \frac{di}{dt}(0) = 0 \)，在方程 (10.1) 中，使用 Python 求解常微分方程并绘制电路电流的解曲线。

- 10.2 用于建模两个耦合电感-电容（LC）电路的微分方程如下：

\( \frac{d^2 i_1}{dt^2} + \omega^2(1+\alpha)i_1 + \omega^2 \alpha i_2 = 0, \quad \frac{d^2 i_2}{dt^2} + \omega^2(1+\alpha)i_2 + \omega^2 \alpha i_1 = 0, \)

其中 \( \omega = \frac{1}{\sqrt{LC}} \)，\(\alpha\) 为常数。已知 \(\alpha = 0.2\)，\(\omega\) 为 \(0.5\)，\(i_1(0) = 1\)，\(i_2(0) = 0\)，\(\frac{di_1}{dt}(0) = \frac{di_2}{dt}(0) = 0\)，在 \(0 \le t \le 100\) 秒内绘制 \(i_1\) 和 \(i_2\) 的解曲线。

- 10.3 考虑一个三质量四弹簧系统。三个质量的运动方程为

\( m_1 \frac{d^2 x_1}{dt^2} = -k_1 x_1 + k_2 (x_2 - x_1) \),
\( m_2 \frac{d^2 x_2}{dt^2} = -k_2 (x_2 - x_1) + k_3 (x_3 - x_2) \),
\( m_3 \frac{d^2 x_3}{dt^2} = -k_3 (x_3 - x_2) - k_1 x_3 \),

其中 \(m_1, m_2, m_3\) 为质量，\(k_1, k_2, k_3, k_4\) 为弹簧常数，\(x_1(t), x_2(t), x_3(t)\) 为相对于平衡位置的位移。将这三个二阶常微分方程改写为六个一阶常微分方程组成的系统。已知 \(m_1 = m_2 = m_3 = 1\)，\(k_1 = 1, k_2 = 2, k_3 = 3\) 且 \(k_4 = 4\)，初始条件为 \(x_1(0) = 1, x_2(0) = x_3(0) = 0\) 且 \(\dot{x}_1(0) = \dot{x}_2(0) = \dot{x}_3(0) = 0\)，在 \(0 \le t \le 30\) 内绘制解曲线。

- 10.4 用于建模双摆运动（见图 10.7）的微分方程如下

\( \ddot{\theta}_1 = \frac{-g (2m_1 + m_2) \sin \theta_1 - m_2 g \sin(\theta_1 - 2\theta_2)}{L_1 (2m_1 + m_2 - m_2 \cos(2\theta_1 - 2\theta_2))} \frac{-2 \sin(\theta_1 - \theta_2) m_2 \left( \dot{\theta}_2^2 L_2 + \dot{\theta}_1^2 L_1 \cos(\theta_1 - \theta_2) \right)}{L_1 (2m_1 + m_2 - m_2 \cos(2\theta_1 - 2\theta_2))} ,\)

\( \ddot{\theta}_2 = \frac{2 \sin(\theta_1 - \theta_2) \left( \dot{\theta}_1^2 L_1 (m_1 + m_2) + g (m_1 + m_2) \cos \theta_1 + \dot{\theta}_2^2 L_2 m_2 \cos(\theta_1 - \theta_2) \right)}{L_2 (2m_1 + m_2 - m_2 \cos(2\theta_1 - 2\theta_2))} .\)





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_170_0.png)

图 10.7 双摆。

使用 Python 绘制相位解，\(\theta_1\) 对 \(\theta_2\)，参数值如下：

- (i) \(g = 9.8, m_1 = m_2 = 1, L_1 = 1.5, L_2 = 1.5, \theta_1(0) = 0.5, \dot{\theta}_1 = 1.5, \theta_2 = 0, \dot{\theta}_2 = 0;\)
- (ii) \(g = 9.8, m_1 = m_2 = 1, L_1 = 6, L_2 = 1, \theta_1(0) = 0.5, \dot{\theta}_1 = 1.5, \theta_2 = 0, \dot{\theta}_2 = 0.\)

稍微改变 \(\dot{\theta}_1\) 的初始条件，重新运行部分 (a) 和 (b) 的模拟。对结果给出物理解释。

习题解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

### 进一步阅读

- [1] Ashby, D. (2011). 《电气工程101：你在学校应该学但可能没学的一切》. Newnes, 波士顿.
- [2] Borresen, J. 和 Lynch, S. (2002). Chua电路滞后的进一步研究. International Journal of Bifurcation and Chaos **12**(1), 129–134.
- [3] Bunnell, B. 和 Najia, S. (2020). 《制作者的机械工程：设计和制作实物的实践指南》. Make Community, LLC, 圣罗莎.
- [4] Chua, L. (1971). 存储器-缺失的电路元件. IEEE Transactions on Circuit Theory. CT18, 507-519.
- [5] Hambly, A. (2017). 《电气工程：原理与应用》. Pearson, 伦敦.
- [6] Huber, M. (2013). 《工程初学者指南：机械工程》. Create Space Independent Publishing Platform. Amazon.com.
- [7] Kovacic, I. 和 Brennan, M.J., 编. (2011). 《达芬宁方程：非线性振荡器及其行为》. Wiley, 纽约.
- [8] Madan, R.N. (1993). 《Chua电路：混沌的范式》. World Scientific, 新加坡.
- [9] Milhaleea, B. 和 Lynch, S. (2021) 3D四极离子阱动力学稳定性研究. Applied Sciences, 11, 2938.
- [10] Moon, F.C. 和 Holmes, P.J. (1979) 磁弹性奇异吸引子. Journal of Sound and Vibration, 65, 276-296.
- [11] Strukov, D.B., Snider, G.S., Stewart, D.R., 等. (2008). 找到了失踪的存储器. Nature. 453, 80-83.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_172_0.png)

泰勒和弗朗西斯

泰勒和弗朗西斯集团

http://taylorandfrancis.com

## 分形与多分形

分形在本书第 1.3 节中使用 turtle 库进行了介绍。在本章中，读者将学习如何使用 matplotlib 绘制分形。将定义并计算简单分形的分形维数。随后，读者将了解用于计算图像分形维数的盒计数技术。接下来介绍多分形，计算其多分形维数谱，并探讨现实世界中的应用。本章以绘制曼德尔布罗特集的 Python 程序结束，它是最著名的多分形。

Ken Falconer 撰写了一本关于分形快速入门的书 [3]，他还撰写了一本被许多人视为分形几何奠基性文本的书 [4]。读者可能还对 Mandelbrot 的书 [8] 以及混沌边缘的分形 [6] 感兴趣。分形是混沌的图形表现，它们出现在本书的其他章节中。多分形的理论和应用在 [5] 中有所介绍。

### 目标与宗旨：

- 介绍分形和分形维数。
- 通过示例介绍多分形。

本章结束时，读者应能够

- 使用 matplotlib 绘制简单分形；
- 计算二值图像的盒计数维数；
- 绘制多分形谱曲线；
- 绘制曼德尔布罗特集；
- 理解现实世界中的应用。

### 11.1 使用 Matplotlib 绘制分形

我们从一些简单的定义开始：

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_174_0.png)

图 11.1 使用 matplotlib 绘制的科赫雪花。

**定义 11.1.1.** 分形是在放大时表现出自相似性，并可使用简单图案构建的对象。

**定义 11.1.2.** 分形维数，记作 \(D_f\)，由以下公式给出：

\(D_f = \frac{\ln N(\ell)}{-\ln \ell},\) (11.1)

其中 \(N\) 是长度为 \(\ell\) 的线段数量。

**定义 11.1.3.** 分形是具有非整数分形维数的对象。

**示例 11.1.1.** 使用 matplotlib 绘制科赫雪花并确定分形对象的维度。

**解答.** Program_11a.py 用于绘制科赫雪花，见图 11.1。请注意，它具有自然界中雪花的粗略结构。科赫雪花的分形维数为

\(D_{\text{Koch}} = \frac{\ln 4}{-\ln \frac{1}{3}} = 1.2619.\)

```
# Program_11a.py: The Koch Snowflake.
import numpy as np
import matplotlib.pyplot as plt
from math import floor
def Koch_Curve(k , angtri , xstart , ystart):
n_lines , h = 4**k , 3**(-k)
x, y, x[0],y[0] = [0]*(n_lines+1),[0]*(n_lines+1) , xstart , ystart
segment=[0] * n_lines
angle=[0, np.pi/3, -np.pi/3, 0]
for i in range(n_lines):
    m , ang = i , angtri
    for j in range(k):
        segment[j] = np.mod(m, 4)
        m = floor(m / 4)
    ang = ang + angle[segment[j]]
    x[i+1] = x[i]+h*np.cos(ang)
    y[i+1] = y[i]+h*np.sin(ang)
plt.axis("equal")
plt.plot(x,y)
k = 6 # Plot the three sides.
Koch_Curve(k , np.pi/3,0,0)
Koch_Curve(k , -np.pi/3 , 0.5 , 0.866)
Koch_Curve(k , np.pi , 1 , 0)
```

**示例 11.1.2.** 使用混沌游戏和 matplotlib 绘制谢宾斯基三角形并确定分形对象的维度。

**解答.** 混沌游戏的规则非常简单。考虑一个顶点为 A、B 和 C 的等边三角形，如图 11.2(a) 所示。从三角形内部某处的初始点 x0 开始。

- 步骤 1. 掷一个普通的六面骰子。
- 步骤 2. 如果点数是 1 或 2，则向点 A 移动一半距离并绘制一个点。
- 步骤 3. 否则，如果点数是 3 或 4，则向点 B 移动一半距离并绘制一个点。
- 步骤 4. 否则，如果点数是 5 或 6，则向点 C 移动一半距离并绘制一个点。
- 步骤 5. 从步骤 2 生成的新点开始，返回步骤 1。

骰子被一遍又一遍地掷出，以生成点序列 {x0, x1, x2, x3...}。与这里考虑的其他分形一样，数学分形将由无限多个点组成。这样一来，就形成了一个混沌吸引子，如图 11.2(b) 所示。

Program_11b.py 用于绘制谢宾斯基三角形，见图 11.2。谢宾斯基三角形的分形维数为

\(D_{\text{Sierp}} = \frac{\ln 3}{-\ln \frac{1}{2}} = 1.5850.\)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_176_0.png)

图 11.2 (a) 混沌游戏中使用的三角形。(b) 使用混沌游戏绘制的谢宾斯基三角形。

```
# Program_11b.py: The Sierpinski triangle and the chaos game.
import matplotlib.pyplot as plt
from random import random, randint
import numpy as np

def midpoint(P, Q):
    return (0.5*(P[0] + Q[0]), 0.5*(P[1] + Q[1]))

# The three vertices A,B,C.
vertices = [(0, 0), (2, 2*np.sqrt(3)), (4, 0)]
iterates = 100000
x, y = [0]*iterates, [0]*iterates
x[0], y[0] = random(), random()
for i in range(1, iterates):
    k = randint(0, 2)
    x[i], y[i] = midpoint(vertices[k], (x[i-1], y[i-1]))

#fig, ax = plt.subplots(figsize=(6, 6))
#ax.scatter(x, y, color='k', s=0.1)
#ax.axis('off')
fig=plt.figure()
plt.scatter(x , y , s = 0.001 , c = "r")
plt.axis("off")
plt.axis("equal")
plt.savefig("Sierpinski.png" , dpi = 400)
plt.show()
```

**示例 11.1.3.** 使用 matplotlib 绘制 Barnsley 蕨类植物分形。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_177_0.png)

图 11.3 Barnsley 蕨类植物分形。该分形类似于自然界中的蕨类植物。

**解答.** Program_11c.py 用于绘制 Barnsley 蕨类植物分形，见图 11.3。请注意，它具有自然界中蕨类植物的粗略结构。有关获得分形所需变换的详细信息，读者可参阅 Barnsley 的优秀著作《无处不在的分形》[1]。

```
# Program_11c.py: The Barnsley fern fractal.
import matplotlib.pyplot as plt
import random
x , y , N_Iterations = [0], [0], 80000
idx = 0
for i in range(1, N_Iterations):
    r = random.randint(1, 100)
    # Four transformations.
    if r==1:
        x.append(0)
        y.append(0.2 * y[idx]-0.12)
    if r >= 2 and r < 84:
        x.append(0.845 * x[idx] + 0.035 * y[idx])
        y.append(-0.035 * x[idx] + 0.82 * y[idx] +1.6)
    if r>= 85 and r< 93:
        x.append(0.2 * x[idx] - 0.31 * y[idx])
        y.append(0.255 * x[idx] + 0.245*(y[idx])+0.29)
    if r > 93:
        x.append(-0.15 * x[idx] + 0.24 * y[idx])
        y.append(0.25 * x[idx] + 0.2 * y[idx] + 0.68)
```





idx += 1
plt.figure()
plt.scatter(x, y, s=0.01, color="g")
plt.axis("off")
plt.savefig("Fern.png", dpi=400)
plt.show()

### 11.2 对二进制图像进行盒计数

图像的分形维可以使用所谓的盒计数技术来计算。通过用不同大小的盒子覆盖对象，并计算包含该对象的盒子数量，可以计算出盒计数维数，它等同于分形维。获取二进制图像的方法将在下一章图像处理中介绍。

#### 示例 11.2.1. 使用盒计数来计算图 11.4(a) 中显示的谢尔宾斯基三角形二进制图像的分形维。

解答。在 Program11d.py 中，二进制图像被加载为 numpy 数组，然后使用 np.pad 用零填充，得到一个 512 x 512 像素数组。计算盒计数数据点，然后使用 polyfit 函数确定最佳拟合直线。直线的斜率给出图像的盒计数维数，见图 11.4(b)。

```python
# Program 11d.py: Box Counting a Binary Image.
import numpy as np
import matplotlib.pyplot as plt
from skimage import io
import pylab as pl
Sierp_img = io.imread("Sierpinski.png")
plt.imshow(Sierp_img, cmap="gray", interpolation="nearest")
width, height, _ = Sierp_img.shape
binary = np.zeros((width, height))
for i, row in enumerate(Sierp_img):
    for j, pixel in enumerate(row):
        if pixel[0] < 220:
            binary[i, j] = 1
        else:
            binary[i, j] = 0
# Centre the image.
img = binary[70:410, 120:540]
width, height = img.shape
# Pad the image.
maxD = max(width, height)
Dim = int(2 * np.ceil(np.log2(maxD)))
PadRow = int((Dim - width))
PadCol = int(Dim - height)
image = np.pad(img, [(0, PadRow), (0, PadCol)], mode="constant")
fig = plt.figure()
plt.axis("off")
io.imshow(image)
pixels = []
for i in range(Dim):
    for j in range(Dim):
        if image[i, j] == 1:
            pixels.append((i, j))
pixels = np.array(pixels)
scales = np.logspace(1, 8, num=20, endpoint=False, base=2)
Ns = []
for scale in scales:
    H, edges = np.histogramdd(pixels, bins=(np.arange(0, Dim, scale),
        np.arange(0, Dim, scale)))
    Ns.append(np.sum(H > 0))
# Polyfit to a straight line.
coeffs = np.polyfit(np.log(scales), np.log(Ns), 1)
D = -coeffs[0]  # The fractal dimension.
fig = plt.figure()
plt.rcParams["font.size"] = "16"
print("The fractal dimension is ", D)
plt.plot(-np.log(scales), np.log(Ns), "o", mfc="none",
    label="Box count data")
plt.plot(-np.log(scales), np.polyval(coeffs, np.log(scales)),
    label="Line of best fit")
plt.xlabel("$-s \log \ell$")
plt.ylabel("$\log N$")
plt.legend()
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_178_0.png)

图 11.4 (a) 谢尔宾斯基三角形的填充二进制图像。(b) 数据点的最佳拟合直线。直线的斜率给出 (a) 中显示图形的分形维，\(D_f \approx 1.592278\)。

### 11.3 多重分形康托集

要获得多重分形康托集，只需如图 11.5(a) 所示为分形的左段和右段分配权重（概率）。第 $q$ 阶矩（或划分函数）$Z_q$ 定义为

$Z_q = \sum_{i=1}^N p_i^q(\ell), \quad (11.2)$

其中 $p_i$ 是权重（概率），其和为一，$\ell$ 是长度尺度。对于自相似多重分形集，标度函数 $\tau(q)$ 满足方程：

$\sum_{i=1}^N p_i^q r_i^{\tau(q)} = 1,$

其中 $r_i$ 是分割比。广义维数（记为 $D_q$）和标度函数 $\tau(q)$ 定义为

$\tau(q) = D_q(1-q) = \frac{\ln Z_q(\ell)}{-\ln \ell}, \quad (11.3)$

然后使用以下公式确定维数的 $f(\alpha)$ 谱：

$f(\alpha(q)) = q\alpha(q) + \tau(q), \quad \alpha = -\frac{\partial \tau}{\partial q}, \quad (11.4)$

#### 示例 11.3.1. 绘制康托集的 $f(\alpha)$ 维数谱，已知 $p_1 = \frac{1}{9}$ 且 $p_2 = \frac{8}{9}$。

解答。使用方程 (11.2) 至 (11.4) 和 Program_11e.py，康托集的 $f(\alpha)$ 维数谱如图 11.5(b) 所示。

```python
# Program_11e.py: Cantor set multifractal.
from sympy import symbols, log, diff, plot
import matplotlib.pyplot as plt
from sympy.plotting import plot_parametric
plt.rcParams["font.size"] = "16"
p1, p2 = 1 / 9, 8 / 9
q, x = symbols("q x")
tau = log(p1**q + p2**q) / log(3)
alpha = -diff(tau, q)
f = alpha * q + tau
x = q
p1 = plot_parametric(alpha, f, (q, -10, 10), xlabel=r'$\alpha$',
                     ylabel=r'$f(\alpha)$', show=False)
p2 = plot(x, q, (x, 0, 0.7), line_color="r", show=False)
p1.append(p2[0])
p1.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_181_0.png)

图 11.5. (a) 多重分形康托集。(b) 当 \( p_1 = \frac{1}{9} \) 且 \( p_2 = \frac{8}{9} \) 时的 \( f(\alpha) \) 多重分形谱。红线为 \( f(\alpha) = \alpha \)。

#### 示例 11.3.2. 绘制使用图 11.6(a) 中所示图案生成的多重分形的 \( f(\alpha) \) 维数谱，已知 \( p_1 = 0.1 \)、\( p_2 = 0.15 \)、\( p_3 = 0.2 \) 和 \( p_4 = 0.55 \)。

解答。使用方程 (11.2) 至 (11.4) 和 Program_11f.py，多重分形的 \( f(\alpha) \) 维数谱如图 11.6(b) 所示。

```python
# Program_11f.py: Multifractal f(alpha) spectrum.
from sympy import symbols, log, diff, plot
import matplotlib.pyplot as plt
from sympy.plotting import plot_parametric
plt.rcParams["font.size"] = "16"
p1, p2, p3, p4 = 0.1, 0.15, 0.2, 0.55
q, x = symbols("q x")
tau = log(p1**q + p2**q + p3**q + p4**q) / log(2)
alpha = -diff(tau, q)
f = alpha * q + tau
x = q
p1 = plot_parametric(alpha, f, (q, -15, 10), xlabel=r'$\alpha$',
                     ylabel=r"$f(\alpha)$", show=False)
p2 = plot(x, q, (x, 0, 2.2), line_color="r", show=False)
p1.append(p2[0])
p1.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_182_0.png)

图 11.6 (a) 多重分形集平面图案。(b) 当 $p_1 = 0.1$、$p_2 = 0.15$、$p_3 = 0.2$ 和 $p_4 = 0.55$ 时的 $f(\alpha)$ 多重分形谱。红线为 $f(\alpha) = \alpha$。

多重分形在测量表面上物体的密度、分散和聚集方面非常有用。应用范围广泛，例如，参见 [9] 用于材料科学中阻燃填料/聚合物复合材料的预测，[10] 用于石墨烯宏观电极制造中电化学沉积的研究，[11] 用于识别表面粗糙度如何影响真菌孢子结合，以及 [2] 和 [12] 用于量化不同化学性质和地形表面上微生物细胞分散的模式。

### 11.4 曼德尔布罗特集

曼德尔布罗特集是复数（记为 $c$）的集合，这些复数在从 $z_0 = 0$ 开始迭代函数 $f_c(z_n) = z_{n+1} = z_n^2 + c$ 时保持有界。像素根据迭代越过某个边界的速度着色。有关更多详情，感兴趣的读者请参阅 [7]。

#### 示例 11.4.1. 使用 Python 绘制曼德尔布罗特集。

解答。Program_11g.py 列出了绘制图 11.7 中显示的曼德尔布罗特集的代码。鼓励读者在网上查找曼德尔布罗特集缩放的视频。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_183_0.png)

图 11.7 曼德尔布罗特集。该对象是一个数学常数，类似于数字 $\pi$，并且包含无限多的细节。

```python
# Program_11g.py: The Mandelbrot Set.
import matplotlib.pyplot as plt
import numpy as np
import matplotlib.cm as cm
xmin, xmax, ymin, ymax = -2.5, 1, -1.5, 1.5
xrange = xmax - xmin
yrange = ymax - ymin
def get_iter(c: complex, thresh: int = 4, max_steps: int = 25) -> int:
    z, i = c, 1
    while i < max_steps and (z * z.conjugate()).real < thresh:
        z = z * z + c
        i += 1
    return i
def plotter(n, thresh, max_steps = 25):
    mapper = lambda x, y: (4 * (x - n / 2) / n, 4 * (y - n / 2) / n)
    img = np.full((n, n), 255)




```
x_lower = 0
x_upper = 5*n/8
y_lower = 2*n/10
y_upper = 8*n/10
for x in range(x_lower, x_upper):
    for y in range(y_lower, y_upper):
        it = get_iter(complex(*mapper(x, y)), thresh=thresh, \
                      max_steps=max_steps)
        img[y][x] = 255 - it
return img[y_lower:y_upper, x_lower:x_upper]
n=1000
img = plotter(n, thresh=4, max_steps=50)
fig, ax = plt.subplots(figsize=(7,7))
plt.imshow(img, cmap = cm.seismic)
plt.axis("off")
plt.show()
```

### 练习

- 11.1 修改 Program_11a.py 以绘制科赫方形分形，其中科赫方形曲线连接到单位正方形的外边缘。确定真分形所围成的面积。

- 11.2 使用盒计数法估计巴恩斯利蕨的分形维数。

- 11.3 绘制科赫曲线多分形的 \( f(\alpha) \) 谱，图案如图 11.8 所示，已知 \( p_1 = \frac{1}{9} \) 和 \( p_2 = \frac{4}{9} \)。

- 11.4 使用图案矩阵绘制平面的多分形 \( f(\alpha) \) 谱：
- \( M = \begin{pmatrix} 0.05 & 0.1 & 0.2 \\ 0.04 & 0.3 & 0.03 \\ 0.15 & 0.06 & 0.07 \end{pmatrix} \).

在第 12 章中，你将被要求使用图像处理技术获取该多分形的图像。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_184_0.png)

图 11.8 科赫曲线多分形的图案。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

### 延伸阅读

- [1] Barnsley, M.F. (2012). *无处不在的分形*, 第3版. Dover Publications, New York.

- [2] Evans, A., Slate, A.J., Tobin, M. et al. (2022). 多分形分析以确定表面地形对不同组织球形细菌的分布、密度、离散和聚集的影响. *抗生素*. **11**, 1050551.

- [3] Falconer, K. (2003). *分形：简明介绍*. Oxford University Press, Oxford.

- [4] Falconer, K. (2014). *分形几何：数学基础与应用*. Wiley, New York.

- [5] Harte, D. (2001). *多分形：理论与应用*. Chapman and Hall, London.

- [6] Linton, O. (2021). *分形：混沌边缘*. Bloomsbury Publishing, London.

- [7] Mandelbrot, B.B. (2014). *分形与混沌：曼德尔布罗特集及其外延*. Springer, New York.

- [8] Mandelbrot, B.B. (2020). *分形：形式、偶然与维度*. Echo Point Books and Media, 重印版.

- [9] Mills, S.L., Lees G.C., Liauw C.M. et al. (2005). 基于 SEM 图像的多分形分析，对阻燃剂填充-聚合物复合材料分散评估后的物理性能进行预测. *J. 大分子科学 B- 物理*. **44**(6), 1137–1151.

- [10] Slate, A.J., Whitehead, K.A., Lynch, S. et al. (2020). 通过电化学装饰增材制造的石墨烯宏观电极与 MoO2 纳米线：展示表面形貌的一种方法. *J. 物理化学 C*. **124**(28), 15377–15385.

- [11] Whitehead, K.A., El Mohtadi M., Lynch, S. et al. (2021). 多样的表面特性揭示底材粗糙度影响真菌孢子结合. *iScience*. **24**(4), 102333.

- [12] Wickens, D., Lynch, S., Kelly, P. et al. (2014). 使用多分形分析量化不同化学性质和地形表面上微生物细胞的分散模式、密度和聚集. *J. 微生物学方法*. **104**, 101–108.

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 图像处理

图像处理是计算机科学的一个分支，是将图像转换为数字形式以执行某些操作并从中获取有用信息的过程。第一个例子涉及灰度图像，向读者展示如何创建多分形图像。第二个例子涉及彩色图像及确定特定颜色的像素数量。在第三个例子中，使用统计方法分析表面上的微生物图像。本章以医学成像中的两个例子结束。在第一个例子中，使用滤波获得人类视网膜视网膜血管架构的图像。验光师可以监测这些图像，以发现潜在的视网膜、全身、神经系统和脑血管疾病及风险。在最后一个例子中，使用分割和掩膜来检测人脑中的肿瘤。有关使用 Python 进行图像处理和分析的在线文档非常丰富。本书作者使用了 scikit-image：

https://scikit-image.org.

Scikit-image 是一套用于图像处理的算法集合，随 Anaconda 一起打包。它包括用于分析、颜色操作、对比度和曝光、裁剪、特征检测、滤波、几何变换、形态学、分割等方面的算法。它设计为与 Python 数值和科学库 numpy 和 scipy 互操作。

建议读者在继续本章之前先浏览 scikit-image 网页。还有其他包可用，例如 OpenCV 和 Python 图像库 (Pillow/PIL)。有关图像处理的出版书籍很多，主流书籍包括 [2] 和 [3]，而 [4] 和 [5] 是专门的 Python 书籍。对生物信号和医学图像处理感兴趣的读者，请参见 [1] 和 [6]。

### 目标与目的：

- 提供图像处理的教程指南。
- 展示如何操作图像。
- 提供分析图像的工具。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_188_0.png)

图 12.1 (a) 权重分布图案。(b) 多分形图像。要获得图 1，在 Spyder 中，在首选项下，确保图形后端设置为 Automatic。图中坐标 (71.0,144.9) 处的像素值为 1.24e+04，如图右上角所示。

本章结束时，读者应能够

- 加载和保存图像；
- 对彩色、灰度和黑白图像进行分析；
- 对医学图像进行简单的图像处理。

### 12.1 图像处理、数组和矩阵

#### 示例 12.1.1. 使用 Spyder，利用给定的矩阵图案构建灰度多分形格网图像。多分形是一种非均匀分形。

解答。Program_12a.py 展示了如何通过在格网上将简单图案应用到越来越小的正方形来构建 512×512 像素值矩阵。图 12.1 显示了图案以及调整对比度后的灰度图像。当你用鼠标在图像上滚动时，会注意到图像右上角的数字会发生变化。请注意，x 值位于 x 轴上，从左到右读取。在图像分析中，y 值沿垂直轴从上到下运行。坐标位置 (71.0,144.9) 处的像素值等于 1.24e+04，如图 12.1(b) 所示。

```
# Program_12a.py: Generating a multifractal image.
import numpy as np
import matplotlib.pyplot as plt
from skimage import exposure, io, img_as_ubyte

p1, p2, p3, p4 = 0.1, 0.2, 0.3, 0.4     # See motif.
p = [[p1, p2], [p3, p4]]
for k in range(1, 9, 1):                # 512x512 image.
    M = np.zeros((2 ** k (k + 1), 2 ** (k + 1)))
    M.tolist()
    for i in range(2**k):
        for j in range(2**k):
            M[i][j] = p1 * p[i][j]
            M[i][j + 2**k] = p2 * p[i][j]
            M[i + 2**k][j] = p3 * p[i][j]
            M[i + 2**k][j + 2**k] = p4 * p[i][j]
p = M
M = exposure.adjust_gamma(M, 0.2)       # Change the contrast.
plt.imshow(M, cmap="gray", interpolation="nearest")
im = np.array(M, dtype="float64")
im = exposure.rescale_intensity(im, out_range="float")
im = img_as_ubyte(im)
# Save the image as a portable network graphics (png) image.
io.imsave("Multifractal.png", im)
io.imshow(im)
```

### 12.2 彩色图像

#### 示例 12.2.1. 确定辣椒彩色图像中的红色像素数量。

解答。Program 12b.py 展示了如何在图像中计数彩色像素。图像 peppers.jpeg（参见图 12.2(a)）必须与 Program_12b.py 位于同一文件夹中。命令 peppers.shape 给出图像尺寸为 (700, 700, 3)，这意味着图像为 700×700 像素，每个像素都有一个关联的 RGB 值。下一个命令 peppers[400,400] 列出坐标位置 (400,400) 处像素的 RGB 值，即数组 [226 2 12]，数据类型为 uint8，这意味着 RGB 值每个范围从 0 到 255。Program_12b.py 选取红色值大于 190、绿色值小于 120、蓝色值小于 170 的像素，并将这些像素计为红色像素。随后将这些像素赋值为 1，其他像素赋值为 0，从而得到图 12.2(b) 中的二值化图像。最后，使用 sum 函数确定白色像素（1）的总数，从而得出原始图像中红色像素的数量。

```
# Program_12b.py: Counting colored pixels.
from skimage import io
import numpy as np
import matplotlib.pyplot as plt
peppers = io.imread("peppers.jpeg")
plt.figure(1)
```



![](img/ec6a40196ba6c0ab28d228afc7eab7d9_190_0.png)

图 12.2 (a) 辣椒的彩色图像。(b) 红色像素的二值化图像。原始图像 peppers.jpeg 中约有 96,897 个红色像素。请注意，由于光照原因，一些红色像素丢失了。

```python
io.imshow(peppers)
print("Image Dimensions=" , peppers.shape)
print("peppers[100,100]=",peppers[400,400])
Red = np.zeros((700,700))
for i in range(700):
    for j in range(700):
        if peppers[j,i,0]>190 and peppers[j,i,1]<120 \
        and peppers[j,i,2]<170:
            Red[j,i]=1
        else:
            Red[j,i]=0
plt.figure(2)
plt.imshow(Red,cmap="gray")
pixel_count = int(np.sum(Red))
print("There are {:,} red pixels".format(pixel_count))
```

### 12.3 图像统计分析

#### 示例 12.3.1. 对表面微生物图像（使用扫描电子显微镜获得）进行一些统计分析。

解答。参见图 12.3。Program_12c.py 读取图像 microbes.png，将灰度图像转换为二值图像，确定簇的质心坐标，生成簇面积与簇数量的直方图，最后，使用 Canny 边缘检测器确定簇的边缘

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_191_0.png)

图 12.3 (a) 原始图像，microbes.png。(b) 微生物簇的二值图像。(c) 叠加在原始图像上的簇质心。(d) 数据直方图。

微生物。该图像来自我们关于表面特性对细菌保留影响的研究论文 [7]，在该论文中，我们使用多重分形分析来提供密度、分散和聚集的定量度量。多重分形在第 11 章中讨论。

共有 106 个细胞簇，总计 38,895 个白色像素。程序还会打印出各个簇的面积。请注意，程序还绘制了簇的边缘（程序中的 fig5），但图片在书中不会清晰。

```python
# Program_12c.py: Statistical Analysis on Microbes.
import matplotlib.pyplot as plt
from skimage import io , measure
import numpy as np
from skimage.measure import regionprops
from scipy import ndimage
from skimage import feature
microbes_img = io.imread("Microbes.png")
fig1 = plt.figure() # Original image.
plt.imshow(microbes_img,cmap="gray", interpolation="nearest")
width, height, _ = microbes_img.shape
fig2 = plt.figure() # Binary image.
binary = np.zeros((width, height))
for i, row in enumerate(microbes_img):
    for j, pixel in enumerate(row):
        if pixel[0] > 80:
            binary[i, j] = 1
plt.imshow(binary,cmap="gray")
print("There are {:,} white pixels".format(int(np.sum(binary))))
blobs = np.where(binary>0.5, 1, 0)
labels, no_objects = ndimage.label(blobs)
props = regionprops(blobs)
print("There are {:,} clusters of cells:".format(no_objects))
# fig3. Centroids of the clusters.
object_labels = measure.label(binary)
some_props=measure.regionprops(object_labels)
fig, ax = plt.subplots(1,1)
plt.axis('off')
ax.imshow(microbes_img,cmap="gray")
centroids = np.zeros(shape=(len(np.unique(labels)),2))
for i , prop in enumerate(some_props):
    my_centroid = prop.centroid
    centroids[i, :]=my_centroid
    ax.plot(my_centroid[1],my_centroid[0],"r+")
#print(centroids)
fig4 = plt.figure() # Histogram of the data.
labeled_areas = np.bincount(labels.ravel())[1:]
print(labeled_areas)
plt.hist(labeled_areas,bins=no_objects)
plt.xlabel("Area",fontsize=15)
plt.ylabel("Number of clusters",fontsize=15)
plt.tick_params(labelsize=15)
fig5 = plt.figure() # Canny edge detector.
edges=feature.canny(binary,sigma=2,low_threshold=0.5)
plt.imshow(edges,cmap=plt.cm.gray)
plt.show()
```

### 12.4 医学图像处理

医学图像处理通常包括使用和探索通过磁共振成像（MRI）扫描仪或计算机断层扫描（CT）扫描仪获得的人体 3D 图像数据集，CT 扫描仪使用 X 射线和计算机来创建人体内部的详细图像。本节将仅考虑 2D 图像。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_193_0.png)

图 12.4 (a) 人眼视网膜的原始图像。(b) 使用 Sato 脊滤波器进行血管架构追踪。

#### 示例 12.4.1. 从人眼视网膜图像中获取视网膜血管架构图像。

解答。参见图 12.4。Program_12d.py 从 skimage 数据集中读取人眼视网膜图像（参见图 12.4(a)），然后将图像转换为灰度图，并应用 Sato 滤波器以获取视网膜中血管架构的二值图像（参见图 12.4(b)）。

```python
# Program_12d.py: Vascular architecture tracing using ridge filters.
import matplotlib.pyplot as plt
from skimage.color import rgb2gray
from skimage import color, data, filters
from skimage import morphology
retina_source = data.retina()
_, ax = plt.subplots()
ax.imshow(retina_source)
retina = color.rgb2gray(retina_source)
t0, t1 = filters.threshold_multiotsu(retina, classes=3)
mask = (retina > t0)
vessels = filters.sato(retina, sigmas=range(1, 10)) * mask
img_gray = rgb2gray(vessels)
t = 0.015
binary_mask = img_gray > t
fig, ax = plt.subplots()
# Remove small objects.
binary_mask = morphology.remove_small_objects(binary_mask, 600)
plt.imshow(binary_mask, cmap="gray")
plt.show()
```

#### 示例 12.4.2. 使用图像分割和掩膜来识别人脑图像中的肿瘤和其他特征。

解答。参见图 12.5。图像分割是将图像分割成多个段的过程。使用简单线性迭代聚类（SLIC）算法生成超像素，超像素是共享共同特征（如像素强度）的像素组。掩膜用于减少图像噪声并改善分割结果。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_195_0.png)

图 12.5 (a) 带有肿瘤的人脑原始图像。(b) 计算掩膜以识别肿瘤。(c) SLIC 图像。(d) 掩膜中的 SLIC。

```python
# Program_12e.py: Segmentation of a human brain.
import matplotlib.pyplot as plt
from skimage import color
from skimage import morphology
from skimage import segmentation
import matplotlib.image as img
num_segs , threshold = 100 , 0.82
img = img.imread("Brain.jpg")
# Compute a mask
lum = color.rgb2gray(img)
mask = morphology.remove_small_holes(
    morphology.remove_small_objects(lum > threshold , 500) , 500)
mask = morphology.opening(mask, morphology.disk(3))
# SLIC result
slic = segmentation.slic(img, n_segments=num_segs, start_label=1)
# SLIC result in Mask
m_slic = segmentation.slic(img, n_segments=num_segs, mask=mask, \
    start_label=1)
# Display result
fig, ax_arr = plt.subplots(2, 2, sharex=True, sharey=True, \
    figsize=(10, 10))
ax1, ax2, ax3, ax4 = ax_arr.ravel()
ax1.imshow(img)
ax1.set_title("Brain.jpg")
ax2.imshow(mask, cmap="gray")
ax2.set_title("Mask")
ax3.imshow(segmentation.mark_boundaries(img, slic))
ax3.contour(mask, colors="red", linewidths=1)
ax3.set_title("SLIC")
ax4.imshow(segmentation.mark_boundaries(img, m_slic))
ax4.contour(mask, colors="red", linewidths=1)
ax4.set_title("SLIC in Mask")
for ax in ax_arr.ravel():
    ax.set_axis_off()
plt.tight_layout()
plt.show()
```

### 练习

- 12.1 使用矩阵模式：

\( M = \begin{pmatrix} 0.05 & 0.1 & 0.2 \\ 0.04 & 0.3 & 0.03 \\ 0.15 & 0.06 & 0.07 \end{pmatrix} ,\)

获取一个 729 × 729 像素的多重分形图像。

- 12.2 编辑 Program_12.py 以获取图 12.2(a) 中黄色像素的二值化图像。在互联网上查找如何从图像中删除对象，并确定原始图像中黄色像素的数量。

- 12.3 确定图 12.4(b) 图像中血管长度的近似值。

- 12.4 确定图 12.5(a) 中绘制的人脑（Brain.jpg）肿瘤面积占人脑面积的百分比。不要包括头骨的任何部分。绘制图像以表示您的结果。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

### 延伸阅读

- [1] Birkfellner, M. (2017). 应用医学图像处理，第 2 版：基础课程。Taylor & Francis, New York.

- [2] Burger, W. 和 Burge M.J. (2013). 数字图像处理原理：高级方法。Springer, New York.

- [3] Gonzalez, R.C. (2018). 数字图像处理，第 4 版。Pearson, India.

- [4] Dey, S. (2020). Python 图像处理食谱：60 多个配方，帮助您轻松执行复杂的图像处理和计算机任务。Packt Publishing, Birmingham, UK.

- [5] Pajankar, A. (2019). Python 3 图像处理：使用 Python 3、NumPy、Matplotlib 和 SciKit-image 学习图像处理。BPB Publications, India.

- [6] Stemlow, J.L. 和 Griffel, B. (2014). 生物信号和医学图像处理，第 3 版。CRC Press, New York.

- [7] Tetlow, L., Lynch, S. 和 Whitehead, K. (2017). 表面特性对细菌保留的影响：一项利用不锈钢和 TiN/25.65 at %Ag 基底的研究。Food and Bioproducts Processing 102, 332-339.





## 常微分方程与偏微分方程的数值方法

数值方法是数学的一个分支，它利用数值逼近来求解数学分析中的问题。已有许多关于数值方法的书籍出版，读者可能对以下 Python 相关书籍感兴趣 [3]、[4] 和 [5]。由于本书关注科学计算和现实世界问题的建模，重点在于常微分方程（ODEs）和初值问题（IVPs）以及偏微分方程（PDEs）和边值问题（BVPs）的数值解。第一部分讨论欧拉方法，该方法利用线性逼近和泰勒级数，在短距离内取小切线，以近似求解初值问题的解。欧拉方法是一种一阶单步方法，对某些系统会失效。一种更鲁棒且可以说最有用的多步求解器是四阶龙格-库塔方法 [2]，也称为 RK4。第二部分列出了该求解器的算法，并给出了一个简单示例。第三部分和第四部分讨论 PDEs，涉及多元函数，在科学领域有广泛应用。第三部分和第四部分在分别建模绝热棒中的热量和弦的振动时使用有限差分方法。更多示例在章末练习中介绍。关于 PDEs 的理论，读者可参考 [1] 和 [6] 等。

读者应注意，Python 有几个用于求解初值问题的内置函数，包括来自 SciPy 库的 solve_ivp 和 odeint。

### 目标与宗旨：

- 介绍用于 ODEs 的欧拉方法和龙格-库塔方法；
- 介绍用于 PDEs 的数值方法。

在本章结束时，读者应能够

- 使用欧拉方法和龙格-库塔方法数值求解 ODEs；
- 使用有限差分近似数值求解某些 PDEs。

### 13.1 求解 IVPs 的欧拉方法

欧拉方法是求解如下形式 IVPs 的最简单的一阶数值方案：

$$ \frac{dy}{dx} = f(x, y(x)), \quad y(x_0) = y_0. $$ (13.1)

它是一阶方法，因为局部误差与步长（记为 \( h \)）的平方成正比，而全局误差与 \( h \) 成正比。欧拉方法可以通过几何方法推导，如图 13.1(a) 所示，也可以通过考虑函数的泰勒级数展开来推导：

$$ y(x_n + h) = y(x_n) + h \frac{dy}{dx}(x_n) + \frac{1}{2} h^2 \frac{d^2y}{dx^2}(x_n) + \mathcal{O}\left(h^3\right), $$ (13.2)

其中 \( h \) 是步长。忽略方程 (13.2) 中的二次项及更高阶项，并使用方程 (13.1) 的第一部分，我们得到

$$ y(x_n + h) = y(x_{n+1}) = y(x_n) + hf(x_n, y_n). $$

令 \( y(x_{n+1}) = y_{n+1} \) 和 \( y(x_n) = y_n \)，即可得到欧拉迭代公式。

#### 定义 13.1.1. 求解形式为 (13.1) 的 IVP 的欧拉显式迭代公式定义为

$$ y_{n+1} = y_n + hf(x_n, y_n). $$ (13.3)

该迭代公式在 Python 中易于实现。

#### 示例 13.1.1. 使用欧拉方法求解 IVP：

$$ \frac{dy}{dx} = 1 - y(x), \quad y(0) = 2. $$ (13.4)

**解答。** 程序 13a.py 对该 IVP 应用了欧拉方法。注意，在此情况下，解析解可以由 Python 计算，且等于 \( y(x) = 1 + e^{-x} \)。数值解与解析解曲线的对比见图 13.1(b)。

```
# Program 13a.py: Euler's Method for an IVP.
import numpy as np
import matplotlib.pyplot as plt
f = lambda x, y: 1 - y # The ODE.
h, y0 = 0.1 , 2 # Step size and y(0).
x = np.arange(0, 1 + h, h) # Numerical grid.
y = np.zeros(len(x)) ; y[0] = y0
for n in range(0, len(x) - 1):
    y[n + 1] = y[n] + h*f(x[n] , y[n])
plt.rcParams["font.size"] = "16"
plt.figure()
plt.plot(x, y, "ro--", label='Numerical Solution')
plt.plot(x, np.exp(-x) + 1, "b-", label="Analytical Solution")
plt.xlabel("x")
plt.ylabel("y(x)")
plt.grid()
plt.legend(loc="upper right")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_199_0.png)

图 13.1 (a) 欧拉方法的几何方法。红色虚线是曲线 y(x) 在点 (xn, yn) 处的切线。参见方程 (13.3)。(b) 当 h = 0.1 时，IVP (13.4) 的数值解与解析解。通过减小步长 h 可以改进数值解。

### 13.2 龙格-库塔方法 (RK4)

可以通过减小步长来提高欧拉方法的精度，但这并不高效，且可能不稳定。作为替代方案，使用高阶方法可以提高效率和精度。最流行的高阶方法是四阶龙格-库塔（RK4）方法，它在一个区间内对四个斜率（例如 k1 到 k4）进行采样，并取平均值来近似 yn+1。几何解释见图 13.2(a)。它是四阶方法，因为局部截断误差为 O(h^5) 阶，全局误差为 O(h^4) 阶。

#### 定义 13.2.1. 四阶龙格-库塔方法的迭代公式为

\(\begin{aligned} y_{n+1} &= y_n + \frac{1}{6} (k_1 + 2k_2 + 2k_3 + k_4), \\ k_1 &= hf(x_n, y_n), \\ k_2 &= hf \left( x_n + \frac{h}{2}, y_n + \frac{k_1}{2} \right), \\ k_3 &= hf \left( x_n + \frac{h}{2}, y_n + \frac{k_2}{2} \right), \\ k_4 &= hf(x_n + h, y_n + k_3). \end{aligned}\)
(13.5)

该算法在 Python 中易于实现，可对比程序 13a.py 和程序 13b.py。

#### 示例 13.2.1. 使用 RK4 算法，即方程 (13.5)，求解 IVP (13.4)。

**解答。** 程序 13b.py 列出了求解 IVP (13.4) 的 RK4 方法，图 13.2(b) 显示了数值解和解析解，在此情况下两者无法区分。

```
# Program 13b.py: RK4 Method for an IVP.
import numpy as np
import matplotlib.pyplot as plt
f = lambda x, y: 1 - y  # The ODE.
h, y0 = 0.1 , 2  # Step size and y(0).
x = np.arange(0, 1 + h, h) # Numerical grid.
y = np.zeros(len(x)) ; y[0] = y0
for n in range(0, len(x) - 1):
    k1 = h * f(x[n], y[n])
    k2 = h * f(x[n] + h/2, y[n] + k1/2)
    k3 = h * f(x[n] + h/2, y[n] + k2/2)
    k4 = h * f(x[n] + h, y[n] + k3)
    k = (k1 + 2 * k2 + 2 * k3 + k4) / 6
    y[n+1] = y[n] + k
plt.rcParams["font.size"] = "16"
plt.figure()
plt.plot(x, y, "ro--", label="Numerical Solution")
plt.plot(x, np.exp(-x) + 1, "b-", label="Analytical Solution")
plt.xlabel("x")
plt.ylabel("y(x)")
plt.legend(loc="upper right")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_200_0.png)

图 13.2 (a) RK4 方法的几何解释。(b) 使用 RK4 求解 IVP (13.4) 的数值解和解析解。

有许多可用的数值方法，使用 Python 实现迭代公式非常直接。读者将被要求对后向（隐式）欧拉方法和两步隐式 Adams-Bashforth 方法进行文献调研，以求解章末练习中的问题。

### 13.3 有限差分法：热方程

其余部分介绍了用于求解 PDEs 的有限差分法（FDM）。还有其他数值方法可用，感兴趣的读者可以研究稳定性、边界条件、网格无关性、验证和确认，例如参见 [1] 和 [6]。有三个著名的 PDEs，即：

一维扩散方程：这是一个抛物型 PDE，可以写成

\(\frac{\partial U}{\partial t} = \alpha \frac{\partial^2 U}{\partial x^2},\)
(13.6)

可用于建模绝热棒中的热量，见图 13.3(a)。

波动方程：这是一个双曲型 PDE，可以写成

\(\frac{\partial^2 U}{\partial t^2} = c^2 \frac{\partial^2 U}{\partial x^2},\)
(13.7)

可用于建模振动的吉他弦。

拉普拉斯方程：这是一个椭圆型 PDE，可以写成

\(\frac{\partial^2 U}{\partial x^2} + \frac{\partial^2 U}{\partial y^2} = 0,\)
(13.8)

可用于建模板中稳态温度分布。





为了求解这些以及其他偏微分方程，可以通过泰勒级数展开以如下方式构建一个FDM工具包。现在对于空间变量 \(x\)：

\(U(t, x_i + \Delta x) = U(t, x_i) + \Delta x U_x(t, x_i) + \frac{\Delta x^2}{2!} U_{xx}(t, x_i) + \mathcal{O}(\Delta x^n),\)

其中 \(U_x = \frac{\partial U}{\partial x}\) 且 \(U_{xx} = \frac{\partial^2 U}{\partial x^2}\)。假设 \(t = t_n\)，取右边的前两项并重排方程得到

\(U_x(t_n, x_i) = \frac{U(t_n, x_{i+1}) - U(t_n, x_i)}{\Delta x},\)

其中 \(x_{i+1} = x_i + \Delta x\)，并引入记号：

\(U_i^n = U(t_n, x_i),\)

从而得到一阶前向有限差分近似（FDA）：

\(U_x \approx \frac{U_{i+1}^n - U_i^n}{\Delta x}.\)

表13.1中的其他FDAs可以以类似方式推导，并可用于创建有限差分方案，以求得许多PDE的近似解。

#### 示例 13.3.1.
沿长度为 \(L\) 的绝缘金属棒的热扩散可以用PDE建模

\(U_t - \alpha U_{xx} = 0, \quad (13.9)\)

其中 \(\alpha\) 是热扩散率，由以下公式给出

\(\alpha = \frac{k}{\rho c_p},\)

其中 \(k\) 是热导率，\(\rho\) 是密度，\(c_p\) 是比热容。已知 \(L=1\)，\(\alpha=0.1\)，\(U(t,0)=0\)，\(U(t,L)=0\)，且杆中的初始温度为 \(U(0,x) = \sin(\frac{\pi x}{L})\)，使用合适的FDAs和Python绘制 \(0 \le t \le 1\) 的解曲线。从表13.1，使用时间上的前向差分FDA和空间上的对称差分FDA，方程(13.9)变为

\(\frac{U_i^{n+1} - U_i^n}{\Delta t} - \alpha \left( \frac{U_{i+1}^n - 2U_i^n + U_{i-1}^n}{\Delta x^2} \right) = 0,\)

并重排：

\(U_i^{n+1} = U_i^n + \frac{\alpha \Delta t}{\Delta x^2} (U_{i+1}^n - 2U_i^n + U_{i-1}^n). \quad (13.10)\)

一种所谓的冯·诺依曼稳定性分析表明，只要 \(\Delta t \le \frac{\Delta x^2}{2\alpha}\)，该方案就是稳定的。

**解答。** 程序13c.py使用方程(13.10)给出图13.3(b)。鼓励读者更改参数 \(\Delta x\) 和 \(\alpha\) 并观察其对稳定性的影响。该程序列出了非向量化（使用循环）和向量化命令。

| 偏导数 | FDA | 阶数和类型 |
| :--- | :--- | :--- |
| \(\frac{\partial U}{\partial x} = U_x\) | \(\frac{U_{i+1}^n - U_i^n}{\Delta x}\) | 一阶前向 |
| \(\frac{\partial U}{\partial x} = U_x\) | \(\frac{U_i^n - U_{i-1}^n}{\Delta x}\) | 一阶后向 |
| \(\frac{\partial U}{\partial x} = U_x\) | \(\frac{U_{i+1}^n - U_{i-1}^n}{2\Delta x}\) | 二阶中心 |
| \(\frac{\partial^2 U}{\partial x^2} = U_{xx}\) | \(\frac{U_{i+1}^n - 2U_i^n + U_{i-1}^n}{\Delta x^2}\) | 二阶对称 |
| \(\frac{\partial U}{\partial t} = U_t\) | \(\frac{U_i^{n+1} - U_i^n}{\Delta t}\) | 一阶前向 |
| \(\frac{\partial U}{\partial t} = U_t\) | \(\frac{U_i^n - U_i^{n-1}}{\Delta t}\) | 一阶后向 |
| \(\frac{\partial U}{\partial t} = U_t\) | \(\frac{U_i^{n+1} - U_i^{n-1}}{2\Delta t}\) | 二阶中心 |
| \(\frac{\partial^2 U}{\partial t^2} = U_{tt}\) | \(\frac{U_i^{n+1} - 2U_i^n + U_i^{n-1}}{\Delta t^2}\) | 二阶对称 |

表13.1 从泰勒级数展开推导出的偏导数有限差分近似（FDA）。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_203_0.png)

图13.3 (a) 绝缘棒中的热扩散，\(U(t, 0) = U(t, L) = 0, U(0, x) = \sin(\frac{\pi x}{L}), \alpha = 0.1, L = 1\)，对应方程(13.9)。(b) 数值解 \(U(t, x)\)，对于 \(0 \le t \le 1\)，当 \(\Delta t = 0.001\) 且 \(\frac{\Delta x^2}{2\alpha} = 0.002\) 时是稳定的。

```python
# Program 13c.py: The Heat Equation. Modeling heat in a rod.
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.cm as cm
nt, nx = 1001, 51
tmax, xmax, alpha = 1, 1, 0.1
dt , dx = tmax/(nt-1) , xmax/(nx-1)
U , x = np.zeros((nx,nt)) , np.linspace(0 , xmax , nx) # Initialize.
U[:,0] = np.sin(np.pi * x) # Initial conditions.
U[0,:] = U[-1,:] = 0
r = alpha * (dt / dx ** 2) # Boundary conditions.
# Vectorized solution.
for n in range(nt-1):
    U[1:-1,n+1]=U[1:-1,n]+r*(U[2:,n]-2*U[1:-1,n]+U[:-2,n])
# Non-vectorized commands using loops.
# for n in range(0,nt-1):
#     for i in range(0,nx-1):
#         U[0,n+1]=0
#         U[i,n+1] = U[i,n] + alpha*(dt/dx**2.0) * \
#         (U[i+1,n]-2.0*U[i,n]+U[i-1,n])
# for i in range(0 , nx):
#     x[i] = i * dx
plt.figure()
plt.rcParams["font.size"] = "16"
initial_cmap = cm.get_cmap("rainbow")
reversed_cmap=initial_cmap.reversed()
color=iter(reversed_cmap(np.linspace(0 , 1 , nt)))
for i in range(0 , nt , 10):
    c=next(color)
    plt.plot(x , U[:,i] , c = c)
plt.xlabel("x")
plt.ylabel("U(t,x)")
plt.ylim(0 , 1.2)
plt.show()
```

### 13.4 有限差分法：波动方程

本节最后部分涉及用于模拟吉他弦振荡的双曲型PDE。

#### 示例 13.4.1.
设 \(U(t,x)\) 表示距离 \(x\) 处和时间 \(t\) 时弦的位移。用于模拟弦振动的一维波动方程由以下公式给出

$U_{tt} - c^2 U_{xx} = 0,$ (13.11)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_205_0.png)

图13.4 吉他弦的振动。由运行Program13d.py产生的动画截图。弦以振荡方式振动，(a)–(d)，然后回到(a)。

其中 \( c^2 = \frac{T_0}{\rho} \)，\( T_0 \) 是张力，\(\rho\) 是密度。使用时间和空间上的对称差分FDA，证明

\( U_i^{n+1} = 2U_i^n - U_i^{n-1} + \frac{c^2 \Delta t^2}{\Delta x^2} (U_{i+1}^n - 2U_i^n + U_{i-1}^n) \). (13.12)

**解答。** Program_13d.py 使用方程(13.12)生成动画，截图如图13.4所示。弦的长度为 \( L = 100 \)，初始位移由程序中的 \( U[x, 0] = U[t, 0] \) 给出。在此问题中，取 \( c = 1 \)，\( U_t(x, 0) = 0 \)，\( U(0, t) = 0 \) 和 \( U(L, t) = 0 \)。

```python
# Program_13d.py: The wave equation. Vibrating string.
import numpy as np
from matplotlib import pyplot as plt
from matplotlib import animation
U = np.zeros((101, 3), float)
k = range(0 , 101)
c=1
def init():
    # U[x,0] initial condition.
    for i in range(0, 81):
        U[i, 0] = 0.00125*i
    for i in range (81, 101):
        U[i, 0] = 0.1 - 0.005*(i - 80)
def animate(num):
    for i in range(1, 100):
        U[i,2]=2*U[i,1]-U[i,0]+c**2*(U[i+1,0]-2*U[i,1]+U[i-1,1])
    line.set_data(k,U[k,2])
    for m in range (0,101):
        U[m, 0] = U[m, 1]
        U[m, 1] = U[m, 2]
    return line
fig = plt.figure()
ax=fig.add_subplot(111,autoscale_on=False,xlim=(0,101),ylim=(-4,4))
ax.grid()
plt.title("Vibrating String")
line, = ax.plot(k, U[k,0], lw=2)
plt.xlabel("x")
plt.ylabel("U(t,x)")
for i in range(3,100):
    U[i,2] = 2*U[i,1]-U[i,0]+c**2*(U[i+1,1]-2*U[i,1]+U[i-1,1])
anim = animation.FuncAnimation(fig, animate,init_func=init,frames = \
np.linspace(0,10,1000),interval=10,blit=False)
plt.show()
```

### 练习

13.1 欧拉方法可以修改以消除稳定性问题。对后向欧拉方法进行文献检索。该方法是一种隐式方法，迭代公式由以下公式给出：
\( y_{n+1} = y_n + hf(x_{n+1}, y_{n+1}) \)，
它是隐式的，因为迭代公式两边都有 \( y_{n+1} \) 项。使用隐式欧拉方法求解IVP：

\( \frac{dy}{dx} = (x - 3.2)y + 8x \exp \left( \frac{(x - 3.2)^2}{2} \right) \cos \left( 4x^2 \right), \quad \text{(P13.1)}\)

已知 \( x_0 = 0, y_0 = 1, h = 0.1 \) 和 \( 0 \le x \le 5 \)。使用隐式方法时，可以使用牛顿-拉夫森方法（见第5章）来求解隐式方程。绘制解并评论当 \( h \) 从 \( h = 0.1 \) 增加到 \( h = 0.5 \) 时的稳定性。为检查你的答案，解析解如图13.5所示。





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_207_0.png)

图 13.5 初值问题 (P13.1) 的解析解，其中 \(x_0 = 0, y_0 = 1, h = 0.1\) 且 \(0 \le x \le 5\)。

#### 13.2 使用书籍和互联网研究隐式 Adams-Bashforth 方法。两步 Adams-Bashforth 方法使用以下迭代公式：

\(x_{n+2} = x_{n+1} + \frac{h}{2} \left( 3f(t_{n+1}, x_{n+1}) - f(t_n, x_n) \right).\)

使用此迭代公式，并利用 RK4 方法计算初始步，绘制 IVP (13.10) 的解，其中 \(x_0 = 0, y_0 = 1, h = 0.1\) 且 \(0 \le x \le 5\)。

#### 13.3 线性输移方程（双曲线偏微分方程）的最简单形式为

\(U_t + v U_x = 0, \quad \text{(P13.2)}\)

其中 \(v\) 为输移速度。该方程模拟一维通道中的纯输移，且精确解易于计算。在模拟更复杂的双曲线偏微分方程时，可检查数值格式的稳定性。一阶迎风格式可通过对时间和位移均使用 FDA (13.9) 得到。证明输移方程可写为

\(U_i^{n+1} = U_i^n - v \frac{\Delta t}{\Delta x} \left( U_i^n - U_{i-1}^n \right).\)

已知 \(U(x, 0) = \exp(-200(x - 0.25)^2)\)，且精确解为 \(\exp(-200(x - vt - 0.25)^2)\)，当通道长度为 \(x = 1\) 且 \(v = 0.5\) 时，使用 Python 生成精确解和数值解。使用 101 个节点，因此 \(\Delta x = 0.01\)，\(\Delta t = 0.01\)。取虚节点 \(U_{-1} = U_1\) 和 \(U_N = U_{N-2}\)，使数值格式可行。探究改进结果的方法。\(t = 0.25, 0.5, 0.75\) 和 \(t = 1\) 秒的数值解如图 13.6 所示。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_208_0.png)

图 13.6 输移方程 (P13.2) 的解。(a) t = 0.25s；(b) t = 0.5s；(c) t = 0.75s；(d) t = 1s。

#### 13.4 二维热扩散方程由以下给出

\(U_t = \alpha \left( U_{xx} + U_{yy} \right),\)

使用时间上的前向差分和两个空间方向上的对称差分，证明

\( U_{i,j}^{n+1} = U_{i,j}^n + \frac{\alpha \Delta t}{\Delta x^2} (U_{i-1,j}^n - 2U_{i,j}^n + U_{i+1,j}^n) + \frac{\alpha \Delta t}{\Delta y^2} (U_{i,j-1}^n - 2U_{i,j}^n + U_{i,j+1}^n). \)

给定热扩散参数 \(\alpha = 0.01\)，\(\Delta x = \Delta y = 0.02\)，在 \(x\) 和 \(y\) 方向各取 50 个节点，并使用图 13.7(a) 所示的边界条件，对该问题进行数值求解。编写使用 for 循环进行迭代的程序，并编写向量化形式的程序。比较两个程序的运行时间。解如图 13.7(b) 所示，适用于 \(0 \le t \le 5\)。

习题解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_209_0.png)

图 13.7 (a) 金属板热扩散的边界条件。(b) 使用 Python 的数值解。

### 进一步阅读

- 1. DuChateau, P. 和 Zachmann, D. (2011)。*偏微分方程大纲*。McGraw Hill, New York.
- 2. Gottlieb, S. (2011)。*强稳定性保持 Runge-Kutta 和多步时间离散化*。World Scientific, Singapore.
- 3. Kong, Q. Siaw, T. 和 Bayen, A. (2020)。*Python 编程与数值方法：工程师和科学家指南*。Academic Press, Cambridge, MA.
- 4. Lambers, J.V., Sumner-Mooney, A.C. 和 Montiforte, V.A. (2020)。*数值分析探索：Python 版*。World Scientific, Singapore.
- 5. Linge, S. 和 Langtangen, H.P. (2018)。*面向计算的编程 - Python：Python 数值模拟温和入门*。Springer, New York.
- 6. Olver, P.J. (2016)。*偏微分方程导论*。Springer, New York.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_210_0.png)

Taylor & Francis Group

http://taylorandfrancis.com

## 物理学

物理学是研究物质和能量的性质及特性的科学分支。它包括天体物理学、电磁学、广义和特殊相对论、热学、力学、光学、信号处理和量子力学等学科，例如。它是与数学最接近的学科。第一节介绍快速傅里叶变换（fft）。在本书中，它用于信号处理和作为混沌探测器，但在现实世界中有更广泛的应用，并被许多人视为整个数学中最强大的工具。第二节源自非线性光学，给出了一个简单示例，说明复杂迭代映射如何用于建模光波通过非线性光纤的传播。接下来，描述了建模约瑟夫森结（一种超导非线性阈值振荡器）的方程。最后，使用一组常微分方程描述了三维空间中三个天体的运动，该方程组可使用欧拉方法进行数值求解。

### 目标与目的：

- 介绍快速傅里叶变换（fft）。
- 建模光通过非线性光纤的传播。
- 调查约瑟夫森结。
- 建模天体运动。

本章结束时，读者应能够

- 在信号处理和作为混沌探测器中使用 fft；
- 使用复杂迭代映射来建模简单光纤环谐振器中光的传播；
- 解释约瑟夫森结的动力学；
- 建模天体运动。

### 14.1 快速傅里叶变换

傅里叶变换是一种在科学（尤其是物理学）中有许多应用的数学变换。

定义 14.1.1. 连续傅里叶变换定义为

\( F(\omega) = \int_{-\infty}^{\infty} f(t)e^{-2\pi i \omega t} dt, \)

它将时间上的数学函数 \( f(t) \) 转换为频率上的函数 \( F(\omega) \)。新函数是函数 \( f \) 的傅里叶变换或傅里叶谱。

定义 14.1.2. 逆傅里叶变换定义为

\( f(t) = \int_{-\infty}^{\infty} F(\omega)e^{2\pi i \omega t} d\omega. \)

连续傅里叶变换将无限长的时域信号转换为无数正弦曲线的连续频谱。在许多物理应用中，科学家处理离散采样信号，通常以恒定间隔采样。对于此类数据，离散傅里叶变换是合适的。

定义 14.1.3. 长度为 \( N \) 的向量的离散傅里叶变换及其逆变换定义为

\( X_k = \sum_{n=1}^{N} x_n \omega_N^{(n-1)(k-1)}, \)

和

\( x_n = \frac{1}{N} \sum_{k=1}^{N} X_k \omega_N^{-(n-1)(k-1)}, \)

其中

\( \omega_N = e^{(-2\pi i)/N}, \)

且每个 \( X_k \) 是一个复数，它对函数 \( x_n \) 的正弦分量的幅度和相位进行编码。

快速傅里叶变换，或 fft，是计算离散傅里叶变换的一种算法。fft 最早由高斯于 1805 年发现，但现代形式归功于 Cooley 和 Tukey [4] 在 1965 年的工作。使用离散傅里叶变换计算一组 \( N \) 个数据点需要 \( \mathcal{O}(N^2) \) 次算术运算，而 fft 只需 \( \mathcal{O}(N \log N) \) 次运算即可计算相同的离散傅里叶变换。Python 中有一个 fft 函数用于计算 fft。

fft 是一种强大的信号分析工具，适用于声学、应用力学、通信、数字滤波、仪器、医学成像、模态分析、数值分析、地震测量和频谱分析等多种领域，例如。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_213_0.png)

图 14.1 (a) 带噪声信号，NS(t) = noise + 0.5sin(2π(60t)) + 1sin(2π(120t)) + 2sin(2π(30t))。(b) 幅度谱 |NS(f)|。你可以读取幅度和频率。在程序中增加采样点数 Ns 以提高精度。

示例 14.1.1. 傅里叶变换的常见用途是查找埋没在噪声时域信号中的信号频率分量。考虑以 800Hz 采样的数据。取一个包含幅度为 0.5 的 60Hz 正弦波、幅度为 1 的 120Hz 正弦波和幅度为 2 的 30Hz 正弦波的信号。用一些零均值随机噪声损坏它。使用 Python 绘制信号图，并编写一个程序来绘制信号的幅度谱。

解。图 14.1(a) 显示了三个正弦波之和被零均值随机噪声损坏（记为 NS(t)），图 14.1(b) 显示了 NS(t) 的幅度谱。绘制图形的程序列于 Program.14a.py 中。

```
# Program_14a.py: Fast Fourier transform of a noisy signal.
import numpy as np
import matplotlib.pyplot as plt
from scipy.fftpack import fft
Ns = 1000    # Number of sampling points
Fs = 800     # Sampling frequency
T = 1/Fs     # Sampling time
t = np.linspace(0, Ns*T, Ns)
amp1, amp2, amp3 = 0.5 , 1 , 2
freq1, freq2 , freq3 = 60 , 120 , 30
# Sum a 30Hz, 60Hz and 120 Hz sinusoid
x = amp1 * np.sin(2*np.pi * freq1*t) + amp2*np.sin(2*np.pi * freq2*t) \
    +amp3 * np.sin(2*np.pi * freq3*t)
NS = x + 0.5*np.random.randn(Ns)    # Add noise.
fig1 = plt.figure()
plt.plot(t, NS)
plt.xlabel("Time (ms)", fontsize=15)
plt.ylabel("NS(t)", fontsize=15)
```





plt.tick_params(labelsize=15)
fig2 = plt.figure()
Sf = fft(Ns)
xf = np.linspace(0, 1/(2*T), Ns//2)
plt.plot(xf, 2/Ns * np.abs(Sf[0:Ns//2]))
plt.xlabel("Frequency (Hz)", fontsize=15)
plt.ylabel("$|S(f)|^2$", fontsize=15)
plt.tick_params(labelsize=15)
plt.show()

对使用 Python 进行信号处理感兴趣的读者请参阅参考文献 [3]、[7] 和 [13]。fft 也可用作混沌探测器，示例见本章末尾的练习。

### 14.2 简单光纤环（SFR）谐振器

非线性光学是物理学的一个分支，研究非线性介质中的光。如需深入介绍，读者可参阅 [2]；关于应用，Agrawal 的书 [1] 提供了大量示例。非线性光学的一个主要应用涉及双稳态器件，即表现出滞后现象的器件。如需了解使用 Python 的非线性光学入门，读者可参阅 [8]。本节讨论非线性简单光纤环（SFR）谐振器，如图 14.2(a) 所示，这是一种著名的双稳态器件。用于建模该系统的简单复杂迭代映射是由 Ikeda 等人 [9] 推导的，他们将一组延迟微分方程简化为复杂迭代映射。对在非线性光学中使用延迟微分方程感兴趣的读者，可阅读我们关于旋转波近似内外延迟动力学双稳态的论文 [11]。Ikeda 推导的复杂迭代方程称为 Ikeda 映射

$E_{n+1} = A + B E_n e^{i|E_n|^2},$ (14.1)

其中，$E_n$ 是第 $n$ 个环上的光电场强度，$A = E_{in}$ 与输入功率相关，$0 \le B \le 1$ 给出了光纤耦合比的度量，即环中循环的光量。在程序中，$|A|^2$ 给出输入功率，$|E_n|^2$ 是输出功率。

示例 14.2.1. 使用 Python 为 Ikeda 映射 (14.1) 绘制分叉图，当输入功率 $|A|^2$ 增加到 $|A|^2 = 10$，然后再减小到零时，$B = 0.15$，且 15% 的光在环中循环。

解答。图 14.2(b) 显示了分叉图。存在稳态（周期一）行为、滞后现象，以及进入和退出混沌的周期倍增和周期减半。由于双稳态（滞后）环与不稳定性隔离，该器件可用于应用。在程序中，$1j = \sqrt{-1}$。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_215_0.png)

图 14.2. (a) 使用光纤构建的非线性简单光纤环（SFR）谐振器。红色曲线描绘了光纤中的激光。(b) 带反馈的 Ikeda 映射 (14.1) 分叉图。存在逆时针滞后环以及进入和退出混沌的周期倍增和周期减半。红点表示功率增加，蓝点表示功率减小。

```
# Program_14b.py: Bifurcation diagram of the Ikeda map.
from matplotlib import pyplot as plt
import numpy as np
B , phi , Pmax , En = 0.15 , 0 , 10 , 0 # phi is a linear phase shift.
half_N = 99999
N = 2*half_N + 1
N1 = 1 + half_N
esqr_up, esqr_down = [], []
ns_up = np.arange(half_N)
ns_down = np.arange(N1, N)
# Ramp the power up
for n in ns_up:
    En = np.sqrt(n * Pmax / N1) + B * En * np.exp(1j*(abs(En)**2 - phi))
    esqr1 = abs(En)**2
    esqr_up.append([n, esqr1])
esqr_up = np.array(esqr_up)
# Ramp the power down
for n in ns_down:
    En = np.sqrt(2 * Pmax - n * Pmax / N1) + \
    B*En * np.exp(1j*(abs(En)**2 - phi))
    esqr1 = abs(En)**2
    esqr_down.append([n, esqr1])
esqr_down=np.array(esqr_down)
fig, ax = plt.subplots()
xtick_labels = np.linspace(0, Pmax, 6)
ax.set_xticks([x / Pmax * N1 for x in xtick_labels])
ax.set_xticklabels(["{:.1f}".format(x) for x in xtick_labels])
plt.plot(esqr_up[:, 0], esqr_up[:, 1], "r.", markersize=0.1)
plt.plot(esqr_down[:, 0], esqr_down[:, 1], "b.", markersize=0.1)
plt.xlabel("Input Power", fontsize=15)
plt.ylabel("Output Power", fontsize=15)
plt.tick_params(labelsize=15)
plt.show()
```

### 14.3 约瑟夫森结

1962年，Brian Josephson 预测，在极低温度下（通常为 4 开尔文），超导电子对可以穿过绝缘层从一个超导体到另一个超导体，且无能量损失 [10]。关于该器件的历史、理论及其众多应用列表，读者可参阅 [15]。它们在量子力学电路、超导量子干涉装置（SQUIDs，可用作非常灵敏的磁强计）和快速单通量子（RSFQ）数字电路中具有重要应用。作为与本书第 III 部分相关的未来参考，约瑟夫森结（JJs）也是自然阈值振荡器，可以像生物神经元一样工作，参见 [6] 和 [12] 等。用于建模电阻分流约瑟夫森结 [6] 的无量纲微分方程写为：

\(\frac{d^2\phi}{d\tau^2} + \beta_J \frac{d\phi}{d\tau} + \sin\phi = \kappa, \quad (14.2)\)

其中，\(\phi\) 是相位差，\(\beta_J\) 是与约瑟夫森等离子体频率 \(\omega_J\) 成反比的参数，\(\kappa\) 表示结处的总电流，且 \(\frac{d\phi}{dt} = \omega_J \frac{d\phi}{d\tau}\)。假设 \(\frac{d\phi}{d\tau} = \Omega$，则二阶常微分方程 (14.2) 可写成两个一阶常微分方程组成的系统：

\(\frac{d\phi}{d\tau} = \Omega, \frac{d\Omega}{d\tau} = \kappa - \beta_J \Omega - \sin\phi, \quad (14.3)\)

其中，\(\eta = \beta_J \Omega$ 与电压成正比。

#### 示例 14.3.1. 证明在 \(\beta_J = 1.2\) 且 \(\kappa\) 从 \(\kappa = 0.1\) 增加到 \(\kappa = 2\) 时，电阻分流约瑟夫森结充当阈值振荡器。使用 Python 生成极限环分叉的动画。

解答。Program_14c.py 生成电阻分流约瑟夫森结相位肖像的动画，参见方程 (14.3)，当结处电流增加时。图 14.3 显示了动画的快照。

```
# Program_14c.py: Animation of a JJ limit cycle bifurcation.
from matplotlib import pyplot as plt
from matplotlib import animation
import numpy as np
from scipy.integrate import odeint
from matplotlib import style
fig=plt.figure()
myimages=[]
BJ = 1.2; TMax = 100;
def JJ_ODE(x, t):
    return [x[1],kappa-BJ*x[1]-np.sin(x[0])]
style.use("ggplot") # To give oscilloscope-like graph.
time = np.arange(0, TMax, 0.1)
x0=[0.1,0.1]
for kappa in np.arange(0.1, 2, 0.1):
    xs = odeint(JJ_ODE, x0, time)
    imgplot = plt.plot(np.sin(xs[:,0]), xs[:,1], "g-")
    myimages.append(imgplot)
my_anim=animation.ArtistAnimation(fig,myimages,interval=500,\
blit=False,repeat_delay=100)
plt.rcParams["font.size"] = "18"
plt.xlabel("$sin(\phi)$")
plt.ylabel("$\Omega$")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_217_0.png)

图 14.3. 电阻分流约瑟夫森结充当阈值振荡器的动画。结处电流从 \(\kappa = 0.1$ 增加到 \(\kappa = 2$。(a) 小 \(\kappa\) 时无振荡。(b) 接近阈值。(c) 在 \(\kappa \approx 1.0025$ 处发生极限环分叉。(d) 对于 \(\kappa > 1.0025$，极限环垂直向上移动。

### 14.4 行星体运动

经典力学中最简单的可求解问题是两体问题，可用于预测卫星、行星和恒星的轨道等。然而，两体问题可以完全求解，但引入第三体（或更多天体）后，用于建模系统的微分方程除特殊情况外，无法用一阶积分求解，必须采用数值方法。关于应用于天体力学的三体问题的更详细信息，读者可参阅 [14]。考虑三维空间中三个相互引力作用的天体的简单模型，质量为 $m_i$ 等（见图 14.4(a)），可使用牛顿运动方程进行建模：

$$
\frac{d\mathbf{r}_1}{dt} = \mathbf{v}_1, \quad \frac{d\mathbf{r}_2}{dt} = \mathbf{v}_2, \quad \frac{d\mathbf{r}_3}{dt} = \mathbf{v}_3; \\
\frac{d\mathbf{v}_1}{dt} = -Gm_2 \frac{\mathbf{r}_1 - \mathbf{r}_2}{|\mathbf{r}_1 - \mathbf{r}_2|^3} - Gm_3 \frac{\mathbf{r}_1 - \mathbf{r}_3}{|\mathbf{r}_1 - \mathbf{r}_3|^3}; \\
\frac{d\mathbf{v}_2}{dt} = -Gm_3 \frac{\mathbf{r}_2 - \mathbf{r}_3}{|\mathbf{r}_2 - \mathbf{r}_3|^3} - Gm_1 \frac{\mathbf{r}_2 - \mathbf{r}_1}{|\mathbf{r}_2 - \mathbf{r}_1|^3}; \\
\frac{d\mathbf{v}_3}{dt} = -Gm_1 \frac{\mathbf{r}_3 - \mathbf{r}_1}{|\mathbf{r}_3 - \mathbf{r}_1|^3} - Gm_2 \frac{\mathbf{r}_3 - \mathbf{r}_2}{|\mathbf{r}_3 - \mathbf{r}_2|^3}.
$$ (14.4)

其中，$G$ 是引力常数，$\mathbf{r}_1$ 和 $\mathbf{v}_1$ 分别是质量 $m_i$ 的位置和速度向量。

#### 示例 14.4.1. 使用欧拉数值方法求解常微分方程组 (14.4)，已知 $G=1, m_1=100, m_2=1, m_3=1, \mathbf{r}_1(0)=(0,0,0), \mathbf{v}_1(0)=(0,0,0)$ 且

- (i) $\mathbf{r}_2(0)=(1,0,0), \mathbf{v}_2(0)=(0,10,0); \mathbf{r}_3(0)=(-1,0,0), \mathbf{v}_3(0)=(0,-10,0)$;
- (ii) $\mathbf{r}_2(0)=(1,0,1), \mathbf{v}_2(0)=(0,10,0); \mathbf{r}_3(0)=(-1,0,1), \mathbf{v}_3(0)=(0,-10,0)$;
- (iii) $\mathbf{r}_2(0)=(1,0,1.0), \mathbf{v}_2(0)=(1,9,-1); \mathbf{r}_3(0)=(-1,0,0), \mathbf{v}_3(0)=(0,-10,0)$.

解答。Program_14d.py 使用方程 (14.4) 建模三体。轨道轨迹在图 14.4 中显示。请注意，在 Spyder 中，只需单击图像并移动鼠标即可旋转三维图像。

```
# Program_14d.py: Three Body Problem. Case (iii).
import numpy as np
import matplotlib.pyplot as plt
from numpy.linalg import norm
fig = plt.figure(figsize=(10, 10))
ax = fig.add_subplot(111, projection="3d")
xmax = 2
def Planets(r1,r2,r3,v1,v2,v3, G=1,m1=100,m2=1,m3=1):
```





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_219_0.png)

图 14.4. 三体问题。(a) 三个物体的位置和力。(b) 在条件 (i) 下方程 (14.4) 的圆周运动。红色和蓝色物体在平面上围绕较重的橙色物体沿圆形轨道运动。(c) 在条件 (ii) 下方程 (14.4) 的椭圆运动。(d) 在条件 (iii) 下看起来更随机的行为。

```python
r12 , r13 , r23 = norm(r1-r2) , norm(r1-r3) , norm(r2-r3)
dr1 , dr2 , dr3 = v1 , v2 , v3
dv1 = -G*m2*(r1-r2)/r12**3-G*m3*(r1-r3)/r13**3
dv2 = -G*m3*(r2-r3)/r23**3-G*m1*(r2-r1)/r12**3
dv3 = -G*m1*(r3-r1)/r13**3-G*m2*(r3-r2)/r23**3
return dr1 , dr2 , dr3 , dv1 , dv2 , dv3

n , dt = 800000 , 0.00001
r1,r2,r3=np.zeros((n,3)),np.zeros((n,3)),np.zeros((n,3))
v1,v2,v3=np.zeros((n,3)),np.zeros((n,3)),np.zeros((n,3))
# The initial conditions.
r1[0],r2[0],r3[0]=np.array([0,0,0]),np.array([1,0,0]),np.array([-1,0,0])
v1[0],v2[0],v3[0]=np.array([0,0,0]),np.array([1,9,-1]),np.array([0,-10,0])
# Solve using Euler's numerical method.
# Use other numerical methods to increase accuracy.
for i in range(n-1):
    dr1,dr2,dr3,dv1,dv2,dv3 = Planets(r1[i],r2[i],r3[i],v1[i],v2[i],v3[i])
    r1[i+1] = r1[i] + dr1 * dt
    r2[i+1] = r2[i] + dr2 * dt
    r3[i+1] = r3[i] + dr3 * dt
    v1[i+1] = v1[i] + dv1 * dt
    v2[i+1] = v2[i] + dv2 * dt
    v3[i+1] = v3[i] + dv3 * dt
plt.rcParams.update({"font.size": 14})
plt.xlim((-xmax, xmax))
plt.ylim((-xmax, xmax))
fig = plt.figure()
ax = plt.plot(r1[:, 0], r1[:, 2], "-", color="orange")
ax.scatter3D(r1[n-1, 0], r1[n-1, 1], r1[n-1, 2], "o", color="orange", s=200)
ax.plot(r2[:, 0], r2[:, 1], r2[:, 2], "---", color="red")
ax.scatter3D(r2[n-1, 0], r2[n-1, 1], r2[n-1, 2], "o", color="red", s=50)
ax.plot(r3[:, 0], r3[:, 1], r3[:, 2], "---", color="blue")
ax.scatter3D(r3[n-1, 0], r3[n-1, 1], r3[n-1, 2], "o", color="blue", s=50)
ax.set_xlabel("x")
ax.set_ylabel("y")
ax.set_zlabel("z")
ax.view_init(-120, 20)
plt.show()
```

### 练习

14.1 功率谱定义为 |fft(X)|^2，其中 X 是长度为 n 的向量。考虑由以下定义的二维离散映射

\(x_{n+1} = 1 + \beta x_n - \alpha y_n^2\)
\(y_{n+1} = x_n,\)

其中 \(\alpha\) 和 \(\beta\) 为常数。假设 \(\alpha = 1\)，绘制系统 (P14.1) 在 (i) \(\beta = 0.05\)（周期性）；(ii) \(\beta = 0.12\)（准周期性）和 (iii) \(\beta = 0.3\)（混沌）时的迭代图以及 log(power) 对频率的图。在此情况下，功率谱可指示系统是否表现出混沌行为。

14.2 将一维复 Ikeda 映射 (14.1) 转换为实二维映射，方法是写出 \(E_n = x_n + iy_n\)。你正在将 \(E_n\) 分解为其实部和虚部。使用 Python 制作 \((x_n, y_n)\) 相位肖像的动画，当参数 \(|A|^2\) 从 \(|A|^2 = 0\) 增加到 \(|A|^2 = 10\) 时。描述这与分叉图（图 14.2(b)）的关系。

14.3 隧道约瑟夫森结（参见方程 (14.3)）也显示出滞后现象，如图 14.5 所示，该图显示了电阻分流约瑟夫森结的典型电压-电流特性曲线 \(\kappa-\langle\eta\rangle\)，当平均电压 \(\langle\eta\rangle\) 增加和减少时。使用 Python 生成图 14.5。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_221_0.png)

图 14.5. 电阻分流约瑟夫森结的典型电压-电流特性曲线。存在顺时针滞后循环。注意平均电压 \(\langle \eta \rangle = \beta_J \langle \Omega \rangle\)。

14.4 考虑两个质量为 \(m_1, m_2\) 的重物体和一个质量为 \(m_3\) 的较轻第三物体的特殊情况，所有物体均限制在平面内运动。质量为 \(m_1\) 和 \(m_2\) 的物体通过引力相互作用并围绕彼此旋转，不受质量为 \(m_3\) 的物体的干扰，后者感受到较重物体的完整引力。用于建模该系统的常微分方程组如下：

```
\frac{d^2 \mathbf{r}_1}{dt^2} = \frac{-m_3^2}{(m_1 + m_2)^2} \frac{\mathbf{r}_1}{|\mathbf{r}_1|^3},

\mathbf{r}_2 = -\frac{m_1}{m_2} \mathbf{r}_1,

\frac{d^2 \mathbf{r}_3}{dt^2} = -m_1 \frac{\mathbf{r}_{31}}{|\mathbf{r}_{31}|^3} - m_2 \frac{\mathbf{r}_{32}}{|\mathbf{r}_{32}|^3},

(P14.2)
```

其中 \(\mathbf{r}_{ij} = \mathbf{r}_i - \mathbf{r}_j\)，且 \(\frac{d\mathbf{r}_i}{dt} = \mathbf{v}_i\)。使用 Python 绘制三个物体的轨迹，已知 \(m_1 = 1, m_2 = 2, \mathbf{r}_1(0) = (1, 0), \mathbf{v}_1(0) = (0, 1), \mathbf{r}_3(0) = (1.5, 0), \mathbf{v}_3(0) = (0, 2.5)\) 且 \(t = 30\)。这可以模拟地球-月球-彗星系统。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

### 进一步阅读

- [1] Agrawal, G. (2020). 非线性光纤光学应用，第3版。Academic Press, Cambridge, MA.
- [2] Boyd, R.W. (2020). *非线性光学，第4版*。Academic Press, Cambridge, MA.
- [3] Charbit, M. (2017). *使用 Python 编程的数字信号处理 (DSP)*，Wiley, New York.
- [4] Cooley, J.W. 和 Tukey J.W. (1965). 复杂傅里叶级数的机器计算算法，*数学计算* **19**, 297–301.
- [5] Crotty, P., Schult, D. 和 Segall, K. (2010). 约瑟夫森结神经元模拟。*物理评论* **82**, 011914.
- [6] Mishra, A., Ghosh, S., Dana, S.K. 等 (2021). 约瑟夫森结中的神经元样尖峰和爆发：综述。*混沌：非线性科学的跨学科期刊* **31**, 052101.
- [7] Haslwanter, T. (2021). *使用 Python 进行信号分析实践：入门*，Springer, New York.
- [8] Kuzyk, M.G. (2017). *非线性光学：学生视角：附带 Python 问题和示例*。CreateSpace Independent Publishing Platform, Scotts Valley, CA.
- [9] Ikeda, K., Dido, H. 和 Akimoto, O. (1980). 光湍流：传输光的混沌行为。*物理评论快报* **45**(9), 709–712.
- [10] Josephson, B.D. (1962). 超导体隧道中的可能新效应。*物理快报* **1**(7), 251–253.
- [11] Lynch, S., Alharbey, R.A., Hassan, S.S. 和 Batari, H.A. (2015). 旋转波近似内外的延迟动力学双稳态。*非线性光学物理与材料期刊* **24**(3), 1550037.
- [12] Lynch, S., Borresen, J. 和 Latham, K. (2013). 约瑟夫森结二进制振荡器计算。*IEEE 国际超导电子学会议论文集，剑桥，马萨诸塞州*。DOI: 10.1109/ISEC.2013.6604275, 1–3.
- [13] Unpingco, J. (2014). *用于信号处理的 Python：包含 IPython Notebooks*。Springer, New York.
- [14] Valtonen, M., Anosova, J., Kholshenikov, K. 等 (2016). *从毕达哥拉斯到霍金的三体问题*。Springer, New York.
- [15] Wolf, E.L., Arnold, G.B., Gurvitch, M.A. 和 Zasadzinski, J.F. (2017). *约瑟夫森结：历史、器件与应用*。Jenny Stanford Publishing, Singapore.

## 统计学

统计学是数学的一个分支，涉及数值数据的收集、表格化和解释。例如，有专门的统计软件包可用，如 GraphPad Prism、Minitab、统计分析软件 (SAS)、社会科学统计软件包 (SPSS) 和 R。本章向读者展示如何使用 Python 解决各种统计问题，在数据科学和机器学习中也很有用。有关 Python 在统计学中应用的更详细信息，请参见 [3]、[7] 和 [15]。第一部分介绍简单线性回归，并展示 2000 年至 2020 年美国二氧化碳排放量与国内生产总值之间的线性关系。第二部分涉及随机过程和马尔可夫链，绘制有向图，并用图示说明收敛到稳态。第三部分讨论学生 t 检验，并将简单的双样本 t 检验应用于讲座中男女学生的身高。最后一部分介绍强大的蒙特卡洛模拟，并给出了在欧洲轮盘赌上赌博的简单示例，清楚地表明赌场和在线博彩公司从长远来看总是会赢，以及为什么我们都不应该赌博。

### 目标与宗旨：

- 展示如何使用 Python 解决统计学问题。

本章结束时，读者应能够

- 对数据集进行线性回归。
- 绘制马尔可夫链并绘制稳定性图。
- 使用 t 检验进行统计假设检验。
- 将蒙特卡洛模拟应用于广泛的应用。

### 15.1 线性回归

线性回归是统计学中最基本、最常用的工具，其中线性方程表示两个变量之间的关系。有两种基本


线性回归的类型，简单线性回归（SLR）和多元线性回归（MLR）。MLR 模型的形式为：

y = Xb + e，

其中

y = \begin{pmatrix} y_1 \\ y_2 \\ \vdots \\ y_n \end{pmatrix}, X = \begin{pmatrix} 1 & x_{11} & \dots & x_{1p} \\ 1 & x_{21} & \dots & x_{2p} \\ \vdots & \vdots & \ddots & \vdots \\ 1 & x_{n1} & \dots & x_{np} \end{pmatrix}, b = \begin{pmatrix} b_0 \\ b_1 \\ \vdots \\ b_n \end{pmatrix}, e = \begin{pmatrix} e_1 \\ e_2 \\ \vdots \\ e_n \end{pmatrix},

其中 y 是因变量，x 是自变量，b0 是截距，b 是斜率，e 是误差项。本节将讨论形式为以下的 SLR 模型：

y = f(x) = b0 + b1x, (15.1)

其中观测数据满足方程：

yi = b0 + b1xi + ei, (15.2)

图 15.1(a) 显示了一条典型的计算回归线、观测数据点（蓝色 +）、预测响应（黑色 +）和残差。基本思想是最小化残差平方和（SSR）：

SSR = \sum_{i=1}^n e_i^2 = \sum_{i=1}^n (y_i - f(x_i))^2 ,

这被称为普通最小二乘法（OLS）。决定系数，即 R² 值，是回归分析的拟合优度统计量。通常，R² 值越大表示拟合越好，但存在许多注意事项，例如参见 [6] 和 [12]。Python 中有两个出色的回归库，scikit-learn 广泛用于机器学习和数据科学：

https://scikit-learn.org/stable/,

它涵盖回归、分类、聚类、降维、模型选择和预处理等。如需更深入的分析，statsmodels 库是一个用于统计模型估计、执行统计检验、数据探索等的强大包：

https://www.statsmodels.org/stable/index.html.

示例 15.1.1。文件 CO2_GDP_USA_Data.csv 列出了美国 2000 年至 2020 年的数据，包括人均二氧化碳排放量，列标签为“co2 per capita (metric tons)”，以及人均国内生产总值，列标签为“gdp per

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_225_0.png)

capita (USD)。” 使用 Python 进行线性回归分析并绘制数据的最佳拟合线。打印 statsmodels 库中 OLS 回归的结果。

#### 解答。

Program_15a.py 使用 sklearn 和 statsmodels 库生成图 15.1(b) 和 15.2。结果与使用 Minitab、R 和 SPSS 等统计软件包生成的结果相同。

```
# Program_15a.py: Simple Linear Regression.
import matplotlib.pyplot as plt
import numpy as np
from sklearn import linear_model
from sklearn.metrics import mean_squared_error, r2_score
import pandas as pd
import statsmodels.api as sm
import seaborn as sns
sns.set()
data=pd.read_csv('CO2_GDP_USA_Data.csv')
data.head()
plt.rcParams["font.size"] = "20"
y = np.array(data['co2 per capita (metric tons)'])
x = np.array(data['gdp per capita (USD)']).reshape(-1, 1)
plt.scatter(x, y, marker = "+", color = "blue")
plt.ylabel("CO2 Emissions Per Capita (Tons)")
plt.xlabel("GDP Per Capita (USD)")
regr = linear_model.LinearRegression()
```

| 因变量 | y | | R-squared (未中心化) | 0.924 | | | |
|---|---|---|---|---|---|---|---|---|
| 模型 | OLS | | Adj. R-squared (未中心化) | 0.920 | | | |
| 方法 | 最小二乘法 | | F 统计量 | 243.7 | | | |
| 日期 | Sun, 17 Apr 2022 | | Prob (F-统计量) | 1.15e-12 | | | |
| 时间 | 08:05:32 | | 对数似然 | -6410.0 | | | |
| 观测数 | 21 | | AIC | 130.1 | | | |
| 残差自由度 | 20 | | BIC | 131.1 | | | |
| 模型自由度 | 1 | | | | | | |
| 协方差类型 | nonrobust | | | | | | |
| | 系数 | 标准误 | t | P>|t| | [0.025, 0.975] | | |
| x1 | 0.0004 | 2.25e-05 | 15.611 | 0.000 | 0.000 | 0.000 | | |
| Omnibus | 3.054 | | Durbin-Watson | 0.030 | | | |
| Prob(Omnibus) | 0.217 | | Jarque-Bera (JB) | 1.289 | | | |
| Skew | -0.113 | | Prob(JB) | 0.525 | | | |
| Kurtosis | 1.808 | | Cond. No. | 1.00 | | | |

警告：
[1] 标准误假设误差的协方差矩阵已正确指定。

Figure 15.2 OLS regression results from Program_15a.py. The details of the results can be investigated by reading the notes from the statsmodels URL.

```
reg.fit(x , y)
y_pred = reg.predict(x)
print("Gradient: \n", reg.coef_)
print("y-Intercept: \n", reg.intercept_)
print("MSE: %.2f"% mean_squared_error(y , y_pred))
print("R2 Score: %.2f"% r2_score(y , y_pred))
plt.plot(x , y_pred , color = "red")
plt.show()
sm.add_constant(x)
results = sm.OLS(y , x).fit()
print(results.summary())
```

#### 图 15.2 中使用的统计检验

- **Omnibus 检验：** 检测偏离特定原假设的广泛范围的任何情况。
- **Skew：** 概率分布中观察到的不对称程度。
- **Kurtosis：** 数据在频率分布的尾部或峰值处聚集的程度。
- **Durbin-Watson：** 残差中的自相关。
- **Jarque-Bera：** 拟合优度检验，用于检查数据的峰度和偏度是否接近正态分布。

### 15.2 马尔可夫链

马尔可夫链是一种随机过程，描述了一系列可能的事件，其中下一个事件的概率仅取决于当前事件，而不取决于它是如何到达那里的。未来和过去的事件是独立的，且仅取决于当前事件。马尔可夫链在数据科学中非常有用，并在搜索引擎网站排名、自然语言处理（NLP）算法、营销、金融股价波动、物理中的布朗运动、信息论和计算机性能评估等方面有广泛的应用，仅举几例。读者可参阅 [11]，其中涵盖随机稳定性，以及 [13] 以获取更多理论和应用。读者可能还对隐马尔可夫链模型 [5] 感兴趣，其中可以从一组观测事件中预测一系列未知（隐藏）事件。本节仅限于离散时间随机过程。马尔可夫链可以用有向图表示，如图 15.3 所示，相应的状态转移矩阵（设为 T）在此情况下列为方程 (15.3)。T 的第 ij 个元素表示链在状态 j 的条件概率，前提是它在前一个时间间隔处于状态 i。一般来说，离散时间马尔可夫链是一系列随机变量 X1, X2 ..., Xn，给出转移概率：

```
P (Xn+1 = x | X1 = x1, X2 = x2, ..., Xn = xn) = P (Xn+1 = x | Xn = xn) ,
```

其中条件概率定义明确，且 P (X1 = x1, ... Xn = xn) > 0。要描述马尔可夫链，需要初始状态分布和转移概率

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_227_0.png)

图 15.3 (a) 马尔可夫链有向图，其中圆圈表示锻炼事件，有向边表示概率转移。(b) 概率向量收敛到稳态向量；π = [0.17, 0.4, 0.3, 0.15]，五次迭代后，其中 pi 为概率。

表 15.1 最近 60 次锻炼会话的锻炼日志。

| 当前状态 | 骑行 | 健身 | 跑步 | 游泳 | 总计 |
|---|---|---|---|---|---|
| 骑行 | 2 | 4 | 1 | 3 | 10 |
| 健身 | 1 | 5 | 8 | 1 | 15 |
| 跑步 | 5 | 9 | 3 | 1 | 18 |
| 游泳 | 3 | 6 | 2 | 6 | 17 |
| 总计 | 11 | 24 | 14 | 11 | 60 |

是必需的。未来状态通过递归计算，并可用于计算稳态分布，因此

```
v_{i+1} = v_i \times T,
```

其中 $v_i$ 是第 $i$ 次迭代的概率向量，因此，给定初始概率分布（设为 $v_0$）：

```
v_1 = v_0 T, v_2 = v_1 T = (v_0 T) T = v_0 T^2, ..., v_n = v_0 T^n.
```

稳态分布（通常称为 $\pi$）定义为

```
\pi = \lim_{n \to \infty} v_0 T^n.
```

#### 定义 15.2.1。

如果转移矩阵 $T$ 的所有幂次仅包含正非零元素，则该马尔可夫链称为正则。所有正则马尔可夫链随时间收敛 [17]。

#### 示例 15.2.1。

某个人记录了他们的锻炼转换日志，包括骑行、去健身房、跑步和游泳。表 15.1 显示了最近 60 次锻炼的结果。绘制有向图以表示马尔可夫链，并写出转移矩阵。给定起始概率向量为 $v_0 = [0.25, 0.25, 0.25, 0.25]$，确定稳态，并绘制显示收敛到稳态的图。

#### 解答。

从表 15.1 中，转移概率易于计算并在表 15.2 中显示。相应的转移矩阵给出为方程 (15.3)。图 15.3(a) 显示了经常骑行、去健身房、跑步和游泳的个人锻炼模型的马尔可夫链图。Program\_15b.py 用于绘制图 15.3(b) 并列出概率向量 $v_0$ 到 $v_5$，此时系统已达到稳态。概率向量 $\pi$ 称为马尔可夫链的稳态向量，并指示随着时间变大处于各种状态的概率。



表 15.2 每组训练序列的转移概率。

| 组 | 骑行 | 健身 | 跑步 | 游泳 | 总计 |
|---|---|---|---|---|---|
| 骑行 | 1/10 | 1/10 | 1/10 | 1/10 | 1 |
| 健身 | 1/5 | 1/5 | 2/5 | 1/5 | 1 |
| 跑步 | 1/8 | 1/8 | 1/8 | 1/8 | 1 |
| 游泳 | 2/17 | 1/17 | 2/17 | 1/17 | 1 |

表 15.2 对应的转移矩阵如下：

T = \begin{pmatrix} 2/10 & 4/10 & 1/10 & 3/10 \\ 1/5 & 1/5 & 2/5 & 1/5 \\ 1/8 & 1/8 & 1/8 & 1/8 \\ 1/17 & 4/17 & 1/17 & 1/17 \end{pmatrix} . (15.3)

```python
# Program_15b.py: Markov Chain.
import numpy as np
import matplotlib.pyplot as plt
T = np.array([[2/10,4/10,1/10,3/10], \
    [1/5,5/15,8/15,1/15], \
    [5/18,9/18,3/18,1/18], \
    [3/17,6/17,2/17,6/17]])
n = 20
v=np.array([[0.25, 0.25, 0.25 , 0.25]])
print(v)
vHist = v
for x in range(n):
    v = np.dot(v , T).round(2)
    vHist = np.append(vHist , v , axis = 0)
    if np.array_equal(vHist[x] , vHist[x-1]):
        print("Steady state after " , x , "iterations.")
        break
plt(v)
plt.rcParams["font.size"] = "14"
plt.xlabel("Number of iterations")
plt.ylabel("Probabilities")
plt.plot(vHist)
#plt.rcParams["linecolor"]
plt.legend(["$p_1$","$p_2$","$p_3$","$p_4$"],loc="best")
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_230_0.png)

图 15.4. (a)–(d) 使用 Program_15c.py 生成的学生t分布曲线（橙色曲线）动画的静态帧。随着自由度（df）趋于无穷大，该曲线趋近于正态概率分布曲线（蓝色曲线）。

### 15.3 学生T检验

学生t检验（或t检验）是一种统计假设检验，在原假设下检验统计量服从称为学生t分布（或t分布）的分布。图 15.4 展示了t分布如何随着自由度趋于无穷大而逼近正态分布。Program_15c.py 生成一个动画，其中自由度最高可达25。用于绘制t分布和正态分布的scipy库Python命令（其中scipy.stats作为stats导入）分别为stats.t.pdf(x, df)和stats.norm.pdf(x)，其中x是实数，df是自由度。

```python
# Program_15c.py: Animation of a Student-T Curve.
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.animation as animation
import scipy.stats as stats
fig, ax = plt.subplots()
x = np.arange(-4 , 4 , 0.01)
y1 = stats.norm.pdf(x)
y2 = 0 * x
plt.plot(x , y1)
ax = plt.axis([-4 , 4 , 0 , 0.42])
Student_T, = plt.plot(x, y2) # Base line.
def animate(n):
    Student_T.set_data(x, stats.t.pdf(x, n))
    return Student_T,
# Create animation.
myAnimation = animation.FuncAnimation(fig, animate,\
    frames=np.arange(0, 25, 0.1), interval=1, blit=True, repeat=True)
plt.ylabel("Probability Densities")
plt.xlabel("Standard Deviations")
plt.rcParams["font.size"] = "20"
plt.show()
```

有三种t检验：单样本t检验、双样本t检验和配对t检验。本节将考虑一个双样本t检验的示例，其中因变量在每组中服从正态分布且方差齐性，或方差近似相等。如果这些条件不成立，则需要其他检验。有许多统计检验可用，参见[9]和[10]，每种列出一百种检验。

#### 定义 15.3.1. 两个总体均值的t检验，其中方差相等但未知，具有如下假设和检验统计量：

假设和备择假设：

- \( H_0: \mu_1 - \mu_2 = \mu_0, \quad H_1: \mu_1 - \mu_2 \neq \mu_0; \)
- \( H_0: \mu_1 - \mu_2 = \mu_0, \quad H_1: \mu_1 - \mu_2 > \mu_0. \)

检验统计量：

\( t = \frac{\overline{x_1} - \overline{x_2} - \mu_0}{s_p \sqrt{\frac{1}{n_1} + \frac{1}{n_2}}} \)

其中

\( s_p^2 = \frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}, \)

其中 \(\overline{x_1}, \overline{x_2}, s_1, s_2, n_1, n_2\) 分别是两组数据的观察均值、标准差和样本量，\(s_p\) 是合并标准差。

#### 示例 15.3.1. 一位讲师测量了班上女生和男生的身高（英寸），并得到以下列表：女生身高：[58.9, 65.2, 63.4,64.5, 61.7, 66.0, 62.9, 65.6, 61.9, 63.7, 68.1, 61.8, 63.4, 58.9, 58.4, 60.8, 70.1, 62.3, 61.7, 63.1, 62.3, 61.8, 66.3, 62.0, 65.3, 61.2, 67.0, 60.2, 63.9, 63.4, 63.7, 60.3, 63.4, 60.6, 67.4, 66.9, 60.9, 63.6, 59.6, 59.7, 65.0]，男生身高：[73.8, 68.8, 74.1, 71.7, 69.9, 67.3, 68.8, 68.3, 67.3, 68.8, 68.3, 67.0, 63.5, 71.2, 71.6, 64.8, 69.3, 69.2, 67.6, 72.4, 64.3, 61.5, 74.8, 67.8, 69.6, 60.7, 71.3, 70.4, 67.0, 71.5, 72.7, 69.1, 69.0, 71.6, 70.4]。绘制数据的箱线图、直方图和Q-Q图，并对数据进行t检验。你能得出什么结论？

解答。Program_15d.py 列出了用于绘制箱线图、直方图和Q-Q图的命令。结果显示两个样本均近似服从正态分布。结果显示于图 15.5。Levene检验用于检验方差齐性。Levene检验（程序中的stats.levene）给出的结果为：

```
LeveneResult(statistic=0.40649312655884273, pvalue=0.5257226981096292).
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_232_0.png)

图 15.5 (a) 数据的箱线图，注意男性数据中的两个离群点（圆圈）。(b) 数据的直方图。(c)和(d) 正态概率图（或Q-Q图），两个分布均近似正态。

检验的p值大于阈值0.05，我们接受原假设，即平均而言两组数据的方差几乎相同。

t检验用于检验两个均值之间的差异。在此情况下的原假设是：班上女生和男生身高相同。t检验（程序中的stats.ttest）给出的结果为：

```
Ttest_indResult(statistic=-8.63262625399211, pvalue=8.229888352642539e-13),
```

由于p值小于阈值0.05，我们拒绝男女身高无差异的原假设，并得出结论：平均而言，男生比女生高。

```python
# Program_15d.py: Male and Female Sample Heights.
import matplotlib.pyplot as plt
import pylab
import scipy.stats as stats
FD = [58.9, 65.2, 63.4 , 64.5, 61.7, 66.0, 62.9, 65.6, \
    61.9, 63.7, 68.1, 61.8, 63.4, 58.9, 58.4, 60.8, \
    70.1, 62.3, 61.7, 63.1, 62.3, 61.8, 66.3, \
    62.0, 65.3, 61.2, 67.0, 60.2, 63.9, 63.4, \
    63.7, 60.3, 63.4, 60.6, 67.4, 66.9, 60.9, 63.6, \
    59.6, 59.7, 65.0]
MD = [73.8, 68.8, 74.1, 71.7, 69.9, 67.3, 68.8, 68.3, \
    67.3, 68.8, 68.3, 67.0, 63.5, 71.2, 71.6, 64.8, \
    69.3, 69.2, 67.6, 72.4, 64.3, 61.5, 74.8, 67.8, \
    69.6, 60.7, 71.3, 70.4, 67.0, 71.5, 72.7, 69.1, \
    69.0, 71.6, 70.4]
data = [FD , MD]
fig , ax = plt.subplots()
ax.set_ylim([55, 80])
ax.boxplot(data)
plt.xticks([1, 2], ["Female", "Male"])
plt.ylabel("Heights (inches)")
plt.title("Box and Whisker Plots")
plt.show()
plt.figure()
plt.hist(MD, label="Male" , alpha=0.5)
plt.hist(FD, label="Female" , alpha=0.5)
plt.legend()
plt.title("Histograms")
plt.xlabel("Heights (inches)")
plt.ylabel("Frequency")
plt.figure()
stats.probplot(MD, dist="norm", plot=pylab)
pylab.title("Probability Plot for Male Data")
pylab.show()
plt.figure()
stats.probplot(FD, dist="norm", plot=pylab)
pylab.title("Probability Plot for Female Data")
pylab.show()
# Use Levene's test to test for equality of variances.
print(stats.levene(FD,MD,center= "mean"))
# Student t-test.
print(stats.ttest_ind(FD,MD))
```

### 15.4 蒙特卡洛模拟

蒙特卡洛模拟的正式基础由约翰·路易斯·冯·诺依曼和斯坦尼斯劳·乌拉姆在20世纪40年代奠定，他们利用随机实验求解确定性问题。概率密度函数、逆累积分布函数和随机数生成器的理论是使用数字计算机发展起来的。该名称源自摩纳哥的热门赌博目的地，在那里，轮盘赌、骰子、纸牌和老虎机等游戏产生随机结果，这些结果是模拟技术的核心。本节将展示一个轮盘赌的简单示例，并说明为什么庄家总是赢。蒙特卡洛模拟在科学及其他领域有广泛的应用，例如，可用于估计\(\pi\)、求解积分，以及解决金融、项目管理、制造、工程、保险、交通甚至核反应等方面的问题。有关理论和具体应用的更多信息，读者可参阅[1]、[2]和[14]，有关Python图书，参见[4]。

在欧洲轮盘赌中，轮盘由37个口袋组成，编号从0到36。数字0为绿色，其余36个数字为红色和黑色，其中18个为红色，18个为黑色。轮盘赌有多种赌博方式，有兴趣者我推荐[16]，但我强烈建议不要赌博，读者应意识到庄家最终总是会赢，正如我们在此所示。作为一个简单示例，一名赌徒将押注红色，轮盘赌荷官旋转轮盘，并向与轮盘旋转方向相反的方向抛出球。最终，球落入某个口袋。如果球落入红色口袋，则赌徒获胜并获得奖金；然而，如果球落入黑色或绿色口袋，则庄家获胜。简单统计显示，获胜机会为\(\frac{18}{37}\)，失败机会为\(\frac{19}{37}\)。蒙特卡洛模拟非常清楚地表明，最终庄家总是会赢。

#### 示例 15.4.1. 一名赌徒带着10,000欧元的资金进入赌场，每次都押注100欧元，赌球会落在红色上。如果赌徒在一次旋转中输了，则他们输掉赌注；如果赢了，则他们获得相当于赌注的利润。运行一个简单的蒙特卡洛轮盘赌，赌徒每次旋转都押注红色。你能得出什么结论？




解答。Program_15e.py 列出了蒙特卡洛模拟的 Python 代码。图 15.6(a) 显示了 3,700 次轮盘赌旋转的 100 次模拟结果，以及资金与轮盘赌旋转次数的关系。选择 3,700 这个数字，因为这是赌徒输光所有资金所需的平均旋转次数。图 15.6(b) 显示了轮盘赌旋转 1850 次的 1000 次模拟。平均资金达到 5000 欧元有明显的收敛。你能解释为什么吗？

```python
# Program_15e.py: Monte Carlo Simulation. European roulette.
# A gambler keeps betting on the ball landing on a red pocket.
import random
import matplotlib.pyplot as plt
def spin():
    pocket = random.randint(1,37)
    return pocket
def roulette(bankroll, wager, spins):
    Num_Spins = []
    balance = []
    # The first spin.
    num_spins = 1
    # Set maximum number of spins.
    while num_spins < spins:
    # Payout if ball lands on red.
    if (spin() % 2) == 0:
    # Add money to bankroll.
    bankroll = bankroll + wager
    # Increase number of spins.
    Num_Spins.append(num_spins)
    # Append the balance.
    balance.append(bankroll)
    # Gambler loses if ball lands in a black or green pocket.
    else:
    # Subtract the money from the bankroll.
    bankroll = bankroll - wager
    # Increase the number of spins.
    Num_Spins.append(num_spins)
    # Append the balance.
    balance.append(bankroll)
    num_spins = num_spins + 1
    plt.plot(Num_Spins , balance)
    final_balances.append(balance[-1])
    return(final_balances)
simulations = 1
#Create a list for calculating final funds.
final_balances = []
while simulations <= 100:
    end_balance = roulette(10000 , 100 , 3700)
    simulations = simulations + 1
plt.rcParams["font.size"] = "20"
plt.xlabel("Number of Spins of Roulette Wheel")
plt.ylabel("Bankroll (Euros)")
plt.show()
print("The player starts the game with 10,000 euros and ends with " \
+ str(sum(end_balance)/len(end_balance), "euros")
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_236_0.png)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_236_1.png)

图 15.6 蒙特卡洛模拟：(a) 100 名赌徒每人下注 3700 次的资金情况，每次旋转赌注为 100 欧元。在这种情况下，程序显示，平均而言，赌徒离开赌场时资金很少，甚至可能负债。每次运行模拟，你都会得到不同的答案。(b) 当轮盘赌旋转 1850 次的模拟次数足够多时，可以清楚地看到平均资金趋向于 5000 欧元。因此，平均而言，赌徒在 1850 次旋转后预计会损失一半的资金。

### 练习

- 15.1 在互联网上查找美国 1960 年至 2000 年的人均二氧化碳排放量和人均国内生产总值数据，并对该数据进行线性回归。你能得出什么结论？

- 15.2 在金融中，牛市是指股价上涨、经济生产强劲、通胀率低、就业率高的市场。相比之下，熊市是指股价下跌、经济放缓、通胀和失业率上升的市场。停滞市场是指市场既不增长也不萎缩的市场。牛熊停滞市场系统的一个简单转移矩阵如下：

  \( T = \begin{pmatrix} 0.9 & 0.075 & 0.025 \\ 0.15 & 0.8 & 0.05 \\ 0.25 & 0.25 & 0.5 \end{pmatrix} \)。

  为该系统绘制马尔可夫链有向图并确定稳态。使用初始状态向量 \( v_0 = [0.1, 0.1, 0.8] \)，并在图上绘制概率，直到系统收敛到稳态。

- 15.3 方差分析（ANOVA）推广了学生 t 检验，并提供了一种检验两个或多个总体均值是否相等的方法。与 t 检验一样，为了使检验结果可靠，必须满足某些条件。单因素方差分析有一个自变量。一个药理学研究实验室在给大鼠注射某种药物后监测大鼠血浆中一氧化氮（NO）的浓度，见表 15.3。在网上研究 ANOVA 或阅读 [8]，并使用 Python 对数据进行单因素方差分析检验。使用 scipy.stats.f_oneway 和 statsmodels 来确定大鼠血浆中 NO 浓度是否有显著变化。

- 15.4 对示例 15.4.1 中描述的情况运行蒙特卡洛模拟，以获得类似于图 15.6(b) 的图表。你能得出什么结论？

### 表 15.3 给药后大鼠血浆中一氧化氮的含量 \(\mu mol^{-1}\)

| 对照（安慰剂） | 药物 A | 药物 B | 药物 C | 药物 D |
|---|---|---|---|---|
| 83 | 21 | 52 | 49 | 13 |
| 90 | 63 | 26 | 66 | 69 |
| 50 | 66 | 77 | 80 | 22 |
| 75 | 50 | 56 | 14 | 38 |
| 112 | 54 | 44 | 102 | 55 |
| 49 | 89 | 89 | 41 | 42 |
| 139 | 66 | 104 | 83 | 84 |
| 60 | 89 | 41 | 89 | 44 |
| 101 | 85 | 89 | 71 | 43 |
| 81 | 40 | 41 | 89 | 31 |

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

### 延伸阅读

- [1] Barbu, A. (2020). *蒙特卡洛方法*. Springer, 纽约。
- [2] Benton, D.J. (2018). *蒙特卡洛模拟：随机过程表征的艺术*. 独立出版。
- [3] Bruce, P., Bruce, A. 和 Gedeck, P. (2020). *面向数据科学家的实用统计学：使用 R 和 Python 的 50 多个基本概念（第 2 版）*. O'Reilly Media, 塞巴斯托波尔，加利福尼亚州。
- [4] Ciaburro, G. (2020). *使用 Python 进行动手仿真建模：开发仿真模型以获得准确结果并增强决策过程*. Packt Publishing, 伯明翰。
- [5] Coelho, J.P., Pinho, T.M. 和 Boaventura-Cunha, J. (2021). *隐马尔可夫模型：使用 MATLAB 的理论与实现*. CRC Press, 博卡拉顿，佛罗里达州。
- [6] Frost, J. (2020). *回归分析：使用和解释线性模型的直观指南*. Statistics by Jim Publishing。
- [7] Haslwanter, T. (2018). *使用 Python 的统计学导论：生命科学中的应用*. Springer, 纽约。
- [8] Judd, C.M.、McClelland, G.H. 和 Ryan, C.S. (2017). *数据分析：回归、方差分析及更远的模型比较方法（第 3 版）*. Routledge, 牛津。
- [9] Kanji, G.K. (2006). *100 种统计检验（第 3 版）*. 独立出版。
- [10] Lewis, N.D. (2020). _R 中的 100 种统计检验_. SGE Publications Ltd, 千橡树，加利福尼亚州。
- [11] Meyn, S. 和 Tweedie, R.L. (2009). _马尔可夫链与随机稳定性（第 2 版）_. 剑桥大学出版社，剑桥。
- [12] Montgomery, D.C.、Peck, E.A. 和 Vining, G.G. (2012). _线性回归分析导论（第 5 版）_. Wiley, 纽约。
- [13] Privault, N. (2018). _理解马尔可夫链：示例与应用_. Springer, 纽约。
- [14] Ruminstein, R.Y. (2016). _仿真与蒙特卡洛方法（第 3 版）_. Wiley, 纽约。
- [15] Saha, A. (2015). _使用 Python 进行数学：利用编程探索代数、统计学、微积分及更多！_. No Starch Press, 旧金山，加利福尼亚州。
- [16] Sander, D. (2017). _如何玩轮盘赌：轮盘赌策略、规则和系统的终极指南，以赢得更多奖金_. CreateSpace 独立出版平台，斯科茨谷，加利福尼亚州。
- [17] Sekhon, R. 和 Bloom, R. (2020). _应用有限数学_. LibreTexts, 哥伦布，俄亥俄州。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_240_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# III

# 人工智能

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_242_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 脑灵感计算

脑灵感计算是作者及其同事 Jon Borresen 的一项发明。我们于 2010 年申请了第一项专利，该专利于 2012 年获批 [15]，第二项专利于 2015 年获批 [16]。这个想法很简单，自 2012 年以来，作者一直就此主题向当地 11–18 岁的学童发表鼓舞人心的演讲，作为学校联络、学校演讲者和扩大参与计划的一部分。本章主要关于耦合振荡器网络，如需更多一般信息，读者可参阅 Rico Berner 最近的著作 [1]。本章首先介绍了生物神经元复杂的 Hodgkin-Huxley 模型，并引入了一个被称为 Fitzhugh-Nagumo (FN) 模型的简化版本。在下一节中，使用 FN 模型，描述了二进制振荡器半加器。半加器是所有传统逻辑计算机的基本组件。接下来，描述了一个振荡器置位复位触发器，用于在计算机中存储内存，并有许多其他应用。本章最后介绍了该发明的潜在应用以及迄今构建商业设备的进展。

读者应注意，脑灵感计算——利用大脑动力学构建传统计算机，与人工智能（AI）——利用传统计算机模拟大脑动力学，正好相反，然而，理解生物神经元的工作原理在 AI 中至关重要。

### 目标与目的：

- 简要介绍神经元建模的历史。
- 回顾神经元的基本操作，包括兴奋和抑制。
- 介绍阈值振荡器逻辑和内存。

在本章结束时，读者应该能够

- 建模生物神经元；
- 使用阈值振荡器执行简单的二进制逻辑和内存操作；
- 绘制时间序列数据以说明功能；
- 欣赏该发明的潜在应用。





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_244_0.png)

图 16.1 霍奇金和赫胥黎神经元示意图。在下一章构建神经元和神经网络的数学模型时，此结构非常重要。

### 16.1 霍奇金-赫胥黎模型

1952年，霍奇金和赫胥黎[13]正在研究大乌贼轴突中的动作电位。图16.1展示了一个神经元的示意图，它由细胞体（或称胞体）组成，细胞体包含以染色体形式存在遗传物质的细胞核；树突，用于接收来自连接的突触前神经元的信号；被髓鞘包裹用于绝缘的轴突；最后是轴突末梢，用于向连接的突触后神经元传递信号。生物神经元是天然阈值振荡器，这意味着它们只有在达到某个阈值电压后才会开始振荡。霍奇金和赫胥黎使用简单的电路模拟了生物过程，并基于这些电路推导出了以下四个常微分方程（ODEs）组成的系统：

```
C \frac{dV}{dt} = I - g_{Na}m^3h(V - V_{Na}) - g_K n^4(V - V_K) - g_L(V - V_L), \\
\frac{dm}{dt} = \alpha_m(1-m) - \beta_m m \\
\frac{dh}{dt} = \alpha_h(1-h) - \beta_h h \\
\frac{dn}{dt} = \alpha_n(1-n) - \beta_n n, \\
(16.1)
```

其中V是膜电位，V_{Na}、V_K、V_L、C和g_L均为根据实验数据确定的常数，而g_{Na}和g_K都是时间和膜电位的函数。三个无量纲量m、h和n分别代表钠、钾和泄漏门控变量，而\alpha_i和\beta_i是第i个离子通道的转换速率常数。

#### 示例 16.1.1. 根据实验数据，选择了以下参数值：

```
\alpha_m = \frac{0.1(V+40)}{1-\exp(-0.1(V+40))}, \quad \beta_m = 4\exp(-0.0556(V+65)),
\alpha_h = 0.07\exp(-0.05(V+65)), \quad \beta_h = \frac{1}{1+\exp(-0.1(V+35))},
\alpha_n = \frac{0.01(V+55)}{1-\exp(-0.1(V+55))}, \quad \beta_n = 0.125\exp(-0.0125(V+65)), \quad (16.2)
```

此外，

```
C = 1 \mu F cm^{-2},
g_L = 0.3 mmho cm^{-2}, g_K = 36 mmho cm^{-2}, g_{Na} = 120 mmho cm^{-2},
V_L = -54.402 mV, V_K = -77 mV, V_{Na} = 50 mV. \quad (16.3)
```

使用Python绘制神经元动作电位。

解答。使用方程(16.2)和(16.3)求解常微分方程(16.1)的Python程序列为Program_16a.py。神经元动作电位的图显示在图16.2中。随着输入电流增加，振荡频率会增加到某个极限，此时神经元会再次停止振荡。鼓励读者运行该程序，使用不同的输入电流来观察其对模型的影响。对于此处选择的参数，阈值电流为IC = 6.23mA。

```
# Program_16a.py: The Hodgkin-Huxley Equations.
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint
C_m,g_Na,g_K,g_L,V_Na,V_K,V_L=1,120,36,0.3,50,-77,-54.402
def alpha_m(V): return 0.1*(V + 40.0) / (1.0-np.exp(-0.1*(V+40.0)))
def beta_m(V): return 4.0 * np.exp(-0.0556 * (V + 65.0))
def alpha_h(V): return 0.07 * np.exp(-0.05 * (V + 65.0))
def beta_h(V): return 1.0 / (1.0 + np.exp(-0.1 * (V + 35.0)))
def alpha_n(V): return 0.01*(V + 55.0) / (1.0-np.exp(-0.1*(V+55.0)))
def beta_n(V): return 0.125 * np.exp(-0.0125 * (V + 65.0))
def I_Na(V,m,h): return g_Na * m**3 * h * (V - V_Na)
def I_K(V, n): return g_K * n**4 * (V - V_K)
def I_L(V): return g_L * (V - V_L)
# Input current
thresh = 6.23 # Threshold current.
def Input_current(t): return thresh*(t>100)-thresh*(t>200)+25*(t>300)

t = np.arange(0.0, 400.0, 0.1)
# Set up the ODEs, see equations (21.3)
def hodgkin_huxley(X, t):
    V, m, h, n = X
    dVdt = (Input_current(t)-I_Na(V,m,h)-I_K(V,n)-I_L(V))/C_m
    dmdt = alpha_m(V) * (1.0 - m) - beta_m(V) * m
    dhdt = alpha_h(V) * (1.0 - h) - beta_h(V) * h
    dndt = alpha_n(V) * (1.0 - n) - beta_n(V) * n
    return (dVdt, dmdt, dhdt, dndt)

y0 = [-65, 0.05, 0.6, 0.32]
X = odeint(hodgkin_huxley, y0, t)
V , m , h , n = X[:,0] , X[:,1] , X[:,2] , X[:,3]
ina , ik , il = I_Na(V,m,h) , I_K(V,n) , I_L(V)
plt.subplots_adjust(hspace = 1)
plt.figure(1)
plt.subplot(5, 1, 1)
plt.title("Hodgkin-Huxley Neuron")
plt.plot(t, V, "b")
plt.ylabel("V (mV)")
plt.subplot(5, 1, 2)
plt.plot(t, m, "k")
plt.ylabel("m(V)")
plt.subplot(5, 1, 3)
plt.plot(t, h, "k")
plt.ylim(0, 1)
plt.ylabel("V")
plt.subplot(5, 1, 4)
plt.plot(t, n, "g")
plt.ylim(0, 1)
plt.ylabel("n(V)")
plt.subplot(5, 1, 5)
plt.plot(t, Input_current(t), "m")
plt.ylabel("IC (mA)")
plt.xlabel("Time (ms)")
plt.ylim(-1, 31)
plt.show()
```

1961年和1970年，菲茨休[10]和纳古莫[19]能够简化霍奇金-赫胥黎方程来模拟尖峰神经元的动作电位，用于模拟单个神经元的两个常微分方程写作：

\(\frac{du}{dt} = i + u(u - \theta)(1 - u) - v, \frac{dv}{dt} = \epsilon(u - \gamma v),\) (16.4)

其中\(u\)是快变量（生物学术语中——动作电位），\(v\)代表慢变量（生物学上——钠门控变量）。参数\(\theta\)、\(\gamma\)和\(\epsilon\)分别决定阈值、振荡频率以及\(u\)和\(v\)的临界点位置。当输入电流\(i\)高于某个临界阈值\(i_T\)时，神经元将开始振荡。方程(16.4)称为菲茨休-纳古莫（FN）方程，将在本章接下来的两个部分中用于模拟逻辑和存储器件。

### 16.2 二进制振荡器半加器

二进制振荡器半加器背后的基本思想非常简单，它涉及使用兴奋来开启阈值振荡器（神经元），并使用抑制来关闭振荡器。生物神经元中的化学兴奋和抑制由Destexhe等人[7]在1994年描述。图16.3展示了化学兴奋和抑制数学模型的结果。简单来说，兴奋神经元可以开启突触后神经元（只要达到阈值），而抑制神经元可以关闭突触后神经元。兴奋和抑制的工作方式将取决于所采用的技术。

关于物理计算基础的一般介绍，我推荐费曼的书[9]，关于数字设计和计算机架构的介绍，请参见[12]。Bucaro [4]提供了一个易于使用的免费开源逻辑门模拟器。The

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_248_0.png)

图 16.3 化学兴奋和抑制的数学建模。(a) 兴奋，上方的绿色尖峰来自突触前神经元，中间的品红色痕迹描绘了结合受体的比例，下方的蓝色尖峰显示了突触后神经元中的动作电位。(b) 抑制，上方的红色尖峰来自突触前神经元，中间的品红色痕迹描绘了结合受体的比例，下方的蓝色痕迹显示了突触后神经元中的动作电位，该电位被关闭。

二进制半加器如图16.4(a)所示，由一个需要五个晶体管的异或门和一个可以用两个晶体管构建的与门组成。这些逻辑门的神经网络将在下一章中讨论。二进制半加器的真值表如图16.4(b)所示，其中A和B是二进制输入，0和1，S是和，C是进位。二进制半加器用于在二进制中将两个位相加。因此，0 + 0 = 00，见第1列，和为零，进位为零。现在，0 + 1 = 01，见第2列，1 + 0 = 01，见第3列，最后，1 + 1 = 10，二进制中，如第4列所示。可以将S视为个位，C视为二进制中的十位。

图 16.4(c)展示了我们发明的示意图，它被称为二进制振荡器半加器。它由两个输入A和B组成，它们要么在振荡，要么不振荡。绿色箭头是指向标记为O1和O2的阈值振荡器的兴奋性突触连接。O1的阈值低于O2，或者突触权重可能不同，如示例16.2.1所示。红色箭头描绘了从O2到O1的抑制性突触连接，S是和，C是进位。我将现在解释该发明的工作原理。沿着图16.4(c)的列向下看。考虑第1列，如果A和B都不振荡，那么O1和O2没有输入，它们都保持关闭。接下来考虑第2列和第3列。如果A或B中有任一在振荡，则设备设置为足够电流进入O1，超过阈值，O1开始振荡，然而，到达O2的电流不足，未达到阈值，O2不振荡。最后，考虑第4列。如果A和B都在振荡，那么O1和O2的阈值都达到，它们都开始振荡，然而，O2立即抑制O1，并将其关闭。查看图16.4(b)和(d)，读者可以看到二进制振荡器半加器的行为在



![](img/ec6a40196ba6c0ab28d228afc7eab7d9_249_0.png)

| A | 0 | 0 | 1 | 1 |
|---|---|---|---|---|
| B | 0 | 1 | 0 | 1 |
| S | 0 | 1 | 1 | 0 |
| C | 0 | 0 | 0 | 1 |

图 16.4 二进制半加器。A 和 B 是输入，S 是和，C 是进位。(a) 由一个异或门和一个与门组成的二进制半加器。(b) 二进制半加器的真值表。(c) 二进制振荡器半加器。绿色箭头表示兴奋性连接，红色箭头表示抑制性连接。O1 和 O2 是阈值振荡器，其中 O1 和 O2 具有相同的阈值，但突触权重不同。(d) 二进制振荡器半加器的输出。振荡相当于二进制 1，无振荡为零。请与 (b) 中的真值表比较。

正确的方法。有关兴奋和抑制如何模拟的更多细节，以及二进制振荡器全加器（用于将三位相加）、七位加法器和 2 × 2 位乘法器的示例，请参阅我们的 PLoS ONE 论文 [2]。

#### 示例 16.2.1.
使用 FN 方程 (16.4)，模拟图 16.4(c) 中所示的二进制振荡器半加器，使用由 \(\sigma(x) = \frac{1}{1+\exp(m(c-x))}\) 给出的 Sigmoid 传递函数，其中 \(c\) 和 \(m\) 是常数。传递函数将在下一章中更详细地讨论。取突触权重，\(w_1 = 0.8\)，连接 A 和 B 到 O1；\(w_2 = 0.45\)，连接 A 和 B 到 O2，以及 \(x_I = -1.5\)，表示从 O2 到 O1 的抑制连接。使用方程 (16.4)，取 \(\theta = \gamma = \epsilon = 0.1\)，以及 \(m = -100\)，和 \(c = 60\)。

#### 解答。
通过耦合四个形式为 (16.4) 的 FN 方程，分别表示输入 A、B 和输出 S、C，可以如 Program_16b.py 所示模拟二进制振荡器半加器。兴奋性和抑制性连接的权重在程序中给出，并在 PLoS ONE 论文中解释。输出如图 16.4(d) 所示。

```
# Program_16b.py: The Fitzhugh-Nagumo Half-Adder.
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint
# Input current
def input_1(t): return 1 * (t > 500) - 1 * (t > 1000) + 1 * (t > 1500)
def input_2(t): return 1 * (t > 1000)
# Constants
theta = gamma = epsilon = 0.1
tmax, m, c = 2000, -100, 60
t = np.arange(0.0, 2000.0, 0.1)
# Four coupled Fitzhugh-Nagumo equations.
def fn_odes(X, t):
    u1, v1, u2, v2, u3, v3, u4, v4 = X
    du1 = -u1 * (u1 - theta) * (u1 - 1) - v1 + input_1(t)
    dv1 = epsilon * (u1 - gamma * v1)
    du2 = -u2 * (u2 - theta) * (u2 - 1) - v2 + input_2(t)
    dv2 = epsilon * (u2 - gamma * v2)
    du3 = -u3 * ((u3 - theta) * (u3 - 1) - v3 +
        0.8 / (1 + np.exp(m*v1 + c)) # Excitation.
        + 0.8 / (1 + np.exp(m*v2 + c)) # Excitation.
        - 1.5 / (1 + np.exp(m*v4 + c))) # Inhibition
    dv3 = epsilon * (u3 - gamma*v3)
    du4 = (-u4 * (u4 - theta) * (u4 - 1) - v4
        + 0.45 / (1 + np.exp(m*v1 + c)) # Excitation.
        + 0.45 / (1 + np.exp(m*v2 + c))) # Excitation.
    dv4 = epsilon * (u4 - gamma * v4)
    return (du1, dv1, du2, dv2, du3, dv3, du4, dv4)
y0 = [0.01, 0.01, 0.01, 0.01, 0, 0, 0, 0]
X = odeint(fn_odes, y0, t, rtol=1e-6)
u1, v1, u2, v2, u3, v3, u4, v4 = X.T # Unpack columns
plt.subplots_adjust(hspace=1)
plt.figure(1)
plt.subplot(4, 1, 1)
plt.title("Fitzhugh-Nagumo Half-Adder")
plt.plot(t, u1, "b*")
plt.ylim(-1, 1.5)
plt.ylabel("$u_1$")
plt.subplot(4, 1, 2)
plt.plot(t, u2, "b*")
plt.ylim(-1, 1.5)
plt.ylabel("$u_2$")
plt.subplot(4, 1, 3)
plt.plot(t, u3, "g*")
plt.ylim(0, 1)
plt.ylabel("$u_3$")
plt.subplot(4, 1, 4)
plt.plot(t, u4, "g*")
plt.ylim(-1, 1.5)
plt.ylabel("$u_4$")
plt.xlabel("Time")
plt.show()
```

### 16.3 二进制振荡器置位复位触发器

作为模拟和数字电路实践电子学的入门，读者可参考 Kaplan 和 White 的优秀书籍 [14]，其中基于晶体管的逻辑和置位复位（SR）触发器器件可以在面包板上制作。在电子学中，SR 触发器（或锁存器）是一种具有两个稳态的双稳态器件，可用于存储内存。有多种不同类型的触发器，它们具有广泛的应用，例如消除抖动开关、计数器、数据存储、数据传输、频率分频、随机存取存储器（RAM）以及移位和存储寄存器。

简单的 SR 触发器可以使用两个 NOR 门或两个 NAND 门构建。图 16.5(a) 显示了由一对 NOR 逻辑门组成的 SR 触发器的配置。要引起切换，整条线路必须充电，这会消耗功率。或者，可以使用阈值振荡器构建 SR 触发器，如图 16.5(b) 所示。与基于晶体管的器件相比，使用阈值振荡器器件有许多优势，将在下文重点介绍。

#### 示例 16.3.1.
使用 FN 方程 (16.4)，模拟图 16.5(b) 中显示的 SR 触发器。

#### 解答。
通过耦合四个形式为 (16.4) 的 FN 方程并使用 Program_16c.py，二进制振荡器 SR 触发器被证明能够正确工作，见图 16.6。在图 16.6(a) 中，输入 I1 和 I2 来自阈值振荡器，并且该器件被证明能够正常工作。在 [2] 中，作者表明该器件在弹道传播下也能工作，其中来自阈值振荡器的单个脉冲足以引起切换。这样一来，节省了功率，与基于晶体管的 SR 触发器相比，运行这些器件所需的功率更少。在图 16.6(b) 中，输入 I1 和 I2 是单个电脉冲，表明这些器件可以连接到 CMOS 电路。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_252_0.png)

图 16.5 双稳态置位复位触发器。(a) 由一对交叉耦合的 NOR 门组成的 SR 触发器。符号 R、S、Q、Q̄ 分别代表复位、置位、当前输出 Q 和非 Q。如果 Q 导通，则 Q̄ 断开，反之亦然。(b) 由两个阈值振荡器 O1 和 O2 构成的 SR 触发器。电流 Ic 使振荡器保持接近阈值。

```
# Program_16c.py: Fitzhugh-Nagumo Set Reset Flip-Flop.
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import odeint
# Input currents.
Ic = 1
def Input_1(t):
    return 1*(t>1000)-1*(t>1500)
def Input_2(t):
    return 1*(t>2000)-1*(t>2500)
def Ic1(t):
    return Ic*(t>10)
def Ic2(t):
    return Ic*(t>0)
# Constants
theta,gamma,epsilon,m,c,Tmax = 0.1,0.1,0.1,0.1,-100,60,2000
w1 , x1 = 0.5 , -1
t=np.arange(0.0, 3000.0, 0.1)
# Inputs from neurons and outputs for 01 and 02.
def FN_ODEs(X,t):
    u1,v1,u2,v2,u3,v3,u4,v4=X
    du1 = -u1*(u1-theta)*(u1-1)-v1+Input_1(t)
    dv1 = epsilon*(u1-gamma*v1)
    du2 = -u2*(u2-theta)*(u2-1)-v2+Input_2(t)
    dv2 = epsilon*(u2-gamma*v2)
    du3 = -u3*(u3-theta)*(u3-1)-v3+w1/(1+np.exp(m*v1+c)) \
    +x1/(1+np.exp(m*v4+c)) + Ic1(t)
    dv3 = epsilon*(u3-gamma*v3)
    du4 = -u4*(u4-theta)*(u4-1)-v4+0.45/(1+np.exp(m*v2+c)) \
    +x1/(1+np.exp(m*v3+c)) + Ic2(t)
    dv4 = epsilon*(u4-gamma*v4)
    return du1,dv1,du2,dv2,du3,dv3,du4,dv4

X = odeint(FN_ODEs,[0.01,0.01,0.01,0.01,0.01,0.0,0.0,0],t,rtol=1e-6)
u1,v1,u2,v2 = X[:,0], X[:,1], X[:,2], X[:,3]
u3,v3,u4,v4 = X[:,4], X[:,5], X[:,6], X[:,7]
plt.rcParams['font.size'] = "20"
plt.subplots_adjust(hspace=1)
plt.figure(1)
plt.subplot(4,1,1)
plt.title("Fitzhugh-Nagumo SR Flip-Flop")
plt.plot(t, u1, "b")
plt.ylim(-1, 1.5)
plt.ylabel("U1")
plt.subplot(4,1,2)
plt.plot(t, u2, "b")
plt.ylim(-1, 1.5)
plt.ylabel("U2")
plt.subplot(4,1,3)
plt.plot(t, u3, "g")
plt.ylim(0, 1)
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_252_1.png)

图 16.6 二进制振荡器 SR 触发器的输出。在两种情况下，Ic = 1，且器件均能正常工作。(a) 四个耦合 FN 振荡器的输出。(b) 两个耦合 FN 振荡器 O1 和 O2 的输出，其中 I1 和 I2 是简单的电流脉冲。





```
plt.ylim(-1, 1.5)
plt.ylabel("$u_1$")
plt.subplot(4, 1, 4)
plt.plot(t, u4, "g")
plt.ylim(-1, 1.5)
plt.ylabel("$u_2$")
plt.xlabel("Time")
plt.show()
```

### 16.4 现实世界应用与未来工作

典型的人类大脑由约 10$^{11}$ 个神经元组成，通过约 10$^{15}$ 个突触相连。据估计，平均大脑仅消耗 25 瓦特的功率，且极其节能。IBM 估计，如果能构建一台基于晶体管的计算机来模拟一个人类大脑，则需要数百兆瓦特的功率，从而展示了 CMOS 技术的低效性。使用振荡器进行计算并非新想法，事实上，1948 年，世界上第一台可编程计算机“Baby”在英国曼彻斯特制造，其构造中使用的主要元件之一是真空管振荡器。位于曼彻斯特的科学与工业博物馆（MOSI）目前收藏了一台 Baby 计算机的完整工作复制品——我推荐参观。随着 20 世纪 50 年代晶体管的出现，耗电效率低的真空管在计算领域迅速淘汰，现代计算机基于使用互补金属氧化物半导体（CMOS）技术的开关技术。CMOS 在过去几十年中为世界良好服务，然而，将体积 CMOS 缩小到 100 纳米以下正在引起制造问题，正在寻求新技术用于下一代计算机 [3]。在计算中使用阈值振荡器设备将是一种范式转变，作者及其合作者正朝着这个目标努力。

使用阈值振荡器，处理能力可以随着元件的线性增加而翻倍，参见 [2] 和本章末尾的练习。与 CMOS 相比，这是一个巨大的优势，在 CMOS 中，处理能力翻倍需要所需晶体管数量呈指数增加。这就是为什么当前的超级计算机由数千万亿个晶体管组成，消耗大量能源。就内存而言，处理器和内存之间基于低功率弹道传播的数据互连是可行的，这同样大幅节省了功耗。

二进制振荡器计算潜在的五条研究途径包括：

- 约瑟夫森结（JJ）振荡器。JJ 是超导自然阈值振荡器，其循环速度比生物神经元快一亿倍，且可制造得比生物神经元小一千倍。
- 生物神经元振荡器。提案不是使用这些设备构建新型计算机，然而，简单的逻辑和存储电路可用于模拟神经元退化。
- CMOS 振荡器。2017 年，Sourikopoulos 等人 [22] 在标准 65 纳米 CMOS 技术中设计了一种人工神经元，他们强调超低能耗，并讨论了在构建人工神经网络中的应用。迄今为止，使用 CMOS 进行二进制振荡器计算的研究很少，作者正在为此工作寻找合作者。
- 忆阻器。神经阻器像神经元一样工作，并使用忆阻器 [20] 制造，最近，具有结构可塑性的忆阻器突触和神经元已被研究 [23]。在最近的一篇论文中，Fang 等人 [8] 展示了如何使用忆阻器执行二进制阈值振荡器逻辑。他们使用忆阻器而非非线性电阻模拟 Fitzhugh-Nagumo 模型，突触连接器是忆阻器。
- 光学振荡器。光子突触用于类脑计算 [11]。

作者及其合作者在 JJ 和生物神经元方面取得了进展，新的研究论文将在未来几年发表。

#### 使用 JJ 的二进制振荡器计算

2010 年，肯·塞加尔及其合作者发表了一篇标题为“JJ 神经元模拟”的引人入胜的论文 [6]，2017 年，他的小组构建了物理设备，展示了耦合 JJ 神经元在皮秒时间尺度上的同步动力学 [21]。我们与肯合作多年，最近在 JJ 置位-复位触发器方面取得了一些令人兴奋的结果。JJ SR 触发器的电路如图 16.7 所示。我们已证明这些设备运行速度极快，且振荡存储器比其配对的静态存储器更稳定。关于 JJ 神经元的稳定性分析，读者请参阅 [5]。

#### 构建神经元退化检测方法

已知有超过五百种影响人体的神经系统疾病，例如头痛、癫痫和抽搐、中风、阿尔茨海默病和痴呆症以及帕金森病。作者及其在拉夫堡大学、阿斯顿大学和剑桥大学的合作者正在提议构建神经元退化检测方法，其中简单的神经架构被训练充当半加器、全加器和 SR 触发器存储电路。然后可以使用干细胞培养兴奋性和抑制性神经元，并可使用化学技术将它们连接在一起。可以使用患病神经元，并在受到某些药物作用时测量简单电路的功能。这项研究仍处于非常早期的阶段。图 16.8(a) 和 (b) 分别展示了 MEA-Lite 装置和放置在多电极阵列（MEA）上的单个神经元——通过轴突连接。这些及其他设备的数学模型在 [17] 中有所介绍，并在那里提供了更多细节。我们正在朝着在不久的将来制造可用于医疗应用的可行设备努力。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_256_0.png)

图 16.7 (a) SR 触发器示意图。(b) SR 触发器的 JJ 电路。X 符号代表 JJ。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_256_1.png)

图 16.8 (a) MEA-Lite 设备。计算机屏幕显示一些神经元正在放电。(b) 放置在 MEA 上的单个神经元的放大图。经 C. Wyart 许可使用。

### 练习

16.1 考虑由方程 (16.4) 给出的神经元 Fitzhugh-Nagumo 模型。取 \(\theta = 0.14\)、\(\epsilon = 0.01\) 和 \(\gamma = 2.54\)。随着输入电流 \(i\) 从 \(i = 0\) 增加到 \(i = 0.2\)，在 \((u, v)\) 平面上生成相位肖像的动画。选择 \(u_0 = 0\) 和 \(v_0 = 0.1\)。你应该会看到从一个临界点开始的极限分叉，它先增大然后再收缩回到一个临界点。

16.2 考虑由常微分方程给出的无量纲 Morris-Lecar 神经元模型 [18]：

```
C \frac{dV}{dt} = i - g_{fast} M_{SS}(V) (V - E_{Na}) - g_{slow} N (V - E_K) - g_{leak} (V - E_{leak})
\frac{dN}{dt} = \phi \frac{N_{SS}(V) - N}{\tau_N(V)},
```

其中

```
M_{SS}(V) = 0.5 \left( 1 + \tanh \left( \frac{V - V_1}{V_2} \right) \right),
N_{SS}(V) = 0.5 \left( 1 + \tanh \left( \frac{V - V_3}{V_4} \right) \right),
\frac{1}{\tau_N(V)} = \cosh \left( \frac{V - V_3}{2V_4} \right),
```

其中 \(V\) 是膜电位，\(N\) 是恢复变量，\(i\) 是施加电流，\(C\) 是膜电容，\(g_{fast}\)、\(g_{slow}\)、\(g_{leak}\) 表示膜通道的电导，\(E_K\)、\(E_{Na}\)、\(E_{leak}\) 是相关通道的平衡电位，\(\phi\)、\(V_1\)、\(V_2\)、\(V_3\)、\(V_4\) 是常数。使用 `odeint` 证明当 \(i = 82\)、\(g_{fast} = 20\)、\(V_1 = -1.2\)、\(V_2 = 18\)、\(V_3 = -20.5\)、\(V_4 = 10\)、\(E_{Na} = 50\)、\(E_K = -100\)、\(g_{slow} = 20\)、\(g_{leak} = 2\)、\(E_{leak} = -70\)、\(\phi = 0.15\) 和 \(C = 2\) 时，在 \((V, N)\) 平面上存在三个极限环。

16.3 复制图 16.9(b) 中所示的二进制振荡器全加器的结果，参见图 16.9(a)，该全加器用于将三个位相加。

16.4 证明图 16.5(b) 所示的 SR 触发器在弹道传播下工作，其中来自神经元的单个脉冲足以引起切换。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_3.html.





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_258_0.png)

图 16.9. (a) 二进制振荡器全加器示意图。(b) 全加器的正确时间序列。在最后一列中，1 + 1 + 1 = 11，为二进制。

### 进一步阅读

- [1] Berner, R. (2021). *自适应耦合振荡器复杂网络中的同步模式（Springer 论文集）*. Springer, New York.
- [2] Borresen, J. and Lynch, S. (2012). 振荡阈值逻辑. *PLoS ONE*. **7**(11): e48498.
- [3] Borresen, J. and Lynch, S. (2009). 神经元计算机. *Nonlinear Anal. Theory, Meth. and Appl.* **71**, 2372–2376.
- [4] Bucaro, S. (2019). *基础数字逻辑设计：使用布尔代数、卡诺映射或易用免费开源逻辑门模拟器*. bucarotechelp.com.
- [5] Chalkiadakis, D. and Hizanidis, J. (2022) 神经形态约瑟夫森结的动力学特性. *Phys. Rev. E* **106**, 044206.
- [6] Crotty, P., Schult, D. and Segall, K. (2010). 约瑟夫森结神经元模拟. *Phys. Rev. E* **82** 011914.
- [7] Destexhe, A., Mainen, Z.F. and Sejnowski, T.J. (1994). 基于受体结合动力学模型计算突触电导的高效方法. *Neural Computation*. **6**, 14–18.
- [8] Fang, X., Duan, S. and Wang, L. (2022). 受阻 FHN 尖峰神经元模型与脑启发阈值逻辑计算. *Neurocomputing*. **517**, 93–105.
- [9] Feynman, R.P. (2000). *费曼计算讲义*. CRC Press, Boca Raton, FL.
- [10] Fitzhugh, R. (1961). 神经膜理论模型中的冲动与生理状态. *Biophys*. **1182**, 445–466.
- [11] Gholipour, B., Bastock, P., Craig, C. et al. (2015). 非晶态金属硫化物微纤维使脑类似计算的光子突触成为可能. *Advanced Optical Materials*. **3** 635–641.
- [12] Harris, S.L. and Harris, D. (2021). 数字设计与计算机体系结构，RISC-V 版. Morgan Kaufmann, San Francisco, CA.
- [13] Hodgkin, A.L. and Huxley, A.F. (1952). 膜电流的定性描述及其在神经传导和兴奋中的应用. J. Physiol. 117, 500-544. 转载于 Bull. Math. Biol. 52, (1990), 25-71.
- [14] Kaplan, D.M. and White, C.G. (2003). 电子学实践：模拟与数字电路实用介绍. Cambridge University Press, Cambridge, UK.
- [15] Lynch, S. and Borresen, J. (2012). 基于振荡器的二进制半加器. 国际公布号. 号, WO 2012/001372 A1. 1-57.
- [16] Lynch, S., Borresen, J. and Slevin, M.A. (2015). 国际专利：细胞检测，二进制半加器的开发. 公布号 US 2015/0276707 A1.
- [17] Lynch, S., Borresen, J., Roach, P. et al. (2020). 神经元逻辑、存储器和时钟电路的数学建模. Int. J. of Bifurcation and Chaos. 30 2050003, 1-16.
- [18] Morris, C. and Lecar, H. (1981). 藤壶巨肌纤维中的电压振荡. Biophys. J. 35(1) 193-213.
- [19] Nagumo, J., Arimoto, S. and Yoshizawa, S. (1970). 模拟 1214 条神经轴突的有源脉冲传输线. Proc. IRL. 50, 2061-2070.
- [20] Pickett, M.D., Medeiros-Ribeiro, G. and Williams, R.S. (2013). 基于莫特忆阻器构建的可扩展神经忆阻器. Nature Materials. 12 114.
- [21] Segall, K., LeGro, M., Kaplan, S. et al. (2017) 耦合约瑟夫森结神经元中皮秒时间尺度上的同步动力学. Phys. Rev. E 95 032220.
- [22] Sourrikopoulos, I., Hedayat, S., Loyez, C. et al. (2017). 65 nm CMOS 技术中的 4-fJ/峰值人工神经元. Front. Neurosci. 11 123. doi:10.3389/fnins.2017.00123.
- [23] Su, B., Cai, J., Wang, Z. et al. (2022). 具有结构可塑性的 π 型忆阻器突触和神经元. Front. Phys. 10.3389/fphy.2021.798971.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_260_0.png)

## Taylor & Francis
Taylor & Francis 集团
http://taylorandfrancis.com

## 神经网络与神经动力学

神经网络，或人工神经网络（ANN），是机器学习、深度学习和人工智能的核心。它们受到人脑动力学的启发，如前一章所讨论，并模仿生物神经元相互通信的方式。第一部分介绍了 ANN 的简要历史，并将基本理论应用于简单的逻辑门。第二部分涵盖前向传播和反向传播，第三部分演示如何训练一个简单的神经网络来估算房价。最后一部分使用神经模块的简单离散模型介绍了神经动力学。绘制了一个稳定性图，显示系统处于稳态（周期一）、不稳定、双稳态和准周期（近周期）状态的参数区域。

如需更深入地了解神经网络，读者可参阅优秀教材 [1]、[7]、[10]，如需 Python 入门，请参见 [2] 和 [4]。

### 目标与目的：

- 提供简要的历史介绍。
- 研究简单的架构。
- 介绍神经动力学。

本章结束时，读者应能够

- 为逻辑门构建简单的神经网络；
- 使用前向传播和反向传播训练网络；
- 从双稳态、混沌、周期性和准周期性的角度研究神经模块的动力学。

### 17.1 神经网络的历史与理论

艾伦·图灵被广泛公认为理论计算机科学和人工智能之父。1937 年，他发表了一篇关于可计算数及其在判定问题中应用的著名论文 [11]。1950 年，他发表了关于计算机器与智能的开创性论文 [12]。McCulloch 和 Pitts 于 1943 年提出的全或无定律神经元模型是神经网络的开创性论文。他们从原则上表明，神经元可以计算任何算术或逻辑函数，直至今日，McCulloch-Pitts 神经元模型仍是最广泛使用的模型。1949 年，Hebb [3] 提出了神经网络的第一条学习定律，至今已有许多变体。1958 年，Rosenblatt [8] 首先介绍了感知机和感知机学习规则。1969 年，Minsky 和 Papert [6] 指出了某些问题，这些问题主要由 Rumelhart、Hinton 和 Williams [8] 在 1986 年通过引入所谓的数学反向传播算法来解决。自 1986 年以来，该领域取得了巨大进展，将在本书后续章节中更详细地介绍。图 17.1 显示了一个数学（人工）神经元的示意图。

图 17.1 所示神经元的数学模型由以下方程描述：

```
v = \sum_{i=1}^n x_i w_i + b, \quad y = \sigma(v), \quad (17.1)
```

其中，\(v\) 为激活电位，\(x_i\) 为输入，\(w_i\) 为权重，\(b\) 为偏置，\(\sigma\) 为传递函数，\(y\) 给出神经元的输出。

本章使用了 Sigmoid（逻辑）和 Tanh 传递函数。其他传递函数将在本书后面介绍。Sigmoid 传递函数定义为：

```
\sigma(v) = \frac{1}{1 + e^{-v}}, \quad (17.2)
```

其中，\(v\) 为激活电位。Sigmoid 函数是单极性的，因为它映射到区间 \((0, 1)\)。对于 Sigmoid 函数，不难证明，

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_262_0.png)

图 17.1 神经元数学模型示意图。请注意其与图 16.1 的相似性。输入 \(x_i\) 和偏置 \(b\) 通过突触权重 \(w_i\) 的树枝连接到细胞体，\(v\) 是神经元的激活电位，\(\sigma\) 是传递函数，\(y\) 是输出。

\(\frac{d\sigma(v)}{dv} = \sigma(v)(1-\sigma(v))\)，在编程反向传播时很有用，如读者在下一节中将看到。Tanh 传递函数定义为：

\(\phi(v) = \tanh(v) = \frac{e^v - e^{-v}}{e^v + e^{-v}}\) (17.3)

其中，\(v\) 为激活电位。Tanh 函数是双极性的，因为它映射到区间 \((-1, 1)\)。对于 Tanh 函数，不难证明，\(\frac{d\phi(v)}{dv} = 1 - (\phi(v))^2\)。

现在将研究 AND、OR 和 XOR 逻辑门的简单神经网络。

#### 示例 17.1.1.

图 17.2(a) 显示了逻辑 AND 门的一个简单 ANN，图 17.2(b) 列出了相应的真值表。编写一个 Python 程序，说明该 ANN 确实使用 Sigmoid 传递函数充当 AND 门的良好近似。

#### 解答。

使用方程 (17.1) 和 (17.2)，Program_17a.py 表明图 17.2(a) 中的 ANN 对 AND 门给出了非常好的近似。输出为 AND(0,0)=9.357622968839299e-14，AND(1,0)=4.5397868702434395e-05，AND(0,1)=4.5397868702434395e-05，AND(1,1)=0.9999546021312976。

```
# Program_17a.py: ANN for an AND Gate.
import numpy as np
w1 , w2 , b = 20 , 20 , -30
def sigmoid(v):
    return 1 / (1 + np.exp(-v))
def AND(x1, x2):
    return sigmoid(x1 * w1 + x2 * w2 + b)
print("AND(0,0)=", AND(0,0))
print("AND(1,0)=", AND(1,0))
print("AND(0,1)=", AND(0,1))
print("AND(1,1)=", AND(1,1))
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_263_0.png)

| x1 | x2 | y |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 1 | 1 |

图 17.2 (a) AND 门的 ANN。(b) AND 门的真值表。





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_264_0.png)

| x1 | x2 | y |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |
| 0 | 1 | 1 |
| 1 | 1 | 1 |

图 17.3 (a) 或门的人工神经网络。(b) 或门的真值表。

#### 示例 17.1.2.
图 17.3(a) 展示了一个用于逻辑或门的简单人工神经网络，图 17.3(b) 列出了相应的真值表。编写一个 Python 程序，说明该人工神经网络确实可以用 sigmoid 转移函数很好地近似或门。

**解答。** 程序 17.7b.py 表明图 17.3(a) 中的人工神经网络对或门给出了非常好的近似。输出为 OR(0,0)=4.5397868702434395e-05, OR(1,0)=0.9999546021312976, OR(0,1)=0.9999546021312976, OR(1,1)=0.9999999999999065。

```
# Program_17b.py: ANN for an OR Gate.
import numpy as np
w1 , w2 , b = 20 , 20 , -10
def sigmoid(v):
    return 1 / (1 + np.exp(-v))
def OR(x1, x2):
    return sigmoid(x1 * w1 + x2 * w2 + b)
print("OR(0,0)=", OR(0,0))
print("OR(1,0)=", OR(1,0))
print("OR(0,1)=", OR(0,1))
print("OR(1,1)=", OR(1,1))
```

与问题和或门的解一样，与问题的解是线性可分的，只需要一个神经元即可解决这些问题；然而，异或（XOR）门的解不是线性可分的，必须引入隐藏层。图 17.4(a) 展示了人工神经网络，图 17.4(b) 显示了异或逻辑门的真值表。已知 w11 = 60, w12 = 80, w21 = 60, w22 = 80, w13 = -60, w23 = 60, b1 = -90, b2 = -40 和 b3 = -30，并使用 sigmoid 转移函数，该人工神经网络充当异或逻辑门。读者被要求在章末练习中验证这一点。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_265_0.png)

图 17.4 (a) 异或门的人工神经网络，突触权重在文中给出。有一个由两个神经元组成的隐藏层，标记为 \(h_1\) 和 \(h_2\)，还有一个输出神经元 \(o_1\)。这里，\(h_1, h_2, o_1\) 是激活电位。(b) 异或门的真值表。当只使用一个神经元时，该问题不是线性可分的。

### 17.2 反向传播算法

在迄今考虑的示例中，人工神经网络的权重已给出，但如果没有给出这些权重怎么办？误差反向传播算法用于确定这些权重。为了说明该方法，请考虑图 17.5 并使用转移函数 \(\sigma(t)\)，此外假设偏置 \(b_1\) 和 \(b_2\) 为常数。假设我们希望更新权重 \(w_2\) 和 \(w_1\)。

最初，随机选择权重，数据通过网络前向传播，必然会产生误差。在本示例中，我们使用均方误差。接下来，使用反向传播算法更新权重以最小化误差。因此，使用链式法则，

\(\frac{\partial Err}{\partial w_2} = \frac{\partial Err}{\partial y} \frac{\partial y}{\partial w_2} = \frac{\partial Err}{\partial y} \frac{\partial y}{\partial o_1} \frac{\partial o_1}{\partial w_2}.\)

and

\(\frac{\partial Err}{\partial w_2} = (y_t - y) \times \frac{\partial \sigma}{\partial o_1} \times \sigma(h_1),\)

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_265_1.png)

图 17.5 用于说明反向传播算法的简单人工神经网络，其中 Err 表示误差，\(y_t\) 是目标输出。

and

$$\frac{\partial Err}{\partial w_2} = (y_t - y) \times \sigma(o_1)(1 - \sigma(o_1)) \times \sigma(h_1).$$

然后使用公式更新权重 $w_2$：

$$w_2 = w_2 - \eta \times \frac{\partial Err}{\partial w_2},$$

其中 $\eta$ 称为学习率。

使用类似的论证来更新 $w_1$，因此：

$$\frac{\partial Err}{\partial w_1} = \frac{\partial Err}{\partial y} \frac{\partial y}{\partial w_1} = \frac{\partial Err}{\partial y} \times \frac{\partial y}{\partial o_1} \times \frac{\partial o_1}{\partial h_1} \times \frac{\partial h_1}{\partial w_1},$$

and

$$\frac{\partial Err}{\partial w_1} = (y_t - y) \times \sigma(o_1)(1 - \sigma(o_1)) \times w_2 \times \sigma(h_1)(1 - \sigma(h_1)) \times x_1.$$

然后使用公式更新权重 $w_1$：

$$w_1 = w_1 - \eta \times \frac{\partial Err}{\partial w_1}.$$

#### 示例 17.2.1.
考虑图 17.4(a) 所示的人工神经网络。已知 $w_{11} = 0.2, w_{12} = 0.15, w_{21} = 0.25, w_{22} = 0.3, w_{13} = 0.15, w_{23} = 0.1, b_1 = b_2 = b_3 = -1, x_1 = 1, x_2 = 1, y_t = 0$ 和 $\eta = 0.1$：

- (i) 确定在前向传递中人工神经网络的输出 $y$，已知转移函数为 $\sigma(x)$。
- (ii) 使用反向传播算法更新权重 $w_{13}$ 和 $w_{23}$。

**解答。** 程序 Program_17c.py 给出 $y = 0.28729994077761756$，以及新权重 $w_{13} = 0.1521522763401024$ 和 $w_{23} = 0.10215420563664182$。读者将被要求在练习中更新其他权重。

```
# Program_17c.py: Simple Backpropagation.
import numpy as np
w11,w12,w21,w22,w13,w23 = 0.2,0.15,0.25,0.3,0.15,0.1
b1 , b2 , b3 = -1 , -1 , -1
yt , eta = 0 , 0.1
x1 , x2 = 1 , 1
def sigmoid(v):
    return 1 / (1 + np.exp(-v))
h1 = x1 * w11 + x2 * w21 + b1
h2 = x1 * w12 + x2 * w22 + b2
o1 = sigmoid(h1) * w13 + sigmoid(h2) * w23 + b3
y = sigmoid(o1)
print("y = ", y)
# Backpropagate.
dErrwd13 = -(yt-y)*sigmoid(o1)*(1-sigmoid(o1))*sigmoid(h1)
w13 = w13 - eta * dErrwd13
print("w13 = ", w13)
dErrwd23 = -(yt-y)*sigmoid(o1)*(1-sigmoid(o1))*sigmoid(h2)
w23 = w23 - eta * dErrwd23
print("w23 = ", w23)
```

### 17.3 波士顿房屋数据上的机器学习

机器学习（ML）是人工智能的一个子集，它使系统能够在无需人工干预的情况下从经验中学习和改进。举个简单的例子，考虑波士顿郊区房屋估价的著名问题。图 17.1 所示的感知机足以解决这个问题。该著名数据集收集于 1978 年，列出了波士顿地区各地点的 506 条记录（房屋），每条记录都有 14 个属性。这些属性包括通往放射状高速公路的便捷性、各城镇的人均犯罪率、一氧化氮浓度、各城镇的师生比、人口中低地位的比例以及到五个波士顿就业中心的加权距离等。此时，值得花几分钟思考一下在购买房屋时对你来说哪些属性很重要。不同的人对不同属性的优先级不同，但总体而言，如果提供足够的数据，房屋价值可以相当准确地预测。令人惊讶的是，准确估价住房所需的数据量并不大。数据可以从 UCI 机器学习库下载，也可以从本书的 GitHub 网站下载，其中文件名为 housing.txt。目标是尽量减少与人工神经网络中突触连接的权重相关的误差函数。在大多数情况下，使用均方误差，如公式 17.2.1 所示。这是一个无约束优化问题，通过改变权重 w_k 来最小化误差。使用最速下降法，并使用所谓的广义德尔塔规则更新权重。更新权重有两种方式：可以在每次迭代时即时更新（异步），也可以批量更新，即基于一个所谓的 epoch（时期）的平均值同时更新权重。一个 epoch 是完整数据集的一次完整遍历次数，因此，对于波士顿房屋数据集，一个 epoch 包含 506 次迭代。通过多次输入整个数据集，可以训练人工神经网络，权重应收敛到设定值。所需的 epoch 数量和学习率必须通过实验确定。一旦人工神经网络训练完成，就可以用它从数据集中给出房屋的准确价值，并可以通过添加更多数据集来改进和更新。为了帮助理解程序，可以将反向传播算法分解为五个步骤：

- 1. 将数据缩放为零均值、单位方差，并在输入上引入偏置。
- 2. 设置小的随机权重。





- 3. 设置 epoch 数量和学习率。

- 4. 计算输出 \( y_k \)、误差 \( t_k - y_k \)、梯度 \( g_k = \frac{\partial Err}{\partial w_k} \)，并执行梯度下降以评估每个权重，\( w_k(n+1) = w_k(n) - \eta g_k \)。

- 5. 绘制权重与迭代次数的关系图。

这是一个监督学习的示例，其中输入和目标输出值是已知的。大多数机器学习应用都使用监督学习。另一方面，当没有目标数据时，使用无监督学习。

#### 示例 17.3.1. 编写一个 Python 程序，为波士顿房屋数据创建一个人工神经网络（ANN），使用三个属性：第六列（平均房间数）、第九列（通往放射状高速公路的可达性指数）和第 13 列（人口较低地位的百分比），使用第 14 列（自有住房中位数价值，单位为千美元）中呈现的目标数据。使用激活函数 \( \phi(v) \)、异步更新，并展示随着迭代次数增加，权重是如何调整的。

解答。通过实验发现，在 100 个 epoch、50600 次迭代以及学习率 \( \eta = 0.0005 \) 后，权重收敛，这对该问题来说已足够。Program17d.py 给出了图 17.6，展示了权重如何收敛。

```
# Program_17d.py: Boston Housing Data.
import matplotlib.pyplot as plt
import numpy as np
data = np.loadtxt("housing.txt")
rows, columns = data.shape
columns = 4 # Using 4 columns from the dataset in this case.
X, t = data[:, [5, 8, 12]], data[:, 13]
ws1, ws2, ws3, ws4 = [], [], [], []
# Normalize the data.
xmean, xstd = X.mean(axis=0), X.std(axis=0)
ones = np.array(np.ones(rows))
X = (X - xmean * ones.T) / (xstd * ones.T)
X = np.c_[np.ones(rows), X]
tmean, tstd = (max(t) + min(t)) / 2, (max(t) - min(t)) / 2
t = (t - tmean) / tstd
# Set random weights.
w = 0.1 * np.random.random(columns)
y1 = np.tanh(X.dot(w))
e1 = t - y1
mse = np.var(e1)
num_epochs, eta = 100, 0.0005
k = 1
for m in range(num_epochs):
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_269_0.png)

图 17.6 关于 ANN 请参见图 17.1。权重与迭代次数关系图。在此例中，使用了 100 个 epoch（50600 次迭代），学习率设置为 \(\eta = 0.0005\)。可以看到明显的收敛。

```
for n in range(rows):
    yk = np.tanh(X[n, :].dot(w))
    err = yk - t[n]
    g = X[n, :].T * ((1 - yk**2) * err) # Gradient vector.
    w = w - eta*g # Update weights.
    k += 1
    ws1.append([k, np.array(w[0]).tolist()])
    ws2.append([k, np.array(w[1]).tolist()])
    ws3.append([k, np.array(w[2]).tolist()])
    ws4.append([k, np.array(w[3]).tolist()])
ws1,ws2,ws3,ws4=np.array(ws1),np.array(ws2),np.array(ws3),np.array(ws4)
plt.plot(ws1[:, 0], ws1[:, 1],"k",markersize=0.1,label="b")
plt.plot(ws2[:, 0], ws2[:, 1],"g",markersize=0.1,label="w1")
plt.plot(ws3[:, 0], ws3[:, 1],"b",markersize=0.1,label="w2")
plt.plot(ws4[:, 0], ws4[:, 1],"r",markersize=0.1,label="w3")
plt.xlabel("Number of iterations", fontsize=15)
plt.ylabel("Weights", fontsize=15)
plt.tick_params(labelsize=15)
plt.legend()
plt.show()
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_270_0.png)

图 17.7 (a) 两神经元模块。(b) 在 $(b_1, w_{12})$ 平面上的稳定性图，当 $b_2 = -1, w_{11} = 1.5, w_{21} = 5, \alpha = 1$ 且 $\beta = 0.1$ 时。$B^{+1}$ 是双稳态边界曲线，系统在其中表现出滞后现象，$B^{-1}$ 是不稳定边界曲线，系统在其中不处于稳态，$B^{NS}$ 是 Neimark-Sacker 边界曲线，系统在其中可以表现出准周期性行为。

### 17.4 神经动力学

本节通过一个简单示例，向读者介绍神经动力学以及通过动力系统确定稳定性区域的方法。图 17.7(a) 和 17.7(b) 分别展示了两神经元模块及其对应的稳定性图。模拟两神经元模块的离散动力系统如下：

```
$x_{n+1} = b_1 + w_{11}\phi_1(x_n) + w_{12}\phi_2(y_n), \quad y_{n+1} = b_2 + w_{21}\phi_1(x_n) + w_{22}\phi_2(y_n), \quad (17.4)$
```

其中，$b_1, b_2$ 为偏置，$w_{ij}$ 为权重，$x_n, y_n$ 为激活电位，传递函数为 $\phi_1(x) = \tanh(\alpha x), \phi_2(y) = \tanh(\beta y)$。

**示例 17.4.1.** 为简化分析，假设方程 (17.4) 中 $w_{22} = 0$。取 $b_2 = -1, w_{11} = 1.5, w_{21} = 5, \alpha = 1$ 且 $\beta = 0.1$。使用动力系统理论中的稳定性分析，确定系统稳定、不稳定和准周期的参数值。使用 Python 获得图 17.7(b)。

**解答。** 一期不动点（或稳态）满足方程 $x_{n+1} = x_n = x$（姑且如此）和 $y_{n+1} = y_n = y$（姑且如此）。因此，

```
$b_1 = x - w_{11}\tanh(\alpha x) - w_{12}\tanh(\beta y), \quad y = b_2 + w_{21}\tanh(\alpha x). \quad (17.5)$
```

使用雅各比矩阵来确定稳定性条件。在方程 (17.4) 中取 $x_{n+1} = P$ 和 $y_{n+1} = Q$，则

```
$J = \begin{pmatrix} \frac{\partial P}{\partial x} & \frac{\partial P}{\partial y} \\ \frac{\partial Q}{\partial x} & \frac{\partial Q}{\partial y} \end{pmatrix} = \begin{pmatrix} \alpha w_{11} \text{sech}^2(\alpha x) & \beta w_{12} \text{sech}^2(\beta y) \\ \alpha w_{21} \text{sech}^2(\alpha x) & 0 \end{pmatrix}.$
```

不动点的稳定性条件由雅各比矩阵的特征值、迹和行列式决定。特征方程由 det(J - \(\lambda I\)) = 0 给出，即：

```
\(\lambda^2 - \alpha w_{11} \text{sech}^2(\alpha x) \lambda - \alpha \beta w_{12} w_{21} \text{sech}^2(\alpha x) \text{sech}^2(\beta y) = 0. \quad (17.6)\)
```

当 \(\lambda = +1\) 时，不动点发生折叠分叉（表明双稳态）。边界曲线在图 17.7(b) 中标记为 \(B^{+1}\)。在此情况下，方程 (17.6) 给出

```
\(w_{12} = \frac{1 - \alpha w_{11} \text{sech}^2(\alpha x)}{\alpha \beta w_{12} w_{21} \text{sech}^2(\alpha x) \text{sech}^2(\beta y)}. \quad (17.7)\)
```

当 \(\lambda = -1\) 时，不动点发生翻转分叉（表明不稳定）。边界曲线在图 17.7(b) 中标记为 \(B^{-1}\)。在此情况下，方程 (17.6) 给出

```
\(w_{12} = \frac{1 + \alpha w_{11} \text{sech}^2(\alpha x)}{\alpha \beta w_{12} w_{21} \text{sech}^2(\alpha x) \text{sech}^2(\beta y)}. \quad (17.8)\)
```

当 det(J) = 1 且 |trace(J)| < 2 时，不动点发生所谓的 Neimark-Sacker 分叉（表明准周期性）。边界曲线在图 17.7(b) 中标记为 \(B^{NS}\)。方程 (17.6) 给出

```
\(w_{12} = - \frac{1}{\alpha \beta w_{12} w_{21} \text{sech}^2(\alpha x) \text{sech}^2(\beta y)}. \quad (17.9)\)
```

```
# Program_17e.py: Stability Diagram of a Neuromodule.
import numpy as np
import matplotlib.pyplot as plt
# Set parameters.
b2, w11, w21, alpha, beta = -1, 1.5, 5, 1, 0.1
xmin=5
x=np.linspace(-xmin,xmin,1000)
y=b2 + w21 * np.tanh(x)
def sech(x):
    return 1 / np.cosh(x)
w12=(1-alpha*w11*(sech(alpha*x))**2) * \\
    (alpha*beta*w21*(sech(alpha*x))**2*(sech(beta*y))**2)
b1=x-w11*np.tanh(alpha*x)-w12*np.tanh(beta*y)
plt.plot(b1, w12, "b") # Bistable boundary.
w12=(-1+alpha*w11*(sech(alpha*x))**2) * \\
    (alpha*beta*w21*(sech(alpha*x))**2*(sech(beta*y))**2)
b1=x-w11*np.tanh(alpha*x)-w12*np.tanh(beta,y)
plt.plot(b1, w12, "r") # Unstable boundary.
w12=(-1) / \\
    (alpha*beta*w21*(sech(alpha*x))**2*(sech(beta*y))**2)
b1=x-w11*np.tanh(alpha*x)-w12*np.tanh(beta,y)
plt.plot(b1, w12, "k") # Neimark-Sacker boundary.
plt.rcParams["font.size"] = "20"
plt.xlim(-10,10)
plt.ylim(-10,10)
plt.xlabel("$b_1$")
plt.ylabel("$w_{12}$")
plt.show()
```

绘制图 17.7(b) 需要方程 (17.5) 至 (17.9)。为了理解稳定性图，鼓励读者尝试练习中的问题 17.4。

### 练习

- 17.1 证明图 17.4(a) 中所示的 ANN 对 XOR 门是一个良好的近似，已知 \(w_{11} = 60, w_{12} = 80, w_{21} = 60, w_{22} = 80, w_{13} = -60, w_{23} = 60, b_1 = -90, b_2 = -40\) 和 \(b_3 = -30\)。在程序中使用 Sigmoid 传递函数。

- 17.2 修改 Program_17c.py 以更新权重 \(w_{11}, w_{12}, w_{21}\) 和 \(w_{22}\)，用于示例 17.2.1。

- 17.3 使用 Python 研究一个具有一个隐藏层的波士顿房屋数据 ANN。隐藏层需要多少个神经元才能最小化误差？

- 17.4 已知 \(b_2 = -1, w_{11} = 1.5, w_{21} = 5, \alpha = 1\) 且 \(\beta = 0.1$，为系统 (17.4) 绘制带反馈的分叉图，当：

  - (i) \(w_{12} = 3\)，且 \(-5 \le b_1 \le 5\)；
  - (ii) \(w_{12} = -5\)，且 \(-5 \le b_1 \le 5\)；
  - (iii) \(w_{12} = 8\)，且 \(-5 \le b_1 \le 5\)。
  - (iv) \(b_1 = 1\)，且 \(-10 \le w_{12} \le 10\)。

结果与图 17.7(b) 中所示的稳定性图相比如何？

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_3.html.





### 进一步阅读

- [1] Aggarwal, C.C. (2018). *神经网络与深度学习：教程*. Springer, 纽约.

- [2] Gad, A.F. 和 Jarmouni F.E. (2020). *使用 Python 的深度学习与神经网络入门：实用指南*. Academic Press, 剑桥, 马萨诸塞州.

- [3] Hebb, D.O. (1949). *行为的组织*. John Wiley, 纽约.

- [4] Loy, J. (2020). *使用 Python 的神经网络项目：通过六个项目探索神经网络真正潜力的终极指南*. Packt Publishing, 伯明翰, 英国.

- [5] McCulloch, W.S. 和 Pitts, W. (1943). 神经活动中内在于观念的逻辑演算. *数学生物学公报*. **5** 115–133.

- [6] Minsky, M. 和 Papert, S. (1969). *感知机*. MIT Press, 剑桥, 马萨诸塞州.

- [7] Rashid, T. (2016). *构建你自己的神经网络*. Create Space Independent Publishing Platform, 斯科茨谷, 加利福尼亚州.

- [8] Rosenblatt, F. (1958). 感知机：大脑中信息存储与组织的概率模型. *心理学评论*. **65** 386–408.

- [9] Rumelhart, D.E. 和 McClelland, J.L. 编. (1986). *并行分布式处理：认知微观结构探索*. MIT Press, 剑桥, 马萨诸塞州.

- [10] Taylor, M. (2017). *构建你自己的神经网络：面向初学者的深度可视化入门*. 独立出版.

- [11] Turing, A.M. (1937). 关于可计算数，及其对判定问题的应用. *伦敦数学学会论文集*. **2**(42) 230–265.

- [12] Turing, A.M. (1950). 计算机器与智能. *心智*. **49** 433–460.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_274_0.png)

## 泰勒与弗朗西斯
泰勒与弗朗西斯集团
http://taylorandfrancis.com

## TensorFlow 和 Keras

TensorFlow 是一个用于人工智能（AI）中大规模数值计算的 Python 库，由 Python、C++ 和 CUDA 编写（C++ 是一种比 Python 更快的编程语言）。numpy 库在数据馈入 TensorFlow 之前对其进行预处理，使其极其高效。TensorFlow 在计算中使用张量，你可以将其视为数组的数组，如本书第 2.1 节所述。TensorFlow 最初由 Google 于 2015 年发布，最新版本 2 于 2019 年发布。它主要用于 AI 中的机器学习和深度学习，且对用户完全免费。使用 TensorFlow 最简便的方式是通过 Google Colab，用户可通过 Google Colab 和云计算访问中央处理器（CPUs）、图形处理器（GPUs），甚至张量处理器（TPUs）。也可以在 Spyder 中安装 TensorFlow 使用，读者可在网上找到最新说明。TensorFlow 的 URL 为 https://www.tensorflow.org，读者可在此处找到更多信息，以及初级、中级和专家级别的示例，还有由多样化开发者社区制作的关于其在现实世界中应用的视频。目前，关于 TensorFlow 和 Keras 的畅销书是 [3]，其他书籍包括 [2] 和 [5] 等。

Keras 是 TensorFlow 采用的应用程序编程接口（API）。它提供了一个用户友好的界面，其中激活函数、代价函数、指标、神经网络层、归一化方案和优化器等均可在几行代码中集成。Keras 的 URL 为 https://keras.io。

### 目标与目的：

- 介绍人工智能。
- 介绍用于机器学习和深度学习的 TensorFlow。
- 列出一些有用的 Keras 命令。

本章结束时，读者应能够

- 将 TensorFlow 用作 AI 工具；
- 使用 Keras 搭建深度神经网络；
- 用现实世界的术语解释结果。

### 18.1 人工智能

人工智能（AI）是指行为方式与人类大脑相似的计算系统。AI 系统可追溯至古代，在希腊神话中，塔洛斯是众神建造的一座巨大的 AI 青铜雕像，用于保护克里特岛（它出现在我最喜欢的电影之一《伊阿宋与阿尔戈英雄》中）。更近一些，玛丽·雪莱于 1818 年出版的《弗兰肯斯坦》以及 1921 年的科幻戏剧《罗素姆的通用机器人》，都利用了人们对 AI 可能导致人类毁灭的恐惧。为了进一步强化 AI 的负面历史形象，1968 年，阿瑟·C·克拉克的著作及其配套的斯坦利·库布里克电影《2001太空漫游》以负面方式描绘了 AI 和 HAL-9000 超级计算机。现代科学正试图利用 AI 造福人类，并且它将在未来多年渗透到我们生活的方方面面。

在第 17 章介绍的神经网络发展之后，AI 的首个真正突破出现在 1986 年，当时反向传播算法 [8] 得以发展。下一个重大突破出现在 1997 年，当时 IBM 的深蓝计算机在锦标赛条件下击败了世界国际象棋冠军加里·卡斯帕罗夫。另一个重要里程碑出现在 2012 年，当时辛顿及其团队为 2012 年 ImageNet 挑战赛开发了 AlexNet，参见 [4]，这是计算机视觉领域的一项重大成果。2014 年，Google 支持的 DeepMind Technologies 利用深度强化学习自学并成功玩了四十九款经典 Atari 游戏。2016 年，AlphaGo 使用蒙特卡洛树搜索算法击败了一位中国冠军。在自然语言处理（NLP）领域，2018 年出现了重大突破，Google 的 BERT 树立了新标准，2019 年 TensorFlow 2 发布。有关 AI 的更多信息，读者可参考 [1]、[6] 和 [7] 等。

AI 可细分为若干子类别，包括：

- **计算机视觉：** 使用来自摄像机和摄像机的数字图像来识别和分类对象，并相应地做出反应。在本书中，卷积神经网络用于识别图像中的对象。
- **深度学习：** 是机器学习的一个子集，其中网络更深，并模拟人类大脑的结构。深度学习在本书第 18、19 和 20 章中使用。
- **机器学习：** 专注于使用算法和数据来模仿人类大脑的学习方式。第 16.3 节给出了一个示例，其中可以预测波士顿各区房屋的价值。
- **自然语言处理：** 是使用计算技术对自然语言、语音和文本进行分析和合成。最后一章包含一个来自 Google Colab 的示例，其中创建了威廉·莎士比亚风格的新文本。
- **人工神经网络（ANN）：** 受人类大脑动力学启发的计算系统。第 17 章对该主题进行了介绍。基本上有两个子类别：
  - **循环神经网络（RNN）：** 也在第 19 章中介绍，是深度学习的网络架构，使用序列或时间序列数据。
  - **卷积神经网络（CNN）：** 在第 20 章中介绍，是深度学习的网络架构，应用于图像数据和信号数据。

### 18.2 TensorFlow 中的线性回归

作为 TensorFlow 的简单介绍，请考虑最简单的神经网络，它由一个输入、一个偏置、一个神经元和一个输出组成，参见图 18.1(a)。

示例 18.2.1. 使用 numpy 从线性数据生成五十个随机数据点，并使用 TensorFlow 和 Keras 进行线性回归并解释结果。

解答。Program_18a.ipynb 分为三部分。第一部分创建五十个随机数据点，标记为 x_train 和 y_train，分布在直线 y = x 附近，如图 18.1(b) 所示。接下来，程序使用 Keras 创建由一层一个神经元组成的 ANN。然后使用均方误差和 Adam 优化器对模型进行编译，Adam 优化器是随机梯度下降的替代算法，可以处理有噪声问题上的稀疏梯度。完整的数据集被输入 100 次，并从历史指标中使用损失来绘制代价与迭代次数图，如图 18.1(c) 所示。最后，使用学习到的数据点绘制最佳拟合直线，如图 18.1(d) 所示。权重 w1 给出最佳拟合直线的梯度，偏置是 y 截距。

```
# Program_18a.ipynb: Simple Linear Regression with TensorFlow.
# The simplest way to use TensorFlow is through Google Colab.
import numpy as np
import tensorflow as tf
import matplotlib.pyplot as plt
np.random.seed(101)
```





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_278_0.png)

图 18.1 (a) 用于线性回归的单神经元感知器人工神经网络。(b) 数据点。(c) 代价随迭代次数的变化。仅经过 30 个迭代次数后，代价即降至近乎零。(d) 数据的最佳拟合线。

```
# Generate the data.
x_train = np.linspace(0, 50, 50)
y_train = np.linspace(0, 50, 50)
x_train += np.random.uniform(-4, 4, 50)  # Add noise to the data.
y_train += np.random.uniform(-4, 4, 50)
plt.rcParams["font.size"] = "18"
n = len(x_train)         # Number of data points.
plt.scatter(x_train , y_train , marker = "+")
plt.xlabel("x")
plt.ylabel("y")
plt.title("Training Data")
plt.show()
# Set up the neural network.
layer0 = tf.keras.layers.Dense(units=1, input_shape=[1])
model = tf.keras.Sequential([layer0])
model.compile(loss="mean_squared_error",
              optimizer=tf.keras.optimizers.Adam(0.1))
history = model.fit(x_train, y_train, epochs=100, verbose=False)
plt.rcParams["font.size"] = "18"
plt.xlabel('Epochs')
plt.ylabel("Cost")
plt.plot(history.history["loss"])
plt.show()
# Display the results.
weights = layer0.get_weights()
weight = weights[0][0]
bias = weights[1]
print('weight: {} bias: {}'.format(weight, bias))
y_learned = x_train * weight + bias
plt.rcParams['font.size'] = "18"
plt.scatter(x_train, y_train, marker = "+" , label = "Training Data")
plt.plot(x_train,y_learned,color="red",label="Line of Best Fit")
plt.legend()
plt.xlabel("x")
plt.ylabel("y")
plt.show()
```

### 18.3 TensorFlow 中的 XOR 逻辑门

图 16.4(a) 展示了用于 XOR 逻辑门的人工神经网络，相应的真值表见图 16.4(b)。本章的第二个简单示例展示了如何使用 TensorFlow 训练用于 XOR 逻辑门的人工神经网络。

#### 示例 18.3.1.

使用 TensorFlow 和 Keras 训练用于 XOR 逻辑门的人工神经网络。请注意，此问题不可线性分离，因此人工神经网络中需要多于一层。

解答。Program_18b.ipynb 列出了用于 XOR 逻辑门的人工神经网络的 Python 代码。已加载所需的库，并设置了训练数据和目标数据。接下来，使用 Keras 搭建人工神经网络，我们有一个序列模型，即层的线性堆叠。第一层有八个神经元，第二层有八个神经元，输出层有一个神经元。这种配置在相对较少的迭代次数下能取得良好效果。本程序中引入了一种新的激活函数，即整流线性激活函数（ReLU），输出神经元使用 sigmoid 激活函数。ReLU 激活函数是一个分段线性函数，其图像见图 18.2(a)。为完整起见，图 18.2 中还包含了 Keras 中定义的另外三种激活函数的图像。读者将被要求在本章末尾的练习中绘制这些图像及其导数。

```
# Program_18b.ipynb: TensorFlow for the XOR Logic Gate.
import numpy as np
import matplotlib.pyplot as plt
import tensorflow as tf
from tensorflow import keras
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_280_0.png)

图 18.2 Keras 使用的一些激活函数：(a) ReLU。(b) Leaky ReLU。(c) Sigmoid，参见公式 (17.2)。(d) Tanh，参见公式 (17.3)。

```
training_data = np.array([[0,0] , [0,1] , [1,0] , [1, 1] ], "float32")
target_data = np.array([[0] , [1] , [1] , [0]] , "float32")
model = tf.keras.models.Sequential()
model.add(tf.keras.layers.Dense(8 , activation = "relu"))
model.add(tf.keras.layers.Dense(8 , activation = "relu"))
model.add(tf.keras.layers.Dense(1 , activation = "sigmoid"))
model.compile(loss="mean_squared_error", \
              optimizer=tf.keras.optimizers.Adam(0.1), \
              metrics=["accuracy"])
hist = model.fit(training_data,target_data,epochs=500,verbose=1)
print(model.predict(training_data).round())
val_loss, val_acc = model.evaluate(training_data, target_data)
print(val_loss, val_acc)
loss_curve = hist.history["loss"]
acc_curve = hist.history["accuracy"]
plt.plot(loss_curve , label="Loss")
plt.plot(acc_curve , label="Accuracy")
plt.xlabel("Epochs")
plt.legend()
plt.show()
for layer in model.layers:
    print(layer.get_config(), layer.get_weights())
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_281_0.png)

图 18.3 Program_18b.ipynb 的输出，即损失和准确率曲线。

该程序运行 500 个迭代次数，输出为准确率和损失曲线图。参见图 18.3。设置 **verbose=1** 表示每个迭代次数都会打印输出。要关闭此功能，只需将 **verbose=0** 设置即可。最后一行命令将打印所有层的偏置和权重值。读者将被要求在本章末尾的练习中研究人工神经网络的配置。图 16.4(a) 显示，具有一个含两个神经元的隐藏层和一个输出神经元的网络足以解决 XOR 逻辑门问题，但这可能不是最高效的人工神经网络。

### 18.4 TensorFlow 和 Keras 中的波士顿房价数据

波士顿房价数据在第 17 章讨论感知器和机器学习时已介绍。在本节中，使用 TensorFlow 构建更复杂的人工神经网络，并表明这通常会导致该特定问题出现过拟合。

#### 示例 18.4.1.

在波士顿房价数据上使用 TensorFlow 和 Keras，以查看人工神经网络的结构如何影响结果。

解答。Program_18c.ipynb 列出了用于波士顿房价数据的四个独立模型。在第一种情况中，使用一个神经元，如示例 16.3.1 所示，有 1000 个迭代次数，验证集划分为 0.2，即 80% 的数据用于训练网络，20% 的数据用于测试网络。图 18.4(a) 显示训练数据和测试数据之间有良好的一致性。对于第二个模型，在隐藏层中引入了十个神经元，验证集划分保持为 20%。结果显示于图 18.4(b)，损失曲线之间明显存在分离，表明存在一定的过拟合。对于第三个模型，引入了 100 个神经元

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_282_0.png)

图 18.4 在完整的波士顿房价数据上使用 TensorFlow 和 Keras 构建的人工神经网络，训练和测试数据的损失曲线：(a) 模型 1：一个神经元，20% 的数据用于测试。没有过拟合。(b) 模型 2：隐藏层中有十个神经元，20% 的数据用于测试。由于损失曲线分离，存在一定的过拟合。(c) 模型 3：两个隐藏层中各有一百个神经元，20% 的数据用于测试。存在一定的过拟合。(d) 模型 4：两个隐藏层中各有一百个神经元，90% 的数据用于测试。这是最差的一组结果，测试数据曲线正在远离训练数据曲线。

在第一个隐藏层中，并在第二个隐藏层中插入了 100 个神经元。验证集划分保持为 20%。结果显示于图 18.4(c)，损失曲线之间明显存在分离，表明存在一定的过拟合。最后，在模型 4 中，使用了与模型 3 相同的人工神经网络，但验证集划分设置为 90%。图 18.4(d) 显示了最差的一组结果，其中验证数据实际上正在远离训练数据的曲线。

```
# Program_18c.ipynb: TensorFlow programs for Boston housing data.
import tensorflow as tf
from tensorflow import keras
import numpy as np
import matplotlib.pyplot as plt
# Import the data through Keras.
from keras.datasets import boston_housing
(x_train, y_train), (x_test, y_test)=boston_housing.load_data(path=\
"boston_housing.npz",test_split=0,seed=113)
# Model 1: One neuron, no overfitting.
model = keras.Sequential([keras.layers.Dense(1, input_dim=13,
                                             kernel_initializer="normal")])
# Model 2: Overfitting due to too many neurons.
# model = keras.Sequential([
#     keras.layers.Dense(10, input_dim=13, kernel_initializer="normal", \
#                      activation="relu"),
#     keras.layers.Dense(1, input_dim=13, kernel_initializer="normal")])
# Model 3: Overfitting due to too many layers and neurons.
# model = keras.Sequential([
#     keras.layers.Dense(100, input_dim=13, kernel_initializer="normal", \
#                      activation="relu"),
#     keras.layers.Dense(100, kernel_initializer="normal", \
#                      activation="relu"),
#     keras.layers.Dense(1, input_dim=13, kernel_initializer="normal")])
# Model 4: Validation split: 90% of data used to test.
# Change validation_split to 0.9 in hist.
# model = keras.Sequential([
#     keras.layers.Dense(100, input_dim=13, kernel_initializer="normal", \
#                      activation="relu"),
#     keras.layers.Dense(100, kernel_initializer="normal", \
#                      activation="relu"),
#     keras.layers.Dense(1, input_dim=13, kernel_initializer="normal")])
model.compile(loss="mean_squared_error", optimizer= \
              tf.keras.optimizers.Adam(0.01))
hist=model.fit(x_train, y_train, epochs=1000, validation_split=0.2, \
               verbose=0)
epochs = 1000
plt.rcParams["font.size"] = "18"
plt.plot(range(epochs), hist.history["loss"], range(epochs), \
         hist.history["val_loss"])
plt.xlabel("Number of Epochs")
plt.ylabel("Loss")
plt.show()
```

Keras 是一款为人类设计的 API，使用相对简单、灵活且功能极其强大。表 18.1 列出了一些 Keras API 特性。读者将被要求在本章末尾的练习中逐项过一遍。

在 Keras 网页中，读者将在计算机视觉、NLP、结构化数据、时间序列、音频、生成式深度学习、强化学习、图数据和快速 Keras 示例中找到大量示例。还鼓励 Keras 用户添加自己的示例。

### 练习

- 18.1 为第 16 章中介绍的逻辑 AND 和 OR 门人工神经网络创建简单的 TensorFlow 程序。





18.2 在互联网上查找 ReLU 和 leaky ReLU 激活函数的定义。使用 Python 绘制图 18.2 中所示的激活函数。在每种情况下，在同一张图上绘制相应的导数曲线。

18.3 为图 17.4(a) 所示的 XOR 门创建一个 TensorFlow 程序来实现人工神经网络（ANN）。该网络有两个输入、隐藏层中有两个神经元，以及一个输出神经元。打印训练后网络的权重，并研究 Adam 学习率和 epoch 数量如何影响准确率。

18.4 研究表 18.1 中 Keras API 参考列表的每个项目。还鼓励读者运行 Keras 网页中提供的示例。

| Models API | 损失 | 数据加载 |
|---|---|---|
| 模型类 | 概率性 | 图像数据 |
| Sequential 类 | 回归 | 时间序列数据 |
| 模型训练 API | 铰链 | 文本数据 |
| 模型保存、序列化 | | |
| 层 API | 回调 API | 智能数据集 |
| 基础层类 | 基础回调类 | MNIST 数字 |
| 层激活函数 | 模型检查点 | CIFAR10 小图像 |
| 层权重初始化器 | TensorBoard | CIFAR100 小图像 |
| 层权重正则化器 | 早停 | IMDB 电影评论 |
| 核心层 | 学习率调度器 | 路透社新闻稿 |
| 卷积层 | 降低 LR 于平台期 | Fashion MNIST |
| 池化层 | 远程监视器 | 波士顿房价 |
| 循环层 | Lambda 回调 | |
| 预处理层 | 终止于 NaN | 实用工具 |
| 归一化层 | CSV 日志记录器 | 模型绘图 |
| 正则化层 | 进度条日志记录器 | 序列化 |
| 注意力层 | 备份和恢复 | Python 和 numpy |
| 重塑层 | | 后端 |
| 合并层 | | |
| 局部连接层 | | |
| 激活层 | | |
| 优化器 | 指标 | 混合精度 |
| SGD | 准确率 | 策略 API |
| RMSprop | 概率性 | 损耗缩放优化器 |
| Adam | 回归 | |
| Adadelta | 分类 T/F | |
| Adagrad | 图像分割 | |
| Adamax | 铰链（最大边际） | |
| Nadam | | |
| Ftrl | | |

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_3.html.

### 进一步阅读

- [1] Aggarwal, C.C. (2021). *人工智能：教科书*. Springer, 纽约.
- [2] Audevart, A., Banachewicz, K. and Massaron, L. (2021). *使用 TensorFlow 进行机器学习手册：使用 TensorFlow 创建强大的机器学习算法*. Packt Publishing, 伯明翰.
- [3] Geron, A. (2019). *Scikit-Learn、Keras 和 TensorFlow 机器学习实战：构建智能系统的概念、工具与技术（第 2 版）*. O'Reilly Media, 塞巴斯托波尔, 加利福尼亚州.
- [4] Krizhevsky, A., Sutskever, I. and Hinton, G.E. (2012). 使用深度卷积神经网络进行 ImageNet 分类. *NIPS'12*. Curran Associates Inc. 1097–1105.
- [5] Moocarme, M. So. A. and Maddalone, A. (2021). *TensorFlow 工作坊：使用真实数据集从零开始构建深度学习模型的实践指南*. Packt Publishing, 伯明翰.
- [6] Moroney, L. (2020). *面向程序员的 AI 与机器学习：人工智能程序员指南*. O'Reilly Media, 塞巴斯托波尔, 加利福尼亚州.
- [7] Norvig, P. and Russell, S. (2021). *人工智能：一种现代的方法，全球版，第 4 版*. Pearson, 伦敦.
- [8] Rumelhart, D.E., Hinton, G.E. and Williams, R.J. (1986). 通过反向传播错误学习表征。*Nature* **323**, 533–536.

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_286_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 循环神经网络

**循环**神经网络（RNN）是一种人工神经网络（ANN），它会获取先前输入的信息，进而影响当前输入和输出。这样一来，RNN 以循环方式将信息反馈给自身，并具有内部记忆。它们用于预测时间序列、音乐创作、机器翻译以及自然语言处理（例如语音识别和情感分析）。RNN 被应用于 Apple 的 Siri、Google 的语音搜索和 Google 翻译。有关更多信息，读者可参考 [2]、[10] 和 [15] 等。

本章首先介绍离散 Hopfield RNN，它最初在 20 世纪 80 年代用作可寻址内存。第二部分介绍连续 Hopfield 模型，并运用定理计算 Lyapunov 函数以确定稳定性条件。如今著名的长短期记忆（LSTM）架构发明于 1997 年，本书在第三部分和第四部分分别用其预测混沌时间序列和金融时间序列。

### 目标与目的：

- 介绍离散和连续 Hopfield RNN。

- 描述 LSTM RNN。

本章结束时，读者应能够：

- 将离散 Hopfield 网络用作可寻址内存；

- 确定 Hopfield 网络的 Lyapunov 函数并绘制曲面图和等高线图；

- 使用 LSTM 神经网络预测混沌系统的时间序列数据；

- 使用 LSTM RNN 预测金融时间序列。

### 19.1 离散 Hopfield RNN

1982 年，Hopfield [6] 将其网络用作内容可寻址记忆 RNN，使用固定点作为某些基本记忆的吸引子。五神经元 Hopfield

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_288_0.png)

图 19.1 用作可寻址内存的五神经元 Hopfield RNN。神经元 \(i\) 和 \(j\) 之间的突触权重分别为 \(w_{ij} = w_{ji}\)。

RNN 如图 19.1 所示。考虑一个可使用以下四步算法实现的 \(n\) 神经元 Hopfield 模型。

- 1. Hebb 学习假设。设 \(\mathbf{x}_1, \mathbf{x}_2, ..., \mathbf{x}_M\) 表示一组 \(N\) 维基本记忆。网络的突触权重使用以下方程确定：
  
  \(W = \frac{1}{N} \sum_{r=1}^M \mathbf{x}_r \mathbf{x}_r^T - \frac{M}{N} \mathbf{I}_n,\) (19.1)

  其中 \(\mathbf{I}_n\) 是单位矩阵。计算后，突触权重 \(w_{ij}\) 等保持固定。

- 2. 初始化。设 \(\mathbf{x}_p\) 表示待测的未知探测向量。算法通过设置进行初始化：
  
  \(x_i(0) = x_{ip}, \quad i = 1, 2, ..., N,\)

  其中 \(x_i(0)\) 是时间 \(n=0\) 时神经元 \(i\) 的状态，\(x_{ip}\) 是向量 \(\mathbf{x}_p\) 的第 \(i\) 个元素，\(N\) 是神经元数量。

- 3. 迭代。元素按异步方式（即一次一个、按随机顺序）根据以下规则更新：
  
  \(x_i(n+1) = \text{hsgn} \left( \sum_{j=1}^N w_{ij} x_j(n) \right), \quad i = 1, 2, ..., N,\)

  其中

  ```
  \(\text{hsgn}(v_i(n+1)) = \begin{cases} 1, & v_i(n+1) > 0 \\ x_i(n), & v_i(n+1) = 0 \\ -1, & v_i(n+1) < 0 \end{cases}\)
  ```

  且 \(v_i(n+1) = \sum_{j=1}^N w_{ij}x_j(n)\)。迭代重复进行，直到向量收敛到稳定值。请注意，至少需要进行 \(N\) 次迭代以保证收敛。

- 4. 结果。

  稳定向量，例如 \(\mathbf{x}_{\text{fixed}}\)，即为结果。

权重一次一个地异步更新。同步更新是同时更新权重的过程。应首先将基本记忆呈现给 Hopfield 网络。这用于测试网络使用计算出的突触权重矩阵恢复存储向量的能力。所需模式应在一次迭代后恢复；如果没有，则表示出现了错误。随后可以使用上述算法测试失真模式或缺失信息的模式。存在两种可能的结果。

- 1. 网络收敛到某个基本记忆。

- 2. 网络收敛到一个 *伪稳态*。伪稳态包括以下情况：

  - (a) *反转的基本记忆*—例如，如果 \(\mathbf{x}_\text{f}\) 是基本记忆，则 \(-\mathbf{x}_\text{f}\) 也是。

  - (b) *混合的基本记忆*—基本记忆的线性组合。

  - (c) *自旋玻璃态*—与任何基本记忆均不相关的局部极小值。

**示例 19.1.1.** 一个五神经元离散 Hopfield 网络需要存储以下三个基本记忆：

\(\mathbf{x}_1 = (1, 1, 1, 1, 1)^T, \quad \mathbf{x}_2 = (1, -1, -1, 1, -1)^T, \quad \mathbf{x}_3 = (-1, 1, -1, 1, 1)^T.\)

编写一个 Python 程序，用于：

- (a) 计算突触权重矩阵 \(W\)。

- (b) 使用异步更新来证明三个基本记忆是稳定的。

- (c) 在 Hopfield 网络上测试以下向量（随机顺序会影响结果）：

  \(\mathbf{x}_4 = (1, -1, 1, 1, 1)^T, \quad \mathbf{x}_5 = (0, 1, -1, 1, 1)^T, \quad \mathbf{x}_6 = (-1, 1, 1, 1, -1)^T.\)

**解答。** 用于计算权重矩阵 \(W\)（参见方程 19.1）并测试向量的程序如下所示。三个基本记忆是稳定的，例如，输入向量 \(\mathbf{x}_1\) 将返回向量 \(\mathbf{x}_1\)。对向量 \(\mathbf{x}_4\) 到 \(\mathbf{x}_6\) 多次运行该程序。还鼓励读者手动计算权重矩阵 \(W\) 和输出向量，自行选择随机顺序。





```python
# Program_19a.py: The Hopfield network used as a memory.
from sympy import Matrix, eye
import random
# The fundamental memories:
x1,x2,x3 = [1, 1, 1, 1, 1] , [1, -1, -1, 1, -1] , [-1, 1, -1, 1, 1]
X = Matrix([x1, x2, x3])
W = X.T * X / 5 - 3*eye(5) / 5
print('W = ' , W)
# The hsign function.
def hsgn(v, x):
    if v > 0:
        return 1
    elif v == 0:
        return x
    else:
        return -1
# Choose the elements at random.
L = [0, 1, 2, 3, 4]
n = random.sample(L, len(L))
# Input vector.
xinput = [1, -1, -1, 1, 1]
xtest = xinput
for j in range(4):
    M = W.row(n[j]) * Matrix(xtest)
    xtest[n[j]] = hsgn(M[0], xtest[n[j]])
if xtest == x1:
    print('Net has converged to X1')
elif xtest == x2:
    print('Net has converged to X2')
elif xtest == x3:
    print('Net has converged to X3')
else:
    print('Iterate again: May have converged to spurious state')
```

### 19.2 连续霍普菲尔德 RNN

1984 年，霍普菲尔德引入了连续霍普菲尔德 RNN [7]，并证明了模拟电路可以表现为具有分级响应的小型神经元网络。霍普菲尔德推导了所谓的 Lyapunov 函数，用于检查稳定性，并将网络用作内容可寻址内存。有关 Lyapunov 函数和稳定性的更多信息，请参见 [13] 等。如今，这些 RNN 可用于解决一些分类和优化问题，其中动态系统的临界点即问题的解。例如，在 [8] 中，霍普菲尔德使用他的网络求解了旅行商问题，而在 2017 年，采用分治策略来改进模型 [4]。利用基尔霍夫电路定律，霍普菲尔德推导出了以下微分方程：

```
\frac{d}{dt}\mathbf{x}(t) = -\mathbf{x}(t) + W\mathbf{a}(t) + \mathbf{b}, \quad (19.2)
```

其中，\(\mathbf{x}(t)\) 是神经元激活水平的向量，\(W\) 是权重矩阵，表示突触连接，\(\mathbf{b}\) 是偏置，\(\mathbf{a}(t) = \phi(\mathbf{x}(t))\) 是非线性输入/输出激活水平，\(\phi\) 是激活函数。霍普菲尔德推导出了以下关于稳定性性质的定理。

#### 定理 19.1. 由方程 (19.2) 定义的 \(n\) 神经元霍普菲尔德网络的 Lyapunov 函数由以下公式给出

```
\(V(\mathbf{a}) = -\frac{1}{2}\mathbf{a}^T W \mathbf{a} + \sum_{i=1}^n \left( \int_0^{a_i} \phi^{-1}(u) du \right) - \mathbf{b}^T \mathbf{a} \quad (19.3)\)
```

只要满足以下条件：

- 1. \(\phi^{-1}(a_i)\) 是递增函数，即，

```
\(\frac{d}{da_i}\phi^{-1}(a_i) > 0, \quad \text{and}\)
```

- 2. 权重矩阵 \(W\) 是对称的。

考虑以下两个神经元的示例。

#### 示例 19.2.1. 两个神经元霍普菲尔德 RNN 的示意图如图 19.2 所示。假设

```
\(\frac{dx}{dt} = -x + 2\left(\frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi x}{2}\right)\right), \quad \frac{dy}{dt} = -y + 2\left(\frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi y}{2}\right)\right). \quad (19.4)\)
```

使用霍普菲尔德定理为系统 (19.4) 确定一个合适的 Lyapunov 函数，并在 \(\gamma = 0.7\) 时绘制该函数的曲面图和等高线图。有多少个稳态？

#### 解答. 由方程 (19.4)，

```
\(W = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}, \mathbf{b} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}, a_1(t) = \frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi x}{2}\right), a_2(t) = \frac{2}{\pi}\tan^{-1}\left(\frac{\gamma \pi y}{2}\right).\)
```

利用方程 (19.3) 推导出的 Lyapunov 函数由以下公式给出

```
\(V(\mathbf{a}) = -\frac{1}{2}(a_1 \ a_2) \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix} \begin{pmatrix} a_1 \\ a_2 \end{pmatrix} + \int_0^{a_1} \phi^{-1}(u) du + \int_0^{a_2} \phi^{-1}(u) du - (0 \ 0) \begin{pmatrix} a_1 \\ a_2 \end{pmatrix}.\)
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_292_0.png)

图 19.2 两个神经元的霍普菲尔德网络，其中 $x$ 和 $y$ 表示神经元的激活水平。

因此，

$V(a_1, a_2) = - (a_1^2 + a_2^2) - \frac{4}{\gamma \pi^2} (\log(\cos(\pi a_1 / 2)) + \log(\cos(\pi a_2 / 2))). \quad (19.5)$

Program_19b.py 生成图 19.3(a) 中的等高线图和图 19.3(b) 中的曲面图。请注意，$V$ 范围为 $-0.2 \le V \le 0$，有一个局部最大值和四个局部最小值，表明霍普菲尔德 RNN 有四个稳定点。

```
# Program_19b.py: Contour and surface plots of the Hopfield Lyapunov
# function. Run in Spyder, in the Console window, type >>> matplotlib
# qt5. You can then rotate the 3D figures.
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits import mplot3d
gamma = 0.7
def flux_qubit_potential(x,y):
    return - (x*x+y*y*2) - (4/(gamma*np.pi*2)) * \\
    (np.log(np.cos(np.pi*x/2)) + np.log(np.cos(np.pi*y/2)))
y=np.linspace(-1,1,60)
x=np.linspace(-1,1,60)
X,Y=np.meshgrid(x,y)
Z=flux_qubit_potential(X,Y).T
fig=plt.figure(figsize = (10,10))
plt.subplot(1,2,1)
ax=fig.add_subplot(1,2,1,projection='3d')
p=ax.plot_wireframe(X, Y, Z, rstride=3, cstride=3)
ax.plot_surface(X,Y,Z,rstride=3,cstride=3,alpha=0.1)
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_293_0.png)

图 19.3 (a) Lyapunov 函数 (19.5) 的等高线图。(b) 对应的曲面图线框，具有一个局部最大值和四个局部最小值。使用线框是为了能够看到表面内部。读者可以在 Spyder 中旋转三维图像。

```
ax.set_xlim3d(-1, 1);
ax.set_ylim3d(-1, 1);
ax.set_zlim3d(-0.2, 0.0);
ax.set_xlabel("$a_1$", fontsize = 15)
ax.set_ylabel("$a_2$", fontsize = 15)
ax.set_zlabel("$V$", fontsize = 15)
plt.tick_params(labelsize = 15)
plt.show()
plt.subplot(1,2,2)
plt.contour(X,Y,Z,[-0.1,-0.06,-0.05,-0.04,-0.02,-0.01,0.05])
plt.xlabel(r"$a_1$",fontsize=15)
plt.ylabel(r"$a_2$",fontsize=15)
plt.tick_params(labelsize=15)
plt.show()
```

### 19.3 用于预测混沌时间序列的 LSTM RNN

1997 年，霍赫赖特和施米德胡伯发明了 LSTM 架构 [5]，部分解决了在 RNN 中使用反向传播时的梯度消失问题。图 19.4(a) 显示了一个单元 RNN，其中特定层的输出被反馈到输入以预测输出层。中间层可以由多个隐藏层组成，如图 19.4(b) 所示，该图显示了 LSTM 单元的配置。LSTM 单元中的数据可以通过开合的门进行存储、写入或读取。Sigmoid 函数将值保持在 0 和 1 之间，并帮助网络更新或遗忘数据。Tanh 函数调节流经网络的数据，并用于避免信息消失。有关更多详细信息，请参见 [5]。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_294_0.png)

图 19.4 (a) 单元 RNN，其中 \(x_t, h_t, y_t\) 分别是输入、隐藏和输出状态。(b) LSTM 循环单元，其中 \(c_t, h_t\) 分别是单元状态和隐藏状态。\(\sigma_1, \sigma_2, \sigma_3\) 神经元分别充当遗忘门、输入门和输出门。\(\sigma_1, \phi_2\) 神经元分别充当单元状态更新的候选项和更新后的单元状态，以帮助确定新的隐藏状态。注意，\(\sigma_{1,2,3}\) 是 Sigmoid 函数，\(\phi_{1,2}\) 是 Tanh 函数。

#### 示例 19.3.1. 使用 Keras、TensorFlow 和 LSTM 单元预测由逻辑映射函数 \(f_\mu(x) = \mu x(1-x)\) 生成的混沌时间序列，当 \(\mu = 4\) 时。

#### 解答. Program_19c.ipynb 列出了生成图 19.5 至 19.8 中图表的代码。图 19.5 显示了混沌时间序列，请回顾混沌被定义为随机、不可预测的行为。图 19.6 显示了 80% 训练数据（蓝色曲线）的损失曲线，以及 20% 测试数据（橙色曲线）的验证损失曲线。RNN 在大约 28 个 epoch 后表现非常好，且没有过拟合的证据。图 19.7 显示了混沌时间序列的历史值、真实值和预测值。最后，图 19.8 是图 19.7 的放大图。结果非常显著。那么显而易见的问题是：这可以应用于现实世界数据吗？下一节表明，确实可以！

```
# Program_19c.ipynb: Predicting chaotic time series using a LSTM
# RNN, Keras, and TensorFlow.
import tensorflow as tf
from tensorflow import keras
import pandas as pd
import numpy as np
import seaborn as sns
from pylab import rcParams
import matplotlib.pyplot as plt
```



![](img/ec6a40196ba6c0ab28d228afc7eab7d9_295_0.png)

图 19.5 由 $x_{n+1} = 4x_n(1-x_n)$ 生成的混沌值时间序列，初始值为 $x_0 = 0.1$。

```
from matplotlib.pyplot import rc
# Set up the figure.
#%matplotlib inline
%config InlineBackend.figure_format='retina'
sns.set(style='whitegrid', palette='muted', font_scale=1.5)
rcParams['figure.figsize'] = 16, 10
# Create a chaotic time series using the logistic map function.
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_295_1.png)

图 19.6 训练数据（占数据的 80%）的损失曲线，以及测试数据（占数据的 20%）的验证损失曲线。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_296_0.png)

图 19.7 绿色时间序列为前 800 次迭代，蓝色时间序列表示真实迭代值，红色时间序列显示预测结果。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_296_1.png)

图 19.8 图 19.7 的放大图，显示预测和真实时间序列。

```
RANDOM_SEED = 42
np.random.seed(RANDOM_SEED)
x = 0.1
chaos = []
for t in range(1000):
    x = 4 * x * (1 - x)
    chaos = np.append(chaos, x)
time = np.arange(0, 100, 0.1)
plt.plot(chaos)
plt.xlabel("t")
plt.ylabel("$x_n$")
plt.show()
```

```
# Set up a data frame of the time series data.
df = pd.DataFrame(dict(chaos=chaos), index=time, columns=['chaos'])
df.head()
train_size = int(len(df) * 0.8)
test_size = len(df) - train_size
train, test = df.iloc[0:train_size], df.iloc[train_size:len(df)]
print(len(train), len(test))
```

```
def create_dataset(X, y, time_steps=1):
    Xs, ys = [], []
    for i in range(len(X) - time_steps):
        v = X.iloc[i:(i + time_steps)].values
        Xs.append(v)
        ys.append(y.iloc[i + time_steps])
    return np.array(Xs), np.array(ys)
time_steps = 10
```

```
# Reshape to [samples, time_steps, n_features]
X_train, y_train = create_dataset(train, train.chaos, time_steps)
X_test, y_test = create_dataset(test, test.chaos, time_steps)
print(X_train.shape, y_train.shape)
print(X_test.shape, y_test.shape)
```

```
# Set up the RNN using Keras and TensorFlow.
model = keras.Sequential()
model.add(keras.layers.LSTM(128, input_shape=(X_train.shape[1], \
    X_train.shape[2])))
model.add(keras.layers.Dense(1))
model.compile(loss='mean_squared_error', \
    optimizer=keras.optimizers.Adam(0.001))
history = model.fit(X_train, y_train, epochs=30, batch_size=16, \
    validation_split=0.1, verbose=0, shuffle=False)
```

```
plt.plot(history.history['loss'], label='train')
plt.plot(history.history['val_loss'], label='test')
plt.xlabel("Epochs")
plt.ylabel("Losses")
plt.legend()
```

```
plt.show()
# Plot the predicted and actual values.
y_pred = model.predict(X_test)
plt.plot(np.arange(0, len(y_train)), y_train, 'g', label="history")
plt.plot(np.arange(len(y_train), len(y_train) + len(y_test)), \
    y_test, marker='.', label="true")
plt.plot(np.arange(len(y_train), len(y_train) + len(y_test)), \
    y_pred, 'r', label="prediction")
plt.ylabel('Value')
plt.xlabel('Time Step')
plt.legend()
plt.show()
# Show the predicted and actual values for the last 200 iterates.
plt.plot(y_test, marker='.', label="true")
plt.plot(y_pred, 'r', label="prediction")
plt.ylabel('Value')
plt.xlabel('Time Step')
plt.legend()
plt.show()
```

### 19.4. 用于预测金融时间序列的 LSTM RNN

2021 年，Korstanje 出版了一本关于使用 Python 进行高级预测的书，其中包含 LSTM RNN [9]。还发表了多篇期刊论文，例如 [1]、[3] 和 [14]。本节示例使用 Keras、TensorFlow 和 LSTM RNN 来预测美元/欧元汇率。

#### 示例 19.4.1. 使用 LSTM RNN 预测 2017 年 9 月至 2020 年 9 月之间的美元/欧元汇率。

解答。Program_19d.ipynb 列出了代码，图 19.9 至 19.11 显示了结果。读者可以自行得出关于算法效果的结论。鼓励读者在其他金融时间序列数据集上运行模型。

```
# Program_19d.ipynb: Using LSTM to predict financial time series.
# of the US Dollar and Euro exchange rates.
# Importing the relevant libraries and API.
import pandas as pd
pd.options.display.max_colwidth = 60
!pip install fredapi
import tensorflow as tf
from tensorflow import keras
import numpy as np
from numpy import mean
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_299_0.png)

图 19.9 2017 年 9 月至 2020 年 9 月之间美元/欧元汇率系列的时间序列数据。

```
from fredapi import Fred                 # Import the FRED API
import numpy as np
import math
import statistics
import pylab
%matplotlib inline
import matplotlib.pyplot as plt
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_299_1.png)

图 19.10 蓝色时间序列为实际数据，红色时间序列为数据最后 20% 的预测值。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_300_0.png)

图 19.11 预测数据的放大图。结果似乎在预测末尾处发散。

```
from IPython.core.pylabtools import figsize
figsize(16, 8)
fred = Fred(api_key='419401c4103800a51c50e6113bf17500')
# Retrieve historical data for the US/EUR exchange rate series between
# Sept 2017 and Sept 2020.
data = fred.get_series('DEXUSEU', observation_start='2017-09-01', \
observation_end='2020-09-01',name='Price')
data.head()
# Converting the data series into a dataframe.
Input = data.to_frame()
Input = Input.dropna()
plt.figure(1)
# Cleaning the input by replacing missing values.
clean_input= Input.fillna(method='ffill')
DATA = clean_input
# Renaming the price column from '0' to 'Price'.
DATA.rename(columns={0 :'Price'}, inplace=True )
DATA.to_csv('EU_Dollar_Data.csv')
# Plotting the data.
DATA.plot()
plt.xlabel('Date',fontsize=14)
plt.ylabel('Price',fontsize=14)
plt.show()
# Split training and test data as 80–20 percent, respectively.
# Getting the number of rows to train the model on.
train_size= int(len(DATA)*0.8)
```

```
test_size = len(DATA) - train_size
# Splitting train and test data then printing the size (rows) of each.
train, test = DATA.iloc[0:train_size], DATA.iloc[train_size:len(DATA)]
print(len(train),len(test))
# Function:create_dataset.
# Converts data into numpy arrays.
def create_dataset(X,y,time_steps=1):
    Xs, ys = [],[]
    for i in range(len(X)-time_steps):
        v = X.iloc[i:(i+time_steps)].values
        Xs.append(v)
        ys.append(y.iloc[i+time_steps])
    return np.array(Xs), np.array(ys)

time_steps = 1
# Split data into X_train and y_train datasets.
X_train, y_train = create_dataset(train, train.Price, time_steps)
# Splitting test data into X_test and y_test datasets.
X_test, y_test = create_dataset(test, test.Price, time_steps)
print(X_train.shape, y_train.shape)
# Defining the LSTM network architecture.
model=keras.Sequential()
model.add(keras.layers.LSTM(128,input_shape = \
    (X_train.shape[1],X_train.shape[2])))
model.add(keras.layers.Dense(1))
# Compile the model.
model.compile(loss='mean_squared_error',optimizer = \
    keras.optimizers.Adam(0.0005))
history=model.fit(X_train, y_train, epochs=250, batch_size = 16,
    validation_split = 0.2 , verbose = 0, shuffle = False)
plt.figure(2)
plt.plot(history.history['loss'], label = 'train')
plt.plot(history.history['val_loss'], label = 'test')
plt.xlabel('Iterations')
plt.ylabel('Loss')
plt.legend()
plt.show()
plt.figure(3)
# Get the models predicted price values.
y_pred=model.predict(X_test)
# Plot the predictions along with the true outcomes
plt.plot(np.arange(0,len(y_train)), y_train, 'g',label="history")
plt.plot(np.arange(len(y_train), len(y_train)+len(y_test)) , y_test, \
    marker='.' , label="true")
plt.plot(np.arange(len(y_train),len(y_train)+len(y_test)),y_pred,'r', \
    label="prediction")
```

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_302_0.png)

图 19.12 用作离散 Hopfield 模型基本记忆的模式。

```
plt.ylabel('Price')
plt.xlabel('Time Step')
plt.legend()
plt.show()
# Zoom-in on predicted values.
plt.figure(4)
plt.plot(y_test, marker='.', label="true")
plt.plot(y_pred, 'r', label="prediction")
plt.ylabel('Value')
plt.xlabel('Time Step')
plt.legend()
plt.show()
```

### 练习

- 19.1 编写一个 Python 程序，说明使用 N = 81 个神经元和图 19.12 中显示的一组手工制作的模式的离散 Hopfield 网络作为内容可寻址内存的行为。显示基本记忆的图像和输出的图像。

- 19.2 图 19.2 显示了一个双神经元 Hopfield RNN 的示意图。假设

\(\frac{dx}{dt} = -x + 7 \left( \frac{2}{\pi} \tan^{-1} \left( \frac{\gamma \pi x}{2} \right) \right) + 6 \left( \frac{2}{\pi} \tan^{-1} \left( \frac{\gamma \pi y}{2} \right) \right)\)



\(\frac{dy}{dt} = -y + 6 \left( \frac{2}{\pi} \tan^{-1} \left( \frac{\gamma \pi x}{2} \right) \right) - 2 \left( \frac{2}{\pi} \tan^{-1} \left( \frac{\gamma \pi y}{2} \right) \right).\)

使用Hopfield定理为该系统确定一个合适的Lyapunov函数，并为你选择的各种\(\gamma\)值绘制该系统的曲面图和等值线图。每种情况下有多少个稳态？

19.3 Lorenz系统于1963年作为天气的简化模型被提出[12]。这是一个由以下方程描述的著名混沌系统：

\(\frac{dx}{dt} = 10(y-x), \frac{dy}{dt} = 28x - y - xz, \frac{dz}{dt} = xy - \frac{8}{3}z.\)

使用该系统，通过x、y或z项中的任意一项创建一个一维混沌时间序列，并编写一个TensorFlow-Keras程序LSTM RNN来预测这个混沌时间序列。

19.4 从Yahoo Finance下载Google股价数据（或选择你自己的金融时间序列数据）。或者，读者可以从GitHub下载文件Google_Stock_Price.csv。使用Pandas设置一个数据框并绘制金融时间序列数据。使用TensorFlow、Keras和LSTM RNN来预测Google股价。

练习的解答可以在这里找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_3.html.

### FURTHER READING

- [1] Bao, W., Yue, J. 和 Rao, Y.L. (2017). 用于金融时间序列的基于堆叠自编码器和长短期记忆的深度学习框架. *PLoS One.* **12** e0180944.
- [2] Bianchi, F.M., Maiorino, E., Kampffmeyer, M.C. 等 (2017). *用于短期负荷预测的循环神经网络：概述与比较分析.* Springer, New York.
- [3] Fischer, T. 和 Krauss, C. (2018). 用于金融市场预测的带长短期记忆网络的深度学习. *欧洲运筹学期刊.* **270** 654-669.
- [4] Garcia, L., Talavan, P.M. 和 Yanez, J. (2017). 提高当应用于旅行商问题时Hopfield模型的性能. *软计算,* **21**, 3891-3905.
- [5] Hochreiter, S. 和 Schmidhuber, J. (1997). 长短期记忆. *神经计算* **99**, 1735-1780.
- [6] Hopfield, J.J. (1982). 具有涌现集体计算能力的神经网络与物理系统. *美国国家科学院院刊,* **79**, 2554-2558.
- [7] Hopfield, J.J. (1984). 具有分级响应的神经元具有类似于两态神经元的集体计算特性, *美国国家科学院院刊*, **81**, 3088–3092.
- [8] Hopfield, J.J. 和 Tank, D.W. (1985). 优化问题中决策的神经计算. *生物控制论*, **52**, 141–154.
- [9] Korstanje, J. (2021). *使用Python进行高级预测：包含LSTM、Facebook的Prophet和Amazon的DeepAR等最先进的模型*. Apress, New York.
- [10] Kostadinov, S. (2022). *使用Python快速入门指南的循环神经网络：使用TensorFlow进行序列学习和语言建模*. Packt Publishing, Birmingham, UK.
- [11] Lawi, A. 和 Kurnia, E. (2021). *使用LSTM和GRU神经网络准确预测股票价格：用于股票价格时间序列数据分组预测的深度学习方法*. LAP Lambert Academic Publishing.
- [12] Lorenz, E.N. (1963). 确定性非周期流. *大气科学杂志.* **20**, 130-141.
- [13] Michel, A.N., Hou, L. 和 Liu, D. (2015). *动态系统的稳定性：单调和非单调Lyapunov函数的作用（系统与控制：基础与应用）*, 第2版. Springer, New York.
- [14] Sagheer, A. 和 Kotb, M. (2019). 使用深度LSTM循环网络进行石油生产时间序列预测. *神经计算* **323**, 203-213.
- [15] Salem, F.M. (2022). *循环神经网络：从简单到门控架构.* Springer, New York.

## 卷积神经网络、TensorBoard 和进一步阅读

卷积神经网络（CNN）在前两个部分中介绍。读者通过一个简单示例了解卷积和池化在CNN中的工作原理。接下来，使用CNN来识别手写数字。在第3部分中，读者将了解TensorBoard，这是一个为Keras-TensorFlow程序提供性能表格的工具。最后一部分简要讨论了网络安全、AI伦理、物联网（IoT）、自然语言处理（NLP）和强化学习（RL）等主题。每个主题都列出了一些参考文献。

### 目标与目的：

- 介绍CNN。
- 介绍TensorBoard。
- 调查超出本书范围的主题。

在本章结束时，读者应该能够

- 使用滤波器（或内核）数组对数组进行卷积。
- 将CNN应用于图像数据。
- 为Keras-TensorFlow人工神经网络运行TensorBoard。
- 了解AI的基础知识及其应用。

### 20.1 卷积与池化

受某些动物视觉系统的启发，Hubel和Wiesel在视觉皮层中发现了特征检测细胞，参见[8]和[23]。受Hubel和

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_306_0.png)

Wiesel的工作启发，于1980年，Fukushima开发了认知机，在CNN中引入了两种基本类型的层：卷积层和下采样层[7]。在20世纪80年代末，LeCun设计了LeNet，这是CNN的早期版本，他在手写数字识别中使用了反向传播ANN，参见[11]和[12]。2000年代计算机中图形处理单元（GPU）的发展极大地提高了CNN的性能。现实世界的应用包括手写字符识别、人脸检测、面部情绪识别、物体检测、自动驾驶汽车、语言翻译、文本预测、X射线图像分析和癌症检测等。

CNN是深度学习算法，最常用于分析数字图像。它们由五种类型的层组成：输入层、卷积层、池化层和全连接层，以及输出层。图20.1显示了一个用于识别手写数字的CNN，它包含一个输入层、两个卷积层、两个池化层，以及一个通向输出的全连接ANN层。为了更深入地了解CNN的工作原理，图20.2展示了带有ReLU激活的卷积层、池化层和展平层的工作原理，以便数据可以输入到全连接ANN中。从左到右看，将一个滤波器（或内核）应用于输入数组。在此情况下，该滤波器寻找垂直线。5 x 5滤波器一次一个元素地滑过输入数组（此处步长为1），以计算卷积数组。请注意，输入数组已用零填充。这通常用于保持原始输入尺寸。蓝色方块代表输入数组左上角的滤波器。进行逐元素乘法，得到卷积数组左上角高亮显示的蓝色值2.1。同样，橙色框演示了同样的计算。接下来，应用ReLU激活函数，参见图18.2(a)，数组中所有负元素都设置为零（显示为红色）。然后使用3 x 3滤波器对此数组应用最大池化。左上角的绿色框给出最大值2.1，可以在池化数组的左上角观察到。同样，最大池化在右下角的粉色框中得到值1.7。最后，数据被展平，依次取每一行以得到一个9 x 1列向量。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_307_0.png)

图20.2. 与图20.1对比。一个数值示例，其中5 x 5滤波器（或内核）一次一步地滑过填充的输入数组，以得到一个5 x 5卷积数组。只需使用逐元素乘法，蓝色和橙色框应有助于读者理解。然后对卷积数组应用ReLU激活函数，负项变为零。然后使用3 x 3滤波器应用最大池化以得到一个池化的3 x 3数组，参见绿色和粉色框。最后，数据被展平以得到一个可以输入到ANN中的9 x 1数组。

示例20.1.1. 编写一个简单的Python程序，对图20.2中显示的输入数组和滤波器（内核）执行卷积。

解答. Program_20a.py列出了用于生成卷积数组的程序。

```
# Program_20a.py: Convolve A with K.
import numpy as np
# Input padded array
A = np.array([[0,0,0,0,0,0,0,0,0,0],
              [0,0,0,9,0,8,0,8,0,9,0,3,0,1,0],
              [0,0,2,0,6,0,1,0,0,0,1,0,2,0,0],
              [0,0,3,0,4,0,0,0,0,0,0,0],
              [0,0,0,0,3,0,5,0,6,0,2,0,0],
              [0,0,0,0,0,0,1,0,5,0,0,0],
              [0,0,0,0,0,0,2,0,7,0,4,0,0],
              [0,0,0,1,0,6,0,3,0,0,4,0,0],
              [0,0,0,0,0,0,0,0,0,0,0]])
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

下一节展示了如何使用 Keras 和 TensorFlow 构建 CNN 来识别手写数字。

### 20.2 MNIST 数据集上的 CNN

MNIST（美国国家标准与技术研究院修正版）数据集包含 60,000 张训练图像和 10,000 张测试图像，涵盖 0 到 9 的 10 个数字。所有图像的大小均为 28 x 28 像素。更多信息可在 MNIST 数据库主页上找到：

[MNIST 数据库主页](http://yann.lecun.com/exdb/mnist/)

数据可以通过 Keras 数据集下载。

softmax 激活函数将输入向量归一化为与这些向量值的指数成正比的概率分布，通常用作 CNN 的最后一个激活函数。softmax 激活函数定义为：

\[ S(x_i) = \frac{e^{x_i}}{\sum_{j=1}^n e^{x_j}}, \quad (20.1) \]

其中 \(x_i\) 是 \(n\) 维向量中的值。

#### 示例 20.2.1. 使用 Keras 和 TensorFlow 构建 CNN 以对 MNIST 数据集中的手写数字进行分类。

**解答。** Program20b.ipynb 列出了 TensorFlow 程序。程序输出列出了各层、其输出形状以及每层涉及的参数数量。参数总数为 253,130，准确率超过 98%。

```python
# Program_20b.ipynb: CNN network for the MNIST data set.
import tensorflow as tf
import matplotlib.pyplot as plt
mnist = tf.keras.datasets.mnist # Digits 0-9, 28x28 pixels
(x_train, y_train), (x_test, y_test) = mnist.load_data()
figure(figsize=(6, 6), dpi=80)
plt.imshow(x_train[0])
plt.show()
# Normalize the data.
x_train = tf.keras.utils.normalize(x_train, axis = 1)
x_test = tf.keras.utils.normalize(x_test, axis = 1)
from matplotlib.pyplot import figure
figure(figsize=(6, 6), dpi=80)
plt.imshow(x_train[0],cmap=plt.cm.binary)
plt.show()
# Build the CNN (see Figure 20.1).
input_shape=(28,28,1)
inputs = tf.keras.layers.Input(shape=input_shape)
layer = tf.keras.layers.Conv2D(filters=64, kernel_size=(5,5), \
strides=(2,2), activation=tf.nn.relu)(inputs)
layer = tf.keras.layers.Conv2D(filters=64, kernel_size=(5,5), \
strides=(2,2), activation=tf.nn.relu)(layer)
layer = tf.keras.layers.Flatten()(layer)
# The 1st hidden layer with RELU activation.
layer = tf.keras.layers.Dense(128, activation = tf.nn.relu)(layer)
# The 2nd hidden layer with RELU activation.
layer = tf.keras.layers.Dense(128, activation = tf.nn.relu)(layer)
# The number of classifications with softmax activation.
outputs=tf.keras.layers.Dense(10,activation=tf.nn.softmax)(layer)
# Compile the CNN.
model = tf.keras.Model(inputs, outputs)
model.summary()
model.compile(optimizer='adam',
loss='sparse_categorical_crossentropy',
metrics=['accuracy'])
model.fit(x_train, y_train, epochs = 3)
x_test = x_test.reshape((x_test.shape[0],x_test.shape[1],x_test.shape[2],1))
predictions = model.predict([x_test])
print(predictions)
import numpy as np
index = 1000
print(np.argmax(predictions[index]))
plt.imshow(x_test[index].reshape((28,28)))
plt.show()
```

| 层 (类型) | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| input_1 (InputLayer) | [(None, 28, 28, 1)] | 0 |
| conv2d (Conv2D) | (None, 12, 12, 64) | 1664 |
| conv2d_1 (Conv2D) | (None, 4, 4, 64) | 102464 |
| flatten (Flatten) | (None, 1024) | 0 |
| dense (Dense) | (None, 128) | 131200 |
| dense_1 (Dense) | (None, 128) | 16512 |
| dense_2 (Dense) | (None, 10) | 1290 |
| 总参数数: 253,130 | | |
| 可训练参数数: 253,130 | | |
| 不可训练参数数: 0 | | |

```
Epoch 1/3: 24s, 12ms/step - loss: 0.1693 - accuracy: 0.9477

Epoch 2/3: 24s, 12ms/step - loss: 0.0584 - accuracy: 0.9822

Epoch 3/3: 24s, 12ms/step - loss: 0.0393 - accuracy: 0.9872
```

图 20.3 Program_20b.ipynb 的典型输出。

### 20.3 TENSORBOARD

TensorBoard 是一个提供 TensorFlow 程序可视化和度量的工具。其输出包括标量、图表、分布、直方图和时间序列。标量面板跟踪每个 epoch 的标量值，包括损失和准确率指标、训练速度以及学习率。图表以图形形式紧密匹配 Keras 模型定义。分布和直方图以图形方式展示权重和偏置，并显示其随时间的分布。下面的示例展示了如何使用 TensorBoard 检查用于分类手写数字（未使用 CNN）的 Keras-TensorFlow 程序的性能。相反，读者将了解 Keras dropout 层，其中对网络贡献不大的节点会被移除。在下面的程序中，dropout 率设置为 0.2，有助于防止过拟合。

#### 示例 20.3.1. 运行您选择的 TensorFlow 程序，并使用 TensorBoard 评估其性能。

解答。

```python
# Program_20c.ipynb: TensorBoard to Evaluate a Networks Performance.
try:
    %tensorflow_version 2.x
except Exception:
    pass
# Load the TensorBoard notebook extension
%load_ext tensorboard
import tensorflow as tf
import datetime
# Clear any logs from previous runs
!rm -rf ./logs/
# Load the MNIST data set.
mnist = tf.keras.datasets.mnist
(x_train, y_train),(x_test, y_test) = mnist.load_data()
# Normalize the data
x_train, x_test = x_train / 255.0, x_test / 255.0
# Create the ANN and use a dropout layer.
def create_model():
    return tf.keras.models.Sequential([
      tf.keras.layers.Flatten(input_shape=(28, 28)),
      tf.keras.layers.Dense(512, activation='relu'),
      tf.keras.layers.Dropout(0.2),
      tf.keras.layers.Dense(10, activation='softmax')])
model = create_model()
model.compile(optimizer='adam',
              loss='sparse_categorical_crossentropy',
              metrics=['accuracy'])
log_dir="logs/fit/" + datetime.datetime.now().strftime("%Y%m%d-%H%M%S")
tensorboard_callback = tf.keras.callbacks.TensorBoard(log_dir=log_dir, \
    histogram_freq=1)
model.fit(x=x_train, y=y_train, epochs=16, validation_data = \
    (x_test, y_test), callbacks=[tensorboard_callback])
%tensorboard --logdir=logs
```

图 20.5 中的图表输出让人一窥未来 TensorFlow 版本的面貌。那些熟悉 MATLAB® 的读者可能听说过 Deep Learning Toolbox™。有一个名为 Deep Network Designer 的应用程序，用户只需单击并拖动 ANN 层即可交互式构建自己的 ANN。然后只需简单按一下按钮，即可生成运行 ANN 的代码。类似的功能无疑将出现在未来的 TensorFlow 版本中，最终 ANNs 将被用于优化 ANNs [1]。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_312_0.png)

图 20.4 Program_20c.py 的标量输出。(a) 训练数据和验证数据的 epoch 准确率曲线。(b) 训练数据和验证数据的 epoch 损失曲线。

### 20.4 延伸阅读

为结束本节，向读者介绍一些超出本书范围但与所呈现材料衔接良好的主题。

#### 网络安全。

AI 正在全球范围内被采用，并正在成为企业网络安全的组成部分。据估计，2022 年平均每家企业每天收到 10,000 个网络安全警报。使用 AI 方法，例如 CyberArk、Darktrace、FireEye、Google、Microsoft 和 Rapid7 等公司，已经能够检测恶意软件、监控错误信息的传播并阻止网络钓鱼活动。有关更多信息，请参见 [9]、[15] 和 [20] 等。

#### AI 伦理。

在网络安全和现代生活的许多其他领域使用 AI 无疑带来了显著的好处。然而，这些自动化系统可能会出现偏见、公平性和透明度等问题。世界各地的大多数组织现在正在制定道德准则。2017 年，100 多位世界领导人在加利福尼亚州 Asilomar 的一次会议上制定了 23 条 Asilomar AI 原则。研究问题、伦理与价值观以及长期问题均已得到解决。有关更多信息，请参见 [2]、[4] 和 [6] 等。

#### 物联网。

物联网（Internet of Things，简称 IoT）是指通过互联网等通信网络连接的物理设备。这些互联设备自 20 世纪 80 年代起便已存在，而 IoT 这一术语最早提出于 1999 年。随着包括商用传感器、嵌入式系统、机器学习和深度学习以及无处不在的计算在内的多种技术的融合，IoT 在商业和私人领域的未来似乎前景无限。据估计，到 2025 年，全球将有超过 210 亿台 IoT 设备，城市将变得“智能”，AI 将变得更加突出，路由器将变得更智能并更加



![](img/ec6a40196ba6c0ab28d228afc7eab7d9_313_0.png)

图 20.5 来自 Program_20c.py 的图形输出。要查看更详细的图形，请将标签 (2) 设置为默认。

安全的第五代蜂窝无线（5G）网络将推动消费者需求，只有自动驾驶（无人驾驶）汽车才能上路，网络安全将变得越来越重要。对于希望从事物联网（IoT）职业的人来说，Raspberry Pi® DIY 电子平台是一个极好的起点。第四代 Raspberry Pi 4 于 2019 年首次发布，拥有高达 8GB 随机存取存储器（RAM）、更快的四核中央处理器（CPU）、支持 4K 分辨率的双显示器、GB 以太网、USB3.0、无线局域网（LAN）、蓝牙 5 无线电、USB-C 供电，并且可以同时连接多个传感器。读者可参阅 [13]、[21] 和 [25]，例如。关于物联网的书籍，请参见 [5]、[17] 和 [24]，例如。作者最近开始了一些关于物联网 [14] 的研究，调查面向服务质量感知的物联网网络中的长距离无线连接、传输策略强制执行和多跳路由。

NLP。自然语言处理，简称 NLP，是人工智能的一个分支，计算机在此分支中解释、操作和理解人类语言。应用包括聊天机器人、电子邮件分类、情感分析、智能家居设备（包括 Alexa 和 Google Home）、垃圾邮件检测、文本分析和翻译工具等。在练习中，读者被要求运行一个 Google Colab 云 TPU 示例，其中下载了威廉·莎士比亚的全集，并使用 Keras-TensorFlow NLP LSTM ANN 根据用户文本的初始种子创作莎士比亚风格的文本。诚然，目前该示例并不鼓舞人心，然而，也许在 10–20 年后，人工智能将能够仅根据一个大纲故事创作出整部莎士比亚戏剧。同样，人工智能应该能够根据你喜欢的流行乐队创作新诗甚至歌曲。想象一首全新的披头士风格歌曲——或者无论你最喜欢的乐队是什么！ChatGPT 彻底改变了 NLP 和自然语言生成（NLG），是由 OpenAI 创建的聊天机器人平台。读者可能已经在自己的教育和研究中使用它。有关 NLP 的更多信息，读者可参阅 [3]、[18] 和 [22]。

![](img/ec6a40196ba6c0ab28d228afc7eab7d9_314_0.png)

图 20.6 来自 Program_20cy.py 的输出。(a) TensorBoard 分布。(b) TensorBoard 直方图。

强化学习（RL）。三种基本的机器学习范式分别是强化学习、监督学习和无监督学习。RL 使智能体能够在主动环境中基于正反馈和负反馈进行学习，这些反馈来自其自身的行为和经验。RL 的许多应用包括控制理论、博弈论、信息论、运筹学、基于仿真的优化和群体智能等。RL 主要利用马尔可夫决策过程（MDP），可用于玩 Atari、西洋双陆棋、国际象棋和围棋等游戏。未来，RL 将应用于机器人技术，拟人机器人将通过与环境的试错交互发现自身的最优行为。使用高维张量，机器人将学会处理对象（视频可视为四维或五维张量，感知可提供第六维）。随着张量维度越来越高，机器人可以听、听、说、感觉（触觉和情感）、开玩笑、大笑、哭泣，谁知道发展会到哪里结束？读者可能会好奇人脑的张量秩是多少？有关 RL 的更多信息，读者可参阅 [10]、[16] 和 [19]，例如。

### 练习

- 20.1 参见 Program_20a.py。手动将下面的滤波器（内核）应用于填充数组 A，并使用此程序检查你的手动计算。该滤波器用于查找左上角特征。

| -1 | -1 | -1 | -1 | -1 |
|---|---|---|---|---|
| -1 | 2 | 2 | 2 | 2 |
| -1 | 2 | -1 | -1 | -1 |
| -1 | 2 | -1 | 0 | 0 |
| -1 | 2 | -1 | 0 | 0 |

- 20.2 在 Fashion MNIST 数据集上使用 Keras 和 TensorFlow 训练一个 CNN，其中十个类别包括 T恤、裤子、套头衫、连衣裙、外套、凉鞋、衬衫、运动鞋、包和踝靴。

- 20.3 在 Program_18c.ipynb 列出的波士顿房价数据示例上使用 TensorBoard。比较拟合良好的 ANN 与过拟合 ANN 的输出。

- 20.4 自然语言处理示例：五分钟莎士比亚。运行以下交互 URL 中的 Google Colab TPU 示例（由 TensorFlow Hub 作者编写）：

https://colab.research.google.com/github/tensorflow/tpu/blob/master/tools/colab/shakespeare_with_tpu_and_keras.ipynb。

随着 Keras 和 TensorFlow 的发展，将出现更多示例。

练习的解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_3.html。

### 延伸阅读

- [1] Abdolrasol, M.G.M., Hussain, S.M.S., Ustun, T.S. 等人 (2021). 基于人工神经网络的优化技术：综述. 《电子学》10, 10212689.

- [2] Ammanath, B. (2022). 可信人工智能：在人工智能中导航信任与伦理的商业指南. Wiley, New York.

- [3] Antic, Z. (2021). Python 自然语言处理食谱：50 多个配方，用于理解、分析和生成文本以实现语言处理任务. Packt Publishing, Birmingham.

- [4] Bartneck, C., Lutge, C., Wagner, A. 等人 (2021). 机器人与人工智能伦理导论. Springer, New York.

- [5] Dow, C. (2018). 物联网编程项目：使用 Raspberry Pi 3 和 Python 构建现代物联网解决方案. Packt Publishing, Birmingham.

- [6] Franks, B. (2020). 数据科学领域每个人都应了解的 97 个伦理知识：专家的集体智慧. O’Reilly Media, Sebastopol.

- [7] Fukushima, K. (1980). 新认知机：一种不受位移影响的模式识别机制的自组织神经网络模型. 《生物控制论》. 36, 193-202.

- [8] Hubel, D.H. 和 Wiesel, T.N. (1959). 猫视带单个神经元的感受场. 《生理学杂志》. 148, 574-591.

- [9] Ijlal, T. (2022). 人工智能（AI）治理与网络安全：保护和治理 AI 系统的初学者手册. 独立出版.

- [10] Lapan, M. (2020). 深度强化学习实战：将现代 RL 方法应用于聊天机器人、机器人技术、离散优化、Web 自动化等实际问题，第 2 版. Packt Publishing, Birmingham.

- [11] Lecun, Y. (1989 年 6 月). 泛化与网络设计策略. 技术报告 CRG-TR-89-4. 多伦多大学计算机科学系.

- [12] LeCun, Y., Boser, B., Denker, J.S. 等人 (1989 年 12 月). 反向传播应用于手写邮政编码识别. 《神经计算》. 1, 541-551.

- [13] McManus, S. 和 Cook, M. (2021). Raspberry Pi 傻瓜书，第 4 版. 傻瓜书系列，John Wiley and Sons, Inc., New York.

- [14] Muthana, M.S.A., Muthana, A., Rafiq A. 等人 (2022). 基于深度强化学习的面向 QoS 的 LoRa 物联网网络中的传输策略强制执行和多跳路由. 《计算机通信》. 183, 33-50.

- [15] Parisi, A. (2019). 网络安全人工智能实战：实施智能 AI 系统以防止网络攻击并检测威胁和网络异常. Packt Publishing, Birmingham.

- [16] Plaat, A. (2022). 深度强化学习. Springer, New York.

- [17] Rossman, J. (2016). 亚马逊物联网之道：来自世界领先物联网战略的每位领导者的 10 条原则. John E. Rossman.

- [18] Sarkar, D. (2019). 基于 Python 的文本分析：自然语言处理从业者指南，第 2 版. Apress, New York.

- [19] Sutton, R. 和 Barto, A.G. (2018). 强化学习：导论（自适应计算与机器学习系列），第 2 版. A Bradford Book, MIT Press.

- [20] Tsukerman, E. (2019). 网络安全机器学习食谱：80 多个使用 Python 构建安全系统的机器学习算法实现配方. Packt Publishing, Birmingham.

- [21] Upton, E.J. (2019). Raspberry Pi 4 终极指南：从新手到专家：你需要知道的一切：设置、编程理论、技术以及构建自己项目的精彩创意. 独立出版.

- [22] Vajjala, S., Majumder, B., Gupta, A. 等人 (2020). 实用自然语言处理：构建现实世界 NLP 系统的全面指南. O'Reilly Media, Sebastopol.

- [23] Hubel, D.H. 和 Wiesel, T.N. (1962). 猫视皮层中的感受场、双眼相互作用和功能架构. 《生理学杂志》. 160, 106–154.

- [24] Wilkins, N. (2019). 物联网：你需要知道的关于物联网、大数据、预测分析、人工智能、机器学习、网络安全、商业智能、增强现实及我们未来的一切. ASIN, B07PG31TXS.

- [25] Yamanor, S. 和 Yamanor, S. (2022). Raspberry Pi Pico DIY 工作坊：在家庭自动化、个人健康、园艺和公民科学中构建精彩项目. Packt Publishing, Birmingham.





![](img/ec6a40196ba6c0ab28d228afc7eab7d9_318_0.png)

# Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

## 练习答案与提示

### 21.1 第 1 节 解答

第 1 节练习的完整解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_1.html.

#### 第 1 章

- 1.1 (a) 30.
- (b) 1.6487.
- (c) 0.
- (d) 0.1.
- (e) 74/105.

- 1.2 (a) [46...400].
- (b) [-9, -5, ..., 199].
- (c) 6.
- (d) 5.8.

- 1.3 (a) 例如，45 摄氏度是 113 华氏度。
- (b) 当 n=100 时，素数之和为 1060。
- (c) 导入 random 模块。
- (d) 例如，[3,4,5] 和 [9,12,15] 是解。
- (e) 请记住忽略标点符号。

- 1.4 (a) 每个线段的长度是前一个线段长度的五分之一。
- (b) 该图案由五个长度各为三分之一的线段组成。
- (c) 确保海龟通过左转和右转指向正上方。

#### 第 2 章

- 2.1 (a) [45 145 245 345 445 545 645 745 845 945]
- (b) [9 19 29 39 49 59 69 79 89 99]
- (c) [0 1 2 ... 530 540]
- (d) 514
- (e) np.array([[[1,2],[3,4]],[[5,6],[7,8]],[[9,10],[11,12]]])

- 2.2 (a) 设定定义域 -5 <= x <= 8。
- (b) 设定定义域 0 <= x <= 2π。
- (c) 设定定义域 -π <= x <= π。
- (d) 曲线有一个拐点。
- (e) 余弦曲线。

- 2.3 (a) (x - y) (x^2 + xy + y^2).
- (b) [-3, 10].
- (c) -2/(7(x+2)) - 1/(4(x-1)) + 15/(28(x-5)).
- (d) cos(2x)/2 + 1/2.
- (e) x^2 + x^2y - 3x^2 - xy + 4x - y^2 + 7y - 12.

- 2.4 (a) e.
- (b) 12x^3 - 18x^2.
- (c) 36(2x - 1).
- (d) x^3/3 - x^2 - 3x + c.
- (e) e sin(1) + (x-1)(e cos(1) + e sin(1)) + ... + (x-1)^9 (e cos(1)/22080 + e sin(1)/22080) + 高阶项。

- 2.5 (a) ∞.
- (b) {x : 3/2, y : -1/2}.
- (c) [(-1/2+sqrt(13)/2, 3/2-sqrt(13)/2), (-sqrt(13)/2-1/2, 2/3, 2+sqrt(13)/2)].
- (d) 610.
- (e) 10460353200.

- 2.6 (a) ( -8 11 7 
    -10 9 11 
    -2 17 13 ).
- (b) ( 7 -3 1 
    8 -2 -1 
    15 -7 3 ).

- (c) \(\left( \begin{matrix} -5/9 & -2/9 & 4/9 \\ 1/9 & 5/9 & -1/9 \\ 1/6 & -1/3 & 1/6 \end{matrix} \right).\)
- (d) \(\left( \begin{matrix} 771905 \\ 575870 \\ 1467293 \end{matrix} \right).\)
- (e) {0: 1, 2}. 特征值 1 的重数为 2。

- 2.7
- (a) -22-42j.
- (b) 32.2025.
- (c) -23.3738-611.4766j.
- (d) 22.9791-14.7448j.
- (e) 7.8102e^{0.8761j}.

#### 第 3 章

- 3.1
- (a) \(x(t) = \frac{C}{t}\).
- (b) \(x(t) = C2e^t\).
- (c) \(x(t) = -\frac{1}{\tanh(C3-t)}\).
- (d) \(y(t)=C4*exp(exp((-5+sqrt(21))/2))+C5*exp(exp(t*(-5+sqrt(21))/2))-2*cos(t)\).

- 3.2 将定义域和值域设置为 \(-5 \le x, y \le 5\)。

- 3.3 将定义域和值域设置为 \(-1.2 \le x, y \le 1.2\)。

- 3.4 将定义域设置为 \(-4 \le x \le 4\)，值域设置为 \(-5 \le y \le 5\)。

- 3.5 将值域设置为 \(-3 \le y \le 3\)。

#### 第 4 章

- 4.1
- (a) \(161 - 72\sqrt{5}\).
- (b) \([-1/2, 2]\).
- (c) \([(-1/2+\sqrt{3}/2, 1/2+\sqrt{3}/2), (-\sqrt{3}/2-1/2, 1/2-\sqrt{3}/2)]\)
- (d) \(y = -2x + 10\) 在 (3, 4) 处与圆相交。
- (e) 将定义域设置为 \(-2 \le t \le 2\)。

- 4.2
- (a) \((x - 3)(x + 1) (x^2 - 3)\).
- (b) 将定义域设置为 \(-6 \le x \le 6\)。
- (c) \(-32x^5 + 80x^4 - 80x^3 + 40x^2 - 10x + 1\).
- (d) \(\frac{dy}{dx} = 32x^7 - 6x\), \(\frac{d^2y}{dx^2} = 2(112x^6 - 3)\).
- (e) 4.1569.

- 4.3
- (a) \([4, -39]\)
- (b) [[(log(2/25)/2 + j*pi)/log(5), -1 + log(2)/(2*log(5))]]. 一个根是复数。
- (c) 使用 random.sample。
- (d) Mean_data1 = 32.1333; median_data1 = 34, mode_data1 = 34, var_data1 = 512.2667, stdev_data1 = 22.6333.
- (e) 在 Venn3 中，使用 subsets=(4,3,5,7,0,0,0).

#### 4.4

- (a) 均值 = 7.5，方差 = 5.25，标准差 = 2.2913。
- (b) H0 : p = 0.6，H1 : p < 0.6。不拒绝 H0。证据不足，无法表明 Thalia 是正确的。
- (c) 使用 plt.plot(xs, ys)。
- (d) {a = -3, b = -4}.
- (e) 使用 plt.plot(pts)。
- (f) 使用数学归纳法证明。

#### 第 5 章

#### 5.1

- (a) 使用 series 命令。
- (b) 717897987691852588770248.
- (c) g(f(-1)) = 2.
- (d) -49/25.
- (e) 0.6435.

#### 5.2

- (a) 10 / (7(2x-5)) - 14 / (14(x+1)) - 1 / (2(x-1)).
- (b) 曲线相同。
- (c) (x*sin(x)*sin(x))/cos(x) + x*e^sin(x) + e^sin(x)/cos(x).
- (d) -x^3 cos(x) + 3x^2 sin(x) + 6x cos(x) - 6 sin(x) + c.
- (e) 一个椭圆。

#### 5.3

- (a) 31.6386.
- (b) N(8) = 0.2021 mg.
- (c) x(4) = 2.2935174.
- (d) k = 4/255; P(1 < X < 2) = 1/17.
- (e) 对 PDF 进行积分以得到 CDF。
- (f) H0 : mu = 80；H1 : mu > 80。使用 z 检验，z = 2 > 1.645。拒绝 H0，经理的主张得到支持。

#### 5.4

- (a) 距离 = 10 m；时间 = 1.4286 秒。
- (b) FR = 6.40312 N。
- (c) 力 R = 333.2 N 和 T = 352.8 N。
- (d) y 方向的初速度为 26.5 m/s。
- (e) mu = 1/sqrt(3)。加速度 = 1.9650 ms^-2。

### 21.2 第 2 节 解答

第 2 节练习的完整解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_2.html.

#### 第 6 章

- 6.1 (i) a = 0.2，固定点位于 c1 = 0，稳定；c2 = 0.1553，不稳定；c3 = 0.9455，稳定。(ii) a = 0.3，固定点位于 c1 = 0，稳定；c2 = 0.1704，不稳定；c3 = 0.8972，不稳定。

- 6.2 第一象限有三个临界点。原点是鞍点，(4, 0) 处的临界点是鞍点，(5/4, 11/4) 处的临界点是稳定焦点。物种共存。

- 6.3 dS/dt = -βS (I1 + I2 + ξ (A1 + A2) + ηL2), dI1/dt = βS (I1 + I2 + ξ (A1 + A2) + ηL2) - εL1, dI2/dt = ε(L1 - L2), dA1/dt = (1 - π)εL2 - γI1, dA2/dt = γ (I1 - I2), dL2/dt = πL2 - γA1, dA2/dt = γ (I1 - A2), dL2/dt = γ (I1 + A2)。I1 的最大值 = 59440。A1 的最大值 = 6604。

- 6.4 不保持（holding）时，会形成一个凸顺时针滞后回环。参见本章引用的“Hysteresis in Muscle”论文。

#### 第 7 章

- 7.1 平衡方程为：
  3NaHCO3 + H3C6H5O7 ⇌ Na3C6H5O7 + 3H2O + 3CO2.

- 7.2 |x| → 1 且 |y| → 0。

- 7.3 |O| = 46805158.11585307 分子/立方厘米，|O2| = 6.999019071196589e+16 分子/立方厘米，|O3| = 6539509754323.823 分子/立方厘米。

- 7.4 在 KCl 浓度为 0.1 时，AgCl 溶解度为 3.24E-06。参见图 7.4。

#### 第 8 章

- 8.1 使用 df.set_index("Date") 将 Date 列设置为索引。

- 8.2 (a) 着色直线上方的区域。(25, 50) 处的顶点是成本函数最小的点。(b) zmax = 268，且 x1 = 1.8，x2 = 20.8，x3 = 1.6。

- 8.3 有三个簇和更多异常值。OCSVM 有远更多的集合。

- 8.4 从根节点开始，有 2、4 和 6 个分支。在根框中，hdlngth <= 91.55，squared.error = 4.128，samples = 70 且 value = 4.014。

#### 第 9 章

9.1 在 Spyder 中绘制图形以找到交点。扩展路径线的斜率为 0.06。

9.2 (i) 解是稳态。(ii) 解在振荡。

9.3 有效前沿曲线是一条双曲线。

9.4 代码如下：

```
!pip install py_volllib_vectorized
from py_volllib.black_scholes import black_scholes as bs
from py_volllib.black_scholes.greeks.analytical import \
    delta, gamma, vega, theta, rho
r , S , K , T , sigma = 0.01 , 30 , 40, 240/365 , 0.3
print('BlackScholes',bs('c',S,K,T,r,sigma))
print('delta',delta(type,S,K,T,r,sigma))
print('gamma',gamma(type,S,K,T,r,sigma))
print('vega',vega(type,S,K,T,r,sigma))
print('theta',theta('c',S,K,T,r,sigma))
print('rho',rho('p',S,K,T,r,sigma))
```

#### 第 10 章

10.1 i(t) = 5√πsin(√πt/2)/14 − 5cos(√πt/2)/e^(t/2) + 5e^(-t)/2.

10.2 为 ODEs 定义一个函数，如下：

```
def Coupled_LC(X, t, alpha , omega):
    x1, y1, x2, y2 = X
    dx1 = y1
    dy1 = -omega**2*((1+alpha)*x1+alpha*x2)
    dx2 = y2
    dy2 = -omega**2*((1+alpha)*x2+alpha*x1)
    return(dx1, dy1, dx2 , dy2)
```

10.3 为 ODEs 定义一个函数，如下：

```
def Mass_Spring(X, t, k1 , k2 , k3 , k4):
    x1 , y1 , x2 , y2 , x3 , y3 = X
    dx1 = y1
    dy1 = (-k1*x1+k2*(x2-x1))/m1
    dx2 = y2
    dy2 = (-k2*(x2-x1)+k3*(x3-x2))/m2
    dx3 = y3
    dy3 = (-k3*(x3-x2)-k4*x3)/m3
    return(dx1 , dy1 , dx2 , dy2 , dx3 , dy3)
```





- 10.4 (i) 准周期行为。(ii) 混沌行为——对初始条件敏感。

### 第 11 章

- 11.1 真分形的面积为 2 平方单位。在证明中使用无穷等比数列。

- 11.2 图 10.3 所示 Barnsley 蕨类植物的盒计数（分形）维数约为 1.7807。它比谢宾斯基三角形更密集。

- 11.3 分形维数 $D_f$ 约为 1.462。$f-\alpha$ 曲线向左偏斜。

- 11.4 $\alpha_{max} = 3.195, \alpha_{min} = 1.101$ 且 $D_0 = 2$。

### 第 12 章

- 12.1 取 $k = 6$，你应当得到一个 $712 \times 712$ 的图像。

- 12.2 有 77,498 个黄色像素。

- 12.3 我使用了 skeletonize 库。血管架构长 14,234 个像素。

- 12.4 脑肿瘤所占面积百分比约为 11.27%。

### 第 13 章

- 13.1 后向欧拉法，$y_{n+1} = y_n + h f(x_{n+1}, y_{n+1})$。使用 Newton-Raphson 法求根。

- 13.2 Adams-Bashforth 法，在代码中，设置 K2=K1, K1=f(t[i],y[i]), 且 y[i+1]=y[i]+h*(3*K1-K2)/2。

- 13.3 对流，在向量化方案中，在代码中，U[1:-1] .= C * (U[1:-1] - U[0:-2])。

- 13.4 板中热扩散，向量化代码，Unew[1:-1,1:-1]=U[1:-1,1:-1]+alpha*dt/dx^2*(U[2:-1,1:-1]-2*U[1:-1,1:-1]+U[2:-1,1:-1])+alpha*dt/dy^2*(U[1:-1,2:-2]*U[1:-1,1:-1]+U[1:-1,2:])。

### 第 14 章

- 14.1 (i) $\beta = 0.05$，周期-4 行为，功率谱显示单个尖峰；(ii) $\beta = 0.12$，准周期行为，迭代点似乎形成一条闭合曲线，功率谱显示离散尖峰；(iii) $\beta = 0.3$，混沌，宽带功率谱。系统对初始条件敏感。

- 14.2 分解为实部和虚部，定义：

```
def ikeda(X) :
    x, y = X
    xn = A + B*x*np.cos(x**2 + y**2) - B*y*np.sin(x**2 + y**2)
    yn = B*x*np.sin(x**2 + y**2) + B*y*np.cos(x**2 + y**2)
    return (xn, yn)
```

动画始于周期为一的定点。它移动并跳转到另一个周期为一的稳定定点（滞后循环）。随后出现周期倍增和周期减半，在混沌中进出。

- 14.3 常微分方程由以下函数定义：

```
def xdot(X,t) :
    x , y = X[0] , X[1]
    dxdt , dydt = y , kappa - 0.6 * y - np.sin(x)
    return [dxdt , dydt]
```

参见图 13.5，将 \(\kappa\) 上下扫描。

- 14.4 观察到混沌轨道。必须采用非常小的步长。

### 第 15 章

- 15.1 在 1982–2000 年间，线性回归曲线的梯度为正，表明人均二氧化碳排放量随人均国内生产总值而增加。

- 15.2 11 次迭代后的稳态为 \([p_1, p_2, p_3] = [0.62 \quad 0.33 \quad 0.07]\)。

- 15.3 F 统计量为 3.295，p 值为 0.0188 < 0.05，意味着存在统计学显著差异（我们拒绝 H0）。我们有强有力的统计证据表明治疗对 NO 水平有影响，药物治疗导致平均浓度存在显著差异（我们接受 H1）。

- 15.4 平均而言，赌徒在 1850 次旋转后预计会损失一半的赌注资金。

### 21.3 第 3 节 解答

第 3 节练习的完整解答可在此处找到：

https://drstephenlynch.github.io/webpages/Solutions_Section_3.html.

### 第 16 章

- 16.1 神经元是阈值振荡器。随着输入电流 i 增加，稳定定点变为不稳定，并发生稳定极限环分叉，振幅增长至最大值，然后再缩小回零，此时稳定定点再次出现。在稳定极限环内部，存在一个不稳定的临界点。

- 16.2 两个极限环稳定，一个不稳定。如同练习 16.1 所述，读者可以制作动画，随着输入电流增加和减少。在这种情况下，存在从一个极限环到另一个极限环的分叉。

- 16.3 对于全加器，取 w1 = 0.8, w2 = 0.45 和 x1 = 1.5。有关更多信息，请参见本章引用的题为“振荡阈值逻辑”的论文。

- 16.4 耦合四个振荡器并设置：

```
# Input circuit.
def Input_1(t):
    return 1*(t>1000)-1*(t>1010)
def Input_2(t):
    return 1*(t>2020)-1*(t>2030)
```

### 第 17 章

- 17.1 XOR(0,0)= 9.357622968839299e-14, XOR(0,1)=0.9999999999999065, XOR(1,0)= 0.9999999999999065, XOR(1,1)= 9.357622968891759e-14。

- 17.2 在本练习中保持偏置不变，y = 0.28729904077761756, w13_new = 0.1521522763401024, w23_new = 0.10215227634010242, w11_new = 0.20020766275648338, w12_new = 0.15013942100503588, w21_new = 0.2502076627564834, w22_new = 0.3001394210050359

- 17.3 隐藏层只需要两个神经元。

- 17.4 将分叉图与图 17.7(b) 所示的稳定性图进行比较。请注意，不稳定区域可能是混沌的，也可能是周期大于一的周期区域。

### 第 18 章

- 18.1 编辑 Program_18b.py。

- 18.2 使用 numpy 库中的分段函数绘制 ReLU 和 leaky ReLU 函数。激活函数的导数用于反向传播算法。

- 18.3 当 Adam 学习率为 0.1 且应用 500 个 epoch 时，准确率几乎总是为 1。

- 18.4 阅读 Keras 网页并运行示例。

### 第 19 章

- 19.1 使用非基本记忆多次运行程序，你最终应当会发现伪稳态。

- 19.2 Lyapunov 函数为：

$V (a_1, a_2) = -\frac{1}{2} \left(7a_1^2 + 12a_1a_2 - 2a_2^2\right) - \frac{4}{\gamma \pi^2} \left(\log \left(\cos(\pi a_1 / 2)\right) + \log \left(\cos(\pi a_2 / 2)\right)\right).$

绘制不同 $\gamma$ 值的等高线图和曲面图。当 $\gamma = 0.5$ 时，存在两个局部极小值。你可以在 Spyder 中旋转曲面。

- 19.3 LSTM RNN 提供了极佳的近似。我在程序中使用了变量 $x$。

- 19.4 Google 股票价格数据可在此处找到（最后访问时间：2022 年 7 月）：

https://finance.yahoo.com/quote/GOOG/.

### 第 20 章

- 20.1 卷积数组为：

```
[[ 4.9  7.9  3.9  3.1  2. ]
[-0.5 -2.  -4.2 -2.4 -1.3]
[-0.3 -1.8 -1.9 -0.8 -0.4]
[ 0.8  1.6  3.   1.1  0.7]
[-0.9 -1.8 -0.5 -2.1 -0.6]]
```

- 20.2 可运行的交互式程序可在此处找到：

https://colab.research.google.com/github/tensorflow/tpu/blob/master/tools/colab/fashion_mnist.ipynb.

- 20.3 参见图 18.4 中的过拟合曲线。

- 20.4 问题中给出了 URL，Google 笔记本是交互式的，只需运行单元格即可。

## 索引

- A-Level 数学，62
- 激活函数
  - leaky ReLU, 260
  - ReLU, 259
  - sigmoid, 260
  - softmax, 288
  - tanh, 260
- Adam 优化器，257
- Adams-Bashforth 方法，187
- 可寻址内存，268
- AGC1，101
- AI，256
- Alan Turing，241
- Anaconda，21
- 方差分析，217
- AND 门，228
- 动画，37
- ANOVA，217
- API，255
- 应用程序编程接口，255
- 等差数列，63
- 数组，24
- 人工智能，256
- AS-Level 数学，46
- 神经元退化检测，235
- 异步更新，247, 268
- 自催化，99
- 轴突，224
- 婴儿计算机，234
- 反向传播，245
- 弹道传播，237
- Barnsley 蕨类植物，157
- 熊市，217
- Belousov-Zhabotinski 反应，99
- 分叉
  - 翻转，251
  - 折叠，251
  - Neimark-Sacker，251
- 分叉图
  - Duffing，148
  - Ikeda 映射，195
  - logistic 映射，85
  - 神经模块，252
- 二项式
  - 分布，52
  - 展开，49
- 双极，243
- Black-Scholes 模型，133
- 血细胞种群模型，92
- Boston 房价数据，247, 261
- 箱线图，212
- 盒计数，158
- 大脑
  - 图像，174
  - 肿瘤，174
- 牛市，217
- 微积分，29
- Canny 边缘检测器，170
- Cantor 分形，12
- Cantor 集
  - 多分形，161
- 二氧化碳排放，205
- 催化剂，104
- 上取整，6
- 质心，170
- 链式法则，66
- 混沌，83
  - 预测，273
- 混沌游戏，155





- 查普曼循环, 105
- ChatGPT, 294
- 化学动力学, 97
- 化学反应方程式, 95
- 氯银矿, 101
- Chua电路, 142
- CNN, 288
- Cobb-Douglas模型, 126
- 彩色图像, 169
- 共同离子效应, 101
- 向心收缩, 91
- 混淆矩阵, 122
- 控制台窗口, 21
- 续行, 8
- 卷积, 285
- 耦合振荡器, 144
- COVID-19, 87
- 临界点, 85
- 累积分布函数, 53
- 网络安全, 292

- 数据收集, 51
- 决策树
  - 分类, 119
  - 回归, 123
- 决策树, 119
- 定义 9
- delta, 希腊字母, 134
- 树突, 224
- 微分方程, 35, 97
- 微分, 49
- 有向图, 207
- 离散傅里叶变换, 192
- dpi (每英寸点数), 26
- 药物疗效, 108
- Duffing方程, 146
- Durbin-Watson检验, 206

- 离心收缩, 91
- 经济学, 125
- 编辑单元格, 35
- 编辑器窗口, 21
- 有效前沿, 131
- 工程, 139
- 流行病模型, 87

- 时代, 247
- AI伦理, 292
- 欧拉
  - 后向法, 186
  - 显式法, 178, 198
  - 隐式法, 186
- 扩张路径, 126

- 阶乘, 6
- 华氏温度转开尔文温度程序, 10
- 快速傅里叶变换, 192
- 可行域, 111
- fft, 192
- 斐波那契数列, 11
- 图像分辨率, 26
- 有限差法, 181
- Fitzhugh-Nagumo方程, 227
- 浮点运算, 10
- 向下取整, 6
- 流感模型, 88
- for循环, 11
- 力, 55, 73
- 傅里叶
  - 频谱, 192
  - 变换, 192
- 分形, 11, 154
  - 维数, 154
- 摩擦, 75
- 全加器, 237
- 函数, 63
- 基本记忆, 267

- gamma, 希腊字母, 134
- 等比级数, 63
- ggplot网格图, 140
- 基尼指数, 120
- GitHub, 41
- Google Colab, 41
- 希腊字母, 134
- 猜数字游戏, 18

- 半加器, 227
- 手工制作的模式, 282
- Hebb的学习假设, 268
- 直方图, 170, 212
- Hodgkin-Huxley模型, 224

- Holling-Tanner模型, 85
- Hopfield RNN
  - 连续, 270
  - 离散, 267
- html, 35
- 假设检验, 54, 71
- 滞后, 89, 148, 195
- JJ, 201
- 受阻, 141
- IDE, 21
- IDLE, 4
- if, elif, else, 11
- Ikeda映射, 194
- 图像处理, 167, 168
- 图像统计分析, 170
- 缩进, 8
- 不等式, 47
- 初值问题, 68
- 积分, 50
  - 分部积分, 67
  - 换元积分, 66
- 交互式图, 37
- 物联网 (IoT), 292
- 逆离散傅里叶变换, 192
- 鸢尾花数据集, 119
- 等成本线, 126
- 等长收缩, 91
- 等产量线, 126
- 雅各比矩阵, 85
- Jarque-Bera检验, 207
- JJ滞后, 201
- 约瑟夫森结 (JJ), 196
- Jupyter Notebook, 33
- k-means聚类, 115
- Keras, 261
- 内核, 33
- 运动学, 54
- Koch曲线, 14
- 多分形, 164
- Koch雪花, 154
- Koch正方形分形, 18
- 峰度, 206

- 锁存器, 231
- LaTeX, 26, 36
- 勒夏特列原理, 101
- 学习率, 246
- Levene检验, 212
- 极限环, 87
- 线性代数, 29
- 线性电路, 139
- 线性规划, 110
- 线性回归, 203, 257
- 列表, 7
- 逻辑映射函数, 9
- 长短期记忆, 273
- Lorenz系统, 283
- LSTM
  - 混沌预测, 273
  - 金融时间序列预测, 278
- Lyapunov函数
  - Hopfield网络, 271
- 猞猁-雪鞋兔, 87
- 机器学习, 247
- 宏观经济学, 125
- Mandelbrot集合, 162
- Markdown, 33
- 马尔可夫链, 207
  - 隐藏, 207
- 掩膜, 174
- 质量-弹簧系统, 144
- matplotlib, 25
- 矩阵, 29
- 均值-方差分析, 130
- 医学图像, 172
- 记忆RNN, 267
- 忆阻器, 141
- 微代码, 170
- 微观经济学, 125
- 混合基本记忆, 269
- MNIST数据集, 288
- 现代投资组合理论 (MPT), 130
- 矩, 73
- 蒙特卡洛模拟, 214
- 神经元Morris-Lecar模型, 237
- 多分形, 160, 168, 171

- 肌肉模型, 89
- 自然语言处理 (NLP), 293
- 新认知机, 286
- 神经网络, 241
- 神经动力学, 250
- 神经模块, 250
- 神经元, 224
- 牛顿方程, 198
- 牛顿-拉夫逊法, 69
- 非线性光学, 194
- 正态分布, 71, 210
- 笔记本, 33
- np-pad, 158
- 零假设, 54, 72
- 数值方法, 69, 177
- numpy, 23
- 目标函数, 111
- ODE, 35
  - 体内药物, 76
  - 质量-弹簧系统, 144
  - 种群模型, 68
- 缩进, 98
- Omnibus检验, 206
- OpenCV, 167
- 光纤, 195
- 过拟合, 261
- Overleaf, 36
- 臭氧生成, 105
- p值, 213
- Pandas, 107
- 参数方程, 67
- 摆, 147
  - 双摆, 149
- 辣椒图像, 169
- 周期强迫系统, 146
- 物理学, 191
- Pillow, 167
- 受阻滞后, 141
- 行星天体, 198
- 池化, 285
- 种群模型, 68, 81
- 功率谱, 200

- 预分配数组, 8
- 捕食者-猎物模型, 84
- 概率, 52
  - 密度函数, 71
  - 概率分布曲线, 210
  - 探测向量, 268
- 乘法法则, 66
- 产物, 96
- 抛体, 74
- 证明, 56
- 勾股数, 18
- 分位数-分位数图, 212
- 准周期, 251
- 商法则, 66
- randint, 18
- random模块, 18
- range, 7
- 树莓派, 293
- 反应物, 96
- 循环神经网络, 267
- 强化学习 (RL), 294
- 视网膜图像, 173
- 反向基本记忆, 269
- RGB值, 169
- RLC电路, 140
- RNN, 267
- 轮盘赌, 214
- 龙格-库塔法 (RK4), 179
- savefig, 26
- scikit-learn, 115
- scikit-image, 167
- 分割, 174
- 置位-复位触发器, 231
- SFR谐振器, 194
- 莎士比亚 (NLP), 294
- 夏普比率, 131
- 西尔宾斯基三角形, 15, 156
- 信号处理, 194
- 氯化银, 101
- 单纯形法, 112
- 单态, 105
- 偏度, 206
- SLIC算法, 174

- 切片, 24
- softmax, 288
- Solow-Swan模型, 128
- 溶解度曲线, 103
- 胞体, 224
- 自旋玻璃态, 269
- 伪稳态, 269
- 稳定性分析, 250
- 稳定性图, 250
- 稳定临界点, 85
- 停滞市场, 217
- 标准正态分布, 71
- 统计检验, 211
- 统计软件包, 205
- 稳态向量, 208
- 刚性系统, 105
- 学生t检验, 210
- 子图, 26
- 监督学习, 248
- SURds, 46
- suvat方程, 72
- sympy, 28
- 同步更新, 247, 269
- t分布, 210
- t检验, 210
- 泰勒级数, 28, 64, 178, 182
- 张量, 23
- TensorBoard, 290
- TensorFlow, 261
- theta, 希腊字母, 134
- 阈值电压, 224
- 旅行商问题, 270
- 树状分形, 14
- 三角学, 62
- 截断, 6
- 海龟, 11
- 海龟演示, 12
- 双神经元RNN, 271
- 取消停靠窗口, 21
- 单极, 242
- 不稳定临界点, 85
- 无监督学习, 115, 248
- 电子管振荡器, 234
- 向量, 23, 50
- 向量化, 25, 182, 188
- 3D向量, 68
- vega, 希腊字母, 134
- 文氏图, 52
- vollib, 136
- 波动方程, 184
- while循环, 11
- 字长, 18
- 异或门, 228, 259
- z分布, 71
- 从零开始的索引, 7

