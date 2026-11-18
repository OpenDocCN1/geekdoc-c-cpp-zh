

## 5 参考文献

- 1. T. R. Browning. Applying the design structure matrix to system decomposition and integration problems: A review and new directions. IEEE Transactions on Engineering Management, 48(3):292–306, August 2001.

- 2. T. R. Browning and S. D. Eppinger. Modeling impacts of process architecture on cost and schedule risk in product development. IEEE Transactions on Engineering Management, 49(4):428–442, November 2002.

- 3. F. Buschmann, R. Meunier, H. Rohnert, P. Sommerlad, and M. Stal. Pattern-Oriented Software Architecture. John Wiley and Sons, 1996.

- 4. S.-H. Cho and S. D. Eppinger. A simulation-based process model for managing complex design projects. IEEE Transactions on Engineering Management, 52(3):316–328, August 2005.

- 5. J. Dong, S. Yang, and K. Zhang. Visualizing design patterns in their applications and compositions. IEEE Trans. Softw. Eng., 33(7):433–453, July 2007.

- 6. E. Gamma, R. Helm, R. Johnson, and J. Vlissides. Design Patterns: Elements of Reusable Object-Oriented Software. Addison-Wesley, 1994.

- 7. OMG. Unified modeling language specification version 2.0, August 2005.

- 8. B. Ramesh and M. Jarke. Toward reference models for requirements traceability. IEEE Transactions on Software Engineering, 27(1):58–93, January 2001.

- 9. A. Shalloway, J. R. Trott. Design Patterns Explained: A New Perspective on Object-Oriented Design. Addison-Wesley, 2005.

## Measuring Strength of Coupling between Java Classes

Jonathan Lee¹, Shin-Jie Lee², Dong-Sheng Hung¹, Pei-Yuan Hung³, Ray Chin¹, Chia-Chih Wu¹

¹ Department of Computer Science and Information Engineering,
National Taiwan University, Taipei 10617, Taiwan
jlee@csie.ntu.edu.tw, keith.1025@gmail.com, ray40702@gmail.com,
sandy30716@gmail.com

² Computer and Network Center, National Cheng Kung University, Tainan 701, Taiwan
jielee@mail.ncku.edu.tw

³ Department of Computer Science and Information Engineering, National Central University,
Jhongli 32001, Taiwan
mikehong@selab.csie.ncu.edu.tw

**Abstract.** 松耦合设计原则旨在限制模块之间的交互作用，从而将变更局限在模块自身内部。它始终可以被视为软件维护方面良好设计质量的指标。为了维护软件系统中的源代码，识别类之间的耦合关系至关重要，并且始终有帮助。尽管已致力于开发模块间耦合强度的度量，但对 Java 类之间耦合强度的研究却很少。在这项工作中，我们基于 Hitz 和 Montazeri 提出的耦合框架的扩展，探讨了 Java 类之间的耦合关系。

**Keywords:** 耦合强度，Java 类

## 1 引言

大型软件系统演进的核心特征是：变更（这是添加新功能、适配新硬件和修复缺陷所必需的）会随着时间的推移而变得越来越困难，最终所有模块都会变成一大块代码。这种现象通常称为代码腐化 [1]。

如果代码比应有的程度更难更改，则称为代码腐化，这由三个关键响应体现：变更成本、完成变更的间隔时间以及更改后的软件质量。涉及修改大量模块的变更更有可能难以正确实现。

现代编程实践的一个关键原则是：遵循松耦合规则 [2][3][4]，即限制模块之间的交互作用，从而将变更局限在模块自身内部。尽管已致力于开发模块间耦合强度的度量 [5][6][7][8][9][10]，但对 Java 类之间耦合强度的研究却很少。

在这项工作中，我们通过扩展 Hitz 和 Montazeri 提出的耦合框架 [5]，探讨了 Java 类之间所有可能的耦合关系。

本文的其余部分组织如下：第 2 章回顾了 Hitz 和 Montazeri 的工作。第 3 章描述了扩展的度量。最后，在第 4 章中，我们总结了所提方法的贡献。

## 2 Hitz 和 Montazeri 的度量

Hitz 和 Montazeri 的度量 [5] 包含三个方面，用于衡量两个类之间的耦合强度：稳定性、访问类型和访问范围（参见表 1）。在两个类之间存在关系时，使用另一个类的类称为客户端类（CC，简称），被使用的类称为服务器类（SC，简称）。这三个方面描述如下：

- SC 的稳定性：该方面反映服务器类在其项目生命周期中被更改的频率。例如，稳定类包括 Java 中的 Integer 和 String 类，或任何外部库。不稳定类可以看作是开发者制作的任何类的集合。
- 访问类型：该方面反映 CC 访问 SC 的类型：CC 调用 SC 的方法，或 CC 调用 SC 的属性。
- 访问范围：该方面反映 SC 是作为局部变量、属性（实例变量）还是在代码块中被使用。

| Hitz 和 Montazeri 提出的耦合强度 | SC 稳定 | SC 不稳定 |
|---|---|---|
| | 访问接口 | 访问接口 | 访问实现 |
| SC 是 CC 的本地类 | | | |
| CC 是 SC 的通用聚合（SC 是 CC 的“独占”实例变量的类） | 1 | 3 | 5 |
| CC 的方法中使用了类型为 SC 的局部变量 | 1 | 2 | 4 |
| SC 是 CC 的超类 | 1 | 3 | 5 |
| SC 不是 CC 的本地类 | | | |
| SC 是 CC 的“共享”实例变量的类 | 1 | 3 | 5 |
| SC 是 CC 方法参数的类型 | 1 | 2 | 4 |
| CC 访问类 SC 的全局变量 | 1 | 3 | 5 |

## 3 扩展的 Hitz 和 Montazeri 度量

在该研究中，我们发现 Hitz 和 Montazeri 的度量无法涵盖现代编程语言演进过程中类之间的所有耦合关系类型。因此，我们对 Hitz 和 Montazeri 度量的框架提出了一些扩展。我们选择 Java（一种广为人知的面向对象编程语言）作为分析的目标编程语言。我们研究了 Java 规范，并尽可能多地列出了类关系类型的案例。我们枚举了 Java 类之间所有可能的耦合关系，并实现了一个 Java 代码解析器，以支持从 Java 源代码中自动提取这些关系。

在以下小节中，我们将讨论不稳定 SC 的所有缺失情况。稳定 SC 在本工作中不予讨论，因为这些类据称不会被更改。共有六项扩展：（1）SC 是 CC 的超类；（2）初始化块；（3）由 SC 类中非 CC 的方法返回的对象；（4）静态成员；（5）构造函数调用，以及（6）枚举常量。之后，我们将展示基于 Java 编程语言的 Hitz 和 Montazeri 度量的扩展版本。

### 3.1 扩展 1：SC 是 CC 的超类

在原始度量中，“SC 是 CC 的超类”被定义为“CC 使用其超类 SC 中的属性或调用其方法”。问题是，当 SC 是接口或抽象类时，存在需要实现的抽象方法。CC 需要做的是实现 SC 中的所有抽象方法。在这种关系中，如果 SC 随需求变更发生某些更改（例如签名更改），CC 必须更改相关代码以符合签名。显然，SC 和 CC 之间应该存在耦合。然而，在原始的 Hitz 和 Montazeri 度量中，未考虑实现方法的耦合关系。因此，我们将“访问接口”扩展为“调用/实现方法”。此扩展未改变 SC 是 CC 的超类这一事实，因此 SC 仍然是 CC 的本地对象。

表 2 中给出了一个简单案例。抽象类 SC 被 CC 扩展，CC 实现了 SC 中的方法“methodSC1”。但是，由于 CC 未调用 SC 的任何方法或使用 SC 的任何属性，Hitz 和 Montazeri 度量断言它们不相关。

| | SC 不稳定 |
|---|---|
| | 调用/实现方法（访问接口） |
| SC 是 CC 的本地类 | SC 是 CC 的超类 | abstract class SC { public abstract void methodSC1(); } class CC extends SC // realize method { public void methodSC1()[...] } |

