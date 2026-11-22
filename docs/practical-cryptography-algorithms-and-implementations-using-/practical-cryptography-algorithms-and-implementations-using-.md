# C++ 密码学算法与实现实用指南




致全能的真主，他赋予了我们与其他知识追求者分享知识的能力。

——编者

- **匿名通信网络：保护 Web 上的隐私**
  Kun Peng
  ISBN 978-1-4398-8157-6

- **在全球环境中进行网络渗透与间谍活动**
  Bruce Middleton
  ISBN 978-1-4822-0647-0

- **网络空间与网络安全**
  George Kostopoulos
  ISBN 978-1-4665-6133-1

- **云的开发与安全**
  Bhavani Thuraisingham
  ISBN 978-1-4398-6291-9

- **道德黑客与渗透测试指南**
  Rafay Baloch
  ISBN 978-1-4822-3161-8

- **个人健康信息去标识化指南**
  Khaled El Emam
  ISBN 978-1-4665-7906-4

- **工业间谍活动：开发反间谍计划**
  Daniel J. Benny
  ISBN 978-1-4665-6814-3

- **信息安全基础，第二版**
  Thomas R. Peltier
  ISBN 978-1-4398-1062-0

- **合规性信息安全策略开发：ISO/IEC 27001、NIST SP 800-53、HIPAA 标准、PCI DSS V2.0 和 AUP V5.0**
  Barry L. Williams
  ISBN 978-1-4665-8058-9

- **计算机相关犯罪调查，第二版**
  Peter Stephenson and Keith Gilbert
  ISBN 978-0-8493-1973-0

- **IT 服务外包中的风险与安全管理：本地、离岸和云**
  Frank Siempion
  ISBN 978-1-4398-7909-2

- **PRAGMATIC 安全度量：将元度量应用于信息安全**
  W. Krag Brotby and Gary Hinson
  ISBN 978-1-4398-4152-1

- **响应式安全：随时准备安全**
  Meng-Chew Kang
  ISBN 978-1-4665-8430-3

- **云与移动安全：从业者指南**
  Ian Lim, E. Coleman Cooldige, Paul Hourani
  ISBN 978-1-4398-5055-5

- **智能电网中的安全与隐私**
  由 Yang Xiao 编辑
  ISBN 978-1-4398-7783-8

- **面向服务架构的安全**
  Walter Willams
  ISBN 978-1-4665-8402-0

- **无隐匿安全：保密性、认证与完整性指南**
  J.J. Stapleton
  ISBN 978-1-4665-9214-8

- **数据匿名化全书：从规划到实施**
  Balaji Raghunathan
  ISBN 978-1-4398-7730-2

- **兼职 CISO：利用创新和智能方法最大化您的安全态势**
  Kerry Ann Anderson
  ISBN 978-1-4822-2007-0

- **HIPAA 隐私与安全合规实用指南，第二版**
  Rebecca Herold and Kevin Beaver
  ISBN 978-1-4398-5558-4

- **基于语义 Web 的安全数据来源与推断控制**
  Bhavani Thuraisingham, Tyre Cadenhead, Murat Kantarcioglu, and Valbhav Khadilkar
  ISBN 978-1-4665-8943-0

- **移动应用安全开发：如何使用 PHP 和 JavaScript 设计和编写安全移动应用**
  J. D. Glaser
  ISBN 978-1-4822-0903-7

# 前言

市面上有许多关于密码学的书籍。这些书籍大多只关注密码学的理论方面。一些包含密码学算法和实用编程代码的书籍，到本书编写时已过时。虽然密码学是一门经典学科，常有“陈旧即珍贵”之说，但近年来已发展出许多新技术和新算法。这些正是促使我们编写和编辑本书的主要原因。

事实上，作为终身学习者，我们不断在感兴趣的领域学习新需求。当我们作为正式注册的大学生完成本科和研究生学业时，我们感到需要一本不仅提供密码学理论和概念细节，还提供学生可以在自己的计算机上尝试的可执行编程代码的书籍。我们花了很长时间才决定编写这样一本兼具理论与实用代码的书。

虽然本书部分章节由不同国家的不同作者撰写，但我们编者在许多部分也作出了个人贡献。内容是密码学基础及其使用 C++ 编程语言的实用实现的均衡结合。




## 此书的用途

本书的主要目标不仅是描述最先进的密码学算法（以及经典方案），还要演示如何使用编程语言（即C++）来实现它们。如前所述，讨论密码学算法的书籍并未详细阐述实现问题。因此，理解与实现之间的差距在很大程度上仍未弥合。编写本书的动机是弥合这一差距，并以这样的方式服务于读者，使他们能够开发和实现自己设计的密码学算法。

## 此书不适用的情况

本书并非百科全书式的资源。它不适用于完全不相关领域的读者，例如具有艺术、商业、经济学或其他此类背景的读者。本书可能不包含每个提及的技术术语的含义和详细信息。虽然许多技术问题已详细阐述以便于理解，但可能需要一些关于计算机、网络、编程和计算机安全方面的知识。熟悉这些基本主题将使读者能够理解大部分材料。

## 目标读者

本书特别为本科生或研究生编写。它可以作为参考书，用于教授密码学、网络安全和其他安全相关课程。它也可以帮助在计算机和网络安全领域工作的专业人员和研究人员。此外，本书包含一些以教程风格编写的章节，使普通读者能够轻松掌握相关领域的一些理念。CRC Press网站提供了补充材料：http://www.crcpress.com/product/isbn/9781482228892。

我们希望本书对读者大有裨益。欢迎对本书任何部分提出批评、评论、建议、更正或更新。

## 致谢

我们非常感谢全能的真主赐予我们完成这项工作的时间。感谢为不同算法提供编程代码以及各种方案撰写说明的贡献者。我们向一直是我们工作不断灵感来源的妻子和家人表示诚挚的感谢。最后，我们还要感谢CRC Press接受了我们的项目提案。

## 关于编辑

![](img/648975ece79a6ebc960543c56941acb9_14_0.png)

Saiful Azad于2013年获得意大利帕多瓦大学（University of Padova）信息工程博士学位。他在孟加拉国伊斯兰技术大学（Islamic University of Technology, IUT）完成了计算机与信息技术学士学位，并在马来西亚国际伊斯兰大学（International Islamic University Malaysia, IIUM）获得了计算机与信息工程硕士学位。博士完成后，他加入美国国际大学-孟加拉国（American International University-Bangladesh, AIUB）计算机科学系，担任教职人员。他的水下声学网络工作始于博士项目期间，并仍是他主要的研究方向。Azad博士的兴趣还包括不同网络架构的通信协议设计与实现、QoS问题、网络安全以及仿真软件设计。他是DESERT水下模拟器的开发者之一。他还在国际同行评议期刊或会议上发表了30多篇科学论文。Azad博士还担任一些著名同行评议期刊和会议的审稿人。

![](img/648975ece79a6ebc960543c56941acb9_15_0.png)

Al-Sakib Khan Pathan于2009年获得韩国庆熙大学（Kyung Hee University）计算机工程博士学位（硕博连读）。他于2003年获得孟加拉国IUT的计算机科学与信息技术学士学位。他目前是IIUM计算机科学系的助理教授。直至2010年6月，他一直担任孟加拉国BRAC大学计算机科学与工程系的助理教授。担任此职之前，他曾在韩国庆熙大学的网络实验室担任研究员，直至2009年8月。Pathan博士的研究兴趣包括无线传感器网络、网络安全和电子服务技术。他曾获得多个奖项/最佳论文奖，并在这些领域有多篇出版物。他曾在众多国际会议/研讨会上担任主席、组织委员会成员和技术方案委员会成员，包括GLOBECOM、GreenCom、HPCS、ICA3PP、IWCMC、VTC、HPCC和IDCS。他因在IEEE GreenCom 2013会议中的角色而获得了IEEE杰出领导奖和感谢证书。他目前担任《International Journal of Communication Networks and Information Security》的领域编辑，《International Journal of Computational Science and Engineering, Inderscience》的编辑，《IASTED/ACTA Press International Journal of Computer Applications》的副编辑，多份顶级期刊特刊的客座编辑，以及12本书的编辑/作者。他的一本书曾两次入选英特尔公司（Intel Corporation）开发者推荐阅读名单，分别是2013年下半年和2014年上半年；另外三本书入选IEEE通信学会（IEEE ComSoc）2013年通信与信息系统安全最佳阅读材料；第五本书正在从英文版翻译成简体中文版。此外，他的两篇期刊论文和一篇会议论文入选IEEE通信学会2013年通信与信息系统安全最佳阅读主题下的不同类别。Pathan博士还担任众多知名期刊的审稿人。他是美国电气和电子工程师学会（IEEE）、IEEE ComSoc孟加拉国分会以及其他几个国际专业组织的高级会员。

## 贡献者

- **Sheikh Shaukat Abdullah**
  计算机科学系
  美国国际大学–孟加拉国 (AIUB)
  达卡，孟加拉国

- **Saad Andalib**
  计算机科学系
  美国国际大学–孟加拉国 (AIUB)
  达卡，孟加拉国

- **Giovanni Agosta**
  米兰理工大学
  米兰，意大利

- **Saiful Azad**
  计算机科学系
  美国国际大学–孟加拉国 (AIUB)
  达卡，孟加拉国

- **Tanveer Ahmed**
  达卡工程与技术大学 (DUET)
  加济布尔，孟加拉国

- **Alessandro Barenghi**
  米兰理工大学
  米兰，意大利

- **Aymen Boudguiga**
  ESME工程学院
  巴黎，法国

- **Saddam Hossain Mukta**
  计算机科学系
  美国国际大学–孟加拉国 (AIUB)
  达卡，孟加拉国

- **Mohamed Hamdi**
  Sup'Com
  El Ghazala技术园
  突尼斯阿里安娜

- **Al-Sakib Khan Pathan**
  计算机科学系
  信息与通信技术学院（学院）
  国际伊斯兰大学马来西亚分校 (IIUM)
  贡巴克，马来西亚

- **Bayzid Ashik Hossain**
  计算机科学系
  美国国际大学–孟加拉国 (AIUB)
  达卡，孟加拉国

- **Ezazul Islam**
  计算机科学系
  美国国际大学–孟加拉国 (AIUB)
  达卡，孟加拉国

- **Gerardo Pelosi**
  米兰理工大学
  米兰，意大利

- **Mohammad Abul Kashem**
  达卡工程与技术大学 (DUET)
  加济布尔，孟加拉国

- **Asif Ur Rahman**
  计算机科学系
  美国国际大学–孟加拉国 (AIUB)
  达卡，孟加拉国

- **Maryline Laurent**
  Telecom SudParis
  埃夫里，法国

- **Hafizur Rahman**
  计算机科学系
  美国国际大学–孟加拉国 (AIUB)
  达卡，孟加拉国

- **Saef Ullah Miah**
  计算机科学系
  美国国际大学–孟加拉国 (AIUB)
  达卡，孟加拉国

- **Michele Scandale**
  米兰理工大学
  米兰，意大利





**Nasrin Sultana**
计算机科学系
美国国际大学–孟加拉国 (AIUB)
孟加拉国达卡

**Marat Zhanikeev**
人工智能系
计算机科学与系统工程
九州工业大学
日本福冈

# 安全与密码学基础
AL-SAKIB KHAN PATHAN

## 目录

- 关键词 1
- 1.1 密码学在实践中的边界 7
- 1.2 密码学技术无法做到的事情 9

### 关键词

- 非对称
- 密码
- 密码学
- 密码学总论
- 密钥
- 明文
- 私有
- 公开
- 安全
- 对称

首先，本书的目的并非深入探讨密码学的历史，也非分析该技术在通信技术中首次出现的争论。相反，我们旨在澄清各种基本术语，以便对主题有清晰的理解。贯穿全书，我们将看到利用密码学技术的各种方法，并附带实用代码；然而，本章的意图是为其余内容奠定基础。

*密码学* 的正式定义可以以多种方式表述；然而，只要能概括所有相关含义，一个就足够了。

密码学基本上是一门运用数学逻辑来保障信息安全的科学（本章后面将给出正式定义以供快速参考）。它使某人能够安全地存储敏感信息，或通过不安全的网络安全地传输信息，以防止其被黑客攻击、冒充或篡改。密码学的历史始于古代，当时由秘密社团或战场上的军队使用。这种方法的必要性随时间而增加。在当前的信息时代，确实没有哪个时刻不需要信息安全，因此密码学在各种关键技术中屹立不倒。从军事到民用，或从政府到个人，信息安全都极其必要。因此，提出了多种算法，并使用各种硬件实现。密码学算法的基本思想是以一种方式混淆信息，使非法实体无法挖掘隐藏的信息。密码学算法还用于保护消息的完整性。

密码学领域中经常关联着各种术语/词语或一组词语。在此，让我们学习主要术语的基本定义，这些术语可能会在相关领域和本书中频繁使用。

**明文：** 这是发件人想要传输给接收者的信息。其同义词是 *清晰文本*。

**加密：** 加密是以一种方式对消息（或信息）进行编码的过程，使得窃听者或黑客无法读取，但授权方可以。在加密方案中，消息或信息（即明文）使用加密算法进行加密，将其转换为不可读的 *密文*。

**密文：** 密文（有时拼作 *密文*）是使用称为密码的算法对明文执行加密的结果。

**密码：** 密码（有时拼作 *密码*）是执行加密或解密的算法——一系列可以作为过程遵循的明确定义的步骤。较少见的术语是 *加密过程*。密码也称为 *密码学算法*。

**解密：** 这是对加密文本（即密文）进行解码并将其恢复为明文格式的过程。

**密码学密钥：** 通常，加密消息涉及一个密钥或一组密钥。合法方使用相同的密钥或一组相同的密钥来解密消息。密钥是一段信息（或参数），它决定密码学算法或密码的功能输出。有时，密钥仅指在通过公共介质传输明文之前对其进行扭曲（即生成密文）所需遵循的一些步骤或规则。

**流密码：** 流密码是一种加密文本（以生成密文）的方法，其中密码学密钥和算法被应用于数据流中的每个二进制数位，一次一位。这种方法在现代密码学中不常用。流密码的典型操作流程图如图 1.1 所示。

**分组密码：** 分组密码是一种加密文本（以生成密文）的方法，其中密码学密钥和算法一次作为一个组应用于一组数据（例如，64 个连续位），而不是一次一位。分组密码操作的示意图如图 1.2 所示。用虚线显示的反馈机制是可选的，但可用于增强该过程。更强的模式是密文反馈（CFB），它在加密之前将明文块与前一个密文块组合。

**密码学总论：** 密码学总论是数学的一般领域，如数论，以及支撑密码学和密码分析的公式和算法的应用。

**密码学：** 密码学和密码学总论常被用作同义词。然而，更好的理解是，密码学总论是一个涵盖术语，其下包含密码学

![](img/648975ece79a6ebc960543c56941acb9_24_0.png)

图 1.1 流密码的操作图。

![](img/648975ece79a6ebc960543c56941acb9_25_0.png)

和密码分析。密码学是信息安全的科学。密码学包括微点、将文字与图像合并以及在存储或传输过程中隐藏信息的其他方式等技术。在当今以计算机为中心的世界中，密码学大多数时候与将明文混淆为密文，然后再还原（即解密）相关联。从事该领域的个人被称为密码学家。

**密码分析：** 密码分析是指对密码、密文或密码系统（即秘密代码系统）的研究，其目的是发现这些系统中的弱点，从而允许从密文中检索明文，而不一定知道用于此的密钥或算法。这也称为破解密码、密文或密码系统。

**密码系统：** 这是 _密码系统_ 的缩写版本。密码系统是一对算法，它们接受一个密钥并将明文转换为密文，再转换回来。

**对称密码学：** 对称密码学（或对称密钥加密）是密码学的一类算法，用于明文加密和密文解密使用相同的密码学密钥。图 1.3 显示了对称密码学步骤的概述。对称密钥密码很有价值，因为

- 生成这些类型密码的强密钥成本相对较低。
- 就其提供的保护级别而言，密钥尺寸通常要小得多。
- 算法处理成本相对较低。

![](img/648975ece79a6ebc960543c56941acb9_26_0.png)

图 1.3 对称密码学的操作模型。

![](img/648975ece79a6ebc960543c56941acb9_26_1.png)

图 1.4 非对称密钥密码学或公钥密码学的操作模型。用户 X 的公钥和私钥在数学上相关联。

### 公钥密码学或非对称密码学：

公钥密码学（PKC），也称为非对称密码学，是指一种需要两个单独密钥的密码学算法，其中一个是秘密的（或私有的），另一个是公开的。尽管不同，这对密钥的两个部分在数学上相关联。图 1.4 展示了 PKC 操作的图示视图。

公钥密码学支持以下功能：

1. 加密和解密，允许两个通信方伪装他们互相发送的数据。发送方在通过通信介质（或类似介质）发送数据之前对其进行加密或混淆。接收方在接收到数据后对其进行解密或还原。





在传输过程中，加密数据不会被入侵者（或非法第三方）理解。

- 2. 不可否认性（稍后正式定义），可防止：
  - 数据发送者日后声称数据从未发送过。
  - 数据被篡改。

**数字签名：** 数字签名是一种电子签名，可用于验证消息发送者或文档签署者的身份，并可能确保已发送的消息或文档的原始内容未被更改。数字签名通常易于传输，无法被他人模仿，并且可以自动加盖时间戳。

**数字证书：** 数字签名与数字证书之间存在差异。数字证书提供了一种在电子交易中证明某人身份的手段。其功能可类比于护照或驾驶执照在面对面交互中的作用。例如，数字证书可以是一种电子“信用卡”，用于在通过网络进行商业或其他交易时确立某人的凭据。它由认证机构（CA）颁发。通常，此类卡片包含用户姓名、序列号、到期日期、证书持有者公钥的副本（用于加密消息和数字签名），以及（证书颁发机构的数字签名，以便接收者可以验证证书是真实的）。

**认证机构（CA）：** 根据上述定义可知，认证机构是网络中的一个机构，负责颁发和管理用于消息加密的安全凭据和公钥。

现在，让我们谈谈安全的一般方面和问题。安全实际上涵盖多个维度，是一个广泛的研究领域。信息安全基本上试图提供五种类型的功能：

- 1. 身份验证
- 2. 授权
- 3. 机密性或隐私性
- 4. 完整性
- 5. 不可否认性

## 1.1 实践中密码学的边界

大多数时候，密码学仅与信息的机密性（或隐私性）相关联。然而，除了授权之外，它还可以提供另外四种安全功能（即身份验证、机密性、完整性和不可否认性）。让我们现在看看这些术语在此语境下的含义，以讨论密码学通常具有或应当提供的功能。

### 身份验证

身份验证是指验证通过网络通信的实体身份的过程。如果没有身份验证，任何具有网络访问权限的用户都可以使用现成的工具伪造源自的互联网协议（IP）地址并冒充他人。因此，密码系统使用各种机制来验证信息的发送方和接收方。例如，用户可能需要输入其电子邮件账户的登录名和密码，这些账户会从服务器进行身份验证。

### 授权

授权是密码学无法提供的基本安全功能。授权是指授予或拒绝访问网络资源或服务的过程。换句话说，授权意味着对计算机网络中使用的任何资源进行访问控制。当今大多数计算机安全系统都基于两步机制。第一步是身份验证，第二步是授权或访问控制，它允许用户根据其身份访问各种资源。

身份验证与授权之间有明显区别。我们可以看到，只有经过身份验证的用户才能访问任何系统。同样，经过身份验证的人可能未获授权访问系统中的所有内容。与授权相比，身份验证是相对更强的安全方面，因为它位于授权之前。

示例情况可能如下：公司员工需要一个身份验证码来向网络服务器证明自身身份。服务器中可能有不同级别的员工，他们对保存在服务器中的资源拥有不同的访问权限。这里的所有员工都需要身份验证才能进入服务器，但每个人都获授权使用系统中可用的所有资源。如果某人获授权并访问受保护资源，则该人已正确向系统进行了身份验证。未获授权使用系统（或服务器资源）但非法获得访问权的人，可能使用了欺骗系统为其进行身份验证的技巧（服务器错误地接受了该身份验证）。无论如何，访问受保护材料都需要身份验证来覆盖身份验证。仅凭身份验证本身，可能不会对特定网络或系统资源关联 *授权*。

### 机密性或隐私性

这意味着只有获授权用户才能读取或使用机密信息的保障。如果没有机密性，任何具有网络访问权限的人都可以使用现成工具窃听网络流量并截获有价值的专有信息。如果无法保证隐私或机密性，外部人员或入侵者可能会窃取以明文存储的信息。因此，密码系统使用不同的技术和机制来确保信息机密性。当加密密钥用于明文以创建密文时，隐私性就被分配给了信息。

### 完整性

完整性是安全方面，用于确认信息的原始内容未被篡改或损坏。如果无法确保完整性，有人可能会篡改信息，或者信息可能会损坏，且这种篡改有时可能不被发现。这就是许多密码系统使用技术和机制来验证信息完整性的原因。例如，入侵者可能会秘密篡改文件，但更改文件的唯一数字指纹，导致其他用户通过将更改后的数字指纹与原始内容的数字指纹进行比较来检测篡改行为。

### 不可否认性

在信息通信中，需要保证一方不能虚假否认实际通信的某部分发生过。不可否认性确保各方对其发送的消息负责。如果无法确保不可否认性，某人可以进行通信，然后后来要么完全虚假否认该通信，要么声称它发生在不同的时间，甚至否认收到任何信息。因此，此方面确保参与任何通信事件的每个实体都承担责任。

现在问题是：如何确保不可否认性？要提供不可否认性，系统必须提供通信和交易的证据，这些证据应涉及各方的身份或凭据，以便无法反驳证据。例如，某人可能会否认发送电子邮件，但消息系统会添加时间戳，并使用消息发起者的数字签名对消息进行数字签名。由于消息包含时间戳和唯一签名，因此有强有力的证据来识别消息发起者以及消息的日期和时间。如果消息发起者后来否认发送该消息，虚假主张很容易被反驳。同样，为了为邮件接收者提供不可否认性，邮件系统可能会生成由接收者签名和日期的邮件回执。

## 1.2 密码技术无法做到的事情

密码技术无法解决所有安全问题。我们之前已经了解到，它们无法提供安全的授权方面——该过程基本上是系统或网络操作系统的任务。一般来说，基于密码学的安全系统在密码技术的能力和限制范围内正确使用时，可以提供足够的安全性。然而，这种技术仅为任何网络和信息提供了部分安全性。任何安全系统的整体强度取决于许多因素，例如技术的适用性、充足的安全程序和流程，以及人们使用程序、流程和技术的程度。总而言之



另一方面，安全性取决于整个安全系统中最薄弱环节的适当保护机制。

一家公司可能在其计算机和系统中安装了所有最好的加密技术；然而，如果有人（也许是入侵者或员工）可以轻易走进办公室并获取已作为明文副本打印出来的宝贵专有信息，所有这些保护努力都将崩溃。因此，人们不能简单地依赖基于加密的安全技术来克服安全系统中的其他弱点和缺陷。

例如，如果有人通过通信网络以密文形式传输宝贵信息以保护机密性，但将信息作为明文存储在发送方或接收方计算机上，这仍然是一个脆弱的情况。必须保护这些计算机，以确保信息实际上受到保护或保持机密，可能还要将信息保持加密格式——也许需要密码才能访问计算机或文件夹等。此外，整个网络必须有强大的防火墙，并将其保存在安全设施中。后者任务不属于密码学或加密技术。在构建安全系统时，我们必须考虑许多安全问题，这些问题通常取决于系统的要求和设置。

# 经典密码算法

SHEIKH SHAUGAT ABDULLAH AND SAIFUL AZAD

## 目录

- 关键词 ... 11
- 2.1 凯撒密码 ... 12
- 2.1.1 算法 ... 12
- 2.1.2 实现 ... 13
- 2.1.3 局限性 ... 15
- 2.2 单表代换密码 ... 15
- 2.2.1 算法 ... 15
- 2.2.2 实现 ... 16
- 2.2.3 局限性 ... 18
- 2.3 费尔菲尔密码 ... 19
- 2.3.1 算法 ... 19
- 2.3.2 实现 ... 20
- 2.3.3 局限性 ... 27
- 2.4 多表代换密码 ... 27
- 2.4.1 算法 ... 29
- 2.4.2 实现 ... 29
- 2.4.3 局限性 ... 33

## 关键词

- 凯撒密码
- 单表代换密码
- 费尔菲尔密码
- 多表代换密码

密码学的历史始于古代，当时它被秘密社团或战场上的军队所使用。

这种方法的必要性随着时间的推移而增加。在当前的信息时代，确实没有不需要信息安全（因而也不需要密码学）的时候。从军事到民用，或从政府到个人，信息安全都极其必要。因此，提出了多种算法，并使用各种硬件实现。在本章中，我们将讨论几种著名的经典加密技术。

## 2.1 凯撒密码

凯撒密码（或凯撒移位密码）是一种广为人知且最简单的加密技术，以尤利乌斯·凯撒命名，他在军事行动中使用过它。尤利乌斯·凯撒将明文中的每个字母替换为字母表中向后三位的字母。这是为保护消息而首次有记录地使用加密。因此，它变得非常重要，以至于有时仍被包含在更高级的加密技术中（例如，维吉尼埃密码）。

实际上，凯撒密码是一种替换密码，其中字母表中的每个字母都被该字母某个固定距离处的字母所替换（表 2.1）。当到达最后一个字母 Z 时，会循环回到开头。例如，向右移动三位（即，key = 3），A 将被替换为 D，B 将变为 E，以此类推。

### 2.1.1 算法

- 步骤 0：在数学上，将字母映射为数字（即，A = 1，B = 2，以此类推）。
- 步骤 1：选择一个介于 1 和 25 之间的整数密钥 K（即，英语中总共有 26 个字母）。
- 步骤 2：加密公式为“加 k mod 26”；即，原始字母 L 变为 (L + k)%26。
- 步骤 3：解密为“减 k mod 26”；即，加密字母 L 变为 (L - k)%26。

| A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| d | e | f | g | h | i | j | k | l | m | n | o | p | q | r | s | t | u | v | w | x | y | z | a | b | c |

### 2.1.2 实现

```cpp
#include <iostream>
#include <stdlib.h>
#include <string>
using namespace std;

char caesar(char c, int k) // 'c' holds the letter to be encrypted or decrypted and 'k' holds the key
{
    if (isalpha(c) && c != toupper(c))
    {
        c = toupper(c); // use upper to keep from having to use two separate for A..Z a..z
        c = (((c - 65) + k) % 26) + 65; // Encryption, (add k with c) mod 26
    }
    else
    {
        c = (((c - 65) - k + 26) % 26) + 65; // Decryption, (subtract k from c) mod 26
        c = tolower(c); // use lower to keep from having to use two separate for A..Z a..z
    }

    return c;
}

int main()
{
    string input, output;
    int choice = 0;

    while (choice != 2) {
        cout << endl << "Press 1: Encryption/Decryption; Press 2: quit: " << endl;
        try {
            cin >> choice;
            if (choice != 1 && choice != 2) throw "Incorrect Choice";
        }
        catch (const char* chc) {
            cerr << "INCORRECT CHOICE !!!" << endl;
            return 1;
        }

        if (choice == 1) {
            int key;
            try {
                cout << endl << "Choose key value (choose a number between 1 to 26) : ";
                cin >> key;
                cin.ignore();
                if (key < 1 || key > 26) throw "Incorrect key";
            }
            catch (const char* k) {
                cerr << "INCORRECT KEY VALUE CHOSEN !!!" << endl;
                return 1;
            }
        }

        try {
            cout << endl << "NOTE: Put LOWER CASE letters for encryption and" << endl;
            cout << "UPPER CASE letters for decryption" << endl;
            cout << endl << "Enter ciphertext (only alphabets) and press enter to continue : ";
            getline(cin, input);

            for (int i = 0; i < input.size(); i++) {
                if ((!input[i] >= 'a' && input[i] <= 'z') && (!input[i] >= 'A' && input[i] <= 'Z')) throw "Incorrect string";
            }
        }
        catch (const char* str) {
            cerr << "YOUR STRING MAY HAVE DIGITS OR SPECIAL SYMBOLS !!!" << endl;
            cerr << "PLEASE PUT ONLY ALPHABETS !!! " << endl;
            return 1;
        }

        for (unsigned int x = 0; x < input.length(); x++) {
            output += caesar(input[x], key); // calling the Caesar function where the actual encryption and decryption takes place
        }

        cout << output << endl;
        output.clear();
    }
}
```

### 2.1.3 局限性

在早期（直到九世纪），凯撒密码相当安全，因为尤利乌斯·凯撒的大多数敌人都是文盲。他们认为加密文本是用某种外语写的。然而，如今有几种技术可以破解凯撒密码。凯撒密码容易受到暴力攻击，因为如果明文是英文，它依赖于一个具有 25 个可能值的单一密钥。因此，通过尝试每个选项并检查哪个选项产生有意义的单词，可以找出密钥。一旦找到密钥，就可以准确地解密完整的密文。频率分析是破解凯撒密码的另一种方法，它比暴力破解更聪明、更快。我们将在本章后面了解更多关于频率分析的内容。

## 2.2 单表代换密码

另一种替换密码是单表代换密码，其中明文中的相同字母始终被密文中的相同字母替换。单词 *mono* 意为“一”，因此，每个字母与一个密文字母一一映射。表 2.2 给出了明文–密文字母映射的示例。在这里，明文中的 A 将被密文中的 q 替换，以此类推。与凯撒密码不同，这种技术为每个字母使用随机密钥（即，总共 26 个密钥）。因此，破解单个字母的代码不一定能解密整个加密文本，这使得单表代换密码能够抵御暴力攻击。

### 2.2.1 算法

- 步骤 0：通过将每个明文字母映射到不同的随机密文字母来生成明文–密文对。
- 步骤 1：要加密，对原始文本中的每个字母，用密文字母替换明文字母。
- 步骤 2：要解密，反转步骤 1 中的过程。

| A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| q | w | e | r | t | y | u | i | o | p | a | s | d | f | g | h | j | k | l | z | x | c | v | b | n | m |





### 2.2.2 实现

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <stdlib.h>
using namespace std;

typedef vector<char> CharVec;
CharVec Plain;
CharVec Cipher;
```

```cpp
void PutCharInVec()
{
cout << " Plain: " << endl;
for(int i = 0; i < 26; i++)
{
Plain.push_back(i+97); //Assigning the plain characters in Vector
}

for(int i = 0; i < 26; i++)
{
cout << Plain[i] << "\t" ;
}
cout << endl;
//Assigning the random characters in Vector to use as key
cout << " Cipher: " << endl;
bool exist;
int num;

for(int i = 0; i < 26; i++)
{
// Generating unique random numbers as keys
while (exist) {
exist = false;
num = rand() % 26 + 1;
for (vector<char>::iterator it = Cipher.begin(); it != Cipher.end(); it++) {
if ((*it) == num) {
exist = true;
break;
}
}
}
Cipher.push_back(((i + num) % 26) + 65);
}

for(int i = 0; i < 26; i++) {
cout << Cipher[i] << "\t" ;
}
cout << endl;
}
```

```cpp
char Monoalphabetic (char c)
{
//Encryption
if (c != toupper(c)) {
for (int i = 0; i < 26; i++) {
if (Plain[i] == c) {
return Cipher[i];
}
}
}
//Decryption
else {
for (int i = 0; i < 26; i++) {
if (Cipher[i] == c) {
return Plain[i];
}
}
}
return 0;
}

int main ()
{
string input, output;

PutCharInVec();
int choice = 0;
while (choice != 2) {
cout << endl << "Press 1: Encryption/Decryption; Press 2: quit: " ;

try {
cin >> choice;
cin.ignore();
if (choice != 1 && choice != 2) throw "Incorrect Choice";
}
catch (const char* chc) {
cerr << "INCORRECT CHOICE !!!!" << endl;
return 1;
}

if (choice == 1) {
try {
cout << endl << "NOTE: Put LOWER CASE letters for encryption and" << endl;
cout << "UPPER CASE letters for decryption" << endl;
cout << endl << "Enter ciphertext (only alphabets) and press enter to continue. ";
getline(cin, input);

for (int i = 0; i < input.size(); i++) {
if ( (!((input[i] >= 'a' && input[i] <= 'z')) && (!((input[i] >= 'A' && input[i] <= 'Z')))) throw "Incorrect string";
}
}
catch (const char* str) {
cerr << "YOUR STRING MAY HAVE DIGITS OR SPECIAL SYMBOLS !!!" << endl;
cerr << "PLEASE PUT ONLY ALPHABETS !!! " << endl;
return 1;
}

for(unsigned int x = 0; x < input.length(); x++) {
output += Monoalphabetic(input[x]);
cout << output << endl;
output.clear();
}

return 0;
}
}
```

### 2.2.3 局限性

尽管单表代换密码有其优势，但每个字母的随机密钥也有一些缺点。很难记住密钥中字母的顺序，因此，手动加密或解密文本需要花费大量时间和精力。

另一方面，单表代换密码容易受到频率分析攻击，因为它不改变相对字母频率。由于人类语言并非随机，因此在常规文本中不同字母的频率各不相同（例如，e 和 t 出现频率最高；the、and、a 和 an 非常常见）。可以使用统计分析器计算密文中每个字母的频率分布。然后，将分布结果与标准字母频率统计进行比较，以对可能的字母替换做出假设。有时需要回溯来确认这些假设。

为了提高单表代换密码的安全性，需要将多个密文字母与每个对应的明文字母进行映射。这种技术称为多表代换密码，将在本章后面部分进行描述。

## 2.3 Playfair 密码

如前一节所示，即使单表代换密码拥有大量密钥，也无法提供所需的安全性。为了提高安全性，一种方法是使用双字母代换密码，一次加密多个字母。Playfair 密码是最早的实用双字母代换密码。该技术由 Charles Wheatstone 于 1854 年发明。然而，它以他的朋友 Lord Playfair 的名字命名，后者推广了这种密码的使用。Playfair 密码在第二次布尔战争和第一次世界大战期间被英军大规模使用，二战期间也被澳大利亚军队用于战术目的。

Playfair 实际上加密的是双字母或字母对，而不是像简单代换密码（例如，凯撒密码）那样加密单个字母。对于英语而言，它相当于一个包含 25 × 25 = 625 个字符（即每个可能的字母对）的单表代换密码。因此，与简单的单表代换密码相比，安全性得到了显著提高。

### 2.3.1 算法

- 步骤 0：选择字符密钥。密钥的最大大小为 25，且只能是字母。
- 步骤 1：识别密钥中的重复字母，并将其计为一个。

表 2.3 密钥为 Simple 的 Playfair 矩阵示例

| S | I/J | M | P | L |
|---|---|---|---|---|
| E | A | B | C | D |
| F | G | H | K | N |
| O | Q | R | T | U |
| V | W | X | Y | Z |

步骤 2：使用密钥填充矩阵的首位来设置 5 × 5 矩阵。用其他字母填充矩阵的其余部分。I 和 J 将放在同一个单元格中，如表 2.3 所示。

步骤 3：识别明文中的重复字母，并将重复字母替换为 x（例如，killer 将变成 kilxer）。

步骤 4：明文按对进行加密，每次两个字母。如果明文字符数为奇数，则在末尾追加一个 x 使其变为偶数。

步骤 5：加密时：（1）如果两个字母都在同一行，则将每个字母替换为其右侧的字母（循环模式）。（2）如果两个字母都在同一列，则将每个字母替换为其下方的字母（循环模式）。（3）否则，每个字母由同一行但位于另一个字母所在列的字母替换。

步骤 6：解密时，分别逆转步骤 5、步骤 4 和最后的步骤 3 的过程。

### 2.3.2 实现

```cpp
#include <iostream>
#include <string>
#include <vector>
using namespace std;
class PlayFair
{
public:
PlayFair ();
~PlayFair () {}
void setKey (string k) {key = k;}
string getKey () {return key;}

string keyWithoutDuplicateAlphabet (string k);
string encrypt (string str);
string decrypt (string str);

void setMatrix ();
void showMatrix ();

int findRow (char ch);
int findCol (char ch);

char findLetter (int x_val, int y_val);

private:

char matrix[5][5];
string key;
};

PlayFair::PlayFair ()
{
// Initializing the playfair matrix
for (int i = 0; i < 5; i++)
for (int j = 0; j < 5; j++)
matrix[i][j] = 0;
}

string PlayFair::keyWithoutDuplicateAlphabet (string k)
{
string str_wo_dup;//string without duplicate alphabets

for (string::iterator it = k.begin(); it != k.end();
it++)
{
bool alphabet_exist = false;
for (string::iterator it1 = str_wo_dup.begin();
it1 != str_wo_dup.end(); it1++)
{
if (*it1 == *it)
{
alphabet_exist = true;
}
}
}
if (!alphabet_exist) {
str_wo_dup.push_back(*it);
}
}
return str_wo_dup;
}
```

```cpp
void PlayFair::setMatrix ()
{
string kwda = keyWithoutDuplicateAlphabet(getKey());
// Getting the key with unique characters
int i_val, j_val;
int count = 0;
// Populating the Playfair matrix with the key and other letters
for (int i = 0; i < 5; i++) {
for (int j = 0; j < 5; j++) {
if (count == kwda.length()) break;
else {
matrix[i][j] = toupper(kwda[(5 * i) + j]);
++count;
}
}
if (count == kwda.length()) break;
}

for (int i = 0; i < 26; i++) {
char ch = 65 + i;
bool alphabet_exist = false;
for (string::iterator it = kwda.begin();
it != kwda.end(); it++) {
if (ch == toupper(*it)) {
alphabet_exist = true;
}
}
}

if (ch == 'J') alphabet_exist = true;//since i and j both co-exist in the same cell, we'll only put i in the cell
bool exit = false;
if (!alphabet_exist) {
for (int i = 0; i < 5; i++) {
for (int j = 0; j < 5; j++) {
if (!isalpha(matrix[i][j])) {
matrix[i][j] = toupper(ch);
exit = true;
}
}
if (exit == true) break;
}
if (exit == true) break;
}
}
}
```

```cpp
void PlayFair::showMatrix()
{
for (int i = 0; i < 5; i++) {
for (int j = 0; j < 5; j++) {
if (matrix[i][j] != 'I') cout << matrix[i][j] << "\t";
else cout << "\tI/J" << "\t";
}
}
cout << endl;
}
cout << endl;
}
```

```cpp
int PlayFair::findRow (char ch)
{
//Finding the specific row for a character
if (ch == 'J') ch = 'I';
for (int i = 0; i < 5; i++) {
for (int j = 0; j < 5; j++) {
if (matrix[i][j] == toupper(ch)) {return i;}
}
}
return -1; //If not found
}
```

```cpp
int PlayFair::findCol (char ch)
{
//Finding the specific row for a character
if (ch == 'J') ch = 'I';
for (int i = 0; i < 5; i++) {
for (int j = 0; j < 5; j++) {
if (matrix[i][j] == toupper(ch)) {return j;}
}
}
return -1; //If not found
}
```





```cpp
string PlayFair::encrypt(string str)
{
    string output;
    //replace (by x) the repeating plaintext letters
    //that are in the same pair
    for (int i = 1; i < str.length(); i = i + 2) {
        if (str[i-1] == str[i]) {
            string temp1, temp2;
            for (int j = 0; j < i; j++) {
                temp1.push_back(str[j]);
            }
            for (int j = i; j < str.length(); j++) {
                temp2.push_back(str[j]);
            }
            str.clear();
            str = temp1 + 'x' + temp2;
        }
    }

    for (int i = 0; i < str.length(); i = i + 2) {
        //for the letter pair falls in the same row
        if (findRow(str[i]) == findRow(str[i+1])) {
            output.push_back(matrix[findRow(str[i])][(findCol(str[i]) + 1) % 5]);
            output.push_back(matrix[findRow(str[i + 1])][(findCol(str[i + 1]) + 1) % 5]);
        }
        //for the letter pair falls in the same column
        else if (findCol(str[i]) == findCol(str[i+1])) {
            output.push_back(matrix[(findRow(str[i]) + 1) % 5][findCol(str[i])]);
            output.push_back(matrix[(findRow(str[i + 1]) + 1) % 5][findCol(str[i + 1])]);
        }
        //for other cases
        else {
            output.push_back(matrix[findRow(str[i])][findCol(str[i + 1])]);
            output.push_back(matrix[findRow(str[i + 1])][findCol(str[i])]);
        }
    }

    if ((str.length() % 2) != 0) {
        output.push_back(toupper(str[str.length() - 1]));
    }

    return output;
}

string PlayFair::decrypt(string str)
{
    string output;

    for (int i = 0; i < str.length(); i = i + 2) {
        //for the letter pair falls in the same row
        //if (findRow(str[i]) == findRow(str[i+1])) {
        int y;
        if ((findCol(str[i]) - 1) > 0)
            y = (findCol(str[i]) - 1);
        else
            y = 4;
        output.push_back(matrix[findRow(str[i])][y]);
        if ((findCol(str[i + 1]) - 1) > 0)
            y = (findCol(str[i + 1]) - 1);
        else
            y = 4;
        output.push_back(matrix[findRow(str[i + 1])][y]);
        //for the letter pair falls in the same column
        else if (findCol(str[i]) == findCol(str[i+1])) {
            int x;
            if ((findRow(str[i]) - 1) > 0)
                x = (findRow(str[i]) - 1);
            else
                x = 4;
            output.push_back(matrix[x][findCol(str[i])]);
            if ((findRow(str[i + 1]) - 1) > 0)
                x = (findRow(str[i + 1]) - 1);
            else
                x = 4;
            output.push_back(matrix[x][findCol(str[i])]);
        }
        //for other cases
        else {
            output.push_back(matrix[findRow(str[i])][findCol(str[i + 1])]);
            output.push_back(matrix[findRow(str[i + 1])][findCol(str[i])]);
        }
    }

    //remove x from the string
    for (int i = 0; i < output.length(); i++) {
        if (output[i] == 'X') {
            output.erase(output.begin() + i);
        }
    }

    return output;
}

int main() {
    PlayFair pf;
    string key, input;
    // Input the key to generate Playfair matrix
    cout << "Put key value (put alphabets/words): " << endl;
    getline(cin, key);
    cout << key << endl;
    // Generating the Playfair matrix
    pf.setKey(key);
    pf.setMatrix();
    pf.showMatrix();
    // Input the data to encrypt or decrypt
    cout << "Put your text " << endl;
    getline(cin, input);
    cout << "Press 1: Encrypt | 2: Decrypt" << endl;
    int choice;
    cin >> choice;
    if (choice == 1)
        cout << pf.encrypt(input) << endl;
    else
        cout << pf.decrypt(input) << endl;
    return 0;
}
```

### 2.3.3 局限性

尽管 Playfair 破解起来相当复杂，但它仍然容易受到频率分析的攻击，因为它保留了一些明文结构。然而，在 Playfair 的情况下，频率分析将应用于 25*25 = 625 个可能的二元字母组合，而不是 25 个可能的单字母（即单表代换密码的情况）。因此，频率分析需要大量的密文才能生效。因此，利用区域、时间或消息上下文的知识来假设明文中的一些单词，有助于检索密钥，迄今这是破解这种密码最简单的方法。

## 2.4 多表代换密码

多表代换密码是一系列简单代换密码。它用变长方式替换明文中的每个字符。维吉尼尔密码是多表代换密码的一个特例。

1467 年，Leon Battista Alberti 引入的 Alberti 密码是第一种多表代换密码。通常，Alberti 使用一组混合的字母表进行加密，但该字母表并非固定。根据需要，他偶尔会切换到不同的字母表，包括大写字母或数字。

为了降低频率分析对密文的有效性，多表代换密码使用一组标准的凯撒密码。通常，多表代换密码将一个文本字符串（即一个单词）定义为密钥。在加密/解密过程中，该密钥会重复，直到达到明文/密文的长度。示例如表 2.4 所示。

如表所示，密钥序列会重复，直到达到明文的长度。现在，使用维吉尼尔表来找出密文，如表 2.5 所示。

表 2.4 密钥序列的多表代换加密示例

| 明文 | t | o | b | e | o | r | n | o | t | t | o | b | e | t | h | a | t | i | s | t | h | e |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 密钥 | r | u | n | r | u | n | r | u | n | r | u | n | r | u | n | r | u | n | r | u | n | r |
| 密文 | K | I | O | V | I | E | E | I | G | K | I | O | V | N | U | R | N | V | J | N | U | V |

### 表 2.5 维吉尼尔表（又称 Tabula Recta）

| A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A |
| C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B |
| D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C |
| E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D |
| F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E |
| G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F |
| H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G |
| I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H |
| J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I |
| K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J |
| L | M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K |
| M | N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L |
| N | O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M |
| O | P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N |
| P | Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O |
| Q | R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P |
| R | S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q |
| S | T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R |
| T | U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S |
| U | V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T |
| V | W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U |
| W | X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V |
| X | Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W |
| Y | Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X |
| Z | A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R | S | T | U | V | W | X | Y |

每个明文字母指示行的位置，每个关键字母指示列的位置。例如，$t$ 在字母表中是第 20 位，$r$ 在英文字母表中是第 18 位。因此，$t$ 被替换为维吉尼尔表中第 20 行第 18 列的字母，即 $K$。以此方式替换所有明文字母。如表所示，字母 $t$ 有时被加密为 $K$，有时被加密为 $G$，因为相应的密钥字母有时是 $r$，有时是 $n$。

在解密的情况下，使用类似的表格，但方式不同。首先，需要在第一行中找到关键字母。之后，我们需要向下追踪，直到找到密文字母。一旦发现，该行的第一列即为明文字母。





### 2.4.1 算法

- 步骤 0：选择一个多字母密钥。
- 步骤 1：加密时，密钥的第一个字母加密明文的第一个字母，密钥的第二个字母加密明文的第二个字母，以此类推。
- 步骤 2：当密钥的所有字母都用完后，从密钥的第一个字母重新开始。
- 步骤 3：解密过程是步骤 1 的逆过程。密钥中的字母数量决定了密码的周期。

### 2.4.2 实现

```cpp
#include <iostream>
#include <string>
#include <cmath>
using namespace std;

char vigenere_table[26][26] = {
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K',
    'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V',
    'W', 'X', 'Y', 'Z',
    'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L',
    'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W',
    'X', 'Y', 'Z', 'A',
    'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X',
    'Y', 'Z', 'A', 'B',
    'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N',
    'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y',
    'Z', 'A', 'B', 'C',
    'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O',
    'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z',
    'A', 'B', 'C', 'D',
    'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P',
    'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A',
    'B', 'C', 'D', 'E',
    'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q',
    'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B',
    'C', 'D', 'E', 'F',
    'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R',
    'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C',
    'D', 'E', 'F', 'G',
    'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S',
    'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C', 'D',
    'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O',
    'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K',
    'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V',
    'W', 'X', 'Y', 'Z', 'A', 'B', 'C', 'D', 'E', 'F', 'G',
    'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R',
    'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C',
    'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N',
    'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y',
    'Z', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J',
    'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U',
    'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C', 'D', 'E', 'F',
    'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q',
    'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B',
    'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X',
    'Y', 'Z', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I',
    'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T',
    'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C', 'D', 'E',
    'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P',
    'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A',
    'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L',
    'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W',
    'X', 'Y', 'Z', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H',
    'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S',
    'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C', 'D',
    'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O',
    'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z',
    'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K',
    'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V',
    'W', 'X', 'Y', 'Z', 'A', 'B', 'C', 'D', 'E', 'F', 'G',
    'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R',
    'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C',
    'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N',
    'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y',
    'Z', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J',
    'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U',
    'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C', 'D', 'E', 'F',
    'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q',
    'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B',
    'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M',
    'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X',
    'Y', 'Z', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I',
    'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T',
    'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C', 'D', 'E',
    'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P',
    'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A',
    'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L',
    'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W',
    'X', 'Y', 'Z', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H',
    'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S',
    'T', 'U', 'V', 'W', 'X', 'Y', 'Z', 'A', 'B', 'C', 'D',
    'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O',
    'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y'
};

void Encrypt(string in, string &out, string k) {
    int i = 0;
    for (string::iterator it = in.begin(); it != in.end(); it++) {
        if (*it != ' ') {
            int row = toupper(*it) - 'A';
            int column = toupper(k[i % k.length()]) - 'A';
            out += vigenere_table[row][column];
        } else {
            out += ' ';
        }
        i++;
    }
}

void Decrypt(string in, string &out, string k) {
    int i = 0;
    for (string::iterator it = in.begin(); it != in.end(); it++) {
        if (*it != ' ') {
            int column = toupper(k[i % k.length()]) - 'A';
            for (int row = 0; row < 26; row++) {
                if (vigenere_table[row][column] == *it) break;
            }
            out += 'A' + row;
        } else {
            out += ' ';
        }
        i++;
    }
}

int main() {
    string input, output, key;
    cout << "Put key value (put alphabets/words): ";
    getline(cin, key);
    int choice = 0;

    while (choice != 3) {
        cout << endl << "Press 1: Encryption, 2: Decryption, 3: quit: ";
        try {
            cin >> choice;
            cin.ignore();
            if (choice != 1 && choice != 2 && choice != 3)
                throw "Incorrect Choice";
        }
        catch (const char* chc) {
            cerr << "INCORRECT CHOICE !!!" << endl;
            return 1;
        }

        if (choice == 1 || choice == 2) {
            try {
                cout << endl << "Enter ciphertext (only alphabets) and press enter to continue: ";
                getline(cin, input);

                for (int i = 0; i < input.size(); i++) {
                    if (((input[i] >= 'a' && input[i] <= 'z')) &&
                        ((input[i] >= 'A' && input[i] <= 'Z')) &&
                        (!(input[i] == '\0')))
                        throw "Incorrect string";
                }
            }
            catch (const char* str) {
                cerr << "YOUR STRING MAY HAVE DIGITS OR SPECIAL SYMBOLS !!!" << endl;
                cerr << "PLEASE PUT ONLY ALPHABETS !!! " << endl;
                return 1;
            }

            if (choice == 1) {
                Encrypt(input, output, key);
                cout << endl << "Cipher text: " << output << endl;
            } else if (choice == 2) {
                input = output;
                output.clear();
                Decrypt(input, output, key);
                cout << endl << "Plain text: " << output << endl;
            }
        }
    }

    return 0;
}
```

### 2.4.3 局限性

尽管多表代换比简单代换密码更安全，但仍可通过分析周期来破解。在上述示例中，KOIV 在九个字母后重复，NU 在六个字母后重复。因此，这里假设周期为 3 是合理的，因为 3 是 6 和 9 的公约数。通过了解哪些字母使用了相同的密钥进行编码，频率分析在此再次适用。

# 转子机器

谢赫·沙乌加特·阿卜杜拉和赛富勒·阿扎德

## 目录

| 项目 | 页码 |
|---|---|
| 关键词 | 35 |
| 3.1 背景 | 36 |
| 3.2 基本概念 | 36 |
| 3.3 系统化 | 37 |
| 3.4 算法 | 37 |
| 3.5 实现 | 37 |
| 3.6 局限性 | 43 |
| 参考文献 | 43 |

## 关键词

- 恩尼格玛
- 多表代换密码
- 转子机器
- 流线密码

第一台机械加密设备于 1920 年推出，并命名为转子机器。转子机器最著名的例子是德国人发明的恩尼格玛；它在第二次世界大战期间被广泛使用。

转子机器的概念由多位发明家在大致相同时期独立研发。四位发明家曾被认为是其发明者：爱德华·赫本、阿维德·达姆、乌戈·科赫和阿瑟·舍尔比乌斯。然而，后来的发现表明，转子机器的首批发明者是两位荷兰海军军官，西奥·A·范·亨格尔和R.P.C·斯潘格勒，时间为1915年 [1]。

## 3.1 背景

在第 2 章讨论的经典密码算法中，采用了一种简单的代换技术，即使用秘密方案系统地替换明文。例如，单表代换密码用另一个字符/字母替换一个字符/字母。这种技术存在漏洞，因为简单的频率分析就能轻易找出明文。因此，提出了多表代换密码，其中单个字符可能被多个字母替换。然而，由于密文是手工计算的，只能使用少量不同的字母。使用多表代换的任何更复杂的方法都不切实际。转子机器的发明解决了这一局限性，它提供了一种使用大量字母的现实方法。

## 3.2 基本概念

转子机器有一个键盘和一系列转子，其中一个转子的输出引脚连接到另一个转子的输入。此外，转子是一种接线以执行一般代换的机械轮。因此，明文中每个字母的一般代换数量实际上取决于转子的数量。图 3.1 描绘了一个简单的转子机器。

![](img/648975ece79a6ebc960543c56941acb9_57_0.png)

图 3.1. 用于八字母字母表的三转子机器，在第一个转子旋转一位之前和之后。




例如，在三转子机器中，第一个转子可能将 $A \to E$ 替换，第二个转子可能将 $E \to K$ 替换，第三个转子可能将 $K \to Y$ 替换。因此，加密后，$A$ 将变成 $Y$。为了防止数据频率分析，某些转子在每次输出后会移位。在转子机加密中，若干转子的组合以及 $n$ 个转子的移位会产生 $26^n$ 种组合。大量的组合使得破解代码更加困难。

## 3.3 系统化

在单表代换算法中，创建一台执行简单替换的机器相对简单。然而，创建一台能够执行多表代换的机器则具有挑战性。在转子机的情况下，其思路是每次按键时改变机器的接线。接线放置在转子内部。按键后，转子通过齿轮旋转。因此，一次输出 $S$ 的按键，下次可能会生成 $A$。因此，每次按键都会发生一次新的替换。

## 3.4 算法

- 步骤 0：选择将使用多少个转子，并通过放置 26 个唯一的随机字符对来准备转子。
- 步骤 1：要加密，对于字母表中的每个字符，对于每个转子，按顺序从转子对中查找匹配项。每次加密后，相应地旋转转子。
- 步骤 2：要解密，应用步骤 1 的相同程序，但转子的顺序相反。

## 3.5 实现

```cpp
#include <iostream>
#include <queue>
#include <vector>
#include <cstdlib>
#include <string>
using namespace std;

typedef pair<int, int> Rotor_Pair;
class Enigma {
public:
    void create_rotor(vector <Rotor_Pair>& rtq);
    void show_rotor(vector <Rotor_Pair>& rtq);
    void manage_rotors();
    void encrypt();
    void decrypt();
    char transpos_en(char ch);
    char transpos_de(char ch);
    void display_rotors();

private:
    vector<Rotor_Pair> first_rotor;
    vector<Rotor_Pair> second_rotor;
    vector<Rotor_Pair> third_rotor;
    vector< vector <Rotor_Pair>> all_rotors;
    int count;
};

void Enigma::create_rotor(vector <Rotor_Pair>& rtq)
{
    vector<int> temp_q;

    int current = rand() % 26 + 1;
    int num = rand() % 26 + 1;

    rtq.push_back(make_pair(current, num));
    temp_q.push_back(num);

    for (int i = 0; i < 25; i++) {
        current = current % 26 + 1;
        bool exist = true;

        // Selecting unique random pairs for each of the rotors
        while (exist) {
            exist = false;
            num = rand() % 26 + 1;
            for (vector<int>::iterator it = temp_q.begin(); it != temp_q.end(); it++) {
                if ((*it) == num) {
                    exist = true;
                    break;
                }
            }
        }
        temp_q.push_back(num);
        Rotor_Pair rp = make_pair(current, num);
        rtq.push_back(rp);
    }
}

void Enigma::show_rotor(vector <Rotor_Pair>& rtq)
{
    vector<Rotor_Pair> temp_q;
    temp_q = rtq;
    cout << endl;
    for (unsigned int i = 0; i < 26; i++) {
        Rotor_Pair rp = rtq[i];
        cout << rp.first << "\t" << rp.second << endl;
    }
}

void Enigma::manage_rotors()
{
    count = 0;
    srand(5);
    create_rotor(first_rotor); // Creating the first rotor
    all_rotors.push_back(first_rotor); // Assign the first rotor
    create_rotor(second_rotor); // Creating the second rotor
    all_rotors.push_back(second_rotor); // Assign the second rotor
    create_rotor(third_rotor); // Creating the third rotor
    all_rotors.push_back(third_rotor); // Assign the third rotor
}

void Enigma::display_rotors()
{
    for (vector < vector <Rotor_Pair> >::iterator it = all_rotors.begin(); it != all_rotors.end(); it++) {
        show_rotor(*it);
    }
}

char Enigma::transpos_en(char ch)
{
    count++;
    ch = toupper(ch);
    int pos = ch - 65 + 1; // Converting ASCII to decimal
    int index = 0;
    // Finding the specific position for each of the character
    for (vector <Rotor_Pair>::iterator it = first_rotor.begin(); it != first_rotor.end(); it++) {
        if ((*it).second == pos) break;
        else index++;
    }
    // Rotating the first rotor
    Rotor_Pair trp = first_rotor.front();
    first_rotor.erase(first_rotor.begin());
    first_rotor.push_back(trp);
    pos = (second_rotor[index]).first;
    index = 0;
    // Finding the specific position for each of the character
    for (vector <Rotor_Pair>::iterator it = second_rotor.begin(); it != second_rotor.end(); it++) {
        if ((*it).second == pos) break;
        else index++;
    }
    // Rotating the second rotor
    if (count % 26 == 0) {
        Rotor_Pair trp = second_rotor.front();
        second_rotor.erase(second_rotor.begin());
        second_rotor.push_back(trp);
    }
    pos = (third_rotor[index]).first;
    index = 0;
    // Finding the specific position for each of the character
    for (vector <Rotor_Pair>::iterator it = third_rotor.begin(); it != third_rotor.end(); it++) {
        if ((*it).second == pos) break;
        else index++;
    }
    // Rotating the third rotor
    if (count % 676 == 0) {
        Rotor_Pair trp = third_rotor.front();
        third_rotor.erase(third_rotor.begin());
        third_rotor.push_back(trp);
    }
    ch = pos - 1 + 65; // Converting Decimal to ASCII
    return tolower(ch);
}

void Enigma::encrypt()
{
    // Input the data to encrypt
    cout << "Put a text to encrypt" << endl;
    string input, output;
    getline(cin, input);
    // For each input character, call "transpos_en" function if found in alphabet set
    for (string::iterator it = input.begin(); it != input.end(); it++) {
        if (isalpha(*it))
            output += transpos_en(*it);
        else output += 32;
    }
    cout << output << endl;
}

char Enigma::transpos_de(char ch)
{
    count++;
    ch = toupper(ch);
    int pos = ch - 65 + 1; // Converting ASCII to Decimal
    int index = 0;
    // Finding the specific position for each of the character
    for (vector <Rotor_Pair>::iterator it = third_rotor.begin(); it != third_rotor.end(); it++) {
        if ((*it).first == pos) break;
        else index++;
    }
    // Rotating the third rotor
    if (count % 676 == 0) {
        Rotor_Pair trp = third_rotor.front();
        third_rotor.erase(third_rotor.begin());
        third_rotor.push_back(trp);
    }

    pos = (second_rotor[index]).second;
    index = 0;
    // Finding the specific position for each of the character
    for (vector <Rotor_Pair>::iterator it = second_rotor.begin(); it != second_rotor.end(); it++) {
        if ((*it).first == pos) break;
        else index++;
    }

    // Rotating the second rotor
    if (count % 26 == 0) {
        Rotor_Pair trp = second_rotor.front();
        second_rotor.erase(second_rotor.begin());
        second_rotor.push_back(trp);
    }

    pos = (first_rotor[index]).second;
    index = 0;
    // Finding the specific position for each of the character
    for (vector <Rotor_Pair>::iterator it = first_rotor.begin(); it != first_rotor.end(); it++) {
        if ((*it).first == pos) break;
        else index++;
    }

    // Rotating the first rotor
    Rotor_Pair trp = first_rotor.front();
    first_rotor.erase(first_rotor.begin());
    first_rotor.push_back(trp);

    ch = pos - 1 + 65; // Converting Decimal to ASCII
    return tolower(ch);
}

void Enigma::decrypt()
{
    // Input the data to decrypt
    cout << "Put a text to decrypt" << endl;
    string input, output;
    getline(cin, input);
    // Initializing the rotor settings
    int count = 0;
    for (vector < vector <Rotor_Pair> >::iterator p = all_rotors.begin(); p != all_rotors.end(); p++) {
        if (count == 0) first_rotor = *p;
        else if (count == 1) second_rotor = *p;
        else third_rotor = *p;
        count++;
    }

    display_rotors(); // Showing the rotor pairs
    // For each input character, call "transpos_de" function if found in alphabet set
    for (string::iterator it = input.begin(); it != input.end(); it++) {
        if (isalpha(*it))
            output += transpos_de(*it);
        else
            output += 32;
    }
    cout << output << endl;
}

int main()
{
    Enigma enigma;
    enigma.manage_rotors(); // Creating the rotors and populate them with character pairs
    enigma.display_rotors(); // Show the rotor pairs
    enigma.encrypt(); // Encryption
    enigma.decrypt(); // Decryption
    return 0;
}
```

## 3.6 局限性

如果正确且安全地使用，转子机所采用的技术非常强大。然而，二战期间，盟军破解了使用转子机 Enigma 加密的德国消息。有说法称，由于这次密码分析，二战缩短了 2 年。波兰数学家兼密码学家 Marian Rejewski 使用一个相当小的可能初始排列范围，能够找到可能的消息密钥。他所假设，后来被证实为真的是，大多数时候德国操作员会选择非常简单的消息密钥，例如 AAA、XYZ 或 ABC。因此，他预期如果列出所有可能的消息密钥，许多简单的密钥会出现。然后可以使用该列表来找到密钥。当他在很短的时间内破解了大量密文时，他的技术被证明是正确的。

## 参考文献

- 1. Karl de Leeuw. 转子机的荷兰发明，1915–1923 年。Cryptologia, 27(1), 73–94, 2003。




# 4 分组密码

TANVEER AHMED, MOHAMMAD ABUL KASHEM, AND SAIFUL AZAD

## 目录

- 关键词 45
- 4.1 分组密码原理 46
- 4.2 Feistel 分组结构 46
- 4.3 分组密码模式 49
- 4.3.1 电子密码本 (ECB) 模式 49
- 4.3.2 密码分组链接 (CBC) 50
- 4.3.3 密码反馈 (CFB) 模式 50
- 4.3.4 输出反馈 (OFB) 模式 53
- 4.3.5 计数器 (CTR) 模式 53
- 参考文献 55

## 关键词

- 分组密码
- 密码分组链接
- 密码反馈
- 计数器
- 电子密码本
- Feistel 密码
- 输出反馈

流密码是一种按字符加密/解密数据流的密码，即一次一个字符。第 3 章讨论的所有密码都是流密码。另一方面，分组密码加密/解密一个由 n 个字符组成的块，并生成长度相似的输出。数据加密标准 (DES)、高级加密标准 (AES) 等都是分组密码的示例。当前使用的大多数基于对称密钥的分组密码算法都基于一种称为 Feistel 分组密码 [1] 的结构。值得注意的是，尽管该结构是在几年前提出的，但它仍被许多当前运行的重要对称分组密码所使用。一般来说，分组密码算法比流密码算法提供更高的安全性。在本章中，我们将详细讨论分组密码算法和 Feistel 分组密码背后的基本原理。

## 4.1 分组密码原理

为了增强对称密钥算法的安全性，Claude Shannon 引入了两个原则：混淆和扩散 [2]。他主张设计任何安全的密码系统都应遵循这些原则。详细内容如下：

- **混淆：** Shannon 表示，混淆使密钥与密文之间的关系尽可能复杂。实际上，密钥中的每个字符都会影响密文块中的每一个其他字符。需要以这种方式削弱这种联系，即即使攻击者对密文的统计特性有所了解，也可能无法推导出密钥。如果密文中的每个字符都依赖于密钥的多个部分，就可以实现良好的混淆。对于任何攻击者，这种依赖必须看起来是随机的。这可以通过在算法中利用复杂的替换技术来实现。

- **扩散：** 这指的是明文的统计特性被耗散到密文的长程统计特性中的属性 [3]。与混淆不同，扩散将单个明文字符的影响分散到许多密文字符上，换句话说，每个密文字符都受到许多密文字符的影响。在二进制分组密码中，算法必须通过置换的组合来设计，随后应用一个函数。二进制块会被反复置换，然后对该置换后的块应用一个函数。

## 4.2 Feistel 分组结构

在图 4.1 中，描绘了 Feistel 分组结构。如从图中所见，长度为 _n_ 位的明文和密钥 _K_ 作为输入传递给该结构。

![](img/648975ece79a6ebc960543c56941acb9_68_0.png)

图 4.1 Feistel 网络的加密和解密。

这个 n 位明文块随后被分为两半，$LE_0$ 和 $RE_0$，即 $LE_0 = RE_0 = n/2$。这两个数据块半部分经过 r 轮处理。在每一轮中，使用一个单独的密钥 $K_i$，该密钥通常从 $K$ 派生。所有从 $K$ 派生的子密钥彼此不同，即 $K_i \neq K_j$。第 $i$ 轮从前一轮 $i-1$ 接收两个输入，$LE_{i-1}$ 和 $RE_{i-1}$。每一轮都包含替换和置换操作。通过将块的左半部分与轮函数 $F$ 的输出进行 XOR 运算来执行替换。每个 F 将右半块和子密钥 $K_i$ 作为输入，并生成相同大小的输出。这些活动可以用以下表达式表示：

```
LE_i = RE_{i-1}
RE_i = LE_{i-1} \oplus F(RE_{i-1}, K_i)
```

在替换之后，互换两半以实现置换。在最后一轮之后，将两半组合以生成密文块。在解密的情况下，遵循类似的程序，但顺序相反，即，

```
RE_{i-1} = LE_i
LE_{i-1} = RE_i \oplus F(RE_{i-1}, K_i) = RE_i \oplus F(LE_i, K_i)
```

Feistel 网络的强度取决于以下参数的选择：

- **块大小：** 块越大，安全性越高。但是，更大的块大小会降低加密/解密技术的速度。因此，在选择块大小时会考虑合理的权衡。
- **密钥大小：** 与块大小一样，越大越好。同样，更大的密钥可能会增加处理时间，从而降低加密/解密速度。
- **轮数：** 一般来说，单轮不足以保证所需的安全级别。但是，多轮可以提供越来越高的安全性。
- **子密钥生成算法：** 为了获得更高的安全性，子密钥生成算法也起着重要作用。复杂的算法会使密码分析变得困难。所有子密钥必须以这样的方式生成，使它们对暴力攻击具有更强的抵抗力和更大的混淆。
- **轮函数：** 同样，更复杂的轮函数会使密码分析变得困难，从而提高安全性。

## 4.3 分组密码模式

如果消息的大小大于所考虑的块大小怎么办？为了解决这个问题，美国国家标准与技术研究院 (NIST) 已定义了五种分组密码模式。下面简要描述了所有这些操作模式。

### 4.3.1 电子密码本 (ECB) 模式

这是最简单的操作模式。在此模式下，明文被分为 n 位的块，每个块使用相同的密钥单独加密/解密。如图 4.2 所示。明文被分为 m 个不同的块，即 P1、P2、P3、...、Pm。加密后，它生成 m 个密文块，即 C1、C2、C3、...、Cm。ECB 的加密和解密定义如下：

加密：

\( C_i = E_K(P_i) \)

解密：

\( P_i = D_K(C_i) = E_K^{-1}(E_K(P_i)) \)

在此方案中，由于所有块彼此独立，因此不会遭受传播错误。这种方法存在几个问题，在单块情况下不存在。如果明文块包含两个相同的 n 位块，则相应的

![](img/648975ece79a6ebc960543c56941acb9_70_0.png)

图 4.2 电子密码本 (ECB) 模式。

密文块也将相同。这些规律性为密码分析人员提供了足够的线索来破解消息。

### 4.3.2 密码分组链接 (CBC)

为了克服 ECB 的缺陷，IBM 于 1976 年发明了 CBC 模式。在此模式下，明文的每个块都与前一个密文块进行 XOR 运算。因此，明文中的相同块不会生成相同的密文块。由于解密依赖于前一个块，块中的单个比特错误会导致失败。由于第一个明文块没有前一个密文块，因此将固定初始化向量 (IV) 与此块进行 XOR 运算。IV 不是秘密的，接收者必须知道它。为了使每条消息都唯一，可以为每个明文使用不同的 IV，并且必须以恶意用户无法对其产生影响的方式生成它。CBC 的加密/解密可以表示如下：

加密：

```
C₁ = Eₖ(P₁ ⊕ IV)
Cᵢ = Eₖ(Pᵢ ⊕ Cᵢ₋₁), where i ≥ 2
```

解密：

```
P₁ = Eₖ⁻¹(C₁ ⊕ IV)
Pᵢ = Eₖ⁻¹(Cᵢ ⊕ Cᵢ₋₁), where i ≥ 2
```

图 4.3 说明了 CBC 方案。CBC 也存在几个问题。例如，如果有人故意以可预测的方式更改 IV 中的比特，则接收到的 P₁ 值的相应比特可以被更改。

### 4.3.3 密码反馈 (CFB) 模式

之前讨论的所有模式都需要固定的数据块。如果没有足够的比特来填充块，则会附加填充比特以使其达到所需的大小。与 ECB 和 CBC 不同，CFB



![](img/648975ece79a6ebc960543c56941acb9_72_0.png)

图 4.3 密码块链（CBC）模式。

该模式是一种流密码。流密码的一个理想属性是它生成的密文长度与明文相同。与CBC一样，CFB要求一个IV作为初始输入块，长度为n位。它还需要一个整数值，用s表示，被假设为传输单位。图4.4说明了CFB方案。如图所示，第一个输入块是IV，对其执行前向密码操作以生成第一个输出块。保留s个最高有效位，其余n – s位被丢弃。然后，s位与第一个s位明文段进行异或运算，生成第一个s位密文段。为了生成第二个输入块，IV循环左移s位，并将最近生成的密文段放在最低有效的s位中。此过程持续进行，直到所有明文段生成相应的密文段。

![](img/648975ece79a6ebc960543c56941acb9_73_0.png)

解密使用与加密类似的方案，区别在于接收到的密文段与加密函数的输出块进行异或运算。注意，没有使用解密函数来解密密文，而是使用加密函数。所有操作可以如下表示：

### 加密：

```
$$C_1 = E_K(IV) \oplus P_1$$
$$C_i = E_K(C_{i-1}) \oplus P_i, where i \ge 2$$
```

### 解密：

```
$$P_1 = E_K(IV) \oplus C_1$$
$$P_i = E_K(C_{i-1}) \oplus C_i, where i \ge 2$$
```

CFB遭受错误传播，因为所有密文段相互关联。

### 4.3.4 输出反馈（OFB）模式

OFB模式在结构上与CFB相似。与CFB一样，第一个输入块需要IV，然后用密钥对其加密以生成n位的输出块。与CFB不同，密文段不会反馈到下一个输入块。相反，加密函数的输出会反馈到下一个输入块。在第一个输入块中，加密函数需要IV和一个密钥来生成输出块。除了最高有效的s位外，所有位都被丢弃。这些位被反馈到下一个输入块。这些s位也与明文进行异或运算，生成s位的密文段。为了生成第二个输入块，IV循环左移s位，并将最低有效的s位替换为从前一个输出块接收到的s位。OFB模式如图4.5所示。在解密情况下，不需要密文段，与CFB不同。加密/解密操作可以表示如下：

加密：

s₁ = Eₖ(IV) and C₁ = (s₁ ⊕ P₁)

sᵢ = Eₖ(sᵢ₋₁) and Cᵢ = (sᵢ ⊕ Pᵢ), where i ≥ 2

解密：

s₁ = Eₖ(IV) and P₁ = (s₁ ⊕ C₁)

sᵢ = Eₖ(sᵢ₋₁) and Pᵢ = (sᵢ ⊕ Cᵢ), where i ≥ 2

由于所有密文段相互独立，该模式比CFB更容易受到消息流修改攻击。

### 4.3.5 计数器（CTR）模式

在这种模式下，使用一个与明文块相等的计数器来生成输出块。如果存在一系列明文块，在这种情况下，

![](img/648975ece79a6ebc960543c56941acb9_75_0.png)
![](img/648975ece79a6ebc960543c56941acb9_75_1.png)

图 4.5 输出反馈（OFB）模式。

使用一系列计数器。每个计数器彼此不同。通常，计数器初始化为某个值，然后对于每个后续块递增1。每个块接收一个计数器和一个密钥，并生成一个输出块。生成的输出块与相应的明文块进行异或运算以生成密文块。加密/解密方案可以如下表示：

### 加密：

```
$$C_i = E_K(CTR) \oplus P_i$$
```

### 解密：

```
$$P_i = E_K(CTR) \oplus C_i$$
```

这种技术的一个显著优势是，与CFB和OFB模式不同，CTR加密和CTR解密都

![](img/648975ece79a6ebc960543c56941acb9_76_0.png)

图 4.6 计数器（CTR）模式。

可以并行化，因为第二个加密可以在第一个加密完成之前开始。此外，如果需要，任何特定的密文块/明文块都可以独立恢复，只要可以确定相应的计数器块。图4.6说明了CTR模式。

## 参考文献

- 1. H. Feistel. 密码学与计算机隐私. Scientific American, 1973年5月。
- 2. C. Shannon. 保密系统的通信理论. Bell Systems Technical Journal, 第4期, 1949。
- 3. W. Stallings. 密码学与网络安全，第4版. Pearson, 印度, 2006。

# 数据加密标准

EZAZUL ISLAM AND SAIFUL AZAD

## 目录

- 关键词 58
- 5.1 原始操作 58
- 5.1.1 加密/解密操作 59
- 5.1.2 子密钥生成操作 64
- 5.2 基本结构 67
- 5.3 DES加密算法 68
- 5.4 DES解密算法 69
- 5.5 实现 69
- 5.5.1 C++库头文件 69
- 5.5.2 DES类 70
- 5.5.3 介绍DES类的成员变量 71
- 5.5.4 介绍DES类的成员函数 72
- 5.5.5 Keygen() 函数 72
- 5.5.6 PermChoice1() 函数 73
- 5.5.7 Split_Key() 函数 74
- 5.5.8 PermChoice2() 函数 75
- 5.5.9 Encrypt(char *) 函数 77
- 5.5.10 IP() 函数 81
- 5.5.11 Expansion() 函数 82
- 5.5.12 xor_one(int round) 函数 83
- 5.5.13 Substitution() 函数 83
- 5.5.14 Permutation() 函数 86
- 5.5.15 xor_two() 函数 87
- 5.5.16 Decrypt(char *) 函数 88
- 5.5.17 Main() 函数 90

## 关键词

- 分组密码
- 数据加密算法
- 数据加密标准

数据加密标准（DES）于20世纪70年代初在IBM开发，随后，在1977年，该算法被提交给国家标准局（NBS）以获准作为联邦信息处理标准46（FIPS 46）。在国家安全局（NSA）的咨询下，NBS在同年接受了DES的略有修改版本作为FIPS 46，以提供美国政府非机密电子数据的安全性。数据使用DES以64位块进行加密，这些块使用56位对称密钥进行加密，以提供机密性和隐私性。

一些专家将DES称为加密标准，将数据加密算法（DEA）称为基本算法。在最近时期，DEA和DES被互换使用。另一方面，DEA的另一个扩展名为三重DEA（TDEA）。三重DEA和DEA通常分别被称为三重DES和DES。为了读者方便，本章中我们使用DES和3DES来指代这些算法。

与大多数对称分组密码算法一样，DES也基于一种称为Feistel密码的结构，该结构已在第4章中向读者介绍。DES包含16轮，每轮使用一个单独的密钥。所有16个密钥都从一个56位密钥生成。在详细向读者介绍DES之前，有必要了解DES使用的原始操作。因此，在以下部分中，我们将讨论与DES相关的各种原始操作及其相关示例。

## 5.1 原始操作

DES中使用的所有原始操作可以分为两组：（1）加密/解密操作和（2）密钥生成操作。以下将讨论所有这些操作。

### 5.1.1 加密/解密操作

DES加密/解密基于以下原始操作：

- 1. 排他或/异或（XOR）。排他或或异或是一种逻辑操作，当两个输入不同时输出真（例如，一个为真而另一个为假）（表5.1）。它由前缀算符J以及中缀算符XOR、EOR、EXOR、\(\vee\)、\(\Phi\)、\(\leftrightarrow\)和\(\neq\)表示。

- 2. 初始置换（IP）。在初始置换中，数据的64位根据给定表（本示例中的表5.2）重新排列为另一组64位数据。表中的每个条目显示位从其初始位置的新排列。例如，数据的第58位在置换后成为输出数据的第1位，而数据的第1位在置换后成为输出数据的第40位。以下示例演示了置换后位的重新排列。

| 输入 | 输出 |
|---|---|
| 0 | 0 |
| 0 | 1 |
| 1 | 0 |
| 1 | 1 |

| 58 | 50 | 42 | 34 | 26 | 18 | 10 | 2 |
|---|---|---|---|---|---|---|---|
| 60 | 52 | 44 | 36 | 28 | 20 | 12 | 4 |
| 62 | 54 | 46 | 38 | 30 | 22 | 14 | 6 |
| 64 | 56 | 48 | 40 | 32 | 24 | 16 | 8 |
| 57 | 49 | 41 | 33 | 25 | 17 | 9 | 1 |
| 59 | 51 | 43 | 35 | 27 | 19 | 11 | 3 |
| 61 | 53 | 45 | 37 | 29 | 21 | 13 | 5 |
| 63 | 55 | 47 | 39 | 31 | 23 | 15 | 7 |




### 示例

实际比特序列：

```
11001000001111110010100010011001010101110110110110110100
11111100100
```

初始置换后：

```
1010000100100001011010101001100110010111110101011101111000110
11101111010
```

- 3. 逆置换（IP-1）。与初始置换类似，一个数据块同样需要重新排列（根据表 5.3）。这被称为逆置换（IP-1）。使用 IP-1，比特的原始顺序被重新排列。

### 示例

实际比特序列：

```
1010000100100001011010101001100110010111110101011101111000110
11101111010
```

逆置换后：

```
11001000001111110010100010011001010101110110110110110100
11111101000
```

从这个示例中可以观察到，如果不执行其他操作，在初始置换后立即执行逆置换，即可恢复实际比特序列。

### 表 5.3 用于逆置换（IP-1）的表格

| 40 | 8 | 48 | 16 | 56 | 24 | 64 | 32 |
|---|---|---|---|---|---|---|---|
| 39 | 7 | 47 | 15 | 55 | 23 | 63 | 31 |
| 38 | 6 | 46 | 14 | 54 | 22 | 62 | 30 |
| 37 | 5 | 45 | 13 | 53 | 21 | 61 | 29 |
| 36 | 4 | 44 | 12 | 52 | 20 | 60 | 28 |
| 35 | 3 | 43 | 11 | 51 | 19 | 59 | 27 |
| 34 | 2 | 42 | 10 | 50 | 18 | 58 | 26 |
| 33 | 1 | 41 | 9 | 49 | 17 | 57 | 25 |

- 4. 扩展置换。在DES的每一轮中，一个64位块被分为两个各32位的半块，即左块和右块。同样，由于每一轮使用48位密钥，有必要将一个块扩大到与轮密钥大小等价。通常，右侧块被扩展为一个48位块，然后与选定的轮密钥进行异或运算。一个32位块利用表 5.4 进行扩展。

### 示例

右块中的比特序列：

```
110100000011111010101001000110
```

扩展置换后：

```
0110010100000010001111111111101010101001000101001000001011
```

- 5. 替换。扩展后的48位块需要再次缩小为32位块。为此，48位块被分解为6位块，然后输入到替换盒（也称为S盒）中，该盒为每个6位输入产生4位输出。替换过程中使用了八个S盒，如表 5.5 所示。由于有64个可能的输入值（6位）而只有16个可能的输出值（4位），S盒可以将多个输入值映射到单个输出值。最左侧的6位块由S1盒替换，接下来的6位块由S2盒替换，依此类推。因此，最右侧的块由S8盒替换。同样，在6位中，第一位和最后一位组成一个2位二进制数，用于指示行号，

### 表 5.4 扩展置换中使用的表格

| | 扩展置换 | | | | |
|---|---|---|---|---|---|
| 32 | 1 | 2 | 3 | 4 | 5 |
| 4 | 5 | 6 | 7 | 8 | 9 |
| 8 | 9 | 10 | 11 | 12 | 13 |
| 12 | 13 | 14 | 15 | 16 | 17 |
| 16 | 17 | 18 | 19 | 20 | 21 |
| 20 | 21 | 22 | 23 | 24 | 25 |
| 24 | 25 | 26 | 27 | 28 | 29 |
| 28 | 29 | 30 | 31 | 32 | 1 |

### 表 5.5 所有S盒均已定义

| | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 00 | 14 | 4 | 13 | 1 | 2 | 15 | 11 | 8 | 3 | 10 | 6 | 12 | 5 | 9 | 0 | 7 |
| 01 | 0 | 15 | 7 | 4 | 14 | 2 | 13 | 1 | 10 | 6 | 12 | 11 | 9 | 5 | 3 | 8 |
| 10 | 4 | 1 | 14 | 8 | 13 | 6 | 2 | 11 | 15 | 12 | 9 | 7 | 3 | 10 | 5 | 0 |
| 11 | 15 | 12 | 8 | 2 | 4 | 9 | 1 | 7 | 5 | 11 | 3 | 14 | 10 | 0 | 6 | 13 |

| | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 00 | 15 | 1 | 8 | 14 | 6 | 11 | 3 | 4 | 9 | 7 | 2 | 13 | 12 | 0 | 5 | 10 |
| 01 | 3 | 13 | 4 | 7 | 15 | 2 | 8 | 14 | 12 | 0 | 1 | 10 | 6 | 9 | 11 | 5 |
| 10 | 0 | 14 | 7 | 11 | 10 | 4 | 13 | 1 | 5 | 8 | 12 | 6 | 9 | 3 | 2 | 15 |
| 11 | 13 | 8 | 10 | 1 | 3 | 15 | 4 | 2 | 11 | 6 | 7 | 12 | 0 | 5 | 14 | 9 |

| | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 00 | 10 | 0 | 9 | 14 | 6 | 3 | 15 | 5 | 1 | 13 | 12 | 7 | 11 | 4 | 2 | 8 |
| 01 | 13 | 7 | 0 | 9 | 3 | 4 | 6 | 10 | 2 | 8 | 5 | 14 | 12 | 11 | 15 | 1 |
| 10 | 13 | 6 | 4 | 9 | 8 | 15 | 3 | 0 | 11 | 1 | 2 | 12 | 5 | 10 | 14 | 7 |
| 11 | 1 | 10 | 13 | 0 | 6 | 9 | 8 | 7 | 4 | 15 | 14 | 3 | 11 | 5 | 2 | 12 |

| | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 00 | 7 | 13 | 14 | 3 | 0 | 6 | 9 | 10 | 1 | 2 | 8 | 5 | 11 | 12 | 4 | 15 |
| 01 | 13 | 8 | 11 | 5 | 6 | 15 | 0 | 3 | 4 | 7 | 2 | 12 | 1 | 10 | 14 | 9 |
| 10 | 10 | 6 | 9 | 0 | 12 | 11 | 7 | 13 | 15 | 1 | 3 | 14 | 5 | 2 | 8 | 4 |
| 11 | 3 | 15 | 0 | 6 | 10 | 1 | 13 | 8 | 9 | 4 | 5 | 11 | 12 | 7 | 2 | 14 |

| | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 00 | 2 | 12 | 4 | 1 | 7 | 10 | 11 | 6 | 8 | 5 | 3 | 15 | 13 | 0 | 14 | 9 |
| 01 | 14 | 11 | 2 | 12 | 4 | 7 | 13 | 1 | 5 | 0 | 15 | 10 | 3 | 9 | 8 | 6 |
| 10 | 4 | 2 | 1 | 11 | 10 | 13 | 7 | 8 | 15 | 9 | 12 | 5 | 6 | 3 | 0 | 14 |
| 11 | 11 | 8 | 12 | 7 | 1 | 14 | 2 | 13 | 6 | 15 | 0 | 9 | 10 | 4 | 5 | 3 |

| | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 00 | 12 | 1 | 10 | 15 | 9 | 2 | 6 | 8 | 0 | 13 | 3 | 4 | 14 | 7 | 5 | 11 |
| 01 | 10 | 15 | 4 | 2 | 7 | 12 | 9 | 5 | 6 | 1 | 13 | 14 | 0 | 11 | 3 | 8 |
| 10 | 9 | 14 | 15 | 5 | 2 | 8 | 12 | 3 | 7 | 0 | 4 | 10 | 1 | 13 | 11 | 6 |
| 11 | 4 | 3 | 2 | 12 | 9 | 5 | 15 | 10 | 11 | 14 | 1 | 7 | 6 | 0 | 8 | 13 |

| | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 00 | 4 | 11 | 2 | 14 | 15 | 0 | 8 | 13 | 3 | 12 | 9 | 7 | 5 | 10 | 6 | 1 |
| 01 | 13 | 0 | 11 | 7 | 4 | 9 | 1 | 10 | 14 | 3 | 5 | 12 | 2 | 15 | 8 | 6 |
| 10 | 1 | 4 | 11 | 13 | 12 | 3 | 7 | 14 | 10 | 15 | 6 | 8 | 0 | 5 | 9 | 2 |
| 11 | 6 | 11 | 13 | 8 | 1 | 4 | 10 | 7 | 9 | 5 | 0 | 15 | 14 | 2 | 3 | 12 |

| | 0000 | 0001 | 0010 | 0011 | 0100 | 0101 | 0110 | 0111 | 1000 | 1001 | 1010 | 1011 | 1100 | 1101 | 1110 | 1111 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 00 | 13 | 2 | 8 | 4 | 6 | 15 | 11 | 1 | 10 | 9 | 3 | 14 | 5 | 0 | 12 | 7 |
| 01 | 1 | 15 | 13 | 8 | 10 | 3 | 7 | 4 | 12 | 5 | 6 | 11 | 0 | 14 | 9 | 2 |
| 10 | 7 | 11 | 4 | 1 | 9 | 12 | 14 | 2 | 0 | 6 | 10 | 13 | 15 | 3 | 5 | 8 |
| 11 | 2 | 1 | 14 | 7 | 4 | 10 | 8 | 13 | 15 | 12 | 9 | 0 | 3 | 5 | 6 | 11 |





| | 排列 |
|---|---|
| 16 | 7 | 20 | 21 | 29 | 12 | 28 | 17 |
| 1 | 15 | 23 | 26 | 5 | 18 | 31 | 10 |
| 2 | 8 | 24 | 14 | 32 | 27 | 3 | 9 |
| 19 | 13 | 30 | 6 | 22 | 11 | 4 | 25 |

中间四位从 16 列中选择一列。例如，在 $S_5$ 中，6 位分组 011101 被替换为 4 位分组 1000。这里，第一位和最后一位组成 01，表示选择第 1 行。然后，中间四位 1110 表示列号，即 14。如果查看第 2 行和第 14 列，值为 8，其二进制等价为 1000。

- 6. 排列。替换后生成的 32 位块通过排列操作重新排列，其中 32 位输出来自 32 位输入，通过对输入块的位进行排列。该操作中使用的表格如表 5.6 所示。

### 示例

```
Before permutation:
11001000001111110101001000100100110
```

```
After permutation:
1001010110010101010110100111100100
```

### 5.1.2 操作：子密钥生成

DES 子密钥生成基于以下基本操作：

- 1. 置换选择 1 (PC-1)。DES 从用户处获取一个 64 位对称密钥，然后根据表 5.7 进行置换。可以从表中观察到，第一个条目是 57；这意味着原始密钥 $K$ 的第 57 位成为置换密钥 $K_P$ 的第一位。同样，原始密钥的第 49 位成为置换密钥的第二位。

### 表 5.7 置换选择 1 表

| 57 | 49 | 41 | 33 | 25 | 17 | 9 |
|---|---|---|---|---|---|---|
| 1 | 58 | 50 | 42 | 34 | 26 | 18 |
| 10 | 2 | 59 | 51 | 43 | 35 | 27 |
| 19 | 11 | 3 | 60 | 52 | 44 | 36 |
| 63 | 55 | 47 | 39 | 31 | 23 | 15 |
| 7 | 62 | 54 | 46 | 38 | 30 | 22 |
| 14 | 6 | 61 | 53 | 45 | 37 | 29 |
| 21 | 13 | 5 | 28 | 20 | 12 | 4 |

### 示例

置换前：

```
K = 110010000001111110110010010100010011010101011110110110111011001111110010010
1001111100100
```

置换选择 1 后：

```
K_P = 111101010101000100110111100010011001111011011010100100010
11101010
```

- 2. 左移。置换后的密钥随后被分为左右两个块，每个块长 28 位。之后，每个块向左移动固定数量的位，这同样取决于轮数。对于不同的轮数，要左移的位数不同，如表 5.8 所示。例如，在第八轮，进行 2 位左移，而在第九轮，则仅为 1 位。当一个块向左移动时，每位向左移动一位，除了第一位，它会循环到块的末尾。

### 示例

假设移位操作是为生成第 8 轮的密钥。首先，我们可以从表 5.8 中找出要移动的位数，在本示例中为 2 位。

左移前：

```
1111010101000001110111100010
```

左移后：

```
11010110100000111011110001011
```

### 表 5.8 左移计划表

| 轮号 | 旋转位数 |
|---|---|
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |
| 4 | 2 |
| 5 | 2 |
| 6 | 2 |
| 7 | 2 |
| 8 | 2 |
| 9 | 1 |
| 10 | 2 |
| 11 | 2 |
| 12 | 2 |
| 13 | 2 |
| 14 | 2 |
| 15 | 2 |
| 16 | 1 |

### 表 5.9 置换选择 2 表

| | | | | | | | |
|---|---|---|---|---|---|---|---|
| 14 | 17 | 11 | 24 | 1 | 5 | 3 | 28 |
| 15 | 6 | 21 | 10 | 23 | 19 | 12 | 4 |
| 26 | 8 | 16 | 7 | 27 | 20 | 13 | 2 |
| 41 | 52 | 31 | 37 | 47 | 55 | 30 | 40 |
| 51 | 45 | 33 | 48 | 44 | 49 | 39 | 56 |
| 34 | 53 | 46 | 42 | 50 | 36 | 29 | 32 |

- 3. 置换选择 2 (PC-2)。左移操作后，两个分离的块合并在一起，形成一个 56 位块。然后，它们被重新排列并缩短以生成 48 位轮密钥。此置换选择 2 使用表 5.9 执行。

### 示例

置换选择 2 前：
110010000011111010010010010010101010110110101101001111

置换选择 2 后：
1111110010100101100010101011011110111111111000100000

## 5.2 基本结构

DES 的基本结构如图 5.1 所示。DES 支持一个 64 位块，该块需经过初始置换。置换后的块随后经过 16 轮处理，每轮包含多种操作，如图 5.2 所示。从 64 位密钥生成每轮 48 位密钥的操作也在两幅图中描绘。经过最后一轮后，对 64 位块执行 32 位交换。最后，在逆置换操作后生成密文。

![](img/648975ece79a6ebc960543c56941acb9_88_0.png)

图 5.1 描绘了基本 DES 结构。

![](img/648975ece79a6ebc960543c56941acb9_89_0.png)

图 5.2 DES 中的单轮操作。

## 5.3 DES 加密算法

以下是 DES 加密的伪代码，其中名为 Encrypt 的函数以明文消息为参数并执行基本操作以生成密文。

### 算法 5.1: Encrypt (M)

```
Begin
    C <- IP (M)
    for round <- 1 to 16
        KEYi <- SubKey (K, round)
        L(i-1) <- LEFT (C)
        R(i-1) <- RIGHT (C)
        Li <- R(i-1)
        Ri <- L(i-1) xor (Permutation (Substitution
(KEYi xor Expansion(R(i-1)))))
end for
C <- swap(C)
C <- IP-1(C)
return C
End
```

## 5.4 DES 解密算法

对于解密，步骤与加密相同，但区别在于每轮使用密钥的顺序。

### 算法 5.2: Decrypt (C)

```
Begin
M <- IP(C)
for round <- 16 to 1
KEYi <- SubKey (K, round)
Li <- LEFT (M)
Ri <- RIGHT (M)
R(i-1) <- Li
L(i-1) <- Ri xor (Permutation (Substitution
(KEYi xor Expansion(R(i-1)))))
end for
M <- swap(M)
M <- IP-1(M)
return M
End
```

## 5.5 实现

下面描述了使用 C++ 实现 DES。

### 5.5.1 C++ 库头文件

程序中使用了以下内置头文件：

**cstring**: 用于字符串操作、字符串长度测量以及移动要处理的消息内容和密文。在处理消息加密和解密时，需要字符串处理。在加密和解密过程中，功能包括字符串长度计算、将字符串从一个位置复制到另一个位置，以及字符串消息或密文的输入输出。

**iostream**: C++ 库的基本头文件。它是包含 C++ 核心库的头文件。核心库主要专注于输入输出流相关函数。I 和 O 分别指输入和输出。另一方面，stream 指计算机系统输入输出缓冲区中的位流。

**cstdlib**: 定义多种通用函数，例如与随机数生成、与系统通信以及算术运算相关的函数。

### 5.5.2 DES 类

```
class DES{
public:
    int keyi[16] [48] ,
    total[64] ,
    left[32] ,
    right[32] ,
    ck[28] ,
    dk[28] ,
    expansion[48] ,
    z[48] ,
    xor1[48] ,
    sub[32] ,
    p[32] ,
    xor2[32] ,
    temp[64] ,
    pc1[56] ,
    ip[64] ,
    inv[8] [8] ;

    char final[1000] ;
    void keygen() ;
    void PermChoice1() ;
    void split_key() ;
    //left circular shifts take place
    void PermChoice2() ;
//16 keys of 56 bits keys are created
void IP();
//L0 and R0 are created using IP : 64 bit total
//32 bit R(n-1) is expanded into 48 bit
void Expansion();
//Expansion applied on the right half, R(n-1)
//32 bit R(n-1) becomes 48 bit R(n-1) now
void xor_oneE(int);
//Xor the 48 bit key(n) with 48 bit R(n-1)
void substitution();
//48 bit resultant becomes 32 bit now using 16 S boxes
void permutation();
//permutation operation takes place on 32 bit message bit
void xor_two();
//now the resultant of 32 bit is xored with L(n-1)
//xored resultant becomes R(n)
void inverse();
//inverse permutation of R(n)L(n)
void xor_one(int);
//Xor of 48 bit key and expanded message for decryption
char *Encrypt(char *);
char *Decrypt(char *);
};
```

DES 类的所有成员变量和函数均可公开访问。因此，成员在 public 作用域中声明。由于本演示的基本目标是提供有关 DES 工作原理的技术知识，而不是提供面向对象的概念，因此不需要 private 或 public 区分。

### 5.5.3 介绍 DES 类的成员变量

在上述类声明中，int keyi[16][48] 是一个二维数组，用于存储应用置换选择 2 后生成的所有 16 个密钥。置换选择 2 通过在类 DES 中定义的 C++ 函数 void PermChoice2() 应用。





### 5.5.4 DES 类成员函数介绍

成员函数 IP() 负责对待加密的消息文本执行初始置换操作。

### 5.5.5 Keygen() 函数

```
1. void DES::keygen() {
2. PermChoice1();
3. splitKey();
4. int noshift = 0,round;
5. for(round = 1; round< 16; round++){
6. if(round == 1||round == 2||round ==
9||round == 16)
noshift = 1;
7.
8. else
9. noshift = 2;
10.
11. while(noshift>0) {
12. int t;
13. t = ck[0];
14. for(int i = 0; i<28; i++)
15. ck[i] = ck[i+1];
16. ck[27] = t;
17. t = dk[0];
18. for(int i = 0; i<28; i++)
19. dk[i] = dk[i+1];
20. dk[27] = t;
21. noshift--;
22. }
23. cout << endl << "round " << round
<< endl;
24. PermChoice2();
25. for(int i = 0; i<48; i++) //stores
each of the subkeys
26. key1[round-1][i] = z[i];
27.
28. }
```

密钥用于生成 16 个不同的子密钥。要生成这些子密钥，需要执行各种操作，使子密钥呈现出适当的变化，从而帮助这些密钥尽可能强大。函数 keygen() 的基本功能包括：选择一个密钥，对该密钥执行置换选项 1，将该单个密钥分成两部分，进行左循环移位以生成 16 个子密钥，最后，通过对它们应用置换选项 2 生成 16 个密钥。

PermChoice1() 将实际的 64 位密钥转换为 56 位密钥。PermChoice1() 函数的详细信息在本章的下一节中描述。另一个名为 split_key() 的函数将 56 位置换后的密钥分成两部分，使每部分长度为 28 位。在上述代码的第四行中，声明了用于跟踪移位次数和轮数的变量。由于子密钥有 16 个，因此有 16 轮处理步骤。

第六行显示左循环移位的次数，该次数随轮数而变化。并非所有轮次都有相同数量的左循环移位。从第 11 行到第 22 行执行左循环移位操作。移位操作应用于名为 ck 和 dk 的数组，因为分割后的子密钥存储在这些数组中。第 23 行输出当前轮数。for 循环的范围是从第 5 行到第 27 行；该范围内的代码对 16 轮中的每一轮都重复执行。移位后的位分别在第 15 行和第 19 行存储到 ck 和 dk 数组中。然后在第 24 行，置换选项 2 发挥作用，实际上对每个 56 位子密钥进行置换，将它们全部转换为 48 位子密钥。执行 PermChoice2() 函数后，名为 z[] 的数组保存 48 位子密钥的置换位，在第 26 行，48 位子密钥存储在 key1[][] 数组中。因此，每个 48 位的 16 个子密钥都被创建并存储在 key1[][] 数组中。

### 5.5.6 PermChoice1() 函数

```
1. void DES::PermChoice1() {//Permutation Choice-1
2. cout << "key: " << endl;
3. for (int i = 0; i < 64; i++) {
4. cout << key1[i] << "\t";
5. if (((i + 1) % 8) == 0) cout << endl;
6. }
7. int k = 57,1;
8. for(i = 0; i<28; i++) {
9. pc1[i] = key[k-1];
10. if(k-8>0) k = k-8;
11. else k = k+57;
12. }
13. k = 63;
14.     for(i = 28; i<52; i++){
15.         pc1[i] = key[k-1];
16.         if(k-8==0) k = k-8;
17.         else k = k+55;
18.     }
19.     k = 28;
20.     for(i = 52; i<56; i++){
21.         pc1[i] = key[k-1];
22.         k = k-8;
23.     }
24.     cout << endl << "After permutation choice 1:"
<< endl;
25.     for (i = 0; i < 56; i++){
26.         cout << pc1[i] << "\t";
27.         if(((i + 1) % 7) == 0) cout << endl;
28.     }
29. }
```

在上述函数定义中，首先调用 PermChoice1() 函数对单个密钥执行第一次置换操作。对 64 位密钥执行第一次置换操作后，结果密钥保留 56 位。其余位从实际密钥中删除。上述函数的最终产品是 56 位密钥。源代码中的所有 cout 关键字都是为了提供适当的输出，以便用户可以清楚了解程序的运行情况以及所有语句是否给出了正确的输出。

对于 64 位密钥中的每个块，每个八位组的最后一位都会被移除。64 位密钥中有八个块。如果每个块都丢失 1 位，总位数将变为 56 位。因此，生成 56 位密钥并存储在名为 pc1[] 的数组中。

### 5.5.7 Split_Key() 函数

```
1.     void DES::split_key(){
2.         int i,k = 0;
3.         for(i = 0; i<28; i++){ //creates 56
4.             bits key with Permutation by PC-1
5.             ck[i] = pc1[i];
6.         }
7.         for(i = 28; i<56; i++){
8.             dk[k] = pc1[i];
9.             k++;
10.         }
11.         cout << endl << "Print C0 " << endl;
12.         for(i = 0; i<28; i++){ //Left 28
13.             bits of permuted 56 bit key
14.             cout << ck[i] << "\t";
15.             if (((i + 1)% 7) == 0) cout
16.                 << endl;
17.         }
18.         cout << endl << "Print D0 " << endl;
19.         for(i = 28; i<56; i++){ //right 28
20.             bits of permuted 56 bit key
21.             cout << dk[i] << "\t";
22.             if (((i + 1)% 7) == 0) cout
23.                 << endl;
24.         }
25.     }
```

执行 _split_key()_ 函数后，存储在 _pc1[64]_ 中的 56 位密钥被分成两部分。一部分存储在 _ck[28]_ 中，另一部分存储在 _dk[28]_ 中。这两个数组都可以容纳 28 位值，因此执行第 3 到第 9 行，将 56 位密钥分成两部分并存储在 _ck[28]_ 和 _dk[28]_ 数组中。其余行（第 10 到第 19 行）是为了测试目的输出拆分后的密钥，以查看拆分是否完全正确。

### 5.5.8 PermChoice2() 函数

```
1.
    void DES::PermChoice2() {
2.
    int per[56],i,k,
3.
    for(i = 0; i<28; i++) per[i] =
4.
    ck[i];
5.
    for(k = 0,i = 28; i<56; i++) per[i]
6.
    = dk[k++];
7.
    z[0] = per[13];
8.
    z[1] = per[16];
9.
    z[2] = per[10];
10.
    z[3] = per[23];
11.
    z[4] = per[0];
12.
    z[5] = per[4];
13.
    z[6] = per[2];
14.
    z[7] = per[27];
15.
    z[8] = per[14];
16.
    z[9] = per[5];
17.
    z[10] = per[20];
18.
    z[11] = per[9];
19.
    z[12] = per[22];
20.
    z[13] = per[18];
21.
    z[14] = per[11];
22.
    z[15] = per[3];
23.
    z[16] = per[25];
24.
    z[17] = per[7];
25.
    z[18] = per[15];
26.
    z[19] = per[6];
27.
    z[20] = per[26];
28.
    z[21] = per[19];
29.
    z[22] = per[12];
30.
    z[23] = per[1];
31.
    z[24] = per[40];
32.
    z[25] = per[51];
33.
    z[26] = per[30];
34.
    z[27] = per[36];
35.
    z[28] = per[46];
36.
    z[29] = per[54];
37.
    z[30] = per[29];
38.
    z[31] = per[39];
39.
    z[32] = per[50];
40.
    z[33] = per[46];
41.
    z[34] = per[32];
42.
    z[35] = per[47];
43.
    z[36] = per[43];
44.
    z[37] = per[48];
45.
    z[38] = per[38];
46.
    z[39] = per[55];
47.
    z[40] = per[33];
48.
    z[41] = per[52];
49.
    z[42] = per[45];
50.
    z[43] = per[41];
51.
    z[44] = per[49];
52.
    z[45] = per[35];
53.
    z[46] = per[28];
54.
    z[47] = per[31];
55.
    cout << endl << "After permutation
    choice 2 " << endl;
56.
    for(int i = 0; i<48; i++){
    //creates the 48 bits permutation
    table(PC-2)
57.
    cout << z[i] << "\t";
58.
        if (((i + 1) % 6) == 0) cout
                    << endl;
59.
        } //for ends here
60.
        } //PermChoice2 function ends here
```

上述函数 PermChoice2() 为每一轮分别调用一次。因此，该函数被调用 16 次。该函数的基本目标是将当前轮的 56 位密钥缩减为 48 位密钥。将密钥置换为 48 位后，结果存储在名为 z[48] 的数组中，该数组保存 48 位密钥。置换操作完成后，下一步会自动开始，将 48 位置换后的密钥存储到另一个名为 key1[16][48] 的数组中。该数组保存所有 16 个密钥，每个密钥的大小均为 48 位。

### 5.5.9 Encrypt(char *) 函数

接下来是处理明文的部分，明文即待加密的实际消息。在此情况下，明文也具有 64 位；整个消息/明文被分成 64 位的块。

```
1.        char* DES::Encrypt(char *Text1) {
2.        int i,a1,j,nB,m,iB,e,K,K,B[8] ,n,
            t,d,round, mc = 0;
3.        char *Text = new char[1000];
4.        strcpy(Text,Text1);
5.        i = strlen(Text);
6.        a1 = i%8;
7.        if(a1 != 0)
8.        for(j = 0; j<8-a1;
            j++,i++) Text[i] = ' ';
            //add padding bits with
            space
9.
10.       Text[i] = '\0';
11.       for(iB = 0,nB = 0,m = 0;
12.       m<(strlen(Text)/8); m++){
13.       //Repeat for Textlength/8
14.       times.
12.       for(iB = 0,i = 0; i<8;
13.       i++,nB++){
14.       n = (int)Text[nB];
```




```cpp
cout << " n is " << n
<< endl;
for(K = 7; n >= 1; K-- )
{
B[K] = n%2;
//Converting
8 Bytes to
64-bit Binary
Format
cout << "B[" <<
K << "] is " <<
B[K] << endl;
n/= 2;
}
for(; K >= 0; K-- ) B[K]
= 0;
for(K = 0; K<8;
K++,iB++) total[iB] =
B[K];
//Now 'total' contains
the 64-Bit binary
format of Bytes
}
IP();
for(i = 0; i<64; i++)
total[i] = ip[i];
//Store values of ip[64] into
total[64]
for(i = 0; i<32; i++) left[i]
= total[i];
for(; i<64; i++) right[i-32]
= total[i];
for(round = 1; round <= 16;
round++){
Expansion(); //E bit
selection
//Performing expansion
on 'right[32]' to get
'expansion[48]'
xor_one(round);
//Performing XOR
operation on
expansion[48],z[48] to
get xor1[48]
substitution();
```

```
35. //Perform substitution
on xor1[48] to get
sub[32]
36. permutation();
37. //Performing
Permutation on sub[32]
to get p[32]
38. xor_two(); //xor with
32 bit L0 and f value
39. //Performing XOR
operation on
left[32],p[32] to get
xor2[32]
40. for(i = 0; i<32; i++)
left[i] = right[i];
41. //Dumping right[32]
into left[32]
42. for(i = 0; i<32; i++)
right[i] = xor2[i];
43. //Dumping xor2[32] into
right[32]
44. }
45. for(i = 0; i<32; i++) temp[i]
= right[i];//Dumping ->
[swap32bit]
46. for(; i<64; i++) temp[i] =
left[i-32]; //
left[32],right[32] into
temp[64]
47. temp[64]
48. inverse();
//Inversing the bits of
temp[64] to get inv[8][8]
49. /* Obtaining the Cypher-Text
into final[1000]*/
50. k = 128;
51. d = 0;
52. for(i = 0; i<8; i++) {
    for(j = 0; j<8; j++) {
        d = d+inv[i][j]*k;
    k = k/2;
    }
57. final[mc++] = (char)d;
58. k = 128;
59. d = 0;
```

```
}
}//for loop ends here
final[mc] = '\0';
return(final);
}
```

在执行加密过程之前，明文会用一些空格字符进行填充，以使明文字符串长度能被8整除；因此，明文中的比特数始终是64的倍数。一个字符的大小为1字节，1字节表示8位。在用空格字符填充明文后，第11行中的for循环会针对明文中的每个字符执行，因为八个字符包含64位。在第13行到第23行中，每8个字节都会被转换为64位并存储在total[64]数组中。因此，for循环会针对明文比特流中的每64位继续执行。

函数Encrypt(char *)接受一个参数，用于接收明文消息并继续其后续步骤。在第8行和第9行中，会添加额外的位，使明文字符串的大小成为8的倍数。这样可以确保每个块都有8位。在第10行到第24行执行后，数组total[64]包含明文消息的64位格式。

在第25行，对明文消息的64位块执行初始置换操作。它实际上将比特流重新组织成一些预定义的序列。函数IP()的操作将在本章后面的部分中讨论。在第26行、第27行和第28行中，执行三个操作。在第26行，初始置换后的比特被复制到total[64]。在第27行，总比特流的一半64位被复制到left[32]数组，同一数组的第二半被复制到right[32]数组。因此，64位明文消息被分成两部分并存储到两个数组left[32]和right[32]中。

从第29行到第44行，已经进行了多轮相同的操作以继续整个加密过程——过程中共有16轮。现在，在启动for循环之前，假设left[32]数组保存明文消息的32位，right[32]数组包含明文消息的右半部分比特，操作简要说明如下。

调用函数Expansion()实际上将right[32]的内容扩展为48位，并将比特流存储到名为expansion[48]的数组中。因此，下一次，对于当前轮次，可以将expansion[48]的内容与keyi[round-1][i]的内容进行异或操作，其中round表示当前轮次，i是从第1位到第48位的比特索引。另一个名为substitution()的函数将expansion[48]的48位内容转换为32位，并将生成的比特流存储在sub[32]数组中。另一方面，第36行中的函数permutation()对sub[32]中的32位内容进行置换，并将结果复制到声明的数组p[32]中。函数xor_two()作用于left[32]内容和p[32]；结果被复制到xor2[32]数组中。使用第40行和第42行的代码，right[32]数组的内容被转储到left[32]数组，xor2[32]数组的内容被转储到right[32]数组。

在第45行和第46行，两个数组left[32]和right[32]交换位置；left[32]数组的内容占据temp[64]数组的最右侧，right[32]的内容占据temp[64]数组的最左侧位置。之后，在第47行，对temp[64]数组的比特流执行逆置换操作。

### 5.5.10 IP() 函数

```
1. void DES::IP() { //(Initial Permutation
2.     int k = 58, i;
3.     for(i = 0; i<32; i++){
4.         ip[i] = total[k-1];
5.         if (k-8>0) k = k-8;
6.         else k = k+58;
7.     }
8.     k = 57;
9.     for(i = 32; i<64; i++) {
10.        ip[i] = total[k-1];
11.        if (k-8>0) k = k-8;
12.        else k = k+58;
13.    }
14.    cout << "Actual bit sequence:" <<endl;
```

```
15. for (int i = 0; i < 64; i++){
16. cout << total[i] << "\t";
17. if (((i + 1) % 8) == 0) cout << endl;
18. }
19. cout << endl;
20. cout << "After initial permutation: " << endl;
21. for (int i = 0; i < 64; i++){
22. cout << ip[i] << "\t";
23. if (((i + 1) % 8) == 0) cout << endl;
24. }
25. }
```

初始置换操作在total[64]数组中包含的64位上进行。因此，明文消息根据初始置换表重新组织，最终结果存储在ip[64]数组中。该数组保存初始置换后的比特流。

### 5.5.11 Expansion() 函数

```
1. void DES::Expansion() //Expansion Function applied on 'right' half
2. int exp[8][6], i, j, k;
3. for(i = 0; i<8; i++){
4. for(j = 0; j<6; j++){
5. if((j != 0) || (j != 5)){
6. k = 4*i+j;
7. exp[i][j] = right[k-1];
8. }
9. if(i != 0 && j == 0){
10. k = 4*i;
11. exp[i][j] = right[k-1];
12. }
13. if(i != 7 && j == 5){
14. k = 4*i+j;
15. exp[i][j] = right[k-1];
16. }
17. }
```

```
18.             }
19.     exp[0][0] = right[31];
20.     exp[7][5] = right[0];
21.     k = 0;
22.     for(i = 0; i<8; i++){
23.         for(j = 0; j<6; j++)
24.             expansion[k++] = exp[i][j];
25.     }
```

函数Expansion()负责将每4位转换为6位，因此函数执行后，right[32]的内容被转换为48位。在第23行，名为expansion[48]的数组包含所有48位；因此，right[32]的比特被扩展为一个48位的块。现在，这变得更加方便，以便扩展内容与48位密钥之间的异或操作成为可能，因为所有比特的长度相同，均为48位。

### 5.5.12 xor_oneE(int round) 函数

```
1.     void DES::xor_oneE(int round) {
2.         // for Encrypt
3.         int i;
4.         for(i = 0; i<48; i++)
5.             xor1[i] = expansion[i] ^keyi[round-1][i];
6.     }
```

在16轮中的每一轮，都会调用函数xor_oneE(ind)。有一个数组expansion，另一个是keyi[round][48]。第一个数组保存之前扩展的明文48位内容，第二个数组保存按轮次分离的48位密钥。16轮中每一轮都有16个独立密钥。现在，执行xor_oneE(int)后，异或结果存储在xor1[48]数组中。

### 5.5.13 Substitution() 函数

```
1.     void DES::substitution() {
2.         int s1[4][16] = {
14,4,13,1,2,15,11,8,3,10,6,12,5,9,0,7,
```




```cpp
0, 15, 7, 4, 14, 2, 13, 1, 10, 6, 12, 11, 9, 5, 3, 8,
4, 1, 14, 8, 13, 6, 9, 2, 1, 7, 5, 11, 3, 14, 10, 0, 6, 13
15, 12, 8, 2, 4, 9, 6, 1, 7, 5, 11, 3, 14, 10, 0, 6, 13
3. };
4. int s2[4][16] = {
15, 1, 8, 14, 6, 11, 3, 4, 9, 7, 2, 13, 12, 0, 5, 10,
3, 13, 4, 7, 15, 2, 8, 14, 12, 0, 1, 10, 6, 9, 11, 5,
0, 14, 7, 11, 10, 4, 13, 1, 5, 8, 12, 6, 9, 3, 2, 15,
13, 8, 10, 1, 3, 15, 4, 2, 11, 6, 7, 12, 0, 5, 14, 9
5. };
6. int s3[4][16] = {
10, 0, 9, 14, 6, 3, 15, 5, 1, 13, 12, 7, 11, 4, 2, 8,
13, 7, 0, 9, 3, 4, 6, 10, 2, 8, 5, 14, 12, 11, 15, 1,
13, 6, 4, 9, 8, 15, 3, 0, 11, 1, 2, 12, 5, 10, 14, 7,
1, 10, 13, 0, 6, 9, 8, 7, 4, 15, 14, 3, 11, 5, 2, 12
7. };
8. int s4[4][16] = {
7, 13, 14, 3, 0, 6, 9, 10, 1, 2, 8, 5, 11, 12, 4, 15,
13, 8, 11, 5, 6, 15, 0, 3, 4, 7, 2, 12, 1, 10, 14, 9,
10, 6, 9, 0, 12, 11, 7, 13, 15, 1, 3, 14, 5, 2, 8, 4,
3, 15, 0, 6, 10, 1, 13, 8, 9, 4, 5, 11, 12, 7, 2, 14
9. };
10. int s5[4][16] = {
2, 12, 4, 1, 7, 10, 11, 6, 8, 5, 3, 15, 13, 0, 14, 9,
14, 11, 2, 12, 4, 7, 13, 1, 5, 0, 15, 10, 3, 9, 8, 6,
4, 2, 1, 11, 10, 13, 7, 8, 15, 9, 12, 5, 6, 3, 0, 14,
11, 8, 12, 7, 1, 14, 2, 13, 6, 15, 0, 9, 10, 4, 5, 3
11. };
12. int s6[4][16] = {
12, 1, 10, 15, 9, 2, 6, 8, 0, 13, 3, 4, 14, 7, 5, 11,
10, 15, 4, 2, 7, 12, 9, 5, 6, 1, 13, 14, 0, 11, 3, 8,
9, 14, 15, 5, 2, 8, 12, 3, 7, 0, 4, 10, 1, 13, 11, 6,
4, 3, 2, 12, 9, 5, 15, 10, 11, 14, 1, 7, 6, 0, 8, 13
13. };
14. int s7[4][16] = {
4, 11, 2, 14, 15, 0, 8, 13, 3, 12, 9, 7, 5, 10, 6, 1,
13, 0, 11, 7, 4, 9, 1, 10, 14, 3, 5, 12, 2, 15, 8, 6,
1, 4, 11, 13, 12, 3, 7, 14, 10, 15, 6, 8, 0, 5, 9, 2,
6, 11, 13, 8, 1, 4, 10, 7, 9, 5, 0, 15, 14, 2, 3, 12
15. };
16. int s8[4][16] = {
13, 2, 8, 4, 6, 15, 11, 1, 10, 9, 3, 14, 5, 0, 12, 7,
1, 15, 13, 8, 10, 3, 7, 4, 12, 5, 6, 11, 0, 14, 9, 2,
7, 11, 4, 1, 9, 12, 14, 2, 0, 6, 10, 13, 15, 3, 5, 8,
2, 1, 14, 7, 4, 10, 8, 13, 15, 12, 9, 0, 3, 5, 6, 11
```

```cpp
17. };
18. int a[8][6], k = 0, i, j, p, q, count = 0, g = 0, v;
19. for (i = 0; i < 8; i++) {
20. for (j = 0; j < 6; j++) {
21. a[i][j] = xor1[k++];
22. }
23. }
24. for (i = 0; i < 8; i++) {
25. p = 1;
26. q = 0;
27. k = (a[i][0] * 2) + (a[i][5] * 1);
28. j = 4;
29. while (j > 0) {
30. q = q + (a[i][j] * p);
31. p = p * 2;
32. j--;
33. }
34. count = i + 1;
35. switch (count) {
36. case 1:
37. v = s1[k][q];
38. break;
39. case 2:
40. v = s2[k][q];
41. break;
42. case 3:
43. v = s3[k][q];
44. break;
45. case 4:
46. v = s4[k][q];
47. break;
48. case 5:
49. v = s5[k][q];
50. break;
51. case 6:
52. v = s6[k][q];
53. break;
54. case 7:
55. v = s7[k][q];
56. break;
57. case 8:
58. v = s8[k][q];
59. break;
60. }
```

```cpp
int d, i = 3, a[4];
while (v > 0) {
    d = v & 2;
    a[i--] = d;
    v = v / 2;
}
while (i >= 0) {
    a[i--] = 0;
}
for (i = 0; i < 4; i++)
    sub[g++] = a[i];
}
}
```

substitution 函数包含八个 S-box，用于替换 48 位 XOR 结果中的额外位。现在，该函数的基本目标是减小与 48 位密钥进行 XOR 运算的 48 位内容的位大小；该函数执行后，该 XOR 内容的新大小将为 32。对于 48 位内容，有八个位块，每个块包含六位。第一位和最后一位共同指示 S-box 的行号，其他四位指示 S-box 数组中的列号。在八个块中，每个块分别指示相应的 S-box，例如，第一个 6 位块引用 s1[4][16]，第二个块引用 s2[4][16]，依此类推，直到 s8[4][16]。函数调用结束后，48 位内容将转换为 32 位内容，并存储在 sub[32] 数组中。使用此位值，下一个函数 permutation() 继续执行。

### 5.5.14 Permutation() 函数

```cpp
void DES::permutation() {
p[0] = sub[15];
p[1] = sub[6];
p[2] = sub[19];
p[3] = sub[20];
p[4] = sub[28];
p[5] = sub[11];
p[6] = sub[27];
p[7] = sub[16];
p[8] = sub[0];
p[9] = sub[14];
```

```cpp
p[10] = sub[22];
p[11] = sub[25];
p[12] = sub[4];
p[13] = sub[17];
p[14] = sub[30];
p[15] = sub[9];
p[16] = sub[1];
p[17] = sub[7];
p[18] = sub[23];
p[19] = sub[13];
p[20] = sub[31];
p[21] = sub[26];
p[22] = sub[2];
p[23] = sub[8];
p[24] = sub[18];
p[25] = sub[12];
p[26] = sub[29];
p[27] = sub[5];
p[28] = sub[21];
p[29] = sub[10];
p[30] = sub[3];
p[31] = sub[24];
}
```

上述函数用于对 sub[32] 的内容进行置换，并将所有 32 位存储在名为 p[32] 的另一个数组中。函数执行完成后，p[32] 数组保存了 32 个置换后的位。

### 5.5.15 xor_two() 函数

```cpp
1. void DES::xor_two() {
2.     int i;
3.     for (i = 0; i < 32; i++) {
4.         xor2[i] = left[i] ^ p[i];
5.     }
6. }
```

上述函数实际上在 left[32] 数组的内容与紧随其后的 p[32] 的 32 位置换结果之间进行 XOR 运算。32 位的结果保存在 xor2[32] 中。函数执行后，后续操作继续从名为 Encrypt(char *) 的函数的第 40 行开始。读者请跳转到该特定代码行以查看后续步骤。

### 5.5.16 Decrypt(char*) 函数

```cpp
char *DES::Decrypt(char *Text1) {
int i, a1, j, nB, m, iB, K, B[8], n, t, d, round;
char *Text = new char[1000];
unsigned char ch;
strcpy(Text, Text1);
i = strlen(Text);
//keygen();
int mc = 0;
for (iB = 0, nB = 0, m = 0; mc <= (strlen(Text) / 8), m++) {
/*Repeat for TextLength/8 times*/
for (iB = 0, i = 0; i < 8; i++, nB++) {
ch = Text[nB];
n = (int)ch; //(int)Text[nB];
for (K = 7; n >= 1; K--) {
B[K] = n % 2; //
/* Converting 8-Bytes to
64-bit Binary Format */
n /= 2;
}
for (; K >= 0; K--) B[K] = 0;
for (K = 0; K < 8; K++, iB++)
total[iB] = B[K];
/*Now 'total' contains the
64-Bit binary format of
8-Bytes*/
}
IP();
for (i = 0; i < 64; i++) total[i] = ip[i];
for (i = 0; i < 32; i++) left[i] = total[i];
for (; i < 64; i++) right[i - 32] = total[i];
for (round = 1; round <= 16; round++);
Expansion();
xor_oneD(round);
substitution();
permutation();
```

```cpp
31. xor_two();
32. for (i = 0; i < 32; i++) left[i]
33.     = right[i];
34. for (i = 0; i < 32; i++)
35.     right[i] = xor2[i];
36. } //16 rounds end here
37. for (i = 0; i < 32; i++) temp[i] =
38.     right[i];
39. for (i = 32; i < 64; i++) temp[i] =
40.     left[i - 32];
41. inverse();
42. /* Obtaining the Cypher-Text into
43. final[1000]*/
44. k = 128;
45. d = 0;
46. for (i = 0; i < 8; i++) {
47. for (j = 0; j < 8; j++) {
48. d = d * inv[i][j] *
49. k = k / 2;
50. }
51. final[mc++] = (char)d;
52. k = 128;
53. d = 0;
54. } //for loop ends here
55. }
56. final[mc] = '\0';
57. char *final1 = new char[1000];
58. for (i = 0, j = strlen(Text);
59. i < strlen(Text); i++, j++)
60. final1[i] = final[j];
61. final1[i] = '\0';
62. return (final);
63. }
```

Decrypt(char *) 函数的原型表明，它接受一个字符指针作为参数，并返回另一个内存地址，因此其类型也是指针。这是一个负责解密或解码加密消息的函数。对于解密过程，所有步骤都相同，但选择密钥的方式不同。在解密期间，密钥的顺序是反向的。这意味着在解密密文时，将首先使用最后一个密钥，然后是倒数第二个密钥，依此类推。Encrypt(char *) 和 Decrypt(char *) 两个函数相同，但在 Decrypt(char *) 函数中调用的是 xor_oneD(round) 而不是 xor_oneE(round)。在先前选定的 16 个密钥中，xor_oneD(round) 以逆序选择密钥。这是加密和解密之间的主要区别。

### 5.5.17 Main() 函数

```cpp
1. int main() {
2. DES d1;
3. d1.keygen();
4. char *str = new char[1000];
5. cout << ">\nEnter a string : ";
6. cin >> str;
7. char *str1 = new char[1000];
8. str1 = d1.Encrypt(str);
9. cout << ">\nEncrypted Text: " << str1 << endl;
10. cout << ">\noutput Text: " << d1.Decrypt(str1) << endl;
11. }
```

main() 函数是大多数编程语言中的最高控制器。在本章中，使用 C++ 语言来演示 DES 加密-解密，并且像往常一样，该程序中也有一个 main() 函数。main() 函数首先创建 DES 类的一个对象；在本程序中，DES 是一个用于演示目的的用户定义类。DES 类的详细信息已在本章的前面部分讨论过。

现在，为了创建 DES 类的对象，keygen() 函数在第三行使用迄今已创建的对象被调用。然后，声明一个字符串变量来存储输入字符串，该字符串可以存储 1000 个字符。声明字符串变量后，字符串在第六行获取输入。在第八行，调用 Encrypt(char *) 函数来加密明文，并将加密后的消息存储到字符串变量 str1 中。第九行的语句显示了已存储在 str1 中的加密文本。最后，代码的第 10 行调用 Decrypt(char *) 函数，该函数返回解密后的明文，以便用户可以在屏幕上看到解密后的文本。最后，通过键盘输入一个明文字符串，然后对其进行加密和解密，以证明程序运行正常。





# 高级加密标准

ASIF UR RAHMAN, SAEF ULLAH MIAH, AND SAIFUL AZAD

## 目录

- 关键词 91
- 6.1 概述 91
- 6.2 历史 92
- 6.3 设计考量 93
- 6.4 AES 的基本操作 94
- 6.5 AES 的结构 100
- 6.6 密钥扩展概述 100
- 6.7 密钥扩展示例 103
- 6.8 加密 103
- 6.9 加密示例 104
- 6.10 解密 104
- 6.11 局限性 106
- 6.12 AES 的优缺点 106
- 6.13 实现 107
- 6.14 结论 126

## 关键词

- 高级加密标准
- 分组密码

## 6.1 概述

高级加密标准（AES）是一种著名的对称密钥算法，使用同一密钥对消息进行加密和解密。它通过使用更大且长度可变的密钥来克服数据加密标准（DES）密钥长度较小的局限性，该密钥可能需要 149 万亿年才能破解（假设一台机器每秒可尝试 255 个密钥——美国国家标准与技术研究院 [NIST]）。此外，它还解决了三重 DES（3DES）处理速度慢的问题，并且资源占用更低。因此，它被美国政府选为加密和解密标准。该标准在联邦信息处理标准（FIPS）中有描述。AES 现在被全球用于加密数字信息，包括金融、电信和政府数据。

AES 支持长度为 128、192 或 256 位的密钥来加密和解密 128 位的数据块。与其他分组密码技术一样，它基于置换和替换。其设计支持在硬件和软件中实现。此外，使用免版税，不同于某些商业加密算法。

## 6.2 历史

由于之前的加密标准（即 DES）存在局限性，NIST 正在寻找一种新的对称分组密码技术，可作为更强大的替代方案。在新提议的技术中，它寻找一种可支持多种密钥大小（即密钥长度）、能够在硬件和软件中高效运行，并能抵御各种攻击技术的密码。因此，于 1997 年 1 月 2 日启动了一项流程，发布了关于“开发高级加密标准联邦信息处理标准”的征求意见稿（RFC）。整个选择过程完全公开接受公众审查和评论，因为任何流程的完全透明度都能确保对设计进行最佳可能的分析。

在此流程中，NIST 于 1997 年 9 月 12 日公开征求新算法的候选者。第一届 AES 会议于 1998 年 8 月 20 日至 23 日举行。在该会议上，NIST 选出了 15 个 AES 候选算法，随后由世界密码学界（包括国家安全局 [NSA]）进行初步分析。所有选定的算法均在第二届 AES 会议上进行展示、分析和测试，该会议于 1999 年 3 月 22 日至 23 日举行。1999 年 8 月 9 日，NIST 选出五种算法进行深入分析：

- 1. MARS，由 IBM 团队提交
- 2. RC6，由 RSA Security 提交
- 3. Rijndael，由两位比利时密码学家 Joan Daemen 和 Vincent Rijmen 提交
- 4. Serpent，由 Ross Anderson、Eli Biham 和 Lars Knudsen 提交
- 5. Twofish，由包括 Bruce Schneier 在内的研究人员团队提交

最终，于 2000 年 10 月 2 日，由 Joan Daemen 和 Vincent Rijmen 提出的 Rijndael 被选为高级加密标准。2001 年 2 月 28 日，该算法被纳入 FIPS 发布的草案中。随后，它公开供公众审查 90 天。之后，它最终于 2001 年 12 月 6 日被收录在《联邦公报》中。

## 6.3 设计考量

AES 的主要设计目标之一是使其在硬件和软件中实现起来更简单。因此，与 DES 不同，它不再对位进行操作，而是对字节进行操作，这使得实现和解释更加容易。它通过多次重复相同的定义步骤来工作，这被称为轮数。每一轮包含多个处理步骤，其中包括一个使用从共享密钥生成的加密/解密子密钥的步骤。由于 AES 是一种迭代对称分组密码，它在参与加密和解密操作的两个通信方之间共享一个单一的秘密密钥。AES 中允许的密钥长度为 128、192 和 256 位。每个密钥都会被扩展，以便每一轮都可以使用单独的子密钥（w[i, j]，其中 i 和 j 提供字节范围）。AES 的轮数通常取决于密钥长度。表 6.1 中提到了密钥长度、状态中的列数和轮数之间的关系。例如，如果密钥长度（Nb）为 128 位或 16 字节或 4 个字，则列数（Nc）为 4，仅执行 10 轮（Nr），其中 Nb = 密钥长度/32。

| 密钥长度 ($N_k$) (1 个字 = 32 位/4 字节) | 状态中的列数 ($N_b$) | 轮数 ($N_r$) |
|---|---|---|
| 4 | 4 | 10 |
| 6 | 6 | 12 |
| 8 | 8 | 14 |

![](img/648975ece79a6ebc960543c56941acb9_115_0.png)

图 6.1 128 位密钥 AES 的状态，其中 $S_{r,c}$ 表示第 $r$ 行第 $c$ 列的一个字节。

与大多数加密算法一样，AES 是可逆的，这意味着完成加密所执行的步骤，可以按相反顺序执行类似步骤来完成解密。在下一节中，将通过示例详细说明 AES 的操作。

## 6.4 AES 的基本操作

在内部，所有 AES 操作都在一个称为 *状态* 的二维字节数组上执行。一个状态由四行和 $N_b$（表 6.1）列组成。因此，对于 128 位密钥，状态由四行四列组成，如图 6.1 所示。AES 基于五种基本操作：

- 1. **异或/独占或 (XOR)：** *异或或独占或* 是一种逻辑操作，当两个输入不同时输出 true（例如，一个为 true，另一个为 false）（表 6.2）。它由前缀运算符 $J$ 以及中缀运算符 XOR、EOR、EXOR、$\underline{\vee}$、$\oplus$、$\nrightarrow$ 和 $\neq$ 表示。

- 2. **替换 (SubByte)：** 一个字节被另一个字节替换。AES 使用查找表（也称为 $S$-box）来执行加密替换，并使用另一个 $S$-box（也称为逆 $S$-box）来执行解密。两个 $S$-box 分别

表 6.2 XOR 真值表

| 输入 | 输出 |
| :--- | :--- |
| 0 0 | 0 |
| 0 1 | 1 |
| 1 0 | 1 |
| 1 1 | 0 |

表 6.3 S-Box 查找表

| 序号 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 63 | 7C | 77 | 7B | F2 | 6B | 6F | C5 | 30 | 01 | 67 | 2B | FE | D7 | AB | 76 |
| 1 | CA | 82 | C9 | 7D | FA | 59 | 47 | F0 | AD | D4 | A2 | AF | 9C | A4 | 72 | C0 |
| 2 | B7 | FD | 93 | 26 | 36 | 3F | F7 | CC | 34 | A5 | E5 | F1 | 71 | D8 | 31 | 15 |
| 3 | 04 | C7 | 23 | C3 | 18 | 96 | 05 | 9A | 07 | 12 | 80 | E2 | EB | 27 | B2 | 75 |
| 4 | 09 | 83 | 2C | 1A | 1B | 6E | 5A | A0 | 52 | 3B | D6 | B3 | 29 | E3 | 2F | 84 |
| 5 | 53 | D1 | 00 | ED | 20 | FC | B1 | 5B | 6A | CB | BE | 39 | 4A | 4C | 58 | CF |
| 6 | D0 | EF | AA | FB | 43 | 4D | 33 | 85 | 45 | F9 | 02 | 7F | 50 | 3C | 9F | A8 |
| 7 | 51 | A3 | 40 | 8F | 92 | 9D | 38 | F5 | BC | B6 | DA | 21 | 10 | FF | F3 | D2 |
| 8 | CD | 0C | 13 | EC | 5F | 97 | 44 | 17 | C4 | A7 | 7E | 3D | 64 | 5D | 19 | 73 |
| 9 | 60 | 81 | 4F | DC | 22 | 2A | 90 | 88 | 46 | EE | B8 | 14 | DE | 5E | 0B | DB |
| A | E0 | 32 | 3A | 0A | 49 | 06 | 24 | 5C | C2 | D3 | AC | 62 | 91 | 95 | E4 | 79 |
| B | E7 | C8 | 37 | 6D | 8D | D5 | 4E | A9 | 6C | 56 | F4 | EA | 65 | 7A | AE | 08 |
| C | BA | 78 | 25 | 2E | 1C | A6 | B4 | C6 | E8 | DD | 74 | 1F | 4B | BD | 8B | 8A |
| D | 70 | 3E | B5 | 66 | 48 | 03 | F6 | 0E | 61 | 35 | 57 | B9 | 86 | C1 | 1D | 9E |
| E | E1 | F8 | 98 | 11 | 69 | D9 | 8E | 94 | 9B | 1E | 87 | E9 | CE | 55 | 28 | DF |
| F | 8C | A1 | 89 | 0D | BF | E6 | 42 | 68 | 41 | 99 | 2D | 0F | B0 | 54 | BB | 16 |

分别列于表 6.3 和 6.4 中。每个字节可由两个十六进制数字表示，其中第一个（从右侧）数字表示行，第二个数字表示列；在加密时对应 S-box 查找表，在解密时对应逆 S-box。例如，假设 {42} 是表示一个字节的十六进制值。这里，4 表示行号，2 表示列号，该位置上的值将替换此值，即 (2C)。

- 3. **旋转 (ShiftRows)：** 通过固定数量单元格旋转行来重新排列字节，从而执行简单的置换。它通过对状态的最后三行按不同偏移量进行循环左移来提供扩散。第 0 行



### 表 6.4 逆 S-盒查找表

| SN | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 52 | 09 | 6A | D5 | 30 | 36 | A5 | 38 | BF | 40 | A3 | 9E | 81 | F3 | D7 | FB |
| 1 | 7C | E3 | 39 | 82 | 9B | 2F | FF | 87 | 34 | 8E | 43 | 44 | C4 | DE | E9 | CB |
| 2 | 54 | 7B | 94 | 32 | A6 | C2 | 23 | 3D | EE | 4C | 95 | 0B | 42 | FA | C3 | 4E |
| 3 | 08 | 2E | A1 | 66 | 28 | D9 | 24 | B2 | 76 | 5B | A2 | 49 | 6D | 8B | D1 | 25 |
| 4 | 72 | F8 | F6 | 64 | 86 | 68 | 98 | 16 | D4 | A4 | 5C | CC | 5D | 65 | B6 | 92 |
| 5 | 6C | 70 | 48 | 50 | FD | ED | B9 | DA | 5E | 15 | 46 | 57 | A7 | 8D | 9D | 84 |
| 6 | 90 | D8 | AB | 00 | 8C | BC | D3 | 0A | F7 | E4 | 58 | 05 | B8 | B3 | 45 | 06 |
| 7 | D0 | 2C | 1E | 8F | CA | 3F | 0F | 02 | C1 | AF | BD | 03 | 01 | 13 | 8A | 6B |
| 8 | 3A | 91 | 11 | 41 | 4F | 67 | DC | EA | 97 | F2 | CF | CE | F0 | B4 | E6 | 73 |
| 9 | 96 | AC | 74 | 22 | E7 | AD | 35 | 85 | E2 | F9 | 37 | E8 | 1C | 75 | DF | 6E |
| A | 47 | F1 | 1A | 71 | 1D | 29 | C5 | 89 | 6F | B7 | 62 | 0E | AA | 18 | BE | 1B |
| B | FC | 56 | 3E | 4B | C6 | D2 | 79 | 20 | 9A | DB | C0 | FE | 78 | CD | 5A | F4 |
| C | 1F | DD | A8 | 33 | 88 | 07 | C7 | 31 | B1 | 12 | 10 | 59 | 27 | 80 | EC | 5F |
| D | 60 | 51 | 7F | A9 | 19 | B5 | 4A | 0D | 2D | E5 | 7A | 9F | 93 | C9 | 9C | EF |
| E | A0 | E0 | 3B | 4D | AE | 2A | F5 | B0 | C8 | EB | BB | 3C | 83 | 53 | 99 | 61 |
| F | 17 | 2B | 04 | 7E | BA | 77 | D6 | 26 | E1 | 69 | 14 | 63 | 55 | 21 | 0C | 7D |

![](img/648975ece79a6ebc960543c56941acb9_117_0.png)

### 图 6.2 AES 的移行操作。

状态不进行移位，第 1 行移位 1 字节，第 2 行移位 2 字节，第 3 行移位 3 字节。该操作如图 6.2 所示。

在解密情况下，执行逆移行（InvShiftRows），其过程与 ShiftRows 类似，只是移位方向向右。

- 4. 混合列（MixColumn）：它对每个列单独进行操作，其中列的一个字节被映射为该列所有四个字节的函数所得的新值。状态的每个列都通过在伽罗瓦域 2^8（也表示为 GF(2^8)）中与一个 4 × N_b 矩阵相乘来替换。此背后的数学原理超出了本书的范围。图 6.3 给出了 128 位密钥的示例矩阵。

第一个结果字节是通过将状态列的四个值与矩阵第一行的四个值相乘计算得出的。然后将每次乘法的结果进行异或运算，以生成 1 个字节，如下所示：

```
S_{0,0} = (S_{0,0}*2) XOR (S_{1,0}*3) XOR (S_{2,0}*1) XOR (S_{3,0}*1)
```

该过程对状态中所有列的每个字节重复执行，直到没有更多状态列。作为该乘法的结果，第一列中的四个字节被以下内容替换：

```
S_{0,0} = (S_{0,0}*2) XOR (S_{1,0}*3) XOR (S_{2,0}*1) XOR (S_{3,0}*1)
S_{1,0} = (S_{0,0}*1) XOR (S_{1,0}*2) XOR (S_{2,0}*3) XOR (S_{3,0}*1)
S_{2,0} = (S_{0,0}*1) XOR (S_{1,0}*1) XOR (S_{2,0}*2) XOR (S_{3,0}*3)
S_{3,0} = (S_{0,0}*3) XOR (S_{1,0}*1) XOR (S_{2,0}*1) XOR (S_{3,0}*2)
```

该乘法值也可以通过使用以十六进制数表示并用十六进制数字索引的两表查找来实现。它们分别称为 L 表和 E 表，如表 6.5 和表 6.6 所示。

![](img/648975ece79a6ebc960543c56941acb9_118_0.png)

### 图 6.3 128 位密钥状态及其乘法矩阵。

### 表 6.5 L 表

| SN | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 00 | 19 | 01 | 32 | 02 | 1A | C6 | 4B | C7 | 1B | 68 | 33 | E | DF | 03 |
| 1 | 64 | 04 | E0 | 0E | 34 | 8D | 81 | EF | 4C | 71 | 08 | C8 | F8 | 69 | 1C | C1 |
| 2 | 7D | C2 | 1D | B5 | F9 | B9 | 27 | 6A | 4D | E4 | A6 | 72 | 9A | C9 | 09 | 78 |
| 3 | 65 | 2F | 8A | 05 | 21 | 0F | E1 | 24 | 12 | F0 | 82 | 45 | 35 | 93 | DA | 8E |
| 4 | 96 | 8F | DB | BD | 36 | D0 | CE | 94 | 13 | 5C | D2 | F1 | 40 | 46 | 83 | 38 |
| 5 | 66 | DD | FD | 30 | BF | 06 | 8B | 62 | B3 | 25 | E2 | 98 | 22 | 88 | 91 | 10 |
| 6 | 7E | 6E | 48 | C3 | A3 | B6 | 1E | 42 | 3A | 6B | 28 | 54 | FA | 85 | 3D | BA |
| 7 | 2B | 79 | 0A | 15 | 9B | 9F | 5E | CA | 4E | D4 | AC | E5 | F3 | 73 | A7 | 57 |
| 8 | 4F | 58 | A8 | 50 | 4F | EA | D6 | 74 | 4F | AE | E9 | D5 | E7 | E6 | AD | E8 |
| 9 | 2C | D7 | 75 | 7A | EB | 16 | 0B | F5 | 59 | CB | 5F | B0 | 9C | A9 | 51 | A0 |
| A | 7F | 0C | F6 | 6F | 17 | C4 | 49 | EC | D8 | 43 | 1F | 2D | AA | 76 | 7B | B7 |
| B | CC | BB | 3E | 5A | FB | 60 | B1 | 86 | 3B | 52 | A1 | 6C | A4 | 55 | 29 | 9D |
| C | 97 | B2 | 87 | 90 | 61 | BE | DC | FC | BC | 95 | CF | CD | 37 | F8 | 5B | D1 |
| D | 53 | 39 | 84 | 3C | 41 | A2 | 6D | 47 | 14 | 2A | 9E | 5D | 56 | F2 | D3 | AB |
| E | 44 | 11 | 92 | D9 | 23 | 20 | 2E | 89 | B4 | 7C | B8 | 26 | 77 | 99 | E3 | A5 |
| F | 67 | 4A | ED | DE | C5 | 31 | FE | 18 | 0D | 63 | 8C | 80 | C0 | F7 | 70 | 07 |

### 表 6.6 E 表

| SN | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 01 | 03 | 05 | 0F | 11 | 33 | 55 | FF | 1A | 2E | 72 | 96 | A1 | F8 | 13 | 35 |
| 1 | 5F | E1 | 38 | 48 | D8 | 73 | 95 | A4 | F7 | 02 | 06 | 0A | 1E | 22 | 66 | AA |
| 2 | E5 | 34 | 5C | E4 | 37 | 59 | EB | 26 | 6A | BE | D9 | 70 | 90 | AB | E6 | 31 |
| 3 | 53 | F5 | 04 | 0C | 14 | 3C | 44 | CC | 4F | D1 | 68 | BB | D3 | 6E | B2 | CD |
| 4 | 4C | D4 | 67 | A9 | E0 | 3B | 4D | D7 | 62 | A6 | F1 | 08 | 18 | 28 | 78 | 88 |
| 5 | 83 | 9E | B9 | D0 | 6B | BD | DF | 7F | 81 | 98 | B3 | CE | 49 | DB | 76 | 9A |
| 6 | B5 | C4 | 57 | F9 | 10 | 30 | 50 | F0 | 0B | 1D | 27 | 69 | BB | D6 | 61 | A3 |
| 7 | FE | 19 | 2B | 7D | 87 | 92 | AD | EC | 2F | 71 | 93 | AE | E9 | 20 | 60 | A0 |
| 8 | FB | 16 | 3A | 4E | D2 | 6D | B7 | C2 | 5D | E7 | 32 | 56 | FA | 15 | 3F | 41 |
| 9 | C3 | 5E | E2 | 3D | 47 | C9 | 40 | C0 | 5B | ED | 2C | 74 | 9C | BF | DA | 75 |
| A | 9F | BA | D5 | 64 | AC | 9E | 2A | 7E | 82 | 90 | BC | DF | 7A | 8E | 89 | 80 |
| B | 9B | B6 | C1 | 58 | E8 | 23 | 65 | AF | EA | 25 | 6F | B1 | C8 | C3 | C5 | 54 |
| C | FC | 1F | 21 | 63 | A5 | F4 | 07 | 09 | 1B | 2D | 77 | 99 | B0 | CB | 46 | CA |
| D | 45 | CF | 4A | DE | 79 | 88 | 86 | 91 | A8 | E3 | 3E | 42 | C6 | 51 | F3 | 0E |
| E | 12 | 36 | 5A | EE | 29 | 7B | 8D | 8C | 8F | 8A | 85 | 94 | A7 | F2 | 0D | 17 |
| F | 39 | 4B | DD | 7C | 84 | 97 | A2 | FD | 1C | 24 | 6C | B4 | C7 | 52 | F6 | 01 |

两个十六进制数字。第一个数字用作行索引，最后一个数字用作 L 表的列索引。然后，从 L 表中获取的两个值相加，结果为另一个字节。所得字节用于从 E 表中查找，遵循与 L 表类似的过程。例如，假设被乘的两个十六进制值为 87*02。首先，我们需要查找 L 表以找到替换值，即 74 和 19。然后，将获取的两个值相加，在本例中为 8D。如果相加值大于 FF，则需要从相加值中减去 FF。最后一步是在 E 表上查找加法结果。请注意，任何数乘以 1 都等于其本身，不需要经过上述过程，例如，87*1 = 87。

加密期间混合列（MixColumn）的示例如下所示：

```
Input = 87 6E 46 A6
S_{0,0} = (87*2) XOR (6E*3) XOR (46*1) XOR (A6*1)
= E(L(87) + L(02)) XOR E(L(6E) + L(03)) XOR 46 XOR A6
= E(8D) XOR E(3E) XOR 46 XOR A6
= 15 XOR B2 XOR 46 XOR A6
= 47
```

同样，可以计算状态的其他值。在解密情况下，使用逆混合列（InvMixColumn）技术，其过程与混合列（MixColumn）相同，但乘法是在不同的乘法矩阵上执行。逆混合列（InvMixColumn）使用表 6.7 所示的乘法矩阵。

### 表 6.7 逆乘法矩阵

| 0E | 0B | 0D | 09 |
| 09 | 0E | 0B | 0D |
| 0D | 09 | 0E | 0B |
| 0B | 0D | 09 | 0E |





![](img/648975ece79a6ebc960543c56941acb9_121_0.png)

### 6.4 AddRoundKey

这是一个简单的操作，其中状态的每个字节与轮密钥的每个字节进行异或运算，轮密钥是扩展密钥的一部分。在下一节中，详细阐述了 AES 的密钥扩展技术。图 6.4 说明了 AddRoundKey 转换的技术。

## 6.5 AES 的结构

图 6.5 说明了 AES 的基本加密和解密结构。此处考虑 128 位密钥长度。因此，加密和解密都必须经过 10 轮才能产生所需输出。192 位密钥有 12 轮，256 位密钥有 14 轮。从图中可以观察到，每轮通常执行四个操作：(1) SubBytes/InvSubBytes，（2）ShiftRows/InvShiftRows，（3）MixColumns/InvMixColumns，以及（4）AddRoundKey。其中一个是置换，其他三个是替换。但是，最后一轮仅包含三个操作，不包括 MixColumns/InvMixColumns。扩展密钥仅由 AddRoundKey 操作使用。每个操作都易于逆转，因此在硬件和软件中都易于实现。与大多数分组密码类似，解密算法以逆序使用密钥。

## 6.6 密钥扩展概述

如前所述，由于 AES 支持对称密钥，双方必须共享一个密钥。AES 在选择密钥长度方面提供灵活性。密钥长度可以是 128、192 或 256 位。由于每轮使用新的子密钥，在加密或解密之前，必须根据轮数扩展密钥。此过程称为密钥扩展。

密钥扩展例程接受大小为 $N_k$ 的输入密钥，并生成大小为 $N_k \times (N_r + 1)$ 的线性数组，其中状态的列数为 $N_k$，轮数 $N_r$ 取决于密钥长度 $N_k$。

![](img/648975ece79a6ebc960543c56941acb9_122_0.png)

图 6.5 AES 加密和解密技术。

例如，当 \(N_k\) 为 4 时，\(N_r\) 为 10，如表 6.1 所示。让我们将扩展密钥中的一个字表示为 w[i]，其中 i 是该密钥的第 i 个字。算法 6.1 显示了密钥扩展算法。

### 算法 6.1: KeyExpansion(key)

```
Begin
    word temp;
    for i <- 0 to (Nk - 1)
        w[i] <- ((unsigned char) key[4*i] << 24) |
                ((unsigned char) key[4*i+1] << 16) |
                ((unsigned char) key[4*i+2]<<8) |
                ((unsigned char) key[4*i+3]) ;
    end for
    for i <- (Nk - 1) to Nb x Nk,
        temp = w[i-1];
        if (i mod Nk == 0)
            temp = SubWord(RotWord(temp)) ⊕
            (Rcon[i/Nk] << 24);
        else if (Nk > 6 and (i mod Nk) == 4)
            temp = SubWord(temp);
        end if
        w[i] = w[i-Nk] ⊕ temp;
    end for
End
```

- 1. **RotWord**：此函数对 4 个字节执行循环移位，类似于移位行函数，例如，0, 1, 2, 3 变为 1, 2, 3, 0。
- 2. **SubWord**：它执行类似的转换，如 SubByte 操作中所述。它利用 S-box 表替换一个字节。
- 3. **与轮常数（Rcon）异或**：在密钥扩展的每一轮中，函数 1 和函数 2 得到的结果与轮常数值 Rcon[j] 进行异或运算。这些值如表 6.8 所示。

| 轮[j] | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Rcon[j] | 01 | 02 | 04 | 08 | 10 | 20 | 40 | 80 | 1B | 36 |

## 6.7 密钥扩展示例

假设双方共享的密钥是 aes 128 通行密钥，长度为 128 位。因此，对于此密钥长度，Nk 为 4，Nb 为 4，Nr 为 10。图 6.6 显示了密钥的十六进制表示。

此密钥用于将密钥扩展到 Nk × (Nr + 1) 字节，在本示例中为 44 字节。步骤的详细描述在前面的部分中介绍过。在本节中，我们演示如何计算第一轮的轮密钥，即 w[4, 7]，在给定 w[0, 3] 的情况下。从图 6.6 中，我们得到

```
w[0] = 1A91F720
w[1] = 5E456706
w[2] = A25B66DE
w[3] = 5F145988
```

| W[] | W[i-1] 或 TEMP | RotWord 之后 | SubWord 之后 | Rcon[i] | 与 Rcon 异或之后 | W[i-4] 之后 | W[i] = TEMP XOR W[i-4] |
|---|---|---|---|---|---|---|---|
| 4 | 5F145988 | 1459885F | FACB4CAC | 10000000 | EACB4CAC | 1A91F720 | E15A33EF |
| 5 | E15A33EF | 5A33EFE1 | EC3D0FF8 | 10000000 | AEC3D0FF | 5E456706 | BFF154E9 |
| 6 | BFF154E9 | 1F54E9BF | C0201E08 | 10000000 | D0201E08 | A25B66DE | 10D43237 |
| 7 | 10D43237 | 4432371D | 1B239444 | 10000000 | 0B239444 | 5F145988 | 42506BBF |

通过重复类似的过程，生成扩展密钥的其余字。

## 6.8 加密

在 AES 中，明文必须经过 Nr 轮才能生成密文。同样，每轮包含四个不同的操作。一个操作是置换，其他三个是替换。它们是 (1) SubBytes，（2）ShiftRows，（3）MixColumns，

| 1A | 5E | A2 | 5F |
|---|---|---|---|
| 91 | 45 | 5B | 14 |
| F7 | 67 | 66 | 59 |
| 20 | 06 | DE | 88 |

图 6.6 密钥的十六进制值表示。

和 (4) AddRoundKey。所有这些操作之前已详细介绍。算法 6.2 对加密算法进行了高级描述。

### 算法 6.2: Encryption (PlainText)

```
Begin
    State = plainText
    1. KeyExpansion
    2. AddRoundKey (State, ExpandedKey[0] )
    3. for r <- 1 to (Nr - 1)
        a. SubBytes (State, S-box)
        b. ShiftRows (State)
        c. MixColumns (State)
        d. AddRoundKey (State, ExpandedKey[r] )
    end for
    4. SubBytes (State, S-box)
    5. ShiftRows (State)
    6. AddRoundKey (State, ExpandedKey[Nr] )
End
Out = CipherText
```

## 6.9 加密示例

假设我们要加密的明文是 _待加密字符串_，使用第 6.7 节中所述的密钥。要加密，将此字符串复制到状态中，十六进制表示如图 6.7 所示。各轮的步骤及其对应的值以表格形式在表 6.9 中描绘。

## 6.10 解密

解密例程将加密字符串/状态作为输入或加密例程的输出，并执行逆操作。

| 73 | 66 | 20 | 72 |
|---|---|---|---|
| 74 | 67 | 65 | 79 |
| 72 | 20 | 6e | 70 |
| 69 | 32 | 63 | 74 |

| 轮数 | 轮开始 | SubBytes 之后 | ShiftRows 之后 | MixColumns 之后 | 轮密钥值 | 轮输出 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 输入 | 73662072 | | | | 1A5EA25F | 6930B82D |
| | 74676579 | | | | 91455B14 | E52236ED |
| | 72206E70 | | | | F7676659 | 85470829 |
| | 69326374 | | | | 2006DE88 | 4934B0FC |
| 1 | 6930B82D | F94013D8 | F9041308 | C75BEDD1 | E1BF1D42 | 26E4F043 |
| | E52236ED | DD93B23C | 9B823C09 | 24B4D1F0 | 5A1F4450 | 7EA895A0 |
| | 85470829 | 97A30095 | 30A597A0 | C1A32D24 | E354326B | F2E100BF |
| | 4934B0FC | 381B74B0 | B03B187A | C86DAEEF | EFE937BF | 27849941 |
| 2 | 26E4F043 | F7698C1F | A7698C1A | B36BEE6F | B00F1250 | 03677C3F |
| | 7EA895A0 | F3622AE0 | 622EA0F3 | 15E988D0 | 25347E2E | 3003F6F1 |
| | F2E100B8 | 89B66308 | 6308B9BB | CD1C84AD | 3B67D536 | F673099B |
| | 27849941 | CFC5EE83 | B3C5CFEE | 1E1A58A1 | C32A1DA2 | D3D34503 |
| 3 | 03677C3F | 7885B075 | 7885B075 | 1202C507 | 858498C8 | 97885DCF |
| | 3003F6F1 | 046642A1 | 6642A104 | 93F2CB99 | 2014A644 | B3E64FD3 |
| | F673099B | 42B83514 | 351442B8 | 4B9799C6 | 016E3305 | FBD9AAC3 |
| | D3D34503 | C1046E7B | 7B01046E | 285B20C8 | 90BAA705 | B8E187CD |
| 4 | 97885DCF | 8B4C4C8A | B84C4C8A | 9346C59A | 5BD14981 | C8978C1B |
| | B3E64FD3 | 6DB8E466 | 86E46660 | DD9C691B | 4B51357F | 96985C67 |
| | FBD9AAC3 | 0F35AC2E | AC2E0F35 | 99AB27B4 | 6A043732 | F3AC1086 |
| | B8E187CD | C6CF17BD | BD6CF17B | C02556F3 | 7B825660 | B8E73393 |
| 5 | C8978C1B | E88644AF | E88644AF | 1F7DC5BC | 99480180 | E8B5C43C |
| | 96985C67 | 904B4645 | 464B8590 | FBDC6FF6 | 68390C73 | 95B548AC |
| | F3AC1086 | 0091CA44 | CA440091 | 5FE55C58 | BABE89BB | E4E005E3 |
| | B8E73393 | 63C493DC | DC6C94C3 | 0C511776 | 74B6D3B3 | 78C34C45 |
| 6 | E8B5C43C | 19051CEB | 19051CEB | 3568EC4A | 376E7FF4 | 03153959 |
| | 95B548AC | 24972D64 | 972D642A | 8F007EB8 | 82BB70C4 | DDB8C79C |
| | E4E005E3 | 69003011 | 31116909 | 790599F7 | D76E05B8 | AE67C9AC |
| | 78C34C45 | BC111CA6 | A6CB111C | E830B83D | B9DDCF6F | 5134D752 |
| 7 | 03153959 | 7859DDCB | 7859DDCB | 658E6BF1 | 6A146894 | 0F940A25 |
| | 0D8BC97C | 7D7AED10 | BAD010D7 | 75B1D380 | B800B773 | CE8164F3 |
| | AE67C9AC | E45D86B1 | 691E4F50 | 6D537AE | 7F16FAD | 99C3C103 |
| | 5134D752 | D11B0D00 | D001180E | D1E1BBDD | AF4071C3 | 7EBC7ECE |
| 8 | 0F940A25 | 76B8F23F | 76B8F23F | 8D26A810 | 657118AE | 65E729CE |
| | CE8164F3 | 8B0C4300 | 0C43008B | 04D6DF86 | 2E2E99EA | 436EF66C |
| | 99C3C103 | EE278E7B | 7B87EE2E | 00CD31B9 | 02142E4F | 0E173F36 |
| | 7EBC7ECE | FE3C6A8B | BF3AE6C5 | E3164973 | 8D2D5142 | 6E3B8F31 |
| 9 | 6E57B29E | 9F5B370B | 9F5B370B | 9BAD0789 | F988921C | 62254595 |
| | 436EF66C | 1494F250 | 94F2501A | 23869375 | AA41D0F7 | 89028E82 |
| | 0E173F36 | ABF0C342 | C342ABF0 | FC271729 | 2E340897 | E11DCEBE |
| | 6E3B8F31 | 9FE241C7 | 7F9E24A1 | 73CB7D75 | 94B89EA4 | E77195DF |
| 10 | 62254595 | AA436E2A | AA436E2A | | A27FBD41 | 0011033B |
| | 89028E82 | 77711913 | 771913A7 | | 22A60BAD | 55BFABE8 |
| | E11DCEBE | B84BA8AE | BAEFAB44 | | 820B60F7 | 08169853 |
| | E77195DF | 9FA32A9E | 39EA432A | | 0BB159F3 | 9625FA09 |





每个步骤的状态值将是加密状态值的相反值。同样，解密算法的更高级别描述在算法 6.3 中给出。

### 算法 6.3：解密 (CipherText)

```
Begin
State = CipherText
1. KeyExpansion
2. AddRoundKey (State, ExpandedKey[0])
3. for r <- (Nr - 1) to 1
a. InverseShiftRows (State)
b. InverseSubBytes (State, S-box)
c. AddRoundKey (State, ExpandedKey[r])
d. InverseMixColumns (State)
end for
4. InverseSubBytes (State, S-box)
5. InverseShiftRows (State)
6. AddRoundKey (State, ExpandedKey[Nr])
out = PlainText
End
```

## 6.11 局限性

在我们的实现中，密钥选择没有限制；对于此 AES 实现，未识别出任何弱密钥或半弱密钥。此处的实现仅涵盖电子代码本 (ECB) 加密模式。

## 6.12 AES 的优缺点

实际上，AES 有许多优点，而非明显的缺点。由于 AES 在 DES 之后开发，所有已知的 DES 攻击都已在 AES 上进行了测试，且所有测试结果均令人满意。由于其密钥长度更大，AES 比 DES 更能抵御暴力攻击。AES 不易受到统计攻击，并且已证明使用常见技术无法对 AES 密文进行统计分析。截至目前，尚未发现针对 AES 的差分攻击和线性攻击。AES 最好的部分在于，其使用的算法非常简单，可以使用廉价处理器和最少内存轻松实现。

另一方面，AES 需要比 DES 更多的处理和更多的通信轮次，我们几乎不能说这是 AES 的缺点。

## 6.13 实现

```cpp
#include<iostream>
#include<vector>
#include<fstream>
#include<string>
#include<sstream>
using namespace std;

#define word unsigned int
#define byte unsigned char

class AES
{
    vector<word> ExpandedKey;
    int Nk, //width of key block
    Nr, //number of round
    Nb; //block size
    static const byte S_Box[256];
    static const byte Si_Box[256];
    static const byte Rcon[30];
    static const byte ColMixMatrix[4][4];
    static const byte InvColMixMatrix[4][4];
    static const byte AlogTable[256];
    static const byte LogTable[256];
    string cipherText;
    byte state[4][4];

#ifdef _KEY_TEST__
    fstream in;
#endif

#ifdef _TEST_STATE__
    fstream stest_fin;
#endif

byte Mul(byte a, byte b);
void MixColumns();
void ShiftRows();
void SubBytes();
byte SubByte(byte oneByte);
word SubWord(word val);
word RotWord(word val);

void InvMixColumns();
void InvShiftRows();
byte InvSubByte(byte oneByte);
void InvSubBytes();

void AddRoundKey(int roundNo);
void KeyExpansion(string key);
string ToString();

public:
static enum KeySize {AES128 = 128, AES192 = 192,
AES256 = 256};
AES(string key, int bitSize);
~AES();
void Encrypt(string plainText);
string GetCipherText();
void Decrypt(string cipherText);
};

#include "AES.h"
byte AES::Mul(byte a, byte b)
{
if(a && b)
return AlogTable[(unsigned char) LogTable[a] + (unsigned char) LogTable[b]]%255;
return 0;
}
void AES::InvMixColumns()
{
byte temp[4];
for(int c = 0; c < Nb; c ++)
{
//4 rows and Nb columns to store temp mix col value
for(int r = 0; r < 4; r ++)
{
    temp[r] = Mul(InvColMixMatrix[r][0],
    (state[0][c]) )
    ^ Mul(InvColMixMatrix[r][1], (state[1][c]))
    ^ Mul(InvColMixMatrix[r][2], (state[2][c]))
    ^ Mul(InvColMixMatrix[r][3],(state[3][c]));
}

state[0][c] = temp[0];
state[1][c] = temp[1];
state[2][c] = temp[2];
state[3][c] = temp[3];
}
}

void AES::MixColumns()
{
byte temp[4];
for(int c = 0; c < Nb; c ++)
{
//4 rows and Nb columns to store temp mix
//col value
for(int r = 0; r < 4; r ++)
{
    temp[r] = Mul(ColMixMatrix[r][0],
    (state[0][c]) )
    ^ Mul(ColMixMatrix[r][1], (state[1][c]))
    ^ Mul(ColMixMatrix[r][2], (state[2][c]))
    ^ Mul(ColMixMatrix[r][3],(state[3][c]));
}

state[0][c] = temp[0];
state[1][c] = temp[1];
state[2][c] = temp[2];
state[3][c] = temp[3];
}
}

void AES::InvShiftRows()
{
    //row is always 4
    for(int r = 0; r < 4; r ++)
    {
        byte temp[4];
        temp[0] = state[r][0];
        temp[1] = state[r][1];
        temp[2] = state[r][2];
        temp[3] = state[r][3];
        for(int c = 0; c < Nb; c ++)
        {
            state[r][(r+c) % Nb] = temp[c];
        }
    }
}

void AES::ShiftRows()
{
    //row is always 4
    for(int r = 0; r < 4; r ++)
    {
        byte temp[4];
        for(int c = 0; c < Nb; c ++)
        {
            temp[c] = state[r][(r+c) % Nb];
        }
    //temp[0] = state[r][(r+0) % Nb];
    //temp[1] = state[r][(r+1) % Nb];
    //temp[2] = state[r][(r+2) % Nb];
    //temp[3] = state[r][(r+3) % Nb];
    state[r][0] = temp[0];
    state[r][1] = temp[1];
    state[r][2] = temp[2];
    state[r][3] = temp[3];
    }
}

byte AES::InvSubByte(byte oneByte)
{
//one byte represent in hex (xy) x is row
//index and y is column index
return Si_Box[oneByte];
}

void AES::InvSubBytes()
{
for(int i = 0; i < 4; i ++)
{
for(int j = 0; j < Nb; j ++)
{
state[i][j] = InvSubByte(state[i][j]);
}
}
}

void AES::SubBytes()
{
for(int i = 0; i < 4; i ++)
{
for(int j = 0; j < Nb; j ++)
{
state[i][j] = SubByte(state[i][j]);
}
}
}

byte AES::SubByte(byte oneByte)
{
//one byte represent in hex (xy) x is row
//index and y is column index
return S_Box[oneByte];
}

word AES::SubWord(word val)
{
byte oneByte;
word res = 0;
for(int i = 0; i < 4; i ++)
{
res = res << 8;
oneByte = (val >> 24) & 0xFF;
res = res | SubByte(oneByte);
val = val << 8;
}
return res;
}

word AES::RotWord(word val)
{
    word res = val << 8;
    res = res | (val >> 24);
    return res;
}

void AES::AddRoundKey(int roundNo)
{
    for(int col = 0; col < Nb; col++)
    {
        word roundKeyVal = ExpandedKey
            [(roundNo*Nb)+col];
        for(int row = 3; row > 0; row-- )
        {
            state[row][col] ^= (roundKeyVal & 0xFF);
            roundKeyVal = roundKeyVal >> 8;
        }
    }
}

AES::~AES()
{
    #ifdef _KEY_TEST__
    if(in)
        in.close();
    }

    #endif
    #ifdef _TEST_STATE__
    if(stest_fin)
        stest_fin.close();
    #endif
}

AES::AES(string key, int bitSize)
{
    Nr = bitSize/32 + 6;
    Nk = bitSize/32;
    Nb = 4;//always 4
    ExpandedKey.resize(Nk*(Nr+1));

#ifdef _TEST_STATE_
stest_fin.open("128_enc_test.txt", ios::in);
if(!stest_fin )
{
    cout << "Cannot open" << endl;
    exit(1);
}
#endif//_Debug_

#ifdef _KEY_TEST_
in.open("128_key_test.txt", ios::in);
if(!in )
{
    cout << "Cannot open" << endl;
    exit(1);
}
#endif//_Debug_
KeyExpansion(key);
}

void AES::KeyExpansion(string key)
{
    word temp;
    for(int i = 0; i < Nk; i ++)
    {
        ExpandedKey [i] = ((unsigned char) key[4*i]
        << 24 ) |
        ((unsigned char)
        key[4*i+1] << 16 ) |
        ((unsigned char)
        key[4*i+2] << 8 ) |
        ((unsigned char)
        key[4*i+3]);
        cout << hex << ExpandedKey[i] << endl;
    }
    for(int i = Nk; i < Nk*(Nr+1); i++)
    {
        temp = ExpandedKey[i-1];
        if(i% Nk == 0)
        {
            temp = SubWord(RotWord(temp)) ^
            (Rcon[i/Nk] << 24 );
        }
        else if(Nk > 6 && i%Nk == 4)
        {
            temp = SubWord(temp);
        }
        ExpandedKey[i] = ExpandedKey[i-Nk] ^ temp;

#ifdef _KEY_TEST_
    int x;
    string inpHexVal;
    std::stringstream exKeyHexVal;
    in >> x >> inpHexVal;
    exKeyHexVal << hex <<
    ExpandedKey[i];
    if (x == 1 && inpHexVal ==
    exKeyHexVal.str() && 0)
    cout << i << " : ok" << endl;
    else
    {
        temp = ExpandedKey[i-1];
        if(i% Nk == 0)
        {
            ofstream out ("keyval.txt", ios::app);
            out << dec << i << ":not ok:" << endl;
            out << "temp:" << hex << temp << endl;
            out << "rot:" << hex << RotWord(temp) << endl;
            out << "sub:" << hex << SubWord(RotWord(temp)) << endl;
            out << "After xor Rcon:" << hex << (SubWord(RotWord((temp)) ^ (Rcon[i/Nk] << 24)) << endl;
            out << "Rcon: " << hex << (Rcon[i/Nk] <<24) << endl;
            out << "W[i-nk] :" << hex << ExpandedKey[i-Nk] << endl;
            out << "final :" << hex << ExpandedKey[i]


<< " 和 " << inHexVal
<< ", " << exKeyHexVal.str() << endl << endl << endl;
out.close();
}
else if (Nk > 6 && i % Nk == 4)
{
    ofstream out("keyval.txt", ios::app);
    out << i << " : 不正常。" << endl;
    out << "temp : " << chex << temp << endl;
    out << " sub : " << chex << SubWord(temp) << endl;
    out << "最终 : " << chex << ExpandedKey[i] << endl << endl << endl;
    out.close();
}
else
{
    ofstream out("keyval.txt", ios::app);
    out << dec << i << " : 不正常 : " << endl;
    out << "temp : " << chex << temp << endl;
    out << "W[i-nk] : " << hex << ExpandedKey[i - nk] << endl;
    out << "最终 : " << chex << ExpandedKey[i] << " 和 " << inHexVal << ", " << exKeyHexVal.str() << endl << endl << endl;
}
#endif // _DEBUG_
}

#ifdef _DEBUG_
void printState()
{
    ofstream out("enc_step.txt", ios::app);
    for (int i = 0; i < 4; i++)
    {
        for (int j = 0; j < Nb; j++)
        {
            out << hex << (int)state[i][j] << "";
        }
        out << endl;
    }
    out << endl << endl;
}
#endif // _DEBUG_

#ifdef _TEST_STATE_
void testState(int round)
{
    cout << round << endl;
    for (int i = 0; i < 4; i++)
    {
        int x;
        stest_fin >> x;
        for (int j = 0; j < Nb; j++)
        {
            string inpHexVal;
            std::stringstream exKeyHexVal;
            stest_fin >> inpHexVal;
            exKeyHexVal << hex << (int)state[i][j];
            if (x == round && inpHexVal == exKeyHexVal.str())
                cout << " 正常";
            else
            {
                cout << " 不正常 " << inpHexVal << " " << exKeyHexVal.str() << endl;
            }
        }
        cout << endl;
    }
    cout << endl << endl;
}
#endif // _TEST_STATE_

void AES::Encrypt(string plainText)
{
    if ((plainText.length() % (4 * Nb)) != 0)
        plainText.append((4 * Nb) - (plainText.length() % (4 * Nb)), '\0');
    int count = 0;
    while (count < plainText.length())
    {
        // 将一个块复制到状态中
        for (int c = 0; c < Nb; c++)
        {
            for (int r = 0; r < 4; r++)
                state[r][c] = plainText[count + (c * Nb) + r];
        }
        AddRoundKey(0);

#ifdef _DEBUG_
        cout << "添加轮密钥 0 后" << endl;
        printState();
#endif // _DEBUG_

        int i;
        for (i = 1; i < Nr; i++)
        {
#ifdef _TEST_STATE_
            cout << i << endl;
            testState(i);
#endif // _TEST_STATE_
            SubBytes();
#ifdef _DEBUG_
            cout << "字节替换后 " << dec << i << endl;
            printState();
#endif // _DEBUG_

            ShiftRows();
#ifdef _DEBUG_
            cout << "行移位后 " << dec << i << endl;
            printState();
#endif // _DEBUG_

            MixColumns();
#ifdef _DEBUG_
            cout << "列混合后 " << dec << i << endl;
            printState();
#endif // _DEBUG_

            AddRoundKey(i);
#ifdef _DEBUG_
            cout << "添加轮密钥 " << i << endl;
            printState();
#endif // _DEBUG_
            // exit (1);
        }

        SubBytes();
#ifdef _DEBUG_
        cout << "轮字节替换" << dec << i << endl;
        printState();
#endif // _DEBUG_

        ShiftRows();
#ifdef _DEBUG_
        cout << "轮行移位" << dec << i << endl;
        printState();
#endif // _DEBUG_
        AddRoundKey(Nr);
#ifdef _DEBUG_
        cout << "添加轮密钥 " << i << endl;
        printState();
#endif // _DEBUG_
#ifdef _TEST_STATE_
        // test(i);
        printState();
#endif // _TEST_STATE_
        cipherText = cipherText + ToString();
        count += 4 * Nb;
    }
}

string AES::GetCipherText()
{
    return cipherText;
}

string AES::ToString()
{
    string str;
    for (int c = 0; c < Nb; c++)
    {
        for (int r = 0; r < Nb; r++)
        {
            str.push_back(state[r][c]);
        }
    }
    return str;
}

void AES::Decrypt(string cipherText)
{
    if ((cipherText.length() % (4 * Nb)) != 0)
        cipherText.append((4 * Nb) - (cipherText.length() % (4 * Nb)), '\0');
    int count = 0;
    while (count < cipherText.length())
    {
        // 将一个块复制到状态中
        for (int c = 0; c < Nb; c++)
        {
            for (int r = 0; r < 4; r++)
                state[r][c] = cipherText[count + (c * Nb) + r];
        }
        AddRoundKey(Nr);
#ifdef _DEBUG_D_
        cout << "添加轮密钥 0 后" << endl;
        printState();
#endif // _DEBUG_D_

        int i;
        for (i = Nr - 1; i > 0; i--)
        {
#ifdef _TEST_STATE_
            cout << i << endl;
            testState(i);
#endif // _TEST_STATE_
            InvShiftRows();
#ifdef _DEBUG_D_
            cout << "行移位后 " << dec << i << endl;
            printState();
#endif // _DEBUG_D_
            InvSubBytes();
#ifdef _DEBUG_D_
            cout << "字节替换后 " << dec << i << endl;
            printState();
#endif // _DEBUG_D_
            AddRoundKey(i);
#ifdef _DEBUG_D_
            cout << "添加轮密钥 " << i << endl;
            printState();
#endif // _DEBUG_D_
            InvMixColumns();
#ifdef _DEBUG_D_
            cout << "列混合后 " << dec << i << endl;
            printState();
#endif // _DEBUG_D_
        }
        InvSubBytes();
#ifdef _DEBUG_D_
        cout << "轮字节替换" << dec << i << endl;
        printState();
#endif // _DEBUG_D_
        InvShiftRows();
#ifdef _DEBUG_D_
        cout << "轮行移位" << dec << i << endl;
        printState();
#endif // _DEBUG_D_
        AddRoundKey(0);
#ifdef _DEBUG_D_
        cout << "添加轮密钥 " << i << endl;
        printState();
#endif // _DEBUG_D_
#ifdef _TEST_STATE_
        // testState(i);
        printState();
#endif // _TEST_STATE_
        count += 4 * Nb;
    }
}

const byte AES::LogTable[256] = {
    0, 0, 25, 1, 50, 2, 26, 198, 75, 199, 27, 104, 51,
    238, 223, 3,
    100, 4, 224, 14, 52, 141, 129, 239, 76, 113, 8,
    200, 248, 105, 28, 193,
    125, 194, 29, 181, 249, 185, 39, 106, 77, 228, 166,
    114, 154, 201, 9, 120,
    101, 47, 138, 5, 33, 15, 225, 36, 18, 240, 130, 69,
    53, 147, 218, 142,
    150, 143, 219, 189, 54, 208, 206, 148, 19, 92, 210,
    241, 64, 70, 131, 56,
    102, 221, 253, 48, 191, 6, 139, 98, 179, 37, 226,
    152, 34, 136, 145, 16,
    126, 110, 72, 195, 163, 182, 30, 66, 58, 107, 40,
    84, 250, 133, 61, 186,
    43, 121, 10, 21, 155, 159, 94, 202, 78, 212, 172,
    229, 243, 115, 167, 87,
    175, 88, 168, 80, 244, 234, 214, 116, 79, 174, 233,
    213, 231, 230, 173, 232,
    44, 215, 117, 122, 235, 22, 11, 245, 89, 203, 95,
    176, 156, 169, 81, 160,
    127, 12, 246, 111, 23, 196, 73, 236, 216, 67, 31,
    45, 164, 118, 123, 183,
    204, 187, 62, 90, 251, 96, 177, 134, 59, 82, 161,
    108, 170, 85, 41, 157,
    151, 178, 135, 144, 97, 190, 220, 252, 188, 149,
    207, 205, 55, 63, 91, 209,
    83, 57, 132, 60, 65, 162, 109, 71, 20, 42, 158, 93,
    86, 242, 211, 71,
    68, 17, 146, 217, 35, 32, 46, 137, 180, 124, 184,
    38, 119, 153, 227, 165,
    103, 74, 237, 222, 197, 49, 254, 24, 13, 99, 140,
    128, 192, 247, 112, 7
};

const byte AES::ALogTable[256] = {
    1, 3, 5, 15, 17, 51, 85, 255, 26, 46, 114, 150,
    161, 248, 19, 53,
    95, 225, 56, 72, 216, 115, 149, 164, 247, 2, 6, 10,
    30, 34, 102, 170,
    229, 52, 92, 228, 55, 89, 235, 38, 106, 190, 217,
    112, 144, 171, 230, 49,
    83, 245, 4, 12, 20, 60, 68, 204, 79, 209, 104, 184,
    211, 110, 178, 205,
    76, 212, 103, 169, 224, 59, 77, 215, 98, 166, 241,
    8, 24, 40, 120, 136,
    131, 158, 185, 208, 107, 189, 220, 127, 129, 152,
    179, 206, 73, 219, 118, 154,
    181, 196, 87, 249, 16, 48, 80, 240, 11, 29, 39,
    105, 187, 214, 97, 163,
    254, 25, 43, 125, 135, 146, 173, 236, 47, 113, 147,
    174, 233, 32, 96, 160,
    251, 22, 58, 78, 210, 109, 183, 194, 93, 231, 50,
    86, 250, 21, 63, 65,
    195, 94, 226, 61, 71, 201, 64, 192, 91, 237, 44,
    116, 156, 191, 218, 117,
    159, 186, 213, 100, 172, 239, 42, 126, 130, 157,
    188, 223, 122, 142, 137, 128,
    155, 182, 193, 88, 232, 35, 101, 175, 234, 37, 111,
    177, 200, 67, 197, 84,
    252, 31, 33, 99, 165, 244, 7, 9, 27, 45, 119, 153,
    176, 203, 70, 202,
    69, 207, 74, 222, 121, 139, 134, 145, 168, 227, 62,
    66, 198, 81, 243, 14,
    18, 54, 90, 238, 41, 123, 141, 140, 143, 138, 133,
    148, 167, 242, 13, 23,
    57, 75, 221, 124, 132, 151, 162, 253, 28, 36, 108,
    180, 199, 82, 246, 1
};

const byte AES::Si_Box[256] = {
    82, 9, 106, -43, 48, 54, -91, 56, -65, 64, -93,
    -98, -127, -13, -41, -5,
    124, -29, 57, -126, -101, 47, -1, -121, 52, -114,
    67, 68, -60, -34, -23, -53,
    84, 123, -108, 50, -90, -62, 35, 61, -18, 76, -107,
    11, 66, -6, -61, 78,
    8, 46, -95, 102, 40, 39, 36, -78, 118, 91, -94,
    73, 109, -117, -47, 37,
    114, -8, -10, 100, -122, 104, -104, 22, -44, -92,
    92, -52, 93, 101, -74, -110,
    108, 112, 72, 80, -3, -19, -71, -38, 94, 21, 70,
    87, -89, -115, -99, -124,
    -112, -40, -85, 0, -116, -68, -45, 10, -9, -28, 88,
    5, -72, -77, -69, 6,
    -48, 44, 30, -113, -54, 63, 15, 2, -63, -81, -67,
    3, 1, 19, -118, 107,
    58, -111, 17, 65, 79, 103, -36, -22, -105, -14,
    -49, -50, -16, -76, -26, 115,
    -106, -84, 116, 34, -25, -83, 53, -123, -30, -7,
    55, -24, 28, 117, -33, 110,
    71, -15, 26, 113, 29, 41, -59, -119, 111, -73, 98,
    14, -86, 24, -66, 27,
    -4, 86, 62, 75, -58, -46, 121, 32, -102, -37, -64,
    -2, 120, -51, 90, -12,
    31, -35, -88, 51, -120, 7, -57, 49, -79, 18, 16,
    89, 39, -128, -20, 95,
    96, 81, 127, -87, 25, -75, 74, 13, 45, -27, 122,
    -97, -109, -55, -100, -17,
    -96, -32, 59, 77, -82, 42, -11, -80, -56, -21, -69,
    60, -125, 83, -103, 97,
    23, 43, 4, 126, -70, 119, -42, 38, -31, 105, 20,
    99, 85, 33, 12, 125
};

const byte AES::S_Box[256] = {
    99, 124, 119, 123, -14, 107, 111, -59, 48, 1, 103,
    43, -2, -41, -85, 118,
    -54, -126, -55, 125, -6, 89, 71, -16, -83, -44,
    -94, -81, -100, -92, 114, -64,
    -73, -3, -109, 38, 54, 63, -9, -52, 52, -91, -27,
    -15, 113, -40, 49, 21,
    4, -57, 35, -61, 24, -106, 5, -102, 7, 18, -128,
    -30, -21, 39, -78, 117,
    9, -125, 44, 26, 27, 110, 90, -96, 82, 59, -42,
    -77, 41, -29, 47, -124,
    83, -47, 0, -19, 32, -4, -79, 91, 106, -53, -66,
    57, 74, 76, 88, -49,
    -48, -17, -86, 5, 67, 77, 51, -123, 69, -7, 2,
    127, 80, 60, -97, -88,
    81, -93, 64, -113, -110, -99, 56, -11, -68, -74,
    -38, 33, 16, -1, -13, -46,
    -51, 12, 19, -20, 95, -105, 68, 23, -60, -89, 126,
    61, 100, 93, 25, 115,
    96, -127, 79, -36, 34, 42, -112, -120, 70, -18,
    -72, 20, -34, 94, 11, -37,
};




```cpp
-32, 50, 58, 10, 73, 6, 36, 92, -62, -45, -84, 98,
-111, -107, -28, 121,
-25, -56, 55, 109, -115, -43, 78, -87, 108, 86,
-12, -22, 101, 122, -82, 8,
-70, 120, 37, 46, 28, -90, -76, -58, -24, -35, 116,
31, 75, -67, -117, -118,
112, 62, -75, 102, 72, 3, -10, 14, 97, 53, 87, -71,
-122, -63, 29, -98,
-31, -8, -104, 17, 105, -39, -114, -108, -101, 30,
-121, -23, -50, 85, 40, -33,
-116, -95, -119, 13, -65, -26, 66, 104, 65, -103,
45, 15, -80, 84, -69, 22
};
```

```cpp
const byte AES::Rcon[30] =
{
    0,1, 2, 4, 8, 16, 32,
    64, -128, 27, 54, 108, -40,
    -85, 77, -102, 47, 94, -68,
    99, -58, -105, 53, 106, -44,
    -77, 125, -6, -17, -59
};
```

```cpp
const byte AES::ColMixMatrix[4][4] =
{
    2, 3,1, 1,
    1, 2, 3, 1,
    1, 1, 2, 3,
    3, 1, 1, 2
};
```

```cpp
const byte AES::InvColMixMatrix[4][4] =
{
    0x0E, 0x0B,0x0D, 0x09,
    0x09, 0x0E, 0x0B, 0x0D,
    0x0D, 0x09, 0x0E, 0x0B,
    0x0B, 0x0D, 0x09, 0x0E
};
```

```cpp
#include "AES.h"
```

```cpp
int main(void)
{
///////////////////////////////////////////
////Keys test vector
///////////////////////////////////////////
```

```cpp
//128
//char a[] = { 0x2b,0x7e,0x15,0x16,0x28,0xa0,0xa2,0xd2,0x6a,0xab,0xf7,0x15,0x88,0x09,0xcf,0x4f,0x4f,0x3c,'\0'};
char a[] = { 0x1a,0x91,0xf7,0x20,0x5e,0x45,0x45,0x67,0x06,0xa2,0x5b,0x6d,0x6e,0x5f,0x14,0x59,0x88,'\0'};
//192
//char a[] = { 0x8e,0x73,0xb0,0xf7,0x0d,0x0e,0x64,0x52,0xc8,0x10,0xf3,0x2b,0x80,0x90,0x79,0x5e,0x62,0xf8,0xea,0xd2,0x52,0x2c,0xb7,0x7b,'\0'};
//256
//char a[] = { 0x60,0x3d,0xeb,0x10,0x15,0xca,0x71,0xbe,0x2b,0x73,0xae,0xf0,0x85,0x7d,0x77,0x81,0x1f,0x35,0xc2,0xc0,0x7f,0x3b,0x61,0x08,0xd7,0x2d,0x98,0x10,0xa3,0x09,0x14,0xdf,0xf4,'\0'};
////////////////////////////////////////////////
```

////////// 明文测试向量

```cpp
//char b[] = { 0x32,0x43,0xf6,0xa8,0x88,0x5a,0x30,0x8d,0x31,0x31,0x98,0xa2,0xe0,0x37,0x70,0x07,0x34,'\0'};
//73, 74, 72, 69, 6e, 67, 20, 32, 20, 65,
// 6e, 63, 72, 79, 70, 74
char b[] = {0x73, 0x74, 0x72,0x69,0x6e,0x67, 0x6e, 0x20, 0x32, 0x65, 0x6e, 0x63, 0x69, 0x72, 0x79, 0x70, 0x74};
```

```cpp
string key;
string text;
for(int i = 0; i < 16;i++)
{
key.push_back(a[i]);
text.push_back(b[i]);
}
```

```cpp
AES obj (key, AES::KeySize::AES128);
//obj.KeyExpansion(key);
obj.Encrypt (text);
obj.Decrypt(obj.GetCipherText());
return 0;
}
```

## 6.14 结论

AES被选为新标准有几个原因。其目的是创建一种新算法，能够抵御已知攻击，比现有算法更可靠、更快速、更简单，同时也能在硬件和软件中轻松实现，包括受限环境。很明显，AES以其简单易实现的特点满足了所有条件，同时不牺牲安全性。AES更加通用，具有可变的密钥大小和块大小。它最初是为非机密的美国政府信息设计的，但由于其成功，AES-256可用于最高机密政府信息。截至目前，尚未发现对AES的成功攻击。这反映了AES在其类别中的成功程度。

## 目录

- 关键字 127
- 7.1 基本概念 129
- 7.2 非对称密钥算法的应用 130
- 7.2.1 加密/解密 130
- 7.2.2 数字签名 131
- 7.2.3 加密和数字签名 132

## 关键字

- 非对称密钥算法
- 数字签名
- 私钥
- 公钥

在密码学的早期，参与秘密消息交换的多方必须依赖于一种秘密密钥，他们通过受信任但非加密的方法相互交换该密钥。通常，人们会使用通过可靠载体进行一对一通信等简单方法来交换任何秘密密钥。他们之间绝对保密该密钥。后来，该秘密密钥将被用于加密他们想要的消息。由于只有通信涉及的各方持有秘密密钥，他们只能解密彼此之间交换的任何消息。这种技术的主要局限之一是交换秘密密钥的方法。在现代之前，通常会采用一些不切实际且不安全的方法，如面对面会面或可信快递服务。虽然目前密钥是通过现有加密通道交换的，但安全性取决于先前密钥交换的保密性。非对称密钥，也称为公钥加密，通过不向任何人披露秘密密钥来解决这个问题。用户现在可以通过公共通道安全地通信和交换消息，而无需事先商定任何共享密钥。

在过去20年中，Whitfield Diffie、Martin Hellman和Ralph Merkle被公认为发现公钥加密技术的密码学家，而Ron Rivest、Adi Shamir和Leonard Adleman则因开发RSA（公钥加密最集成的实现）而受到表彰。然而，最近的一项声明表明，密码学的历史需要重新书写。根据英国政府的说法，公钥加密最初是在切尔滕纳姆的政府通信总部（GCHQ）发明的。在20世纪60年代末，一名军方高级成员在非秘密加密领域进行了一些工作，这与公钥加密相关，但不包含数字签名的概念。有一些可用的证据文物可以支持这些说法。

1969年，英国顶尖政府密码学家之一James Ellis开始寻找解决密钥分发问题的方法。后来，Ellis探索的方法与Diffie、Hellman和Merkle的方法不同，因为它极其先进。然而，Ellis的发现被保密，因为他是英国政府的雇员。他构思并发展了分别使用公钥和私钥的主题。同时，他意识到必须寻找一种特殊的单向函数，如果接收端能够访问某些特殊信息，该函数可以被逆转。不幸的是，他未能得出任何结论。1973年，Clifford Cocks发现了非秘密加密的第一个可行数学公式，并将其记录在一份名为《关于非秘密加密的备忘录》（A Note on Non-Secret Encryption）的秘密英国通信电子安全组（CESG）报告中。此后，在1974年，Clifford发现几个月后，Malcolm Williamson发现了一种与Diffie、Hellman和Merkle发现的方法相似的密钥交换方法。然而，James Ellis、Clifford Cocks和Malcolm Williamson的工作未申请专利，原因有二：（1）申请专利将迫使GCHQ透露其工作细节，这与GCHQ作为一个组织的目标不相容；（2）在20世纪70年代初，数学算法可以申请专利这一点远超人们的想象。

1976年，Diffie和Hellman为其公钥加密工作申请了专利，这已很明显。当时，Williamson渴望公开并阻止Diffie和Hellman的专利申请。他的上级阻止了他，这些上级对数字革命和公钥加密的未来潜在范围缺乏远见。在20世纪80年代初，Williamson的上级意识到他们的决定是错误的。计算和互联网技术的发展表明，RSA和Diffie–Hellman–Merkle密钥交换都将成为成功的商业产品。因此，在1996年，RSA Data Security, Inc.（负责RSA产品的公司）以2亿美元的价格出售。最后，在1997年，公众得知一种非对称密钥算法于1973年由James H. Ellis、Clifford Cocks和Malcolm Williamson在英国的GCHQ秘密开发。几年后，Ellis、Cocks和Williamson为其发明得到了应有的认可。

Diffie和Hellman开发的非对称密钥加密系统的动机来自Merkle关于公钥分发的工作。几年后，MIT的Rivest、Shamir和Adleman独立发明了一种通常称为RSA的非对称密钥算法。他们利用模运算和两个非常大的素数进行加密和数字签名。RSA的安全性与分解这些大素数的难度相关，目前尚无已知的高效方法。在20世纪80年代中期，Neal Koblitz和Victor Miller引入了一种基于称为椭圆曲线算法的离散算法问题的新公钥算法。尽管它使用较小的密钥以实现更快的操作，但它提供的估计安全性大约与RSA相当。

## 7.1 基本概念

如上所述，秘密密钥（也称为对称密钥）算法的主要问题之一是双方之间的安全密钥分发，这促使人们寻找替代方案。非对称密钥算法是一种利用



两个独立的密钥，其中一个密钥对外界保密，称为私钥，另一个被公开，称为公钥。这些密钥的构造方式涉及数学关系，并基于整数分解、离散对数和椭圆曲线代数结构。在使用此类加密算法时，需要考虑几个方面：

- 1. 生成密钥对在计算上必须容易且成本低廉。
- 2. 使用这些密钥进行加密和解密也必须容易且成本低廉。
- 3. 在知道另一个密钥的情况下，解锁一个密钥在计算上必须不可行。
- 4. 消息的加密和解密不必使用相同的密钥。

## 7.2 非对称密钥算法的应用

非对称密钥算法可用于加密/解密、数字签名或两者兼。以下各节将详细描述它们。

### 7.2.1 加密/解密

在加密消息的情况下，使用接收者的公钥来加密消息，任何不拥有相应私钥的人都无法解密。换句话说，发送方使用所需接收者的公钥来加密要发送的消息。该消息只能由持有相应私钥的所需接收者解密。因此，它保持了消息的机密性。使用非对称密钥算法的加密技术示例如图7.1所示。假设Alice和Bob是之前决定通过非安全通信媒介（如互联网）安全交换消息的两方。他们同意使用非对称密钥算法。因此，他们各自生成一对密钥。其中一个保密，另一个

![](img/648975ece79a6ebc960543c56941acb9_152_0.png)

图7.1 使用非对称密钥算法的加密/解密技术。

另一个在两者之间交换。在收到另一方的公钥后，将其存储在自己的公钥环中。如果Bob想向Alice发送秘密消息，他必须使用Alice的公钥加密该消息。另一方面，在从Bob收到该消息后，Alice使用她的私钥进行解密。从Alice向Bob交换消息也遵循类似的程序。

### 7.2.2 数字签名

在许多情况下，除了消息的机密性外，还需要验证发送者的身份。这可以通过数字签名来实现，数字签名是通过数学方案生成的电子签名。应用数字签名的三个主要原因如下：

- 1. **身份验证：** 数字签名用于验证消息的来源。接收者可以确保消息是由有效用户发送的。
- 2. **不可否认性：** 如果消息已数字签名，发送者不能否认其传输。
- 3. **完整性：** 它还通过不允许消息在传输过程中被篡改来保持消息的完整性。

非对称密钥算法也可用于对消息进行数字签名。发送者的私钥用于对消息进行签名，然后可以由拥有发送者公钥的接收者进行验证。如果消息成功解密，则证明

![](img/648975ece79a6ebc960543c56941acb9_153_0.png)

图7.2 使用非对称密钥算法的数字签名。

发送者正确访问了私钥，该私钥很可能是与公钥关联的经过身份验证的人。它还验证消息未被篡改，因为加密消息的变化会导致消息摘要的变化。回顾之前的示例，如果Bob想对消息进行数字签名，他必须使用他的私钥加密该消息。在收到该消息后，如果Alice可以使用Bob的公钥解密该消息，她可以确信该消息是由合法方传输的。此场景如图7.2所示。

### 7.2.3 加密和数字签名

消息可以同时被加密和数字签名，方法是使用不同的密钥加密两次，并使用相应的密钥解密。如前几节所述，如果两方希望相互交换加密消息，发送者必须使用接收者的公钥加密消息。同样，为了对消息进行数字签名，发送者必须使用其私钥加密消息。因此，每当发送者想要两者兼时，他或她必须使用其私钥（用于数字签名）加密消息，然后再次使用接收者的私钥（用于加密）加密该消息。在这种情况下，必须精确维护加密顺序以获得明文。另一方面，在收到该消息后，必须按照加密顺序使用两个相关密钥进行解密。如果解密后可以获得明文，接收者可以

![](img/648975ece79a6ebc960543c56941acb9_154_0.png)

图7.3 使用非对称密钥算法的加密/解密和数字签名。

### 表7.1 非对称密钥算法的应用

| 加密技术 | 加密/解密 | 数字签名 | 两者兼 |
|---|---|---|---|
| 使用接收者的公钥加密 | 是 | 否 | 否 |
| 使用发送者的私钥加密 | 否 | 是 | 否 |
| 使用发送者的私钥和接收者的公钥加密 | 是 | 是 | 是 |

假设数据包是从有效发送者接收的，且消息未被任何篡改。此类技术的示例如图7.3所示。

上述讨论的摘要如表7.1所示。

在接下来的两章中，将详细讨论著名算法——RSA和椭圆曲线密码学——及其相关操作方法和实现。

## 目录

- 关键词 135
- 8.1 概念 136
- 8.2 操作 137
- 8.2.1 密钥生成 138
- 8.2.2 加密 140
- 8.2.3 解密 140
- 8.3 RSA算法的应用 141
- 8.4 实现代码 141

## 关键词

- 非对称密钥算法
- 私钥
- 公钥
- 公钥解密
- 公钥加密
- RSA

1977年中期，在Diffie和Hellman提出公钥密码学1年后，麻省理工学院（MIT）的三位年轻科学家采用了公钥密码学的概念，开发了一种称为RSA算法的算法。它以三位发明家的姓氏命名，即Ron Rivest、Adi Shamir和Leonard Adleman。在RSA中，生成一对密钥，其中一个密钥向外界公开，称为公钥，另一个对用户保密，称为私钥。为了生成密钥，RSA算法利用了通常称为单向函数的数论概念。单向函数单向操作容易，但逆向操作非常困难。因此，在知道用户的公钥后，推导其私钥是不可行的。因此，消息的机密性得以保持。

## 8.1 概念

与对称密钥密码学不同，在秘密消息交换的各方之间不需要共享任何密钥。那么我们脑海中可能会出现的问题是：非对称密钥如何确保消息的机密性？如前所述，在非对称密钥密码学中，它不是生成一个密钥（这通常是对称密钥密码学的情况），而是生成一对密钥。其中，公钥被公开，私钥被保密。这两个密钥在数学上相关。由于这些密钥是利用单向函数生成的，因此在知道公钥后生成私钥是不可行的，反之亦然。同样，通过一个密钥加密的消息无法使用类似的密钥解密。因此，消息的机密性得以保持。

假设Alice和Bob希望使用非对称密钥密码学（特别是RSA算法）相互交换秘密消息。他们首先生成各自的密钥集并公开公钥，以便另一方可以访问。Alice的公钥和私钥分别表示为PU_A和PR_A，Bob的公钥和私钥分别表示为PU_B和PR_B。每个参与者都将其私钥对另一方保密。当Alice想向Bob发送消息时，她使用她可以访问的PU_B加密消息。对于任何消息M，Alice生成密文C，如下所示：

C = PU_B(M)

在收到C后，Bob可以使用他的私钥PR_B解密消息。这可以正式表示为

M = PR_B(C)

图8.1描绘了使用RSA算法交换秘密消息的步骤。任何拦截C的第三方都无法复制M，即使它可以访问PU_B，因为：

- 在非对称密钥密码学中，当你可以访问一个密钥时，生成另一个密钥是不可行的。
- 通过一个密钥加密的消息无法使用类似的密钥解密。





![](img/648975ece79a6ebc960543c56941acb9_158_0.png)

![](img/648975ece79a6ebc960543c56941acb9_158_1.png)

- 任何参与者的公钥和私钥都是一对匹配的密钥，并且互为逆运算，即，

M = PR_B(PU_B(M))
M = PU_B(PR_B(M))

因此，使用公钥加密的消息只能使用相关的私钥解密。

RSA 算法也可以用于对消息进行数字签名，以便收件人有证据证明是谁发送的。换句话说，消息的真实性也可以使用 RSA 算法进行验证。在数字签名的情况下，消息使用私钥加密，并使用相关的公钥解密。由于只有有效的发送者才能拥有其私钥，收件人可以假设该消息是由有效发送者发送的，如图 8.2 所示。

## 8.2 运算

RSA 算法包含三个步骤：

- 1. 密钥生成
- 2. 加密
- 3. 解密

这些步骤中涉及的操作在下面详细说明。

### 8.2.1 密钥生成

如前所述，RSA 算法生成一对密钥。这些密钥通常使用两个大素数（512 位）生成。密钥生成算法如下：

- 1. 随机选择两个大素数 \(p\) 和 \(q\)，使得 \(p \neq q\)。
- 2. 计算 \(n\)，使得 \(n = p \times q\)。
- 3. 计算 \(\varphi(n) = \varphi(p) \times \varphi(q) = (p - 1) \times (q - 1)\)，其中 \(\varphi\) 是欧拉函数。*
- 4. 选择一个整数 \(e\)，使得 \(1 < e < \varphi(n)\) 且 \(gcd(e, \varphi(n)) = 1\)，其中 \(e\) 和 \(\varphi(n)\) 互质。
- 5. 计算 \(d\) 作为 \(e\) 关于 \(mod(\varphi(n))\) 的乘法逆，即 \(de = 1 \, mod \, (\varphi(n))\)。
- 6. 发布对 \(PU = (e, n)\) 作为参与者的公钥。
- 7. 将对 \(PR = (d, n)\) 保密作为参与者的私钥。

密钥生成过程的相关伪代码将在下面的算法 8.1、8.2 和 8.3 中讨论。

### 算法 8.1: FindE(phi_n)

```
Begin
e <- 0
do
begin
Choose an integer number e (e must be co-prime of
phi_n)
while (!CheckCoPrime(phi_n, e))
end do-while
return e
End
```

* 在数论中，欧拉函数 \(\varphi(n)\) 是一个算术函数，用于找出所有小于或等于 \(n\) 且与 \(n\) 互质的数。*

### 算法 8.2: FindD(phi_n, e)

```
Begin
local variables:a, b, X, y, u, v, m, n, q, r, gcd
a <- phi_n
b <- e
x <- 0
y <- 1
u <- 1
v <- 0
gcd<- b
while (a != 0)
begin
q <- gcd/a
r <- gcd % a
m <- x - u * q
n <- y - v * q
gcd<- a
a <- r
x <- u
y <- v
u <- m
v <- n
end while
if y < 1
begin
y <- phi_n + y
end if
return y
End
```

### 算法 8.3: GenerateKey(&n, &e, &d)

```
Begin
local variables:p, q, phi_n, pt, ct
Enter two prime numbers and stored them in p and q
respectively
n <- Multiply(p,q)
phi_n<- Multiply (p-1,q-1)
e <- FindE (phi_n)
d <- FindD (phi_n, e)
/* (e,n) pair is now the public key and (d,n) pair is
now the private key */
End
```

### 8.2.2 加密

任何想要发送消息的人现在都可以使用公钥 \((e, n)\)。回顾前面的示例，当 Alice 想要向 Bob 发送消息时，她可以按以下方式加密消息 \(M\)：

```
C = M^e \pmod n
```

Alice 将密文 C 发送给 Bob。

### 8.2.3 解密

在从 Alice 收到 C 后，Bob 现在可以使用相关的私钥解密消息。他可以使用以下表达式找出 M：

```
M = C^d \pmod n
```

由于除了 Bob 之外没有人拥有 Bob 的私钥，除了他之外的任何人都无法解密该消息。

### 示例

让我们看下面的小示例来了解 RSA 算法的工作原理。假设 Alice 想要向 Bob 发送消息，Bob 生成他的密钥如下：

- 1. Bob 选择两个素数，p = 17 和 q = 13。
- 2. 然后他计算 n，使得 n = p × q = 17 × 13 = 221。
- 3. \(\phi(n)\) 的值计算为 \(\phi(n) = 16 \times 12 = 192\)。
- 4. 他选择 e = 131。
- 5. Bob 找到数字 d = 107。
- 6. 现在 Bob 的公钥是 (131, 221)，他的私钥是 (107, 221)。

密钥生成后，Bob 发布他的公钥，Alice 可以访问该公钥。假设 Alice 想要加密以下消息，M = 8。Alice 可以使用 Bob 的公钥生成 C，即，

```
C = 8^{131} \pmod{221} = 70
```

Bob 收到密文 70，并使用他的私钥按以下方式重现 M。

```
M = 70^{107} \pmod{221} = 8
```

除了 Bob 之外，由于没有人拥有私钥，没有人能够解密该消息。

## 8.3 RSA 算法的应用

虽然 RSA 算法是为加密/解密消息而开发的，但在处理速度方面非常慢。由于需要生成大素数并执行所有计算，它比通常的加密算法需要更长的时间。此外，每次加密会话通常都需要生成不同的素数集并进行计算，以防止消息被窃听。这就是为什么在消息较短时更倾向于使用它。因此，它在短消息服务（SMS）中被广泛使用。RSA 算法也用于交换密钥和对消息进行数字签名。如果将较长的消息分割成小块并在加密后合并，也可以使用它来加密较长的消息。接收者必须了解分片过程。他或她可以执行相反的操作，并在解密后合并以生成原始消息。

在第 9 章中，讨论了另一种非对称密钥加密技术，即椭圆曲线加密（ECC），它通过使用比 RSA 更短的密钥并提供可比性能来解决 RSA 算法的问题。

## 8.4 实现代码

```
#include<iostream>
#include<cmath>
#include<cstdlib>
#include<cstring>

using namespace std;

bool CheckIsPrime(long int num)
{
if(num<2) return false;

long int i = 2;
while(i <= num/2)
{
if(!(num% i)) return false;
i++;
}
return true;
}
long int Multiply(long int num1, long int num2)
{
return num1 * num2;
}
```

```
bool CheckCoPrime (long int num1, long int num2) {
long int lowest;
if (num1 > num2) lowest = num2;
else lowest = num1;
long int i = 2;
bool coprime = true;
while (i < lowest) {
if ( !(num1% i) && !(num2% i)) coprime = false;
i++;
}
return coprime;
}
```

```
long int FindE(long int phi_n)
{
long int e = 0;
do {
cout<< "Choose an integer number e (e must be coprime
of phi_n) : ";
cin>> e;
} while (!CheckCoPrime(phi_n, e));
return e;
}
```

```
long int FindD(long int phi_n, long int e)
{
int a = phi_n, b = e;
long int x = 0, y = 1, u = 1, v = 0, m, n, q, r;
long int gcd = b;
while (a != 0) {
q = gcd/a;
r = gcd% a;
m = x - u * q;
n = y - v * q;
gcd = a;
a = r;
x = u;
y = v;
u = m;
v = n;
}
if (y < 1) {
cout<< "Choose a suitable \"e\" value" <<endl;
e = FindE(phi_n);
FindD(phi_n, e);
}
return y;
}
```

```
long int Encrypt_Decrypt(long int t, long int e, long int n)
{
long int rem;
long int x = 1;
while (e != 0) {
rem = e % 2;
e = e / 2;
if (rem == 1) x = (x * t)% n;
t = (t * t)% n;
}
return x;
}
```

```
void EncDecStr (long int e, long int n)
{
char *str = new char[1000];
char *str1 = new char[1000];
cout<< "\nEnter a string: ";
cin>>str;
cout<< "Encrypting using Public Key: " <<endl;
int i = 0;
while (i != strlen(str)) {
    str1[i] = Encrypt_Decrypt(str[i], e, n);
    i++;
}
cout<< str1 <<endl;
}
```

```
void EncDecNum (long int n1, long int n2)
{
long int pn;
cout<< "\nEnter an integer number: ";
cin>>pn;
cout<<Encrypt_Decrypt(pn, n1, n2) <<endl;
}
```

```
void generate_key (long int&n, long int&e, long int&d)
{
long int p, q, phi_n, pt, ct;
do {
cout<< "Enter a prime number: ";
cin>> p;
} while (!CheckIsPrime(p));
do {
cout<< "Enter another prime number: ";
cin>> q;
} while (!CheckIsPrime(q));
n = Multiply(p,q);
cout<< "n is " << n <<endl;
phi_n = Multiply (p-1,q-1);
cout<< "phi_n is " <<phi_n<<endl;
e = FindE(phi_n);
cout<< "e is " << e <<endl;
if (!e) {
cout<< "Choose two suitable prime number"
<<endl;
exit(1);
}
```



```cpp
d = FindD(phi_n, e);
cout<< " d is " << d << endl;
}

int main() {

cout<<endl<<endl<< "##IMPLEMENTATION OF R.S.A ALGORITHM USING C++##" <<endl;

longint n, d = 0, e;

generate_key(n, d, e);

cout<< "Public Key : ("<<e<<","<<n<<") " <<endl;
cout<< "Private Key : ("<<d<<","<<n<<") " <<endl;

cout<<endl<< "Press 1: for encrypting numbers & 2: for encrypting string: ";
int choice;
cin>> choice;

switch (choice) {
case 1:
EncDecNum(e, n);
break;

case 2:
EncDecStr(e, n);
break;

default:
cout<< "Wrong choice. Try again." <<endl;
exit(1);
}

cout<<endl<< "Press 1: for decrypting numbers & 2: for decrypting string: ";
cin>> choice;

switch (choice) {
case 1:
EncDecNum(d, n);
break;
case 2:
EncDecStr(d, n);
break;
default:
cout<< "Wrong choice. Try again." <<endl;
exit(1);
}
return 0;
}
```

# 椭圆曲线密码学
HAFIZUR RAHMAN 和 SAIFUL AZAD

- 目录
- 关键词 147
- 9.1 引言 147
- 9.2 实数域上的椭圆曲线 148
- 9.3 Zp 上的椭圆曲线 150
- 9.3.1 在 Zp 上的椭圆曲线中添加点 152
- 9.3.2 标量乘法 155
- 9.4 离散对数问题 157
- 9.5 椭圆曲线密码学 158
- 9.5.1 椭圆曲线 Diffie-Hellman 密钥交换 158
- 9.5.2 密钥交换示例 158
- 9.5.3 椭圆曲线加密/解密 159
- 9.5.4 加密/解密示例 159
- 9.6 实现 1 160
- 9.7 实现 2 166
- 参考文献 181

- 关键词
- 非对称密钥算法
- Diffie-Hellman 密钥交换
- 椭圆曲线密码学
- 私钥
- 公钥

## 9.1 引言

虽然 RSA 算法解决了密钥问题，但由于使用了更长的密钥长度，导致计算成本更高，因此在计算上变得不可行。

另一方面，椭圆曲线密码学（ECC）是另一种非对称算法方法，它使用较小的密钥长度，但仍能确保相同的安全级别。ECC 基于椭圆曲线离散对数问题，相比于 RSA 算法的整数分解，该问题更难求解。由于其更难求解，即使是较小的密钥在计算上也是不可行的。根据美国国家标准与技术研究院（NIST）关于高级加密标准（AES）公钥长度的指南，163 位的 ECC 密钥长度可以确保与 RSA 算法 1024 位密钥长度相当的性能，后者大约是 ECC 密钥长度的六倍 [1]。对于更高的位数，比率会更大。

椭圆曲线系统最初由 Neal Koblitz 和 Victor Miller 引入密码学领域，两人均在 IBM 工作 [1]。通常，参与安全消息交换的各方必须通过利用椭圆曲线上的点并遵循算法来生成私钥和公钥。私钥保密，而公钥则公开给外部世界。与 RSA 算法类似，消息的机密性通过使用接收方的公钥加密消息来确保，该消息只能使用相应的私钥解密。消息也可以通过使用发送方的私钥加密来进行数字签名。任何持有发送方公钥的人都可以解密它。为了理解 ECC 算法，第 9.2 节描述了实数（R）以及有限域（Z_R）上的椭圆曲线的细节，以及加密和解密中涉及的所有操作。

## 9.2 实数域上的椭圆曲线

实数域上的椭圆曲线是满足以下方程的点 (x, y) 的集合：

```
y^2 = x^3 + ax + b (9.1)
```

其中 x、y、a 和 b 均为实数。由于该方程中存在的最高指数为 3，因此方程 (9.1) 被称为三次方程或 3 次方程。方程 (9.1) 形式的椭圆曲线可分为两类：奇异曲线和非奇异曲线 [2]。在 ECC 中，更倾向于使用非奇异曲线，以使曲线没有尖点或自交点。当椭圆曲线满足以下条件时，称为非奇异曲线：

```
4a^3 + 27b^2 \neq 0
(9.2)
```

使用方程 (9.1) 生成的椭圆曲线如图 9.1 所示。

虽然实数域上的椭圆曲线是理解椭圆曲线性质的良好方法，但执行各种操作需要更高的计算时间，并且有时由于舍入误差而不准确。然而，密码学方案需要快速且精确的算术运算。因此，密码学应用中使用两种类型的椭圆曲线：

- 1. \( Z_p \) 上的素数曲线，其中 \( p \) 是素数且 \( p > 3 \)。所有变量和系数均取自 0 到 \( p - 1 \) 的整数集合，计算在模 \( p \) 下进行。
- 2. 加洛瓦域（\( 2^m \)）上的二进制曲线，也称为 \( GF(2^m) \)，其中所有变量和系数均取自 \( GF(2^m) \) 中的值，计算在 \( GF(2^m) \) 上进行。

由于素数曲线没有类似于二进制曲线的扩展位操作 [3]，因此它们适合于软件实现。因此，本章将结合其伪代码、示例和实现，解释基于素数曲线的 ECC。

![](img/648975ece79a6ebc960543c56941acb9_170_0.png)

图 9.1 一个椭圆曲线示例，其中 \( a = b = 1 \)。

## 9.3 $Z_p$ 上的椭圆曲线

有限域 $Z_p$ 上的椭圆曲线包括 $Z_p \times Z_p$ 矩阵中满足以下椭圆曲线方程的所有点 $(x, y)$：

$y^2 \equiv x^3 + ax + b \mod p$ (9.3)

其中 $x$ 和 $y$ 是 $Z_p$ 中的数字，与实数情况类似，$a$ 和 $b$ 必须满足以下条件才能形成有限阿贝尔群 [3]：

$4a^3 + 27b^2 \not\equiv 0 \mod p$ (9.4)

为了在此澄清，在抽象代数中，阿贝尔群（也称为交换群）是指将群运算应用于两个群元素的结果不依赖于它们顺序（交换律公理）的群。

现在，方程 (9.3) 可以写为

$y^2 \mod p = (x^3 + ax + b) \mod p$ (9.5)

通过将 $x, y, a, b,$ 和 $p$ 替换为值 5、1、1、0 和 23，我们得到

$5^2 \mod 23 = (1^3 + 1 \times 1 + 0) \mod 23$

$25 \mod 23 = 2 \mod 23$

$2 = 2$

因此，(1, 5) 是 $Z_{23}$ 上曲线上的一个点。可以遵循类似的程序来找到曲线上的所有点。生成素数曲线上所有点的算法如下：

算法 9.1：计算点（PrimeNumber）

```
Begin
a <- 1
b <- 0
for x <- 0 to PrimeNumber
for y <- 0 to PrimeNumber
k <- y * y
m <- (x * x * x) + a * x + b
if (k % PrimeNumber = m % PrimeNumber)
    store point (x, y) in a container
    end if
end for
end for
End
```

使用算法 9.1，对于 $a = 1, b = 0$ 和 $p = 23$，可以找到以下点：

| x | 0 | 1 | 5 | 18 | 9 | 11 | 11 | 11 | 13 | 13 | 13 | 15 | 15 | 16 | 16 | 16 | 17 | 17 | 18 | 18 | 18 | 19 | 19 | 19 | 20 | 20 | 21 | 21 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| y | 0 | 5 | 18 | 5 | 18 | 10 | 13 | 5 | 18 | 5 | 18 | 3 | 20 | 8 | 15 | 10 | 13 | 10 | 13 | 1 | 1 | 22 | 4 | 19 | 6 | 6 | 17 |

图 9.2 绘制了上述曲线的所有点。如图所示，这些点并不构成椭圆曲线；相反，它们在有限域中形成一个点云。该组还有一个点，称为无穷远点，记为 $\mathcal{O}$，它是下一节讨论的点加法运算下的单位元。无穷远点的负值可定义为 $-\mathcal{O} = \mathcal{O}$，椭圆曲线 $E$ 上任何其他点 $P = (x_P, y_P)$ 的负值定义为其关于 $x$ 轴的反射，即 $-P = (x_P, -y_P \pmod{p})$。

![](img/648975ece79a6ebc960543c56941acb9_172_0.png)

图 9.2 对于 $a = 1, b = 0$ 和 $p = 23$ 的椭圆曲线。





下面将结合相关示例，详细讨论理解 ECC 算法所需的各种点运算。

### 9.3.1 在 Z_p 上的椭圆曲线中添加点

椭圆曲线上的加法运算可分为三种情况：

- 1. 添加两个不同的点 P 和 Q，当 P ≠ Q 时：如果 P = (x_P, y_P) 和 Q = (x_Q, y_Q)，则可利用以下规则确定 R = P + Q：

```
x_R ≡ (S^2 - x_P - x_Q) mod p, and      (9.6)
y_R ≡ -y_P + S(x_P - x_R) mod p         (9.7)
```

其中 S ≡ (y_P - y_Q) (x_P - x_Q)^-1 mod p。假设 P = (1, 5) 和 Q = (9, 18) 是我们希望添加的图 9.2 中的点。那么，

```
s = (5 - 18) / (1 - 9) mod 23
= -13 / -8 mod 23
= 13 / 8 mod 23
= 16
```

现在，利用 s 的值，我们可以如下得到 x_R 和 y_R：

```
x_R = (16^2 - 1 - 9) mod 23
= 246 mod 23
= 16
y_R = (-5 + 16(1-16)) mod 23
= -245 mod 23
= 8
```

因此，R = (16, 8)。要理解椭圆曲线上两个不同点的加法，所需的算法如下所示。

### 算法 9.2: EGCD(a, b, &u, &v)//
扩展 GCD 给出 g = a*u + b*v

```
Begin
u <- 1, v <- 0, g <- a, u1 <- 0, v1 <- 1, g1 <- b
while (g1 != 0)
    q <- floor(g/g1);
    t1 <- u - q*u1;
    t2 <- v - q*v1;
    t3 <- g - q*g1;
    u <- u1
    v <- v1
    g <- g1
    u1 <- t1
    v1 <- t2
    g1 <- t3;
end while
return g
End
```

计算逆模数的步骤在算法 9.3 中给出。

### 算法 9.3: InverseModulus(a, n)//求解线性同余方程 x*z = 1 (mod n) 以得到 z

```
Begin
Local Variable: u, v, g, x
x <- a % n
g <- EGCD(x, n, u, v) //describe in Algorithm 9.2
if (g != 1)
    z <- 0
else
    z <- u % n
end if
return z
End
```

算法 9.4 演示了如何执行负模数运算。

### 算法 9.4: NegativeModulus(a, p)

```
Begin
    b <- a * -1;
    n <- ceiling((float)b/p)
    return (n * p) - b
End
```

算法 9.5 说明了在椭圆曲线上添加两个不同点的步骤。

### 算法 9.5: AddPoints(xp, yp, xq, yq, &xr, &yr, p)

```
Begin
n <- yp - yq
d <- xp - xq
if (d < 0)
    n <- n * -1;
    d <- d * -1;
end if
x <- InverseModulus(d, p) //describe in Algorithm 9.3
if (n * x > 0) s = (n * x) % p;
else s = NegativeModulus(n * x, p) //describe in Algorithm 9.4
end if
xr <- (s * s - xp - xq)
if (xr < 0) xr <- NegativeModulus(xr, p)
else xr <- xr % p
end if
yr <- (-yp + s * (xp - xr));
if (yr < 0) yr <- NegativeModulus(yr, p);
else yr = yr % p;
End
```

- 2. 添加点 P 和 -P：添加点 P 和 -P 会出现一种独特情况，因为通过这两个点的直线是垂直的，它永远不会与椭圆曲线相交于任何一点。因此，可以将其定义为 P + (-P) = O，即无穷远点。

- 3. 将点与无穷远点相加：当将一个点与无穷远点相加时，会产生相同的点，例如，P + O = P。

### 9.3.2 标量乘法

k × P 的标量乘法是对点 P = (xp, yp) 的重复加法，直到达到 k，其中 k > 0。例如，当 k = 3 时，在这种情况下，3P = P + P + P。如果 yp = 0 mod p，则 P = -P。在其他情况下，2P = P + P = R，

```
x_R ≡ s^2 - 2x_P mod p, and
y_R ≡ -y_P + s(x_P - x_R) mod p
```

其中 s ≡ (3x_P^2 + a)(2y_P)^-1 mod p。假设 P = (11, 10)，则 2P 可计算为

```
s = (3 x 11^2 + 1)(2 x 10)^-1 mod 23
= 364 / 20 mod 23
= 91 / 5 mod 23
= (91 x 14) mod 23
= 1274 mod 23
= 9
```

现在，利用 s 的值，我们可以如下得到 x_R 和 y_R：

```
x_R = (9^2 - 2 x 11) mod 23
= (81 - 22) mod 23
= 59 mod 23
= 13
```

y_R = -10 + 9 (11 - 13) mod 23
= (-10 - 18) mod 23
= -28 mod 23
= 18

因此，R = 2P = (13, 18)。这里需要注意的一个重要点是，2P 现在是一个独特点。因此，R + R = 2R = 4P。要找到 3P，我们必须使用算法 9.5，因为 2P 和 P 现在是两个不同的点。因此，可以使用方程 (9.6) 和 (9.7) 找到 3P 的 x 坐标和 y 坐标。可以重复类似的过程来获取任何 k × P（其中 k > 0）的标量乘法。算法 9.6 和 9.7 分别说明了查找点的双倍和点的标量乘法的步骤。

### 算法 9.6: AddDouble(xp, yp, &xr, &yr, a, p)

```
Begin
n <- 3 * xp * xp + a
d <- 2 * yp
if (d < 0)
    n <- n * -1;
    d <- d * -1;
end if
xr <- InverseModulus(d, p) //describe in Algorithm 9.3
if (n * x > 0) s = (n * x) % p;
else s = NegativeModulus(n * x, p) //describe in Algorithm 9.4
end if
xr_ <- (s * s - 2 * xp)
if (xr_ < 0) xr <- NegativeModulus(xr_, p)
else xr <- xr_ % p;
end if
yr_ <- (-yp + s * (xp - xr));
if (yr_ < 0) yr <- NegativeModulus(yr_, p);
else yr = yr_ % p;
End
```

算法 9.7 演示了将点乘以 k 次的标量乘法。

### 算法 9.7: 标量乘法 (k, xp, yp, &xr, &yr)

```
Begin
AddDouble(xp, yp, &xr, &yr, a, p)
for i <- 0 to k - 2
    xq <- xr;
    yq <- yr;
    xr <- 0;
    yr <- 0;
    AddPoints(xp, yp, xq, yq, xr, yr, p)
end for
End
```

## 9.4 离散对数问题

让我们考虑 k × P = R 的标量乘法，其中 P 是椭圆曲线上的一个点，且 k < p。根据阿贝尔群 [4] 的规则，R 也将是该椭圆曲线上的一个点。当 k 和 P 都已知时，计算 R 相对容易。然而，当 R 和 P 已知时，发现 k 相对困难。这被称为椭圆曲线的离散对数问题。假设当 P = (11, 10) 时 R = (16, 8)，我们希望利用暴力法找出 k。

- P = (11, 10)
- 2P = (13, 18)
- 3P = (15, 20)
- 4P = (9, 18)
- 5P = (19, 22)
- 6P = (1, 5)
- 7P = (17, 10)
- 8P = (18, 13)
- 9P = (20, 19)
- 10P = (16, 8)

由于 10P = (16, 8) = R，因此在此示例中离散对数为 k = 10。在实际应用中，会选择一个较大的值作为 k，以使暴力攻击不可行。

## 9.5 椭圆曲线密码学

在以下部分中，我们将根据功能将 ECC 技术分为三个小节进行详细说明。

### 9.5.1 椭圆曲线迪菲-赫尔曼密钥交换

假设 A 和 B 是两个希望进行安全消息交换的各方。完成此过程的首要要求是生成密钥，可以利用以下步骤完成：

- 1. 双方必须就一个大素数 p 以及方程 (9.3) 的两个椭圆曲线参数 a 和 b 达成一致，该方程定义了椭圆点群 Ep(a, b)。
- 2. 然后，他们必须在有限域 Zp 上的椭圆曲线 Ep(a, b) 中选取一个基点 P。
- 3. 还需要在 1 到阿贝尔群 Ep(a, b) 的阶之间选择一个大整数，该整数将被视为私钥。假设 A 选择 m 作为其私钥 (PR_A)，B 选择 n 作为其私钥 (PR_B)。
- 4. A 然后生成公钥 PU_A = m × P。
- 5. B 同样生成公钥 PU_B = n × P。
- 6. 生成各自的相关密钥后，他们必须互相交换公钥。当 A 拥有 B 的公钥时，它现在可以生成密钥 K = m × PU_B。另一方面，B 也可以生成密钥 K = n × PU_A

如果我们仔细观察生成的两个密钥，会发现它们是相同的，因为

m × PU_B = m × (n × P) = n × (m × P) = n × PU_A

### 9.5.2 密钥交换示例

现在假设基点 P = (15, 3)。A 选择其私钥 m = 7，B 选择其私钥 n = 5。现在，

PU_A = m × P = 7 × (15, 3) = (15, 20)

PU_B = n × P = 5 × (15, 3) = (20, 19)

然后，密钥 K 可计算为

```
K_A = m × PU_B
= 7 × (20, 19)
= (20, 4)
K_B = n × PU_A
= 5 × (15, 20)
= (20, 4)
K_A = K_B = K
```

### 9.5.3 椭圆曲线加密/解密

文献中有许多方法提出了各种椭圆曲线加密和解密技术。在本章中，为更好地理解 ECC 算法，选择了一种最简单的技术用于这些操作。假设 A 想要向 B 发送一条消息，该消息也是椭圆曲线上的一个点 M = (x_M, y_M)。A 必须执行以下操作来加密消息：

```
C = M + m × PU_B
```

然后，A 将对 (m × P, C) 发送给 B，其中 P 是基点。接收到加密消息后，B 利用其密钥按以下方式解密消息：

```
C + (-n) × (m × P) = C - n × (m × P)
= M + m × PU_B - n × (m × P)
= M + m × (n × P) - n × (m × P)
= M
```

### 9.5.4 加密/解密示例

假设 A 想要向 B 传输一条消息，该消息编码在椭圆点 M = (19, 1) 上。考虑之前的密钥交换


示例中，A 和 B 各自选择了自己的私钥，并且相互交换了公钥。现在，消息 M 的加密可以按以下方式计算：

C = (19, 1) + 7 x (20, 19)
= (19, 1) + (20, 19)
= (16, 8)
m x P x 7 = (15, 3)
= (15, 20)

然后，A 发送密文 [(15, 20), (16, 8)]。当 B 收到该密文时，它按以下方式解密消息：

M = (16, 8) - 5 x (15, 20)
= (16, 8) - (20, 4)
= (16, 8) + (20, -4)
= (19, 1)

## 9.6 实现 1

```cpp
#include <iostream>
#include <cmath>
#include <conio.h>
using namespace std;
void ec_points(int a, int b, int p)
{
cout << "Points of Elliptic Curve" << endl;
cout << " -----------------------" << endl;
for (int x = 0; x < p; x++)
{
for (int y = 0; y < p; y++)
{
int k = y * y;
int m = (x * x * x) + a * x + b;
if ((k % p == m % p))
cout << "(" << x << "," << y << ")" << endl;
}
}
}

static int EGCD(int a, int b, int& u, int& v)//
//Extended GCD gives g = a*u + b*v
{
u = 1;
v = 0;
int g = a;
int u1 = 0;
int v1 = 1;
int g1 = b;
while (g1 != 0)
{
int q = g / g1;//Integer divide
int t1 = u - q * u1;
int t2 = v - q * v1;
int t3 = g - q * g1;
u = u1; v = v1; g = g1;
u1 = t1; v1 = t2; g1 = t3;
}
return g;
}

// exit 2

static int InvMod(int x, int n)//Solve linear congruence equation x * z = 1 (mod n) for z
{
//n = Abs(n);
x = x % n;//% is the remainder function, 0 <= x < n
int u, v, g, z;
g = EGCD(x, n, u, v);
if (g != 1)
{
//x and n have to be relative prime for there to exist an x^-1 mod n
z = 0;
}
else
{
z = u % n;
}
return z;
}

static int NegMod(int a, int p)
{
int b = a * -1;
int n = ceil((float)b / p);
return (n * p) - b;
}

void add_points(int xp, int yp, int xq, int yq, int &xr, int &yr, int p)
{
int s;
int n = yp - yq;
int d = xp - xq;
if (d < 0) {
n = -1;
d = -1;
}
int x = InvMod(d, p);
if (n * x > 0) {
s = (n * x) % p;
}
else {
s = NegMod(n * x, p);
}
int xr_ = (s * s - xp - xq);
if (xr_ < 0)
xr = NegMod(xr_, p);
else
xr = xr_ % p;
int yr_ = (-yp + s * (xp - xr));
if (yr_ < 0)
yr = NegMod(yr_, p);
else
yr = yr_ % p;
}

void add_double(int xp, int yp, int &xr, int &yr, int a, int p)
{
int s;
int n = 3 * xp * xp + a;
int d = 2 * yp;
if (d < 0) {
n *= -1;
d *= -1;
}

int x = InvMod(d, p);

if (n * x > 0) {
s = (n * x) % p;
}
else {
s = NegMod(n * x, p);
}

int xr_ = (s * s - 2 * xp);
if (xr_ < 0)
xr = NegMod(xr_, p);
else
xr = xr_ % p;

int yr_ = (-yp + s * (xp - xr));
if (yr_ < 0)
yr = NegMod(yr_, p);
else
yr = yr_ % p;
}

void scalar_multiplication(int xp, int yp, int k, int a, int p, int &PUx, int &PUy)
{
if (k == 2) {
add_double(xp, yp, PUx, PUy, a, p);
}
else if (k > 2) {
add_double(xp, yp, PUx, PUy, a, p);
for (int i = 0; i < k - 2; i++) {
int xq = PUx;
int yq = PUy;
PUx = PUy = 0;
add_points(xp, yp, xq, yq, PUx, PUy, p);
}
}
else {
cout << "Wrong key" << endl;
}
}

void key_generation(int Px, int Py, int k, int a, int p, int &PUx, int &PUy)
{
scalar_multiplication(Px, Py, k, a, p, PUx, PUy);
return;
}

void encryption(int Mx, int My, int k, int a, int p, int PUx, int PUy, int &Cx, int &Cy)
{
int xr, yr;
scalar_multiplication(PUx, PUy, k, a, p, xr, yr);
add_points(Mx, My, xr, yr, Cx, Cy, p);
}

void decryption(int Cx, int Cy, int k, int a, int p, int x1, int y1, int &Mx, int &My)
{
int xr, yr;
scalar_multiplication(x1, y1, k, a, p, xr, yr);
add_points(Cx, Cy, xr, -yr, Mx, My, p);
}

int main()
{
int a, b, p;
cout << "put a prime number: ";
cin >> p;
bool check;
do {
check = false;
cout << "put a value for a: ";
cin >> a;
cout << "put a value for b: ";
cin >> b;
if ((((4 * a * a * a + 27 * b * b) % p) == 0)) {
cout << "Your values do not satisfied the condition" << endl;
cout << "Please put values again" << endl;
check = true;
}
} while (check);
cout << "---------------------------------------------" << endl;

ec_points(a, b, p);

int Px, Py, PUAx, PUAy, PUBx, PUBy, Mx, My, Cx, Cy, m, n;
cout << "-------------------------------------" << endl;
cout << "Key" << endl;
cout << "-------------------------------------" << endl;

cout << "Select a base point (x,y) from the curve: ";
cin >> Px >> Py;
cout << "Select a private key for Alice: ";
cin >> m;
key_generation(Px, Py, m, a, p, PUAx, PUAy);
cout << "Public key of Alice is (" << PUAx << "," << PUAy << ")" << endl;

cout << "Select a private key for Bob: ";
cin >> n;
key_generation(Px, Py, n, a, p, PUBx, PUBy);
cout << "Public key of Bob is (" << PUBx << "," << PUBy << ")" << endl;

cout << "-------------------------------------" << endl;
cout << "Encryption/Decryption" << endl;
cout << "-------------------------------------" << endl;

cout << "Select a Message point (x,y) from the curve (for encryption): ";
cin >> Mx >> My;
encryption(Mx, My, m, a, p, PUBx, PUBy, Cx, Cy);
cout << "Cipher is (" << Cx << "," << Cy << ")" << endl;
int x1, y1;
scalar_multiplication(Px, Py, m, a, p, x1, y1);
cout << "Alice send message pair((" << x1 << "," << y1 << "),(" << Cx << "," << Cy << "))" << endl;
cout << "|" << endl;
cout << "|" << endl;
cout << "Bob receive the message and start decrypting" << endl;
decryption(Cx, Cy, n, a, p, x1, y1, Mx, My);
cout << "Decrypted message is (" << Mx << "," << My << ")" << endl;

getch();
return 0;
}
```

## 9.7 实现 2

```cpp
#include <cstdlib>
#include <iostream>
#include <vector>
#include <math.h>
//contains utility functions
#define PrimeNumber 23
using namespace std;
class utils
{
public:
static float frand()///generate random float number
{
static float norm = 1.0f/(float)RAND_MAX;
return (float)rand()*norm;
}
static int irand(int min, int max)///generate random integer number
{
return min+(int)(frand()*(float)(max-min));
}
//exhibit 1
static int EGCD(int a, int b, int& u, int &v)///Extended GCD gives g = a*u + b*v
{
u = 1;
v = 0;
int g = a;
int u1 = 0;
int v1 = 1;
int g1 = b;
while (g1 != 0)
{
int q = g / g1;//Integer divide
int t1 = u - q * u1;
int t2 = v - q * v1;
int t3 = g - q * g1;
u = u1; v = v1; g = g1;
u1 = t1; v1 = t2; g1 = t3;
}
return g;
}

// exit 2
static int InvMod(int x, int n)//Solve linear congruence equation x * z = 1 (mod n) for z
{
//n = Abs(n);
x = x % n;//% is the remainder function, 0 <= x < n
int u, v, g, z;
g = EGCD(x, n, u, v);
if (g != 1)
{
//x and n have to be relative prime for there to exist an x^-1 mod n
z = 0;
}
else
{
z = u % n;
}
return z;
}
};

//Template parameter 'curveOrder' is the order of the finite field over which this curve is defined
template<int curveOrder>
class EllipticCurve;
//Template parameter 'curveOrder' is the order of the finite field over which this curve is defined
template<int curveOrder>
class Element
{
int value;
//set element value
void setValue(int i)
{
value = i;
if (i < 0)
{
value = (i * curveOrder) + 2 * curveOrder;//ensure that the value is in the correct range
}
value %= curveOrder;
}

public:
//default constructor
Element()
{
value = 0;
}
//constructor with value
explicit Element(int i)
{
setValue(i);
}
//copy constructor
Element(const Element<curveOrder>& rhs)
{
value = rhs.value;
}
//access Element Value
int getValue() const {return value;}
//negate
Element<curveOrder> operator-() const
{
return Element<curveOrder>(-value);
}
//setValue from integer
Element<curveOrder>& operator = (int i)
{
setValue(i);
return *this;
}
//" = " operator overload
Element<curveOrder>& operator = (const Element<curveOrder>& rhs)
{
value = rhs.value;
return *this;
}
//" * = " operator overload
Element<curveOrder>& operator *= (const Element<curveOrder>& rhs)
{
value = (value * rhs.value) % curveOrder;
return *this;
}

friend bool operator == (const Element<curveOrder>& lhs, const Element<curveOrder>& rhs)
{
return (lhs.value == rhs.value);
}
//" == " operator overload
friend bool operator == (const Element<curveOrder>& lhs, int rhs)
{
return (lhs.value == rhs);
}
//"! " operator overload
friend bool operator != (const Element<curveOrder>& lhs, int rhs)
{
return (lhs.value != rhs);
}
//"/" operator overload
friend Element<curveOrder> operator / (const Element<curveOrder>& lhs, const Element<curveOrder>& rhs)
{
return Element<curveOrder>(lhs.value * utils::InvMod(rhs.value, curveOrder));
}
//"*" operator overload
friend Element<curveOrder> operator + (const Element<curveOrder>& lhs, const Element<curveOrder>& rhs)
{
return Element<curveOrder>(lhs.value + rhs.value);
}
//"+" operator overload
friend Element<curveOrder> operator + (int i, const Element<curveOrder>& rhs)
{
return Element<curveOrder>(rhs.value + i);
}
//"+" operator overload
friend Element<curveOrder> operator + (const Element<curveOrder>& lhs, int i)
```




```cpp
{
    return Element<curveOrder>(lhs.value + i);
}
//"-" operator overload
friend Element<curveOrder> operator-(const Element<curveOrder>& lhs, const Element<curveOrder>& rhs)
{
    return Element<curveOrder>(lhs.value - rhs.value);
}

//"+" (binary) operator overload
friend Element<curveOrder> operator*(int n, const Element<curveOrder>& rhs)
{
    return Element<curveOrder>(n * rhs.value);
}

//"*" (binary) operator overload
friend Element<curveOrder> operator*(const Element<curveOrder>& lhs, const Element<curveOrder>& rhs)
{
    return Element<curveOrder>(lhs.value * rhs.value);
}

//output stream handler
template<int T>
friend ostream& operator<<(ostream& os, const Element<T>& opt)
{
    return os << opt.value;
}
```
//模板参数 'curveOrder' 是定义此曲线的有限域的
阶
template<int T>
class Point
{
    //此点所属的椭圆曲线指针
    将属于
    EllipticCurve<curveOrder> *ellipticCurve;
    /*
```

给定在有限域中沿某方程定义的曲线 'ec'（例如 'ec': y^2 = x^3 + ax + b），点乘法定义为沿该曲线对点进行重复加法。

wiki 链接 http://en.wikipedia.org/wiki/Elliptic_curve_point_multiplication

点乘法

```cpp
/*
Point scalarMultiply(int k, const Point& a)
{
    Point acc = a;
    Point res = Point(0,0,*ellipticCurve);
    int i = 0, j = 0;
    int b = k;
    while(b)
    {
        if (b & 1)
        {
            addDouble(i-j,acc); //bit is set; acc = 2^(i-j)*acc
            res += acc;
        }
        j = i; //last bit set
        b >>= 1;
        ++i;
        cout << res.getX() << "\t" << res.getY() << endl;
    }
    return res;
}
*/
```

//点乘法的倍点步骤

```cpp
void addDouble(int multiplier, Point& point)
{
    if (multiplier > 0)
    {
        Point tempPoint = point;
        for (int i = 0; i < multiplier; i++)
        {
            tempPoint += tempPoint;// repeated addition
        }
        point = tempPoint;
    }
}
```

```cpp
}
//adding two points on the curve
void addPoints(Element<curveOrder> x1,
Element<curveOrder> y1, Element<curveOrder> x2,
Element<curveOrder> y2, Element<curveOrder> & xR,
Element<curveOrder> & yR) const
{
//special cases involving the additive identity
if (x1 == 0 && y1 == 0)
{
    xR = x2;
    yR = y2;
    return;
}

if (x2 == 0 && y2 == 0)
{
    xR = x1;
    yR = y1;
    return;
}

if (y1 == -y2)
{
    xR = yR = 0;
    return;
}

//the additions
Element<curveOrder> s;
if (x1 == x2 && y1 == y2)
{
//2P
    s = (3*(x1.getValue()*x1.getValue() + ellipticCurve->getA()))/(2*y1);
    xR = ((s*s) - 2*x1);
}
else
{
//P+Q
    s = (y1 - y2)/(x1 - x2);
    xR = ((s*s) - x1 - x2);
}
if (s != 0)
{
    yR = (-y1 + s*(x1 - xR));
}
```

```cpp
} else {
    xR = yR = 0;
}

public:
Element<curveOrder> x;//x coordinate
Element<curveOrder> y;//y coordinate
//point constructor with x and y value
Point(int x, int y)
{
    this->x = x;
    this->y = y;
    this->ellipticCurve = 0;
}
//point constructor with x value, y value and EllipticCurve pointer
Point(int x, int y, EllipticCurve<curveOrder> & EllipticCurve)
{
    this->x = x;
    this->y = y;
    this->ellipticCurve = &EllipticCurve;
}
//point constructor with constant x pointer, constant y pointer and EllipticCurve pointer
Point(const Element<curveOrder>& x, const Element<curveOrder>& y, EllipticCurve<curveOrder> & EllipticCurve)
{
    this->x = x;
    this->y = y;
    this->ellipticCurve = &EllipticCurve;
}
//cpy constructor Point( const Point& rhs)
Point( const Point& rhs)
{
    x = rhs.x;
    y = rhs.y;
    ellipticCurve = rhs.ellipticCurve;
}
//access x component as element
Element<curveOrder> getX() const {return x;}
//access y component as element
```

```cpp
Element<curveOrder> getY() const {return y;}
//calculate the order of this point using brute-force additions
unsigned int Order(unsigned int maxPeriod = 0) const
{
    Point r = *this;
    unsigned int n = 0;
    while(r.x != 0 && r.y != 0)
    {
        ++n;
        r = *this;
        if (n > maxPeriod) break;
    }
    return n;
}
//negate
Point operator-()
{
    return Point(x,-y);
}
//" = " operator overload
Point& operator=(const Point& rhs)
{
    x = rhs.x;
    y = rhs.y;
    ellipticCurve = rhs.ellipticCurve;
    return *this;
}
//" ==" operator overload
friend bool operator==(const Point& lhs, const Point& rhs)
{
    return (lhs.ellipticCurve == rhs.ellipticCurve) && (lhs.x == rhs.x) &&
(lhs.y == rhs.y);
}
//" != " operator overload
friend bool operator!=(const Point& lhs, const Point& rhs)
{
    return (lhs.ellipticCurve != rhs.ellipticCurve) || (lhs.x != rhs.x) ||
(lhs.y != rhs.y);
}
```

```cpp
//"+" operator overload
friend Point operator+(const Point& lhs, const Point& rhs)
{
    Element<curveOrder> xR, yR;
    lhs.addPoints(lhs.x,lhs.y,rhs.x,rhs.y,xR,yR);
    return Point(xR,yR,*lhs.ellipticCurve);
}
//"*" operator overload
friend Point operator*(int k, const Point& rhs)
{
    return Point(rhs).operator*=(k);
}
//"*" operator overload
Point operator*=(const Point& rhs)
{
    addPoints(x,y,rhs.x,rhs.y,x,y);
    return *this;
}
//"*" operator overload
Point& operator*=(int k)
{
    return (*this = scalarMultiply(k,*this));
}
//ostream handler: print this point
friend ostream& operator<<(ostream& os, const Point& p)
{
    return (os << "(" << p.x << ", " << p.y << ")");
};
//Template parameter 'curveOrder' is the order of the finite field over which this curve is defined
template<int curveOrder>
class EllipticCurve
{
    vector<Point<curveOrder>> pointTable; //table of points
    Element<curveOrder> a; //parameter a of the EC equation
    Element<curveOrder> b; //parameter b of the EC equation
```

```cpp
bool tableFilled; //true if the table has been calculated
public:
//constructor with a and b as parameters (such as 'elliptic curve' : y^2 = x^3 + ax + b)
EllipticCurve(int a, int b)
{
    this->a = a;
    this->b = b;
    this->tableFilled = false;
}
```

```cpp
//Calculate *all* the points (group elements) for this 'elliptic curve'
void CalculatePoints()
{
//calculate points
for (int x = 0; x < curveOrder; x++) {
for (int y = 0; y < curveOrder; y++) {
int k = y * y;
int m = (x * x * x) + a.getValue() * x + b.getValue();
if (k%curveOrder == m%curveOrder)
pointTable.push_back(Point<curveOrder>(x,y,*this));
}
}
tableFilled = true;//table fill successful
}
```

```cpp
//access the point vector like an array
Point<curveOrder> operator[] (int n)
{
if (!tableFilled)
{
CalculatePoints();
}
return pointTable[n];
}
```

```cpp
//number of elements in this group
size_t Size() const {return pointTable.size(); }
//the degree P of this EC
int Degree() const {return curveOrder;}
//the parameter a (as an element of Fp)
Element<curveOrder> getA() const {return a;}
```

```cpp
//the parameter b (as an element of Fp)
Element<curveOrder> getB() const { return b; }
//ostream handler: print this curve in human readable form
template<int CO>
friend ostream& operator<<(ostream& os, const EllipticCurve<CO>& curve)
{
//y^2 mod P = x^3 + ax + b mod P
os << "y^2 mod " << CO << " = " << "(x^3 + ";
if (curve.a != 0)
{
    os << curve.a.getValue() << "x + ";
}
if (curve.b != 0)
{
    os << curve.b.getValue();
}
os << noshowpos << ") mod " << CO;
return os;
}
```

```cpp
//print all the elements of the curve
ostream& PrintTable(ostream& os, int columns = 4)
{
if (tableFilled)
{
    int col = 0;
    vector<Point<curveOrder>>::iterator iter = pointTable.begin();
    for (; iter != pointTable.end(); ++iter)
    {
        os << " (" << (*iter).x.getValue() << ", " << (*iter).y.getValue() << ") ";
        if (++col > columns)
        {
            os << "\n";
            col = 0;
        }
    }
}
else
{
    os << "EllipticCurve, F_" << PrimeNumber;
}
return os;
};
```

```cpp
int main(int argc, char *argv[])
{
    //curve object
    int A, B;
    bool flag;
    do
    {
        flag = false;
        cout << "Put the value for a (an integer number between 0 to " << PrimeNumber - 1 << ": ";
        cin >> A;
        cout << "Put the value for b (an integer number between 0 to " << PrimeNumber - 1 << ": ";
        cin >> B;
        cout << endl;
        if ((((4 * A * A * A) + (27 * B * B)) % PrimeNumber == 0) {
            flag = true;
            cout << "WARNING: Entered values failed to pass the singularity test" << endl;
            cout << "Put the values again " << endl << endl;
        }
    } while (flag);
    EllipticCurve<PrimeNumber> curveObject(A,B);
    cout << "Elliptic Curve cryptography example\n----------------------------------\n\n";
    //print some information about the curve
    cout << "The curve object: " << curveObject << "\n";
    curveObject.CalculatePoints();
    cout << "\nPoints on the curve object\n";
    curveObject.PrintTable(4);
    cout << "\n----------------------------------\n";
    cout << "\n";
}
//Elliptic curve message encryption scheme





```
//the base point on the curve is used to
generate keys
Point<PrimeNumber> G = curveObject[0];
//choose G randomly where G > {0,0} with
order > 2
while((G.getY() == 0 || G.getX() == 0) ||
(G.Order() < 2))
{
    int n = (int)(utils::frand()*curveObject.Size());
    G = curveObject[n];
}
cout << "G = " << G << ", order(G) is " << G.Order() << "\n\n";
```

```
//sender 'Alice'
int a = utils::irand(1,curveObject.Degree()-1);//session integer a which is also
used to generate Alice's public key
Point<PrimeNumber> Pa = a*G; //public key of alice
cout << "Alice:\n\tPrivate key = " << a << endl;
cout << "\tpublic key Pa = " << a << "*" << G << " = " << Pa << endl;
```

```
//receiver 'Bob'
int b = utils::irand(1,curveObject.Degree()-1);//session integer b which is also
used to generate bob's public key
Point<PrimeNumber> Pb = b*G; //public key of bob
cout << "Bob:\n\tPrivate key = " << b << endl;
cout << "\tpublic key Pb = " << b << "*" << G << " = " << Pb << endl;
```

```
//Jane, the eavesdropper
int j = utils::irand(1,curveObject.Degree()-1);//session integer j which is also
used to generate jane's public key
Point<PrimeNumber> Pj = j*G;
cout << "Jane:\n\tPrivate key = " << j << endl;
cout << "\tpublic key Pj = " << j << "*" << G << " = " << Pj << endl << endl << endl;
```

```
//Alice encrypts her message to send to Bob
int msg1 = 50;
int msg2 = 64;
cout << "Plain text from Alice to Bob: (" << msg1 << ", " << msg2 << ")" << endl << endl;
```

```
//alice encrypt the message using Bob's key
Point<PrimeNumber> encryptionKey = a*Pb;// encryption key alice to bob
Element<PrimeNumber> encryptMsg1 = msg1 * encryptionKey.getX(); // encrypt
first chunk of message by multiplying with
encryption key's x value
Element<PrimeNumber> encryptMsg2 = msg2 * encryptionKey.getY(); // encrypt
second chunk of message by multiplying with
encryption key's y value
//encrypted message is: Pa,c1,c2
cout << "Encrypted message from Alice to Bob = (" << Pa << ", " << encryptMsg1 << ", " << encryptMsg2 << ")" << endl;
//Bob now decrypts Alice's message, using her public key and his session integer "b" which was also used to generate his public key
Point<PrimeNumber> decryptionKey = b*Pa;//bob's decryption key for alice
Element<PrimeNumber> decryptMsg1 = encryptMsg1 / decryptionKey.getX(); // decrypt first chunk of message by dividing with decryption key's x value
Element<PrimeNumber> decryptMsg2 = encryptMsg2 / decryptionKey.getY(); // decrypt second chunk of message by dividing with decryption key's y value
cout << "\nBob's decrypted message from Alice = (" << decryptMsg1 << ", " << decryptMsg2 << ")" << endl;
//Jane intercepts the message and tries to decrypt it using her key
encryptionKey = j*Pa;//jane's decryption key for alice
decryptMsg1 = encryptMsg1 / encryptionKey.getX(); // decrypt first chunk of message by dividing with decryption key's x value
decryptMsg2 = encryptMsg2 / encryptionKey.getY(); // decrypt second chunk of message by dividing with decryption key's y value
cout << "\nJane's decrypted message from Alice = (" << decryptMsg1 << ", " << decryptMsg2 << ")" << endl;
```

```
cout << endl;
system("PAUSE");
return EXIT_SUCCESS;
}
```

## 参考文献

- 1. Certicom. ECC 基础。可在 https://www.certicom.com/index.php/the-basics-of-ecc 查阅
- 2. A. O'Maley. 椭圆曲线与椭圆曲线密码学。数学交流，3(1)，2005 年。
- 3. L. Jensen. 位操作技巧。可在 http://cs-linux.uwishops.ca/~jensen/asm/notes/note7.htm 查阅
- 4. W. Stallings. 密码学与网络安全（第 4 版）。印度新德里：皮尔森普伦蒂斯霍尔，2006 年。

# 10

## 消息摘要算法 5

### 巴齐德·阿希克·霍赛因

## 目录

- 关键词 183
- 10.1 一般属性与漏洞 184
- 10.2 设计原则 185
- 10.3 算法描述 185
  - 10.3.1 在输入消息后添加填充位 186
  - 10.3.2 添加表示消息长度的 64 位二进制字符串 187
  - 10.3.3 初始化四个 32 位值 187
  - 10.3.4 压缩每个 512 位块 188
  - 10.3.5 生成 128 位输出 189
- 10.4 示例 190
- 10.5 实现 1 191
- 10.6 实现 2 196
- 10.7 结论 204
- 参考文献 205

## 关键词

- 认证检查
- 哈希函数
- 完整性检查
- 消息摘要

消息摘要算法（如 MD5）也称为哈希函数或加密哈希函数。它以消息作为输入，并生成固定长度的输出作为响应，该输出通常短于输入消息的长度。该输出称为哈希值或消息摘要。消息摘要也称为任意长度二进制数据流的紧凑数字签名 [1]。

MD5 最初由 MIT 的罗纳德·里维斯特教授于 1991 年设计，用于替代之前的哈希函数 MD4。当调查工作表明 MD5 的前身 MD4 可能不安全时，MD5 被设计为安全的替代品。MD5 已广泛应用于各种安全应用中。它也经常用于检查数据可靠性。

## 10.1 一般属性与漏洞

当密码学家倾向于设计消息摘要算法时，他们试图使算法满足以下属性：

- 它应该是单向的。给定消息摘要时，很难得到原始消息。
- 当输入和输出都已知时，很难找到另一个产生相同输出的输入消息。
- 算法应具有抗碰撞性。在计算上找到两个生成等效消息摘要的消息是不可行的。此属性与第二个属性不同。攻击此属性比攻击第二个属性更容易。
- 消息摘要应满足伪随机性。

当上述所有属性都满足时，我们称该算法为抗碰撞消息摘要算法。目前尚不清楚抗碰撞消息摘要算法是否可能存在。

1996 年，在 MD5 的过程中发现了一个弱点。虽然这并非一个明显的致命弱点，但密码学家开始推荐其他算法，例如 SHA-1，后来也发现 SHA-1 存在漏洞。2004 年，揭示 MD5 也不具备抗碰撞性，且不适用于依赖类似安全套接层（SSL）证书或数字签名属性的应用程序 [3]。同年，还在 MD5 中发现了缺陷，使得该算法用于安全目的的进一步使用变得值得怀疑，具体来说，许多研究人员描述了如何创建一对共享相同 MD5 校验和的文件。在 2005 年、2006 年和 2007 年间，破解 MD5 方面取得了进一步进展。2008 年 12 月，一组研究人员使用此技术伪造 SSL 证书有效性，卡内基梅隆大学软件工程研究所目前表示 MD5 “应被视为密码学上已破解且不宜进一步使用” [7]，且美国政府拥有的大多数应用程序现在使用 SHA-2 哈希函数系列 [8]。

## 10.2 设计原则

MD5 遵循由 Merkle 和 Damgård 提出的设计原则。其基本方案是以分块方式构建哈希。简而言之，MD5 由两个阶段组成：填充阶段和压缩阶段。在填充阶段，一些额外位（1 到 512 位）会附加到输入消息上。结果与 448 mod 512 兼容。之后，初始消息的长度被转换为 64 位二进制字符串（如果长度大于 2^64，则使用低 64 位），这些 64 位也会添加到消息的末尾。因此，填充阶段以一个可能包含一个或多个 512 位块的位流结束。在压缩阶段，对每个 512 位块使用压缩函数并生成 128 位输出。前一轮的输出始终参与下一轮的计算。

## 10.3 算法描述

MD5 将可变长度的消息处理为固定的 128 位输出。输入消息被分割成 512 位块的块（十六个 32 位字）；消息会被填充，使其长度能被 512 整除。填充的工作方式是首先在消息末尾添加一个单独的位 1。随后，附加所需数量的零（0），使消息长度达到 512 的倍数少 64 位（448 mod 512）。剩余位用 64 位填充，这些位表示原始消息的长度，模 2^64。该算法在 128 位状态上运行，该状态分为四个 32 位字，此处表示为 h0、h1、h2 和 h3。这些值被设置为正固定常数。之后，主算法依次使用每个 512 位消息块来改变状态。消息块的处理包括四个类似阶段，称为轮，每轮由基于非线性函数 F、模加法的 16 个类似操作组成，



![](img/648975ece79a6ebc960543c56941acb9_207_0.png)

图 10.1 MD5的操作模型。

and left boolean. Hence, there are three kinds of operations in MD5: bit-wise Boolean operation, modular addition, and cyclic shift operation. All three operations are very fast on 32-bit machines, which make MD5 quite fast.

MD5 consists of 64 of these operations, stated in Figure 10.1, grouped in four rounds of 16 actions. F is a function that is nonlinear in nature; in each round one function is used. M_i denotes a 32-bit block of the message input, and K_i denotes a 32-bit constant.

The algorithm of MD5 can be described in five steps:

- 1. Add padding bits behind the input message.
- 2. Add a 64-bit binary string that is the representation of the message's length.
- 3. Initialize four 32-bit values.
- 4. Compress every 512-bit block.
- 5. Generate the 128-bit output.

### 10.3.1 在输入消息后面添加填充位

This step is to elongate the initial message and make its length congruent to 448 mod 512. First, a single bit 1 is appended to the message. Then, a series of 0 bits are appended so that length (the padded message) ≡ 448 mod 512. For example, suppose the initial message has 1000 bits. Then, this step will add 1 bit 1 and 471 bits 0. As another example, consider a message with just 448 bits. As the algorithm does not check whether the primary length is congruent to 448 mod 512, 1 bit 1 and 511 bits 0 will be appended to the message. As a result, the padding bits' length is at least 1 and at most 512.

```
new_len = initial_len + 1;
while ((new_len % 64) != 56) {
    new_len++;
}
msg = new uint8_t[new_len + 8];
```

### 10.3.2 添加表示消息长度的64位二进制字符串

Consideration should be paid to the meaning of the 64-bit binary string. One should not regard it as the first 64 bits of the initial message. It is the binary representation of the length of the preliminary message. For example, assume the message length is 1000 bits. Its 64-bit binary representation would be 0x00000000000003E8. If the message is very lengthy, larger than 2^64, only the lower 64 bits of its binary representation are used.

```
msg[initial_len] = 0x80; // append the "1" bit; most significant bit is "first"
for (offset = initial_len + 1; offset < new_len; offset++)
    msg[offset] = 0;
```

### 10.3.3 初始化四个32位值

These four 32-bit variables stated below would be used to compute the message digest. In the Implementation 1 section, these variables are mentioned as h0, h1, h2, and h3 and their initial values are

```
h0 = 0x67452301;
h1 = 0xefcdab89;
h2 = 0x98badcfe;
h3 = 0x10325476;
```

### 10.3.4 压缩每个512位块

Four supplementary functions will be defined such that each function takes an input of three 32-bit words and produces a 32-bit word output [2].

- F (X, Y, Z) = XY 或 非(X) Z
- G (X, Y, Z) = XZ 或 Y 非(Z)
- H (X, Y, Z) = X 异或 Y 异或 Z
- I (X, Y, Z) = Y 异或 (X 或 非(Z))

In each bit position, F acts as a condition such that if X, then Y, otherwise, Z. The function F might have been defined using addition instead of or since XY and not (X) Z will never have 1's in the same bit position. The functions G, H, and I are similar to the function F, which performs in bit-wise parallel to produce its output from the bits of X, Y, and Z so that the corresponding bits of X, Y, and Z are independent and unbiased. Therefore, each bit of G (X, Y, Z), H (X, Y, Z), and I (X, Y, Z) will be independent and unbiased [2].

This step uses a 64-element table T [1, ..., 64] constructed from the sine function. Let T[i] denote the ith element of the table, which is equal to the integer part of 4294967296 times abs(sin(i)), where i is in radians. After that, it performs four rounds of hashing for each 16-word block [2]:

```
for (j = 0; j < 64; j++)
    k[j] = fabs(sin(j + 1) * pow(2, 32));
```

For processing each 16-word block, do the following operation:

```
offset = 0;
do {
    // break chunk into sixteen 32-bit words
    // w[j], 0 <= j <= 15
    for (i = 0; i < 16; i++)
        w[i] = to_int32(msg + offset + i * 4);
    a = h0;
    b = h1;
    c = h2;
    d = h3;
    for (i = 0; i < 64; i++) {
        if (i < 16) {
            f = (b & c) | ((~b) & d);
            g = i;
        } else if (i < 32) {
            f = (d & b) | ((~d) & c);
            g = (5 * i + 1) % 16;
        } else if (i < 48) {
            f = b ^ c ^ d;
            g = (3 * i + 5) % 16;
        } else {
            f = c ^ (b | (~d));
            g = (7 * i) % 16;
        }
    }
    temp = d;
    d = c;
    c = b;
    b = b + LEFTROTATE((a + f + k[i] + w[g]), r[i]);
    a = temp;
}
h0 += a;
h1 += b;
h2 += c;
h3 += d;
offset += 64;
} while (offset < new_len);
```

### 10.3.5 生成128位输出

Finally, the message digest is produced by doing h0 append h1 append h2 append h3.

```
to_bytes(h0, digest);
to_bytes(h1, digest + 4);
to_bytes(h2, digest + 8);
to_bytes(h3, digest + 12);
```

## 10.4 示例

Input message: The quick brown fox jumps over the lazy dog.

### 添加填充位之前的消息:

| 01010100 | 01101000 | 01100101 | 00100000 | 01110001 |
| --- | --- | --- | --- | --- |
| 01110101 | 01101001 | 01100001 | 01101001 | 01100000 |
| 01100010 | 01110010 | 01101111 | 01110111 | 01101110 |
| 01000000 | 01100110 | 01101111 | 01111000 | 01000000 |
| 01101010 | 01110101 | 01101011 | 01110011 | 01101001 |
| 00100000 | 01101111 | 01100110 | 01100001 | 01110100 |
| 00100000 | 01110011 | 01100101 | 01110010 | 01101100 |
| 01100100 | 01100001 | 01100111 | 00100000 | 01100100 |
| 01101111 | 01100111 | 01100011 | 01101000 | 01000000 |

### 添加填充位之后的消息:

| 01010100 | 01101000 | 01100101 | 00100000 | 01110001 |
| --- | --- | --- | --- | --- |
| 01110101 | 01101001 | 01100001 | 01101001 | 01100000 |
| 01100010 | 01110010 | 01101111 | 01110111 | 01101110 |
| 01000000 | 01100110 | 01101111 | 01111000 | 01000000 |
| 01101010 | 01110101 | 01101011 | 01110011 | 01101001 |
| 00100000 | 01101111 | 01100110 | 01100001 | 01110100 |
| 00100000 | 01110011 | 01100101 | 01110010 | 01101100 |
| 01100100 | 01100001 | 01100111 | 00100000 | 01100100 |
| 01101111 | 01100111 | 01100011 | 01101000 | 01000000 |
| 00000000 | 00000000 | 00000000 | 00000000 | 00000000 |
| 00000000 | 00000000 | 00000000 | 00000000 | 00000000 |
| 00000000 | 01011000 | 00000001 | 00000000 | 00000000 |
| 00000000 | 00000000 | 00000000 | 00000000 | 00000000 |

MD5操作（包含64轮）:

### 第 [1] 轮:

```
h0: 01110110 01010100 00110010 00010000
h1: 10000100 00010000 11101010 11010111
h2: 10001001 10101011 11001101 11011111
h3: 11111110 11011100 10111010 10011000
```

### 第 [2] 轮:

```
h0: 11111110 11011100 10111010 10011000
h1: 01001001 10000100 11000111 11111100
h2: 10000100 00010000 11010100 11010111
h3: 10001001 10101011 11001101 11101111
```

### 第 [3] 轮:

```
h0: 10001001 10101011 11001101 11101111
h1: 01011100 10010010 01001111 00110000
h2: 01001001 10000100 11000111 11111100
h3: 10000100 00010000 11101010 11010111
```

### 第 [63] 轮:

```
h0: 00011111 00001101 00010100 00001000
h1: 01101101 11111011 01100010 10011100
h2: 11001100 01001111 11100111 11000101
h3: 10011101 11101101 00110111 00110110
```

### 第 [64] 轮:

```
h0: 10011101 11110111 00110111 00110110
h1: 10101110 01111111 11101000 10010010
h2: 01101101 11111011 01100010 10011100
h3: 11001100 01001111 11100111 11000101
```

最终输出: 9e107d9d372bb6826bd81d3542a419d6.

## 10.5 实现 1

```
#include <stdio.h>
#include <cstring>
#include <cmath>
#include <iostream>
#include <cstdlib>
#include <bitset>
#include <climits>
using namespace std;
#define KEY 64
#define SIZE 1000
#define LEFTROTATE(x, c) (((x) << (c)) | ((x) >> (32 - (c))))
class cryptography {
uint32_t k[KEY];
int j;
public:
    void to_bytes(uint32_t val, uint8_t *bytes);
    uint32_t to_int32(const uint8_t *bytes);
    void MD_5(const uint8_t *initial_msg, size_t initial_len, uint8_t *digest);
};

template<typename T>
void show_binrep(const T &a)
{
    const char* beg = reinterpret_cast<const char*>(&a);
    const char* end = beg + sizeof(a);
    while (beg != end)
        std::cout << std::bitset<CHAR_BIT>(*beg++) << ' ';
    std::cout << '\t';
}

void cryptography::to_bytes(uint32_t val, uint8_t *bytes)
{
    bytes[0] = (uint8_t) val;
    bytes[1] = (uint8_t) (val >> 8);
    bytes[2] = (uint8_t) (val >> 16);
    bytes[3] = (uint8_t) (val >> 24);
}

uint32_t cryptography::to_int32(const uint8_t *bytes)
{
    return (uint32_t) bytes[0] | ((uint32_t) bytes[1] << 8) |
           ((uint32_t) bytes[2] << 16) | ((uint32_t) bytes[3] << 24);
}

void cryptography::MD_5(const uint8_t *initial_msg, size_t initial_len, uint8_t *digest) {
    for (j = 0; j < 64; j++)
        k[j] = fabs(sin(j + 1) * pow(2, 32));

    // r specifies the per-round shift amounts
    const uint32_t r[] = {7, 12, 17, 22, 7, 12, 17, 22, 7,
                          12, 17, 22, 7, 12, 17, 22, 5, 9, 14, 20, 5, 9, 14,
                          20, 5, 9, 14, 20, 5, 9, 14, 20, 4, 11, 16, 23, 4,
                          11, 16, 23, 4, 11, 16, 23, 4, 11, 16, 23, 6, 10, 15,
                          21, 6, 10, 15, 21, 6, 10, 15, 21, 6, 10, 15, 21};
}
```





```cpp
uint32_t h0, h1, h2, h3;

// Message (to prepare)
uint8_t *msg = NULL;

size_t new_len, offset;
uint32_t w[16];
uint32_t a, b, c, d, i, f, g, temp;

// Initialize variables - simple count in nibbles:
h0 = 0x67452301;
h1 = 0xefcdab89;
h2 = 0x98badcfe;
h3 = 0x10325476;

// Pre-processing:
// append "1" bit to message
// append "0" bits until message length in bits ≡ 448 (mod 512)
// append length mod (2^64) to message

new_len = initial_len + 1;
while ((new_len % 64) != 56) {
    new_len++;
}

msg = new uint8_t[new_len + 8];

memcpy(msg, initial_msg, initial_len);
msg[initial_len] = 0x80; // append the "1" bit; most significant bit is "first"
for (offset = initial_len + 1; offset < new_len; offset++) {
    msg[offset] = 0; // append "0" bits
}

// append the len in bits at the end of the buffer.
to_bytes(initial_len * 8, msg + new_len);
// initial_len >> 29 = initial_len * 8 >> 32, but avoids overflow.
to_bytes(initial_len >> 29, msg + new_len + 4);

// binary representation of the message after padding

/*
for (int i = 0; i < new_len + 8; i++) {
    show_binrep(msg[i]);
}
/*
cout << endl;
// Process the message in successive 512-bit chunks:
// for each 512-bit chunk of message:
offset = 0;
do {
    // break chunk into sixteen 32-bit words w[j],
    // 0 <= j <= 15
    for (i = 0; i < 16; i++)
        w[i] = to_int32(msg + offset + i * 4);
    // Initialize hash value for this chunk:
    a = h0;
    b = h1;
    c = h2;
    d = h3;
    // Main loop:
    for (i = 0; i < 64; i++) {
        if (i < 16) {
            f = (b & c) | ((~b) & d);
            g = i;
        } else if (i < 32) {
            f = (d & b) | ((~d) & c);
            g = (5 * i + 1) % 16;
        } else if (i < 48) {
            f = b ^ c ^ d;
            g = (3 * i + 5) % 16;
        } else {
            f = c ^ (b | (~d));
            g = (7 * i) % 16;
        }
        temp = d;
        d = c;
        c = b;
        b = b + LEFTROTATE((a + f + k[i] + w[g]), r[i]);
        a = temp;
    }
    /*
    cout << "Round: [" << i + 1 << "]" << endl;
```

```cpp
cout << "h0: ";
show_binrep(a);
cout << "'\n' << 'h1: ";
cout << binrep(a);
show_binrep(b);
cout << "'\n' << 'h2: ";
cout << binrep(b);
show_binrep(c);
cout << "'\n' << 'h3: ";
cout << binrep(c);
show_binrep(d);
cout << endl;
/*
// Add this chunk's hash to result so far:
h0 += a;
h1 += b;
h2 += c;
h3 += d;

offset += 64;
} while (offset < new_len);
// cleanup
delete msg;
// var char digest[16] := h0 append h1 append h2
// append h3
// (Output is in little-endian)
to_bytes(h0, digest);
to_bytes(h1, digest + 4);
to_bytes(h2, digest + 8);
to_bytes(h3, digest + 12);
}

int main() {
    char msg[SIZE] = "The quick brown fox jumps over the\nlazy dog";
    int i;
    uint8_t msg_digest[16];

    cout << msg << endl << endl;

    Cryptography cp;
    cp.MD_5((uint8_t *)msg, strlen(msg), msg_digest);
```

```cpp
/*
for (int i = 0; i < strlen(msg); i++) {
    show_binrep(msg[i]);
}
*/
cout << endl << endl;
for (i = 0; i < 16; i++) {
    printf("%2.2x", msg_digest[i]);
}
printf("\n");
return 0;
}
```

## 10.6 实现 2 [5,6]

```cpp
/* MD5
Converted to C++ class by Frank Thilo (thilo@unix-ag.org) for bzflag
(http://www.bzflag.org). Based on: md5.h and md5.c reference implementation of RFC 1321.
Copyright (C) 1991-1992, RSA Data Security, Inc. Created 1991.
All rights reserved.

License to copy and use this software is granted provided that it
is identified as the "RSA Data Security, Inc. MD5 Message-Digest
Algorithm" in all material mentioning or referencing this software or
this function.

License is also granted to make and use derivative works provided
that such works are identified as "derived from the RSA Data Security,
Inc. MD5 Message-Digest Algorithm" in all material mentioning or
referencing the derived work.

RSA Data Security, Inc. makes no representations concerning
either the merchantability of this software or the suitability of this
software for any particular purpose. It is provided "as is" without
express or implied warranty of any kind.

These notices must be retained in any copies of any part of this
documentation or software.
*/

#include <cstring>
#include <iostream>
#include <cstdio>

using namespace std;

class MD5 {
public:
    typedef unsigned int size_type; // must be 32bit
    MD5();
    MD5(const string& text);
    void update(const unsigned char *buf, size_type length);
    void update(const char *buf, size_type length);
    MD5& finalize();
    string hexdigest() const;
    friend ostream& operator<<(ostream&, MD5 md5);

private:
    void init();
    typedef unsigned char uint1; // 8bit
    typedef unsigned int uint4; // 32bit
    enum { blocksize = 64 }; // VC6 won't eat a const static
    int here;

    void transform(const uint1 block[blocksize]);
    static void decode(uint4 output[], const uint1 input[], size_type len);
    static void encode(uint1 output[], const uint4 input[], size_type len);

    bool finalized;
    uint1 buffer[blocksize]; // bytes that didn't fit in last 64 byte chunk
    uint4 count[2]; // 64bit counter for number of bits (lo, hi)
    uint4 state[4]; // digest so far
    uint1 digest[16]; // the result

    // low level logic operations
    static inline uint4 F(uint4 x, uint4 y, uint4 z);
    static inline uint4 G(uint4 x, uint4 y, uint4 z);
    static inline uint4 H(uint4 x, uint4 y, uint4 z);
    static inline uint4 I(uint4 x, uint4 y, uint4 z);
    static inline uint4 rotate_left(uint4 x, int n);
    static inline void FF(uint4 &a, uint4 b, uint4 c, uint4 d, uint4 x, uint4 s, uint4 ac);
    static inline void GG(uint4 &a, uint4 b, uint4 c, uint4 d, uint4 x, uint4 s, uint4 ac);
    static inline void HH(uint4 &a, uint4 b, uint4 c, uint4 d, uint4 x, uint4 s, uint4 ac);
    static inline void II(uint4 &a, uint4 b, uint4 c, uint4 d, uint4 x, uint4 s, uint4 ac);
};

string md5(const string str);

// F, G, H and I are basic MD5 functions.

inline MD5::uint4 MD5::F(uint4 x, uint4 y, uint4 z) {
    return (x & y) | (~x & z);
}

inline MD5::uint4 MD5::G(uint4 x, uint4 y, uint4 z) {
    return (x & z) | (y & ~z);
}

inline MD5::uint4 MD5::H(uint4 x, uint4 y, uint4 z) {
    return x ^ y ^ z;
}

inline MD5::uint4 MD5::I(uint4 x, uint4 y, uint4 z) {
    return y ^ (x | ~z);
}

// rotate_left rotates x left n bits.

inline MD5::uint4 MD5::rotate_left(uint4 x, int n) {
    return (x << n) | (x >> (32 - n));
}

// FF, GG, HH, and II transformations for rounds 1, 2,
// 3, and 4.
// Rotation is separate from addition to prevent
// re-computation.

inline void MD5::FF(uint4 &a, uint4 b, uint4 c, uint4 d, uint4 x, uint4 s, uint4 ac) {
    a = rotate_left(a + F(b, c, d) + x + ac, s) + b;
}

inline void MD5::GG(uint4 &a, uint4 b, uint4 c, uint4 d, uint4 x, uint4 s, uint4 ac) {
    a = rotate_left(a + G(b, c, d) + x + ac, s) + b;
}

inline void MD5::HH(uint4 &a, uint4 b, uint4 c, uint4 d, uint4 x, uint4 s, uint4 ac) {
    a = rotate_left(a + H(b, c, d) + x + ac, s) + b;
}

inline void MD5::II(uint4 &a, uint4 b, uint4 c, uint4 d, uint4 x, uint4 s, uint4 ac) {
    a = rotate_left(a + I(b, c, d) + x + ac, s) + b;
}

// default constructor, just initialize
MD5::MD5() {
    init();
}

// nifty shortcut ctor, compute MD5 for string and
// finalize it right away
MD5::MD5(const string &text) {
    init();
    update(text.c_str(), text.length());
    finalize();
}

void MD5::init() {
    finalized = false;

    count[0] = 0;
    count[1] = 0;

    // load magic initialization constants.
    state[0] = 0x67452301;
    state[1] = 0xefcdab89;
    state[2] = 0x98badcfe;
    state[3] = 0x10325476;
}

// decodes input (unsigned char) into output (uint4).
// Assumes len is a multiple of 4.
void MD5::decode(uint4 output[], const uint1 input[], size_type len) {
    for (unsigned int i = 0, j = 0; j < len; i++, j += 4)
        output[i] = ((uint4) input[j]) | (((uint4) input[j + 1]) << 8) |
                    (((uint4) input[j + 2]) << 16) | (((uint4) input[j + 3]) << 24);
}

// encodes input (uint4) into output (unsigned char).
// Assumes len is
// a multiple of 4.

void MD5::encode(uint1 output[], const uint4 input[], size_type len) {
    for (size_type i = 0, j = 0; j < len; i++, j += 4) {
        output[j] = (input[i] & 0xff);
        output[j + 1] = (input[i] >> 8) & 0xff;
        output[j + 2] = (input[i] >> 16) & 0xff;
        output[j + 3] = (input[i] >> 24) & 0xff;
    }
}

// apply MD5 algorithm on a block

void MD5::transform(const uint1 block[blocksize]) {
    uint4 a = state[0], b = state[1], c = state[2], d = state[3], x[16];
    decode(x, block, blocksize);

    /* Round 1 */
    FF(a, b, c, d, x[0], 7, 0xd76aa478); /* 1 */
    FF(d, a, b, c, x[1], 12, 0xe8c7b756); /* 2 */
    FF(c, d, a, b, x[2], 17, 0x242070db); /* 3 */
    FF(b, c, d, a, x[3], 22, 0xc1bdceee); /* 4 */
    FF(a, b, c, d, x[4], 7, 0xf57c0faf); /* 5 */
    FF(d, a, b, c, x[5], 12, 0x4787c62a); /* 6 */
    FF(c, d, a, b, x[6], 17, 0xa8304613); /* 7 */
    FF(b, c, d, a, x[7], 22, 0xfd469501); /* 8 */
    FF(a, b, c, d, x[8], 7, 0x698098d8); /* 9 */
    FF(d, a, b, c, x[9], 12, 0x8b44f7af); /* 10 */
    FF(c, d, a, b, x[10], 17, 0xffff5bb1); /* 11 */
    FF(b, c, d, a, x[11], 22, 0x895cd7be); /* 12 */
    FF(a, b, c, d, x[12], 7, 0x6b901122); /* 13 */
    FF(d, a, b, c, x[13], 12, 0xfd987193); /* 14 */
    FF(c, d, a, b, x[14], 17, 0xa679438e); /* 15 */
    FF(b, c, d, a, x[15], 22, 0x49b40821); /* 16 */

    /* Round 2 */
    GG(a, b, c, d, x[1], 5, 0xf61e2562); /* 17 */
    GG(d, a, b, c, x[6], 9, 0xc040b340); /* 18 */
```


```
GG (c, d, a, b, x[11], 14, 0x265e5a51);/* 19 */
GG (b, c, d, a, x[0], 20, 0xe9b6c7aa);/* 20 */
GG (a, b, c, d, x[5], 5, 0xd62f105d);/* 21 */
GG (d, a, b, c, x[10], 9, 0x2441453);/* 22 */
GG (c, d, a, b, x[15], 14, 0xd8a1e681);/* 23 */
GG (b, c, d, a, x[4], 20, 0xe7d3fbc8);/* 24 */
GG (a, b, c, d, x[9], 5, 0x21e1cde6);/* 25 */
GG (d, a, b, c, x[14], 9, 0xc33707d6);/* 26 */
GG (c, d, a, b, x[3], 14, 0xf4d50d87);/* 27 */
GG (b, c, d, a, x[8], 20, 0x455a14ed);/* 28 */
GG (a, b, c, d, x[13], 5, 0xa9e3e905);/* 29 */
GG (d, a, b, c, x[2], 9, 0xfcefa3f8);/* 30 */
GG (c, d, a, b, x[7], 14, 0x676f02d9);/* 31 */
GG (b, c, d, a, x[12], 20, 0x8d2a4c8a);/* 32 */
```

### 第 3 轮

```
HH (a, b, c, d, x[5], 4, 0xfffa3942);/* 33 */
HH (d, a, b, c, x[8], 11, 0x8771f681);/* 34 */
HH (c, d, a, b, x[11], 16, 0x6d9d6122);/* 35 */
HH (b, c, d, a, x[14], 23, 0xfde5380c);/* 36 */
HH (a, b, c, d, x[1], 4, 0xa4beea44);/* 37 */
HH (d, a, b, c, x[4], 11, 0x4bdecfa9);/* 38 */
HH (c, d, a, b, x[7], 16, 0xf6bb4b60);/* 39 */
HH (b, c, d, a, x[10], 23, 0xbebfbc70);/* 40 */
HH (a, b, c, d, x[13], 4, 0x289b7ec6);/* 41 */
HH (d, a, b, c, x[0], 11, 0xeaa127fa);/* 42 */
HH (c, d, a, b, x[3], 16, 0xd4ef3085);/* 43 */
HH (b, c, d, a, x[6], 23, 0x4881d05);/* 44 */
HH (a, b, c, d, x[9], 4, 0xd9d4d039);/* 45 */
HH (d, a, b, c, x[12], 11, 0xe6db99e5);/* 46 */
HH (c, d, a, b, x[15], 16, 0x1fa27cf8);/* 47 */
HH (b, c, d, a, x[2], 23, 0xc4ac5665);/* 48 */
```

### 第 4 轮

```
II (a, b, c, d, x[0], 6, 0xf4292244);/* 49 */
II (d, a, b, c, x[7], 10, 0x432aff97);/* 50 */
II (c, d, a, b, x[14], 15, 0xab9423a7);/* 51 */
II (b, c, d, a, x[5], 21, 0xfc93a039);/* 52 */
II (a, b, c, d, x[12], 6, 0x655b59c3);/* 53 */
II (d, a, b, c, x[3], 10, 0x8f0ccc92);/* 54 */
II (c, d, a, b, x[10], 15, 0xffeff47d);/* 55 */
II (b, c, d, a, x[1], 21, 0x85845dd1);/* 56 */
II (a, b, c, d, x[8], 6, 0x6fa87e4f);/* 57 */
II (d, a, b, c, x[15], 10, 0xfe2ce6e0);/* 58 */
II (c, d, a, b, x[6], 15, 0xa3014314);/* 59 */
II (b, c, d, a, x[13], 21, 0x4e0811a1);/* 60 */
II (a, b, c, d, x[4], 6, 0xf7537e82);/* 61 */
II (d, a, b, c, x[11], 10, 0xbd3af235);/* 62 */
II (c, d, a, b, x[2], 15, 0x2ad7d2bb);/* 63 */
II (b, c, d, a, x[9], 21, 0xeb86d391);/* 64 */
```

```
state[0] += a;
state[1] += b;
state[2] += c;
state[3] += d;
```

```
//Zeroize sensitive information.
memset(x, 0, sizeof x);
}
```

```
void MD5::update(const unsigned char input[],
                 size_type length)
{
    //compute number of bytes mod 64
    size_type index = count[0] / 8 % blocksize;
    //Update number of bits
    if ((count[0] += (length << 3)) < (length << 3))
        count[1]++;
    count[1] += (length >> 29);
    //number of bytes we need to fill in buffer
    size_type firstpart = 64 - index;
    size_type i;
    //transform as many times as possible.
    if (length >= firstpart)
    {
        //fill buffer first, transform
        memcpy(&buffer[index], input, firstpart);
        transform(buffer);
        //transform chunks of blocksize (64 bytes)
        for (i = firstpart; i + blocksize <= length;
             i += blocksize)
            transform(&input[i]);
        index = 0;
    }
    else
        i = 0;
    //buffer remaining input
    memcpy(&buffer[index], &input[i], length - i);
}
```

```
//for convenience provide a version with signed char
void MD5::update(const char input[], size_type length)
{
    update((const unsigned char *)input, length);
}
```

```
//MD5 finalization. Ends an MD5 message-digest
//operation, writing the message digest and zeroizing the context.
MD5& MD5::finalize()
{
    static unsigned char padding[64] = {
        0x80, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
        0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0
    };

    if (!finalized) {
        //Save number of bits
        unsigned char bits[8];
        encode(bits, count, 8);
    }

    //pad out to 56 mod 64.
    size_type padLen = (index < 56) ? (56 - index) : (120 - index);
    update(padding, padLen);

    //Append length (before padding)
    update(bits, 8);

    //Store state in digest
    encode(digest, state, 16);
    //Zeroize sensitive information.
    memset(buffer, 0, sizeof buffer);
    memset(count, 0, sizeof count);

    finalized = true;
}

return *this;
}
```

```
//return hex representation of digest as string
```

```
string MD5::hexdigest() const
{
    if (!initialized)
        return "";

    char buf[33];
    for (int i = 0; i < 16; i++)
        sprintf(buf + i * 2, "%02X", digest[i]);
    buf[32] = 0;

    return string(buf);
}
```

```
ostream &operator<<(ostream &out, MD5 md5)
{
    return out << md5.hexdigest();
}
```

```
string md5(const string str)
{
    MD5 md5 = MD5(str);
    return md5.hexdigest();
}
```

```
int main(int argc, char *argv[])
{
    cout << "md5 of 'grape': " << md5("grape") << endl;
    return 0;
}
```

## 10.7 结论

消息摘要算法（如 MD5）主要用于实现数字签名，这需要上述所有一般属性。然而，属性要求可能因使用该算法的应用而异。应用程序可能依赖 MD5 的某些或所有属性。例如，某些应用程序使用 MD5 的单向属性。由于其伪随机性属性，MD5 也用作随机数生成机制的一部分。MD5 摘要在软件行业中被广泛使用，以确保传输的文件完好无损。例如，文件服务器通常为文件提供预计算的 MD5（称为 md5sum）校验和，以便用户可以匹配下载文件的校验和并验证完整性 [4]。大多数基于 Unix 的操作系统的发行版软件包中包含 MD5 求和实用程序。MD5 也可供 Windows 操作系统用户使用。他们可以安装 Microsoft 实用程序或使用第三方应用程序。这种类型的校验和也被 Android ROM（只读内存）使用。与其他摘要算法相比，MD5 简单且易于实现。它在 32 位机器上运行速度非常快。推断，找出两个具有相同消息摘要的消息的难度约为 2^64 次操作，而找出任何具有给定消息摘要的消息的难度约为 2^128 次操作。

## 参考文献

- 1. MD5. 命令行消息摘要实用程序, http://www.fourmilab.ch/md5/.
- 2. Li, J. MD5 消息摘要算法. 圣何塞州立大学计算机科学系.
- 3. MD5, 维基百科, http://en.wikipedia.org/wiki/MD5.
- 4. MD5 校验和, 维基百科, http://en.wikipedia.org/wiki/Md5sum.
- 5. MD5 消息摘要算法的可移植、快速且免费的实现 (RFC 1321), http://openwall.info/wiki/people/solar/software/public-domain-source-code/md5.
- 6. C++ MD5 函数, Zedwood, http://www.zedwood.com/article/cpp-md5-function.
- 7. CERT 漏洞通告 VU#836068. 2014 年 2 月 8 日从 Kb.cert.org 检索.
- 8. NIST.gov—计算机安全处—计算机安全资源中心. 从 csrc.nist.gov 检索.

## 目录

- 关键词 207
- 11.1 基本哈希函数概念 208
- 11.2 应用 208
- 11.3 SHA-1 步骤 209
- 11.3.1 追加原始消息长度和填充 209
- 11.3.2 初始化 210
- 11.3.3 消息处理 210
- 11.3.4 输出 212
- 11.4 示例 213
- 11.5 实现 216
- 11.6 结论 223

## 关键词

- 身份验证检查
- 哈希函数
- 完整性检查
- 安全哈希算法
- SHA-1

1990 年，Ron Rivest 发明了一种利用哈希函数概念的算法，称为消息摘要 4 (MD4)。他于 1992 年扩展了该算法，并将其命名为消息摘要 5 (MD5)。后来在 1993 年，美国国家标准与技术研究院 (NIST) 开发并发布了一种与 MD5 算法类似的算法，作为联邦信息处理标准 (FIPS 180)，称为安全哈希算法 (SHA)。它现在通常称为 SHA-0。在发现某些弱点之后


SHA，美国国家安全局（NSA）随即撤回了该出版物。随后，在 1995 年，NSA 发布了 SHA 的修订版，通常称为 SHA-1。在 SHA-1 算法中，在其压缩函数的消息调度中引入了一次按位旋转。

## 11.1 基本哈希函数概念

哈希函数是一种将任意长度的数据映射为固定长度数据的过程。哈希函数返回的值通常称为哈希值、哈希码、哈希和、校验和，或者简称为哈希。通常，哈希函数将数据压缩到固定大小，这可以被视为对原始数据的缩短引用。对于压缩，哈希函数通常利用数论中的单向函数；因此，它们是不可逆的。因此，当已知哈希值时，重建特定数据在计算上是不可行的。利用这一基本概念，已提出了一些哈希算法：SHA、SHA-1、SHA-224、SHA-256、SHA-384、SHA-512、SHA-512/224 和 SHA-512/256。每种算法在一个或多个参数方面与其他算法不同。表 11.1 说明了不同算法的各种参数。

这些不可逆哈希值被用于几种应用。它们将在下一节中详细讨论。

## 11.2 应用

哈希函数的一个现实应用是数据结构中的哈希表。在列表中线性搜索特定数据非常乏味；

| 算法 | 消息大小，M_i（位） | 块大小，B_i（位） | 字大小，W_i（位） | 消息摘要大小，D_i（位） |
|---|---|---|---|---|
| SHA-1 | <2^64 | 512 | 32 | 160 |
| SHA-224 | <2^64 | 512 | 32 | 224 |
| SHA-256 | <2^64 | 512 | 32 | 256 |
| SHA-384 | <2^128 | 1024 | 64 | 384 |
| SHA-512 | <2^128 | 1024 | 64 | 512 |
| SHA-512/224 | <2^128 | 1024 | 64 | 224 |
| SHA-512/256 | <2^128 | 1024 | 64 | 256 |

相反，可以利用数据的关键部分计算哈希值，以保留对整个数据的指示。现在，可以利用单次数据比较来找到所需数据，从而加速搜索机制。哈希函数的另一个应用是在密码学中，即编码和保护数据的科学。这是我们感兴趣的应用。哈希函数可用于检查一段数据的完整性，并且通常将生成的哈希值附加到原始数据上。在接收端接收到数据后，接收方利用类似的哈希函数创建哈希值。然后，比较两个哈希值以检查相等性。如果它们相似，接收方可以假设数据的完整性已得到保存。如果有人更改了数据，在这种情况下，两个哈希值不能相似。哈希函数也用于身份验证和验证。

## 11.3 SHA-1 的步骤

下面讨论 SHA-1 的处理步骤。

### 11.3.1 附加原始消息长度和填充

在开始处理消息 M 之前，首先对其进行填充，使其长度模 512 等于 448。如果消息已经是所需长度，仍然会执行填充。因此，填充位的数量可能在 1 到 512 位之间。填充从 1 位开始，后跟连续的零。最后 64 位保持空白。这些位用于存储原始消息的长度。这些操作在图 11.1 中说明。

![](img/648975ece79a6ebc960543c56941acb9_230_0.png)

图 11.1. 填充并附加原始消息长度后的消息格式。

### 11.3.2 初始化

SHA-1 生成一个由五个 32 位字组成的 160 位消息摘要。让我们将这些字称为 h0、h1、h2、h3 和 h4。在处理中使用这些字之前，它们使用以下值进行初始化：

```
h0 = 0x67452301
h1 = 0xefcdab89
h2 = 0x98badcfe
h3 = 0x10325476
h4 = 0xc3d2e1f0
```

这些值按照大端格式存储，这意味着字的最高字节被放置在低地址字节位置。这些值在经过不同轮次时会发生变化。SHA-1 中有 80 轮。在最后一轮之后，h0|h1|h2|h3|h4 的值被视为整个消息的消息摘要。这些轮次的详细信息将在本章后面讨论。

### 11.3.3 消息处理

如前所述，每条消息在生成最终消息摘要之前都要经过 80 个不同的轮次，如图 11.2 所示。可以从图中观察到，在每一轮中，会传递一个字，而从消息 M_n 中只能找到 16 个字。其余的字是使用以下表达式生成的：

```
W'_i = W_{i-3} \oplus W_{i-8} \oplus W_{i-14} \oplus W_{i-16}
```

然后将 W'_i 向左旋转 1 位以生成 W_i。与一个字一起，一个常数 K_t 会被传递到第 i 轮。K 的值随轮次变化如下：

- K_t = 0x5a827999 (0 <= t <= 19)
- K_t = 0x6ed9eba1 (20 <= t <= 39)
- K_t = 0x8f1bbcdc (40 <= t <= 59)
- K_t = 0xca62c1d6 (60 <= t <= 79)

![](img/648975ece79a6ebc960543c56941acb9_232_0.png)

图 11.2. 512 位块的处理。

每一轮从前一轮获取一个 160 位或 5 字的缓冲区值，初始轮除外，它从前一小节讨论的初始化技术获取此值。一轮中涉及的所有操作都在图 11.3 中描绘。每一轮使用一个函数 $F$，其计算方式如下：

- 假设，
- $A = h_{t-1, 1}$
- $B = h_{t-1, 2}$
- $C = h_{t-1, 3}$

![](img/648975ece79a6ebc960543c56941acb9_233_0.png)

图 11.3. 单轮的操作。

F = f(i, A, B, C) = (A \land B) \lor (\neg A \land C) \quad (0 <= i <= 19)
= A \oplus B \oplus C \quad (20 <= i <= 39)
= (A \land B) \lor (A \land C) \lor (B \land C) \quad (40 <= i <= 59)
= A \oplus B \oplus C \quad (60 <= i <= 79)

同样，一个函数可以由以下一组表达式定义：

h_{i,(1)} = h_{i-1,(0)}
h_{i,(2)} = LS_{30}(h_{i-1,(1)})
h_{i,(3)} = h_{i-1,(2)}
h_{i,(4)} = h_{i-1,(3)}
h_{i,(0)} = (((h_{i-1,(4)} \oplus F) \oplus LS_j(h_{i-1,(0)})) \oplus W_i) \oplus K_i

其中 LS_j 是将 j 位向左旋转，i 是轮次号。

### 11.3.4 输出

完成所有轮次后，按以下方式生成 160 位输出：

H_i = sum(H_{i-1}, b_{79})

在此过程中，所有块都被处理。最终的 160 位结果输出被视为消息摘要。下面给出了一个示例，以详细了解 SHA-1。

## 11.4 示例

以下示例演示了 SHA-1 算法生成 160 位消息摘要所遵循的过程。

- 1. 假设用户想要查找消息摘要的消息为：The quick fox jumps over the lazy dog，

- 2. 以下是上述消息的位级表示：

```
01010100 01101000 01100101 00100000 01110100 01101000
0111010101010001 01100001 01101001 011011100100000
01100110 01101111 01111000 00100000 01100111 01101111
01100110 01101111 01111000 00100000 01100111 01101111
01101001 01110011 00100000 01101111 01110110 01100101
01110010 01110100 01101000 01100101 01101100 01100100
01101111 01100111 00100000 01100100 01101111 01100111
01011111 01101111 01101111 01101110 01100100 01100100
01101111 01100111
```

- 3. 该消息包含 304 位。因此，有必要对消息进行填充，使其长度模 512 等于 448。由于输入的消息长度为 304 位，需要 144 位填充。第一位是 1，其余 143 位是零。在末尾，附加一个 64 位值，表示原始消息的大小。对于此特定示例，填充并附加原始消息长度后，我们可以得到以下消息：

```
01010100 01101000 01100101 00100000 01110100 01101000
0111010101010001 01100001 01101001 011011100100000
01100110 01101111 01111000 00100000 01100111 01101111
01100110 01101111 01111000 00100000 01100111 01101111
01101001 01110011 00100000 01101111 01110110 01100101
01110010 01110100 01101000 01100101 01101100 01100100
01101111 01100111 00100000 01100100 01101111 01100111
01011111 01101111 01101111 01101110 01100100 01100100
01101111 01100111
01000000 00000000 00000000 00000000 00000000 00000000
0000000000000000 00000000 00000000 00000000 00000000 00000000
00000000 00000000 00000000 00000000 00000000
0000000000000000 00000000 0000000000000000
```




4. 上述消息现被分为 16 个字，并用于 0 到 15 之间的 16 个不同轮次。前 32 位存储在 W0 中，最后 32 位存储在 W15 中。如何从消息中计算其他可获取的字在前面已讨论过。使用 160 位缓冲区来存储哈希函数的结果。在此示例中，W0 = 01010100 01101000 01101001 00100000 01010011 01010100 01000001 01010011 01001111，即 0x5a827999，或 01010101000000100111100110001001（二进制）。最初，160 位缓冲区按如下方式初始化：

```
h0: 00000001 00100011 01000101 01100111
h1: 10001001 10101011 11001101 11101111
h2: 11111110 11011100 10111010 10011000
h3: 01110110 01010100 00110010 00010000
h4: 11110000 11100001 11001010 11000011
```

第 0 轮后：

```
h0: 11010011 11111101 00011100 11110100
h1: 00000001 00010011 01000101 01100111
h2: 11100010 01101010 11111001 01111011
h3: 11111110 11011100 10111010 10011000
h4: 01110110 01010100 00110010 00010000
```

第 1 轮后：

```
h0: 11101110 11110000 11000101 01011011
h1: 11010011 11111101 00011100 11110100
h2: 10000000 01010001 11010001 01011001
h3: 11100010 01101010 11111001 01111011
h4: 11111110 11011100 10111010 10011000
```

第 2 轮后：

```
h0: 10110001 00101010 00001111 00110011
h1: 11101110 11110000 11000101 01011011
h2: 01110100 00111111 00000111 11111101
h3: 10000000 01010001 11010001 01011001
h4: 11100010 01101010 11111001 01111011
```

第 3 轮后：

```
h0: 01111010 00111101 10010000 00001001
h1: 10110001 00100101 00001111 00110011
h2: 00111011 01111100 11110001 10010110
h3: 01110100 00111111 00000111 11111101
h4: 11000000 01001000 11010001 01011001
```

第 4 轮后：

```
h0: 00101111 00100011 11001101 00110001
h1: 01111010 00111101 10010000 00001001
h2: 10110001 11001001 11000011 01001100
h3: 00111011 01111100 11110001 10010110
h4: 01110100 00111111 00000111 11111101
```

...

最终轮后（即第 79 轮）：

```
h0: 10100110 11101101 10001111 00011011
h1: 11011100 01010111 10011001 10111010
h2: 01000000 01000111 11111110 00000110
h3: 01000011 11001000 00111000 00101110
h4: 00010100 00111010 00100010 11100001
```

由于消息小于 512 位，单个块处理足以得出最终消息摘要。如果是较大的块，此过程需要继续，直到所有块都处理完毕。

因此，最终消息摘要将是

```
h0: 10100111 00010000 11010101 10000010
h1: 01100101 00000011 01100111 10101010
h2: 00111110 00100100 10111001 10011111
h3: 01111001 00011100 01101011 00111110
h4: 00000100 00001110 11110101 10100100
```

消息摘要（十六进制）：

```
82d510a7aa6703659fb2433e6eb1cba94f51c04
```

## 11.5 实现

与 SHA-1 算法相关的所有代码（及程序文件）均已包含在下方，并附有相关注释。

```
/** SHA1.h file **/
#ifndef SHA1_H_
#define SHA1_H_

#include <stdint.h>
#include <vector>
#include <iostream>
#include <stdio.h>
#include <bitset>
#include <climits>

using namespace std;

#define MB 64//size of the message block in bytes
#define AB 8//appended bytes where the length of the message is stored
#define Byte 8

template<typename T>
void show_binrep(const T& a)
{
    const char* beg = reinterpret_cast<const char*>(&a);
    const char* end = beg + sizeof(a);
    while(beg != end)
    std::cout<<std::bitset<CHAR_BIT>(*beg++) << ' ';
    std::cout<<'\t';
}

class SHA1 {
public:
    SHA1();
    ~SHA1();

    void Reset();
    void SetMessage();
    void MessageBlockProcessing(uint8_t* MessageBlock);
    void MessagePadding();
    void Rounds (uint32_t *DB, uint32_t W, uint32_t K, int round_num);
    void Result();
    void ClearMessageBlock();
    void ClearDigestBlock();
    void ShowMessageDigest();
private:
    uint8_t _MessageBlock[64];
    uint32_t _DigestBlock[5];
    uint8_t * _Message;
    vector<char> InputMessage;
    uint64_t _MessageSize;
    uint64_t _MessageSizeAfterPadding;
};

#endif //SHA1_H_

/** SHA1.cpp file */
#include <cstdlib>
#include "SHA1.h"

#define LeftCircularShift(bits,word) (((word) << (bits)) | ((word) >> (32-(bits))))

SHA1::SHA1 ()
{
    Reset();
}

SHA1::~SHA1 () {}

void SHA1::ClearMessageBlock()
{
    for (int i = 0; i < MB; i++) {
        _MessageBlock[i] = 0;
    }
}

void SHA1::ClearDigestBlock()
{
    for (int i = 0; i < 5; i++) {
        _DigestBlock[i] = 0;
    }
}

void SHA1::Reset ()
{
    ClearMessageBlock();
    ClearDigestBlock();

    _DigestBlock[0] = 0x67452301;
    _DigestBlock[1] = 0xEFCDAB89;
    _DigestBlock[2] = 0x98BADCFE;
    _DigestBlock[3] = 0x10325476;
    _DigestBlock[4] = 0xC3D2E1F0;
}

void SHA1::ShowMessageDigest ()
{
    cout << "h0: "; show_binrep(_DigestBlock[0]); cout << endl;
    cout << "h1: "; show_binrep(_DigestBlock[1]); cout << endl;
    cout << "h2: "; show_binrep(_DigestBlock[2]); cout << endl;
    cout << "h3: "; show_binrep(_DigestBlock[3]); cout << endl;
    cout << "h4: "; show_binrep(_DigestBlock[4]); cout << endl;
}

void SHA1::SetMessage() {
    cout << "Put a message (press enter to finish): ";
    char c = getchar();
    while (c != '\n') {
        InputMessage.push_back(c);
        c = getchar();
    }
    MessagePadding();
}

void SHA1::MessagePadding()
{
    uint64_t _MessageSize = (uint64_t)InputMessage.size();
    uint64_t n = ((_MessageSize + AB) / MB) + 1;
    _MessageSizeAfterPadding = n * MB;
    _Message = new uint8_t[_MessageSizeAfterPadding];

    int padding_bytes = _MessageSizeAfterPadding - (_MessageSize + AB);
    cout << dec << "Number of padding bytes are: " << padding_bytes << endl;
    for (uint64_t i = 0; i < _MessageSize; i++) {
        _Message[i] = InputMessage[i];
    }
    _Message[_MessageSize] = 0x80;

    for (int i = _MessageSize + 1; i < _MessageSizeAfterPadding; i++) {
        _Message[i] = 0;
    }

    uint64_t MessageSizeInBit = _MessageSize * Byte;

    _Message[56] = (MessageSizeInBit & 0x000000000000ff00) >> 56;
    _Message[57] = (MessageSizeInBit & 0x000000000000ff00) >> 48;
    _Message[58] = (MessageSizeInBit & 0x000000000000ff00) >> 40;
    _Message[59] = (MessageSizeInBit & 0x000000000000ff00) >> 32;
    _Message[60] = (MessageSizeInBit & 0x000000000000ff00) >> 24;
    _Message[61] = (MessageSizeInBit & 0x000000000000ff00) >> 16;
    _Message[62] = (MessageSizeInBit & 0x000000000000ff00) >> 8;
    _Message[63] = MessageSizeInBit & 0x00000000000000ff;

    for (int i = 0; i < _MessageSizeAfterPadding; i++) {
        show_binrep(_Message[i]);
    }
}

void SHA1::Rounds (uint32_t *DB, uint32_t W,
                   uint32_t K, int round_num)
{
    uint32_t temp; /* Temporary word value */

    cout << endl;

    if (round_num >= 0 && round_num < 20) {
        temp = LeftCircularShift(5, DB[0]) +
               ((DB[1] & DB[2]) | ((~DB[1]) & DB[3])) +
               DB[4] + W + K;
        DB[4] = DB[3];
        DB[3] = DB[2];
        DB[2] = LeftCircularShift(30, DB[1]);
        DB[1] = DB[0];
        DB[0] = temp;
        cout << "Round: " << round_num << endl;
        ShowMessageDigest();
    }

    else if (round_num >= 20 && round_num < 40) {
        temp = LeftCircularShift(5, DB[0]) + (DB[1] ^ DB[2] ^ DB[3]) + DB[4] + W + K;
        DB[4] = DB[3];
        DB[3] = DB[2];
        DB[2] = LeftCircularShift(30, DB[1]);
        DB[1] = DB[0];
        DB[0] = temp;
        cout << "Round: " << round_num << endl;
        ShowMessageDigest();
    }
    else if (round_num > 40 && round_num < 60) {
        temp = LeftCircularShift(5, DB[0]) +
               (DB[2] & DB[3]) | (DB[1] & DB[2]) | (DB[1] & DB[3]) |
               (DB[1] & DB[3]);
        DB[4] = DB[3];
        DB[3] = DB[2];
        DB[2] = LeftCircularShift(30, DB[1]);
        DB[1] = DB[0];
        DB[0] = temp;
        cout << "Round: " << round_num << endl;
        ShowMessageDigest();
    }
    else if (round_num > 60 && round_num < 80) {
        temp = LeftCircularShift(5, DB[0]) + (DB[1] ^ DB[2] ^ DB[3]) + DB[4] + W + K;
        DB[4] = DB[3];
        DB[3] = DB[2];
        DB[2] = LeftCircularShift(30, DB[1]);
        DB[1] = DB[0];
        DB[0] = temp;
        cout << "Round: " << round_num << endl;
        ShowMessageDigest();
    }
    else {
        cout << "Wrong round is put" << endl;
        exit(1);
    }
}

void SHA1::MessageBlockProcessing (uint8_t* MessageBlock)
{
    uint32_t K[4] = {0x5A827999,
                     0x6ED9EBA1,
                     0x8F1BBCDC,
                     0xCA62C1D6
                    };

    uint32_t W[80]; /* Word sequence */
    uint32_t A = _DigestBlock[0],
             B = _DigestBlock[1],
             C = _DigestBlock[2],
             D = _DigestBlock[3],
             E = _DigestBlock[4]; /* Word buffers */

    //Initialize the first 16 words in the array W
    uint8_t t;
    for(t = 0; t < 16; t++)
    {
        W[t] = MessageBlock[t * 4] << 24;
        W[t] |= MessageBlock[t * 4 + 1] << 16;
        W[t] |= MessageBlock[t * 4 + 2] << 8;
        W[t] |= MessageBlock[t * 4 + 3];
    }

    //Storing other 64 words in the array W
    for(t = 16; t < 80; t++)
    {
        W[t] = LeftCircularShift(1, W[t-3] ^ W[t-8] ^ W[t-14] ^ W[t-16]);
    }

    //round function calling
    for(t = 0; t < 20; t++)
    {
        Rounds(_DigestBlock, W[t], K[0], t);
    }

    for(t = 20; t < 40; t++)
    {
        Rounds(_DigestBlock, W[t], K[1], t);
    }

    for(t = 40; t < 60; t++)
    {
        Rounds(_DigestBlock, W[t], K[2], t);
    }
}


```
for (t = 60; t < 80; t++)
{
    Rounds(DigestBlock, W[t], K[3], t);
}
```

```
//final addition
DigestBlock[0] += A;
DigestBlock[1] += B;
DigestBlock[2] += C;
DigestBlock[3] += D;
DigestBlock[4] += E;
cout << "Message Digest : " << endl;
ShowMessageDigest();
}
```

```
void SHA1::Result() {
    for (uint64_t i = 0; i < MessageSizeAfterPadding; i = i + 64) {
        uint8_t temp[64];
        for (uint64_t j = i; j < i + MB; j++) {
            temp[j - i] = Message[j];
        }
        MessageBlockProcessing(temp);
    }
    cout << "Final Message Digest: " << endl;
    cout << " In hex: " << endl;
    for (int i = 0; i < 5; i++)
        cout << hex << DigestBlock[i];
    cout << endl;
}
```

```
/* main.cpp */
#include "sha.h"
int main()
{
    SHA1 sha;
    sha.ShowMessageDigest();
    sha.SetMessage();
    sha.Result();
    return 0;
}
```

## 11.6 结论

SHA-1 被认为是最安全的哈希算法之一。因此，它被广泛应用于各种应用程序，例如安全套接层 (SSL)、良好隐私 (PGP)、可扩展标记语言 (XML) 签名、微软® Xbox 以及数百种其他应用程序（包括 IBM、Cisco、Nokia 等）。2005 年对 SHA-1 进行彻底的密码分析后发现，在实际应用中，其强度低于理论强度。因此，NIST 建议所有联邦机构在 2010 年前迁移到 SHA-2 算法。

## Contents

- 关键词 ... 226
- 12.1 密码学简介 ... 227
  - 12.1.1 对称密码学 ... 227
  - 12.1.2 非对称密码学 ... 229
  - 12.1.3 Diffie-Hellman (DH) 算法 ... 231
  - 12.1.4 Rivest, Shamir, 和 Adleman (RSA) 算法 ... 232
  - 12.1.5 椭圆曲线密码学 (ECC) ... 233
    - 12.1.5.1 ECC 密钥生成 ... 235
    - 12.1.5.2 椭圆曲线数字签名算法 ... 236
- 12.2 基于身份的密码学 ... 237
  - 12.2.1 基于身份的密钥构造 ... 238
  - 12.2.2 配对函数 ... 240
  - 12.2.3 基于身份的加密方案示例 ... 242
    - 12.2.3.1 Boneh 和 Franklin 加密方案 ... 243
    - 12.2.3.2 Boneh 和 Boyen 加密方案 ... 243
    - 12.2.3.3 Chen 等人加密方案 ... 244
  - 12.2.4 基于身份的签名算法示例 ... 244
    - 12.2.4.1 Paterson 签名方案 ... 244
    - 12.2.4.2 Hess 签名方案 ... 245
    - 12.2.4.3 Barreto 等人签名方案 ... 245
  - 12.2.5 支持 IBC 的论点 ... 245
  - 12.2.6 IBC 在网络安全中的应用 ... 247
- 12.3 结论 ... 247
- 参考文献 ... 248

## Keywords

- 应用密码学
- 非对称密码学
- 椭圆曲线密码学
- 基于身份的密码学
- 基于身份的加密
- 基于身份的签名
- 网络安全
- 配对
- 公钥基础设施 (PKI)
- RSA
- 对称密码学

在网络安全领域，密码学描述的是将信息编码成秘密，通过公共信道传输给预期接收者的艺术。后者是从秘密中恢复初始信息的唯一实体。也就是说，任何实体都可以获取加密信息，即密文。但是，除非获得用于加密的密钥，否则它将无法恢复消息的原始内容，即明文。密码学长期以来一直用于提供数据机密性、数据完整性和数据源身份验证等安全属性。

数据机密性确保密文不提供任何关于明文的信息。通常，机密性属性由对称加密或非对称加密提供。完整性机制旨在通过在签名或基于密钥的哈希消息认证码 (HMAC) 中使用哈希函数来检测传输数据的任何修改。

密码学不仅通过使用传输层安全 (TLS) 等身份验证协议来对通信实体进行身份验证，还通过使用 HMAC 或签名来对数据源进行身份验证。此外，密码学确保不可否认性；即，任何通信方都不能否认其参与通信。

在本章中，我们将在第 12.1 节中回顾对称密码学和公钥密码学的概念。我们将回顾著名的 Diffie–Hellman 和 RSA 算法。然后，我们将介绍椭圆曲线密码学 (ECC)，接着在第 12.2 节中描述基于身份的密码学 (IBC)。

## 12.1 密码学简介

密码学基于数学算法，这些算法通常使用抽象代数和群论。这些算法需要一个秘密输入，通常称为密钥。加密方案是带有陷门的函数，使用密钥时易于计算。但是，如果没有密钥，它们很难或几乎不可能被逆转。Kerckhoffs [1] 宣布：“即使系统的所有内容都是公共知识，除了密钥之外，加密系统也应该是安全的。”Shannon [2] 将同一原则重新表述为：“敌人知道系统。”

在二十世纪下半叶，随着新密码系统的出现，密码学领域得到了极大的扩展。事实上，Diffie 和 Hellman 在 1976 年通过定义第一个非对称加密系统彻底改变了密码学。随后，Shamir 与 Rivest 和 Adleman 一起提出了 RSA 算法，然后发表了他在阈值密码学和基于身份的密码学方面的杰出作品。1985 年，Koblitz 和 Miller 提出了第一个基于椭圆曲线的加密系统。最后，量子密码学作为未来的密码学出现，因为它依赖于光学和光理论，而不是群论和场论。在量子密码学中，每个比特都由光子的偏振表示。

在本节中，我们简要描述对称密码学的概念（第 12.1.1 节）。然后，在第 12.1.2 节中，我们深入介绍公钥密码学。

### 12.1.1 对称密码学

对称密码学基于两个通信实体 Alice 和 Bob 之间共享一个密钥。对称密码学和非对称密码学一样，依赖于使用两个相关算法进行消息加密和解密。我们用 E 表示加密算法，用 D 表示解密算法。加密算法以明文消息 m 和密钥 k 作为输入，并输出密文 c。同时，解密算法 D 以 c 和 k 作为输入，并输出 m。设 K 为密钥集合，M 为消息集合，C 为密文集合；我们定义 E 和 D 如下：

$$E: M \times K \to C \qquad D: C \times K \to M$$ $$(m, k) \to c \qquad (c, k) \to m$$

如果加密算法验证以下等式，则我们称其为定义良好：

$$D(E(m, k), k) = m$$

Vernam 一次性密码本 [3] 是最古老的对称加密算法之一。它于 1919 年获得专利。Vernam 假设消息 m、密钥 k 和密文 c 具有相同的比特长度。一次性密码本依赖于 *异或* (XOR) 作为加密和解密函数。回顾一下，XOR 相当于模 2 的二进制求和。当 Alice 想要向 Bob 加密消息 m 时（图 12.1），Alice 计算 c = m (+) k。Bob 使用相同的密钥解密消息 m = c (+) k。Vernam 的加密被称为一次性密码本，因为密钥 k 仅用于加密唯一消息 m 一次。因此，每条消息都必须更新密钥。

Shannon 证明，如果密钥长度至少等于消息长度，Vernam 算法提供了 *完美保密性*。完美保密性意味着窃听者 Eve 无法区分消息 m0 的加密和消息 m1 的加密。也就是说，无法从密文中恢复任何关于明文的信息。换句话说，Vernam 算法对在 K 中均匀选择的每个密钥 k 验证以下等式：

$$Pr(m_0 \oplus k = c) = Pr(m_1 \oplus k = c), \forall m_0, m_1 \in M / m_0 \neq m_1 \quad (12.1)$$

![](img/648975ece79a6ebc960543c56941acb9_249_0.png)

图 12.1. Vernam 一次性密码本。





换句话说，方程 (12.1) 暗示密文在 C 中均匀分布。Vernam 加密有许多缺点。我们指出，每条消息都必须更新密钥。因此，爱丽丝和鲍勃必须为每条传输的消息提供一个安全通信通道来交换新密钥。在实践中这不可行，因为爱丽丝和鲍勃将浪费一半的通信时间来交换密钥（假设他们设法建立了安全通道，例如，通过使用量子密码学）。为了消除一次性密码本算法的问题，出现了新型的对称加密算法。它们被称为分组密码，因为它们使用 64、128 或 256 位长度的小密钥对小数据块进行加密。这些算法依赖于置换。最著名的有数据加密标准 (DES) [4] 和高级加密标准 (AES) [5]。

### 12.1.2 非对称密码学

公钥或非对称密码学为两个实体提供了通过不安全信道交换信息的机会，同时提供数据机密性、不可否认性和真实性。此外，它允许从未见过面的两个实体相互验证身份。与对称密码学不同，对称密码学中两个通信实体必须共享相同的密钥，公钥密码学依赖于两个密钥来保护交换的信息。密钥对由一个公钥和一个私钥组成，二者通过一个数学方程相关联。求解这个数学方程相当于破解一个难解的数学问题，例如离散对数问题 (DLP)。每个实体将其公钥与通信对等方共享。然而，其私钥必须保密（图 12.2）。

在实践中，会部署公钥基础设施 (PKI)，并使用证书颁发机构 (CA) 来认证实体与其公钥之间的映射。CA 是受信任的第三方，用于签署包含公钥和用户标识信息的证书。此外，证书提供关于其颁发 CA 的信息，并包含一个唯一的序列号。序列号用于在管理操作期间快速识别证书。CA 不应知道与证书中包含的公钥对应的私钥。

![](img/648975ece79a6ebc960543c56941acb9_251_0.png)

图 12.2 公钥密码学。

CA 的示例包括 Verisign、Comodo、CAcert 和 Thawte。

许多证书颁发机构可以以层级方式嵌套。也就是说，父 CA 的证书用于验证其子 CA 的证书，直到到达根 CA。根 CA 为其自身证书自签名，并且必须受到信任。在实践中，我们定义了两种类型的 CA。私有 CA 定义在私营公司或大学内部。它易于管理，因为证书使用仅限于本地区域。此外，用户标识很容易，例如，可以在颁发证书之前在人力资源服务中完成。与此同时，公共 CA 颁发证书以保护互联网上的交易并验证未知各方。这些证书广泛使用，不限于小型域。这种类型的 CA 在验证用户时需要更加谨慎。

CA 管理证书吊销列表 (CRL) 以指示哪些证书已被吊销，从而使相应的密钥失效。CRL 可以视为由 CA 安全管理的数据库。在实践中，CA 有两种不同的 CRL 更新方式。在第一种情况下，CA 要求用户定期检查 CRL。因此，用户必须始终在线以检查已吊销证书的列表。在第二种情况下，CA 定期将其 CRL 分发给用户。

这两种 CRL 管理方式都会因 CRL 请求和响应的数量，或因传输的 CRL 的大小而增加带宽消耗。此外，在两次 CRL 更新之间的期间，用户不知道新吊销的证书，因此，成功攻破私钥（也可能是刚刚吊销的）的攻击者可以冒充合法网络用户。有关 PKI 的更多详细信息，感兴趣的读者欢迎参阅以下书籍：[6]、[7] 和 [8]。

接下来，我们介绍第一个公钥方案：Diffie 和 Hellman (DH) 密钥交换算法 [9]（第 12.1.3 节）。然后，我们回顾 Rivest、Shamir 和 Adleman (RSA) 算法 [10]（第 12.1.4 节）。DH 和 RSA 密码系统分别基于乘法群理论和整数分解为质数乘积的理论。最后，我们描述椭圆曲线密码学 (ECC) [11]，它依赖于椭圆曲线点的加法群（第 12.1.5 节）。

### 12.1.3 Diffie-Hellman (DH) 算法

Diffie 和 Hellman [9] 于 1976 年提出了一种在两方（爱丽丝 (A) 和鲍勃 (B)）之间共享密钥的机制。提供给各方的公开元素是素数 $P$ 和 $\mathbb{Z}_p$ 的生成元 $g$。爱丽丝和鲍勃生成其公开元素 $K_A = g^a$ 和 $K_B = g^b$，并从其秘密私钥 $a$ 和 $b$ 中得出，这些私钥在 $\mathbb{Z}_{p-1}$ 中随机选择。DH 步骤如下：

- 爱丽丝 -> 鲍勃：{ID_A, K_A}：爱丽丝通过向鲍勃发送其公钥 $K_A$ 及其身份 ID_A 来启动密钥计算。收到此消息后，鲍勃计算共享密钥 $K_{AB}$，使得 $K_{AB} = (K_A)^b = g^{ab}$。然后，鲍勃用其自身公钥 $K_B = g^b$ 回复爱丽丝。

- 鲍勃 -> 爱丽丝：{ID_B, K_B}：收到此消息后，爱丽丝计算共享密钥 $K_{AB} = (g^b)^a$。

DH 的弱点是中间人 (MIM) 攻击。也就是说，伊娃通过一方冒充鲍勃、另一方冒充爱丽丝，与爱丽丝和鲍勃建立共享密钥。然而，可以通过让爱丽丝和鲍勃对其选择的公开元素进行签名来轻松消除 MIM 攻击。

DH 安全性基于以下数学问题的定义：

- Diffie-Hellman 问题 (DHP) 包括在给定素数 $p$、$\mathbb{Z}_p$ 的生成元 $g$、$g^a \mod p$ 和 $g^b \mod p$ 的情况下，恢复密钥 $k = g^{ab} \mod p$。

- 离散对数问题 (DLP) 包括在给定素数 $p$、$\mathbb{Z}_p$ 的生成元 $g$ 和公开值 $k$（使得 $k = g^s \mod p$）的情况下，找到秘密值 $s \in \mathbb{Z}_{p-1}$。很明显，DHP 不比 DLP 更难，因为任何解决 DLP 的算法也能解决 DHP。确实，如果伊娃从 $g^a$ 中恢复出 $a$，她将能够使用捕获的 $g^s$ 计算 $g^{as}$。

解决 DLP 有多种方法。最基本的是穷举搜索，即对 $i = 0, 1, ..., p-2$ 计算 $g^i$，直到找到所需值。该方法平均需要 $O(p)$ 次乘法。对于长素数 $p$，穷举搜索实际上效率低下。例如，如果 $p$ 长度为 160 位，尝试所有可能性所需的时间约为 $O(2^{160})$。然而，更高效的算法（如 baby-step giant-step 算法和 Pollard's rho 算法）需要 $O(\sqrt{p})$ 步。此外，Pohlig-Hellman 提出了一种在 $O(\sum_{i=1}^r e_i (\log(p-1) + \sqrt{p_i}))$ 中解决 DLP 的算法，其中 $p-1 = \Pi_{i=1}^r p_i^{e_i}$。Pohlig-Hellman 认为，将 $p-1$ 分解为质数乘积会影响 DLP 解决时间，因为这包括在 $s \in \mathbb{Z}_{p-1}$ 的条件下，从 $k = g^s \mod p$ 中找到 $s$。如今，索引演算法是解决 DLP 最有效的方法，其复杂度为 $O(e^{\sqrt{(\log(p) \cdot \log(\log(p)))}})$。有关 DLP 解决的更多详细信息，可参见《应用密码学手册》第 3 章 [12]。

### 12.1.4 Rivest、Shamir 和 Adleman (RSA) 算法

Rivest、Shamir 和 Adleman [10] 于 1978 年提出了著名的 RSA 方案。RSA 密钥生成、加密和签名基于将整数分解为质数乘积的难度。

要生成 RSA 密钥，我们首先选择两个大的且互不相同的随机素数 $p$ 和 $q$，并计算整数 $n$ 为 $n = p \cdot q$。然后，我们计算欧拉函数 $\phi(n) = (p-1) \cdot (q-1)$。我们选择一个随机整数 $e$，使得 $1 < e < \phi(n)$，其中 $e$ 与 $\phi(n)$ 互质（即，$gcd(e, \phi(n)) = 1$）。最后，我们计算唯一的整数 $d$，使得 $1 < d < \phi(n)$ 且 $e.d = 1 \mod \phi(n)$。这样的整数 $d$ 可以使用扩展欧几里得算法（[13]，第 1 章）找到。公钥由元组 $(n, e)$ 组成，其对应的私钥是整数 $d$。




下面介绍RSA加密和签名算法：

- RSA加密和解密：假设Bob要向Alice发送一条加密消息。Bob将消息转换为\(\mathbb{Z}_n^*\)中的整数\( m \)。然后，Bob计算\( c = m^e \mod n \)并将密文\( c \)发送给Alice。要从密文中恢复明文，Alice执行以下操作：\( c^d \mod n = m^{e \cdot d} \mod n = m^{1+k \cdot \phi(n)} \mod n = m \mod n \)

请注意，解密基于欧拉定理，该定理指出：\( x^{\phi(n)} = 1 \mod n, \forall x \in \mathbb{Z}_n^* \)

- RSA签名生成和验证：假设Bob在向Alice发送消息前要对消息\( m \)进行签名。Bob首先计算哈希值\( b = H(m) \)并将其转换为\(\mathbb{Z}_n^*\)中的整数。然后，使用其私钥\( d \)，他计算\( s = b^d \mod n \)。最后，Bob将\( s \)和\( m \)发送给Alice。Alice使用Bob的公钥\( (e, n) \)验证RSA签名。首先，她计算\( b' = H(m) \)。然后，她恢复\( b = r \mod n = b'^{-e} \mod n = b \mod n \)。最后，Alice比较\( b \)和\( b' \)。如果两个哈希值相等，则签名有效；否则，拒绝该签名。

RSA安全性取决于将数字\( n \)分解为两个素数\( p \)和\( q \)的乘积的难度。如果使用简单的试除法进行分解，我们将\( n \)除以\( i = 2, 3, 5, 7, 11, \dots \)，直到命中\( p \)和\( q \)之间的最小素数。也就是说，如果\( p < q \)，试除算法的运行时间约为\( o(p) \)；如果\( q < p \)，则约为\( o(q) \)。然而，一种更高效的方法，称为二次筛法分解，能在大约\( o(e^{\sqrt{(\log n)(\log \log n)}}) \)的时间内将整数\( n \)分解为两个素数的乘积。关于筛法的更多细节可参见《应用密码学手册》第3章[12]。

### 12.1.5 椭圆曲线密码学（ECC）

椭圆曲线（EC）是定义在有限域上的三次形式，通常是素域或二进制域，记为\( \mathbb{F}_p \)或\( \mathbb{F}_{2^p} \)，其中\( p \)和\( 2^p \)表示域的阶。阶是指域中的元素个数。在本章中，我们只考虑定义在有限素域上的椭圆曲线。也就是说，域中的所有运算都对p取模。

椭圆曲线$E(\mathbb{F}_p)$由以下Weierstrass方程[14]定义：

```
E(\mathbb{F}_p): y^2 + a_1.x.y + a_3.y = x^3 + a_2.x^2 + a_4.x + a_6,
where $a_i \in \mathbb{F}_p, i \in \{1,2,3,4,6\}$
```

$E(\mathbb{F}_p)$的点构成一个加法阿贝尔群。也就是说，群的二元运算是两个点的*加法*，群的单位元是一个特殊点，称为*无穷远点*$P_\infty$。

EC点的加法可以如图12.3所示以图形方式指定。设$P$和$Q$是属于$E(\mathbb{F}_p)$的两个不同点；$P$和$Q$的和$S$是通过作过$P$和$Q$的直线得到的。这条直线在第三个点$R$处与$E$相交。$S$是$R$相对于$x$轴的反射点。

点$P$的倍点是通过在$P$处作$E(\mathbb{F}_p)$的切线得到的。这条切线在点$R$处与曲线相交，$R$相对于$x$轴的对称点等于$2.P$。当$P$处的切线恰好为垂直时，我们说$2.P = P_\infty$，其中$P_\infty$是加法群的单位元。为简化起见，我们想象曲线在无穷处与垂直切线相交于点$P_\infty$。

![](img/648975ece79a6ebc960543c56941acb9_255_0.png)

图12.3 椭圆曲线点加法。

要计算点P = (x, y)的逆-P，只需取-P = (x, -y)。因此，过P和-P的垂直线在$P_\infty$处与曲线相交。即P + (-P) = $P_\infty$。

如果椭圆曲线E(F_p)的判别式\Delta不等于0，则称其为定义良好（或光滑）。条件\Delta \neq 0确保EC不包含无法定义加法的奇点。判别式\Delta的表达式由以下等式描述：

```
\Delta = -b_2^2 b_8 - 8.b_4^3 - 27.b_6^2 + 9.b_2.b_4.b_6
b_2 = a_1^2 + 4.a_2
b_4 = 2.a_4 + a_1.a_3
b_6 = a_3^2 + 4.a_6
b_8 = a_1^2.a_6 + 4.a_2.a_6 - a_1.a_3.a_4 + a_2.a_3^2 - a_4^2
```

当域F_p的特征p大于2时，Weierstrass方程简化为：

```
E(F_p) : y^2 = x^3 + a.x + b, where a, b \in F_p
\Delta = -16.(4.a^3 + 27.b^2)
```

#### 12.1.5.1 ECC密钥生成

设G为E(F_p)的一个子群，由素阶n的点P生成。G包含以下n个点：($P_\infty$, P, 2P, 3P, ..., (n-1)P)。Alice选择一个随机整数a \in E(F_p)作为其私钥，并计算其对应的公钥为K_A = a.P。给定G的原根P和公钥K_A，求a的问题称为椭圆曲线离散对数问题（ECDLP）。ECDLP可以使用婴儿步-大步算法或Pollard's rho算法在O(\sqrt{n})步骤中求解（[13]，第5章）。

DH协议可以轻松适应加法群G的元素。Alice和Bob只需交换他们的公开元素K_A = a.P和K_B = b.P。当然，Alice和Bob各自保密其私钥a和 b。然后，他们分别计算他们的共享密钥为

```
K_{AB} = a.b.P = b.a.P = K_{BA}
```

| $l_s$ | 80 | 112 | 128 | 192 | 256 |
|---|---|---|---|---|---|
| RSA密钥长度（比特） | 1024 | 2048 | 3072 | 7680 | 15360 |
| ECC密钥长度（比特） | 160 | 224 | 256 | 384 | 512 |

在密码学中，对称加密算法的安全级别定义为使用\( l_s \)位密钥时破解该算法所需的操作次数。例如，破解分组密码加密方案所需的基本操作次数等于\( 2^{l_s} \) [15]。同样的结果可以从维尔纳姆的一次性密码本中得出，其中\( c = m \oplus k \)。攻击者理论上需要尝试\( 2^{l_s} \)种可能性才能找到正确的密钥\( k \)以从\( c \)中恢复\( m \)。如今，\( l_s \)至少应等于80位。因此，密钥搜索将需要\( O(2^{80}) \)步骤。使用4 GHz处理器，我们需要大约900万年才能尝试所有可能性，假设每个可能性在一个时钟周期内计算。

在非对称密码学中，算法的安全级别根据整数分解（RSA的情况）或求解ECDLP（ECDSA的情况）的难度来设定。安全级别这一概念设定了RSA和EC密钥的比特长度。表12.1分别列出了RSA和EC密钥长度与安全级别\( l_p \)的等效关系，其中\( l_s \)对应对称密钥\( k \)的比特长度。

从表12.1可以清楚地看出，当需要非对称密码学时，使用EC密钥比使用RSA密钥更有优势。例如，当前旧式公钥方案的推荐密钥大小为2048位。一个小得多的224位ECC密钥提供相同的安全级别。这一优势随着安全级别的提高而增大。例如，3072位旧式密钥和256位ECC密钥是等价的，随着更强安全系统成为强制要求且设备变得更小，这一点变得重要。ECC的使用正在扩大，因为椭圆曲线需要更少的存储、更少的功耗、更少的内存和更少的带宽。它们允许在受限平台上实现密码学，例如无线设备、掌上电脑和智能卡。它们还在效率重要的情况下提供巨大的收益。

#### 12.1.5.2 椭圆曲线数字签名算法

在本节中，我们介绍ECDSA，它是数字签名的椭圆曲线类比。




签名算法（DSA）[16]。让我们考虑 G，它是椭圆曲线 E(Fq) 的一个子群，由点 P 生成，其阶为素数 n。要对消息 m 进行签名，Bob 在 $\mathbb{Z}_n^*$ 中选择一个随机 k，并计算点 k.P = (x, y)。然后，他计算 e = h(m) 和 s = k^-1(e + b.x) mod n，其中 b 是 Bob 的私钥。最后，Bob 将 m 及其签名 (x, s) 发送给 Alice。

在接收到 (x, s) 和 m 后，Alice 计算 e = h(m)，并使用 Bob 的公钥 K_B = b.P 计算点 X，如下所示：

X = e.s^-1.P + x.s^-1.K_B = (x', y')

然后，Alice 将 x' 与 x 进行比较。如果两个值相等，则签名有效。

签名验证成立是因为 s = k^-1 (e + b.x) mod n 意味着 k = s^-1 (e + b.x) mod n。回顾 Bob 的公钥是 K_B = b.P，我们得到

X = (x', y') = e.s^-1.P + x.s^-1.K_B = s^-1(e.P + x.b.P) = k.P = (x, y)

在下一节中，我们将介绍 IBC，这是一种有前景的非对称密码学。在 IBC 中，实体的公钥直接从其身份派生。

## 12.2 基于身份的密码学

IBC 最初由 Shamir [17] 提出，旨在为实体提供公私钥对，而无需证书、CA 和 PKI。Shamir 假设每个实体使用其一个标识符作为公钥。这些标识符必须是唯一的。此外，他将私钥生成函数分配给一个名为私钥生成器（PKG）的特殊实体。也就是说，在访问网络之前，每个实体都必须联系 PKG 以获取一张包含其私钥的智能卡。此私钥的计算方式是与实体的公钥绑定。

在过去十年中，IBC 通过集成 ECC [14] 得到了改进。因此，出现了新的基于身份的加密和签名方案，它们与 Shamir 的方法不同之处在于 PKG 不依赖智能卡来存储私钥和密文信息。2001 年，Boneh 和 Franklin [18] 提出了第一个基于身份的加密方案，其中他们使用双线性配对函数将椭圆曲线点映射到乘法群中的一个数。

有时，证书被视为 IBC，因为它们将用户的公钥与其身份绑定。在本章中，IBC 被视为公钥从身份计算派生的密码方案。公钥是一个函数（大多是哈希函数）的输出，该函数以用户的身份作为输入。

存在多种类型的 IBC 方案。在这项工作中，我们关注基于配对函数 [19] 的最常用方案。对于其他方案，我们可以说明 Cocks [20] 所做的工作，即基于整数分解的计算困难性和二次剩余问题的基于身份的加密方案。

在以下部分中，我们将介绍 IBC 的密钥生成处理。此外，我们将介绍一些在随机预言模型 [21] 中被证明是安全的知名基于身份的加密（IBE）和签名（IBS）方案。随机预言模型用于在数学上建立安全证明，其中密码函数（如哈希函数）被视为随机抽象函数 [22]。

### 12.2.1 基于身份的密钥构造

当一个站点需要私钥时，它向 PKG 提供用于私钥计算的身份 ID。然后，PKG 使用一些域参数派生节点的私钥。为了生成这些参数，PKG 运行一个概率多项式时间（PPT）算法，该算法以安全参数 k 作为输入，并输出群 $\mathbb{G}_1$、$\mathbb{G}_2$ 和 $\mathbb{G}_T$，以及从 $\mathbb{G}_1 \times \mathbb{G}_2$ 到 $\mathbb{G}_T$ 的配对函数 e。$\mathbb{G}_1$ 和 $\mathbb{G}_2$ 是素阶 q 的加法群，$\mathbb{G}_T$ 是同阶 q 的乘法群。注意，阶 q 是相对于 k 定义的，使得 q > 2^k。通常，$\mathbb{G}_1$ 和 $\mathbb{G}_2$ 是有限域上椭圆曲线（EC）点群的子群，而 $\mathbb{G}_T$ 是相关有限域的乘法群的一个子群。子群 $\mathbb{G}_1$ 由点 P 生成，而子群 $\mathbb{G}_2$ 由点 Q 生成。点 P（或点 Q）用于计算另一个点 Ppub = s.P（或 Qpub = s.Q），其中 s 是域秘密。PKG 在 $\mathbb{Z}_q^*$ 中随机选择秘密 s。

除了定义群之外，还需要根据将要使用的 IBE 或 IBS 方案定义一些哈希函数。例如，定义了一个哈希函数 $H_1$，它验证 $H_1: \{0, 1\}^* \rightarrow \mathbb{G}_1^*$，以便将节点的身份转换为 EC 点。通常，站点的公钥计算为其一个身份的哈希值，它要么是椭圆曲线上的一个点，要么是一个正整数。包含群 $\mathbb{G}_1$ 和 $\mathbb{G}_2$、双线性映射 $\hat{e}$、点 $P$ 和 $P_{pub}$ 以及哈希函数的列表构成了域 $公共元素$，记为 IBC-PEs。PKG 将这些 IBC-PEs 分发给网络用户，因为它们在公钥派生和密码操作过程中是必需的。

密钥派生过程始于 PKG 接收到请求私钥的节点的 $ID$（图 12.4）。首先，PKG 计算用户的公钥为 $Pub_{ID} = Hash(ID)$。然后，PKG 使用本地秘密值 $s$ 生成相应的私钥。注意，私钥计算为 $Priv_{ID} = f(s, Pub_{ID})$。在实践中，从公钥生成私钥有不同的方法。在这里，我们介绍最知名的私钥计算方法：

- 基本密钥生成方案：在最常见的情况 [18, 23, 24] 中，我们有 $Priv_{ID} = s.Pub_{ID}$，其中 $Pub_{ID} \in \mathbb{G}_1$。$Pub_{ID}$ 等于 $H_1(ID)$，其中 $\{0, 1\}^* \rightarrow \mathbb{G}_1^*$。

- Sakai-Kasahara 密钥生成方案：Sakai 和 Kasahara [25] 提出将私钥计算为 $Priv_{ID} = \begin{pmatrix} 1 \\ (Pub_{ID} + s) \end{pmatrix} P$，其中 $Pub_{ID} = H_1(ID)$ 且 $H_1: \{0, 1\}^* \rightarrow \mathbb{Z}_q^*$。由于公钥不是椭圆曲线点而是标量，因此公钥计算比哈希到椭圆曲线点更快。

- Boneh 和 Boyen 密钥生成方案：Boneh 和 Boyen 定义了三个公共点，计算方式为 $P_1 = \alpha.P, P_2 = \beta.P$，

![](img/648975ece79a6ebc960543c56941acb9_260_0.png)

图 12.4 基于身份的密钥生成。

以及 $P_3 = Y.P$，其中 $\alpha, \beta$ 和 Y 是 PKG 在 $\mathbb{Z}_q^*$ 中选择的秘密。节点的公钥计算为 $Pub_{ID} = H_1(ID)$，其中 $H_1: \{0, 1\}^* \rightarrow \mathbb{Z}_q^*$。同时，PKG 使用 $\mathbb{Z}_q^*$ 中的随机 $r$ 计算相应的私钥，如下所示：

$Priv_{ID} = (Priv_1, Priv_2) = (Pub_{ID}.r.P_1 + \alpha.P_2 + r.P_3, r.P)$

也就是说，私钥由两个 EC 点组成。

生成私钥后，PKG 必须通过密码学方式或直接交付给物理人员（使用安全传输设备）将其安全地传输给其所有者。

在上述所有密钥派生方案中，PKG 正在生成站点（STA）的私钥，因此能够通过非法生成签名或解密加密流量来冒充其中任何一个。为了缓解这种 *密钥托管攻击*（KEA），通常需要做出一个强假设，即 PKG 是一个可信实体。

### 12.2.2 配对函数

配对函数 $\hat{e}$ 必须是双线性的、非退化的且可高效计算。也就是说，配对函数必须验证以下属性：

- *双线性：* 配对函数必须对其每个输入都是线性的。也就是说，配对函数验证：

$\hat{e}(a.P_x + b.P_y, Q) = \hat{e}(P_x, Q)^a \cdot \hat{e}(P_y, Q)^b$

$\hat{e}(P, a.Q_x + b.Q_y) = \hat{e}(P, Q_x)^a \cdot \hat{e}(P, Q_y)^b$

- *非退化：* 非退化属性意味着对于所有点 $P \in \mathbb{G}_1$，$\hat{e}(P, P_w) = 1_{\mathbb{G}_T}$。此外，对于所有点 $Q \in \mathbb{G}_2$，$\hat{e}(P_w, Q) = 1_{\mathbb{G}_T}$。如果我们考虑 $\mathbb{G}_1$ 的生成元 $P$ 和 $\mathbb{G}_2$ 的生成元 $Q$，则值 $\hat{e}(P, Q) = g$ 等于 $\mathbb{G}_T$ 的生成元。

- *高效性：* 存在一个高效算法来计算配对函数。




Galbraith 等人 [15] 定义了三种可分为两类的配对函数：

- 1. 对称配对：它验证 \(\mathbb{G}_1 = \mathbb{G}_2\)。
- 2. 非对称配对：它验证 \(\mathbb{G}_1 \neq \mathbb{G}_2\)。该配对函数可根据是否存在高效同态 \(\psi: \mathbb{G}_2 \rightarrow \mathbb{G}_1\) 进一步分类。

Menezes、Okamoto 和 Vanstone [26] 使用对称配对函数求解了 ECDLP。他们考虑了 \(\hat{e}: \mathbb{G}_1 \times \mathbb{G}_1 \rightarrow \mathbb{G}_T\) 和点 \(Q = x.P\)。他们的想法是将 ECDLP 转移到 \(\mathbb{G}_T\) 中的 DLP。他们假设拥有求解 \(\mathbb{G}_T\) 中 DLP 的高效算法，并使用：

\[
Q = x.P \Leftrightarrow \hat{e}(P, Q) = \hat{e}(P, P)^x
\]
\[
\Leftrightarrow b = g^x, \text{ where } b = \hat{e}(P, Q) \text{ and } g = \hat{e}(P, P)
\]

因此，\(\hat{e}\) 的安全级别与在群 \(\mathbb{G}_1\)、\(\mathbb{G}_2\) 和 \(\mathbb{G}_T\) 中求解 DLP 的难度相关。它与所选群密切相关，因为某些群会使 DLP 变得更容易。要了解如何在实践中定义此安全级别，有必要研究 \(\mathbb{G}_1\)、\(\mathbb{G}_2\) 和 \(\mathbb{G}_T\) 的结构。

在指定 \(\mathbb{G}_1\)、\(\mathbb{G}_2\) 和 \(\mathbb{G}_T\) 的结构之前，有必要回顾一些与椭圆曲线相关的定义。我们首先将 \(q\)-扭点子群定义为阶为 \(q\) 的点子群。定义在椭圆曲线 \(E(\mathbb{F}_p)\) 上的 \(q\)-扭子群表示为

\[
E(\mathbb{F}_p[q]) = \left\{ P \in E(\mathbb{F}_p) / q.P = P_\infty \right\}.
\]

如果 \(\rho\) 不整除 \(q\)，则存在一个定理，指出存在一个整数 \(k\)，使得 \(E(\mathbb{F}_p[\rho q])\) 与 \(\mathbb{Z}_q \times \mathbb{Z}_q\) 同构（[27]，第 3 章，定理 3.2）。验证上述定理的最小整数 \(k\) 称为曲线 \(E(\mathbb{F}_p)\) 相对于 \(q\) 的嵌入度。

令 \(E(\mathbb{F}_p)\) 表示定义在有限素数域 \(\mathbb{F}_p\) 上的椭圆曲线。\(\mathbb{G}_1\) 和 \(\mathbb{G}_2\) 大多对应于 \(E(\mathbb{F}_p)\) 和 \(E(\mathbb{F}_{p^k})\) 的 \(q\)-扭子群，其中 \(k\) 是曲线 \(E(\mathbb{F}_p)\) 相对于 \(q\) 的嵌入度。同时，\(\mathbb{G}_T\) 是 \(\mathbb{F}_{p^k}\) 的一个乘法子群，阶为 \(q\) [28]。

例如，假设 \(\mathbb{F}_p\) 的素阶 \(p\) 长度为 512 位，阶 \(q\) 长度为 160 位，而曲线 \(E(\mathbb{F}_p)\) 相对于 \(q\) 的嵌入度为 2。配对函数 \(\hat{e}\) 则定义在阶为 \(q\) 的子群 \(\mathbb{G}_1\)、\(\mathbb{G}_2\) 和 \(\mathbb{G}_T\) 上。\(\hat{e}\) 的安全级别定义为相对于在 \(\mathbb{G}_T\) 中求解 DLP 的难度。由于 \(\mathbb{G}_T\) 是 \(\mathbb{F}_{p^2}\) 的一个子群，其阶为 1024 位，因此 \(\mathbb{G}_T\) 中的 DLP 难度定义为相对于此 1024 位阶。也就是说，配对 \(\hat{e}\) 的安全级别相当于长度为 1024 位的 RSA 密钥，因此根据表 12.1，其安全级别为 80 位。

在实践中，双线性映射源自 Weil 配对或 Tate 配对（[29]，第 9 章）。我们使用 El-Mrabet [28] 给出的定义来描述这两种配对。首先，我们在椭圆曲线的点上定义一个有理函数 \(f\)。\(f\) 接收两个变量 \(x\) 和 \(y\) 作为输入，它们表示点的坐标。然后，我们将该函数的 *divisor* \(Div(f)\) 指定为一个形式和，用于返回 \(f\) 的零点和极点的信息。为了描述 Weil 和 Tate 配对，我们使用函数 \(f_{q,P}\)，它满足：\(Div(f_{q,P}) = q.[P] - (q - 1).[P_\infty]\)。这两种配对将定义如下：

- Weil 配对: \(\hat{e}: \mathbb{G}_1 \times \mathbb{G}_2 \rightarrow \mathbb{G}_T\)
  \((P, Q) \rightarrow \frac{f_{q,P}(Q)}{f_{q,Q}(P)}\)

- Tate 配对: \(\hat{e}: \mathbb{G}_1 \times \mathbb{G}_2 \rightarrow \mathbb{G}_T\)
  \((P, Q) \rightarrow f_{q,P}(Q)^{\frac{p^k-1}{q}}\)

本章不会使用这两个公式。不过，感兴趣的读者可以参考书籍 [14]、[27] 和 [29]，以获取关于除子和配对的详细数学描述。

### 12.2.3 基于身份的加密方案示例

在本节中，我们首先介绍一些知名的基于身份的加密算法。第一种方案使用经典密钥构造。也就是说，公钥是通过哈希到点函数从车站身份派生的点，而私钥计算为 \(Priv_{ID} = s.Pub_{ID}\)，其中 \(s\) 是 PKG 的秘密。第二种加密方案是 Boneh 和 Boyen 加密算法，它使用 Boneh 和 Boyen 密钥派生方法（第 12.2.3.2 节）。

#### 12.2.3.1 Boneh 和 Franklin 加密方案

Boneh 和 Franklin [18] 于 2001 年提出了一种使用对称配对函数的 IBE 方案。他们定义了两个哈希函数 \(H_1\) 和 \(H_2\)，使得：\(H_1: \{0, 1\}^* \rightarrow \mathbb{G}_1^*\) 和 \(H_2: \mathbb{G}_T \rightarrow \{0, 1\}^n\)。因此，Boneh 和 Franklin IBC-PEs 为 \(\{\mathbb{G}_1, \mathbb{G}_T, q, \hat{e}, g, P, P_{pub}, H_1, H_2\}\)。PKG 将用户的公钥计算为 \(Pub_{ID} = H_1(ID)\)。然后，PKG 使用本地秘密值 \(s \in \mathbb{Z}_q^*\) 生成相应的私钥。

要使用公钥 \(Pub_{ID}\) 加密一个 \(M \in \{0, 1\}^n\) 消息，用户生成一个秘密随机数 \(k \in \mathbb{Z}_q^*\) 并计算密文 \(C\) 为

\[
C = (U, V) = (k.P, M \oplus H_2(\hat{e}(Pub_{ID}, P_{pub}^k)))
\]

解密实体按以下方式解密接收到的消息：

\[
M = V' \oplus H_2(\hat{e}(Pri_{ID}, U))
\]

#### 12.2.3.2 Boneh 和 Boyen 加密方案

Boneh 和 Boyen [30] 提出了一种使用对称配对函数的 IBE 方案。他们定义了两个哈希函数 \(H_1\) 和 \(H_2\)，使得：\(H_1: \{0, 1\}^* \rightarrow \mathbb{Z}_q^*\) 和 \(H_2: \mathbb{G}_T \rightarrow \{0, 1\}^n\)。此外，他们定义了三个点 \(P_1\)、\(P_2\)、\(P_3\)，并计算为 \(P_1 = \alpha.P\)、\(P_2 = \beta.P\) 和 \(P_3 = \gamma.P\)，其中 \(\alpha\)、\(\beta\) 和 \(\gamma\) 是 PKG 在 \(\mathbb{Z}_q^*\) 中选择的秘密。从 \(P_1\) 和 \(P_2\)，他们计算 \(v = \hat{e}(P_1, P_2)\)，它是 IBC-PEs 的一部分。因此，Boneh 和 Boyen 的公开元素为 \(\{\mathbb{G}_1, \mathbb{G}_T, q, \hat{e}, v, P, P_1, P_2, P_3, H_1, H_2\}\)。PKG 将用户的公钥计算为 \(Pub_{ID} = H_1(ID)\)。然而，私钥计算为点对 \(Priv_{ID} = (Pri_{v1}, Pri_{v2}) = (Pub_{ID}.rP_1 + \alpha.P_2 + r.P_3, r.P)\)，其中 \(r\) 是由 PKG 选择的随机数。

要使用公钥 \(Pub_{ID}\) 加密消息 \(M \in \{0, 1\}^n\)，用户生成一个秘密随机数 \(k \in \mathbb{Z}_q^*\) 并计算密文为元组 \(C = (c, C_0, C_1)\)，其中 \(c = M \oplus H_2(v^k)\)，\(C_0 = k.P\)，且 \(C_1 = Pub_{ID}.k.P_1 + k.P_3\)。

解密实体首先计算 \(k = \frac{\hat{e}(C_0, Pri_{v1})}{\hat{e}(C_1, Pri_{v2})}\)。然后，它恢复 \(M\) 为 \(M = c \oplus H_2(v^k)\)。

#### 12.2.3.3 Chen 等人加密方案

Chen 等人 [31] 提出了一种使用对称配对函数的 IBE 方案。他们定义了两个哈希函数 \(H_1\) 和 \(H_2\)，使得 \(H_1: \{0, 1\}^* \rightarrow \mathbb{Z}_q^*\) 和 \(H_2: \mathbb{G}_T \rightarrow \{0, 1\}^l\)，其中 \(l\) 是即将被加密的消息 \(M\) 的位大小。用户公钥计算为 \(Pub_{ID} = H_1(ID)\)，其相应的私钥由 PKG 使用 Sakai-Kasahara 密钥生成方案生成，即 \(Priv_{ID} = (1/(Pub_{ID} + s)).P\)。为了加密 \(M\)，加密站在 \(\mathbb{Z}_q^*\) 中选择一个随机数 \(k\) 并执行以下步骤：

- 1. \(U = k . (P_{pub} + Pub_{ID}) . P\)
- 2. \(n = H_2(g^e)\)
- 3. \(V = M \oplus n\)

加密消息是 \(\mathbb{G}_1 \times \{0, 1\}^l\) 中的对 \((U, V)\)。\((U, V)\) 的接收者首先计算 \(= H_2(e(U, Priv_{ID}))\)。然后，它恢复消息 \(M\) 为：\(M = V \oplus n\)。

### 12.2.4 基于身份的签名算法示例

在本节中，我们介绍三种依赖于配对计算的不同签名方案。

#### 12.2.4.1 Paterson 签名方案

Paterson [23] 于 2002 年提出了一种使用 ECC 和对称配对函数的 IBS 方案。他定义了三个哈希函数 \(H_1\)、\(H_2\) 和 \(H_3\)，使得：\(H_1: \{0, 1\}^* \rightarrow \mathbb{G}_1\)，\(H_2: \{0, 1\}^* \rightarrow \mathbb{Z}_q\)，和 \(H_3: \mathbb{G}_1 \rightarrow \mathbb{Z}_q\)。因此，Paterson IBC-PEs 为 \(\{\mathbb{G}_1, \mathbb{G}_2, q, e, g, gP, P, P_{pub}, H_1, H_2, H_3\}\)。PKG 将用户的公钥计算为 \(Pub_{ID} = H_1(ID)\)。然后，PKG 使用 \(\mathbb{Z}_q\) 中的本地秘密值 \(s\) 生成相应的私钥。

要计算消息 \(M\) 的签名，用户在 \(\mathbb{Z}_q^*\) 中生成一个秘密随机数 \(k\) 并将其签名计算为 \(\mathbb{G}_1 \times \mathbb{G}_1\) 中的对 \((R, S)\)，其中

\[
R = k.P
\]

\[
S = k^{-1}(H_3(M).P + H_2(R).Priv_{ID})
\]

签名验证者只需比较 \(e(R, S)\) 与 \(e(P, P)^{H_3(M)} \cdot e(P_{pub} + Pub_{ID})^{H_2(R)}\)。两个值必须相等才能将签名视为有效。




#### 12.2.4.2 Hess 签名方案

Hess [24] 于 2003 年提出了一种基于身份的签名方案。Hess 签名依赖于对称配对函数。他的签名方案保留了 Paterson 的公共参数定义，但用一个新的哈希函数替换了 $H_2$ 和 $H_3$，我们将其表示为 $H_4 : \{0, 1\}^* \times \mathbb{G}_T^* \rightarrow \mathbb{Z}_q^*$。

为了对消息 $M$ 进行签名，用户选择一个任意点 $P_1 \in \mathbb{G}_q^*$ 和一个随机数 $k \in \mathbb{Z}_q^*$。然后，他或她执行以下步骤：

- 1. $r = \hat{e}(P_1, P)^k$
- 2. $v = H_4(M, r)$
- 3. $U = v.P_{priv_{ID}} + k.P_1$

签名由对 $(U, v) \in \mathbb{G}_1 \times \mathbb{Z}_q^*$ 组成。然后签名验证者必须计算：

- 1. $r = \hat{e}(U, P).\hat{e}(Pub_{ID}, P_{pub})^v$
- 2. 当且仅当 $v = H_4(M, r)$ 时，签名被接受。

#### 12.2.4.3 Barreto 等人签名方案

Barreto 等人 [32] 于 2005 年提出了他们的基于身份的签名方案。他们的签名基本上使用一个非对称配对函数。它依赖于两个哈希函数 $H_1$ 和 $H_2$，使得：$H_1 : \{0, 1\}^* \rightarrow \mathbb{Z}_q^*$，以及 $H_2 : \{0, 1\}^* \rightarrow \mathbb{G}_T \rightarrow \mathbb{Z}_q^*$。因此，Barreto 等人的 IBC-PEs 是 $(\mathbb{G}_1, \mathbb{G}_2, \mathbb{G}_T, q, \hat{e}, g, P, Q, Q_{pub}, H_1, H_2)$，其中 $Q_{pub} = s.Q$（$s$ 是 PKG 的秘密）。用户公钥计算为 $Pub_{ID} = H_1(ID)$，其对应的私钥由 PKG 生成为 $Priv_{ID} = (1/(Pub_{ID} + s)).P$。为了对消息 $M$ 进行签名，签名者选择一个随机数 $k \in \mathbb{Z}_q^*$ 并执行以下步骤：

- 1. $n = g^k$
- 2. $b = H_2(M, n)$
- 3. $S = (k + b).Priv_{ID}$

签名由对 $(S, b) \in \mathbb{G}_1 \times \mathbb{Z}_q^*$ 组成。然后，签名验证者只需检查 $b$ 与 $H_2(M, \hat{e}(S, H_1(ID)Q + Q_{pub}.g^b))$ 之间的相等性。

### 12.2.5 支持 IBC 的论点

在无线和移动网络中，例如传感器网络或自组网，带宽、内存和功耗是一个大问题，因为它们直接影响网络和站点性能。因此，为安全支持选择密码工具必须准确。证书需要部署 PKI 和证书管理功能，由 CA 生成和分发证书给成功认证的 STA。此外，STA 定期从 CA 下载 CRL 是验证证书有效性所必需的。

IBC 不需要证书、CRL 和吊销程序。使用 IBC 时，密钥生命周期绑定到一个定时器，过期后密钥会更改。节省了 STA 之间交换证书或下载 CRL 的带宽。对于派生其对等体的密钥，STA 只需存储 IBC-PEs，从 IBC-PEs 中提取哈希函数，并计算对等体身份的哈希值。也就是说，不再使用内存空间来存储证书。

表 12.2 展示了 IBC 和 PKI 之间的比较（基于 Paterson 和 Price [33]）。IBC 依赖于唯一身份以获得不同的公钥，从而获得不同的私钥。但是，在 PKI 中，两个不同的证书可以包含相同的身份。也就是说，用户可以拥有两个用于不同目的的有效证书。使用 IBC 时，即使 STA 的私钥尚未派生，其公钥也可以使用。当 STA 为其他 STA 加密一些重要数据并要求它们向 PKG 认证以获取解密私钥时，这可能很有趣。妥协 PKG 非常危险，因为 PKG 秘密将被泄露。因此，可以计算任何站点私钥，旧的加密消息可以被解密。但是，当 CA 被妥协时，旧的加密消息不受影响。

### 表 12.2 IBC 与 PKI 的比较

| | IBC | PKI |
|---|---|---|
| 可信实体 | PKG | CA |
| 信任保证 | 无 | 证书 |
| 客户端身份 | 唯一且真实 | 真实 |
| 公钥生成器 | PKG 和客户端 | CA 或客户端 |
| 私钥生成器 | PKG | CA 或客户端 |
| 公钥和私钥生成时间 | 可以不同 | 同时，在证书颁发之前 |
| 密钥托管攻击 | 未检测到 | 检测到 |
| 密钥吊销 | 定时器 | CRL |
| 使用范围 | 本地域 | 广域 |
| 优势 | 无证书，无 CRL，存储更少 | 无密钥托管 |

### 12.2.6 网络安全中 IBC 的使用

如上所示，IBC 并不新鲜。然而，它引入网络却是最近的事。Seth 和 Keshav 描述了一种分层 IBC 解决方案，支持容忍延迟网络（DTN）中的相互认证和密钥吊销机制 [34]。Liu 等人于 2009 年提出了一种适用于无线 Mesh 网络的可扩展认证协议（EAP）认证方法 [35]。他们提出了一种依赖于 Hess 基于身份的签名 [24] 的方案。Boudguiga 和 Laurent [36] 于 2011 年提出了一种基于安全令牌的无线网络抗密钥托管认证方案。Ben Othman 等人 [37, 38] 使用 IBC 来保护混合无线 Mesh 协议（HWMP）。他们通过一个 IBS 认证每个 HWMP 路径请求和响应消息。此外，RFC 6267 [39] 提出了一种多媒体互联网密钥（MIKEY）协议的变体，该协议依赖于 IBC 认证密钥交换。Tan 等人 [40] 在他们的论文中描述了一种面向体感传感器网络（BSN）的轻量级 IBE。Drira 等人 [41] 还提出了一种混合认证方案，依赖于对称密码学和 IBC 来在 BSN 中认证传感器和移动节点。

## 12.3 结论

在本章中，我们对公钥密码学进行了一般性介绍。我们描述了基于身份的密码学，它依赖于椭圆曲线群的使用。ECC 和 IBC 对许多研究人员具有吸引力，因为它们减小了密钥、加密和签名方案的大小。它们非常适合特定于内存受限网络站点的安全应用。此外，IBC 删除了管理 PKI 和证书的繁琐任务，因此，网络开销降低了。因此，IBC 似乎是无线网络中安全提供的一个有前途的解决方案，在该网络中，每一次带宽和终端内存的节省都是受欢迎的。

## 参考文献

- 1. A. Kerckhoffs. 军事密码学 (La cryptographie militaire). 军事科学杂志 (Journal des sciences militaires), 9, 5–38, 1883.
- 2. C. Shannon. 通信理论与保密系统. 贝尔系统技术期刊, 28, 656–715, 1949.
- 3. G. Vernam. 秘密信号系统. US 1310719A, 8, 1919. 可在 http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?arnumber=5061224 查阅.
- 4. NIST. 数据加密标准 (DES), 1999. 可在 http://csrc.nist.gov/publications/fips/fips46-3/fips46-3.pdf 查阅.
- 5. S. Héron. 高级加密标准 (AES). 网络安全, 2009(12), 8–12, 2001. 可在 http://csrc.nist.gov/publications/fips/fips197/fips-197.pdf 查阅.
- 6. N. Ferguson, B. Schneier, and T. Kohno. 密码学工程：设计原则与实际应用, 第 277 卷. 纽约: Wiley, 2010.
- 7. J. Viega, P. Chandra, and M. Messier. 基于 OpenSSL 的网络安全, 第 1 版. 塞巴斯托波尔, CA: O'Reilly & Associates, 2002.
- 8. R. Housley and T. Polk. PKI 规划：部署公钥基础设施的最佳实践指南, 第 1 版. 纽约: John Wiley & Sons, 2001.
- 9. W. Diffie and M. Hellman. 密码学的新方向. IEEE 信息论交易, 22(6), 644–654, 1976.
- 10. R. Rivest, A. Shamir, and L. Adleman. 获取数字签名和公钥密码系统的方法, 第 21 卷, 第 2 期. 纽约: ACM, 1978, pp. 120–126. 可在 http://doi.acm.org/10.1145/359340.359342 查阅.
- 11. D. Hankerson, A. Menezes, and S. Vanstone. 椭圆曲线密码学指南. 塞考克斯, NJ: Springer-Verlag, 2003.
- 12. A. Menezes, P. V. Oorschot, and S. Vanstone. 应用密码学手册, 第 106 卷, 第 2 期. 博卡拉顿, FL: CRC Press, 1997. 可在 http://www.cacr.math.uwaterloo.ca/hac/index.html 查阅.
- 13. J. Hoffstein, J. Pipher, and J. Silverman. 数学密码学导论, 第 XVI 卷. 柏林: Springer, 2008.
- 14. J. Silverman. 椭圆曲线算术, 第 106 卷. 纽约: Springer, 2009. 可在 http://www.springerlink.com/index/10.1007/978-0-387-09494-6 查阅.
- 15. S. Galbraith, K. Paterson, and N. Smart. 面向密码学家的配对. 离散应用数学, 156(160), 3113–3121, 2008. 可在 http://www.sciencedirect.com/science/article/pii/S0166218X0800449 查阅.
- 16. NIST. 数字签名标准. ACM 通讯, 35(7), 36–40, 1992. 可在 http://doi.acm.org/10.1145/129902.129904 查阅.
- 17. A. Shamir. 基于身份的密码系统和签名方案. 在 CRYPTO 84 密码学进展论文集中. 纽约: Springer-Verlag, 1985, pp. 47–53.
- 18. D. Boneh and M. Franklin. 基于 Weil 配对的基于身份的加密. 在第 21 届年度国际密码学会议密码学进展 CRYPTO 01 论文集中. 伦敦: Springer-Verlag, 2001, pp. 213–229. 可在 http://portal.acm.org/citation.cfm?id=646766.704155 查阅.





- 19. D. Ratna, B. Rana, 和 S. Palash. 基于配对的密码协议：一项调查. 2004. 可在 http://eprint.iacr.org/ 获取.

- 20. C. Cocks. 基于二次剩余的身份基加密方案. 在《第8届IMA国际密码学与编码会议论文集》中. 伦敦：Springer-Verlag, 2001, 第360–363页. 可在 http://dl.ac.uk/citation.cfm?id=6479957.742435 获取.

- 21. M. Bellare 和 P. Rogaway. 随机预言机是实用的：设计高效协议的范式. 在《第1届ACM计算机与通信安全会议论文集》中. ACM CCS’93, 纽约, NY, 1993, 第62–73页. 可在 http://doi.acm.org/10.1145/168588.168596 获取.

- 22. M. Bellare, C. Namprempre, 和 G. Neven. 身份基识别与签名方案的安全性证明. 密码学期刊, 22(1), 1–61, 2008. 可在 http://dx.doi.org/10.1007/s00145-008-9028-8 获取.

- 23. K. Paterson. 基于椭圆曲线配对的身份基签名. 电子学报, 38(18), 1025–1026, 2002.

- 24. F. Hess. 基于配对的高效身份基签名方案. 在《SIAC 02：第9届年度国际选定密码学领域研讨会修订论文集》中. 伦敦：Springer-Verlag, 2003, 第310–324页.

- 25. R. Sakai 和 M. Kasahara. 基于椭圆曲线配对的身份基密码系统. 报告 2003/054. 密码学电子预印本存档, 2003. 可在 http://eprint.iacr.org/ 获取.

- 26. A. Menezes, T. Okamoto, 和 S. Vanstone. 将椭圆曲线对数归约为有限域上的对数. IEEE信息理论期刊, 39(5), 1639–1646, 1993. 可在 http://ieeexplore.ieee.org/ipdocs/epic03/wrapper.htm?arnumber=259647 获取.

- 27. L. Washington. 椭圆曲线：数论与密码学，第2版. 伦敦：Chapman & Hall/CRC, 2008.

- 28. N. El-Mrabet. 配对的算术、性能及抗侧信道攻击能力（Arithmetiques des couplages, performance et resistance aux attaques par canaux caches）. 博士论文，蒙彼利埃第二大学, 2009.

- 29. I. Blake, G. Seroussi, 和 N. Smart. 椭圆曲线密码学进展（伦敦数学学会讲义系列）. 纽约：剑桥大学出版社, 2005.

- 30. D. Boneh 和 X. Boyen. 无随机预言机的高效选择性-ID安全身份基加密. 在《密码学进展—EUROCRYPT 2004》中，C. Cachin 和 J. Camenisch 编，第3027卷. 计算机科学讲义系列. 柏林：Springer, 2004, 第223–238页.

- 31. L. Chen, Z. Cheng, J. Malone-Lee, 和 N. Smart. 基于Sakai-Kasahara密钥构造的高效ID-KEM. IEEE信息安全论文集, 153(1), 19–26, 2006.

- 32. P. Barreto, B. Libert, N. McCullagh, 和 J.-J. Quisquater. 来自双线性映射的高效且可证明安全的身份基签名与签cryption. 在《密码学进展—ASIACRYPT 2005》中，B. Roy 编，第3788卷. 计算机科学讲义系列. 柏林：Springer, 2005, 第515–532页.

- 33. K. Paterson 和 G. Price. 传统公钥基础设施与身份基密码学的比较. 技术报告. 伦敦皇家霍洛威大学, 2003.

- 34. A. Seth 和 S. Keshav. 断开连接节点的实用安全性. 在《第1届IEEE ICNP安全网络协议研讨会（NPSec 2005）》中，2005年6月. 第31–36页.

- 35. W. Liu, Y. Shang, 和 Z. Wang. 基于身份基签名的无线Mesh网络认证方法. 在《第5届无线通信、网络与移动计算国际会议，2009（WiCom ’09）》中，2009, 第1–4页.

- 36. A. Boudguiga 和 M. Laurent. 抗密钥托管的IEEE 802.11s Mesh网络身份基认证方案. 在《2011年IEEE无线通信与网络会议（WCNC 2011）》中，2011年3月, 第784–789页.

- 37. J. Ben-Othman 和 Y. Savedra Benitez. 关于使用IBC保护HWMP. 在《2011年IEEE国际通信会议（ICC）》中，2011年6月, 第1–5页.

- 38. J. Ben-Othman, L. Mokdad, 和 Y. Savedra Benitez. IBC-HWMP与Hash-HWMP的性能比较. 在《2011年IEEE全球电信会议（GLOBECOM）》中，2011年12月, 第1–5页.

- 39. V. Cakulev 和 G. Sundaram. MIKEY-IBAKE：身份基认证密钥交换（IBAKE）. 多媒体因特网密钥交换（MIKEY）中的密钥分发模式. RFC 6267（信息性）. 互联网工程任务组, 2011年6月. 可在 http://www.ietf.org/rfc/rfc6267.txt 获取.

- 40. C.C. Tan, H. Wang, S. Zhong, 和 Q. Li. IBE-Lite：面向体感传感器网络的轻量级身份基密码学. IEEE生物医学信息技术期刊, 13(6), 926–932, 2009.

- 41. W. Dira, E. Renault, 和 D. Zeghlache. 面向WBAN的混合认证与密钥建立方案. 在《计算与通信信任安全与隐私国际会议，2012年IEEE TrustCom》中发表，2012年6月.

# 异构多核架构上的对称密钥加密加速

GIOVANNI AGOSTA, ALESSANDRO BARENGHI, GERARDO PELOSI, AND MICHELE SCANDALE

## 内容

- 关键词 251
- 13.1 引言 252
- 13.2 现代异构多核架构 253
- 13.3 OpenCL编程模型 255
    - 13.3.1 OpenCL并行执行模型 256
    - 13.3.2 OpenCL内存模型 258
    - 13.3.3 第一个OpenCL示例 259
- 13.4 在OpenCL中实现AES 263
    - 13.4.1 AES分组密码 263
    - 13.4.2 操作模式 265
    - 13.4.3 AES内核 266
    - 13.4.4 AES主机库 270
    - 13.4.5 综合运用 277
- 13.5 实现 278
- 13.6 结语 295
- 参考文献 296

## 关键词

- 高级加密标准
- AES
- 计数器模式
- CTR
- 通用图形处理单元
- GPGPU
- 异构多核架构
- 多核计算系统
- MCCS
- OpenCL

多核计算系统（MCCS）的广泛普及，尤其是通过通用图形处理单元（GPGPU），以及最近在高端嵌入式硬件（移动GPU）中的应用，为开发者提供了丰富的廉价计算能力来源。

然而，利用这种计算能力并非易事。异构平台需要专用的应用程序编程接口（API）来连接主机端与加速器设备，同时还需要专用的语言特性来管理设备本身的独特特性。由大型工业联盟Khronos Group引入的OpenCL标准，是编程异构MCCS最成功且最广泛的方法。它允许程序员通过OpenCL API将C++主机代码与用受限C代码（OpenCL-C）编写的设备代码进行对接。然而，使用OpenCL标准开发高效代码需要既特定于领域又特定于平台的专业知识。

在本章中，我们概述了开发者需要了解的实现技术，以便在GPGPU和其他异构MCCS上生成高效的密码学原语实现。我们首先通过一个简单示例介绍OpenCL标准，然后提供高级加密标准（AES）密码学原语的实际实现，该原语采用计数器模式，允许高效并行化。

## 13.1 引言

C++中的现代密码学算法实现越来越被要求既提供灵活性（即在不同平台上重用代码），又能利用底层硬件架构的特性实现显著良好的性能。为此，必须考虑现代架构设计趋势，该趋势正推动异构多核架构成为高端嵌入式系统和高性能计算系统的主要结构。特别是，现代多核架构通常由少量高性能处理器组成，并与大量小型、简单的处理器以及可能的应用专用加速器相耦合。

这种结构通常还与直接位于处理器同一晶圆上的程序员可寻址的暂存存储器相耦合。向并行架构的这种转变，很好地契合了云存储提供商对大量静态数据进行快速对称加密的日益增长的需求，以及为提供安全网络通信所需的大量并行安全套接层（SSL）/传输层安全（TLS）握手的能力。现代处理器复杂且异构的结构增加了架构设计的可能选项，因此，从程序员的角度来看，需要一种编程模型，使我们能够抽象架构细节，同时保留有效的性能调优能力。为此，Khronos联盟提出了OpenCL语言和编程模型[1]；OpenCL语言是C99的一个子集，并带有适当的语言扩展，允许程序员有效地编写可在异构多核上并行运行的程序。

第13.2节对现代异构多核平台进行了简要调查和分类，而第13.3节描述了OpenCL语言和编程模型，并提供了其所基于的内存层次结构的见解。第13.3.3节提供了一个OpenCL程序的简要示例，而第13.4节提供了高级加密标准（AES）分组密码的完整实现，该密码采用计数器（CTR）模式，既安全又可高效并行化。实现的核心使用OpenCL实现，而绑定使用C++11，为将OpenCL代码集成到C++环境中的最佳实践提供了示例。

## 13.2 现代异构多核架构

在高端嵌入式和高性能计算领域，计算架构的当前趋势是用单一、



复杂的超标量处理器拥有众多但更小、更简单的处理单元，通过片上网络相连。这种变化是由硅技术前沿所强加的，随着工艺密度水平的提高，我们正越来越接近这一前沿——即所谓的“摩尔墙”。时钟频率的提升速度不再像过去40年那样快，尽管晶体管密度仍在按照摩尔定律提高，但这并不意味着性能的提升，因为寄存器组、缓存大小或流水线深度的增加正面临边际效益递减的问题。例如，缓存大小的增加仅在缓存命中率较低时才有用，但当命中率变得非常高时，增加缓存大小只能带来微乎其微的性能收益。这些趋势勾勒出每片计算核心数量的快速增长。即使是面向高端嵌入式系统的通用处理器，在过去3年里也已从单核演变为双四核设计，例如ARM big.LITTLE。更专用的架构，如图形处理单元，已拥有数百个核心——这一类通常被称为多核架构。

多核架构通过向开发者提供数百个处理核心（每个核心拥有有限资源）来提供大量的并行计算能力。多核架构的优势包括对节能技术进行更精细的控制、考虑局部工艺变化，以及由于电压/频率岛屿隔离的可能性而提高硅良率。著名的多核架构包括：桌面GPGPU，如nVidia GT200 [2]、Fermi [3]、Kepler [4]、AMD R700 [5]和R800 [6]；嵌入式GPGPU，如ImgTech PowerVR [7]和nVidia Tegra [8]。此外，非GPU处理器如IBM CellBE [9]、Intel Xeon Phi [10]和Adapteva Epiphany [11]也已获得普及，还有多核独立系统，例如Intel SCC [12]。

值得注意的是，目前GPGPU在多核领域占据主导地位，尽管非GPU加速器已在专用领域找到应用，并且未来可能成为主导范式，因为预计它们将更加通用。更有可能的是，上述分类可能会被超越，因为GPGPU正朝着更通用的计算方向发展，GPGPU与其他多核加速器之间的差距也在缩小。另一方面，很可能的是异构性仍将发挥作用：多核架构不太适合控制密集型应用，新兴的范式是多核主机架构与（一个或多个）多核加速器设备的配对。当然，GPGPU就是这种情况，它们始终用作桌面处理器（基于x86_64架构）或高端嵌入式处理器（最常见的是基于ARM）的加速器。

## 13.3 OpenCL编程模型

OpenCL（Open Computing Language）[1,23] 是一种开放标准，用于在各种异构多核架构上开发并行应用程序。OpenCL（以及其他现代编程模型）的优势在于，它可以在同一环境下处理和组合不同的实现平台（GPU、CPU和DSP）。

OpenCL 包括带有适当语言扩展的 C99 子集（OpenCL-C）和 OpenCL API，它们允许将程序拆分为 *主机部分* 和 *计算设备部分*。OpenCL 主机通常在通用（多核）处理器上运行，负责执行控制密集型代码部分。此外，主机使用 OpenCL API 来查询和选择计算设备，并将计算密集型代码部分（称为 *内核*）卸载到这些设备上。

卸载过程通过将内核提交到每个设备的工作队列，并跨计算上下文和工作队列管理工作负载来实现。内核的执行被编排为完美的双重嵌套循环。

最内层循环的每次迭代都在一个称为 *工作项* 的独立执行元素上执行内核代码，而外层循环的任何迭代都将工作项收集到称为 *工作组* 的独立集合中。由于内核的计算域（例如，数据放置）可以被视为一个 *N* 维域，其中每个坐标元组对应一个执行元素，因此任何工作项都由一个由 *N* 个无符号整数值组成的唯一标识符来描述，具体取决于应用程序主机部分设置的定义。工作组也通过一组从 0 到 *N*-1 的无符号整数值来唯一标识，符合正交几何。在 OpenCL 应用程序开发中，主要目标是通过最优地利用底层平台的资源来获得显著的性能提升。

为此，OpenCL 编程模型的特征是具有允许程序员对目标平台内存层次结构中的实际数据放置提供提示的结构。

### 13.3.1 OpenCL 并行执行模型

OpenCL 主要支持数据并行性，在较小程度上支持任务并行性。数据并行性的支持包括一个显式并行函数调用（内核），由用户指定数量的工作项执行，放置在抽象的 N 维空间中。每个 OpenCL 内核都由主机代码通过 clEnqueueNDRangeKernel 调用显式启动，并由计算设备执行，而主机端代码在实例化内核后继续异步执行。

任务级并行性通过允许程序员将多个内核排队执行来提供，这些内核可以由计算设备的底层硬件并行运行。

事件可用于在内核之间提供依赖关系。确实，每个 clEnqueueNDRangeKernel 调用将输入参数作为必须在内核执行开始前完成的事件列表，并将输出参数作为一个事件，可以等待该事件以检查内核执行的完成情况。为此，程序员获得了一个同步函数调用，以等待活动内核计算的完成。

如前一节所述，OpenCL 编程模型抽象了硬件架构实现的实际并行性，提供工作组和工作项的概念来表达算法中的并发性。工作组捕捉了一组并发工作项的概念。要求工作组独立计算，因此可以按任何顺序运行它们。因此，OpenCL-C 同步原语在语义上仅作用于属于同一工作组的工作项之间。

内核调用点（clEnqueueNDRangeKernel）在执行内核代码时必须指定工作组的数量以及每个工作组内的工作项数量。

工作组和工作项可以通过 clEnqueueNDRangeKernel 调用的参数在多维网格中布局：

- **work_dim**: 用于描述工作项网格的维度数 N。
- **global_work_offset**: 每个维度的起始偏移量（因此轴的网格原点可能不同于零）。
- **global_work_size**: 每个维度的工作项总数。
- **local_work_size**: 每个维度每个工作组中的工作项数量。

需要注意的是，OpenCL 在语言级别不对用于描述工作项网格的维度数 N 施加限制。相反，它依赖于平台内省 API，特别是 clGetDeviceInfo 函数，以在运行时获取平台上每个可用计算设备的此类限制。这允许在定义内核时具有更大的灵活性，并能够支持来自多个供应商的计算设备以及连接到同一主机的多个计算设备，通过在运行时调整工作项网格的形状和大小。具体来说，可以将以下常量传递给 clGetDeviceInfo 以获取上述参数的约束：

- **CL_DEVICE_MAX_WORK_ITEM_DIMENSIONS**: 工作项网格中的最大维度数。
- **CL_DEVICE_MAX_WORK_GROUP_SIZE**: 工作组中的最大工作项数。
- **CL_DEVICE_MAX_WORK_ITEM_SIZES**: 工作组中每个维度的最大工作项数。

Khronos Group 还从 1.1 版本开始为 OpenCL API 定义了一个 C++ 包装器接口，允许程序员以面向对象的方式使用上述原语。从现在开始，我们将使用此 API 来提供纯 C++ 代码示例。





### 13.3.2 OpenCL 内存模型

OpenCL 提供了一个显式的内存层次结构模型。如图 13.1 所示，该内存模型分布在主机和计算设备之间，允许我们访问不同的地址空间。设备的全局内存在所有工作项之间共享，无论其所属的工作组如何，而主机只能使用 OpenCL API 读取和写入设备内存空间。每个工作组都关联一个局部内存，OpenCL 运行时尽可能将其映射到片上内存，从而实现比全局内存更好的访问延迟。同一工作组内的工作项之间的通信可以使用与该工作组关联的局部内存来执行共享内存数据传输。属于不同工作组的工作项必须通过全局内存进行通信。

同一工作组内的工作项对局部内存的并发访问可以通过显式屏障同步原语进行同步。除了局部内存和全局内存之外，OpenCL 编程模型允许每个工作项共享一个常量内存（无论其所属的工作组如何），并使用私有内存进行其独占的数据操作。

![](img/648975ece79a6ebc960543c56941acb9_279_0.png)

图 13.1 OpenCL 内存层次结构模型概览。

| | GLOBAL | CONSTANT | LOCAL | PRIVATE |
|---|---|---|---|---|
| 主机分配 | 动态 | 动态 | 动态 | 无 |
| 设备分配 | 无 | 静态 | 静态 | 静态 |
| 主机访问 | 读/写 | 读/写 | 无 | 无 |
| 设备访问 | 读/写 | 只读 | 读/写 | 读/写 |

关键字 __global、__local、__constant 和 __private 用作限定符，以指定指针或变量引用的地址空间。

表 13.1 汇总了主机和计算设备对四个 OpenCL 内存地址空间的分配和访问能力。值得注意的是，设备上不支持动态内存分配和递归。内核只能声明和使用自动变量，而主机代码部分负责管理所有动态分配的数据。

### 13.3.3 第一个 OpenCL 示例

为初步介绍 OpenCL 编程，我们将使用一个简单的程序，该程序计算前 n 个自然数的平方（其中 n 是程序的一个参数）。此计算将是并行的，在不同的工作项中计算每个平方，并将工作项收集为每组八个的工作组。为此，主机使用一个 OpenCL-C 内核来计算整数数组中每个元素的平方。

此简单示例的代码以以下包含指令和定义开始：

```
#define __CL_ENABLE_EXCEPTIONS 1
#include <vector>
#include <iostream>
#include <sstream>
#include <string>
#include <CL/cl.hpp>
using namespace cl;
```

我们包含了 C++ 标准库中的多个头文件，这些头文件将在主机代码中使用。__CL_ENABLE_EXCEPTIONS 的定义选择使用 C++ 异常而非 C 风格状态变量进行错误处理。头文件 CL/cl.hpp 提供了 OpenCL API 的 C++ 绑定，这些绑定收集在命名空间 cl 中。

示例程序的 OpenCL 内核作为常量字符串包含在主机程序中：

```
static const std::string source = "\
kernel void square(global int *output, \
global int *input) \
unsigned int i = get_global_id(0); \
output[i] = input[i] * input[i]; \
)";
```

这是一个极其简单的内核，但它展示了任何 OpenCL-C 内核的三个基本元素：kernel 关键字、地址空间以及工作项标识内置函数 get_global_id。kernel（或 __kernel）关键字引入 OpenCL-C 程序中的所有入口点，即可以从主机调用的函数。

可以在 OpenCL-C 代码中定义非内核函数，用作辅助函数。内核函数 square 的参数是两个分配在全局内存中的数组。get_global_id 内置函数将每个工作项映射到工作项空间中的一个索引。由于工作空间是多维的，get_global_id 接受一个参数，即要获取的工作项索引的维度索引。在此示例中，内核代码期望工作项空间是一维的；因此，读取的索引的唯一元素是第一个维度（由 0 参数指示）。主机代码是一个标准的 C++ 程序，它解析第一个命令行参数以获取要计算的整数数量 n，随后将其存储在变量 size 中。

```
int main(int argc, char *argv[]) {
unsigned int size;
try {
std::istringstream arg(argv[1]);
arg >> size;
} catch (...) {
std::cout << "Missing or incorrect argument";
std::cout << std::endl;
return 1;
}
```

在 size 初始化之后，它反过来可用于初始化用于保存计算输入和输出值的向量：

```
std::vector<cl_int> array_in(size);
std::vector<cl_int> array_out(size);
for(int i = 0; i<size; i++) array_in[i] = i;
for(auto &n : array_in) std::cout << n << " ";
std::cout << std::endl;
```

现在，我们需要设置 OpenCL 计算平台。以下样板代码使用 OpenCL 运行时的内省功能执行所有必要操作：

```
try {
std::vector<Platform> platforms;
std::vector<Device> devices;
Platform::get(platforms);
platforms[0].getDevices(CL_DEVICE_TYPE_CPU, &devices);
Context ctx(devices);
CommandQueue cmdQ(ctx, devices[0], 0);
```

具体来说，调用 Platform::get 方法会产生所有可用的 OpenCL 平台，即来自不同供应商的不同运行时。对于此简单示例，我们将仅使用第一个可用平台，并获取设备列表（即实际的 OpenCL 启用硬件设备）。

然后我们为其创建一个 Context 和一个 CommandQueue。Context 提供构建 OpenCL-C 内核所需的所有必要信息，而 CommandQueue 将用于实际与设备交互。首先，我们需要分配用于内核执行的内存缓冲区，以及用于在主机和设备之间双向通信数据的缓冲区：

```
const int in_flags = CL_MEM_READ_ONLY |
CL_MEM_COPY_HOST_PTR;
const int out_flags = CL_MEM_WRITE_ONLY |
CL_MEM_USE_HOST_PTR;
Buffer in(ctx, in_flags, size*sizeof(cl_int), &array_in.at(0));
Buffer out(ctx, out_flags, size*sizeof(cl_int), &array_out.at(0));
```

`in` 缓冲区将用 array_in 中的数据副本进行初始化，并在设备端只读。`out` 缓冲区将映射到主机内存，因为内核生成的数据需要复制回主机。现在，我们需要构建 OpenCL-C 程序并选择主机入口点：

```
Program program(ctx, source, true);
Kernel kernel(program, "square");
```

Program 构造函数的最后一个参数指定必须编译和链接程序。Kernel 构造函数按名称选择入口点。然后我们需要设置内核参数之间的匹配：

```
kernel.setArg<Buffer>(0, out);
kernel.setArg<Buffer>(1, in);
```

在主机端，内核参数是按位置而非按其自身名称来标识的。最后，我们调用内核，向 OpenCL 运行时提供所需工作项空间的几何形状：

```
NDRange global_range(size);
NDRange local_range(8);
cmdQ.enqueueNDRangeKernel(kernel, NullRange,
global_range, local_range);
```

两个 NDRange 变量分别指示工作项空间（可能具有多个维度，尽管此处仅使用一个）和工作组大小。enqueueNDRangeKernel 调用的第二个参数指定工作项空间的原点设置为 0（即，第一个工作项的 get_global_id(0) 值为 0）。OpenCL 内核的执行本质上是异步的。由于此处我们不需要在主机端执行其他任务，可以显式等待完成：

```
cmdQ.finish();
} catch (Error error) {
```



```cpp
std::cout << "Error" << error.what();
std::cout << " (" << error.err() << ") " << std::endl;
return 2;
}
```

finish 方法是阻塞的，一旦 CommandQueue 对象 cmdQ 中的所有命令完成即返回。如果在内核执行期间出现任何错误，将引发类型为 cl::Error 的异常，该异常可以被捕获和处理。最后，我们打印出结果：

```cpp
for (auto &n : array_out) std::cout << n << " ";
std::cout << std::endl;
return 0;
}
```

如示例所示，对于简单的内核，设置代码远大于内核代码。这是因为样板代码需要处理机器的异构性（即，通过缓冲区设置弥合主机-设备差距），以及管理即时编译（这里通过 Program 构造函数）和多个 OpenCL 运行时及设备的可能可用性。在实际应用中，可以为给定内核选择最佳平台，或为每个设备或平台提供专用的内核实现。

## 13.4 在 OpenCL 中实现 AES

在本节中，我们概述了使用 OpenCL 及其在第 13.3.3 节中介绍的 C++ 绑定实现 AES 的基本方法。我们首先回顾 AES 密码的结构和可能的操作模式，然后介绍设置 OpenCL 环境和调用内核所需的 OpenCL-C 内核和主机端库。

### 13.4.1 AES 分组密码

AES 密码旨在对明文执行多轮变换，每一轮的输出都是下一轮的输入。轮数由密钥长度决定：128 位使用 10 轮，192 位 12 轮，256 位 14 轮。每一轮由相同的步骤组成，除了第一轮（其中添加了额外的轮密钥加法）和最后一轮（其中跳过最后一步 MixColumns）。每个步骤对 16 字节的数据进行操作（称为密码的内部状态），通常被视为 4 x 4 字节表或四个 32 位字的数组，其中每个字对应状态表的一列。

四个轮阶段是 AddRoundKey（与计划的轮密钥进行异或加法，以混合密钥和状态）、SubBytes（通过 S-box 进行字节替换，即出于非线性设计原因的查找表）、ShiftRows（对每行字节进行循环移位以实现字间字节扩散）和 MixColumns（线性变换，混合列状态数据以实现字内字节扩散）。轮变换的不同步骤可以组合成一组查找表，从而允许在字长为 32 位或更大的处理器上实现非常快速的实现 [13]。让我们用 $a_{i,j}$ 表示状态表的通用元素，用 S[256] 表示 S-box 表，用 $GF(2^8)$ 有限域乘法 [13]。让 $T_0, T_1, T_2$ 和 $T_3$ 成为包含上述操作组合结果的四个查找表，如下所示：

```
$T_0[a_{i,j}] = [S[a_{i,j}] \cdot 02 ; S[a_{i,j}] ; S[a_{i,j}] ; S[a_{i,j}] \cdot 03]$
$T_1[a_{i,j}] = [S[a_{i,j}] \cdot 03 ; S[a_{i,j}] \cdot 02 ; S[a_{i,j}] ; S[a_{i,j}]]$
$T_2[a_{i,j}] = [S[a_{i,j}] ; S[a_{i,j}] \cdot 03 ; S[a_{i,j}] \cdot 02 ; S[a_{i,j}]]$
$T_3[a_{i,j}] = [S[a_{i,j}] ; S[a_{i,j}] ; S[a_{i,j}] \cdot 03 ; S[a_{i,j}] \cdot 02]$
```

这些表用于整体计算轮密钥操作，如下述方程所示，其中 $k_j$ 是扩展密钥的第 $j$ 个字，$e_j$ 是状态表的第 $j$ 列（视为单个 32 位字）：

```
$e_j = T_0[a_{0,j}] \oplus T_1[a_{1,j-1}] \oplus T_2[a_{2,j-2}] \oplus T_3[a_{3,j-3}] \oplus k_j$
```

四个表 $T_0, T_1, T_2, \text{and } T_3$（从今起称为 T-boxes）各有 256 个 32 位字条目，总共占用 4 KB 存储空间。与 AES 算法关联的 KeySchedule 过程负责在给定全局输入密钥 $k$ 的情况下计算每个轮密钥 $k_i$。与轮计算相反，KeySchedule 过程执行的密钥扩展不显示显著的并行性。但是，其结果只计算一次，并用于给定明文的所有块。

### 13.4.2 操作模式

AES 与其他分组密码一样，对固定 128 位长度的块进行操作。已标准化多种操作模式来管理任意长度明文的加密 [14]。当明文长度不是块大小的倍数时，有必要在原始消息中添加填充，直到块大小的倍数。在用于保证机密性的分组密码模式中，电子密码本（ECB）、密码块链（CBC）和计数器（CTR）模式是最流行的。

ECB 模式易于并行化，因为原始明文被分成块，并使用相同的密钥独立加密。但是，ECB 模式不被加密协议采用，因为使用相同密钥加密的相同明文块（例如加密包含重复 16 字节块的文件时）会导致相同的密文，这是秘密信息的重大泄露。

CBC 模式是当前 OpenSSL 发行版的默认选择。在此模式下，明文块序列使用每个块的明文块与前一个块获得的密文（或第一个块的已知初始化向量 (IV)）之间的按位 $xor$ 进行加密。

CTR 模式生成的密文是每个明文块与一系列加密垫之间的按位 $xor$。加密垫是通过将分组密码应用于用强伪随机生成的值初始化并为每个后续块顺序递增的计数器来获得的。CTR 模式相对于其他操作模式的根本优势在于，其加密和解密操作都可以高效并行化。

从安全角度来看，CTR 模式被认为比 CBC 更安全 [15, 16]；因此，它已被添加到传输层安全（TLS）协议标准的 1.1 版本中 [17]。

### 13.4.3 AES 内核

在本节中，我们介绍实现 AES 密码所需的 OpenCL-C 内核和支持函数。对于较大的 OpenCL 程序，当需要多个或大型函数和内核时，最好将 OpenCL-C 代码存储在一个或多个单独的文件中。与将 OpenCL-C 代码存储在主机代码的一个或多个字符串中相比，使用单独文件有几个很好的理由。

首先，将长内核写为字符串很麻烦，且没有语法高亮。其次，单独文件允许内核的独立编译，这对于开发和调试很有用。OpenCL-C 源文件通常使用 .cl 扩展名命名。也可以创建头文件，并使用 OpenCL 规范支持的标准 C99 #include 指令进行包含。

在我们的情况中，我们使用单独的头文件来存储常量，其中包括 AES 所需的大型常量查找表（替换框或 S-boxes）：

```
#include "aes_kernel_constants.h"
```

让我们先介绍几个支持函数。例程 get_uint 和 put_uint 用于在字节数组和 32 位无符号整数之间进行转换：

```
uint get_uint(uchar *in) {
return ( (uint)in[0] ) |
       ( (uint)in[1] << 8 ) |
       ( (uint)in[2] << 16 ) |
       ( (uint)in[3] << 24 );
}
```

```
void put_uint(uchar v, uchar *out) {
out[0] = (uchar) (v);
out[1] = (uchar) (v >> 8);
out[2] = (uchar) (v >> 16);
out[3] = (uchar) (v >> 24);
}
```

```
uint get_uint_g(global uchar *in) {
return ((uint)in[0]) |
       ((uint)in[1] << 8 ) |
       ((uint)in[2] << 16) |
       ((uint)in[3] << 24);
}
```

get_uint_g 函数在全局内存中执行相同的操作：get_ulong 和 put_ulong 为 64 位无符号整数执行相同的功能，利用前两个函数：

```
uint get_ulong(global uchar *in) {
return (ulong)get_uint_g(in) |
       (ulong)get_uint_g(in + 4) << 4;
}

void put_ulong(ulong v, uchar *out) {
put_uint((uint)v, out);
put_uint((uint)(v >> 4), out + 4);
}
```

主函数 aes_encrypt 将输入和输出缓冲区、轮密钥、要执行的 AES 轮数（AES 密钥长度的函数）以及五个查找表的地址作为参数：

```
void aes_encrypt(uchar *in, uchar *out, local uint *RK,
                 int nrounds, local uchar *FSb,
                 local uint *FT0, local uint *FT1,
                 local uint *FT2, local uint *FT3) {
uint X0, X1, X2, X3, Y0, Y1, Y2, Y3;

X0 = get_uint(in + 0) ^ *RK++;
X1 = get_uint(in + 4) ^ *RK++;
X2 = get_uint(in + 8) ^ *RK++;
X3 = get_uint(in + 12) ^ *RK++;

for (int i = (nrounds >> 1) - 1; i > 0; i--) {
AES_FOUND(Y0, Y1, Y2, Y3, X0, X1, X2, X3);
AES_FOUND(X0, X1, X2, X3, Y0, Y1, Y2, Y3);
}

AES_FOUND(Y0, Y1, Y2, Y3, X0, X1, X2, X3);
AES_SLIM_FOUND(X0, X1, X2, X3, Y0, Y1, Y2, Y3);

put_uint(X0, out + 0);
put_uint(X1, out + 4);
}
```



```
put_uint(X2, out + 8);
put_uint(X3, out + 12);
}
```

函数 aes_encrypt 将输入明文块的 16 字节读取为四个无符号整数，并通过异或与轮密钥组合。然后它应用所需数量的 AES 轮，包括最后一个缩减轮（AES_SLIM_FROUND）。最后，它将结果值复制到输出缓冲区。名为 AES_FROUND 和 AES_SLIM_FROUND 的宏分别定义在 aes_kernel_constants.h 中。

关于内核本身，它需要根据所采用的操作模式进行特化。

以下代码展示了用于执行 CTR 模式加密的 AES 内核特化：

```cpp
kernel void aes_ctr_mode(global uchar *buffer,
    global const uchar *round_keys,
    int nrounds) {
    local uchar FSb[256];
    local uint FT0[256], FT1[256], FT2[256], FT3[256], RK[60];
    if (get_local_id(0) == 0) { // Local Memory Initialization
        for (int i = 0; i != 256; ++i) {
            FSb[i] = glob_FSb[i];
            FT0[i] = glob_FT0[i];
            FT1[i] = glob_FT1[i];
            FT2[i] = glob_FT2[i];
            FT3[i] = glob_FT3[i];
        }
        uint RKw = (nrounds + 1) << 2;
        for (uint i = 0; i != RKw; ++i) RK[i] = key[i];
    }
    barrier(CLK_LOCAL_MEM_FENCE);
    // Counter Initialization
    ulong nonce_lo = get_ulong(buffer);
    ulong nonce_hi = get_ulong(buffer + 8);
    ulong id = get_global_id(0);
    if ((nonce_lo + id) < id) ++nonce_hi;

    uchar counter[16];
    put_ulong(nonce_lo, counter);
    put_ulong(nonce_hi, counter + 8);
//Encryption
aes_encrypt(counter, counter, RK, nrounds,
            FSb, FT0, FT1, FT2, FT3);
//Output Write-Back
global uchar *output = buffer + (id + 1) * 16;
for (int i = 0; i < 16; ++i) output[i] ^= counter[i];
}
```

该内核接受三个参数：buffer 是存储明文的数据内存区域，密文也将写入其中；round_keys 是由密钥调度计算的扩展密钥（即一组轮密钥，这将由主机执行）；最后，nrounds 是要执行的 AES 轮数，由 AES 密钥长度决定。内核函数首先执行局部内存的设置，用于保存替换盒和轮密钥，所有这些都由所有工作项共享。第一个工作项执行此初始化过程。通过稍微复杂一些的代码，也可以以简单的方式将操作拆分到 256 个工作项上：

```cpp
uint i = get_local_id(0);
if (i < 256) {
  FSb[i] = glob_FSb[i];
  FT0[i] = glob_FT0[i];
  FT1[i] = glob_FT1[i];
  FT2[i] = glob_FT2[i];
  FT3[i] = glob_FT3[i];
}
if (i < (nrounds + 1) << 2) RK[i] = key[i];
```

然而，此版本的代码将最小工作项空间大小强制设为 256。为了消除此限制，可以优化代码，在更少的工作项上并行化初始化，并通过 get_local_size 方法获取实际数量。在所有情况下，都需要一个屏障，以防止工作项在局部内存未初始化时开始操作。

由于 CTR 模式使用计数器，可以利用全局工作项识别号作为其部分。屏障与加密函数调用之间的代码部分负责此操作。随机数从输入缓冲区读取，并与工作项识别号组合，同时考虑可能的进位。结果写入字节数组 counter。最后，调用 aes_encrypt 函数，以有效加密计数器以获取实际的加密垫。一旦获得垫，它们就与明文通过异或组合，并将结果写入输出缓冲区。

### 13.4.4 AES 主机库

为了提供实用且可重用的接口，根据现代 C++ 编程的当前最佳实践设计我们的 AES 实现的 C++ 绑定至关重要。我们设计的关键点是专门避免虚函数，以便获得紧凑且高效的输出二进制文件，同时保持最小的代码冗余并增强代码可读性。为了提高库的易用性，我们希望能够简单地调用加密调用，如下所示：

```cpp
ArrayRef<const uint8_t> In(buf, 1024);
ArrayRef<const uint8_t> Out(buf, 1024);
AESOpenCL<AES_128, OM_CTR> Cipher(key);
Cipher.encrypt(In, Out);
```

其中 In 和 Out 是分别包含明文和密文内存区域的内存区域包装器对象。AESOpenCL 类对象 Cipher 被实例化，使用密钥大小和操作模式作为模板参数，并提供 encrypt 方法，可以传递输入和输出对象来调用。首先要解决的最简单问题是为 AES 库支持的可能操作模式提供实用支持。为此，一个简单的枚举就足够了：

```cpp
enum OperationMode { OM_ECB, OM_CBC, OM_CTR, OM_AES_GCM };
```

为了支持 AES 的三个合法密钥长度，我们将使用 traits，这是一种元编程构造，用于表示一组方法，在 C++ 中实现如下：

```cpp
extern const uint8_t SBox[256];
extern const uint32_t Rcon[10];
const unsigned BlockSize = 16;
```

```cpp
enum AESKeyLength { AES_128,
 AES_192,
 AES_256
 };
```

```cpp
template<AESKeyLength KL>
struct AESParams;
```

```cpp
template<> struct AESParams<AES_128> {
 static const unsigned Rounds = 10;
 static const unsigned RoundKeysWords = 44;
 };
```

```cpp
template<> struct AESParams<AES_192> {
 static const unsigned Rounds = 12;
 static const unsigned RoundKeysWords = 52;
 };
```

```cpp
template<> struct AESParams<AES_256> {
 static const unsigned Rounds = 15;
 static const unsigned RoundKeysWords = 60;
 };
```

在 C++ 中，trait 是通过模板方法或方法集合定义的，并专门化以为特定模板实例提供其行为。在我们的情况中，我们根据 AES 密钥长度（由 AESKeyLength 枚举的元素表示）指定轮数和整个密钥调度的大小（以 32 位整数的数量为单位）。此外，还提供了替换表的必要符号引用。

在以下内容中，我们将重点介绍 CTR 操作模式的实现，如上文所述，它目前被认为是最安全的模式之一，并且也适合高效的并行实现。库中负责定义所选 OpenCL 设备及其运行时环境的组件是 AESOpenCLBase 类。

```cpp
class AESOpenCLBase {
public:
    AESOpenCLBase() {
        initDevice();
    }

private:
    cl::Context Ctx;
    cl::Program Prog;
    cl::Device Dev;
    cl::CommandQueue Queue;

    void initDevice();

    template<OperationMode M> friend class AESOpenCLModeTraits;
};
```

AESOpenCLBase 类在实例化时，会为第一个可用平台初始化第一个可用的 OpenCL 设备。这是通过对象构造函数，通过 initDevice 方法执行的。请注意，在类描述中，我们为模板类 AESOpenCLModeTraits 的实例指定了模板友元关系，这样在专门化 trait 以实现所需操作模式时，我们将能够自由访问 AESOpenCLBase 的私有成员。

让我们来看看 initDevice 的实现：

```cpp
void AESOpenCLBase::initDevice() {
    std::vector<cl::Platform> platforms;
    cl::Platform::get(&platforms);
    assert(!platforms.empty());

    std::vector<cl::Device> devices;
    platforms.front().getDevices(CL_DEVICE_TYPE_ALL, &devices);

    assert(!devices.empty());
    Ctx = cl::Context(devices);
    Dev = devices.front();
    Queue = cl::CommandQueue(Ctx, Dev);

    std::ifstream in("aes_kernel_file.cl");
    std::istreambuf_iterator<char> it(in);
    std::string src(it, std::istreambuf_iterator<char>());

    Prog = cl::Program(Ctx, src, true);
}
```





该代码采用与第 13.3.3 节中第一个示例相似的结构。主要区别在于使用外部源文件作为 AES 内核。如上所述，这是除最简单的内核外所有内核的推荐风格。向读者留出一个简单的练习，即添加第二个

```
AESOpenCLBase (std::string platform,
std::string device, OperationMode M)
```

以将平台和设备的选择委托给调用者。根据操作模式，加密和解密的实现是通过特化 AESOpenCLModeTraits 特性获得的：

```
template<OperationMode M>
class AESOpenCLModeTraits {
public:
    static void encrypt (AESOpenCLBase &OpenCLCtx,
                         ArrayRef<const uint8_t> In,
                         ArrayRef<uint8_t> Out,
                         ArrayRef<const uint32_t> RoundKeys);
    static void decrypt (AESOpenCLBase &OpenCLCtx,
                         ArrayRef<const uint8_t> In,
                         ArrayRef<uint8_t> Out,
                         ArrayRef<const uint32_t> RoundKeys);
};
```

AESOpenCLModeTraits 特性有两个静态方法，需要对其进行特化以提供适当操作模式的加密和解密实现。ArrayRef 是通用数组的 C++ 包装器。特别是，下面的代码实现了 CTR 模式的特化特性：

```
template<>
class AESOpenCLModeTraits<OM_CTR> {
public:
    static void encrypt (AESOpenCLBase &OpenCLCtx,
                         ArrayRef<const uint8_t> In,
                         ArrayRef<uint8_t> Out,
                         ArrayRef<const uint32_t> RoundKeys) {
        unsigned NBlocks = In.size() / BlockSize - 1;
        assert (NBlocks > 0);
        cl::Context &Ctx = OpenCLCtx.Ctx;
        cl::Program &Prog = OpenCLCtx.Prog;
        cl::CommandQueue &Queue = OpenCLCtx.Queue;

        cl::Buffer Buf (Ctx, CL_MEM_READ_WRITE |
        CL_MEM_COPY_HOST_PTR,
        In.sizeInBytes (), In.ptr ());

        cl::Buffer KeyBuf (Ctx,
        CL_MEM_READ_ONLY | CL_MEM_COPY_HOST_PTR,
        RoundKeys.sizeInBytes (), RoundKeys.ptr ());

        cl_uint NR = RoundKeys.size () / 4 - 1;

        cl::Kernel K (Prog, "aes_ctr_mode");
        K.setArg<cl::Buffer> (0, Buf);
        K.setArg<cl::Buffer> (1, KeyBuf);
        K.setArg<cl_uint> (2, NR);

        cl::NDRange GR (NBlocks);
        Queue.enqueueNDRangeKernel (K, cl::NullRange, GR,
        Queue.enqueueReadBuffer (Buf, CL_TRUE, 0,
        Out.sizeInBytes (), Out.ptr ());
        Queue.finish ();
    };

    static void decrypt (AESOpenCLBase &OpenCLCtx,
    ArrayRef<const uint8_t> In,
    ArrayRef<uint8_t> Out,
    ArrayRef<const uint32_t> RoundKeys) {
    encrypt (OpenCLCtx, In, Out, RoundKeys);
    }
};
```

请注意，解密函数与加密函数相同，因为计数器模式通过将明文与计数器的加密结果进行异或来加密明文。因此，可以通过再次异或相同的填充来解密密文。我们可以使用完全相同的密码原语，因为我们的 CTR 模式实现期望密文和明文都在前 16 字节中包含 nonce。加密原语设置并调用内核 aes_ctr_mode。设置和调用步骤与第 13.3.3 节示例中看到的步骤类似。AESOpenCLContext 类作为 AES 上下文（即完整的密钥调度）的容器，以允许定义加密和解密方法。

```
template<AESKeyLength KL, OperationMode M>
class AESOpenCLContext {
public:
	AESOpenCLContext (ArrayRef<const uint8_t> Key) ;

void encrypt (AESOpenCLBase &OpenCLctx,
		ArrayRef<const uint8_t> In, ArrayRef<uint8_t>
		Out) ;
void decrypt (AESOpenCLBase &OpenCLctx,
		ArrayRef<const uint8_t> In, ArrayRef<uint8_t>
		Out) ;
};
```

AESOpenCLContext 类的关键思想是提供适当的封装，以绑定密钥调度操作，并根据用户密钥长度实例化适当大小的扩展密钥数组。

特别是，CTR 模式的相应特化如下：

```
template<AESKeyLength KL>
class AESOpenCLContext<KL, OM_CTR> {
public:
	AESOpenCLContext (ArrayRef<const uint8_t> Key) {
	computeKeySchedule (Key) ;
	}
	void encrypt (AESOpenCLBase &OpenCLctx,
		ArrayRef<const uint8_t> In,
		ArrayRef<uint8_t> Out) {
		AESOpenCLModeTraits<OM_CTR>::encrypt (OpenCLctx, In,
			Out, RoundKeys) ;
	}
	void decrypt (AESOpenCLBase &OpenCLctx,
		ArrayRef<const uint8_t> In,
		ArrayRef<uint8_t> Out) {
		AESOpenCLModeTraits<OM_CTR>::decrypt (OpenCLctx, In,
			Out, RoundKeys) ;
	}
	private:
	void computeKeySchedule (ArrayRef<const uint8_t> Key) ;
	uint32_t RoundKeys [AESParams<KL>::RoundKeysWords] ;
	};
```

上述特化有效地将操作模式绑定为计数器模式，同时将 AES 用户密钥长度保留为模板参数。请注意，实现使用了针对 CTR 模式特化的 AESOpenCLModeTraits 模板类的 encrypt 和 decrypt 静态方法。扩展轮密钥的计算被委托给由 AESOpenCLContext 构造函数调用的 computeKeySchedule 私有方法。

该方法操作 AESOpenCLContext 类的私有字段，计算 RoundKeys。

```
template<AESKeyLength KL>
void AESOpenCLContext<KL, OM_CTR>::computeKeySchedule (
    ArrayRef<const uint8_t> Key) {
    unsigned Nk = Key.sizeInBytes() / 4;
    std::memcpy (RoundKeys, Key.ptr (), Key.sizeInBytes ());
    for (unsigned i = Nk; i !=
    AESParams<KL>::RoundKeysWords; ++i) {
    uint32_t temp = RoundKeys[i - 1];
    if (i % Nk == 0)
    temp = subword (rotrb (temp)) ^ Rcon[i/Nk - 1];
    else if (Nk > 6 && i % Nk == 4)
    temp = subword (temp);
    RoundKeys[i] = RoundKeys[i - Nk] ^ temp;
    }
}
```

密钥调度在主机端计算，因为它只占算法计算负载的一小部分，并且由于第一个 for 循环中的循环携带数据依赖（即，第 r 轮的轮密钥依赖于第 r - 1 轮的轮密钥），无法有效并行化。客户端接口由 AESOpenCL 模板类封装，其中模板参数提供密钥长度和操作模式信息：

```
template<AESKeyLength KL, OperationMode M>
class AESOpenCL : public AESOpenCLBase {
public:
AESOpenCL(ArrayRef<const uint8_t> Key) : Context(Key) {}
void encrypt (ArrayRef<const uint8_t> In,
    ArrayRef<uint8_t> Out) {
    Context.encrypt (*this, In, Out);
}
void decrypt (ArrayRef<const uint8_t> In,
    ArrayRef<uint8_t> Out) {
    Context.decrypt(*this, In, Out);
}

private:
    AESOpenCLContext<KL, M> Context;
};
```

该类基本上充当 AESOpenCLContext 和 AESOpenCLBase 实例的包装器。特别是，encrypt 和 decrypt 函数可以使用从 AESOpenCLBase 继承的 OpenCL 上下文，并调用其 encrypt 和 decrypt 方法，传递对自身的引用，因为该类继承自 AESOpenCLBase。

### 13.4.5 汇总所有内容

我们现在可以按如下方式提供应用程序的 main 函数：

```cpp
int main(int argc, char *argv[]) {
    uint8_t key[16] = {0x2b,0x7e,0x15,0x16,0x16,0x28,0xae,0xd2,
        0xa6,0xab,0xf7,0x15,0x88,0x09,0x09,0xcf,0x4f,
        0x3c};
    uint8_t buf[112] = {0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
        0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
        0x00, 0x00, 0x00, 0x32,0x43, 0xf6, 0xa6, 0xa8, 0x88, 0x5a,
        0x30, 0x8d, 0x31, 0x31, 0x98, 0x98, 0xa2, 0xe0, 0x37,
        0x07, 0x34, 0x31, 0x31, 0xf6, 0xa6, 0xa8, 0x88, 0x5a,
        0x07, 0x34, 0x32, 0x43, 0xf6, 0xa6, 0xa8, 0x88, 0x5a,
        0x30, 0x8d, 0x32, 0x43, 0xf6, 0xa6, 0xa8, 0x88, 0x5a,
        0x07, 0x34, 0x32, 0x43, 0xf6, 0xa6, 0xa8, 0x88, 0x5a,
        0x30, 0x8d, 0x32, 0x43, 0xf6, 0xa6, 0xa8, 0x88, 0x5a,
        0x07, 0x34, 0x32, 0x43, 0xf6, 0xa6, 0xa8, 0x88, 0x5a,
        0x30, 0x8d, 0x32, 0x43, 0xf6, 0xa6, 0xa8, 0x88, 0x5a,
        0x07, 0x34, 0x32, 0x43, 0xf6, 0xa6, 0xa8, 0x88, 0x5a,
        0x30, 0x8d, 0x32, 0x43, 0xf6, 0xa6, 0xa8, 0x88, 0x5a,
        0x07, 0x34};
try {
    AESOpenCL<AES_128, OM_CTR> Cipher(key);
    ArrayRef<const uint8_t> In(buf, 112);
    ArrayRef<uint8_t> Out(buf, 112);
}
```





```cpp
std::cout << "Input: " << In << std::endl;
Cipher.encrypt(In, Out);
std::cout << "Encryption output: " << Out << std::endl;
Cipher.decrypt(In, Out);
std::cout << "Decryption output: " << Out << std::endl;
} catch (cl::Error error) {
std::cout << "Error: " << error.what();
std::cout << "(" << error.err() << ")" << std::endl;
}
return 0;
}
```

主函数对一个最初位于 buf 中的明文进行加密，并将密文保存在同一内存区域（因此 In 和 Out 被设置为指向同一地址 buf），接着对新加密的密文进行解密。无需交换 In 和 Out，因为它们指向同一内存区域，唯一的区别是 In 必须用作输入，因为它被标记为常量。
错误处理策略与第 13.3.3 节中应用的策略相同。

## 13.5 实现

```cpp
//aes_opencl.cpp
#include "aes_opencl.h"
#include <cassert>
#include <cstring>
#include <fstream>
#include <iostream>
#include <iterator>
#include <vector>

using namespace AES;

const uint8_t AES::SBox[256] = {
0x63, 0x7C, 0x77, 0x7B, 0xF2, 0x6B, 0x6F, 0xC5,
0x30, 0x01, 0x67, 0x2B, 0xFE, 0xD7, 0xAB, 0x76,
0xCA, 0x82, 0xC9, 0x7D, 0xFA, 0x59, 0x47, 0xF0,
0xAD, 0xD4, 0xA2, 0xAF, 0x9C, 0xA4, 0x72, 0xC0,
0xB7, 0xFD, 0x93, 0x26, 0x36, 0x3C, 0x3F, 0xF7,
0x34, 0xA5, 0xE5, 0xF1, 0x71, 0xD8, 0x31, 0x15,
0x04, 0xC7, 0x23, 0xC3, 0x18, 0x96, 0x05, 0x9A,
0x07, 0x12, 0x80, 0xE2, 0xEB, 0x27, 0xB2, 0x75,
0x09, 0x83, 0x2C, 0x1A, 0x1B, 0x6E, 0x5A, 0xA0,
0x52, 0x3B, 0xD6, 0xB3, 0x29, 0xE3, 0x2F, 0x84,
0x53, 0xD1, 0x00, 0xED, 0x20, 0xFC, 0xB1, 0x5B,
0x6A, 0xCB, 0xBE, 0x39, 0x4A, 0x4C, 0x58, 0xCF,
0xD0, 0xEF, 0xAA, 0xFB, 0x43, 0x4D, 0x33, 0x85,
0x45, 0xF9, 0x02, 0x7F, 0x50, 0x3C, 0x9F, 0xA8,
0x51, 0xA3, 0x40, 0x8F, 0x92, 0x9D, 0x38, 0xF5,
0xBC, 0xB6, 0xDA, 0x21, 0x10, 0xFF, 0xF3, 0xD2,
0xCD, 0x0C, 0x13, 0xEC, 0x5F, 0x97, 0x44, 0x17,
0xC4, 0xA7, 0x7E, 0x3D, 0x64, 0x5D, 0x19, 0x73,
0x60, 0x81, 0x4F, 0xDC, 0x22, 0x2A, 0x90, 0x88,
0x46, 0xEE, 0xB8, 0x14, 0xDE, 0x5E, 0x0B, 0xDB,
0xE0, 0x32, 0x3A, 0x0A, 0x49, 0x06, 0x24, 0x5C,
0xC2, 0xD3, 0xAC, 0x62, 0x91, 0x95, 0xE4, 0x79,
0xE7, 0xC8, 0x37, 0x6D, 0x8D, 0xD5, 0x4E, 0xA9,
0x6C, 0x56, 0xF4, 0xEA, 0x65, 0x7A, 0xAE, 0x08,
0xBA, 0x78, 0x25, 0x2E, 0x1C, 0xA6, 0xB4, 0xC6,
0xE8, 0xDD, 0x74, 0x1F, 0x4B, 0xBD, 0x8B, 0x8A,
0x70, 0x3E, 0xB5, 0x66, 0x48, 0x03, 0xF6, 0x0E,
0x61, 0x35, 0x57, 0xB9, 0x86, 0xC1, 0x1D, 0x9E,
0xE1, 0xF8, 0x98, 0x11, 0x69, 0xD9, 0x8E, 0x94,
0x9B, 0x1E, 0x87, 0xE9, 0xCE, 0x55, 0x28, 0xDF,
0x8C, 0xA1, 0x89, 0x0D, 0xBF, 0xE6, 0x42, 0x68,
0x41, 0x99, 0x2D, 0x0F, 0xB0, 0x54, 0xBB, 0x16
};

const uint32_t AES::Rcon[10] = {
0x00000001, 0x00000002, 0x00000004, 0x00000008,
0x00000010, 0x00000020, 0x00000040, 0x00000080,
0x0000001B, 0x00000036
};
void AES::OpenCLBase::initDevice() {
std::vector<cl::Platform> platforms;
cl::Platform::get(&platforms);

assert(!platforms.empty());

std::vector<cl::Device> devices;
platforms.back().getDevices(CL_DEVICE_TYPE_ALL,
&devices);
assert(!devices.empty());

Ctx = cl::Context(devices);
Dev = devices.front();
Queue = cl::CommandQueue(Ctx, Dev);

std::ifstream in("aes_kernel.cl");
std::istreambuf_iterator<char> it(in);
std::string src(it, std::istreambuf_iterator<char>());

Prog = cl::Program(Ctx, src, true);
}

void ABSOpenCLModeTraits<OM_CTR>::encrypt(AESOpenCLBase &OpenCLCtx,
ArrayRef<const uint8_t> In,
ArrayRef<const uint8_t> Out,
ArrayRef<const uint8_t> RoundKeys) {
/* In CTR mode, both 'In' and 'Out' contain
the IV in the first 16 bytes. */
unsigned NBlocks = In.size() / BlockSize - 1;
assert(NBlocks > 0);

cl::Context &Ctx = OpenCLCtx.Ctx;
cl::Program &Prog = OpenCLCtx.Prog;
cl::CommandQueue &Queue = OpenCLCtx.Queue;

cl::Buffer Buf(Ctx, CL_MEM_READ_WRITE | CL_MEM_
In.sizeInBytes(), In.ptr());
cl::Buffer KeyBuf(Ctx, CL_MEM_READ_ONLY | CL_MEM_
RoundKeys.sizeInBytes(), RoundKeys.ptr());

cl_uint NR = RoundKeys.size() / 4 - 1;

cl::Kernel K(Prog, "aes_ctr_mode");
K.setArg<cl::Buffer>(0, Buf);
K.setArg<cl::Buffer>(1, KeyBuf);
K.setArg<cl::int>(2, NR);

cl::NDRange GR(NBlocks);
Queue.enqueueNDRangeKernel(K, cl::NullRange,
GR),
Queue.enqueueReadBuffer(Buf, CL_TRUE, 0,
Out.sizeInBytes(), Out.ptr());
Queue.finish();
}
int main(int argc, char *argv[]) {
uint8_t key[16] = {0x2b, 0x7e, 0x15, 0x16, 0x28,
0xae, 0xd2, 0xa6, 0xab,
0xab, 0xf7, 0x15, 0x88, 0x09, 0xcf,
0x4f, 0x3c};
uint8_t buf[112] = {0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
0x32, 0x43, 0xf6, 0xa8, 0x88, 0x55,
0x30, 0x8d,
0x31, 0x31, 0x31, 0x98, 0xa2, 0x2e, 0x37,
0x07, 0x34,
0x31, 0x31, 0x31, 0x98, 0xa2, 0x2e, 0x37,
0x07, 0x34,
0x32, 0x43, 0xf6, 0xa8, 0x88, 0x55,
0x30, 0x8d,
0x32, 0x43, 0xf6, 0xa8, 0x88, 0x55,
0x30, 0x8d,
0x31, 0x31, 0x31, 0x98, 0xa2, 0x2e, 0x37,
0x07, 0x34,
0x31, 0x31, 0x31, 0x98, 0xa2, 0x2e, 0x37,
0x07, 0x34,
0x32, 0x43, 0xf6, 0xa8, 0x88, 0x55,
0x30, 0x8d,
try {
AESOpenCL<AES_128, OM_CTR> Cipher(key);
ArrayRef<const uint8_t> In(buf, 112);
ArrayRef<uint8_t> Out(buf, 112);
std::cout << "Input: " << In << "\n";
Cipher.encrypt(In, Out);
std::cout << "Encryption output: " << Out
<< "\n";
Cipher.decrypt(In, Out);
std::cout << "Decryption output: " << Out
<< "\n";
} catch (cl::Error error) {
std::cout << "Error: " << error.what();
std::cout << "(" << error.err() << ")" <<
std::endl;
}
return 0;
}
//aes_opencl.h
#ifndef AES_OPENCL_H
#define AES_OPENCL_H
#define __CL_ENABLE_EXCEPTIONS
#include <CL/cl.hpp>
#include <cstdint>
#include <iostream>
#include <iomanip>
#include <ostream>
template<typename ElemTy>
class ArrayRef {
public:
typedef ElemTy *iterator;
public:
ArrayRef(ElemTy *ptr, size_t len) :
Ptr(ptr), Length(len) {}
template<size_t N>
ArrayRef(ElemTy (&arr)[N]) : Ptr(arr),
Length(N) {}
ArrayRef &operator = (const ArrayRef &A) {
Ptr = A.Ptr;
Length = A.Length;
return *this;
}


iterator begin() const {return Ptr;}
iterator end() const {return Ptr + Length;}

Elem& operator[](size_t I) const {return
Ptr[I];}
ElemTy *data() const {return Ptr;}
size_t size() const {return Length;}

size_t sizeInBytes() const {return Length *
sizeof( ElemTy );}
void *ptr() const {return (void*)Ptr;}
private:
ElemTy *Ptr;
size_t Length;
};

template<typename ElemTy>
struct ValuePrintTraits {
static void print(std::ostream &OS, const
ElemTy &V);

template<typename ElemTy>
struct ValuePrintTraits<const ElemTy> {
static void print(std::ostream &OS, const ElemTy &V) {
ValuePrintTraits<ElemTy>::print(OS, V);
}
}

template<>
struct ValuePrintTraits<uint32_t> {
static void print(std::ostream &OS,
uint32_t V) {
V = ((uint8_t)(V) << 24) |
((uint8_t)(V >> 8) << 16) |
((uint8_t)(V >> 16) << 8) |
OS << std::setw(8) << std::setfill('0') <<
std::hex << V;
}
template<>
struct ValuePrintTraits<uint8_t> {
static void print(std::ostream &OS, uint8_t V)
{
    OS << std::setw(2) << std::setfill('0');
    OS << std::hex << (uint16_t)V;
}
template<typename ElemTy>
std::ostream &operator<<(std::ostream &OS,
    ArrayRef<ElemTy> A) {
    for (auto I = A.begin(), E = A.end(); I != E; ++I)
        ValuePrintTraits<ElemTy>::print(OS, *I);
    return OS;
}

enum OperationMode {
    OM_ECB,
    OM_CBC,
    OM_CTR,
    OM_AES_GCM
};

namespace AES {
    extern const uint8_t SBox[256];
    extern const uint32_t Rcon[10];

    /* TBox and/or reverse TBox should be added here
    (e.g. key schedule computation for decryption
    on ECB or CBC modes). */

    const unsigned BlockSize = 16;
    enum AESKeyLength {AES_128, AES_192, AES_256};
    template<AESKeyLength KL>
    struct AESParams;

    template<> struct AESParams<AES_128> {
        static const unsigned Rounds = 10;
        static const unsigned RoundKeysWords = 44;
    };

    template<> struct AESParams<AES_192> {
        static const unsigned Rounds = 12;
```




252. static const unsigned RoundKeysWords = 52;
253. });
254.
255. template<> struct AESParams<AES_256> {
256. static const unsigned Rounds = 14;
257. static const unsigned RoundKeysWords = 60;
258. });
259.
260. uint32_t rotrb(uint32_t v) {
261. return ((v & 0xFF) << 24) | (v >> 8);
262. }
263.
264. uint32_t rotl(uint32_t v, uint32_t k) {
265. uint32_t mask = (1 << k) - 1;
266. return ((v & mask) << (32 - k)) | (v >> k);
267. }
268.
269. uint32_t subword(uint32_t v) {
270. uint32_t b[4] = {
271. SBox[(v >> 24) & 0xFF],
272. SBox[(v >> 16) & 0xFF],
273. SBox[(v >> 8) & 0xFF],
274. SBox[(v) & 0xFF],
275. };
276. return (b[0] << 24) | (b[1] << 16) | (b[2] << 8) | b[3];
277.
278. class AESOpenCLBase {
279. public:
280. AESOpenCLBase() {
281. initDevice();
282. }
283. private:
284. void initDevice();
285.
286. cl::Context Ctx;
287. cl::Program Prog;
288. cl::Device Dev;
289. cl::CommandQueue Queue;
290.
291. template<OperationMode M> friend class
292. AESOpenCLModeTraits;
293. template<OperationMode M>

295. class AESOpenCLModeTraits {
296.     public:
297.         static void encrypt (AESOpenCLBase &openCLCtx,
298.             ArrayRef<const uint8_t> In,
299.             ArrayRef<uint8_t> Out,
300.             ArrayRef<const uint32_t>
301.             RoundKeys);
302.         static void decrypt (AESOpenCLBase &openCLCtx,
303.             ArrayRef<const uint8_t> In,
304.             ArrayRef<uint8_t> Out,
305.             ArrayRef<const uint32_t>
306.             RoundKeys);
307. };
308.
309. template<>
310. class AESOpenCLModeTraits<OM_CTR> {
311.     public:
312.         static void encrypt (AESOpenCLBase &openCLCtx,
313.             ArrayRef<const uint8_t> In,
314.             ArrayRef<uint8_t> Out,
315.             ArrayRef<const uint32_t>
316.             RoundKeys);
317.         static void decrypt (AESOpenCLBase &openCLCtx,
318.             ArrayRef<const uint8_t> In,
319.             ArrayRef<uint8_t> Out,
320.             ArrayRef<const uint32_t>
321.             RoundKeys);
322. };
323.
324. template<AESKeyLength KL, OperationMode M>
325. class AESOpenCLContext {
326.     public:
327.         AESOpenCLContext (ArrayRef<const uint8_t> Key);
328.
329.         void encrypt (AESOpenCLBase &openCLCtx,
330.             ArrayRef<const uint8_t> In,
331.             ArrayRef<uint8_t> Out);
332.         void decrypt (AESOpenCLBase &openCLCtx,
333.             ArrayRef<const uint8_t> In,
334.             ArrayRef<uint8_t> Out);
335. };
336. template<AESKeyLength KL>
337. class AESOpenCLContext<KL, OM_CTR> {

336. public:
337.     AESOpenCLContext(ArrayRef<const uint8_t> Key) {
338.         computeKeySchedule(Key);
339.     }
340.
341.     void encrypt(AESOpenCLBase &OpenCLCtx,
342.                  ArrayRef<const uint8_t> In,
343.                  ArrayRef<uint8_t> Out) {
344.         AESOpenCLModeTraits<OM_CTR>::encrypt(OpenCLCtx, In,
345.                                     Out, RoundKeys);
346.     }
347.
348.     void decrypt(AESOpenCLBase &OpenCLCtx,
349.                  ArrayRef<const uint8_t> In,
350.                  ArrayRef<uint8_t> Out) {
351.         AESOpenCLModeTraits<OM_CTR>::decrypt(OpenCLCtx, In,
352.                                     Out, RoundKeys);
353.     }
354.
355.     private:
356.         void computeKeySchedule(ArrayRef<const uint8_t> Key) {
357.             unsigned Nk = Key.sizeInBytes() / 4;
358.             std::memcpy(RoundKeys, Key.ptr(), Key.sizeInBytes());
359.
360.             for (unsigned i = Nk; i != AESParams<KL>::RoundKeysWords; ++i) {
361.                 uint32_t temp = RoundKeys[i - 1];
362.                 if (i % Nk == 0)
363.                     temp = subword(rotrb(temp)) ^ Rcon[i/Nk - 1];
364.                 else if (Nk > 6 && i % Nk == 4)
365.                     temp = subword(temp);
366.                 RoundKeys[i] = RoundKeys[i - Nk] ^ temp;
367.             }
368.         }
369.
370.         private:
371.         uint32_t RoundKeys[AESParams<KL>::RoundKeysWords];
372.     };
373.
374.     template<AESKeyLength KL, OperationMode M>
375. class AESOpenCL : public AESOpenCLBase {
376. public:
377. AESOpenCL(ArrayRef<const uint8_t> Key) :
378. Context(Key) {}

```cpp
void encrypt(ArrayRef<const uint8_t> In,
    ArrayRef<uint8_t> Out) {
    Context.encrypt(*this, In, Out);
}
void decrypt(ArrayRef<const uint8_t> In,
    ArrayRef<uint8_t> Out) {
    Context.decrypt(*this, In, Out);
}
private:
    AESOpenCLContext<KL, M> Context;
};
#endif // end aes_opencl.h
//aes_kernel.cl
#include "aes_kernel_constants.h"
uint get_uint_g(global uchar *in) {
    return ((uint)in[0]) |
        ((uint)in[1] << 8) |
        ((uint)in[2] << 16) |
        ((uint)in[3] << 24);
}
uint get_uint(uchar *in) {
    return ((uint)in[0]) |
        ((uint)in[1] << 8) |
        ((uint)in[2] << 16) |
        ((uint)in[3] << 24);
}
void put_uint(uint v, uchar *out) {
    out[0] = (uchar) (v);
    out[1] = (uchar) (v >> 8);
    out[2] = (uchar) (v >> 16);
    out[3] = (uchar) (v >> 24);
}
uint get_ulong(global uchar *in) {
    return (ulong)get_uint_g(in) |
        ((ulong)get_uint_g(in + 4) << 32);
}
void put_ulong(ulong v, uchar *out) {
put_uint((uint)v, out);
put_uint((uint)(v >> 32), out + 4);
}
void aes_encrypt(uchar *in, uchar *out, local uint *RK, int nrounds,
    local uchar *FSb, local uint *FT0,
    local uint *FT1, local uint *FT2, local uint *FT3) {
    uint X0, X1, X2, X3, Y0, Y1, Y2, Y3;

    X0 = get_uint(in + 0) ^ *RK++;
    X1 = get_uint(in + 4) ^ *RK++;
    X2 = get_uint(in + 8) ^ *RK++;
    X3 = get_uint(in + 12) ^ *RK++;

    for(int i = (nrounds >> 1) - 1; i > 0; --i) {
        AES_FROUND(Y0, Y1, Y2, Y3, X0, X1, X2, X3);
        AES_FROUND(X0, X1, X2, X3, Y0, Y1, Y2, Y3);
    }
    AES_FROUND(Y0, Y1, Y2, Y3, X0, X1, X2, X3);
    AES_SLIM_FROUND(X0, X1, X2, X3, Y0, Y1, Y2, Y3);

    put_uint(X0, out + 0);
    put_uint(X1, out + 4);
    put_uint(X2, out + 8);
    put_uint(X3, out + 12);
}

kernel void aes_ctr_mode(global uchar *buffer,
    global const uchar *round_keys,
    int nrounds) {
    local uchar FSb[256];
    local uint FT0[256], FT1[256], FT2[256], FT3[256];
    local uint RK[60];

    if (get_local_id(0) == 0) {
        for (int i = 0; i != 256; ++i) {
            FSb[i] = glob_FSb[i];
            FT0[i] = glob_FT0[i];
            FT1[i] = glob_FT1[i];
            FT2[i] = glob_FT2[i];
            FT3[i] = glob_FT3[i];
        }
    }
    int RKw = (nrounds + 1) << 2;
    for (int i = 0; i != RKw; ++i)
461.    RK[i] = round_keys[i];
462.    }
463.
464.    barrier(CLK_LOCAL_MEM_FENCE);
465.
466.    ulong nonce_lo = get_ulong(buffer);
467.    ulong nonce_hi = get_ulong(buffer + 8);
468.
469.    ulong id = get_global_id(0);
470.

471.    if ((nonce_lo + id) < id)
472.    ++nonce_hi;

473.

474.    uchar counter[16];
475.    put_ulong(nonce_lo, counter);
476.    put_ulong(nonce_hi, counter + 8);

477.

478.    aes_encrypt(counter, counter, RK, nrounds,
479.    FSb, FT0, FT1, FT2, FT3);
480.

481.    global uchar *output = buffer + (id + 1) * 16;

482.

483.    for (int i = 0; i != 16; ++i)
484.    output[i] ^= counter[i];
485.    }
486.

487.    //aes_kernel_constants.h
488.    #ifndef AES_KERNEL_CONSTANTS_H
489.    #define AES_KERNEL_CONSTANTS_H
490.

491.    constant uchar glob_FSb[256] = {
492.    0x63, 0x7C, 0x77, 0x7B, 0xF2, 0x6B, 0x6F, 0xC5,
493.    0x30, 0x01, 0x67, 0x2B, 0xFE, 0xD7, 0xAB, 0x76,
494.    0xCA, 0x82, 0xC9, 0x7D, 0xFA, 0x59, 0x47, 0xF0,
495.    0xAD, 0xD4, 0xA2, 0xAF, 0x9C, 0xA4, 0x72, 0xC0,
496.    0xB7, 0xFD, 0x93, 0x26, 0x36, 0x3F, 0xF7, 0xCC,
497.    0x34, 0xA5, 0xE5, 0xF1, 0x71, 0xD8, 0x31, 0x15,
498.    0x04, 0xC7, 0x23, 0xC3, 0x18, 0x96, 0x05, 0x9A,
499.    0x07, 0x12, 0x80, 0xE2, 0xEB, 0x27, 0xB2, 0x75,
500.    0x09, 0x83, 0x2C, 0x1A, 0x1B, 0x6E, 0x5A, 0xA0,
501.    0x52, 0x3B, 0xD6, 0xB3, 0x29, 0xE3, 0x2F, 0x84,
502.    0x53, 0xD1, 0x00, 0xED, 0x20, 0xFC, 0xB1, 0x5B,
503.    0x6A, 0xCB, 0xBE, 0x39, 0x4A, 0x4C, 0x58, 0xCF,
504.    0xD0, 0xEF, 0xAA, 0xFB, 0x43, 0x4D, 0x33, 0x85,
505.    0x45, 0xF9, 0x02, 0x7F, 0x50, 0x3C, 0x9F, 0xA8,

```
506. 0x51, 0xA3, 0x40, 0x8F, 0x92, 0x9D, 0x38, 0xF5,
507. 0xBC, 0xB6, 0xDA, 0x21, 0x10, 0xFF, 0xF3, 0xD2,
508. 0xCD, 0x0C, 0x13, 0xEC, 0x5F, 0x97, 0x44, 0x17,
509. 0xC4, 0xA7, 0x7E, 0x3D, 0x64, 0x5D, 0x19, 0x73,
510. 0x60, 0x81, 0x4F, 0xDC, 0x22, 0x2A, 0x90, 0x88,
511. 0x46, 0xEE, 0xB8, 0x14, 0xDE, 0x5E, 0x0B, 0xDB,
512. 0xE0, 0x32, 0x3A, 0x0A, 0x49, 0x06, 0x24, 0x5C,
513. 0xC2, 0xD3, 0xAC, 0x62, 0x91, 0x95, 0xE4, 0x79,
514. 0xE7, 0xC8, 0x37, 0x6D, 0x8D, 0xD5, 0x4E, 0xA9,
515. 0x6C, 0x56, 0xF4, 0xEA, 0x65, 0x7A, 0xAE, 0x08,
516. 0xBA, 0x78, 0x25, 0x2E, 0x1C, 0xA6, 0xB4, 0xC6,
517. 0xE8, 0xDD, 0x74, 0x1F, 0x4B, 0xBD, 0x8B, 0x8A,
518. 0x70, 0x3E, 0xB5, 0x66, 0x48, 0x03, 0xF6, 0x0E,
519. 0x61, 0x35, 0x57, 0xB9, 0x86, 0xC1, 0x1D, 0x9E,
520. 0xE1, 0xF8, 0x98, 0x11, 0x69, 0xD9, 0x8E, 0x94,
521. 0x9B, 0x1E, 0x87, 0xE9, 0xCE, 0x55, 0x28, 0xDF,
522. 0x8C, 0xA1, 0x89, 0x0D, 0xBF, 0xE6, 0x42, 0x68,
523. 0x41, 0x99, 0x2D, 0x0F, 0xB0, 0x54, 0xBB, 0x16
524. };
525. #define FT \
526. V(A5, 63, 63, C6) , V(84, 7C, 7C, F8) , V(99, 77, 77, EE) ,
527. V(7D, 7B, 7B, F6) , \
528. V(0D, F2, F2, FF), V(BD, 6B, 6B, D6) , V(B1, 6F, 6F, DE) ,
529. V(54, C5, C5, 91) , \
530. V(50, 30, 30, 60) , V(03, 01, 01, 02) , V(A9, 67, 67, CE) ,
531. V(7D, 2B, 2B, 56) , \
532. V(19, FE, FE, E7) , V(62, D7, D7, B5) , V(E6, AB, AB, 4D) ,
533. V(9A, 76, 76, EC) , \
534. V(45, CA, CA, 8F) , V(9D, 82, 82, 1F) , V(40, C9, C9, 89) ,
535. V(87, 7D, 7D, FA) , \
536. V(15, FA, FA, EF) , V(EB, 59, 59, B2) , V(C9, 47, 47, 8E) ,
537. V(0B, F0, F0, FB) , \
538. V(EC, AD, AD, 41) , V(67, D4, D4, B3) , V(FD, A2, A2, 5F) ,
V(EA, AF, AF, 45) , \
V(B9, C9, C9, 70) , V(F7, A4, A4, 53) , V(96, 72, 72, E4) ,
V(5B, C0, C0, 9B) , \
V(C2, B7, B7, 75) , V(1C, FD, FD, E1) , V(AE, 93, 93, 3D) ,
V(6A, 26, 26, 4C) , \
V(5A, 36, 36, 6C) , V(41, 3F, 3F, 7E) , V(02, F7, F7, F5) ,
V(4F, CC, CC, 83) , \
V(5C, 34, 34, 68) , V(F4, A5, A5, 51) , V(34, E5, E5, D1) ,
V(08, F1, F1, F9) , \
V(93, 71, E1, 21), V(73, D8, D8, AB), V(53, 31, 31, 62),
V(3F, 15, 15, 2A), \
```
539. V(0C,04,04,08), V(52,C7,C7,95), V(65,23,23,46), V(5C,C3,C3,9D), \
540. V(28,18,18,30), V(A1,96,96,37), V(0F,05,05,0A), V(B5,95,9A,2F), \
541. V(09,07,07,0B), V(36,12,12,24), V(9B,80,80,1B), V(3D,E2,E2,DF), \
542. V(26,EB,EB,CD), V(69,27,27,4E), V(CD,B2,B2,7F), V(9F,75,75,EA), \
543. V(1B,09,09,12), V(9E,83,83,1D), V(74,2C,2C,58), V(2E,1A,1A,34), \
544. V(2D,1B,1B,36), V(B2,6E,6E,DC), V(EE,5A,5A,B4), V(FB,A0,A0,5B), \
545. V(B6,52,52,A4), V(4D,3B,3B,76), V(61,D6,D6,B7), V(CE,B3,B3,7D), \
546. V(7B,29,29,52), V(3E,E3,E3,DD), V(71,2F,2F,5E), V(97,84,84,13), \
547. V(55,53,53,A6), V(68,D1,D1,B9), V(00,00,00,00), V(2C,ED,ED,C1), \
548. V(60,20,20,40), V(1F,FC,FC,E3), V(C8,B1,B1,79), V(ED,5B,5B,B6), \
549. V(BA,6A,6A,D4), V(46,CB,CB,8D), V(D9,BE,BE,67), V(A4,39,39,72), \
550. V(DE,4A,4A,94), V(D4,4C,4C,98), V(E8,58,58,B0), V(4A,CF,CF,85), \
551. V(6B,D0,D0,BB), V(2A,EF,EF,C5), V(E5,AA,AA,4F), V(16,FB,FB,ED), \
552. V(C5,43,43,86), V(D7,4D,4D,9A), V(55,33,33,66), V(94,85,85,11), \
553. V(45,45,45,8A), V(10,F9,F9,E9), V(06,02,02,04), V(81,7F,7F,FE), \
554. V(F0,50,50,A0), V(44,3C,3C,78), V(BA,9F,9F,25), V(B3,A8,A8,4B), \
555. V(F3,51,51,A2), V(FE,A3,A3,5D), V(C0,40,40,80), V(8A,8F,8F,05), \
556. V(AD,92,92,3F), V(BC,9D,9D,21), V(48,38,38,70), V(04,F5,F5,F1), \
557. V(DF,BC,BC,63), V(C1,B6,B6,77), V(75,DA,DA,AF), V(63,21,21,42), \
558. V(30,10,10,20), V(1A,FF,FF,E5), V(0E,F3,F3,FD), V(6D,D2,D2,BF), \
559. V(4C,CD,CD,81), V(14,0C,0C,18), V(35,13,13,26), V(2F,EC,EC,C3), \
560. V(B1,5F,5F,BB), V(A2,97,97,35), V(CC,44,44,88), V(39,17,17,2E), \
561. V(57,C4,C4,93), V(F2,A7,A7,55), V(82,7E,7E,FC),
562. V(47,3D,3D,7A), \
563. V(A0,60,70,C0), V(98,81,81,19), V(D1,4F,4F,9E),
564. V(66,22,22,44), V(7E,2A,2A,54), V(AB,90,90,3B),
565. V(83,88,88,0B), \
566. V(79,DE,DB,A7), \
567. V(3B,E0,0B,DA), V(56,32,32,64), V(4E,3A,3A,74),
568. V(DB,49,49,92), V(0A,06,06,0C), V(6C,24,24,48),
569. V(5D,C2,C2,9F), V(6E,D3,D3,BD), V(EF,AC,AC,43),
570. V(A8,91,91,39), V(A4,95,95,31), V(37,E4,E4,D3),
571. V(32,E7,E7,D5), V(43,C8,C8,8B), V(59,37,37,6E),
572. V(8C,8D,8D,01), V(64,D5,D5,B1), V(D2,4E,4E,9C),
573. V(B4,6C,6C,D8), V(FA,56,56,AC), V(07,F4,F4,F3),
574. V(AF,65,65,CA), V(8E,7A,7A,F4), V(E9,AE,AE,47),
575. V(D5,BA,BA,6F), V(88,78,78,F0), V(6F,25,25,4A),
576. V(24,1C,1C,38), V(F1,A6,A6,57), V(C7,B4,B4,73),
577. V(23,E8,E8,CB), V(7C,DD,DD,A1), V(9C,74,74,E8),
578. V(DD,4B,4B,96), V(DC,BD,BD,61), V(86,8B,8B,0D),
579. V(90,70,70,E0), V(42,3E,3E,7C), V(C4,B5,B5,71),
580. V(D8,48,48,90), V(05,03,03,06), V(01,F6,F6,F7),
581. V(D0,B9,B9,69), \
582. V(91,86,86,17), V(58,C1,C1,99), V(27,1D,1D,3A),
       V(B9,9E,9E,27),
583. V(38,E1,E1,D9), V(13,F8,F8,E8), V(B3,98,98,2B),
V(33,11,11,22), \
584. V(BB,69,69,D2), V(70,D9,D9,A9), V(89,8E,8E,07),
V(A7,94,94,33), \
585. V(B6,9B,9B,2D), V(22,1E,1E,3C), V(92,87,87,15),
V(20,E9,E9,C9), \
586. V(49,CE,CE,87), V(FF,55,55,AA), V(78,28,28,50),
V(7A,DF,DF,A5), \
587. V(8F,8C,8C,03), V(F8,A1,A1,59), V(80,89,89,09),
V(17,0D,0D,1A), \
588. V(DA,BF,BF,65), V(31,E6,E6,D7), V(C6,42,42,84),
V(B8,68,68,D0), \
589. V(C3,41,41,82), V(B0,99,99,29), V(77,2D,2D,5A),
V(11,0F,0F,1E), \
590. V(CB,B0,B0,7B), V(FC,54,54,A8), V(D6,BB,BB,6D),
V(3A,16,16,2C)

#define V(a,b,c,d) 0x##a##b##d##c##d
constant uint glob_FT0[256] = {FT};
#undef V

#define V(a,b,c,d) 0x##b##b##c##d##a
constant uint glob_FT1[256] = {FT};
#undef V

#define V(a,b,c,d) 0x##c##c##d##a##b
constant uint glob_FT2[256] = {FT};
#undef V

#define V(a,b,c,d) 0x##d##d##a##b##c
constant uint glob_FT3[256] = {FT};
#undef V
#undef FT

#define AES_FROUND(X0,X1,X2,X3,X4,Y0,Y1,Y2,Y3) {
X0 = *RK++ ^ FT0[(Y0) & 0xFF] ^
FT1[(Y1 >> 8) & 0xFF] ^
FT2[(Y2 >> 16) & 0xFF] ^
FT3[(Y3 >> 24) & 0xFF];
X1 = *RK++ ^ FT0[(Y1) & 0xFF] ^
FT1[(Y2 >> 8) & 0xFF] ^
FT2[(Y3 >> 16) & 0xFF] ^
FT3[(Y0 >> 24) & 0xFF];
X2 = *RK++ ^ FT0[(Y2) & 0xFF] ^
FT1[(Y3 >> 8) & 0xFF] ^
FT2[(Y0 >> 16) & 0xFF] ^
FT3[(Y1 >> 24) & 0xFF];
X3 = *RK++ ^ FT0[(Y3) & 0xFF] ^
FT1[(Y0 >> 8) & 0xFF] ^
FT2[(Y1 >> 16) & 0xFF] ^
FT3[(Y2 >> 24) & 0xFF];
}
#define AES_SLIM_FROUND(X0,X1,X2,X3,Y0,Y1,Y2,Y3) {
X0 = *RK++ ^ ((uint) Fsb[(Y0) & 0xFF]) ^
((uint) Fsb[(Y1 >> 8) & 0xFF] << 8) ^
((uint) Fsb[(Y2 >> 16) & 0xFF] << 16) ^
((uint) Fsb[(Y3 >> 24) & 0xFF] << 24);
X1 = *RK++ ^ ((uint) Fsb[(Y1) & 0xFF]) ^
((uint) Fsb[(Y2 >> 8) & 0xFF] << 8) ^
((uint) Fsb[(Y3 >> 16) & 0xFF] << 16) ^
((uint) Fsb[(Y0 >> 24) & 0xFF] << 24);
X2 = *RK++ ^ ((uint) Fsb[(Y2) & 0xFF]) ^
((uint) Fsb[(Y3 >> 8) & 0xFF] << 8) ^
((uint) Fsb[(Y0 >> 16) & 0xFF] << 16) ^
((uint) Fsb[(Y1 >> 24) & 0xFF] << 24);
X3 = *RK++ ^ ((uint) Fsb[(Y3) & 0xFF]) ^
((uint) Fsb[(Y0 >> 8) & 0xFF] << 8) ^
((uint) Fsb[(Y1 >> 16) & 0xFF] << 16) ^
((uint) Fsb[(Y2 >> 24) & 0xFF] << 24);
}

#endif // end aes_kernel_constants.h
```

## 13.6 结语

在本章中，我们介绍了多核异构架构以及 OpenCL，即编程此类系统的行业标准。多核异构架构提供了大量的计算能力，可用于加密应用，例如卷加密和暴力破解。因此，我们提供了一个在 OpenCL 中实现加密原语的教程，以 AES 密码作为案例研究。我们提供了所需绑定和接口的紧凑高效的 C++ 实现，提供了一种不需要使用虚函数的实现架构，并利用特性作为提供代码特化的有效手段。最后，值得注意的是，有大量的科学文献


在GPGPU平台上对多种密码学原语进行优化。关于AES的近期工作包括[18]和[19]，但其他密码算法如DES [20]、KeeLoq [21]和Serpent [22]也已被研究。

## 参考文献

- 1. Khronos WG. OpenCL—异构系统并行编程的开放标准. 2011. 可在 http://www.khronos.org/opencl/ 获取.
- 2. nVidia Corp. GeForce GTX 260规格. 2013. 可在 http://www.geforce.com/hardware/desktop-gpus/geforce-gtx-260/specifications 获取.
- 3. nVidia Corp. Fermi架构白皮书. 2013. 可在 http://www.nvidia.com/content/PDF/fermi_white_papers/NVIDIA_Fermi_Compute_Architecture_Whitepaper.pdf 获取.
- 4. nVidia Corp. Kepler架构白皮书. 2013. 可在 http://www.nvidia.com/content/PDF/kepler/NVIDIA-Kepler-GK110-Architecture-Whitepaper.pdf 获取.
- 5. Advanced Micro Devices, Inc. R700系列指令集架构规格. 2013. 可在 http://developer.amd.com/wordpress/media/2012/10/R700-Family_Instruction_Set_Architecture.pdf 获取.
- 6. Advanced Micro Devices, Inc. R800 Evergreen系列指令集架构. 2013. 可在 http://developer.amd.com/wordpress/media/2012/10/AMD_Evergreen-Family_Instruction_Set_Architecture.pdf 获取.
- 7. Imagination Technologies有限公司. PowerVR图形. 2013. 可在 http://www.imgtec.com/powervr/powervr-graphics.asp 获取.
- 8. nVidia Corp. NVIDIA Tegra 4系列GPU架构，v1.0. 2013. 可在 http://www.nvidia.com/docs/IO/116757/Tegra_4_GPU_Whitepaper_FINALv2.pdf 获取.
- 9. IBM. Cell宽带引擎架构. 版本1.02. 2007. 可在 https://www-01.ibm.com/chips/techlib/techlib.nsf/products/Cell_Broadband_Engine 获取.
- 10. Intel. Intel Xeon Phi产品系列. 2013. 可在 http://www.intel.com/content/dam/www/public/us/en/documents/product-briefs/high-performance-xeon-phi-coprocessor-brief.pdf 获取.
- 11. R. Trogan. Parallella平台参考设计. 2013. 可在 http://www.adapteva.com/white-papers/parallella-platform-reference-design 获取.
- 12. J. Held 和 S. Koehl. 单芯片云计算机介绍. 2010. 可在 http://newsroom.intel.com/servlets/jiveServlet/previewBody/10988-102-1-1165/Intel_SCC_whitepaper_4302010.pdf 获取.
- 13. J. Rijmen 和 V. Daemen. Rijndael的设计：AES—高级加密标准. Berlin: Springer, 2002.
- 14. 美国国家标准与技术研究院. NIST特刊800-38A—分组密码运算模式推荐：方法与技术. 2001. 可在 http://csrc.nist.gov/publications/nistpubs/800-38a/sp800-38a.pdf 获取.
- 15. M. Bellare, A. Desai, E. Jokipii, 和 P. Rogaway. 对称加密的具体安全处理. 在第38届计算机科学基础年度研讨会，FOCS ’97，佛罗里达州迈阿密海滩，1997年10月19–22日.
- 16. H. Lipmaa, P. Rogaway, 和 D. Wagner. CTR模式加密. 在第一届NIST运算模式研讨会，2000.
- 17. N. Modadugu 和 E. Rescorla. 用于TLS和DTLS的AES计数器模式密码套件. 在Internet-Draft draft-ietf-tls-ctr-01. 互联网工程任务组(IETF)，2006.
- 18. Q. Li, C. Zhong, K. Zhao, X. Mei, 和 X. Chu. GPU上AES加密的实现与分析. 在第14届IEEE高性能计算与通信国际会议和第9届IEEE嵌入式软件与系统国际会议，HPCC ICESS 2012，英国利物浦，2012年6月25–27日.
- 19. G. Agosta, A. Barenghi, A. Di Biagio, 和 G. Pelosi. 使用CUDA框架为图形硬件设计并行AES. 在第23届IEEE并行与分布处理国际研讨会，IPDPS 2009，意大利罗马，2009年5月23–29日.
- 20. G. Agosta, A. Barenghi, F. De Santis, 和 G. Pelosi. 使用CUDA创纪录的DES软件实现. 在第七届信息技术：新一代国际会议，ITNG 2010，内华达州拉斯维加斯，2010年4月12–14日.
- 21. G. Agosta, A. Barenghi, 和 G. Pelosi. 在GPGPU中利用位级并行性：KeeLoq穷举搜索攻击案例研究. 在ARCS研讨会，德国慕尼黑，2012年2月28日–3月2日.
- 22. G. Agosta, A. Barenghi, F. De Santis, A. Di Biagio, 和 G. Pelosi. 通过GPGPU加速实现快速磁盘加密. 在并行与分布式计算、应用与技术国际会议，PDCAT 2009，日本东广岛，2009年12月8–11日.
- 23. Advanced Micro Devices, Inc. APP平台OpenCL编程指南. 2013. 可在 http://developer.amd.com/wordpress/media/2012/10/AMD-Accelerated_Parallel_Processing_OpenCL_Programming_Guide.pdf 获取.

# 14

## 数据流中快速哈希的方法与算法

MARAT ZHANIKEEV

## 目录

- 关键词 300
- 14.1 引言与实际情况 300
- 14.2 术语 303
- 14.3 数据流问题 304
- 14.3.1 相关信息论与公式 304
- 14.3.2 实际应用与设计 306
- 14.3.3 当前研究课题 307
- 14.4 简单32位快速哈希 308
- 14.4.1 哈希与布隆过滤基础 309
- 14.4.2 传统哈希方法 310
- 14.4.3 通过位操作进行哈希 311
- 14.4.4 哈希函数质量评估 312
- 14.4.5 快速哈希示例设计 313
- 14.5 实际数据流 315
- 14.5.1 实际中的分布 316
- 14.5.2 布隆过滤器：存储、查找与效率 317
- 14.5.3 针对数据流的非传统布隆过滤器设计 319
- 14.5.4 实际数据流目标 320
- 14.5.5 高复杂度数据流目标 323
- 14.6 实际快速哈希与布隆过滤 324
- 14.6.1 任意位长度哈希 324
- 14.6.2 任意长度布隆过滤器 324
- 14.6.3 硬件实现 325
- 14.7 实际示例：高速数据包流量处理器 325
- 14.7.1 示例数据流目标 325
- 14.7.2 哈希与数据结构设计 326
- 14.8 总结 329
- 参考文献 330

## 关键词

- 布隆过滤器
- 数据流
- 高效布隆过滤
- 快速哈希
- 哈希函数
- 高速数据流
- 数据包流量
- 实际效率
- 空间效率
- 统计草图
- 流算法

## 14.1 引言与实际情况

本章存在于三个独立（虽然有些相关）主题所构成的空间中：哈希、布隆过滤器和数据流。最后一个术语在文献中尚未完全确立，它是相对较近期——在过去十年左右——创建的，这就是为什么它在文献中出现于各种代号下，其中一些是流算法、数据流和数据流。本章标题清楚地表明，作者偏好使用“数据流”这一术语。前两个主题广为人知，并在实践和理论中存在多年。

虽然以一个图表开始新章节有些不寻常，但图14.1可以通过明确界定范围而有所帮助。金字塔底部是哈希技术。存在多种哈希函数类别——将在后面简要讨论，而快速哈希是本章所追求的特定类型。哈希有许多应用，其中其作为布隆过滤器一部分的用法将被详细考虑。最后，在金字塔顶部，数据流是同时使用

![](img/648975ece79a6ebc960543c56941acb9_322_0.png)

图14.1 本章所涵盖的技术阶梯。

哈希技术以及专门的布隆过滤器，作为实际数据流应用的一部分。

本章提出的两个主要目标如下：

**目标1：** 快速哈希。如何使用尽可能少的CPU周期来计算任意长度数据的哈希函数。

**目标2：** 高效查找。如何在任意大小和复杂度的结构中以最高可实现效率查找项目。

这些目标不一定相互补充。事实上，在某些情况下它们可能相互冲突。例如，更快的哈希函数可能较差，并且平均导致更多的键冲突。此类冲突必须由查找算法解决，该算法应设计为允许在相同哈希键下存在多条记录。不使用冲突解决的替代方案是一种糟糕的设计，因为它直接导致宝贵信息的丢失。

数据流作为一个主题在研究界出现得相对较近。主要根本原因是处理大量数据的方式发生了根本性变化。处理大数据（大数据可能是更好的术语）的传统方式——至今仍在许多地方使用——是将数据存储在数据库中，稍后进行分析，后者通常称为离线[4]。随着大数据问题——即必须处理极大数据量的问题——开始在许多领域出现，将数据存储在任何类型的数据库中变得困难，在某些情况下甚至不可能。具体来说，如果大数据的到达速率超过处理能力，那么存储大数据就没有意义，从逻辑上讲。





因此，数据流问题是指从输入原始数据流中提取所有必要信息而无需存储它的过程。从该陈述中得出的第一个显而易见的逻辑结果是，此类处理必须实时进行。考虑到这一主要设计特点，对*快速哈希*和*高效查找*的需求不言而喻。

数据流有很长一系列实际目标。一些常见的目标包括

- 计算到达流中所有值的中位数
- 统计所有不同项目的数量
- 检测值的最长递增或递减序列

显而易见，上述列表中的前两个目标，如果没有特定条件，无需任何特殊算法即可轻松实现。例如，计算*平均值*很容易——只需将所有值相加，然后除以值的总数。统计不同项目的数量也是如此。这个看似微小的细节构成了数据流复杂性的大部分。

综上所述，以下是数据流的难点所在：

- 存储当前状态的空间有限；否则，我们将回归传统的面向数据库的设计。
- 数据必须按照其自然到达顺序访问，这是实时过程的显而易见的副作用——同样，这与可以访问数据库中任何记录的数据库支持型进程有重大不同。
- 每单位处理成本有上限，如果违反，将打破数据流算法的连续性（可以说，缓冲可以帮助平滑到达速率的暂时尖峰）。

请注意，上述所有主题在信息论中都有深厚根基。关于该主题有大量文献，本文作者可以推荐一本最近出版的书籍 [2]，其中讨论了哈希和布隆的现代方法（*布隆*指“使用布隆过滤器”）。还有一本专门关于哈希的近期著作 [3]，它对布隆过滤器提供了更多细节，布隆过滤器是哈希函数最流行的最终用途之一。据本文作者所知，目前尚无关于数据流的书籍，因为该主题相对较新，早期出版物可追溯至2004年左右。

关于本章中所有三个主要主题所基于的信息论背景，建议读者参考上述书籍以及本章中逐步介绍的大量文献。

本章本身将尽量减少数学内容，而是专注于实用的方法和算法。这里的“实用”部分是指对某些方法的C/C++实现。本章结构如下。第14.2节建立基本术语。第14.3节详细介绍数据流问题。第14.4节讨论简单的32位哈希方法。第14.5节和第14.6节分别讨论实用数据流和快速哈希，第14.7节介绍数据流的一个具体实用应用——从数据包流量中提取多对多通信模式。第14.8节总结本章。

请注意，本章讨论的C/C++源代码可在 [43] 公开获取。

## 14.2 术语

如前所述，数据流、数据流处理和流式算法这些术语都指同一类方法。

*布隆过滤器或布隆结构*是指内存中存储过滤器当前状态的空间，通常以位字符串的形式存在。然而，布隆过滤器本身不仅包含其数据，还包括用于创建和维护状态的方法。

*双向链表（DLL）*也是一种结构。然而，DLL可以说是专用于C/C++的。这并非100%正确——实际上，即使是本文作者也能在PHP或JavaScript等其他编程语言中使用DLL——但C/C++程序能从DLL中获益最多，因为C/C++中指针的性质与其他任何编程语言不同。DLL是指一种内存结构（C/C++中的struct），作为传统列表（如向量、栈等）的替代方案。在DLL中，每个项目/元素通过原始C/C++指针与其邻居链接，从而形成一个可以双向遍历的链。DLL将在本章后面再次讨论，并且是本章末尾讨论的实际应用的一部分。

术语*字*、*字节*和*摘要*特定于哈希。字在32位架构上通常是32位（4字节）整数。哈希方法*摘要*以字节或字为粒度处理任意长度的输入并输出哈希键。哈希通常涉及*位级*操作，其中对字的单个位进行操作。

本章承诺尽量减少数学内容。然而，一些基本记法是必要的。变量*a*、*b*和*c*的集合写为{*a, b, c*}，或者如果集合包含参数*a*的*n*个值，则写为{*a<sub>i</sub>*}。在信息论中，术语*宇宙*可以表示为一个集合。

变量*b*的*m*个值的序列表示为<*b*>_m。序列对数据流很重要，因为输入的顺序到达是环境条件之一。在序列的情况下，*m*也可以解释为*窗口大小*，因为到达通常是连续的。

运算符表示为函数；即，集合的*最小值*表示为*min{a, b}*。

## 14.3 数据流问题

如前所述，关于数据流的文献相对较少。然而，[14]中的开创性论文是数据流背景和高级主题的良好来源。[15]中的材料基本上是作为100多页期刊论文发表的讲义，可以提供更多见解以及对本章中提出的每个要点的非常详细的说明。

本节提供该主题的概述，并介绍其基本公式以及实际应用和设计。最后一小节介绍了与核心问题相关的当前研究方向摘要。

### 14.3.1 相关信息理论和公式

我们从大小为*N*的宇宙开始。在数据流中，我们无法访问整个宇宙；相反，我们受限于大小为*m*的当前窗口。终极实时流是输入一次读取和处理一个项目，即*m* = 1。

使用复杂度记法，维护状态所需的空间（内存等）的上界为

$S = O(min\{m, n\})$

如果我们想构建一个强健且足够通用的方法，最好这样设计：对于广泛的$n$和$m$，它需要大约相同的空间，即，

$S = O(log\ min\{m, n\})$

在讨论*空间效率*时，传统信息论中最接近的概念是*信道容量*（有关原始定义，请参见Shannon [1]）。让我们将函数$f(a_n)$作为输入流中每个项目的操作成本（时间、CPU周期等）。成本可以聚合为$f(\{a_n\})$以表示整个输出。可以通过分析后一个指标来判断给定数据流方法的质量。该分析可以扩展到其他效率指标，如内存大小等，只需更改每单位处理成本的定义即可。

举个简单的例子。让我们讨论如下定义的单位成本

$f(\{a\}_n) = f[\{i : a_i = C\}], \quad i \in 1, ..., n$

在这种情况下，单位成本是定义——对于到达流中的每个项目——它是否等于给定常数$C$的成本。虽然听起来很原始，但完全相同的公式可以用于更复杂的单位函数。

下面是一个稍高复杂度的例子。这次让我们将单位成本表述为以下条件。在接收到项目$a_n$时，更新给定记录$f_j \leftarrow f_j + C$。这次，在更新记录之前，我们需要在当前状态中找到该记录。由于$i$和$j$之间通常没有容易计算的关系，因此高效地找到$j$可能是一个挑战。

请注意，上述公式可能会让*数据流*看起来与传统的*哈希*相似，后者也需要在输入中的每个项目上更新其状态。这对数据流的本质是一种严重的误解。诚然，到达流中的每个项目都可能更新状态的一部分。然而，在哈希中，方法总是知道哪个部分


的状态需要更新，鉴于状态本身通常只是一个32位字。在数据流中，状态通常要大得多，这意味着至少需要一个计算或算法来找到状态中要更新的位置。描述数据流与哈希关系的最佳方式是指出，数据流将哈希作为其原语操作之一。另一个原语操作是布隆。

术语 *草图* 常用于数据流语境中，用于描述给定时间点的整个状态，即 \(\{f\}_m\) 集合。注意，此处的 \(f\) 表示来自单元函数 \(f()\) 的值，为方便起见使用相同名称。

### 14.3.2 实际应用与设计

与数据流相关的早期提案是没有具体应用的抽象方法论。例如，[15] 包含几个被称为 *谜题* 的实际示例，但没有重叠的主题。无论如何，早期提案中的所有示例都基于现实情况。事实上，当今已知的所有数据流目标都在非常早期的工作中确立。例如，计算流中的频繁项目 [17] 或处理并优化滑动窗口大小的算法 [18] 都是早期提案中引入的主题。

数据流也迅速赶上了较老的数据包流量处理领域。早期几年出现了关于互联网流量和内容分析中数据流方法的提案 [14]，以及流量中复杂通信模式检测的提案 [19, 25]。[25] 中的论文特别是这样一篇由本作者撰写的早期作品，也是本作者在将数据流应用于数据包流量方面特别感兴趣的课题。检测复杂通信模式的特定问题在本章中被多次重述。

图 14.2 展示了数据流可应用于多对多通信模式检测的场景。图分为上下两部分，上半部分代表传统方法，下半部分代表基于数据流的新方法。传统过程收集并存储数据以供日后离线处理。数据流过程消除了存储的需求——至少在传统意义上是这样，鉴于少量存储仍然

![](img/648975ece79a6ebc960543c56941acb9_328_0.png)

图 14.2 数据流在数据包流量之上的常见设计。

用于维护状态——并实时聚合模式。请注意，此过程还允许实时分析，因为数据一旦准备就绪即可轻松提供。在软件中，这通常通过超时来完成，即在给定的非活动期后导出单个记录，这自然表明模式已结束。

数据流已应用于流量以外的其他领域。例如，[16] 将该学科应用于大图中三角形的检测，在社交网络以及许多其他可使用图来描述底层拓扑的领域中具有明显的实际应用。

### 14.3.3 当前研究课题

图 14.3 显示了数据流场景的通用模型。参数是到达率、记录大小、记录数和索引，其中最后一个术语是数据流的替代术语。请注意，只有到达率很重要，因为按定义，离开率不能高于到达率。另一方面，到达率很重要，因为数据流方法必须能够支持给定的到达率，才能在实践中可行。

到达率也是相关研究中最不受欢迎的话题。事实上，文献中很少讨论每单位处理时间，而更多关注高效哈希或布隆方法。本作者在 [36] 中的早期工作表明，每单位处理成本

![](img/648975ece79a6ebc960543c56941acb9_329_0.png)

图 14.3 所有数据流应用共享的常见组件。

很重要——该研究特别表明，过多的处理会对吞吐量产生重大影响。

到达率的话题在数据包流量中尤其重要。随着传输速率和流量的不断增加，交换设备被要求具备更高的效率。Click 路由器就是这样一种技术 [34]，正处于活跃开发阶段，最近实现了每秒十亿个数据包的处理速率 [35]。OpenVSwitch——一种网络虚拟化技术——也在追求相同的目标。有趣的是，该领域的研究使用的术语与数据流中发现的大致相同。例如，[35] 讨论了用于支持每数据包决策的数据结构的空间效率。此类研究通常使用布隆过滤器来提高搜索和查找效率。总的来说，本作者高度预测，近期高速数据包处理研究将发现数据流话题，并将从中获益匪浅。

## 14.4 简单32位快速哈希

哈希是存储-查找技术的最佳选择。尽管还有像突发树这样的其他选择，但哈希表已被反复证明优于其竞争对手 [6]。

[3] 中的书是哈希背景知识的良好来源。不幸的是，该书未涵盖快速哈希话题，这就是为什么本章将详细介绍它。事实上，哈希性能通常被解释为给定哈希函数的统计质量，而不是计算键所需的时间。

本章中快速哈希的主要用途之一是查找。例如，[12] 提出了一种用于每流上下文查找的快速哈希方法，进而用于决定是否捕获数据包。请注意，查找不是哈希的唯一可能应用。事实上，如果按受欢迎程度比较，消息摘要和加密可能远远超过查找。

本节的目标是讨论定义为对单个32位字进行操作以获得高质量哈希键的哈希。请注意，流量中存在这样一个完美示例——IPv4地址。本章重新探讨了流量处理中的实际应用，甚至使用了真实的数据包痕迹，例如 [46] 和 [47] 中公开可用的那些。

### 14.4.1 哈希与布隆基础

图 14.4 在一张图中展示了哈希与布隆的基本思想。尽管布隆在此图中未被大量介绍，但将两者放在一起展示是通过展示两种技术如何契合。

哈希——即对任意长度消息应用 *哈希函数* ——产生给定长度的位串形式的输出。32位哈希键很常见——因此才有了本节的标题。

关于哈希方法的主要观点是其产生的哈希键的质量。质量及其评估主题将在本节后面进一步介绍。

![](img/648975ece79a6ebc960543c56941acb9_330_0.png)

图 14.4 布隆语境下哈希的通用模型。

现在，这里是布隆过滤器如何将哈希付诸实践。在官方定义中，布隆过滤器可以为每个插入或查找操作使用多个哈希函数——在相同设置中，两种操作的数量显然相同。

每个哈希函数产生其自身的位串。然后通过按位或操作将该字符串与布隆过滤器的当前状态合并，结果存储在过滤器的新状态中。对于每个多个哈希函数也做同样的操作，前提是存在多个哈希函数（在实践中不一定如此）。

显然，布隆过滤器和每个哈希键的位长度应相同。

简而言之，这描述了哈希与布隆的精髓。这些概念将在本章中进一步阐述。

### 14.4.2 传统哈希方法

Konheim [3] 列出了所有主要的哈希函数类别。本小节是一个简要概述。

完美哈希是指将每个不同的输入映射到输出中不同槽位的方法。换句话说，完美哈希之所以完美，仅仅是因为它没有冲突。

最小完美哈希是完美哈希的一个子类，其独特特征是输出中不同项目的数量等于输入中的数量，无论输入的可能值范围如何。这个令人困惑的陈述可以通过注意最小完美哈希提供非常节省空间的输出来理清。这就是为什么这种方法正在积极研究，用于在流式处理数据时需要节省空间状态的方法。

通用哈希是一类随机哈希。请注意，大多数方法——包括用于数据包流量的方法，其中最著名的可能是 CHECKSUM 算法，也称为循环冗余校验（CRC）族——都是确定性的，并且对相同的输入始终产生相同的输出。随机哈希通常基于乘法，在哈希中也被称为“最耗时的操作” [8]。仅凭这一点，快速哈希就避免了通用类中的某些方法。

还有其他几个类别，如消息摘要和一般密码学，两者都与快速哈希关系不大。




文献[7]对多种流行哈希函数进行了出色的性能比较，并将为该主题提供更好的背景知识。

### 14.4.3 通过位操作进行哈希

位操作是哈希中的基本操作单元。大多数现有方法，尤其是那些应该快速的方法，都基于位运算。以下是一个实际示例，展示了 CRC24 方法如何创建其键（该算法的完整实现可在 crc24.c 中找到，见[43]）：

```
// some fixed L with 256 elements -- see crc24.c for details
int key = L[0]; // initial key is deterministic
unsigned char *bytes; // input binary data
for ( int i = 0; i < length; i++ ) {
    key = ( key >> 8 ) ^ L[ key ^ bytes[ i ] & 0xFF];
}
// return the key as hash
```

让我们分析这段代码中发生了什么。首先，有一个变量 L，它为所携带的 256 个状态中的每一个都包含确定性值。这些状态通过使用输入流中每个实际字节的尾部来访问。该函数还使用了两个 XOR 操作。key 的初始值设置为 L 的第一个元素，但随后它在通过 L 中各个位置的预定值过滤的字节时不断演变。总的来说，该方法在代码中看起来很简单，但已知能提供高质量的哈希键。单词 quality 的实际含义将在本节后面介绍。

就位操作而言，它们可以分为可逆操作和不可逆操作。尽管键在实际应用中并不总是需要可逆才能可行，但了解哪些是可逆的、哪些是不可逆的很重要。

以下操作是可逆的：

```
1 | hash ^= constant;
2 | hash += constant; // if constant is odd
3 | hash *= constant;
4 | hash -= constant;
5 | hash ^= hash >> constant;
6 | hash ^= hash << constant;
7 | hash += hash << constant;
8 | hash -= hash << constant;
```

以下操作是不可逆的：

```
1 hash[] = constant;
2 hash &= constant;
3 hash <<= constant;
4 hash >>= constant;
5 hash ^= constant; // if constant is even
6 hash /= constant;
7 hash %= constant;
```

乘法操作是一个特殊情况，不仅因为它仅在常数为奇数时才可逆，还因为它比位移操作带来更高的开销。理解为什么向左的位移操作等同于将一个数乘以 2 非常简单。然而，在大多数硬件架构上，这两种操作差异很大，具体体现在操作所耗费的 CPU 周期数，或者在开销不是固定周期数时可能耗费的周期数。硬件实现将在本章后面再次讨论。

### 14.4.4 哈希函数的质量评估

哈希函数的质量评估是常识。以下是主要指标：

**均匀分布。** 哈希函数的输出应呈均匀分布。这意味着输出中的每种比特组合出现的概率应相等。该指标易于测试和统计分析。只需收集一组输出并绘制其分布图，看其是否形成一条大致水平的直线。

**雪崩条件。** 这是一个棘手的指标，既是哈希函数的目标，也是评估其质量的指标。其含义是：输入中任何一个比特的变化都应以 50% 的概率影响每个输出比特。理解这一指标有一个简单的方法。如果我们的输入仅在一个比特上发生变化（例如加 1），输出应变为与之前非常不同的比特字符串。实际上，50% 规则表示，平均而言，两个键之间的 XOR 差异中大约有 50% 的比特应设置为 1。请注意，这适用于任何输入比特，意味着输入的大变化应导致与小变化大致相同的输出变化。思考这一指标的另一种方式是意识到，均匀分布正是通过这种方式实现的。

**无部分相关性。** 输入与输出比特字符串的任何部分之间都不应存在相关性。同样，该指标与上述两个指标相关，但具有其自身独特的底层统计机制。相关性易于测量。只需获取输入与输出中部分字符串的时间序列，看两者是否相关。你需要尝试各种组合，即从头部、尾部、中间等位置取 x 个比特。

**单向函数。** 其含义是：在计算上不可行地找出产生相同哈希值的两个键，或找出产生给定哈希值的键。该指标在密码学中高度相关，但对于快速哈希来说用处不大。

### 14.4.5 快速哈希的示例设计

创建快速哈希方法有两种基本方式：

- 1. 创建一种更高效的方法来计算哈希键，同时保持相同的质量水平（上述指标已讨论）。
- 2. 使用一种简单（因此更快）的哈希方法，并通过算法解决质量问题。

可以说，这两种方法是两个对立的极端，而现实则是两者之间的一个光谱。无论如何，本节其余部分将展示如何编写这两种算法中的每一种。

[13] 中的 d-left 方法是一个很好的示例，这是一种快速哈希方法，试图在加速计算的同时保持质量。该方法为其布隆过滤器使用多个哈希函数，但提出了一种算法，在计算每个键时避免使用所有函数。事实上，每当算法跳过 k 个函数中的一个时，它就节省了计算时间。该研究将该方法表述为一个优化问题，目标是最小化溢出次数。由于为了更快的访问而最小化了空间，该方法下必然存在一定程度的溢出。因此，重点在于在高溢出次数（基本上是丢失/错过的记录）和快速哈希计算之间找到良好的权衡平衡。

尽管上述方法在科学上是可靠的，但实践中往往更青睐简单的解决方案。该作者早期的工作就是其中一个例子 [38]。它所做的是使用简单的 CRC24 作为唯一的哈希函数——因此在碰撞方面导致键的质量较低，尤其是考虑到键的压缩比超过五倍（141 个比特被压缩为 24 个）。该质量问题通过使用 *横向 DLL* 的概念在算法层面得到解决。

图 14.5 展示了横向 DLL 的基本思想。传统 DLL 中的虚拟系统，其中每个项目使用传统的 C/C++ 变量 *prev* 和 *next* 连接到其邻居。这些变量被赋予指向邻接项目的指针，从而形成一个可遍历的类列表链。

由于简单哈希平均会有更多碰撞，因此必须以编程方式解决它们。图 14.5 中的水平链是一个明显的解决方案。水平链中的所有项目共享相同的哈希键，并使用 *sidenext* 和 *sideprev* 指针连接到 DLL 链中。

碰撞的解决方式如下。快速哈希快速提供一个键。程序找到该键的最前面的 DLL 项目。但是，不能保证最前面的元素就是正确的——因此发生了碰撞。因此，程序必须遍历链并检查给定项目是否是它要查找的项目。虽然这种解决方式也会浪费 CPU 周期，但每次查找的性能开销并非固定不变。事实上，该作者自身的实践表明，不到 5% 的键会有横向链，而其余键在每个槽中只有一个项目。

![](img/648975ece79a6ebc960543c56941acb9_335_0.png)

图 14.5 示例 DLL 设计，可通过横向遍历 DLL 的能力来处理哈希键碰撞。

以下是带有横向链的 DLL 结构的实际 C/C++ 代码：

```
1 typedef struct { // DLLE : an Element of DLL
2 DLLE *prev;
3 DLLE *next;
4 DLLE *sideprev;
5 DLLE *sidenext;
6 void *payload;
7 } DLLE;
8
9 typedef struct { // DLL: Double linked List
10 int count;
11 DLLE *head;
12 DLLE *tail;
13 } DLL;
```

请注意，链本身仅由 DLL 元素 (DLLE) 构建。然而，DLL 部分也是必需的，尤其是用于遍历。从头部和尾部遍历链也很有用。以下是 DLL 的一些有用属性列表：

- 两个 DLLE 交换位置很容易，只需更改 next 和 prev 指针的赋值即可——这与将任何 DLLE 移动到 DLL 头部或尾部的方式相同。
- 鉴于交换很容易，可以将最近使用的 DLLE 放在 DLL 头部，以便在下次遍历时首先找到它；这样，旧的 DLLE 会自然下沉到 DLL 的底部（尾部）。这也可以描述为按上次使用时间戳对 DLL 进行自然排序。
- 鉴于上述属性，垃圾回收很容易——只需选择 DLL 尾部最旧的 DLLE 并处置它们（或导出它们，等等）。

DLL 在数据包流量处理中很常见，其中 C/C++ 编程占绝大多数 [20]。该作者早期的研究 [25] 大量使用了 DLL。类似示例将在本章后面作为实际应用进行考虑。

## 14.5 实用数据流

本节将前面介绍的所有基础知识整合为实用数据流的一部分。实践范围从输入流的内容延伸到相当高级的实用数据流目标。





### 14.5.1 实际中的分布

研究[41]是第一个认为传统分布（其中*β、指数、帕累托等*是最常见的）作为自然过程模型表现不佳的研究。事实上，这种现象在多年前的分组流量中就已被注意到。然而，研究[41]是第一个基于*热点*概念提出可行替代方案的研究。该研究表明，热点存在于许多自然系统中。

从真实过程中收集的许多统计数据支持热点的概念。例如，[42]表明热点和突发事件存在于大规模云计算的一部分数据中心中。

该作者在[37]中的早期工作开发了一个可以在分组跟踪中合成突发事件的模型。这种合成的输出是一个看起来就像真实跟踪的分组跟踪，只是所有时间戳和分组大小都是由模型人工创建的。

[37]中的模型基于棍棒断裂（SB）过程，该过程在图14.6中与传统选择之一——β分布进行了比较。已知SB过程能创建更现实的幂律分布——因此将其选为底层结构。对于现实跟踪，不仅合成源很重要，其动态也很重要，这就是为什么合成的很大一部分致力于创建突发事件（图中左下角的图）。建模逻辑很简单，从图中很明显——已经流行的位置（源、目的地、内容项等）可以“病毒式传播”，即访问计数可以在有限的时间内大幅增长。

![](img/648975ece79a6ebc960543c56941acb9_337_0.png)

图14.6 用于创建合成跟踪的棍棒断裂过程（左）与β分布作为常见传统选择的对比，以及合成跟踪与真实跟踪的比较（右）。

图14.6右侧的图显示，即使是这样精心设计的合成也无法模拟现实。该图显示，只有跟踪的上部30%（按流量计的顶部流）密切遵循真实分布，较小流量大小的相似性几乎完全消失。请注意，用于比较的真实分组跟踪来自[47]。

尽管如此，即使误差范围相对较大，合成跟踪在基于跟踪的仿真中仍然被显著优先选用，因为它们允许我们仅通过在合成过程中更改参数来测试各种条件。在这方面，真实跟踪可以被视为平均或典型情况，而合成跟踪可以用于测试某些方法的性能极限。

跟踪——无论是真实的还是合成的——都通过本章前面介绍的*到达率*概念与快速哈希相关。如果该方法关注每单位处理成本，则输入流的内容至关重要。在这方面，分组流量研究为快速哈希主题提供了全新的视角。虽然传统上快速哈希是根据其键的质量来评判的，但本章强调了输入流中分布的重要性。

就真实分组跟踪而言，CAIDA [48]、WAND [46] 和 WIDE [47] 是良好的公共存储库，每个站点包含各种各样的信息。

上述合成方法不是唯一可用的选项。许多不同学科都有工作负载生成器，例如，RUBIS 是云计算的工作负载生成器。RUBIS 生成合成请求到达过程、服务时间等。[49]。

### 14.5.2 布隆过滤器：存储、查找与效率

研究[9]为布隆过滤器的概念提供了良好的理论背景。本节是对常见可用信息的简要概述，然后再转向当今研究中积极讨论的更高级功能。

还记得前面的图14.4吗？本节的一部分将讨论该图展示的传统设计，但随后将用更现代的设计取代它。从本章前面我们知道，布隆是通过计算一个或多个哈希键，并通过将每个哈希键与其当前状态进行OR运算来更新过滤器值来执行的。这被称为*插入*操作。*查找*操作是通过对给定哈希键和过滤器当前状态进行按位与运算来完成的。从这一点开始，决策可以朝以下两个方向之一发展：

- 与运算的结果与哈希键的值相同——这可能是真阳性或假阳性，无法区分两者。
- 与运算的结果与哈希键的值不同——这是100%可靠的真阴性。

描述布隆过滤器上述查找行为的一种常见方法是将过滤器描述为一个有记忆的人，只能可靠地回答“你以前见过这个项目吗？”这个问题。这并非要低估过滤器的实用性，因为对这个确切问题的答案正是许多实际情况所需要的。

让我们从哈希的角度来看布隆过滤器设计，特别是考虑到过滤器的状态是通过逐渐向其状态添加更多哈希键来构建的。

设 $n$ 为项目数，$m$ 为哈希键（因此也是过滤器）的位长度。我们从前面知道，哈希键中的每个位有50%的概率被设置为1。因此，省略细节，最优哈希函数数量可以计算为

```
$k = \ln 2 \cdot \frac{m}{n} = 0.6 \frac{m}{n}$
```

如果每个哈希函数与其他所有哈希函数完全独立，那么在 $n$ 个元素后某个位保持为0的概率是

```
$p = \left(1 - \frac{1}{m}\right)^{kn} \approx e^{\frac{-kn}{m}}$
```

假阳性——布隆过滤器的一个重要性能指标，则为

```
pFP = (1-p)^k \approx \left(1 - e^{\frac{-kn}{m}}\right)^k \approx \frac{1}{2^k}
```

对于最优 k。请注意，随着 k 的增加，假阳性的概率实际上应该下降，这是一个反直觉的结果，因为人们会预期过滤器会更早地被键填满。

让我们分析 k。在大多数情况下 m << n，这意味着最优哈希函数数量为 1。只有当 m > 2.5n 时，两个函数才可行。在大多数现实情况下，这几乎从来都不是这种情况，因为 n 通常非常大，而 m 是某种实用值，比如 24 或 32（位）。

### 14.5.3 针对数据流的非传统布隆过滤器设计

基于上述内容，布隆过滤器中明显的问题是如何提高其灵活性。顺便说一句，此类布隆过滤器通常被称为动态布隆过滤器。

两个主要变化是（1）布隆过滤器结构本身的扩展设计，它不再是位字符串，以及（2）由第一个变化决定的非平凡操纵逻辑——简单来说，不能在哈希和布隆过滤器状态之间使用逻辑 OR。

图14.7 显示了适用于大多数动态布隆过滤器提案的通用模型。简单的想法是用一个

![](img/648975ece79a6ebc960543c56941acb9_340_0.png)

图14.7 表示具有动态功能的布隆过滤器的通用模型。

简单位字符串换为更丰富的数据结构（图中布隆过滤器的变化）。过滤器中的每个位现在只是一个指向支持动态操作的结构的指针。

随之而来的另一个变化是 OR 运算不再适用。相反，必须对传统设计中本应进行 OR 运算的值的每个位执行非平凡操纵。自然，这会带来相当大的性能开销。

文献中发现了以下几类动态布隆过滤器。

**停止添加过滤器。** 此过滤器将在给定点之后停止接受新键。显然，这样做是为了将假阳性保持在给定目标值之外。

**删除过滤器。** 此过滤器构建起来很棘手，但如果成功，它可以通过忘记给定键引入的更改来恢复到给定的先前状态。

**计数过滤器。** 此过滤器可以对整个值的潜在出现的单个位以及位组合进行计数。此特定类别的过滤器显然可以在数据流中找到实际应用。事实上，本章前面讨论的 d-left 哈希方法示例使用了一种计数布隆过滤器 [13]。另一个示例可以在 [12] 中找到，在那里它大致用于相同的目的。

还有其他类型的非传统设计。研究[10]声称可以在提供相同布隆性能的同时使用更少的哈希函数。针对完美哈希的布隆过滤器在[11]中被提出。

### 14.5.4 实际数据流目标

本小节考虑了几个实际数据流目标。

### 示例 14.1：一个简单的采样问题

我们需要流的中位数。问题是从长度和内容事先未知的流中找到一个均匀样本 s。同样，按定义，即使看完了所有输入，我们也无法使用它，因为没有足够的存储空间容纳其全部容量。

*算法：* 最初设置 s = x1。在看到第 i 个元素时，s <- xi 的概率为 1/t。





分析：在某个时间 \( t \ge i \) 时，\( s = x_i \) 的概率为

\( P[s = x_i] = \frac{1}{i} \left( 1 - \frac{1}{2} \cdots \left( 1 - \frac{1}{i} \right) \right) = \frac{1}{i} \)

要获取 \( k \) 个样本，我们使用 \( O(k \log n) \) 比特的空间。

### 示例 14.2：滑动窗口问题

维护来自最后 \( w \) 个项目的均匀样本的算法：

- 对每个 \( x_i \) 选取一个随机值 \( v_i \in (0, 1) \)。
- 在窗口 \( (x_{i-w+1}, \dots, x_i) \) 中返回 \( v_i \) 最小的值 \( x_i \)。
- 为此，维护滑动窗口中所有元素的集合，其 \( v \) 值在后续值中最小。

分析：\( S \) 中第 \( j \) 个最老元素的概率为 \( 1/j \)，因此 \( S \) 中项目的期望数量为

\( \frac{1}{w} + \frac{1}{w-1} + \dots + \frac{1}{1} = O(\log w) \)

因此，该算法仅使用 \( O(\log w \log n) \) 比特的内存。

### 示例 14.3：草图问题

应用“即时”线性投影，将高维数据映射到较低维空间。对低维图像进行后处理，以估计感兴趣的量。

输入：来自两个源的流：

\( (x_1, x_2, \dots, x_m) \in (A[n] \cup B[n])^m \)

目标是估计 A 值和 B 值分布之间的差异，即

\( \sum_{i \in [n]} |f_i - g_i| \)

其中

\( f_i = |\{k : x_k = i\}| \text{ and } g_i = |\{k : x_k = i\}| \)

### 示例 14.4：Count-Min 草图

例如，我们可能检测重击项 \( f_i \ge m \)，或范围和估计：

$$ \sum_{i \le k \le j} f_k $$

当 \( i, j \) 预先未知时。对于 \( k \)-分位数，找到值 \( q_0, \dots, q_k \) 使得

$$ q_0 = 0, q_k = n, \sum_{i \le j \le q} f_i < \frac{jm}{k} \le \sum_{i \le q_j} f_i $$

算法：为 \( i \in [d] \) 和 \( j \in [w] \) 维护计数器列表 \( c_{i,j} \)。构造 \( d \) 个随机哈希函数 \( h_1, h_2, \dots, h_d: [n] \rightarrow [w] \)。遇到值 \( v \) 时，为 \( i \in [d] \) 递增计数器 \( c_{i, h_i(v)} \)。要获取 \( f_i \) 的估计值，返回

$$ f_i = \min_j c_{j, h_j(i)} $$

分析：对于 \( d = O(\log(1/\delta)) \) 和 \( w = O(1/\epsilon^2) \)，

$$ P[f_i \le f_i^* \le f_i + \epsilon m] \ge 1 - \delta $$

### 示例 14.5：计数问题

统计流中的不同元素。

输入：流 \( (x_1, x_2, \dots, x_n) \in [n]^m \)。目标是以高概率估计流中不同值的数量，误差在乘法因子 \( 1 + \epsilon \) 以内。

算法：对每个元素应用随机函数 \( h: [n] \rightarrow [0, 1] \)。计算 \( a\)——即所见哈希值中第 \( t \) 小的值，其中 \( t = 2/\epsilon^2 \)。返回 \( \hat{r} = t/a \) 作为 \( r \)（不同项目的数量）的估计值。

分析：算法使用 \( O(\epsilon^{-2} \log n) \) 比特的空间。估计值以合理概率具有良好的准确性：

$$ P[|r - \hat{r}| \le \epsilon r] \ge 9/10 $$

证明涉及切比雪夫分析的概念，相当复杂，但如果在上述提供的文献中快速搜索，可以找到。

### 14.5.5 高复杂度数据流目标

除了相对简单（你可以称它们为传统）的数据流目标外，还有几个需要更高算法复杂度的有趣实际目标。本小节仅列出问题，将解决方案的搜索留给读者。事实上，一些解决方案当前是研究社区活跃讨论的主题。已提供此类研究的指针。

### 示例 14.6：查找重击项（超越 Min-Count 草图）

在列表中查找访问频率最高的 \( k \) 个项目。[17] 中提出了一种算法。通常，更可靠的滑动窗口算法可以在 [18] 中找到。

### 示例 14.7：三角形检测

在输入流中检测定义为 A 与 B 通信、B 与 C 通信、C 与 A 通信的三角形（也可能有其他变体）。[16] 中提出了一种算法。

### 示例 14.8：超级传播者

检测被极多其他项目访问或访问极多其他项目的项目。相关研究可见 [19]。

### 示例 14.9：多对多模式

这是重击项和超级传播者的更通用案例，但在此定义中，模式预先未知。本作者早期的工作 [25] 是一种方法。然而，该主题有多种方法很受欢迎，例如 M2M 广播 [26] 和各种 M2M 内存结构 [27, 31]，以及数据表示（如 [28] 中的图）已被提出——所有这些都不在数据流概念之内。该主题具有很高的内在价值，因为它与群组通信直接相关，其中一对多和多对多是两种流行的群组通信类型 [29, 30, 32, 33]。本章后面将有一个基于多对多模式捕获的实际示例。

## 14.6 实用快速哈希和布隆

本节进一步阐述与快速哈希和布隆相关的实际问题。

### 14.6.1 任意位长哈希

讨论长哈希时，明显的选择是 MD5 和 SHA 系列方法。

有趣的是，位长几乎是这些方法与更简单的 32 位哈希键之间的唯一区别。状态仍然通过位运算创建和更新，唯一例外是状态现在跨越多个字，更新通过旋转进行。

两组方法都是在考虑硬件实现的情况下创建的，可以在一个 CPU 周期内更新整个位长甚至消化整个消息。

然而，这些方法对于一般数据流来说无用，主要是由于位长过长。使用 CRC24，可以拥有 \( 2^{24} \) 个内存槽的内存空间（每个槽是一个 4 字节的 C/C++ 指针）。但没有可行的解决方案可以使用 MD5 键作为索引来寻址内存区域。

但是，在均匀分布条件下，可以只使用哈希键任何区域中的几个位。但是，由于 MD5 或 SHA 方法的计算时间远长于标准 CRC24 甚至更简单的位操作，这种用法将违背快速哈希的初衷。

### 14.6.2 任意长度布隆过滤器

同样，使用更长的布隆过滤器具有可疑的实际价值。基于上述简单统计，增加过滤器的位长只有在有助于增加哈希函数数量时才有意义。然而，方程表明位长的增加减少了 40%。甚至在此之前，\( m \) 是比率 \( m/n \) 的一部分，这使得在 \( n \) 很大时几乎不可能对 \( n \) 产生任何实际影响。在实践中，\( n \) 总是很大。

鉴于这一论点，本文前面提出的动态过滤器似乎比在传统布隆过滤器中使用更长的位字符串是一个更好的替代方案。

### 14.6.3 硬件实现

哈希通常与硬件实现一起考虑。相关术语是硬件卸载——即将给定操作卸载到硬件。将数百个周期的操作减少到单个 CPU 周期是常见的。本小节介绍了几个此类示例。

一个常见的示例是将 CHECKSUM 计算卸载到硬件。例如，COMBO6 卡 [20] 已经做到了这一点，并表明对性能有重大影响。

请注意，当今最流行的哈希方法——MD5 和 SHA-2 方法——是在考虑硬件实现的情况下创建的。MD5 是为 32 位架构构建的，其实现代码在 RFC1321 [22] 中，完全公开。SHA-* 系列哈希方法也是为硬件实现构建的，但今天仍在不断改进 [24]。这些方法之间的一个共同特征是它们避免乘法，而是采用简单的位操作。

硬件卸载的另外两个主要方向是

- 基于 GPU 的硬件实现，具体使用行业默认的 CUDA 编程语言 [21]
- 内存访问优化，其中方法本身试图尽可能减少对内存的访问 [23]——虽然不特别属于硬件技术，但此类方法通常与特定硬件紧密耦合，例如特殊类型的 RAM 等。

## 14.7 实用示例：高速数据包流量处理器

本节全力介绍数据包流量处理领域的一个数据流示例方法。

### 14.7.1 示例数据流目标

假设有一个由服务提供商提供的服务。服务领域包含许多用户。多对多（M2M）模式由这些用户的一个子集形成，这些用户相互通信。与其概括，不如具体，M2M 各方可以分类为 M2M 源和 M2M 目标。虽然这



特异性可能无法扩展到其他学科中的 M2M 问题，但在流量分析中完全合理，因为流量是有方向的。此外，如果假设源可以是目的地，反之亦然，则通用性可以轻松恢复。事实上，在当今的许多通信模式中，情况确实如此，这意味着在两个通信方之间可以找到两个方向相反的流量。

流量捕获和聚合在服务提供商（SP）处进行，这是方便的位置，因为流经 SP 的所有流量都可以在不改变通信程序的情况下被捕获。

然后问题被定义为需要开发一种方法和软件设计，能够对这种 M2M 模式进行在线捕获和聚合。

请注意，这种表述比 [19] 中的超级传播者高出一个层次。后者仅识别被定义为超级传播者的单个 IP 地址，而此问题需要捕获通信模式本身。

### 14.7.2 哈希与数据结构设计

图 14.8 显示了系统的粗略设计。索引中使用 x 位长的哈希键作为地址。冲突避免通过侧向 DLL 实现，如前面本章所述（此特定细节未在图中显示）。索引中的每个槽指向一个条目，该条目又可以包含多个子条目。在此上下文中，条目是整个多方通信模式，而子条目是描述通信组中两个成员之间单个通信链路的单元组件。

| 序号 | 指针 |
|---|---|
| 0 | #001 |
| 1 | |
| | #002 |
| 2^k | |

![](img/648975ece79a6ebc960543c56941acb9_347_0.png)

图 14.8 用于捕获多对多组通信的索引的整体设计。

由于每个模式可以有多个参与方，每个参与方都有自己的 IP 地址，哈希表中的多个槽可以指向同一个条目。在 C/C++ 中这不是问题，因为相同的指针可以存储在内存中的多个位置。

图 14.9 最终揭示了整个数据结构。源代码可在 [43] 的 m2meter.c 中找到。设计以此类系统的传统方式展示，其中所有部分的实际位长都已标记。单位（每个部分的宽度）为 32 位。请注意，字可以分割为较小的位字符串，因为它们可以通过 C/C++ 中的位运算相对容易地处理。

图中以下部分相对不重要。时间戳日志对于此特定操作来说并不关键，从数据流的角度来看也是如此。但是，如果需要，时间戳——其中每个字是子列表 ID 和该特定子列表最后活动时间戳的按位合并——可以在条目中的源头之后按顺序存储。另外，传统流量计（用于传统基于流的数据包捕获）的设计也作为参考展示。

在条目级别之下有子列表，每个子列表是包含子条目的 DLL。实际层次结构如下。

![](img/648975ece79a6ebc960543c56941acb9_348_0.png)

每个条目都有一个子列表的 DLL，每个子列表都有一个子条目的 DLL。虽然略显令人困惑，但子列表的中间步骤作为一种效率机制是必要的，该机制本身将在后面进一步解释。

布隆过滤器是操作的重要组成部分。首先，有全局布隆过滤器，用于立即查明给定子条目是否已在此条目中之前创建过。从某种意义上说，这是在决定是否创建新子条目时的一种冲突控制形式。子列表也各自拥有自己的子列表布隆过滤器，用于相同的目的，但仅限于每个子列表的范围内。这实际上是每个子列表的唯一目的——将所有子条目分割成较小的组以提高查找性能。

让我们考虑一下这种结构在实践中的表现。条目本身通过哈希键直接访问；此操作中没有任何歧义。每次访问都需要在条目内创建新子条目或更新子条目。执行以下动作序列：

- 首先，查询全局布隆过滤器，结果可能为真阴性、真阳性或假阳性，无法区分后两种结果。真阴性是最佳结果，因为它告诉我们可以继续创建新子条目，因为我们确定此条目之前从未创建过这样的子条目。如果是两种阳性结果之一，我们必须通过遍历子列表的 DLL 来验证结果。为了便于此遍历，条目有一个指向最后使用的子列表的指针。无论结果如何，都必须使用当前子条目哈希键更新全局布隆过滤器。

- 我们之所以来到这一步，是因为全局布隆过滤器产生了阳性结果。遍历子列表列表，使用相同的子条目哈希键查询每个子列表布隆过滤器。同样，可能产生真阴性或阳性结果。如果是真阴性，我们继续下一个子列表。如果子列表用完，则表示未找到子条目，这反过来意味着我们需要创建一个新子条目。在阳性结果的情况下，我们需要遍历相应子列表的子条目 DLL，以查找我们要找的子条目或验证阳性结果是否为假阳性。

请注意，尽管有所有算法复杂性，其目的仅仅是尽可能频繁地提高查找时间。这意味着系统需要在所有布隆过滤器上实现真阴性与阳性结果的相对较高比率。

图 14.9 中的数据结构可以进一步改进。例如，全局布隆过滤器的一个明显问题是填充速度过快。潜在地，可以用动态过滤器替换它，如前面本章所述。但是，请记住，整个结构中可能有 2^24 个这样的布隆过滤器，这意味着如果使用动态过滤器，它们必须在占用空间方面极其高效。使用动态过滤器还可能消除对子列表的需求，从而简化每个条目的设计。

## 14.8 总结

本章在数据流的背景下讨论了快速哈希和高效布隆过滤的话题。数据流的运行现实要求前两种操作都具有更高的效率，数据流被迫在非常严格的每单位处理截止时间下运行。

在回顾了哈希和布隆过滤中所有现有方法之后，详细介绍了以下两种极端设计。一种极端是一种数据流方法，它大力投资于开发更快的哈希方法而不损失其哈希键的质量。另一种极端是一种方法，它以牺牲质量为代价选择尽可能轻量的哈希函数，但以编程方式解决键冲突。这些设计的介绍不带任何关于哪种方法更好的判断。然而，在现实中，真实方法很可能会在两种极端之间形成一个光谱。

请注意，布隆过滤器也是如此。在这种情况下，两种极端是传统布隆过滤器与动态布隆过滤器，动态布隆过滤器需要更重的计算开销来维护和使用。在上一节分析实际应用时，曾指出动态布隆过滤器可能有助于提高查找性能，前提是开销保持在示例中介绍的编程方法引起的开销以下。

本章中有几个与主题紧密相关的主题。例如，最接近的其他主题是多核架构。C/C++ 的良好共享内存设计可以在 [5] 中找到。本文作者开发的无锁共享内存设计可以在 [44] 中找到。这些主题相关，因为多核上的数据流需要极其高效，超出了基于内存锁定或消息传递的传统并行处理设计所能提供的水平。请注意，多核主题在流量领域已经是一个热门话题 [40]。此类研究的标题可以是 *多核负载均衡的哈希*。

除了快速流之外，其他流量处理的替代方法也可以从快速哈希和高效布隆过滤中受益。例如，本文作者的早期工作将流量转换为图形以进行可视分析 [38]。另外，如前所述，智能流量采样可以直接表述为数据流问题 [39]。这种表述尚未被研究界采用。在流量研究中，关键术语是 *基于上下文的采样*，但在将其视为数据流问题时，会被重新表述为 *数据包流*。

由于哈希是索引甚至更广泛的搜索的重要组成部分，快速哈希可以帮助索引开始找到应用的新领域。例如，[50] 中的 Fullproof 是一个 Lucene 索引引擎，从头重写以在浏览器（作为 Web 应用程序运行）的受限本地存储中工作。本文作者的早期工作提出了一种名为 Stringex [45] 的基于浏览器的云存储索引器，其关键特性是读写访问的吞吐量有上限限制。这种限制与快速哈希中 CPU 操作的限制非常相似，因此可以类比。

广义上讲，数据流尚未被承认为一门重要学科。然而，一旦被承认为如此，它将打开本章中列出的所有与快速哈希和动态布隆过滤相关的研究领域。

## 参考文献

- 1. C. Shannon. 通信的数学理论。*贝尔系统技术期刊*，27, 379–423, 1948.
- 2. D. MacKay. *信息论、推理与学习算法*. 剑桥：剑桥大学出版社，2003.





- 3. A. Kohnheim. 计算机科学中的哈希：五十年的切片与切块. Hoboken, NJ: Wiley, 2010.

- 4. R. Kimball, M. Ross, W. Thornthwaite, J. Mundy, and B. Becker. 数据仓库生命周期工具包. New York: John Wiley & Sons, 2008.

- 5. K. Michael. Linux 编程接口. San Francisco: No Starch Press, 2010.

- 6. S. Heinz, J. Zobel, and H. Williams. 爆炸式前缀树：一种用于字符串键的快速高效数据结构. ACM 信息系统事务 (TOIS), 20(2), 192–223, 2002.

- 7. M. Ramakrishna and J. Zobel. 字符串哈希函数的实践性能. 第五届高级应用数据库系统国际会议, 1997年4月.

- 8. D. Lemire and O. Kaser. 强通用字符串哈希速度快. Cornell University Technical Report arXiv:1202.4961. 2013.

- 9. F. Putze, P. Sanders, and J. Singler. 缓存、哈希和空间高效布隆过滤器. 实验算法期刊 (JEA), 14, 4, 2009.

- 10. A. Kirsch and M. Mitzenmacher. 哈希更少，性能相同：构建更好的布隆过滤器. Wiley Interscience 随机结构与算法期刊, 33(2), 187–218, 2007.

- 11. G. Antichi, D. Ficara, S. Giordano, G. Procissi, and F. Vitucci. 用于最小完美哈希的布隆树. IEEE 全球电信会议 (GLOBECOM), 2008年12月, pp. 1–5.

- 12. H. Song, S. Dharmapurikar, J. Turner, and J. Lockwood. 使用扩展布隆过滤器进行快速哈希表查找：网络处理的辅助. SIGCOMM, 2005.

- 13. F. Bonomi, M. Mitzenmacher, R. Panigrahy, S. Singh, and G. Varghese. 计数布隆过滤器的改进构建. 第14届年度欧洲研讨会 (ESA), 2006, vol. 14, pp. 684–695.

- 14. M. Sung, A. Kumar, L. Li, J. Wang, and J. Xu. 用于检测互联网流量中常见内容的可扩展高效数据流算法. ICDC Workshop, 2006.

- 15. S. Muthukrishnan. 数据流：算法与应用. 理论计算机科学基础与趋势, 1(2), 117–236, 2005.

- 16. Z. Bar-Yossef, R. Kumar, and D. Sivakumar. 流算法中的归约，及其在图中计数三角形中的应用. 第13届 ACM-SIAM 离散算法研讨会 (SODA), 2002年1月.

- 17. M. Charikar, K. Chen, and M. Farach-Colton. 在数据流中查找频繁项目. 第29届自动机、语言与编程国际研讨会, 2002.

- 18. M. Datar, A. Gionis, P. Indyk, and R. Motwani. 滑动窗口上的流统计维护. SIAM 计算期刊, 31(6), 1794–1813, 2002.

- 19. S. Venkataraman, D. Song, P. Gibbons, and A. Blum. 用于快速检测超级传播者的新流算法. 分布式系统安全研讨会 (NDSS), 2005.

- 20. M. Zadnik, T. Pecenka, and J. Korenek. 面向高速网络的 NetFlow 探测器. 现场可编程逻辑与应用国际会议, 2005, pp. 695–698.

- 21. S. Manavski. 作为 AES 密码学高效硬件加速器的 CUDA 兼容 GPU. IEEE 信号处理与通信国际会议, 2007, pp. 65–68.

- 22. MD5 报文摘要算法. RFC1321, 1992.

- 23. G. Antichi, A. Pietro, D. Ficara, S. Giordano, G. Procissi, and F. Vitucci. 一种用于快速查找的启发式混合哈希方法. 高性能交换与路由国际会议 (HPSR), 2009年6月, pp. 1–6.

- 24. R. Chaves, G. Kuzmanov, L. Sousa, and S. Vassiliadis. 改进 SHA-2 硬件实现. 密码学硬件与嵌入式系统 (CHES), Springer LNCS vol. 4249. Berlin: Springer, 2006, pp. 298–310.

- 25. M. Zhanikeev. 用于数据中心端到端 QoS 测量的整体社区架构. Interscience 计算科学与工程国际期刊 (IJCSE), 2013.

- 26. C. Bhavnasi and S. Iyer. M2MC: 广播网络多对多通信中间件. 第1届通信系统软件与中间件国际会议, 2006, pp. 323–332.

- 27. D. Digby. 用于多对多比较的搜索内存. IEEE 计算机交易, C22(8), 768–772, 1973.

- 28. Y. Keselman, A. Shokoufandeh, M. Demirci, and S. Dickinson. 基于度量嵌入的多对多图匹配. IEEE 计算机视觉与模式识别会议 (CVPR), 2003, pp. 850–857.

- 29. D. Lorenz, A. Orda, and D. Raz. 多对多连接 QoS 需求的最优划分. 计算机与通信国际会议 (ICC), 2003, pp. 1670–1680.

- 30. V. Dvorak, J. Jaros, and M. Ohlidal. 多对多集体通信的最优拓扑感知调度. 第6届网络国际会议 (ICN), 2007, p. 61.

- 31. M. Hattori and M. Hagivara. 使用多方向联想内存的知识处理系统. IEEE 神经网络国际会议, 1995, vol. 3, pp. 1304–1309.

- 32. A. Silberstein and J. Yang. 传感器网络的多对多聚合. 第23届数据工程国际会议, 2007, pp. 986–995.

- 33. M. Saleh and A. Kamal. WDM 网状网络中多对多流量整容的近似算法. INFOCOM, 2010, pp. 579–587.

- 34. E. Kohler, R. Morris, B. Chen, J. Jannotti, and M. Kaashoek. Click 模块化路由器. ACM 计算机系统事务 (TOCS), 18(3), 263–297, 2000.

- 35. M. Zec, L. Rizzo, and M. Mikuc. DXR: 软件中每秒十亿次路由查找的迈进. ACM SIGCOMM 计算机通信评论, 42(5), 30–36, 2012.

- 36. M. Zhanikeev. 实用按需多核数据包捕获实验. 第15届亚太网络运营与管理研讨会 (APNOMS), 2013.

- 37. M. Zhanikeev and Y. Tanaka. 合成数据包痕迹中闪现事件的基于流行度的建模. IEICE 通信质量技术报告, 112(288), 1–6, 2012.

- 38. M. Zhanikeev and Y. Tanaka. 流量中闪现人群检测的图形方法. Springer 电信系统期刊, 63(4), 2013.

- 39. J. Zhang, X. Niu, and J. Wu. 一种空间高效的公平数据包采样算法. 亚太网络运营与管理研讨会 (APNOMS), Springer LNCS 5297, 2008年9月, pp. 246–255.

- 40. M. Aldinucci, M. Torquati, and M. Meneghin. FastFlow: 多核上高效并行流应用. 技术报告 TR-09-12. 比萨大学, 2009年9月.

- 41. P. Bodik, A. Fox, M. Franklin, M. Jordan, and D. Patterson. 有状态服务的工作负载峰值特征化、建模与生成. 第1届 ACM 云计算研讨会 (SoCC), 2010, pp. 241–252.

- 42. T. Benson, A. Akella, and D. Maltz. 野外数据中心的网络流量特征. 互联网测量会议 (IMC), 2010年11月, pp. 202–208.

- 43. 本章源代码. 可在 https://github.com/maratishe/fastahash4datastreams 获取.

- 44. MCoreMemory 项目页面. 可在 https://github.com/maratishe/mcorememory 获取.

- 45. Stringex 项目仓库. 可在 https://github.com/maratishe/stringex 获取.

- 46. WAND 网络流量档案. 可在 http://www.wand.net.nz/wits/waikato/5/ 获取.

- 47. MAWI 工作组流量档案. 可在 http://mawi.wide.ad.jp/mawi/ 获取.

- 48. CAIDA 主页. 可在 http://www.caida.org 获取.

- 49. Rubis 主页. 可在 http://rubis.ow2.org/ 获取.

- 50. Fullproof: 浏览器端索引. 可在 https://github.com/reyesr/fullproof 获取.

密码学，即编码和解码信息的科学，使人们能够进行网上银行、网上交易和在线购物，而无需担心个人信息泄露。电子传输的信息急剧增加，导致对密码学的依赖度增加。本书讨论了现代密码学背后的理论和概念，并演示了如何使用 C++ 编程语言开发和实现密码学算法。

面向程序员和工程师，《实用密码学》解释了如何使用密码学来维护计算机数据的隐私。它描述了几十种密码学算法，提供了将它们实现到密码学软件中的实用建议，并展示了如何利用它们解决安全问题。

涵盖实用密码学技术的最新发展，本书展示了如何将安全性构建到计算机应用、网络和存储中。本书适合密码学、网络安全及其他安全相关课程的本科生和研究生，也将帮助任何参与计算机和网络安全、希望学习实用密码学核心知识的人。

## 特性

- 讨论现代密码学背后的理论和概念
- 描述几十种密码学算法
- 涵盖实用密码学技术的最新发展
- 解释如何使用 C++ 实现算法并提供源代码




<!-- no content -->
