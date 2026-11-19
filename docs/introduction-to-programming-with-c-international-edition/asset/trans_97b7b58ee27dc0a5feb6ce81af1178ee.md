

## C++程序设计导论

### 第三版

国际版贡献者：
Mohit P. Tahiliani
NITK Surathkal

## Y. Daniel Liang

Armstrong Atlantic State University

## 皮尔逊

- 编辑总监：Marcia Horton
- 执行编辑：Tracy Johnson
- 副编辑：Carole Snyder
- 编辑助理：Nash Bhati-Zoehr
- 市场总监：Christy Lesko
- 市场经理：Yez Alayan
- 市场协调员：Kathryn Ferranti
- 制作总监：Erin Gregg
- 总编辑：Scott Disanno
- 高级运营专员：Kayla Smith-Tarbox
- 国际版出版商：Angshuman Chakraborty
- 出版社管理员兼业务分析师：Shokhi Shah Khandelwal
- 国际版印刷与媒体副编辑：Anuprova Dey Chowdhuri
- 国际版选题编辑：Sandhya Ghoshal
- 国际版出版管理员：Hema Mehta
- 国际版项目编辑：Karthik Subramaniam
- 复编主管：Nick Skittis
- 制造采购员：Lisa McDowell
- 美术总监：Anthony Giammalello
- 文本与封面设计师：Anthony Gammellaro
- 视觉研究经理：Karen Sanatar
- 权利与许可经理：Michael Joyce
- 文本许可研究员：Brian Mysock
- 封面美术：Tetra Images/Getty Images
- 媒体项目经理：Renata Buetera
- 全方位项目经理：Laserwords
- 封面印刷商：Leigh-Phoenix Color/Hagerstown

Pearson Education Limited
Edinburgh Gate
Harlow
Essex CM20 2JE
England

及全球关联公司

访问我们的万维网站点：
www.pearsoninternationaleditions.com

© Pearson Education Limited 2014

Y. Daniel Liang 有权被认定为本作品作者，并已根据1988年版权、设计和专利法行使该权利。

本版经授权改编自美国版《C++程序设计导论》第三版，ISBN 978-0-13-252581-1，作者Y. Daniel Liang，Pearson Education出版 © 2014。

版权所有。未经出版商事先书面许可，或未经英国版权许可局（Copyright Licensing Agency Ltd, Saffron House, 6–10 Kirby Street, London EC1N 8TS）颁发的允许在英国限制复制的许可，任何人不得以任何形式或任何方式（包括电子、机械、影印、录制或其他方式）复制、储存于检索系统中或传播本出版物的任何部分。

此处使用的所有商标均为其各自所有者的财产。在本文中使用任何商标，均不意味着作者或出版商拥有该等商标的所有权，也不暗示本书与该等所有者有任何关联或获得其认可。

Microsoft及/或其各自供应商不对作为服务一部分发布的文档及相关图形中包含的信息为任何目的的适用性做出任何陈述。所有此类文档及相关图形均“按原样”提供，不提供任何种类的担保。Microsoft及/或其各自供应商特此就此信息否认所有担保和条件，包括所有关于适销性的明示、默示或法定担保和条件、特定用途适用性、所有权和非侵权性。在任何情况下，Microsoft及/或其各自供应商均不对因使用或性能本服务所提供信息而产生的或与之相关的任何特殊、间接或后果性损害或任何其他损失（包括使用、数据或利润损失）承担责任，无论是在合同、疏忽或其他侵权行为诉讼中。

此处包含的文档及相关图形可能包含技术不准确或印刷错误。此处的信息会定期添加更改。Microsoft及/或其各自供应商可随时对此处描述的产品和/或程序进行改进和/或更改。部分屏幕截图可在指定的软件版本中完整查看。

Microsoft®和Windows®是Microsoft Corporation在美国和其他国家的注册商标。本书未获得Microsoft Corporation的赞助、认可或关联。

ISBN 10: 0-273-79324-1
ISBN 13: 978-0-273-79324-3

## 大英图书馆出版前编目数据

本书编目记录可从大英图书馆获取
10 9 8 7 6 5 4 3 2 1
14 13 12 11 10

由Laserwords使用Times字体排版

由Courier Kendalville在美国印刷和装订

出版商政策是使用来自可持续森林的纸张。

![](img/a3e51f581794c1a71fc8822a36605679_8_0.png)

本书献给我目前和以前的C++学生。你们激励并帮助我不断完善本书。

献给Samantha、Michael和Michelle

此页故意留空

## 亲爱的读者，

许多读者对*C++程序设计导论*之前版本提出了反馈，你们的评论和建议大大改进了本书。本版在呈现、组织、示例、练习和补充材料方面进行了重大改进，包括以下内容：

- 重新组织的章节和各节以逻辑顺序呈现主题
- 许多新的有趣示例和练习激发兴趣
- 第4章引入`string`类型，使学生能够早期编写使用字符串的程序
- 每节开头的关键点突出重要概念和材料
- 每节末尾的检查点验证学生对所涵盖材料的理解

请访问www.cs.armstrong.edu/liang/cpp3e/correlation.html查看新功能完整列表以及与前一版本的对应关系。

### 有哪些新内容？

本书采用问题驱动方法教授编程，侧重于问题解决而非语法。我们通过在广泛背景中使用发人深省的问题，使入门编程变得有趣。早期章节的主线是问题解决。将引入适当的语法和库，使读者能够编写程序解决问题。为了支持以问题驱动的方式教授编程，本书提供了各种难度级别的大量问题来激励学生。为了吸引各专业的学生，问题涵盖许多应用领域，包括数学、科学、商业、金融、游戏和动画。

### 问题驱动

本书首先侧重于基础，在设计自定义类之前介绍基本编程概念和技术。循环、函数和数组的基本概念和技术是编程的基础。建立这一坚实基础，为学生学习面向对象编程和高级C++编程做好准备。

### 基础优先

本书教授C++。无论使用哪种编程语言，问题解决和编程的基础都是相同的。您可以使用任何高级编程语言（如Python、Java、C++或C#）学习编程。一旦您知道如何用一种语言编程，就很容易掌握其他语言，因为编写程序的基本技术是相同的。

教授编程的最佳方式是通过*示例*，学习编程的唯一方式是通过*实践*。基本概念通过示例解释，并提供了各种难度级别的许多练习供学生练习。在我们的编程课程中，我们在每次讲座后布置编程练习。

### 示例和练习

我们的目标是编写一本教材，通过大量有趣的示例在广泛背景中教授问题解决和编程。如果您有任何改进本书的意见或建议，请给我发邮件。

此致，

Y. Daniel Liang
y.daniel.liang@gmail.com
www.cs.armstrong.edu/liang
www.pearsoninternationaleditions.com/liang

