
# 实用密码学

使用 C++ 的算法与实现

![](img/648975ece79a6ebc960543c56941acb9_0_0.png)

编辑：
Saiful Azad
Al-Sakib Khan Pathan

CRC Press
Taylor & Francis Group
Boca Raton | London | New York
CRC Press 是 Taylor & Francis Group 的一个出版品牌
Taylor & Francis Group，一家 Informa 企业
奥尔巴赫图书

CRC Press
Taylor & Francis Group
6000 Broken Sound Parkway NW, Suite 300
Boca Raton, FL 33487-2742

© 2015 由 Taylor & Francis Group, LLC 所有
CRC Press 是 Taylor & Francis Group 的一个出版品牌，Informa 企业

未声明对原美国政府作品拥有权利
版本日期：20140930

国际标准书号-13：978-1-4822-2890-8（电子书 - PDF）

本书包含从权威且备受推崇的来源获取的信息。已作出合理努力以发布可靠的数据和信息，但作者和出版商对所有材料的有效性或其使用后果不承担任何责任。作者和出版商已尝试追踪本出版物中所有复制材料的版权持有人，如果未获得以此形式出版的许可，向版权持有人致歉。如有任何未致谢的版权材料，请来信告知，以便我们在未来再版中予以更正。

除美国版权法允许的情况外，未经出版商书面许可，本书任何部分不得以任何电子、机械或其他现在已知或日后发明的手段（包括影印、缩微胶片和录音，或任何信息存储或检索系统）重印、复制、传输或使用。

如需获准影印或以电子方式使用本作品中的材料，请访问 www.copyright.com (http://www.copyright.com/) 或联系版权清算中心公司 (CCC)，地址：222 Rosewood Drive, Danvers, MA 01923，电话：978-750-8400。CCC 是一个非营利组织，为各类用户提供许可和注册服务。对于已获 CCC 授予影印许可的机构，已安排了单独的付款系统。

商标通知：产品或公司名称可能是商标或注册商标，仅用于识别和说明，无侵权意图。

请访问 Taylor & Francis 网站：
http://www.taylorandfrancis.com
以及 CRC Press 网站：
http://www.crcpress.com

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

## 目录

- 前言 ix
- 致谢 xi
- 编者简介 xiii
- 贡献者 xvii

- 第 1 章 安全与密码学基础 1
  AL-SAKIB KHAN PATHAN
- 第 2 章 经典密码学算法 11
  SHEIKH SHAUGAT ABDULLAH AND SAIFUL AZAD
- 第 3 章 转子机 35
  SHEIKH SHAUGAT ABDULLAH AND SAIFUL AZAD
- 第 4 章 分组密码 45
  TANVEER AHMED, MOHAMMAD ABUL KASHEM, AND SAIFUL AZAD
- 第 5 章 数据加密标准 57
  EZAZUL ISLAM AND SAIFUL AZAD
- 第 6 章 高级加密标准 91
  ASIF UR RAHMAN, SAEF ULLAH MIAH, AND SAIFUL AZAD
- 第 7 章 非对称密钥算法 127
  NASRIN SULTANA AND SAIFUL AZAD
- 第 8 章 RSA 算法 135
  SAAD ANDALIB AND SAIFUL AZAD
- 第 9 章 椭圆曲线密码学 147
  HAFIZUR RAHMAN AND SAIFUL AZAD
- 第 10 章 消息摘要算法 5 183
  BAYZID ASHIK HOSSAIN
- 第 11 章 安全哈希算法 207
  SADDAM HOSSAIN MUKTA AND SAIFUL AZAD
- 第 12 章 基于身份的密码学基础 225
  AYMEN BOUDGUIGA, MARYLINE LAURENT, AND MOHAMED HAMDI
- 第 13 章 异构多核架构上的对称密钥加速 251
  GIOVANNI AGOSTA, ALESSANDRO BARENGHI, GERARDO PELOSI, AND MICHELE SCANDALE
- 第 14 章 数据流中快速哈希的方法与算法 299
  MARAT ZHANIKEEV

## 前言

市面上有许多关于密码学的书籍。这些书籍大多只关注密码学的理论方面。一些包含密码学算法和实用编程代码的书籍，到本书编写时已过时。虽然密码学是一门经典学科，常有“陈旧即珍贵”之说，但近年来已发展出许多新技术和新算法。这些正是促使我们编写和编辑本书的主要原因。

事实上，作为终身学习者，我们不断在感兴趣的领域学习新需求。当我们作为正式注册的大学生完成本科和研究生学业时，我们感到需要一本不仅提供密码学理论和概念细节，还提供学生可以在自己的计算机上尝试的可执行编程代码的书籍。我们花了很长时间才决定编写这样一本兼具理论与实用代码的书。

虽然本书部分章节由不同国家的不同作者撰写，但我们编者在许多部分也作出了个人贡献。内容是密码学基础及其使用 C++ 编程语言的实用实现的均衡结合。
