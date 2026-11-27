
# 从零开始学 C++：早期对象

第七版

![](img/c9f24889fd2f47832bbfd58a740f2229_0_0.png)

Tony Gaddis • Judy Walters • Godfrey Muganda

Addison-Wesley

Boston, Columbus, Indianapolis, New York, San Francisco, Upper Saddle River
Amsterdam, Cape Town, Dubai, London, Madrid, Milan, Munich, Paris, Montreal, Toronto
Delhi, Mexico City, Sao Paulo, Sydney, Hong Kong, Seoul, Singapore, Taipei, Tokyo

主编：Michael Hirsch
编辑助理：Stephanie Selinger
市场总监：Margaret Whipple
市场协调员：Kathryn Ferranti
执行编辑：Jeffrey Holcomb
制作项目经理：Heather McNally
高级制造采购员：Carol Melville
市场经理：Ginny Michaud
美术总监：Linda Dyer
封面及内页设计师：Joyce Cosentino Wells
封面艺术：... 2010 Dmitry
可用性项目经理：Kaitlyn Boller
全方位项目管理：Peggy Keller, Aptara®, Inc.
排版：Aptara®, Inc.
副本编辑：Evelyn Perricone

本教材中从其他来源借用并经许可复制的致谢内容出现在正文的相应页面上。

Microsoft® 和 Windows® 是 Microsoft Corporation 在美国及其他国家的注册商标。屏幕截图和图标经 Microsoft Corporation 许可重印。本书未获得 Microsoft Corporation 的赞助、认可或与其有关联。

本书中介绍的程序和应用程序因其教学价值而被收录。它们经过仔细测试，但不保证用于任何特定目的。出版商不提供任何保证或陈述，也不对程序或应用程序承担任何责任。

版权所有 © 2011, 2008, 2006, 2005, Pearson Education, Inc.，以 Addison-Wesley 名义出版
501 Boylston Street, Suite 900, Boston,
Massachusetts 02116。版权所有。
在美国制造。
本出版物受版权保护，在未获得出版商许可之前，不得以任何形式或手段（包括电子、机械、影印、录制或其他方式）进行禁止的复制、存储在检索系统中或传输。如需获取使用本作品材料的许可，请向 Pearson Education, Inc. 权限部门提交书面请求，地址：501 Boylston Street, Suite 900, Boston, Massachusetts 02116。

制造商和卖家用于区分其产品的许多名称均声称为商标。当这些名称出现在本书中，且出版商知悉商标主张时，这些名称已以首字母大写或全大写形式印刷。

## 美国国会图书馆出版数据

加迪斯，托尼。
《从零开始学 C++：早期对象》 / 托尼·加迪斯，朱迪·沃尔特斯，戈弗雷·穆冈达。
—第七版。
p. cm.
包含参考文献和索引。
ISBN-10: 0-13-607774-9 (alk. paper)
1. C++（计算机程序设计语言）I. 沃尔特斯，朱迪。II. 穆冈达，戈弗雷。III. 书名。
QA76.73.C153G33 2010
005.133—dc22

Addison-Wesley 是 PEARSON 的一个品牌。

www.pearsonhighered.com

ISBN 10: 0-13-607774-9
ISBN 13: 978-0-13-607774-9

## 目录概览

- 前言
- 第1章 计算机与编程简介
- 第2章 C++ 简介
- 第3章 表达式与交互性
- 第4章 决策结构
- 第5章 循环结构
- 第6章 函数
- 第7章 类与对象简介
- 第8章 数组
- 第9章 查找、排序与算法分析
- 第10章 指针
- 第11章 类与面向对象编程进阶
- 第12章 字符、字符串与 string 类进阶
- 第13章 高级文件与 I/O 操作
- 第14章 递归
- 第15章 多态性与虚函数
- 第16章 异常、模板与标准模板库 (STL)
- 第17章 链表
- 第18章 栈与队列
- 第19章 二叉树
- 附录 A：ASCII 字符集
- 附录 B：运算符优先级与结合性
- 索引

学生光盘 以下附录位于附带的学生光盘中。

- 附录 C：面向对象编程简介
- 附录 D：在类设计中使用 UML
- 附录 E：命名空间
- 附录 F：传递命令行参数
- 附录 G：头文件与库函数参考
- 附录 H：二进制数与位运算
- 附录 I：C++ 强制类型转换与运行时类型识别
- 附录 J：多源文件程序
- 附录 K：多重继承与虚拟继承
- 附录 L：MinGW C++ 编译器与 wxDev-C++ IDE 简介
- 附录 M：Microsoft Visual C++ 2008 Express Edition 简介
- 附录 N：.NET 与托管 C++
- 附录 O：流程图简介
- 附录 P：检查点问题答案
- 附录 Q：奇数复习题答案

## 目录

### 前言

### 第1章 计算机与编程简介

- 1.1 为什么要编程？
- 1.2 计算机系统：硬件与软件
- 1.3 程序与编程语言
- 1.4 程序由什么组成？
- 1.5 输入、处理与输出
- 1.6 编程过程
- 1.7 综合实践：你好，我

### 第2章 C++ 简介

- 2.1 C++ 程序的组成部分
- 2.2 cout 对象
- 2.3 #include 预处理指令
- 2.4 标准与非标准 C++
- 2.5 变量、常量与赋值语句
- 2.6 标识符
- 2.7 整型数据类型
- 2.8 char 数据类型
- 2.9 C++ string 类
- 2.10 浮点数据类型
- 2.11 bool 数据类型
- 2.12 确定数据类型的大小
- 2.13 变量赋值与初始化进阶
- 2.14 作用域
- 2.15 算术运算符
- 2.16 注释
- 2.17 软件工程聚焦：编程风格
- 2.18 综合实践：微笑！

### 第3章 表达式与交互性

- 3.1 int 对象
- 3.2 数学表达式
- 3.3 隐式类型转换
- 3.4 显式类型转换
- 3.5 溢出与下溢
- 3.6 命名常量
- 3.7 多重与组合赋值
- 3.8 输出格式化
- 3.9 使用字符与字符串对象
- 3.10 使用 C 字符串
- 3.11 更多数学库函数
- 3.12 文件简介
- 3.13 调试聚焦：手动跟踪程序
- 3.14 绿田景观案例研究 — 第1部分
- 3.15 综合实践：单词游戏

### 第4章 决策结构

- 4.1 关系运算符
- 4.2 `if` 语句
- 4.3 `if/else` 语句
- 4.4 `if/else if/else` 语句
- 4.5 菜单驱动程序
- 4.6 嵌套 `if` 语句
- 4.7 逻辑运算符
- 4.8 验证用户输入
- 4.9 变量定义与作用域进阶
- 4.10 比较字符与字符串
- 4.11 条件运算符
- 4.12 `switch` 语句
- 4.13 枚举数据类型
- 4.14 测试文件打开错误
- 4.15 测试与调试聚焦：验证输出结果
- 4.16 绿田景观案例研究 — 第2部分
- 4.17 综合实践：算命先生

### 第5章 循环结构

- 5.1 自增与自减运算符
- 5.2 循环简介：while 循环
- 5.3 使用 while 循环进行输入验证
- 5.4 计数器
- 5.5 do-while 循环
- 5.6 for 循环
- 5.7 保持运行总计
- 5.8 哨兵
- 5.9 使用循环从文件读取数据
- 5.10 软件工程聚焦：决定使用哪种循环
- 5.11 嵌套循环
- 5.12 跳出循环
- 5.13 continue 语句
- 5.14 测试与调试聚焦：创建良好的测试数据
- 5.15 中央山地信用合作社案例研究
- 5.16 综合实践：多彩的世界

### 第6章 函数

- 6.1 模块化编程
- 6.2 定义和调用函数
- 6.3 函数原型
