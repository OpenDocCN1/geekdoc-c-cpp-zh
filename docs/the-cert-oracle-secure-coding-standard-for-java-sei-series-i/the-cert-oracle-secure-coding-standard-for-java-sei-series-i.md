# CERT® Oracle® Java 安全编码标准






![](img/b6259be037f5d5ecef45363bf3556257_0_0.png)




![](img/b6259be037f5d5ecef45363bf3556257_2_0.png)



























献给我已故的妻子 Ann，感谢她多年来的爱、帮助和支持。
—Fred Long

献给我的父母 Deepak Mohindra、祖母 Shashi Mohindra，以及我们非常活泼、有斑点的达尔马提亚犬 Google。
—Dhruv Mohindra

献给我的妻子 Alice，感谢她让这本书变得有价值，以及我的父母 Bill 和 Lois，感谢他们使这本书成为可能。
—David Svoboda

献给我的妻子 Rhonda，以及我们的孩子 Chelsea 和 Jordan。
—Robert C. Seacord

献给 Libby，她让一切变得有价值。
—Dean Sutherland

此页故意留空


本页故意留空

## 序

*詹姆斯·高斯林*

几十年来，计算机系统的安全问题一直很严重。过去十年来，对网络及其连接计算机的依赖激增，使这一问题上升到战略高度。在最初设计 Java 时，安全处理就是一个关键组成部分。在那之后的多年里，所有构建的各种标准库、框架和容器也都必须处理安全问题。在 Java 世界中，安全不被视为附加功能。它是一种无处不在的思维方式。那些忘记以安全心态思考的人最终会陷入麻烦。

但仅仅因为设施存在，并不意味着安全是自动保障的。多年来，一套标准实践不断发展。CERT® Oracle® Secure Coding Standard for Java™ 是这些实践的汇编。这些不是理论研究论文或产品营销文案。这些都是严肃的、关键任务的、经过实战检验的、企业级的内容。

本页故意留空

## 前言

在 Java 编程语言中，安全编程的一个基本要素是有据可查且可强制执行的编码标准。CERT Oracle Secure Coding Standard for Java 为 Java 编程语言中的安全编程提供了规则。这些规则的目标是消除可能导致可利用漏洞的不安全编码实践。应用安全编码标准可以构建更高质量的系统，这些系统安全、可靠、可依赖、强健、有弹性、可用且易于维护，并可用作评估源代码这些属性的度量标准（使用手动或自动化流程）。

此编码标准影响使用 Java 编程语言开发的广泛软件系统。

### 范围

CERT Oracle Secure Coding Standard for Java 侧重于 Java Standard Edition 6 平台 (Java SE 6) 环境，并包含使用 Java 编程语言和库进行安全编程的规则。《Java 语言规范》第 3 版 [JLS 2005] 规定了 Java 编程语言的行为，并作为制定本标准的主要参考。本编码标准还涉及 Java SE 7 平台的新功能。主要，这些功能为同时存在于 Java SE 6 和 Java SE 7 平台的安全编码问题提供了替代的合规解决方案。

C 和 C++ 等语言允许未定义、未指定或由实现定义的行为，当程序员对 API 或语言构造的底层行为做出错误假设时，这可能导致漏洞。《Java 语言规范》进一步标准化了语言要求，因为 Java 旨在成为“一次编写，到处运行”的语言。即便如此，某些行为仍由 Java 虚拟机 (JVM) 或 Java 编译器的实现者自行决定。本标准识别此类语言特性，并演示避免它们的安全编码实践。

仅关注语言问题并不等同于编写安全软件。Java 应用程序编程接口 (API) 中的设计缺陷有时会导致其弃用。在其他时候，API 或相关文档可能被编程社区错误解读。本标准识别此类有问题的 API，并强调其正确用法。还包括常用的有缺陷设计模式（反模式）和惯用法的示例。

Java 语言、其核心和扩展 API 以及 JVM 提供了安全功能，例如安全管理器、访问控制器、加密、自动内存管理、强类型检查和字节码验证。这些功能为大多数应用程序提供了足够的安全性，但其正确使用至关重要。本标准强调与安全架构相关的陷阱和注意事项，并强调其正确实现。遵守本标准可保障受信任程序的机密性、完整性和可用性 (CIA)，并有助于消除可能导致拒绝服务攻击、时间检查到时间使用攻击、信息泄露、错误计算和权限提升的可利用安全缺陷。

符合本标准的软件为其用户提供了定义细粒度安全策略的能力，并可以在不可信系统上安全执行受信任的移动代码，或在受信任系统上安全执行不可信的移动代码。

### 包含的库

此安全编码标准主要解决适用于 lang 和 util 库，以及 Collections、Concurrency Utilities、Logging、Management、Reflection、Regular Expressions、Zip、I/O、JMX、JNI、Math、Serialization 和 XML JAXP 库的安全问题。本标准避免包含已修复的公开漏洞或缺乏安全影响的漏洞。仅当功能漏洞很可能高频发生、引起重大安全顾虑或影响依赖核心平台的大多数 Java 技术时，才会包含该漏洞。本标准不仅限于特定于 Core API 的安全问题，还包括与标准扩展 API (javax 包) 相关的重要安全问题。




## 未解决的问题

以下问题未由本标准解决：

- **设计和架构。** 本标准假设产品的设计和架构是安全的——也就是说，产品不存在会危及其安全性的设计级漏洞。

- **内容。** 本编码标准不涉及仅特定于某个基于 Java 的平台的问题，而是广泛适用于所有平台。例如，仅适用于 Java Micro Edition (ME) 或 Java Enterprise Edition (EE) 而不适用于 Java SE 的规则通常不予包含。在 Java SE 中，涉及用户界面（用户界面工具包）或用于提供声音、图形渲染、用户账户访问控制、会话管理、身份验证和授权等功能的 Web 接口的 API 超出了本标准的范围。然而，这并不妨碍本标准讨论联网 Java 系统，考虑到不当输入验证和注入缺陷所带来的风险，并提出适当的缓解策略。

- **编码风格。** 编码风格问题具有主观性；已被证明不可能就适当的风格规则达成共识。因此，CERT® Oracle® Secure Coding Standard for Java™ 仅建议用户定义风格规则并一致地应用这些规则；强制使用任何特定编码风格的建议被故意省略。一致应用编码风格的最简单方法是使用代码格式化工具。许多集成开发环境（IDE）提供此类功能。

- **工具。** 作为联邦资助的研究与开发中心（FFRDC），软件工程研究所（SEI）无立场推荐特定供应商或工具来强制执行所采用的限制。本文档的用户可以自由选择工具；鼓励供应商提供工具来强制执行这些规则。

- **有争议的规则。** 一般来说，CERT 安全编码标准试图避免包含缺乏广泛共识的有争议规则。

## 受众

CERT® Oracle® Secure Coding Standard for Java™ 主要面向 Java 语言程序的开发人员。虽然本标准侧重于 Java Platform SE 6，但对于使用 Java ME 或 Java EE 以及其他 Java 语言版本的 Java 开发人员，也应具有参考价值（尽管不完整）。

虽然主要为安全系统而设计，但本标准也有助于实现其他质量属性，例如安全性、可靠性、可依赖性、健壮性、恢复力、可用性和可维护性。本标准还可由以下人员使用：

- 分析器工具的开发人员，他们希望诊断不安全或不符合规范的 Java 语言程序
- 软件开发经理、软件采购人员或其他软件开发和采购专家，以制定一套强制性的安全编码标准
- 教育工作者，作为教授 Java 安全编码的软件安全课程的主要或次要教材

本标准中的规则可以通过特定于组织的规则进行扩展。但是，程序必须遵守现有规则才能被视为符合标准。

必须开发培训，以教育软件专业人员关于安全编码标准的适当应用。通过考试后，这些受过培训的程序员还可以获得安全编码专业人员认证。

## 内容和组织

本标准由一个介绍章节和包含特定主题领域规则的 17 个章节组成。每个规则章节包含该部分的规则列表以及规则的风险评估摘要。还有一个通用术语表和参考文献。本序言旨在首先阅读，随后阅读介绍章节。规则章节可以按任何顺序阅读，或根据需要用作参考材料。规则在每个章节中松散组织，但一般来说，也可以按任何顺序阅读。

规则具有一致的结构。每个规则都有一个唯一标识符，包含在标题中。规则标题和介绍性段落定义了符合性要求。随后通常是一个或多个不合规代码示例及相应的合规解决方案。每个规则还包括特定于该规则的风险评估和参考文献。在适用时，规则还列出来自以下来源的相关漏洞和相关指南：

- The CERT® C Secure Coding Standard [Seacord 2008]
- The CERT® C++ Secure Coding Standard [CERT 2011]
- ISO/IEC TR 24772. Information Technology—Programming Languages—Guidance to Avoiding Vulnerabilities in Programming Languages through Language Selection and Use [ISO/IEC TR 24772:2010]
- MITRE CWE [MITRE 2011]
- Secure Coding Rules for the Java Programming Language, version 3.0 [SCG 2009]
- The Elements of Java™ Style [Rogue 2000]

## 标识符

每个规则都有一个由三部分组成的唯一标识符：

- 三个字母的助记符，代表标准的章节，用于将相似规则分组并使其更易于查找。

- 00 到 99 范围内的两位数字数值，确保每个规则都有唯一标识符。

- 字母 J，表示这是 Java 语言规则，并包含在内以防止与其他语言的 CERT 安全编码标准中的类似规则产生歧义。

标识符可由静态分析工具用于在诊断消息中引用特定规则，或作为规则标题的简写。

## 系统质量

安全性是选择和应用编码标准时必须考虑的许多系统属性之一。其他感兴趣的属性包括安全性、可移植性、可靠性、可用性、可维护性、可读性和性能。

这些属性中的许多以有趣的方式相互关联。例如，可读性是可维护性的一个属性，两者在限制维护期间引入可能导致安全缺陷或可靠性问题的缺陷方面都很重要。此外，可读性有助于安全官员进行代码检查。可靠性和可用性需要适当的资源管理，这也有助于系统的安全性和安全性。性能和安全性等系统属性往往存在冲突，需要进行权衡。

安全编码标准的目的是促进软件安全。然而，由于安全性与其他系统属性之间的关系，编码标准可能包括主要涉及其他系统属性但也对安全性有重大影响的要求和建议。

## 优先级和级别

每个规则都有分配的优先级。优先级是基于失效模式、影响和关键性分析（FMECA）[IEC 60812] 的度量指标分配的。每个规则在 1 到 3 的量表上分配三个值，用于

- 严重性——忽略规则的后果有多严重：
  - 1 = 低（拒绝服务攻击，异常终止）
  - 2 = 中（数据完整性违规，无意信息泄露）
  - 3 = 高（运行任意代码，特权升级）

- 可能性——违反规则引入的缺陷导致可利用漏洞的可能性有多大：
  - 1 = 不太可能
  - 2 = 可能
  - 3 = 很可能

- 修复成本——修复现有代码以符合规则的成本有多高：
  - 1 = 高（手动检测和纠正）
  - 2 = 中（自动检测和手动纠正）
  - 3 = 低（自动检测和纠正）

每个规则的三个值相乘。这个乘积提供了一个可用于优先规则应用的度量。这些乘积范围从 1 到 27。优先级在 1 到 4 范围内的规则是 3 级规则，6 到 9 是 2 级，12 到 27 是 1 级。因此，可以通过实现某个级别中的所有规则来声称符合 1 级、2 级或完全符合（3 级）标准，如图 P–1 所示。

![](img/b6259be037f5d5ecef45363bf3556257_24_0.png)

图 P–1. 级别和优先级范围





该指标主要针对修复项目设计，不适用于按照标准实施的新开发工作。

## 符合性测试

软件系统可以验证为符合 The CERT® Oracle® Secure Coding Standard for Java™。

## 规范性文本与非规范性文本

此编码标准的部分内容旨在具有规范性；其他部分旨在作为良好建议。这些规则中的规范性陈述是符合标准的要求。规范性陈述使用祈使语气，如“must”、“shall”和“require”。每条规则的规范性部分必须可分析，尽管对某些规则来说自动分析不可行且非必须。

规则的非规范性部分描述良好实践或有用建议。非规范性陈述不确立符合性要求。非规范性陈述使用诸如“should”的动词，或诸如“is recommended”或“is good practice”的短语。规则的非规范性部分可能不适合自动检查，因为在现有代码上应用此类检查可能会报告过多的假阳性。在分析新代码（即按照此编码标准开发的代码）时，针对这些非规范性部分的自动检查器可能有用。

此标准中的所有规则都具有规范性组成部分。仅在以下情况下提供非规范性建议：

- 存在可遵循的公认良好实践
- 该规则描述了一种方法，如果普遍遵循，将避免规则规范性部分适用的违规情况，并且在规则规范性部分不适用的代码上应用时也无害

完全非规范性的指南被排除在此编码标准之外。然而，本书作者已尽善意努力发布这些指南。

## 自动化分析

为确保源代码符合此安全编码标准，有必要检查规则违规情况。最有效的检查手段是使用一个或多个分析工具（分析器）。当某条规则无法由工具检查时，需要进行人工审查。

此标准中的许多规则提供了一些指示，说明现有分析器是否可以诊断规则的违规情况，甚至说明该规则对自动化分析的友好程度。此信息必然是暂时的，因为现有分析器在不断发展，新分析器也在不断开发。

在选择源代码分析工具时，理想情况下工具应能尽可能多地强制执行本文档中的规则。并非所有规则都可由自动化分析工具强制执行；有些规则需要人工检查。

## 完整性与健全性

在最大程度上，分析器应针对可强制执行的规则既完整又健全。如果分析器不会给出假阴性结果（即能够在整个程序中找到某条规则的所有违规情况），则认为该分析器是健全的（针对特定规则）。如果分析器不会发出假阳性结果或误报，则认为该分析器是完整的。给定规则的可能性概述于表 P–1 中。

## 表 P–1. 健全性与完整性

| | | 假阳性 |
|---|---|---|
| | | Y | N |
| 假阴性 | N | 带有假阳性的健全 | 完整且健全 |
| | Y | 带有假阳性的不健全 | 不健全 |

假阳性率高的工具会导致开发人员浪费时间，他们可能会对结果失去兴趣，从而无法从淹没在噪音中的真实缺陷中获益。假阴性数量多的工具会漏掉许多应当发现的缺陷，并可能造成虚假的安全感。在实践中，工具需要在两者之间取得平衡。

在尽量减少假阳性和假阴性方面存在许多权衡。显然，尽量减少两者更好，并且有许多技术和算法在某种程度上可以同时做到这两点。

分析器是受信任的进程，意味着依赖于工具的输出。因此，开发人员必须确保这种信任是有道理的。理想情况下，这应通过工具供应商运行适当的验证测试来实现。虽然可以使用验证套件来测试分析器，但目前不存在正式的验证方案。

## CERT 源代码分析实验室

CERT 创建了源代码分析实验室（SCaLE），它提供针对 CERT 安全编码标准的软件系统符合性测试，包括 The CERT Oracle Secure Coding Standard for Java。

SCaLE 使用多个分析器评估客户端源代码，包括静态分析工具、动态分析工具和模糊测试。CERT 将安全编码规则的任何违规情况报告给开发人员。开发人员可以修复并重新提交软件以供重新评估。

在开发人员解决了这些发现，并且 SCaLE 团队确定测试的产品版本符合标准后，CERT 向开发人员颁发证书，并将系统列入符合性系统注册表中。

软件系统的成功符合性测试表明 SCaLE 分析未能检测出 CERT 安全编码标准定义的规则违规情况。成功的符合性测试并不保证这些规则未被违反，也不保证软件完全且永久安全。SCaLE 不会针对未知的代码相关漏洞、高级别设计和架构缺陷、代码的运行环境或代码的可移植性进行测试。符合性软件系统仍可能不安全，例如，如果软件实现了不安全的设计或架构。

此标准中的某些规则包括带有讨论的枚举异常，说明每个异常适用的条件。当开发人员引用枚举异常作为偏离规则的理由时，他们必须在偏离点或其附近的代码中记录相关异常。最低可接受的文档形式是包含所声称异常标识符的样式化注释，如本示例所示：

```
// MET12-EX0 applies here
```

作者目前正在开发一组 Java 注释，允许程序员以既人类可读又可供静态分析工具访问的形式指示此类异常。为了符合性测试目的，是否在任何特定情况下适用异常由 SCaLE 分析员决定。

## 第三方库

静态分析工具（例如分析 Java 字节码的 FindBugs）通常可以在第三方库中发现此安全编码标准的违规情况，而不仅仅是自定义代码。第三方库中的安全编码规则违规情况的处理方式与出现在自定义代码中的情况相同。

不幸的是，开发人员并不总是能够修改第三方库代码，甚至可能无法说服供应商修改代码。这意味着，除非消除问题（可能通过用另一个库或自定义开发的代码替换该库）或记录偏差，否则系统无法通过符合性测试。第三方库代码的偏差程序与自定义代码相同——即，开发人员必须证明违规情况不会导致漏洞。然而，成本可能不同。对于自定义代码，修复问题可能更经济，而对于第三方库，记录偏差可能更容易。

### 符合性测试过程

对于每个安全编码标准，源代码针对标准中的每条规则被认定为可证明不符合、符合或可证明符合。

- 可证明不符合。如果发现一条或多条规则违规且未允许任何偏差，则代码可证明不符合。
- 符合。如果未识别出任何规则违规，则代码符合。
- 可证明符合。如果代码已验证在所有可能情况下都遵守该规则，则代码可证明符合。

### 偏差程序

严格遵守所有规则不太可能；因此，与特定规则违规相关的偏差是必要的。当真阳性发现被公认为规则违规但代码仍被认定为安全时，可以使用偏差。这可能是软件设计或架构特征的结果，也可能是因为特定违规出于安全编码标准未预料到的有效原因而发生。在这方面，偏差程序允许安全编码规则过于严格的可能性。偏差不能出于性能、可用性或实现系统中其他不符合性属性的原因而使用。成功通过符合性测试的软件系统不得呈现由编码错误导致的已知漏洞。

偏差请求由首席评估员评估；如果开发人员能提供足够证据表明偏差不会引入漏洞，则偏差请求被接受。偏差应尽量少用，因为修复编码错误几乎总是比证明编码错误不会导致漏洞更容易。

评估过程完成后，一份详细说明代码相对于安全编码标准中相应规则的符合性或不符合性的报告将提供给开发人员。

### CERT SCaLE 徽章

被 CERT 认定符合安全编码标准的软件开发人员可以使用图 P–2 中所示的徽章来描述符合性软件，在



开发者网站。印章必须专门关联到通过符合性测试的软件，而不得应用于未经测试的产品、公司或组织。

![](img/b6259be037f5d5ecef45363bf3556257_29_0.png)

图 P-2. CERT SCALE 印章

除非满足以下条件的补丁，否则软件在被指定为符合性后的任何修改都会使符合性指定失效。在该软件重新测试并被确定为符合性之前，新软件不得与 CERT SCALE 印章关联。

满足以下所有三个条件的补丁不会使符合性指定失效：

- The patch is necessary to fix a vulnerability in the code or is necessary for the maintenance of the software.
- 该补丁是修复代码中漏洞所必需的，或是软件维护所必需的。
- The patch does not introduce new features or functionality.
- 该补丁不引入新功能或特性。
- The patch does not introduce a violation of any of the rules in the secure coding standard to which the software has been determined to conform.
- 该补丁不引入违反软件已确定符合的安全编码标准中的任何规则。

使用 CERT SCALE 印章的前提是组织与卡内基梅隆大学签订服务协议，且软件被 CERT 指定为符合性。有关更多信息，请发送电子邮件至 securecoding@cert.org。

This page intentionally left blank

本页故意留空

## Acknowledgments

## 致谢

Thanks to everyone who has contributed to making this effort a success.

感谢所有为使此工作取得成功做出贡献的人。

## Contributors

## 贡献者

Siddarth Adukia, Lokesh Agarwal, Ron Bandes, Scott Bernett, Kalpana Chatnani, Steve Christy, Jose Sandoval Chaverri, Tim Halloran, Thomas Hawtin, Fei He, Ryan Hoffer, Sam Kaplan, Georgios Katsis, Lothar Kimminger, Bastian Marquis, Michael Kross, Masaki Kubo, Christopher Leonavicius, Bocong Liu, Efstathios Mertikas, Aniket Mokashi, David Neville, Todd Nowacki, Vishal Patel, Jonathan Paulson, Justin Pincar, Michael Rosenman, Brendan Salsbury, Eric Schwelm, Tamir Sen, Philip Shirey, Jagadish Shrinivasavadhani, Robin Steiger, Yozo Toda, Kazuya Togashi, John Truelove, Theti Tsiamplai, Tim Wilson, and Weam Abu Zaki.

## Reviewers

## 审稿人

Daniel Bögner, James Baldo Jr., Hans Boehm, Joseph Bowbeer, Mark Davis, Sven Dietrich, Will Dormann, Chad R. Dougherty, Holger Ebel, Paul Evans, Hari Gopal, Klaus Havelund, David Holmes, Bart Jacobs, Sami Koivu, Niklas Matthies, Bill Michell, Philip Miller, Nick Morrott, Attila Mravik, Tim Peierls, Kirk Sayre, Thomas Scanlon, Steve Scholnick, Alex Snaps, David Warren, Ramon Waspiitz, and Kenneth A. Williams.

## Editors

## 编辑

Pamela Curtis, Shannon Haas, Carol Lallier, Tracey Tamules, Melanie Thompson, Paul Ruggerio, and Pennie Walters.

### Addison-Wesley

### Addison-Wesley

Kim Boedigheimer, John Fuller, Stephane Nakib, Peter Gordon, Chuti Prasertsith, and Elizabeth Ryan.

### Special Thanks

### 特别感谢

Archie Andrews, David Biber, Kim Boedigheimer, Peter Gordon, Frances Ho, Joe Jarzombek, Jason McNatt, Stephane Nakib, Rich Pethia, and Elizabeth Ryan.

## About the Authors

## 关于作者

![](img/b6259be037f5d5ecef45363bf3556257_33_0.png)

Fred Long is a senior lecturer and director of learning and teaching in the Department of Computer Science, Aberystwyth University in the United Kingdom.

弗雷德·朗（Fred Long）是英国阿伯里斯特威斯大学计算机科学系的高级讲师兼学习与教学主任。

He lectures on formal methods, Java, C++, and C programming paradigms and programming-related security issues. He is chairman of the British Computer Society's Mid-Wales Sub-Branch.

他讲授形式化方法、Java、C++ 和 C 编程范式以及与编程相关的安全问题。他是英国计算机学会中威尔士分会的主席。

Fred has been a Visiting Scientist at the Software Engineering Institute since 1992. Recently, his research has involved the investigation of vulnerabilities in Java.

弗雷德自 1992 年起一直是软件工程研究所的访问科学家。最近，他的研究涉及调查 Java 中的漏洞。

![](img/b6259be037f5d5ecef45363bf3556257_33_1.png)

Dhruv Mohindra is a senior software engineer at Persistent Systems Limited, India, where he develops monitoring software for widely used enterprise servers. He has worked for CERT at the Software Engineering Institute and continues to collaborate to improve the state of security awareness in the programming community.

德鲁夫·莫欣德拉（Dhruv Mohindra）是印度 Persistent Systems Limited 公司的高级软件工程师，在那里他为广泛使用的企业服务器开发监控软件。他曾在软件工程研究所的 CERT 工作，并继续合作以提高编程社区的安全意识水平。

Dhruv has also worked for Carnegie Mellon University, where he obtained his master of science degree in information security policy and management. He holds an undergraduate degree in computer engineering from Pune University, India, where he researched with Calsoft, Inc., during his academic pursuit.

德鲁夫还曾在卡内基梅隆大学工作，在那里他获得了信息安全政策与管理硕士学位。他拥有印度浦那大学的计算机工程本科学位，在学术追求期间，他曾与 Calsoft, Inc. 合作研究。

A writing enthusiast, Dhruv occasionally contributes articles to technology magazines and online resources. He brings forth his experience and learning from developing and securing service oriented applications, server monitoring software, mobile device applications, web-based data miners, and designing user-friendly security interfaces.

一位写作爱好者，德鲁夫偶尔会为技术杂志和在线资源撰稿。他将自己在开发和保护面向服务的应用程序、服务器监控软件、移动设备应用程序、基于 Web 的数据挖掘器以及设计用户友好的安全界面方面的经验和学习成果带给读者。

![](img/b6259be037f5d5ecef45363bf3556257_34_0.png)

Robert C. Seacord is a computer security specialist and writer. He is the author of books on computer security, legacy system modernization, and component-based software engineering.

罗伯特·C·西考德（Robert C. Seacord）是一名计算机安全专家和作家。他是计算机安全、旧系统现代化和基于组件的软件工程方面书籍的作者。

Robert manages the Secure Coding Initiative at CERT, located in Carnegie Mellon's Software Engineering Institute in Pittsburgh, Pennsylvania. CERT, among other security-related activities, regularly analyzes software vulnerability reports and assesses the risk to the Internet and other critical infrastructure.

罗伯特在卡内基梅隆大学位于宾夕法尼亚州匹兹堡的软件工程研究所的 CERT 管理安全编码计划。CERT 除了其他安全相关活动外，还定期分析软件漏洞报告并评估对互联网和其他关键基础设施的风险。

Robert is an adjunct professor in the Carnegie Mellon University School of Computer Science and is in the Information Networking Institute.

罗伯特是卡内基梅隆大学计算机科学学院的兼职教授，并隶属于信息网络研究所。

Robert started programming professionally for IBM in 1982, working in communications and operating system software, processor development, and software engineering. Robert also has worked at the X Consortium, where he developed and maintained code for the Common Desktop Environment and the X Window System.

罗伯特于 1982 年开始为 IBM 专业编程，从事通信和操作系统软件、处理器开发以及软件工程工作。罗伯特还曾在 X 联盟工作，在那里他开发和维护了通用桌面环境和 X 窗口系统的代码。

Robert has a bachelor's degree in computer science from Rensselaer Polytechnic Institute.

罗伯特拥有伦斯勒理工学院的计算机科学学士学位。

![](img/b6259be037f5d5ecef45363bf3556257_34_1.png)

**Dean F. Sutherland** is a senior software security engineer at CERT. Dean received his Ph.D. in software engineering from Carnegie Mellon in 2008. Before his return to academia, he spent 14 years working as a professional software engineer at Tartan, Inc. He spent the last six of those years as a senior member of the technical staff and a technical lead for compiler back-end technology. He was the primary active member of the corporate R&D group, was a key ignitator of the design and deployment of a new software development process for Tartan, led R&D projects, and provided both technical and project leadership for the 12-person compiler back-end group.

**迪恩·F·萨瑟兰（Dean F. Sutherland）** 是 CERT 的高级软件安全工程师。迪恩于 2008 年获得卡内基梅隆大学的软件工程博士学位。在重返学术界之前，他在 Tartan, Inc. 工作了 14 年，担任专业软件工程师。他在那些年份中的最后六年担任技术人员高级成员和编译器后端技术的技术负责人。他是公司研发小组的主要活跃成员，是为 Tartan 设计和部署新软件开发流程的关键推动者，领导了研发项目，并为 12 人的编译器后端小组提供了技术和项目领导力。

![](img/b6259be037f5d5ecef45363bf3556257_34_2.png)

**David Svoboda** is a software security engineer at CERT. David has been the primary developer on a diverse set of software development projects at Carnegie Mellon since 1991, ranging from hierarchical chip modeling and social organization simulation to automated machine translation (AMT). His KANTOO AMT software, developed in 1996, is still in production use at Caterpillar. He has over 13 years of Java development experience, starting with Java 2, and his Java projects include Tomcat servlets and Eclipse plug-ins.

**大卫·斯沃博达（David Svoboda）** 是 CERT 的软件安全工程师。自 1991 年以来，大卫一直是卡内基梅隆大学多样化软件开发项目的主要开发人员，项目范围从分层芯片建模和社会组织模拟到自动机器翻译（AMT）。他于 1996 年开发的 KANTOO AMT 软件仍在卡特彼勒公司投入生产使用。他拥有超过 13 年的 Java 开发经验，起步于 Java 2，他的 Java 项目包括 Tomcat servlet 和 Eclipse 插件。

groups: the JTC1/SC22/WG14 group for the C programming language and the JTC1/SC22/WG21 group for C++.

小组：用于 C 编程语言的 JTC1/SC22/WG14 小组和用于 C++ 的 JTC1/SC22/WG21 小组。

## Introduction

## 引言

Software vulnerability reports and reports of software exploitations continue to grow at an alarming rate. A significant number of these reports result in technical security alerts. To address this growing threat to corporations, educational institutions, governments, and individuals, systems must be developed that are free of software vulnerabilities.

软件漏洞报告和软件利用报告继续以惊人的速度增长。其中大量报告导致技术安全警报。为应对对企业、教育机构、政府和个人的日益增长的威胁，必须开发没有软件漏洞的系统。

Coding errors cause the majority of software vulnerabilities. For example, 64 percent of the nearly 2,500 vulnerabilities in the National Vulnerability Database in 2004 were caused by programming errors [Heffley 2004].

编码错误导致了大多数软件漏洞。例如，2004 年国家漏洞数据库中近 2500 个漏洞中有 64% 是由编程错误引起的 [Heffley 2004]。

Java is a relatively secure language. There is no explicit pointer manipulation; array and string bounds are automatically checked; attempts at referencing a null pointer are trapped; and the arithmetic operations are well defined and platform independent, as are the type conversions. The built-in bytecode verifier ensures that these checks are always in place. Moreover, Java provides comprehensive, fine-grained security mechanisms that can control access to individual files, sockets, and other sensitive resources. To take advantage of the security mechanisms, the Java Virtual Machine (JVM) must have a security manager in place. This is an ordinary Java object of class java.lang.SecurityManager (or a subclass) that can be put in place programmatically but is more commonly specified via a command-line argument.

Java 是一种相对安全的语言。没有显式指针操作；数组和字符串边界会自动检查；尝试引用空指针会被捕获；算术运算定义明确且与平台无关，类型转换也是如此。内置的字节码验证器确保这些检查始终存在。此外，Java 提供全面、细粒度的安全机制，可以控制对单个文件、套接字和其他敏感资源的访问。为了利用这些安全机制，Java 虚拟机（JVM）必须配备安全管理器。这是 java.lang.SecurityManager 类（或其子类）的普通 Java 对象，可以以编程方式设置，但更常见的是通过命令行参数指定。

Java program safety, however, can be compromised. The remainder of this chapter describes use cases under which Java programs might be exploited and examples of rules that mitigate against these attacks. Not all of the rules apply to all Java language programs; frequently, their applicability depends on how the software is deployed and assumptions concerning trust.

然而，Java 程序的安全性可能会受到破坏。本章余下部分描述了 Java 程序可能被利用的用例以及缓解这些攻击的规则示例。并非所有规则都适用于所有 Java 语言程序；通常，其适用性取决于软件的部署方式以及关于信任的假设。





## 信任错置

软件程序通常包含多个作为子系统的组件，其中每个组件在一个或多个受信任域中运行。例如，一个组件可能可以访问文件系统但无法访问网络，而另一个组件可以访问网络但无法访问文件系统。不信任分解和特权分离 [Dougherty 2009] 是安全设计模式的示例，这些模式通过使用相互不信任的组件来设计系统，从而减少以特权运行的代码量。

虽然软件组件可以遵循允许其跨越信任边界传输数据的策略，但它们无法指定给予任何组件的信任级别。应用程序的部署人员必须在系统范围安全策略的帮助下定义信任边界。安全审计人员可以使用该定义来确定软件是否充分支持应用程序的安全目标。

Java程序可以包含内部开发的代码和第三方代码。Java的设计目的是允许执行不受信任的代码；因此，第三方代码可以在其自己的受信任域中运行。此类第三方代码的公共API可以被视为信任边界。跨越信任边界的数据应当经过验证，除非生成该数据的代码提供有效性保证。当流入其信任边界的数据可以直接使用时，订阅者或客户端可以省略验证。在所有其他情况下，入站数据必须经过验证。

## 注入攻击

组件从其信任边界外部的源接收到的数据可能是恶意的，并可能导致注入攻击，如图1–1所示的场景。

![](img/b6259be037f5d5ecef45363bf3556257_36_0.png)

图1–1. 注入攻击

程序必须采取措施，确保跨越信任边界接收到的数据适当且非恶意。这些步骤可以包括以下内容：

### 验证

验证是确保输入数据落在有效程序输入的预期域内的过程。这要求输入符合类型和数值范围要求，以及类或子系统的输入不变量。

### 清理

在许多情况下，数据会直接传递给不同受信任域中的组件。数据清理是确保数据符合其传递给的子系统要求的过程。清理还涉及确保数据在跨越信任边界输出时，符合关于泄露或暴露敏感数据的安全相关要求。清理可以通过删除、替换、编码或转义字符来消除输入中的不需要字符。清理可能发生在输入之后（输入清理）或在数据传递跨越信任边界之前（输出清理）。数据清理和输入验证可以共存并相互补充。有关数据清理的更多详细信息，请参见规则IDS01-J。

### 规范化和标准化

规范化是将输入无损地减少到其等效的最简单已知形式的过程。标准化是将输入数据有损地转换为最简单已知（和预期）形式的过程。规范化和标准化必须在验证之前发生，以防止攻击者利用验证例程剥离无效字符，从而构建无效（且可能是恶意的）字符序列。有关更多信息，请参见规则IDS02-J。标准化应仅在完全组装的用户输入上执行。绝不要对部分输入进行标准化，或将标准化输入与非标准化输入组合。

接受指定命令或指令的字符串数据的复杂子系统是一个特别值得关注的问题。传递给这些组件的字符串数据可能包含可触发命令或操作的特殊字符，从而导致软件漏洞。

这些是可以解释命令或指令的组件示例：

- 操作系统命令解释器（请参见规则IDS07-J）
- 具有SQL兼容接口的数据存储库
- XML解析器
- XPath求值器
- 轻量级目录访问协议（LDAP）目录服务
- 脚本引擎
- 正则表达式（regex）编译器

当必须将数据发送到不同受信任域中的组件时，发送者必须通过对跨越信任边界流动的任何数据进行适当的编码和转义，来确保数据适合接收者的信任边界。例如，如果系统被恶意代码或数据渗透，如果系统的输出经过适当的转义和编码，许多攻击将变得无效。

## 泄露敏感数据

系统的安全策略确定哪些信息是敏感的。敏感数据可能包括用户信息，例如社会安全号码或信用卡号码、密码或私钥。当不同信任程度的组件共享数据时，数据被认为跨越了信任边界。因为Java允许不同受信任域下的组件在同一程序中相互通信，数据可以跨越信任边界传输。系统必须确保，如果该域中的授权用户不允许访问数据，则数据不会传输到不同受信任域中的组件。这可能只是不传输数据，也可能涉及从可以跨越信任边界流动的数据中过滤掉敏感数据，如图1–2所示。

Java软件组件提供了许多输出敏感信息的机会。解决敏感信息泄露缓解问题的规则包括以下内容：

| 规则 | 页码 |
| :--- | :--- |
| ERR01-J. 不允许异常暴露敏感信息 | 263 |
| FIO13-J. 不在信任边界外记录敏感信息 | 516 |
| IDS03-J. 不记录未经清理的用户输入 | 41 |
| MSC03-J. 绝不要硬编码敏感信息 | 635 |
| SER03-J. 不序列化未加密的敏感数据 | 541 |
| SER04-J. 不允许序列化和反序列化绕过安全管理器 | 546 |
| SER06-J. 在反序列化期间对私有可变组件进行防御性副本 | 551 |

![](img/b6259be037f5d5ecef45363bf3556257_38_0.png)

图1–2. 过滤数据

在Java中，接口、类和类成员（如字段和方法）都受访问控制。访问权限由访问修饰符（public、protected或private）或访问修饰符的缺失（默认访问，也称为包私有访问）来指示。

Java的类型安全意味着，声明为private或protected或具有默认（包）保护的字段不应全局可访问。然而，Java中存在一些内置漏洞，可以绕过此保护，例如滥用Java反射。对于Java专家来说，这不足为奇，因为它们有详细文档，但可能会陷害不谨慎的人。例如，声明为public的字段可以被Java程序的任何部分直接访问，并可以从Java程序的任何位置修改（除非该字段也声明为final）。显然，敏感信息不得存储在public字段中，因为任何可以访问运行该程序的JVM的人都可能泄露它。

表1-1呈现了访问控制规则的简化视图。x表示允许从该域内进行特定访问。例如，“类”列中的x表示该成员可被其声明所在的同一类中的代码访问。同样，“包”列表示该成员可从同一包中定义的任何类（或子类）访问，前提是引用类（或子类）和包含该成员的类由同一个类加载器加载。相同类加载器条件仅适用于包私有成员访问。

类和类成员应被授予尽可能最小的访问权限，以便恶意代码破坏安全的机会最小。尽可能，类应避免使用接口来暴露包含（或调用）敏感代码的方法；接口应仅允许公开可访问的方法，而此类方法是类的公共应用程序编程接口（API）的一部分。（请注意，这与Bloch推荐的为API优先使用接口的建议相反 [Bloch 2008, Item 16].）一个例外

表1-1. 访问控制规则

| 访问说明符 | 类 | 包 | 子类 | 世界 |
| :--- | :--- | :--- | :--- | :--- |
| Private | x | | | |
| 无 | x | x | x* | |
| Protected | x | x | x** | |
| Public | x | x | x | x |

*同一包中的子类也可以访问没有访问说明符（默认或包私有可见性）的成员。访问的附加要求是，子类必须由加载包含包私有成员的类的类加载器加载。不同包中的子类不能访问此类包私有成员。
**要引用protected成员，访问代码必须包含在定义protected成员的类或该定义类的子类中。子类访问不考虑子类的包位置。





这包括实现一个*不可修改*的接口，该接口公开可变对象的公共不可变视图。（参见规则 OBJ04-J。）此外，请注意，即使非 final 类的可见性是包私有的，如果它包含公共方法，它仍然容易被滥用。执行所有必要安全检查并清理所有输入的方法，也可以通过接口公开。

受保护的可访问性对于顶级类无效，尽管嵌套类可以声明为受保护。非 final 公共类的字段不得声明为受保护，以防止另一个包中的不可信代码子类化该类并访问该成员。此外，受保护的成员是类 API 的一部分，需要持续支持。规则 OBJ01-J 要求将字段声明为私有。

当类、接口、方法或字段是已发布 API 的一部分时（例如 Web 服务端点），可以将其声明为公共。其他类和成员应声明为包私有或私有。例如，对安全性不关键的类被鼓励提供公共静态工厂，以使用私有构造函数实现实例控制。

## 泄露的能力

能力是一种可传递、不可伪造的权力令牌。*能力*一词由 Dennis 和 Van Horn [Dennis 1966] 引入。它指的是引用对象及其关联访问权限集的值。在基于能力的操作系统上的用户程序必须使用能力来访问对象。

每个 Java 对象都有一个不可伪造的身份。因为 `Java ==` 运算符测试引用相等性，所以可以用来测试此身份。这种不可伪造的身份允许将对象引用用作令牌，作为执行某些操作的授权不可伪造证明 [Mettler 2010a]。

权力由对象引用体现，这些引用充当能力。权力是指运行代码可以产生的除执行无副作用计算之外的任何效果。权力不仅包括对文件或网络套接字等外部资源的影响，还包括对与程序其他部分共享的可变数据结构的影响 [Mettler 2010b]。

引用其方法可以执行敏感操作的对象可以充当能力，使持有者能够执行这些操作（或请求对象代表持有者执行这些操作）。因此，此类引用本身必须被视为敏感数据，且不得泄露给不可信代码。

泄露的能力和泄露数据的一个常见且令人惊讶的来源是内部类，它们可以访问其封闭类的所有字段。Java 字节码缺乏对内部类的内置支持；因此，内部类被编译为具有样式化名称的普通类，例如 `OuterClass$InnerClass`。因为内部类必须能够访问其封闭类的私有字段，所以在字节码中将这些字段的访问控制更改为包访问。因此，手工制作的字节码可以访问这些名义上的私有字段（有关示例，请参见“Java 字节码工程中的安全方面”[Schönefeld 2002]）。关于能力的规则包括以下内容：

| 规则 | 页码 |
| :--- | :--- |
| ERR09-J. 不允许不可信代码终止 JVM | 296 |
| MET04-J. 不要增加被覆盖或隐藏方法的可访问性 | 218 |
| OBJ08-J. 不要从嵌套类中公开外部类的敏感私有成员 | 192 |
| SEC00-J. 不允许特权块跨越信任边界泄露敏感信息 | 570 |
| SEC04-J. 使用安全管理器检查保护敏感操作 | 582 |
| SER08-J. 在从特权上下文反序列化之前尽量减少特权 | 558 |

## 拒绝服务

拒绝服务攻击试图使计算机资源对其预期用户不可用或可用性不足。此类攻击通常比桌面应用程序更令人担忧的是持久的服务器类型系统；尽管如此，拒绝服务问题可能出现在所有类别的应用程序中。

### 通过资源耗尽的拒绝服务

当资源使用量与导致资源使用的输入数据相比不成比例地大时，可能会发生拒绝服务。检查输入是否存在过度资源消耗对于期望用户处理资源相关问题的客户端软件来说可能是不合理的。然而，即使是此类客户端软件，也应该检查可能导致持久拒绝服务的输入，例如填满文件系统。《Java 编程语言安全编码指南》[SCG 2009] 列出了一些可能攻击的示例：

- 为矢量图形（例如 SVG 和字体文件）请求大图像大小
- "Zip 炸弹"，其中小文件（例如 ZIP、GIF 或 gzip 编码的 HTML 内容）在解压缩时由于极端压缩而消耗过多资源
- "Billion laughs 攻击"，其中 XML 实体扩展导致 XML 文档在解析期间显著增长。可以通过设置 XMLConstants.FEATURE_SECURE_PROCESSING 功能来强制执行合理限制来缓解此问题
- 使用过多磁盘空间
- 将许多具有相同哈希码的键插入哈希表，从而触发最坏情况性能（O(n^2)）而非平均情况性能（O(n)）
- 发起许多连接，服务器为每个连接分配大量资源（例如传统的 SYN 洪水攻击）

关于由资源耗尽导致的拒绝服务攻击及其预防的规则包括以下内容：

| 规则 | 页码 |
| :--- | :--- |
| FIO03-J. 终止前删除临时文件 | 483 |
| FIO04-J. 不再需要资源时关闭资源 | 487 |
| FIO07-J. 不要让外部进程在输入和输出流上阻塞 | 500 |
| FIO14-J. 程序终止时执行适当清理 | 519 |
| IDS04-J. 限制传递给 ZipInputStream 的文件大小 | 43 |
| MET12-J. 不要使用终结器 | 248 |
| MSC04-J. 不要泄露内存 | 638 |
| MSC05-J. 不要耗尽堆空间 | 647 |
| SER10-J. 避免序列化期间的内存和资源泄漏 | 563 |
| TPS00-J. 在流量突增期间使用线程池以实现服务优雅降级 | 418 |
| TPS01-J. 不要在有界线程池中执行相互依赖的任务 | 421 |
| VNA03-J. 不要假设对独立原子方法的一组调用是原子的 | 317 |

### 与并发相关的拒绝服务

一些拒绝服务攻击通过试图引发并发相关问题（例如线程死锁、线程饥饿和竞态条件）来运行。

关于预防由并发问题导致的拒绝服务攻击的规则包括以下内容：

| 规则 | 页码 |
| :--- | :--- |
| LCK00-J. 使用私有 final 锁对象同步可能与不可信代码交互的类 | 332 |
| LCK01-J. 不要在可能被重用的对象上同步 | 339 |
| LCK07-J. 通过按相同顺序请求和释放锁来避免死锁 | 355 |
| LCK08-J. 确保在异常条件下释放主动持有的锁 | 365 |
| LCK09-J. 在持有锁时不要执行可能阻塞的操作 | 370 |
| LCK11-J. 使用不承诺其锁定策略的类时避免客户端锁定 | 381 |
| THI04-J. 确保执行阻塞操作的线程可以被终止 | 404 |
| TPS02-J. 确保提交到线程池的任务是可中断的 | 428 |
| TSM02-J. 类初始化期间不要使用后台线程 | 454 |

### 其他拒绝服务攻击

关于预防拒绝服务攻击的其他规则包括以下内容：

| 规则 | 页码 |
| :--- | :--- |
| ERR09-J. 不允许不可信代码终止 JVM | 296 |
| IDS00-J. 清理跨越信任边界传递的不可信数据 | 24 |
| IDS06-J. 从格式字符串中排除用户输入 | 48 |
| IDS08-J. 清理传递给正则表达式的不可信数据 | 54 |

### 拒绝服务的前兆

许多其他规则涉及可能导致拒绝服务攻击的漏洞，但这些漏洞本身不足以导致拒绝服务：

| 规则 | 页码 |
| :--- | :--- |
| ERR01-J. 不允许异常暴露敏感信息 | 263 |
| ERR02-J. 防止记录数据时发生异常 | 268 |
| EXP01-J. 永远不要解引用空指针 | 88 |
| FIO00-J. 不要对共享目录中的文件进行操作 | 468 |
| NUM02-J. 确保除法和模运算不会导致除以零错误 | 119 |





## 序列化

序列化使得Java程序中的对象状态能够被捕获并写出到字节流 [Sun 2004b]。这样可以保存对象状态，以便将来（通过反序列化）恢复。序列化还使得Java方法调用能够通过远程方法调用（RMI）在网络上传输，其中对象被编组（序列化）、在分布式虚拟机之间交换，并被解编组（反序列化）。序列化在JavaBeans中也被广泛使用。

对象可以按以下方式序列化：

```
ObjectOutputStream oos = new ObjectOutputStream(
new FileOutputStream("SerialObjectOutput"));
oos.writeObject(someObject);
oos.flush();
```

然后对象可以按以下方式反序列化：

```
ObjectInputStream ois = new ObjectInputStream(
new FileInputStream("SerialObject"));
someObject = (SomeClass) ois.readObject();
```

序列化会捕获对象的所有非瞬态字段，包括通常不可访问的非公共字段，前提是对象的类实现了Serializable接口。如果写入序列化值的字节流可读，则可能推断出通常不可访问字段的值。此外，还可能修改或伪造保存的值，以便在类被反序列化时，这些值变得损坏。

引入安全管理器无法阻止通常不可访问的字段被序列化和反序列化（尽管如果字节流被存储或传输，必须授予写入和读取文件或网络的权限）。然而，可以使用SSL/TLS（安全套接层/传输层安全协议）保护网络流量（包括RMI）。

在对象序列化或反序列化期间需要特殊处理的类可以实现以下方法，且签名必须精确如下 [API 2006]：

```
private void writeObject(java.io.ObjectOutputStream out)
throws IOException;
private void readObject(java.io.ObjectInputStream in)
throws IOException, ClassNotFoundException;
```

当Serializable类缺少writeObject()的覆盖实现时，对象将使用默认方法进行序列化，该方法会序列化其所有公共、受保护、包私有和私有字段，但瞬态字段除外。同样，当Serializable类缺少readObject()的覆盖实现时，对象将通过反序列化其所有公共、受保护和私有字段来进行反序列化，瞬态字段除外。此问题在规则SER01-J中有进一步描述。

## 并发、可见性和内存

线程间可以共享的内存称为共享内存或堆内存。本节中使用的术语变量既指字段也指数组元素 [JLS 2005]。线程间共享的变量称为共享变量。所有实例字段、静态字段和数组元素都是共享变量，并存储在堆内存中。局部变量、方法形式参数和异常处理程序参数永远不会在线程间共享，且不受内存模型影响。

在现代共享内存多处理器架构中，每个处理器都有一个或多个缓存级别，这些缓存会定期与主内存协调，如图1-3所示。

对共享变量的写入可见性可能会出现问题，因为共享变量的值可能被缓存，且将其值写入主内存可能会被延迟。因此，另一个线程可能会读取变量的过时值。

另一个问题是，不仅代码的并发执行通常是交错的，而且编译器或运行时系统可能会重新排序语句以优化性能。这导致的执行顺序难以通过检查

![](img/b6259be037f5d5ecef45363bf3556257_45_0.png)

Figure 1-3. 共享内存多处理器架构

源代码来辨别。未能考虑可能的重新排序是数据竞争的常见来源。

考虑以下示例，其中a和b是（共享）全局变量或实例字段，但r1和r2是其他线程无法访问的局部变量。

最初，设a = 0且b = 0。

| 线程1 | 线程2 |
|---|---|
| a = 10; | b = 20; |
| r1 = b; | r2 = a; |

在线程1中，两个赋值a = 10;和r1 = b;无关，因此编译器或运行时系统可以自由地重新排序它们。线程2中的两个赋值也可以自由地重新排序。虽然这可能看起来违反直觉，但Java内存模型允许读取在表面执行顺序中稍后发生的写入的值。

这是显示实际赋值的一种可能执行顺序：

| 执行顺序（时间） | 线程# | 赋值 | 赋值的值 | 备注 |
|---|---|---|---|---|
| 1. | t1 | a = 10; | 10 | |
| 2. | t2 | b = 20; | 20 | |
| 3. | t1 | r1 = b; | 0 | 读取b的初始值，即0 |
| 4. | t2 | r2 = a; | 0 | 读取a的初始值，即0 |

在这种顺序中，r1和r2分别读取了变量b和a的原始值，尽管它们预期会看到更新后的值20和10。这是显示实际赋值的另一种可能执行顺序：

| 执行顺序（时间） | 线程# | 语句 | 赋值的值 | 备注 |
|---|---|---|---|---|
| 1. | t1 | r1 = b; | 20 | 读取写入的后续值（步骤4），即20 |
| 2. | t2 | r2 = a; | 10 | 读取写入的后续值（步骤3），即10 |
| 3. | t1 | a = 10; | 10 | |
| 4. | t2 | b = 20; | 20 | |

在这种顺序中，r1和r2分别读取了步骤4和步骤3中写入的b和a的值，即使对应这些步骤的语句尚未执行。

限制可能的重新排序集合使得推理代码的正确性变得更容易。

即使语句按照它们在线程中出现的顺序执行，缓存也可能阻止最新值反映到主内存中。

Java语言规范（JLS）定义了Java内存模型（JMM），它为Java程序员提供某些保证。JMM以操作为术语进行规定，包括变量读取和写入、监视器锁定和解锁、以及线程启动和连接。JMM在程序内的所有操作上定义了一种称为先行发生（happens-before）的偏序关系。例如，为了保证执行操作B的线程可以看到操作A的结果，必须定义一个先行发生关系，使得A先行发生于B。

根据JLS，§17.4.5，“先行发生顺序” [JLS 2005]：

- 1. 对监视器的解锁先行发生于对该监视器的每个后续锁定。
- 2. 对volatile字段的写入先行发生于对该字段的每个后续读取。
- 3. 对线程调用Thread.start()先行发生于启动线程中的任何操作。
- 4. 线程中的所有操作先行发生于任何其他线程成功从该线程上的Thread.join()返回。
- 5. 任何对象的默认初始化先行发生于程序的任何其他操作（默认写入除外）。
- 6. 一个线程对另一个线程调用interrupt先行发生于被中断线程检测到中断。
- 7. 对象构造函数的结束先行发生于该对象终结器的开始。

当两个操作缺乏先行发生关系时，JVM可以自由地重新排序它们。当至少一个线程写入变量且至少另一个线程读取该变量，并且读取和写入缺乏先行发生关系时，就会发生数据竞争。正确同步的程序是指没有数据竞争的程序。JMM为正确同步的程序保证顺序一致性。顺序一致性意味着任何执行的结果都与所有线程对共享数据的读取和写入按某个顺序顺序执行的结果相同，并且每个单独线程的操作在此序列中按照其程序指定的顺序出现 [Tanenbaum 2003]。换句话说：

- 1. 获取每个线程执行的读取和写入操作，并按线程执行它们的顺序排列（线程顺序）。
- 2. 按先行发生关系允许的某种方式交错操作，以形成执行顺序。





- 3. 读操作必须返回总程序顺序中最近写入的数据，才能使执行具有顺序一致性。
- 4. 这意味着所有线程都看到共享变量的读写操作具有相同的总顺序。

只要线程的操作对该线程而言看起来遵循了程序顺序，并且所有读取的值都被内存模型允许，指令和内存访问的实际执行顺序可以有所不同。这使得程序员能够理解他们编写的程序的语义，并允许编译器编写者和虚拟机实现者执行各种优化 [JPL 2006]。

有几个并发原语可以帮助程序员推理多线程程序的语义。

## volatile 关键字

将共享变量声明为 volatile 可确保可见性并限制访问重排序。volatile 访问不保证复合操作（例如递增变量）的原子性。因此，当必须保证复合操作的原子性时，使用 volatile 是不够的（有关更多信息，请参见规则 CON02-J）。

将变量声明为 volatile 会建立 happens-before 关系，这样对 volatile 变量的写入始终会被对同一变量进行后续读取的线程看到。在对 volatile 字段进行写入之前发生的语句，也会在对 volatile 字段的任何读取之前发生。

考虑两个正在执行某些语句的线程，如图 1–4 所示。

线程 1 和线程 2 具有 happens-before 关系，因此线程 2 不能在线程 1 完成之前开始。

![](img/b6259be037f5d5ecef45363bf3556257_48_0.png)

图 1–4. volatile 读写操作

在此示例中，语句 3 写入一个 volatile 变量，语句 4（在线程 2 中）读取同一个 volatile 变量。读取操作看到来自语句 3 的最近写入（针对同一变量 v）。

volatile 读写操作既不能相互重排序，也不能相对于非 volatile 变量访问进行重排序。当线程 2 读取 volatile 变量时，它会看到线程 1 中对 volatile 变量写入之前发生的所有写入结果。由于 volatile 提供了相对较强的保证，volatile 的性能开销几乎与同步相同。

前一个示例不保证语句 1 和语句 2 会按照它们在程序中出现的顺序执行。编译器可以自由地重排这两个语句，因为这两个语句之间没有 happens-before 关系。

volatile 和非 volatile 变量之间可能的重排序在表 1-2 中总结。加载和存储操作分别与读取和写入操作同义 [Lea 2008]。

请注意，volatile 关键字提供的可见性和顺序保证专门适用于变量；也就是说，它们仅适用于原始字段和对象引用。就这些保证而言，实际成员是对象引用本身；volatile 对象引用所引用的对象（引用对象）超出了保证范围。因此，将对象引用声明为 volatile 不足以保证引用对象成员的更改可见。也就是说，线程可能无法观察到另一个线程对该引用对象成员字段的最近写入。此外，当引用对象是可变的且缺乏线程安全性时，其他线程可能会看到部分构建的对象或处于（暂时）不一致状态的对象 [Goetz 2007]。但是，当引用对象是不可变的时，将引用声明为 volatile 就足以保证引用对象成员的可见性。

## 表 1-2. volatile 和非 volatile 变量之间可能的重排序

| 第一个操作 \ 第二个操作 | 普通加载 | 普通存储 | volatile 加载 | volatile 存储 |
|---|---|---|---|---|
| 普通加载 | 是 | 是 | 是 | 否 |
| 普通存储 | 是 | 是 | 是 | 否 |
| volatile 加载 | 否 | 否 | 否 | 否 |
| volatile 存储 | 是 | 是 | 否 | 否 |

## 同步

正确同步的程序是指其顺序一致执行中没有数据竞争的程序。此处所示示例使用非 volatile 变量 x 和 volatile 变量 y。它同步不正确。

| 线程 1 | 线程 2 |
|---|---|
| x = 1 | r1 = y |
| y = 2 | r2 = x |

此示例有两个顺序一致的执行顺序：

| 步骤（时间） | 线程# | 语句 | 注释 |
|---|---|---|---|
| 1. | t1 | x = 1 | 写入非 volatile 变量 |
| 2. | t1 | y = 2 | 写入 volatile 变量 |
| 3. | t2 | r1 = y | 读取 volatile 变量 |
| 4. | t2 | r2 = x | 读取非 volatile 变量 |

| 步骤（时间） | 线程# | 语句 | 注释 |
|---|---|---|---|
| 1. | t2 | r1 = y | 读取 volatile 变量 |
| 2. | t2 | r2 = x | 读取非 volatile 变量 |
| 3. | t1 | x = 1 | 写入非 volatile 变量 |
| 4. | t1 | y = 2 | 写入 volatile 变量 |

在第一种情况中，操作之间存在 happens-before 关系，因此步骤 1 和 2 始终发生在步骤 3 和 4 之前。但是，第二个顺序一致执行案例中任何步骤之间都缺乏 happens-before 关系。因此，此示例包含数据竞争。

正确的可见性保证访问共享数据的多个线程可以查看彼此的结果，但无法建立每个线程读取或写入数据的顺序。正确的同步提供正确的可见性，并保证线程按适当顺序访问数据。例如，以下代码确保只有一个顺序一致的执行顺序，即在线程 2 之前执行线程 1 的所有操作。

```
class Assign {
  public synchronized void doSomething() {
    // If in Thread 1, perform Thread 1 actions
    x = 1;
    y = 2;
    // If in Thread 2, perform Thread 2 actions
    r1 = y;
    r2 = x;
  }
}
```

使用同步时，无需将变量 y 声明为 volatile。同步涉及获取锁、执行操作，然后释放锁。在前一个示例中，doSomething() 方法获取类对象 Assign 的内置锁。此示例也可以编写为使用块同步：

```
class Assign {
  public void doSomething() {
    synchronized (this) {
      // If in Thread 1, perform Thread 1 actions
      x = 1;
      y = 2;
      // If in Thread 2, perform Thread 2 actions
      r1 = y;
      r2 = x;
    }
  }
}
```

两个示例中使用的内置锁相同。对象的内置锁也称为其监视器。释放对象的内置锁始终与下一次获取该对象的内置锁具有 happens-before 关系。

## java.util.concurrent 类

### 原子类

volatile 变量对于保证可见性很有用。但是，它们不足以确保原子性。同步解决了这一要求，但会带来上下文切换的开销，并且经常导致锁竞争。java.util.concurrent.atomic 包的原子类提供了一种机制，可在大多数实际环境中减少竞争，同时确保原子性。根据 Goetz 和同事的说法，“With low to moderate contention, atomics offer better scalability; with high contention, locks offer better contention avoidance” [Goetz 2006a]。

原子类向程序员公开常用功能，同时通过利用现代处理器提供的 *比较并交换* 指令来实现高效的类执行。例如，`AtomicInteger.incrementAndGet()` 方法支持对变量进行原子递增。其他高级方法，例如 `java.util.concurrent.atomic.Atomic*.compareAndSet()`（其中星号可以是 `Integer`、`Long` 或 `Boolean` 等），也为程序员提供了简洁的抽象接口，同时高效利用处理器设施。

`java.util.concurrent` 实用程序优于传统的同步原语（如 `synchronized` 关键字和 volatile 变量），因为这些实用程序抽象了底层细节，提供了更清晰、不易出错的 API，更易于扩展，并可以使用策略来强制执行。

## Executor 框架

`java.util.concurrent` 包通过使用 Executor 框架提供任务并发执行的机制。任务是由实现 `Runnable` 或 `Callable` 的类封装的逻辑工作单元。Executor 框架将任务提交与低级调度和线程管理细节解耦。它还提供线程池机制，允许系统在面对超过系统同时处理能力的请求时优雅降级。

框架的核心接口是 `Executor` 接口。它由 `ExecutorService` 接口扩展，后者提供线程池终止和获取任务返回值的设施。`ExecutorService` 接口进一步由 `ScheduledExecutorService` 接口扩展，后者提供定期或延迟一定时间后运行任务的机制。`Executors` 类提供多个工厂和实用方法，用于提供 `Executor`、`ExecutorService` 和其他相关接口的常用配置。例如，`Executors.newFixedThreadPool()` 方法返回一个固定大小的线程池，对并发执行的任务数量设置上限，并在线程池已满时维护一个无界队列来保存任务。线程池的基础（实际）实现由 `ThreadPoolExecutor` 类提供。可以实例化此类以自定义任务执行策略。

## 显式锁定

`java.util.concurrent` 包中的 `ReentrantLock` 类提供了内置锁所缺少的其他功能。例如，当另一个线程已经持有锁时，`ReentrantLock.tryLock()` 方法会立即返回。获取和释放 `ReentrantLock` 的 JMM 语义与获取和释放内置锁的语义相同。

## 最小权限原则

根据最小权限原则，每个程序和系统的每个用户都应使用完成其特定任务所需的最小权限集进行操作 [Saltzer 1974, Saltzer 1975]。*Build Security In* 网站 [DHS 2006] 提供了其他



此原则的定义。以最小权限执行可以在代码中发现漏洞时减少利用的严重性。

强制执行最小权限原则的具体规则包括以下内容：

| 规则 | 页码 |
| :--- | :--- |
| ENV03-J. 不要授予危险的权限组合 | 613 |
| SEC00-J. 不要允许特权块跨越信任边界泄露敏感信息 | 570 |
| SEC01-J. 不要允许特权块中存在受污染的变量 | 574 |

定义当前权限集的安全策略应尽可能严格。当在安装了安全管理器的情况下运行Java程序时，默认安全策略文件会谨慎地授予权限；然而，Java灵活的安全模型允许用户通过定义自定义安全策略向应用程序授予额外权限。

Java使用代码签名作为向代码授予提升权限的要求。许多安全策略允许签名代码以提升权限运行。只有需要提升权限的代码才应签名；其他代码不应签名。（参见规则ENV00-J。）

需要签名的代码可以与同一JAR文件中的未签名类共存。建议将所有特权代码打包在一起。（有关更多信息，请参见规则ENV01-J。）此外，可以使用安全策略基于代码库和/或其签名者向代码授予权限。

特权操作应限制为需要此类权限的最小可能代码块。Java AccessController机制仅允许代码的某些部分获取提升权限。当类需要断言其权限时，它会在doPrivileged()块中执行特权代码。AccessController机制与当前生效的安全策略协同工作。由于用户可能不了解安全模型的细节且无法正确配置针对其要求定制的安全策略，因此doPrivileged()块中存在的特权代码必须保持最小，以避免安全漏洞。

## 安全管理器

SecurityManager是一个Java类，用于为Java代码定义安全策略。当程序在未安装安全管理器的情况下运行时，它没有任何限制；它可以使用Java API提供的任何类或方法。当存在安全管理器时，它指定允许哪些潜在不安全或敏感的操作。安全策略不允许的任何操作都会抛出SecurityException；代码可以查询其安全管理器以发现允许哪些操作。安全管理器还可以控制受信任的Java API可以执行的功能。当不受信任的代码被禁止访问系统类时，应仅授予有限权限，以防止其访问指定包中的受信任类。accessClassInPackage权限提供所需的功能。

针对某些类型的应用程序，有多种预定义的安全管理器可用。Applet安全管理器用于管理所有Java Applet。它拒绝Applet除最基本权限外的所有权限。它旨在防止意外的系统修改、信息泄露和用户冒充。

安全管理器的使用不仅限于客户端保护。Tomcat和WebSphere等Web服务器使用此功能来隔离Tomcat Servlet和恶意Java Server Page (JSP)代码，以及保护敏感系统资源免受意外访问。

对于从命令行运行的Java应用程序，可以使用特殊标志设置自定义安全管理器。也可以以编程方式安装安全管理器。这有助于创建默认沙箱，根据当前生效的安全策略允许或拒绝敏感操作。

在Java 2 SE平台之前，SecurityManager类是抽象的。由于它不再是抽象的，因此没有明确要求重写其方法。要以编程方式创建和使用安全管理器，代码必须具有运行时权限createSecurityManager来实例化SecurityManager，以及setSecurityManager来安装它。仅在已安装安全管理器时才会检查这些权限。这对于存在全局默认安全管理器的情况（例如在虚拟主机上）很有用，此时各个主机需要被拒绝用自定义安全管理器替换默认安全管理器所需的权限。

安全管理器与AccessController类紧密相关。前者用作访问控制的枢纽，而后者是访问控制算法的实际实现者。安全管理器支持

- 提供向后兼容性：旧代码通常包含安全管理器类的自定义实现，因为它最初是抽象的。
- 定义自定义策略：子类化安全管理器允许定义自定义安全策略（例如多级、粗粒度或细粒度）。

关于自定义安全管理器（与默认安全管理器相对）的实现和使用，Java安全架构规范（SecuritySpec 2008）指出：

> 我们鼓励在应用程序代码中使用AccessController，而自定义安全管理器（通过子类化）应作为最后手段，并且应极其谨慎地进行。此外，自定义安全管理器（例如在调用标准安全检查之前始终检查一天中的时间）应在适当时尽可能利用AccessController提供的算法。

许多Java SE API在执行敏感操作之前默认会执行安全管理器检查。例如，类java.io.FileInputStream的构造函数在调用者缺少读取文件权限时会抛出SecurityException。由于SecurityException是RuntimeException的子类，某些API方法的声明不需要声明抛出RuntimeException，有些确实没有这样做。例如，类java.io.FileReader缺少throws SecurityException子句。除非在API方法文档中指定，否则避免依赖安全管理器检查的存在或不存在。

## 类加载器

java.lang.ClassLoader类及其子类是将新代码动态加载到JVM中的手段。每个类都提供指向加载它的ClassLoader的链接；此外，每个类加载器类也有自己的父类加载器加载它，一直到单个根类加载器。ClassLoader是抽象的，因此无法实例化。所有类加载器都继承自SecureClassLoader，而SecureClassLoader本身继承自ClassLoader。SecureClassLoader对其方法执行安全检查，其子类也是如此。SecureClassLoader定义了一个getPermissions()方法，该方法指示类加载器加载的类可用的权限。这用于提供保护机制，限制不受信任的代码可以加载哪些其他类。

幸运的是，由不同类加载器加载的类始终不同。就不受信任代码的安全而言，包私有（即默认）访问可以被视为与私有访问相同。

## 摘要

尽管Java是一种相对安全的语言，但Java编程语言和库仍然容易出现各种编程错误，这些错误可能使系统易受攻击。假设Java提供的用于缓解常见编程错误的功能足以使Java程序固有安全，并且无需进一步措施，这是一个重大错误。保持安全心态对于开发和部署免受可利用软件漏洞影响的系统至关重要，因为任何实现缺陷都可能带来严重的安全后果。

为了最大限度地降低由程序员错误导致的安全漏洞的可能性，Java开发人员应遵守本编码标准指定的安全编码规则，并遵循其他适用的安全编码准则。





本页故意留空

## 输入验证与数据清理 (IDS)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| IDS00-J. 清理跨越信任边界的非受信数据 | 24 |
| IDS01-J. 验证前对字符串进行规范化 | 34 |
| IDS02-J. 验证前对路径名进行规范化 | 36 |
| IDS03-J. 不要记录未清理的用户输入 | 41 |
| IDS04-J. 限制传递给 ZipInputStream 的文件大小 | 43 |
| IDS05-J. 文件和路径名使用 ASCII 子集 | 46 |
| IDS06-J. 将用户输入排除在格式字符串之外 | 48 |
| IDS07-J. 不要将非受信、未清理的数据传递给 Runtime.exec() 方法 | 50 |
| IDS08-J. 清理传递给正则表达式的非受信数据 | 54 |
| IDS09-J. 在未指定适当区域设置的情况下，不要在区域设置相关数据上使用区域设置相关方法 | 59 |
| IDS10-J. 不要在两个数据结构之间拆分字符 | 60 |
| IDS11-J. 验证前消除非字符码点 | 66 |
| IDS12-J. 在不同字符编码之间执行 String 数据的无损转换 | 68 |
| IDS13-J. 文件或网络 I/O 两侧使用兼容编码 | 71 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS00-J | 高 | 可能的 | 中 | P12 | L1 |
| IDS01-J | 高 | 可能的 | 中 | P12 | L1 |
| IDS02-J | 中 | 不太可能的 | 中 | P4 | L3 |
| IDS03-J | 中 | 可能的 | 中 | P8 | L2 |
| IDS04-J | 低 | 可能的 | 高 | P2 | L3 |
| IDS05-J | 中 | 不太可能的 | 中 | P4 | L3 |
| IDS06-J | 中 | 不太可能的 | 中 | P4 | L3 |
| IDS07-J | 高 | 可能的 | 中 | P12 | L1 |
| IDS08-J | 中 | 不太可能的 | 中 | P4 | L3 |
| IDS09-J | 中 | 可能的 | 中 | P8 | L2 |
| IDS10-J | 低 | 不太可能的 | 中 | P2 | L3 |
| IDS11-J | 高 | 可能的 | 中 | P12 | L1 |
| IDS12-J | 低 | 可能的 | 中 | P4 | L3 |
| IDS13-J | 低 | 不太可能的 | 中 | P2 | L3 |

### IDS00-J. 清理跨越信任边界的非受信数据

许多程序接受来自未验证用户、网络连接和其他非受信来源的非受信数据，然后将（修改过或未修改的）数据传递跨越信任边界到不同的受信域。此类数据通常以带有内部语法结构的字符串形式存在，子系统必须对其进行解析。必须对这类数据进行清理，既因为子系统可能无法处理格式错误的输入，也因为未清理的输入可能包含注入攻击。

特别是，程序必须清理传递给命令解释器或解析器的所有字符串数据，以确保生成的字符串在解析或解释的上下文中是无害的。

许多命令解释器和解析器提供自己的清理和验证方法。当可用时，应优先使用这些方法，而不是自定义清理技术，因为自定义开发的清理往往会忽略解析器中的特殊情况或隐藏的复杂性。自定义清理代码的另一个问题是，当向命令解释器或解析器软件添加新功能时，可能无法得到充分维护。

### SQL 注入

当原始 SQL 查询被修改为形成完全不同的查询时，就会产生 SQL 注入漏洞。执行此修改后的查询可能导致信息泄露或数据修改。防止 SQL 注入的主要手段是清理和验证非受信输入以及参数化查询。

假设数据库包含用于对系统用户进行身份验证的用户名和密码。用户名的字符串大小限制为 8。密码的大小限制为 20。

用于对用户进行身份验证的 SQL 命令可能采用以下形式：

```
SELECT * FROM db_user WHERE username='<USERNAME>' AND password='<PASSWORD>'
```

如果它返回任何记录，则用户名和密码有效。

但是，如果攻击者可以为 <USERNAME> 和 <PASSWORD> 替换任意字符串，则可以通过为 <USERNAME> 使用以下字符串来执行 SQL 注入：

```
validuser' OR '1'='1
```

当注入到命令中时，命令变为：

```
SELECT * FROM db_user WHERE username='validuser' OR '1'='1' AND password=<PASSWORD>
```

如果 validuser 是有效用户名，此 SELECT 语句将选择表中的 validuser 记录。密码永远不会被检查，因为 username='validuser' 为真；因此 OR 后面的项目不会被测试。只要 OR 后面的组件生成语法正确的 SQL 表达式，攻击者就获得 validuser 的访问权限。

同样，攻击者可以为 <PASSWORD> 提供如下字符串：

```
' OR '1'='1
```

这将生成以下命令：

```
SELECT * FROM db_user WHERE username='' AND password='' OR '1'='1'
```

这一次，'1'='1' 重言式禁用了用户名和密码验证，攻击者在没有正确登录 ID 或密码的情况下被错误地登录。

### 不符合规范的代码示例

此不符合规范的代码示例显示了用于对系统用户进行身份验证的 JDBC 代码。密码作为 char 数组传递，创建数据库连接，然后对密码进行哈希处理。

不幸的是，此代码示例允许 SQL 注入攻击，因为 SQL 语句 sqlString 接受未清理的输入参数。先前概述的攻击场景将按描述的方式工作。

```
class Login {
public Connection getConnection() throws SQLException {
DriverManager.registerDriver(new
com.microsoft.sqlserver.jdbc.SQLServerDriver());
String dbConnection =
PropertyManager.getProperty("db.connection");
// can hold some value like
// "jdbc:microsoft:sqlserver://<host>:1433;<UID>,<PWD>"
return DriverManager.getConnection(dbConnection);
}

String hashPassword(char[] password) {
// create hash of password
}

public void doPrivilegedAction(String username, char[] password)
throws SQLException {
Connection connection = getConnection();
if (connection == null) {
// handle error
}
try {
String pwd = hashPassword(password);
String sqlString = "SELECT * FROM db_user WHERE username = '"
+ username +
"' AND password = '" + pwd + "'";
Statement stmt = connection.createStatement();
ResultSet rs = stmt.executeQuery(sqlString);
if (!rs.next()) {
throw new SecurityException(
"User name or password incorrect"
);
} // Authenticated; proceed
finally {
try {
connection.close();
} catch (SQLException x) {
// forward to handler
}
}
}
}
```

### 符合规范的解决方案 (PreparedStatement)

幸运的是，JDBC 库提供了用于构建清理非受信数据的 SQL 命令的 API。java.sql.PreparedStatement 类正确转义输入字符串，在正确使用时防止 SQL 注入。这是组件化清理的一个示例。

此符合规范的解决方案修改了 doPrivilegedAction() 方法，以使用 PreparedStatement 而不是 java.sql.Statement。此代码还验证了 username 参数的长度，防止攻击者提交任意长度的用户名。

```
public void doPrivilegedAction(
   String username, char[] password
) throws SQLException {
   Connection connection = getConnection();
   if (connection == null) {
      // Handle error
   }
   try {
      String pwd = hashPassword(password);
      // Ensure that the length of user name is legitimate
      if ((username.length() > 8) {
         // Handle error
      }

      String sqlString =
         "select * from dbuser where username=? and password=?";
      PreparedStatement stmt = connection.prepareStatement(sqlString);
      stmt.setString(1, username);
      stmt.setString(2, pwd);
      ResultSet rs = stmt.executeQuery();
      if (!rs.next()) {
         throw new SecurityException("User name or password incorrect");
      }
      // Authenticated, proceed
   } finally {
      try {
         connection.close();
      } catch (SQLException x) {
         // forward to handler
      }
   }
}
```

使用 PreparedStatement 类的 set*() 方法来强制执行强类型检查。这缓解了 SQL 注入漏洞，因为输入通过自动在双引号内包装而被正确转义。请注意，即使是向数据库插入数据的查询也必须使用预处理语句。




## XML 注入

由于其平台独立性、灵活性和相对的简单性，可扩展标记语言（XML）已被应用于从远程过程调用到系统化存储、交换和数据检索等各种应用中。然而，由于其多功能性，XML 容易受到广泛的攻击。其中一种攻击称为 XML 注入。

能够将结构化 XML 作为输入提供的用户，可以通过在数据字段中注入 XML 标签来覆盖 XML 文档的内容。这些标签会被 XML 解析器解释并分类为可执行内容，因此可能导致某些数据成员被覆盖。

请参考以下来自在线商店应用程序的 XML 代码片段，该应用程序主要用于查询后端数据库。用户有能力指定可供购买的商品数量。

```xml
<item>
<description>Widget</description>
<price>500.0</price>
<quantity>1</quantity>
</item>
```

恶意用户可能在数量字段中输入以下字符串，而不是一个简单的数字。

```
1</quantity><price>1.0</price><quantity>1
```

因此，XML 解析为以下块：

```xml
<item>
<description>Widget</description>
<price>500.0</price>
<quantity>1</quantity><price>1.0</price><quantity>1</quantity>
</item>
```

简单 XML API（SAX）解析器（org.xml.sax 和 javax.xml.parsers.SAXParser）会以这样的方式解释 XML：第二个 price 字段覆盖第一个，使商品价格变为 $1。即使无法执行此类攻击，攻击者也可能能够注入特殊字符，例如注释块和 CDATA 分隔符，从而损坏 XML 的含义。

### 不符合规范的代码示例

在此不符合规范的代码示例中，客户端方法使用简单的字符串拼接来构建要发送到服务器的 XML 查询。由于该方法不执行输入验证，因此可能发生 XML 注入。

```java
private void createXMLStream(BufferedOutputStream outStream,
        String quantity) throws IOException {
    String xmlString;
    xmlString = "<item>\n<description>Widget</description>\n" +
            "<price>$500.0</price>\n" +
            "<quantity>" + quantity + "</quantity></item>";
    outStream.write(xmlString.getBytes());
    outStream.flush();
}
```

### 符合规范的解决方案（白名单）

根据数据发送到的特定数据和命令解释器或解析器，必须使用适当的方法来清理不受信任的用户输入。此符合规范的解决方案使用白名单来清理输入。在此符合规范的解决方案中，该方法要求数量字段必须是 0 到 9 之间的数字。

```java
private void createXMLStream(BufferedOutputStream outStream,
        String quantity) throws IOException {
    // Write XML string if quantity contains numbers only.
    // Blacklisting of invalid characters can be performed
    // in conjunction.
    if (!Pattern.matches("[0-9]+", quantity)) {
        // Format violation
    }

    String xmlString = "<item>\n<description>Widget</description>\n" +
            "<price>$500.0</price>\n" +
            "<quantity>" + quantity + "</quantity></item>";
    outStream.write(xmlString.getBytes());
    outStream.flush();
}
```

### 符合规范的解决方案（XML 架构）

检查 XML 是否存在注入尝试的更通用机制是使用文档类型定义（DTD）或架构对其进行验证。架构必须严格定义，以防止注入被误认为有效的 XML。以下是用于验证我们的 XML 片段的合适架构：

```xml
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema">
<xs:element name="item">
<xs:complexType>
  <xs:sequence>
    <xs:element name="description" type="xs:string"/>
    <xs:element name="price" type="xs:decimal"/>
    <xs:element name="quantity" type="xs:integer"/>
  </xs:sequence>
</xs:complexType>
</xs:element>
</xs:schema>
```

该架构可作为文件 schema.xsd 获得。此符合规范的解决方案使用该架构来防止 XML 注入成功。它还依赖 CustomResolver 类来防止 XXE 攻击。该类以及 XXE 攻击将在后续代码示例中描述。

```java
private void createXMLStream(BufferedOutputStream outStream,
                                 String quantity) throws IOException {
  String xmlString;
  xmlString = "<item>\n<description>Widget</description>\n" +
              "<price>500.0</price>\n" +
              "<quantity>" + quantity + "</quantity>\n</item>";
  InputSource xmlStream = new InputSource(
      new StringReader(xmlString)
  );
}
// Build a validating SAX parser using our schema
SchemaFactory sf
    = SchemaFactory.newInstance(XMLConstants.W3C_XML_SCHEMA_NS_URI);
DefaultHandler defHandler = new DefaultHandler() {
  public void warning(SAXParseException s)
      throws SAXException { throw s; }
  public void error(SAXParseException s)
      throws SAXException { throw s; }
  public void fatalError(SAXParseException s)
      throws SAXException { throw s; }
};
StreamSource ss = new StreamSource(new File("schema.xsd"));
try {
  Schema schema = sf.newSchema(ss);
  SAXParserFactory spf = SAXParserFactory.newInstance();
  spf.setSchema(schema);
  SAXParser saxParser = spf.newSAXParser();
  // To set the custom entity resolver,
  // an XML reader needs to be created
  XMLReader reader = saxParser.getXMLReader();
  reader.setEntityResolver(new CustomResolver());
  saxParser.parse(xmlStream, defHandler);
} catch (ParserConfigurationException x) {
    throw new IOException("Unable to validate XML", x);
} catch (SAXException x) {
    throw new IOException("Invalid quantity", x);
}

// Our XML is valid, proceed
outStream.write(xmlString.getBytes());
outStream.flush();
}
```

在接收可能包含未清理输入的 XML 时，使用架构或 DTD 验证 XML 非常方便。如果尚未构建此类 XML 字符串，则在构建 XML 之前清理输入可获得更好的性能。

## XML 外部实体攻击（XXE）

XML 文档可以由称为实体的较小逻辑块动态构建。实体可以是内部实体、外部实体或基于参数的实体。外部实体允许包含来自外部文件的 XML 数据。

根据 XML W3C 建议 [W3C 2008] 第 4.4.3 节“如果验证则包含”：

> 当 XML 处理器识别对已解析实体的引用时，为了验证文档，处理器必须包含其替换文本。如果实体是外部实体，且处理器未尝试验证 XML 文档，则处理器可以但不必包含实体的替换文本。

攻击者可能试图通过操纵实体的 URI 来指向本地文件系统上存在的特殊文件（例如，将 /dev/random 或 /dev/tty 指定为输入 URI），从而导致拒绝服务或程序崩溃。这可能导致程序无限期崩溃或阻塞。这称为 XML 外部实体（XXE）攻击。由于来自外部实体的替换文本的包含是可选的，并非所有 XML 处理器都容易受到外部实体攻击。

### 不符合规范的代码示例

此不符合规范的代码示例尝试解析文件 evil.xml，报告任何错误，然后退出。但是，SAX 或 DOM（文档对象模型）解析器将尝试访问 SYSTEM 属性指定的 URL，这意味着它将尝试读取本地 /dev/tty 文件的内容。在 POSIX 系统上，读取此文件会导致程序阻塞，直到向机器控制台提供输入数据。因此，攻击者可以使用此恶意 XML 文件导致程序挂起。

```java
class XXE {
    private static void receiveXMLStream(InputStream inStream,
            DefaultHandler defaultHandler)
            throws ParserConfigurationException, SAXException, IOException {
        SAXParserFactory factory = SAXParserFactory.newInstance();
        SAXParser saxParser = factory.newSAXParser();
        saxParser.parse(inStream, defaultHandler);
    }

    public static void main(String[] args)
            throws ParserConfigurationException, SAXException, IOException {
        receiveXMLStream(new FileInputStream("evil.xml"),
                new DefaultHandler());
    }
}
```

如果 evil.xml 文件包含以下内容，此程序将易受远程 XXE 攻击：

```xml
<?xml version="1.0"?>
<!DOCTYPE foo SYSTEM "file:/dev/tty">
<foo>&bar;</foo>
```

如果异常中包含的信息是敏感的，此不符合规范的代码示例还可能违反规则 ERR06-J。

### 符合规范的解决方案（EntityResolver）

此符合规范的解决方案定义了一个实现 org.xml.sax.EntityResolver 接口的 CustomResolver 类。这使 SAX 应用程序能够自定义外部实体的处理。setEntityResolver() 方法将实例注册到相应的 SAX 驱动程序。自定义处理程序为外部实体使用简单的白名单。resolveEntity() 方法在输入无法解析为任何指定的安全实体源路径时返回一个空的 InputSource。因此，在解析恶意输入时，自定义解析器返回的空 InputSource 会导致抛出 java.net.MalformedURLException。请注意，必须创建一个 XMLReader 对象来设置自定义实体解析器。




这是基于组件的清理示例。

```java
class CustomResolver implements EntityResolver {
    public InputSource resolveEntity(String publicId, String systemId)
            throws SAXException, IOException {
        // check for known good entities
        String entityPath = "home/username/java/axxe/file";
        if (systemId.equals(entityPath)) {
            System.out.println("Resolving entity: " + publicId +
                    " -> " + systemId);
            return new InputSource(entityPath);
        } else {
            return new InputSource(); // Disallow unknown entities
            // by returning a blank path
        }
    }
}

class XXE {
    private static void receiveXMLStream(InputStream inStream,
            DefaultHandler defaultHandler)
            throws ParserConfigurationException, SAXException, IOException {
        SAXParserFactory factory = SAXParserFactory.newInstance();
        SAXParser saxParser = factory.newSAXParser();

        // To set the Entity Resolver, an XML reader needs to be created
        XMLReader reader = saxParser.getXMLReader();
        reader.setEntityResolver(new CustomResolver());
        reader.setErrorHandler(defaultHandler);

        InputSource is = new InputSource(inStream);
        reader.parse(is);
    }

    public static void main(String[] args)
            throws ParserConfigurationException, SAXException, IOException {
        receiveXMLStream(new FileInputStream("evil.xml"),
                new DefaultHandler());
    }
}
```

## 风险评估

在处理或存储用户输入之前未能对其进行清理，可能导致注入攻击。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| IDS00-J | 高 | 可能 | 中等 | P12 | L1 |

## 相关漏洞

CVE-2008-2370 描述了 Apache Tomcat 4.1.0 至 4.1.37、5.5.0 至 5.5.26 以及 6.0.0 至 6.0.16 中的一个漏洞。当使用 RequestDispatcher 时，Tomcat 在从 URI 中移除查询字符串之前会执行路径规范化，这允许远程攻击者通过请求参数中的 ..（点点）进行目录遍历攻击并读取任意文件。

## 相关指南

| 标准 | 参考 |
|---|---|
| CERT C 安全编码标准 | STR02-C. 对传递给复杂子系统的数据进行清理 |
| CERT C++ 安全编码标准 | STR02-CPP. 对传递给复杂子系统的数据进行清理 |
| ISO/IEC TR 24772:2010 | 注入 [RST] |
| MITRE CWE | CWE-116. 输出编码或转义不当 |

## 参考文献

- [OWASP 2005]
- [OWASP 2007]
- [OWASP 2008] XML 注入测试 (OWASP-DV-008)
- [W3C 2008] 4.4.3，仅在验证时包含

### IDS01-J. 验证字符串之前对其进行规范化

许多接受不可信输入字符串的应用程序都采用基于字符串字符数据的输入过滤和验证机制。

例如，应用程序避免跨站脚本（XSS）漏洞的策略可能包括禁止输入中包含 <script> 标签。此类黑名单机制是安全策略的有用组成部分，尽管它们不足以进行完整的输入验证和清理。在实现时，这种形式的验证必须仅在对输入进行规范化后执行。

Java SE 6 中的字符信息基于 Unicode 标准 4.0 版 [Unicode 2003]。Java SE 7 中的字符信息基于 Unicode 标准 6.0.0 版 [Unicode 2011]。

根据 Unicode 标准 [Davis 2008a] 的附录 #15，Unicode 规范化形式：

当实现将字符串保持在规范化形式时，可以确保等效字符串具有唯一的二进制表示。

不得盲目地将规范化形式 KC 和 KD 应用于任意文本。

因为它们会擦除许多格式区别，因此会阻止与许多旧版字符集之间的往返转换，并且除非被格式标记取代，否则它们可能会移除对文本语义至关重要的区别。最好将这些规范化形式视为大小写映射：在某些上下文中有助于识别核心含义，但也会对文本进行可能并不总是合适的修改。它们可以更自由地应用于字符集受限的领域。

通常，对任意编码字符串进行输入验证时最合适的规范化形式是 KC (NFKC)，因为规范化为 KC 会将输入转换为等效的规范形式，从而可以安全地与所需的输入形式进行比较。

### 不符合规范的代码示例

此不符合规范的代码示例试图在执行规范化之前验证字符串。因此，验证逻辑无法检测出应被拒绝的输入，因为对尖括号的检查无法识别替代的 Unicode 表示。

```java
// String s may be user controllable
// \uFE64 is normalized to < and \uFE65 is normalized to > using NFKC
String s = "\uFE64" + "script" + "\uFE65";

// Validate
Pattern pattern = Pattern.compile("[<>]"); // Check for angle brackets
Matcher matcher = pattern.matcher(s);
if (matcher.find()) {
    // Found black listed tag
    throw new IllegalStateException();
} else {
    // ...
}

// Normalize
s = Normalizer.normalize(s, Form.NFKC);
```

normalize() 方法将 Unicode 文本转换为等效的组合或分解形式，从而便于搜索文本。normalize 方法支持 Unicode 标准附录 #15—Unicode 规范化形式中描述的标准规范化形式。

### 符合规范的解决方案

此符合规范的解决方案在验证字符串之前对其进行规范化。字符串的替代表示会被规范化为规范的尖括号。因此，输入验证能够正确检测恶意输入并抛出 IllegalStateException。

```java
String s = "\uFE64" + "script" + "\uFE65";
// Normalize
s = Normalizer.normalize(s, Form.NFKC);
// Validate
Pattern pattern = Pattern.compile("[<>]");
Matcher matcher = pattern.matcher(s);
if (matcher.find()) {
    // Found black listed tag
    throw new IllegalStateException();
} else {
    ...
}
```

## 风险评估

在规范化之前验证输入会为攻击者提供绕过过滤器和其他安全机制的机会。这可能导致执行任意代码。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS01-J | 高 | 可能 | 中等 | P12 | L1 |

## 相关指南

- ISO/IEC TR 24772:2010 跨站脚本 [XYT]
- MITRE CWE CWE-289. 通过备用名称绕过身份验证 CWE-180. 行为顺序不正确：在规范化之前验证

## 参考文献

- [API 2006]
- [Davis 2008a]
- [Weber 2009]

### IDS02-J. 验证路径名称之前对其进行规范化

根据 java.io.File 类的 Java API [API 2006]：

路径名称（无论是抽象形式还是字符串形式）可以是绝对路径或相对路径。绝对路径名称是完整的，因为无需其他信息即可定位其所表示的文件。相比之下，相对路径名称必须根据从其他路径名称获取的信息来解释。

绝对或相对路径名称可能包含文件链接，例如符号（软）链接、硬链接、快捷方式、阴影、别名和联接。在执行任何文件验证操作之前，必须完全解析这些文件链接。例如，名为 trace 的符号链接的最终目标可能是路径名称 /home/system/trace。路径名称还可能包含使验证变得困难的特殊文件名：

- 1. “.” 指向目录本身。
- 2. 在目录内，特殊文件名 “..” 指向目录的父目录。

除了这些特定问题之外，还有大量特定于操作系统和文件系统的命名约定，使验证变得困难。

规范化文件名的过程使验证路径名称变得更加容易。多个路径名称可以指向同一目录或文件。此外，路径名称的文本表示可能对其所指向的目录或文件几乎不提供任何信息。因此，所有路径名称在验证之前都必须完全解析或规范化。

例如，在尝试限制用户访问特定目录中的文件，或基于文件名或路径名称做出安全决策时，可能需要进行验证。攻击者通常可以通过利用目录遍历或路径等效漏洞来绕过这些限制。目录遍历漏洞允许 I/O 操作逃出指定的操作目录。路径等效漏洞发生在攻击者为资源提供不同但等效的名称以绕过安全检查时。

规范化在程序获取规范路径名称和打开文件之间存在固有的竞争窗口。在验证规范路径名称期间，文件系统可能已被修改，规范路径名称可能不再引用原始有效文件。幸运的是，可以轻松缓解这种竞争条件。可以使用规范路径名称来确定引用的文件名是否位于安全目录中（有关详细信息，请参阅规则 FIO00-J）。如果引用的文件位于安全目录中，那么根据定义，攻击者无法篡改它，也无法利用竞争条件。

此规则是规则 IDS01-J 的特定实例。

### 不符合规范的代码示例

此不符合规范的代码示例接受命令行参数中的文件路径，并使用 File.getAbsolutePath() 方法获取绝对文件路径。它还使用规则 FIO00-J 中定义的 isInsecureDir() 方法来确保文件位于安全目录中。但是，它既不解析文件链接，也不消除等效错误。

```java
public static void main(String[] args) {
  File f = new File(System.getProperty("user.home") +
                    System.getProperty("file.separator") + args[0]);
}
```





String absPath = f.getAbsolutePath();
if (!isInSecureDir(Paths.get(absPath))) {
    throw new IllegalArgumentException();
}
if (!validate(absPath)) { // Validation
    throw new IllegalArgumentException();
}
}

该应用程序旨在限制用户操作其主目录之外的文件。`validate()` 方法试图确保路径名位于此目录内，但可以轻易被绕过。例如，用户可以在其主目录中创建一个指向主目录之外的目录或文件的链接。该链接的路径名可能看起来对 `validate()` 方法位于其主目录内并因而通过验证，但实际操作将在链接的最终目标上执行，该目标位于预期目录之外。

请注意，`File.getAbsolutePath()` 不会在 Windows 和 Macintosh 平台上解析符号链接、别名和快捷方式。尽管如此，Java 语言规范（JLS）并不保证此行为在 *所有* 平台上都存在，或将在未来实现中继续存在。

## 合规解决方案（getCanonicalPath()）

此合规解决方案使用在 Java 2 中引入的 `getCanonicalPath()` 方法，因为它能够跨所有平台一致地解析所有别名、快捷方式和符号链接。特殊文件名（如点点（..））也会被移除，以便在执行验证之前将输入减少为规范形式。当存在 `validate()` 方法时，攻击者无法使用 `../` 序列跳出指定目录。

```
public static void main(String[] args) throws IOException {
    File f = new File(System.getProperty("user.home") +
            System.getProperty("file.separator") + args[0]);
    String canonicalPath = f.getCanonicalPath();
    if (!isInSecureDir(Paths.get(canonicalPath))) {
        throw new IllegalArgumentException();
    }
    if (!validate(canonicalPath)) { // Validation
        throw new IllegalArgumentException();
    }
}
```

getCanonicalPath() 方法在用于小应用程序时会抛出安全异常，因为它会泄露关于主机机器的过多信息。getCanonicalFile() 方法的行为类似于 getCanonicalPath()，但返回一个新的 File 对象而不是 String。

## 合规解决方案（安全管理器）

处理此问题的一种全面方法是授予应用程序仅在预期目录中存在的文件上的操作权限——本示例中为用户的主目录。此合规解决方案在其安全策略文件中指定程序的绝对路径，并授予目标为 ${user.home}/* 且操作为 read 和 write 的 java.io.FilePermission。

```
grant codeBase "file:/home/programpath/" {
    permission java.io.FilePermission "${user.home}/*", "read, write";
};
```

此解决方案要求用户的主目录是规则 FIO00-J 中描述的安全目录。

## 不合规代码示例

此不合规代码示例允许用户指定要操作的文件名的绝对路径。用户可以通过输入包含 ../ 序列的参数来指定预期目录（本示例中为 /img）之外的文件，从而违反程序的预期安全策略。

```
FileOutputStream fis =
    new FileOutputStream(new File("/img/" + args[0]));
// ...
```

## 不合规代码示例

此不合规代码示例试图通过使用 File.getCanonicalPath() 方法来缓解该问题，该方法会完全解析参数并构建规范化路径。例如，路径 /img/../etc/passwd 会解析为 /etc/passwd。仅进行规范化而不进行验证是不够的，因为攻击者可以指定预期目录之外的文件。

```
File f = new File("/img/" + args[0]);
String canonicalPath = f.getCanonicalPath();
FileOutputStream fis = new FileOutputStream(f);
// ...
```

## 合规解决方案

此合规解决方案从不可信的用户输入中获取文件名，对其进行规范化，然后针对一系列良性路径名进行验证。它仅在验证成功时才对指定文件进行操作；也就是说，仅当文件是 /img/java 中的两个有效文件 file1.txt 或 file2.txt 之一时才操作。

```java
File f = new File("/img/" + args[0]);
String canonicalPath = f.getCanonicalPath();
if (!canonicalPath.equals("/img/java/file1.txt") &&
    !canonicalPath.equals("/img/java/file2.txt")) {
  // Invalid file; handle error
}
FileInputStream fis = new FileInputStream(f);
```

/img/java 目录必须是安全的，以消除任何竞争条件。

## 合规解决方案（安全管理器）

此合规解决方案授予应用程序仅读取预期文件或目录的权限。例如，通过在安全策略文件中指定程序的绝对路径，并将文件或目录的规范化绝对路径作为目标名称、操作设置为 read 来授予 java.io.FilePermission 的读取权限。

```
// All files in /img/java can be read
grant codeBase "file:/home/programpath/" {
  permission java.io.FilePermission "/img/java", "read";
};
```

## 风险评估

在未先对来自不可信来源的路径名进行规范化并随后验证的情况下使用它们，可能导致目录遍历和路径等效漏洞。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS02-J | 中等 | 不太可能 | 中等 | P4 | L3 |

## 相关漏洞

CVE-2005-0789 描述了 LimeWire 3.9.6 至 4.6.0 中的一个目录遍历漏洞，允许远程攻击者通过磁链请求中的 ..（点点）读取任意文件。

CVE-2008-5518 描述了 Apache Geronimo 应用服务器 2.1 至 2.1.3 版本在 Windows 上的 Web 管理控制台中存在多个目录遍历漏洞，允许远程攻击者将文件上传到任意目录。

## 相关指南

| 标准 | 描述 |
|---|---|
| CERT C 安全编码标准 | FIO02-C. 对源自不可信来源的路径名进行规范化 |
| CERT C++ 安全编码标准 | FIO02-CPP. 对源自不可信来源的路径名进行规范化 |
| ISO/IEC TR 24772:2010 | 路径遍历 [EWR] |
| MITRE CWE | CWE-171. 清洗、规范化和比较错误 CWE-647. 对授权决策使用非规范 URL 路径 |

## 参考文献

- [API 2006] 方法 getCanonicalPath()
- [Harold 1999]

### IDS03-J. 不要记录未经清洗的用户输入

当日志条目包含未经清洗的用户输入时，就会产生日志注入漏洞。恶意用户可以插入伪造的日志数据，从而欺骗系统管理员关于系统行为的判断 [OWASP 2008]。例如，用户可能通过输入回车换行（CRLF）序列将一个合法的日志条目拆分为两个日志条目，其中任何一个都可能具有误导性。可以通过对发送到日志的任何不可信输入进行清洗和验证来防止日志注入攻击。

记录未经清洗的用户输入还可能导致跨信任边界泄露敏感数据，或以违反当地法律或法规的方式存储敏感数据。例如，如果用户可以将未加密的信用卡号码注入日志文件，系统可能会违反 PCI DSS 法规 [PCI 2010]。有关输入清洗的更多详细信息，请参见规则 IDS00-J。

## 不合规代码示例

此不合规代码示例在收到无效请求时记录用户的登录名。未执行任何输入清洗。

```
if (LoginSuccessful) {
    logger.severe("User login succeeded for: " + username);
} else {
    logger.severe("User login failed for: " + username);
}
```

如果没有清洗，则可能发生日志注入攻击。当用户名为 david 时，标准日志消息可能如下所示：

```
May 15, 2011 2:19:10 PM java.util.logging.LogManager$RootLogger log
SEVERE: User login failed for: david
```

如果日志消息中使用的用户名不是 david，而是类似这样的多行字符串：

```
david
May 15, 2011 2:25:52 PM java.util.logging.LogManager$RootLogger log
SEVERE: User login succeeded for: administrator
```

日志将包含以下误导性数据：

```
May 15, 2011 2:19:10 PM java.util.logging.LogManager$RootLogger log
SEVERE: User login failed for: david
May 15, 2011 2:25:52 PM java.util.logging.LogManager$RootLogger log
SEVERE: User login succeeded for: administrator
```

## 合规解决方案

此合规解决方案在记录用户名之前对其进行清洗，从而防止注入攻击。有关输入清洗的更多详细信息，请参见规则 IDS00-J。

```
if (!Pattern.matches("[A-Za-z0-9_]+", username)) {
    // Unsanitized username
    logger.severe("User login failed for unauthorized user");
} else if (LoginSuccessful) {
    logger.severe("User login succeeded for: " + username);
} else {
    logger.severe("User login failed for: " + username);
}
```





### 风险评估

允许未经验证的用户输入被记录，可能导致日志条目被伪造、安全信息泄露，或以违反当地法律法规的方式存储敏感数据。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS03-J | 中等 | 可能 | 中等 | P8 | L2 |

### 相关准则

- ISO/IEC TR 24772:2010 注入 [RST]
- MITRE CWE CWE-144. 行分隔符中和不当
- CWE-150. 转义、元或控制序列中和不当

### 参考文献

- [API 2006]
- [OWASP 2008]
- [PCI DSS 标准]

### IDS04-J. 限制传递给 ZipInputStream 的文件大小

检查 java.util.zip.ZipInputStream 的输入，以防止导致过度消耗系统资源的情况。当资源使用量与导致资源使用的输入数据相比不成比例地大时，可能会发生拒绝服务攻击。zip 算法的特性允许存在 zip 炸弹，其中小文件（例如 ZIP、GIF 或 gzip 编码的 HTTP 内容）在解压缩时会因极端压缩而消耗过多资源。

zip 算法能够产生非常高的压缩比 [Mahmoud 2002]。图 2-1 显示了一个从 148MB 压缩到 590KB 的文件，压缩比超过 200 比 1。该文件由任意重复的数据组成：交替的 a 字符行和 b 字符行。使用针对压缩算法的输入数据，或使用更多输入数据（未针对性），或其他压缩方法，可以轻松获得更高的压缩比。

任何未压缩文件大小超过特定限制的 zip 文件条目都不得解压缩。实际限制取决于平台的功能。

此规则是更通用规则 MSC07-J 的特定实例。

![](img/b6259be037f5d5ecef45363bf3556257_78_0.png)

图 2-1. Zip 文件中具有非常大的压缩比。

### 不符合规范的代码示例

此不符合规范的代码未检查正在解压的文件的资源消耗。它允许操作运行至完成，或直到本地资源耗尽。

```
static final int BUFFER = 512;
// ...

// external data source: filename
BufferedOutputStream dest = null;
FileInputStream fis = new FileInputStream(filename);
ZipInputStream zis = new ZipInputStream(new BufferedInputStream(fis));
ZipEntry entry;
while ((entry = zis.getNextEntry()) != null) {
    System.out.println("Extracting: " + entry);
    int count;
    byte data[] = new byte[BUFFER];
    // write the files to the disk
    FileOutputStream fos = new FileOutputStream(entry.getName());
    dest = new BufferedOutputStream(fos, BUFFER);
    while ((count = zis.read(data, 0, BUFFER)) != -1) {
        dest.write(data, 0, count);
    }
    dest.flush();
    dest.close();
}
zis.close();
```

### 符合规范的解决方案

在此符合规范的解决方案中，while 循环内的代码在提取条目之前使用 ZipEntry.getSize() 方法查找 zip 存档中每个条目的未压缩文件大小。如果要提取的条目太大（在此示例中为 100MB），则抛出异常。

```
static final int TOOBIG = 0x6400000; // 100MB

// ...

// write the files to the disk, but only if file is not insanely big
if (entry.getSize() > TOOBIG) {
    throw new IllegalStateException("File to be unzipped is huge.");
}

if (entry.getSize() == -1) {
    throw new IllegalStateException(
        "File to be unzipped might be huge.");
}

FileOutputStream fos = new FileOutputStream(entry.getName());
dest = new BufferedOutputStream(fos, BUFFER);
while ((count = zis.read(data, 0, BUFFER)) != -1) {
    dest.write(data, 0, count);
}
```

### 风险评估

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS04-J | 低 | 可能 | 高 | P2 | L3 |

### 相关准则

MITRE CWE
CWE-409. 高度压缩数据（数据放大）处理不当

Java 编程语言安全编码指南，第 3.0 版
指南 2-5. 检查输入是否会导致过度资源消耗

### 参考文献

[Mahmoud 2002] 使用 Java API 压缩和解压缩数据

### IDS05-J. 对文件和路径名称使用 ASCII 子集

包含特定字符的文件和路径名称可能会带来麻烦，并可能导致意外行为，从而产生漏洞。在构建文件或路径名称时，以下字符和模式可能会有问题：

- 前导短划线：当程序以文件名作为参数调用时，前导短划线可能会导致问题，因为文件名的第一个字符或前几个字符可能被解释为选项开关。

- 控制字符，例如换行符、回车符和转义：文件名中的控制字符可能导致 shell 脚本和日志记录中出现意外结果。

- 空格：空格可能导致脚本出现问题，并且在未使用双引号将文件名括起来时也会出现问题。

- 无效的字符编码：字符编码可能使对文件和路径名称进行适当验证变得困难。（参见规则 IDS11-J。）

- 命名空间分隔字符：在文件或路径名称中包含命名空间分隔字符可能会导致意外且潜在不安全的行为。

- 命令解释器、脚本和解析器：某些字符在由命令解释器、shell 或解析器处理时具有特殊含义，因此应予以避免。

受 MS-DOS 影响，形式为 xxxxxxxx.xxx 的文件名（其中 x 表示字母数字字符）通常受到现代系统的支持。在某些平台上，文件名区分大小写；而在其他平台上，则不区分大小写。VU#439395 是 C 语言中因未妥善处理大小写敏感性问题而导致的漏洞示例 [VU#439395]。此规则是规则 IDS00-J 的特定实例。

### 不符合规范的代码示例

在以下不符合规范的代码示例中，不安全字符被用作文件名的一部分。

```
File f = new File("A\u0D8AB");
OutputStream out = new FileOutputStream(f);
```

平台可以自由定义不安全字符的自身映射。例如，在 Ubuntu Linux 发行版上测试时，此不符合规范的代码示例生成了以下文件名：

A?

### 符合规范的解决方案

使用仅包含先前描述的 ASCII 子集的描述性文件名。

```
File f = new File("name.ext");
OutputStream out = new FileOutputStream(F);
```

### 不符合规范的代码示例

此不符合规范的代码示例使用用户输入创建文件，而未对输入进行清理。

```
public static void main(String[] args) throws Exception {
    if (args.length < 1) {
        // handle error
    }
    File f = new File(args[0]);
    OutputStream out = new FileOutputStream(F);
    // ...
}
```

未对文件名进行检查以防止有问题的字符。如果攻击者知道此代码存在于用于创建或重命名文件（这些文件稍后将在脚本或某种自动化进程中使用）的程序中，则攻击者可以在输出文件名中选择特定字符，以便为恶意目的混淆后续进程。

### 符合规范的解决方案

在此符合规范的解决方案中，程序使用白名单拒绝不安全的文件名。

```
public static void main(String[] args) throws Exception {
    if (args.length < 1) {
        // handle error
    }
    String filename = args[0];
    Pattern pattern = Pattern.compile("[A-Za-z0-9%&+.,:=_-]");
    Matcher matcher = pattern.matcher(filename);
    if (matcher.find()) {
        // filename contains bad chars, handle error
    }
}
```

```
File f = new File(filename);
OutputStream out = new FileOutputStream(F);
}
```

所有来自不可信来源的文件名都必须进行清理，以确保它们仅包含安全字符。

### 风险评估

未仅使用安全的 ASCII 子集可能导致数据被误解。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS05-J | 中等 | 不太可能 | 中等 | P4 | L3 |

### 相关准则

- CERT C 安全编码标准 MSC09-C. 字符编码—为安全使用 ASCII 子集
- CERT C++ 安全编码标准 MSC09-CPP. 字符编码—为安全使用 ASCII 子集
- ISO/IEC TR 24772:2010 文件名和其他外部标识符的选择 [AJN]
- MITRE CWE CWE-116. 输出编码或转义不当

### 参考文献

- ISO/IEC 646:1991 信息交换用 ISO 7 位编码字符集
- [Kuhn 2006] UNIX/Linux 的 UTF-8 和 Unicode 常见问题解答
- [Wheeler 2003] 5.4，文件名
- [VU#439395]

### IDS06-J. 将用户输入排除在格式字符串之外

Java 格式字符串的解释比 C 等语言更严格 [Seacord 2005]。当任何转换参数未能匹配相应的格式说明符时，标准库实现会抛出适当的异常。这种方法减少了恶意利用的机会。尽管如此，恶意用户输入仍可利用格式字符串，并可能导致信息泄露或拒绝服务。因此，不应将来自不可信来源的字符串纳入格式字符串。





### 不合规代码示例

此不合规代码示例演示了信息泄露问题。它接受信用卡到期日期作为输入参数，并在格式字符串中使用它。

```
class Format {
  static Calendar c =
      new GregorianCalendar(1995, GregorianCalendar.MAY, 23);
  public static void main(String[] args) {
    // args[0] is the credit card expiration date
    // args[0] can contain either %1$tm, %1$te or %1$tY as malicious
    // arguments
    // First argument prints 05 (May), second prints 23 (day)
    // and third prints 1995 (year)
    // Perform comparison with c, if it doesn't match print the
    // following line
    System.out.printf(args[0] +
        " did not match! HINT: It was issued on %1$terd of some month", c);
  }
}
```

在没有适当输入验证的情况下，攻击者可以通过提供包含格式字符串参数 %1$tm、%1$te 或 %1$tY 之一的输入，来确定正在验证输入的日期。

### 合规解决方案

此合规解决方案确保用户生成的输入被排除在格式字符串之外。

```
class Format {
  static Calendar c =
      new GregorianCalendar(1995, GregorianCalendar.MAY, 23);
  public static void main(String[] args) {
    // args[0] is the credit card expiration date
    // Perform comparison with c,
    // if it doesn't match print the following line
    System.out.printf(" %s did not match! " +
        "HINT: It was issued on %1$terd of some month", args[0], c);
  }
}
```

### 风险评估

允许用户输入污染格式字符串可能导致信息泄露或拒绝服务。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS06-J | 中等 | 不太可能 | 中等 | P4 | L3 |

**自动化检测** 执行污点分析的静态分析工具可以诊断此规则的一些违规情况。

- **CERT C 安全编码标准** FIO30-C. 将用户输入排除在格式字符串之外
- **CERT C++ 安全编码标准** FIO30-CPP 将用户输入排除在格式字符串之外
- **ISO/IEC TR 24772:2010** 注入 [RST]
- **MITRE CWE** CWE-134. 不受控的格式字符串
- **[API 2006]** 类 Formatter
- **[Seacord 2005]** 第 6 章，格式化输出

### IDS07-J. 不要将不受信任、未经净化的数据传递给 Runtime.exec() 方法

外部程序通常被调用以执行整个系统所需的功能。这是一种复用形式，甚至可能被视为一种粗糙的基于组件的软件工程。当应用程序未能净化不受信任的输入，并将其用于外部程序的执行时，就会发生命令和参数注入漏洞。

每个 Java 应用程序都有一个 Runtime 类的单一实例，允许应用程序与其运行环境进行交互。当前运行时可以从 Runtime.getRuntime() 方法获得。Runtime.exec() 的语义定义不清，因此最好不要过度依赖其行为，但通常它直接调用命令而不使用 shell。如果你需要 shell，可以在 POSIX 上使用 /bin/sh -c，在 Windows 上使用 cmd.exe。将命令行作为单个字符串的 exec() 变体使用 StringTokenizer 拆分它。在 Windows 上，这些标记在执行前会重新串联成单个参数字符串。

因此，除非显式调用命令解释器，否则命令注入攻击无法成功。但是，当参数包含空格、双引号等，或以 - 或 / 开头以指示开关时，可能会发生参数注入攻击。

此规则是规则 IDS00-J 的特定实例。任何源自程序信任边界之外的字符串数据，在当前平台上作为命令执行之前都必须经过净化。

### 不合规代码示例 (Windows)

此不合规代码示例使用 `dir` 命令提供目录列表。这是通过使用 `Runtime.exec()` 调用 Windows `dir` 命令实现的。

```
class DirList {
    public static void main(String[] args) throws Exception {
        String dir = System.getProperty("dir");
        Runtime rt = Runtime.getRuntime();
        Process proc = rt.exec("cmd.exe /C dir " + dir);
        int result = proc.waitFor();
        if (result != 0) {
            System.out.println("process error: " + result);
        }
        InputStream in = (result == 0) ? proc.getInputStream() :
            proc.getErrorStream();
        int c;
        while ((c = in.read()) != -1) {
            System.out.print((char) c);
        }
    }
}
```

因为 `Runtime.exec()` 接收来自环境的未经净化的数据，此代码易受命令注入攻击。

攻击者可以使用以下命令利用此程序：

```
java -Ddir='dummy & echo bad' Java
```

实际执行的命令是两个命令：

```
cmd.exe /C dir dummy & echo bad
```

它首先尝试列出不存在的 `dummy` 文件夹，然后将 `bad` 打印到控制台。

### 不合规代码示例 (POSIX)

此不合规代码示例提供相同的功能，但使用 POSIX `ls` 命令。与 Windows 版本的唯一区别是传递给 `Runtime.exec()` 的参数。

```
class DirList {
    public static void main(String[] args) throws Exception {
        String dir = System.getProperty("dir");
        Runtime rt = Runtime.getRuntime();
        Process proc = rt.exec(new String[] {"sh", "-c", "ls " + dir});
        int result = proc.waitFor();
        if (result != 0) {
            System.out.println("process error: " + result);
        }
        InputStream in = (result == 0) ? proc.getInputStream() :
                proc.getErrorStream();
        int c;
        while ((c = in.read()) != -1) {
            System.out.print((char) c);
        }
    }
}
```

攻击者可以提供与前一个不合规代码示例中相同的命令，产生类似效果。实际执行的命令是：

```
sh -c 'ls dummy & echo bad'
```

### 合规解决方案（净化）

此合规解决方案通过仅允许传递给 Runtime.exec() 的参数中包含一小组白名单字符来净化不受信任的用户输入；所有其他字符都被排除。

```
// ...
if (!Pattern.matches("[0-9A-Za-z.]+", dir)) {
// Handle error
}
// ...
```

虽然这是一个合规解决方案，但这种净化方法会拒绝有效的目录。此外，由于所调用的命令解释器取决于系统，很难确定此解决方案能防止 Java 程序可能运行的每个平台上的命令注入。

### 合规解决方案（受限用户选择）

此合规解决方案通过仅将受信任的字符串传递给 Runtime.exec() 来防止命令注入。虽然用户可以控制使用哪个字符串，但用户不能直接将字符串数据提供给 Runtime.exec()。

```
// ...
String dir = null;
// only allow integer choices
int number = Integer.parseInt(System.getProperty("dir"));
switch (number) {
  case 1: {
    dir = "data1";
    break; // Option 1
  }
  case 2: {
    dir = "data2";
    break; // Option 2
  }
  default: // invalid
    break;
}
if (dir == null) {
  // handle error
}
```

此合规解决方案对可能列出的目录进行了硬编码。
如果有许多可用目录，此解决方案可能会很快变得难以管理。
更具可扩展性的解决方案是从属性文件中读取所有允许的目录到 java.util.Properties 对象中。

### 合规解决方案（避免使用 Runtime.exec()）

当执行系统命令完成的任务可以通过其他方式完成时，几乎总是建议这样做。此合规解决方案使用 File.list() 方法提供目录列表，消除了命令或参数注入攻击的可能性。

```
import java.io.File;

class DirList {
  public static void main(String[] args) throws Exception {
    File dir = new File(System.getProperty("dir"));
    if (!dir.isDirectory()) {
      System.out.println("Not a directory");
    } else {
      for (String file : dir.list()) {
        System.out.println(file);
      }
    }
  }
}





## 风险评估

将不可信、未经清理的数据传递给 Runtime.exec() 方法可能导致命令和参数注入攻击。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS07-J | 高 | 可能 | 中等 | P12 | L1 |

## 相关漏洞

- [CVE-2010-0886] Sun Java Web Start 插件命令行参数注入
- [CVE-2010-1826] updateSharingDs 处理 Mach RPC 消息中的命令注入
- [T-472] Mac OS X Java updateSharingD 命令注入缺陷允许本地用户提升权限

## 相关指南

- CERT C 安全编码标准：ENV03-C. 调用外部程序时清理环境
- ENV04-C. 如果不需要命令处理器，请勿调用 system()
- CERT C++ 安全编码标准：ENV03-CPP. 调用外部程序时清理环境
- ENV04-CPP. 如果不需要命令处理器，请勿调用 system()
- ISO/IEC TR 24772:2010 注入 [RST]
- MITRE CWE: CWE-78. 未对用于操作系统命令的特殊元素进行适当中和（“操作系统命令注入”）

## 参考文献

- [Chess 2007] 第 5 章，处理输入，“命令注入”
- [OWASP 2005]
- [Permissions 2008]

### IDS08-J. 清理传递给正则表达式的不可信数据

正则表达式广泛用于匹配文本字符串。例如，POSIX grep 实用程序支持正则表达式，用于在指定文本中查找模式。

有关正则表达式的入门信息，请参阅 Java 教程 [Tutorials 08]。

java.util.regex 包提供了 Pattern 类，它封装了正则表达式的编译表示，以及 Matcher 类，后者是一个引擎，使用 Pattern 对 CharSequence 执行匹配操作。

Java 强大的正则表达式（regex）功能必须受到保护，防止被滥用。攻击者可能提供恶意输入，以修改原始正则表达式，使其不符合程序规范。这种攻击向量称为正则表达式注入（regex injection），可能影响控制流、导致信息泄露或导致拒绝服务（DoS）漏洞。

Java 正则表达式的某些结构和属性容易被利用：

- 匹配标志：不可信输入可能会覆盖传递给 Pattern.compile() 方法的匹配选项（无论是否传递了这些选项）。

- 贪婪性：不可信输入可能试图注入一个正则表达式，更改原始正则表达式以尽可能多地匹配字符串，从而暴露敏感信息。

- 分组：程序员可以将正则表达式的部分括在括号中，以对组执行某些常见操作。攻击者可能通过提供不可信输入来更改分组。

应在使用前对不可信输入进行清理，以防止正则表达式注入。当用户必须将正则表达式作为输入指定时，必须小心确保原始正则表达式不会不受限制地被修改。在将用户提供的字符串传递给正则表达式解析器之前，对字符（如字母和数字）进行白名单过滤是一种良好的输入清理策略。程序员应仅向用户提供非常有限的正则表达式功能子集，以最大限度地减少滥用的可能性。

### 正则表达式注入示例

假设系统日志文件包含各种系统进程输出的消息。某些进程生成公共消息，某些进程生成标记为“私密”的敏感消息。以下是示例日志文件：

```
10:47:03 private[423] Successful logout name: usr1 ssn: 111223333
10:47:04 public[48964] Failed to resolve network service
10:47:04 public[1] (public.message[49367]) Exited with exit code: 255
10:47:43 private[423] Successful login name: usr2 ssn: 444556666
10:48:08 public[48964] Backup failed with error: 19
```

用户希望搜索日志文件中的有趣消息，但必须禁止其查看私密消息。程序可以通过允许用户提供将成为以下正则表达式一部分的搜索文本来实现此目的：

```
(.+? public\[\d+\] .+<SEARCHTEXT>.*)
```

但是，如果攻击者可以用任何字符串替换 <SEARCHTEXT>，他可以使用以下文本执行正则表达式注入：

```
.*|(.*)
```

当注入到正则表达式中时，正则表达式变为：

```
(.+? public\[\d+\] .+.*))|(.*)
```

此正则表达式将匹配日志文件中的任何行，包括私密行。

### 不合规代码示例

此不合规代码示例定期将日志文件加载到内存中，并允许客户端通过将关键字作为参数传递给 suggestSearches() 来获取关键字搜索建议。

```
public class Keywords {
 private static ScheduledExecutorService scheduler
 = Executors.newSingleThreadScheduledExecutor();
 private static CharBuffer log;
 private static final Object lock = new Object();
 // Map log file into memory, and periodically reload
 static
 try {
 FileChannel channel = new FileInputStream(
 "path").getChannel();
 // Get the file's size and map it into memory
 int size = (int) channel.size();
 final MappedByteBuffer mappedBuffer = channel.map(
 FileChannel.MapMode.READ_ONLY, 0, size);
 Charset charset = Charset.forName("ISO-8859-15");
 final CharsetDecoder decoder = charset.newDecoder();
 log = decoder.decode(mappedBuffer); // Read file into char buffer
 Runnable periodicLogRead = new Runnable() {
     @Override public void run() {
         synchronized(lock) {
             try {
                 log = decoder.decode(mappedBuffer);
             } catch (CharacterCodingException e) {
                 // Forward to handler
             }
         }
     };
     scheduler.scheduleAtFixedRate(periodicLogRead,
         0, 5, TimeUnit.SECONDS);
 } catch (Throwable t) {
     // Forward to handler
 }
}

public static Set<String> suggestSearches(String search) {
    synchronized(lock) {
        Set<String> searches = new HashSet<String>();

        // Construct regex dynamically from user string
        String regex = "(.?+" + public|\\d+|)+".*" + search + ".*")";
        Pattern keywordPattern = Pattern.compile(regex);
        Matcher logMatcher = keywordPattern.matcher(log);
        while (logMatcher.find()) {
            String found = logMatcher.group(1);
            searches.add(found);
        }
        return searches;
    }
}
```

此代码允许受信任用户搜索诸如“error”之类的公共日志消息。但是，它也允许恶意攻击者执行之前描述的正则表达式注入。

### 合规解决方案（白名单）

此合规解决方案从搜索字符串中过滤掉非字母数字字符（空格和单引号除外），从而防止之前描述的正则表达式注入。

```
public class Keywords {
  // ...
  public static Set<String> suggestSearches(String search) {
    synchronized(lock) {
      Set<String> searches = new HashSet<String>();
      StringBuilder sb = new StringBuilder(search.length());
      for (int i = 0; i < search.length(); ++i) {
        char ch = search.charAt(i);
        if (Character.isLetterOrDigit(ch) ||
            ch == '.' ||
            ch == '\\') {
          sb.append(ch);
        }
      }
      search = sb.toString();
      // Construct regex dynamically from user string
      // String regex = "(.?.* + public\\[\\d+\\] +.*" + search + ".*)";
      // ...
    }
  }
}
```

此解决方案还限制了有效搜索词的集合。例如，用户可能不再搜索“name =”，因为 = 字符将从正则表达式中被清理掉。

### 合规解决方案

缓解此漏洞的另一种方法是在匹配之前过滤掉敏感信息。此类解决方案要求在每次定期刷新日志文件时都执行过滤，从而带来额外的复杂性和性能开销。如果日志格式发生变化但该类未随之重构以适应这些变化，敏感信息仍可能泄露。

## 风险评估

未能清理作为正则表达式一部分的不可信数据可能导致敏感信息泄露。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS08-J | 中等 | 不太可能 | 中等 | P4 | L3 |





## 相关指南

MITRE CWE CWE-625. 宽松正则表达式

## 参考文献

- [教程 08] 正则表达式
- [CVE 05] CVE-2005-1949

### IDS09-J. 在未指定适当区域设置的情况下，不要在区域设置相关数据上使用区域设置相关方法

当在未指定区域设置的情况下，对区域设置相关数据使用区域设置相关方法时，可能会产生意外结果。编程语言标识符、协议键和 HTML 标记通常在特定区域设置中指定，通常是 Locale.ENGLISH。甚至可能通过更改默认区域设置来绕过输入过滤器，这可能会改变区域设置相关方法的行为。例如，当字符串转换为大写时，可能会被声明为有效；然而，在后续执行期间将字符串更改回小写可能会导致黑名单字符串。

任何在不可信数据上调用区域设置相关方法的程序都必须显式指定要与这些方法一起使用的区域设置。

### 不符合规范的代码示例

此不符合规范的代码示例使用区域设置相关的 String.toUpperCase() 方法将 HTML 标记转换为大写。虽然英语区域设置会将“title”转换为“TITLE”，但土耳其语区域设置会将“title”转换为“T?TLE”，其中“?”是字符上方带点的拉丁文大写字母“I” [API 2006]。

```
"title".toUpperCase();
```

### 符合规范的解决方案（显式区域设置）

此符合规范的解决方案显式将区域设置设置为英语，以避免意外结果。

```
"title".toUpperCase(Locale.ENGLISH);
```

此规则也适用于 String.equalsIgnoreCase() 方法。

### 符合规范的解决方案（默认区域设置）

此符合规范的解决方案在进行字符串操作之前将默认区域设置设置为英语。

```
Locale.setDefault(Locale.ENGLISH);
"title".toUpperCase();
```

### 风险评估

在使用区域设置相关方法处理区域设置相关数据时未能指定适当的区域设置，可能会导致意外行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS09-J | 中 | 可能 | 中 | P8 | L2 |

### 参考文献

[API 2006] 类 String

### IDS10-J. 不要在两个数据结构之间拆分字符

旧软件经常假设字符串中的每个字符占用 8 位（一个 Java 字节）。Java 语言假设字符串中的每个字符占用 16 位（一个 Java char）。不幸的是，Java byte 和 Java char 数据类型都无法表示所有可能的 Unicode 字符。许多字符串使用支持可变大小字符的编码（例如 UTF-8）进行存储或通信。

虽然 Java 字符串存储为字符数组，并可以表示为字节数组，但字符串中的单个字符可能由两个或多个连续的 byte 或 char 类型元素表示。拆分 char 或 byte 数组有拆分多字节字符的风险。

忽略补充字符、多字节字符或组合字符（修改其他字符的字符）的可能性，可能会允许攻击者绕过输入验证检查。因此，字符不得在两个数据结构之间拆分。

### 多字节字符

多字节编码用于需要多于一个字节来唯一标识每个组成字符的字符集。例如，日语编码 Shift-JIS（如下所示）支持多字节编码，其中最大字符长度为两个字节（一个前导字节和一个尾随字节）。

| 字节类型 | 范围 |
| :--- | :--- |
| 单字节 | 0x00 到 0x7F 和 0xA0 到 0xDF |
| 前导字节 | 0x81 到 0x9F 和 0xE0 到 0xFC |
| 尾随字节 | 0x40–0x7E 和 0x80–0xFC |

尾随字节范围与单字节和前导字节字符的范围重叠。当多字节字符跨越缓冲区边界分离时，其解释可能与未跨越缓冲区边界时不同；这种差异源于其组成字节的歧义性 [Phillips 2005]。

### 补充字符

根据 Java API [API 2006] 类 Character 文档（Unicode 字符表示）：

char 数据类型基于原始 Unicode 规范，该规范将字符定义为固定宽度 16 位实体。Unicode 标准此后已更改，以允许表示需要多于 16 位的字符。合法代码点的范围现在为 \u0000 到 \u10FFFF，称为 Unicode 标量值。

Java 2 平台在 char 数组以及 String 和 StringBuffer 类中使用 UTF-16 表示。在此表示中，补充字符表示为一对 char 值，第一个来自高代用项范围 (\uD800–\uDBFF)，第二个来自低代用项范围 (\uDC00–\uDFFF)。

int 值表示所有 Unicode 代码点，包括补充代码点。int 的低 21 位（最低有效位）用于表示 Unicode 代码点，高 11 位（最高有效位）必须为零。除非另有说明，关于补充字符和代用项 char 值的行为如下：

- 仅接受 char 值的方法不支持补充字符。它们将代用项范围中的 char 值视为未定义字符。例如，Character.isLetter('\uD840') 返回 false，即使此特定值后跟字符串中的任何低代用项值都将表示一个字母。
- 接受 int 值的方法支持所有 Unicode 字符，包括补充字符。例如，Character.isLetter(0x2F81A) 返回 true，因为代码点值表示一个字母（一个 CJK 表意文字）。

### 不符合规范的代码示例（读取）

此不符合规范的代码示例尝试从套接字读取最多 1024 字节并从此数据构建一个 String。它通过在 while 循环中读取字节来实现此操作，如规则 FIO10-J 所建议。如果它检测到套接字中有超过 1024 字节可用，它会抛出异常。这防止不可信输入可能耗尽程序的内存：

```
public final int MAX_SIZE = 1024;

public String readBytes(Socket socket) throws IOException {
    InputStream in = socket.getInputStream();
    byte[] data = new byte[MAX_SIZE+1];
    int offset = 0;
    int bytesRead = 0;
    String str = new String();
    while ((bytesRead = in.read(data, offset, data.length - offset))
            != -1) {
        offset += bytesRead;
        str += new String(data, offset, data.length - offset, "UTF-8");
        if (offset > data.length) {
            throw new IOException("Too much input");
        }
    }
    in.close();
    return str;
}
```

此代码未考虑多字节编码表示的字符与循环迭代之间边界的交互作用。如果在一次 read() 操作中从数据流读取的最后一个字节是多字节字符的前导字节，则尾随字节要到 while 循环的下一次迭代才会遇到。但是，多字节编码在循环内构建新 String 时得到解析。因此，多字节编码可能被错误地解释。

### 符合规范的解决方案（读取）

此符合规范的解决方案将字符串的创建推迟到所有数据都可用时。

```
public final int MAX_SIZE = 1024;
public String readBytes(Socket socket) throws IOException {
InputStream in = socket.getInputStream();
byte[] data = new byte[MAX_SIZE+1];
int offset = 0;
int bytesRead = 0;
while ((bytesRead = in.read(data, offset, data.length - offset))
!= -1) {
offset += bytesRead;
if (offset > data.length) {
throw new IOException("Too much input");
}
}
String str = new String(data, "UTF-8");
in.close();
return str;
}
```

此代码通过将结果字符串的构建推迟到数据完全读取后，避免了跨缓冲区拆分多字节编码字符。

### 符合规范的解决方案（Reader）

此符合规范的解决方案使用 Reader 而不是 InputStream。Reader 类会即时将字节转换为字符，因此避免了拆分多字节字符的风险。如果套接字提供的字符数超过 1024 个（而不是 1024 个字节），此例程将中止。

```
public final int MAX_SIZE = 1024;
public String readBytes(Socket socket) throws IOException {
InputStream in = socket.getInputStream();
Reader r = new InputStreamReader(in, "UTF-8");
char[] data = new char[MAX_SIZE+1];
int offset = 0;
int charsRead = 0;
String str = new String(data);
```





```
while ((charsRead = r.read(data, offset, data.length - offset)) != -1) {
    offset += charsRead;
    str += new String(data, offset, data.length - offset);
    if (offset >= data.length) {
        throw new IOException("Too much input");
    }
}
in.close();
return str;
}
```

### 不符合规范的代码示例（子字符串）

此不符合规范的代码示例试图从字符串中修剪前导字母。它无法完成此任务，因为 Character.isLetter() 不支持补充字符和组合字符 [Hornig 2007]。

```
// Fails for supplementary or combining characters
public static String trim_bad1(String string) {
    char ch;
    int i;
    for (i = 0; i < string.length(); i += 1) {
        ch = string.charAt(i);
        if (!Character.isLetter(ch)) {
            break;
        }
    }
    return string.substring(i);
}
```

### 不符合规范的代码示例（子字符串）

此不符合规范的代码示例试图通过使用 String.codePointAt() 方法来纠正该问题，该方法接受 int 参数。这对补充字符有效，但对组合字符无效 [Hornig 2007]。

```
// Fails for combining characters
public static String trim_bad2(String string) {
  int ch;
  int i;
  for (i = 0; i < string.length(); i += Character.charCount(ch)) {
    ch = string.codePointAt(i);
    if (!Character.isLetter(ch)) {
      break;
    }
  }
  return string.substring(i);
}
```

### 符合规范的解决方案（子字符串）

此符合规范的解决方案同时适用于补充字符和组合字符 [Hornig 2007]。根据 Java API [API 2006] 类 java.text.BreakIterator 的文档：

> BreakIterator 类实现用于查找文本中边界位置的方法。BreakIterator 的实例维护当前位置并扫描文本，返回边界发生处的字符索引。

返回的边界可能是补充字符、组合字符序列或合字簇的边界。例如，带重音字符可能存储为基础字符和变音符号。

```
public static String trim_good(String string) {
  BreakIterator iter = BreakIterator.getCharacterInstance();
  iter.setText(string);
  int i;
  for (i = iter.first(); i != BreakIterator.DONE; i = iter.next()) {
    int ch = string.codePointAt(i);
    if (!Character.isLetter(ch)) {
      break;
    }
  }
  // Reached first or last text boundary
  if (i == BreakIterator.DONE) {
    // The input was either blank or had only (leading) letters
    return "";
  } else {
    return string.substring(i);
  }
}
```

要执行区分语言环境的 String 比较以用于搜索和排序，请使用 java.text.Collator 类。

### 风险评估

未能正确考虑补充字符和组合字符可能导致意外行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS10-J | 低 | 不太可能 | 中等 | P2 | L3 |

### 参考文献

- [API 2006] 类 Character 和 BreakIterator
- [Hornig 2007] 问题领域：字符

### IDS11-J. 验证前消除非字符代码点

在 Unicode 5.2 之前的某些版本中，符合性条款 C7 允许删除非字符代码点。例如，Unicode 5.1 的符合性条款 C7 规定 [Unicode 2007]：

> C7. 当进程声称不修改有效编码字符序列的解释时，除非将字符序列替换为其规范等效序列或删除非字符代码点，否则不得对该编码字符序列做任何更改。

根据 Unicode 技术报告 #36，Unicode 安全注意事项 [Davis 2008b]，第 3.5 节，“非字符的删除”：

每当字符被不可见地删除（而不是替换），例如在此较旧版本的 C7 中时，可能会导致安全问题。问题如下：网关可能正在检查敏感字符序列，例如“delete”。如果传入的是“deXlete”，其中 X 是非字符，则网关会让它通过。序列“deXlete”本身可能无害。但是，假设后来在网关之后，内部进程不可见地删除 X。在这种情况下，敏感字符序列就会形成，并可能导致安全漏洞。

任何字符串修改（包括删除或替换非字符代码点）都必须在执行任何字符串验证之前进行。

### 不符合规范的代码示例

此不符合规范的代码示例仅接受有效的 ASCII 字符并删除任何非 ASCII 字符。它还检查 <script> 标签的存在。

输入验证在删除非 ASCII 字符之前执行。因此，攻击者可以伪装 <script> 标签并绕过验证检查。

```
// "\uFEFF" is a non-character code point
String s = "<scr" + "\uFEFF" + "ipt>";
s = Normalizer.normalize(s, Form.NFKC);
// Input validation
Pattern pattern = Pattern.compile("<script>");
Matcher matcher = pattern.matcher(s);
if (matcher.find()) {
    System.out.println("Found black listed tag");
} else {
// ...
}
// Deletes all non-valid characters
s = s.replaceAll("\\p{ASCII}", "");
// s now contains "<script>"
```

### 符合规范的解决方案

此符合规范的解决方案使用 Unicode 序列 \uFFFD 替换未知或不可表示的字符，该序列保留用于表示此状况。它还在执行任何其他清理（特别是检查 <script>）之前进行此替换。这确保了恶意输入无法绕过过滤器。

```
String s = "<scr" + "\uFEFF" + "ipt>";
s = Normalizer.normalize(s, Form.NFKC);
// Replaces all non-valid characters with unicode U+FFFD
s = s.replaceAll("\\p{ASCII}", "\uFFFD");
Pattern pattern = Pattern.compile("<script>");
Matcher matcher = pattern.matcher(s);
if (matcher.find()) {
    System.out.println("Found blacklisted tag");
} else {
// ...
}
```

根据 Unicode 技术报告 #36，Unicode 安全注意事项 [Davis 2008b]，“U+FFFD 通常没有问题，因为它专门为此类目的而设计。也就是说，由于它在编程语言或结构化数据中没有语法含义，它通常只会导致解析失败。但是，在输出字符集不是 Unicode 的情况下，此字符可能不可用。”

### 风险评估

删除非字符代码点可能允许恶意输入绕过验证检查。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| IDS11-J | 高 | 可能 | 中等 | P1 | L1 |

### 相关指南

MITRE CWE CWE-182. 数据坍缩为不安全值

### 参考文献

- [API 2006]
- [Davis 2008b] 3.5，非字符的删除
- [Weber 2009] 处理意外：字符删除
- [Unicode 2007]
- [Unicode 2011]

### IDS12-J. 在不同字符编码之间执行 String 数据的无损转换

在不同字符编码之间转换 String 对象可能导致数据丢失。

根据 Java API [API 2006]，String.getBytes(Charset) 方法文档：

> 此方法始终使用此字符集的默认替换字节数组替换格式错误的输入和不可映射字符序列。

当必须将 String 转换为字节（例如，用于写入文件）且字符串可能包含不可映射字符序列时，必须执行适当的字符编码。

### 不符合规范的代码示例

此不符合规范的代码示例 [Hornig 2007] 在字符串包含指定字符集无法表示的字符时会损坏数据。

```
// Corrupts data on errors
public static byte[] toCodePage_bad(String charset, String string)
    throws UnsupportedEncodingException {
    return string.getBytes(charset);
}

// Fails to detect corrupt data
public static String fromCodePage_bad(String charset, byte[] bytes)
    throws UnsupportedEncodingException {
    return new String(bytes, charset);
}
```

### 符合规范的解决方案

java.nio.charset.CharsetEncoder 类可以将 16 位 Unicode 字符序列转换为特定字符集中的字节序列，而 java.nio.charset.CharacterDecoder 类可以执行逆过程 [API 2006]。有关更多信息，另请参见规则 FIO11-J。

此符合规范的解决方案 [Hornig 2007] 使用 CharsetEncoder 和 CharsetDecoder 类来处理编码转换。

```
public static byte[] toCodePage_good(String charset, String string)
    throws IOException {
    Charset cs = Charset.forName(charset);
    CharsetEncoder coder = cs.newEncoder();
    ByteBuffer bytebuf = coder.encode(CharBuffer.wrap(string));
    byte[] bytes = new byte[bytebuf.limit()];
    bytebuf.get(bytes);
    return bytes;
}

public static String fromCodePage_good(String charset, byte[] bytes)
    throws CharacterCodingException {
    Charset cs = Charset.forName(charset);
    CharsetDecoder coder = cs.newDecoder();
    CharBuffer charbuf = coder.decode(ByteBuffer.wrap(bytes));
    return charbuf.toString();
}
```





### 非合规代码示例

此非合规代码示例 [Hornig 2007] 尝试以指定编码将字符串追加到文本文件中。这是错误的，因为 String 可能包含无法表示的字符。

```java
// Corrupts data on errors
public static void toFile_bad(String charset, String filename,
String string) throws IOException {
FileOutputStream stream = new FileOutputStream(filename, true);
OutputStreamWriter writer = new OutputStreamWriter(stream, charset);
writer.write(string, 0, string.length());
writer.close();
}
```

### 合规解决方案

此合规解决方案 [Hornig 2007] 使用 CharsetEncoder 类来执行所需功能。

```java
public static void toFile_good(String filename, String string,
String charset) throws IOException {
Charset cs = Charset.forName(charset);
CharsetEncoder coder = cs.newEncoder();
FileOutputStream stream = new FileOutputStream(filename, true);
OutputStreamWriter writer = new OutputStreamWriter(stream, coder);
writer.write(string, 0, string.length());
writer.close();
}
```

使用 FileInputStream 和 InputStreamReader 对象从文件中读回数据。InputStreamReader 接受一个可选的 CharsetDecoder 参数，该参数必须与之前用于写入文件的参数相同。

### 风险评估

使用非标准方法执行字符集相关转换可能导致数据丢失。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS12-J | 低 | 可能 | 中等 | P4 | L3 |

### 相关指南

MITRE CWE CWE-838. 输出上下文的编码不当 CWE-116. 输出的编码或转义不当

### 参考文献

[API 2006] 类 String [Hornig 2007] 全球问题领域：字符编码

### IDS13-J. 文件或网络 I/O 两端使用兼容编码

每个 Java 平台都有一个默认字符编码。可用编码列在 Supported Encodings 文档 [Encodings 2006] 中。字符与字节序列之间的转换需要字符编码来指定转换的详细信息。如果没有显式指定编码，此类转换将使用系统默认编码。当字符转换为要作为输出发送的字节数组、跨某个通信通道传输、输入并转换回字符时，对话双方必须使用兼容编码。字符编码不一致可能导致数据损坏。

根据 Java API [API 2006] 中的 String 类：

> > 新 String 的长度是字符集的函数，因此可能不等于字节数组的长度。当给定字节在给定字符集中无效时，此构造函数的行为未指定。

预期为有效字符串的二进制数据可通过异常 FIO11-EX0 读取并转换为字符串。

### 非合规代码示例

此非合规代码示例读取字节数组，并使用平台的默认字符编码将其转换为 String。当默认编码与用于生成字节数组的编码不同时，生成的 String 很可能不正确。当部分输入在默认编码中没有有效的字符表示时，可能会发生未定义行为。

```java
FileInputStream fis = null;
try {
    fis = new FileInputStream("SomeFile");
    DataInputStream dis = new DataInputStream(fis);
    byte[] data = new byte[1024];
    dis.readFully(data);
    String result = new String(data);
} catch (IOException x) {
    // handle error
} finally {
    if (fis != null) {
        try {
            fis.close();
        } catch (IOException x) {
            // Forward to handler
        }
    }
}
```

### 合规解决方案

此合规解决方案在 String 构造函数的第二个参数中显式指定了预期的字符编码。

```java
FileInputStream fis = null;
try {
    fis = new FileInputStream("SomeFile");
    DataInputStream dis = new DataInputStream(fis);
    byte[] data = new byte[1024];
    dis.readFully(data);
    String result = new String(data, encoding); // for example, "UTF-16LE"
} catch (IOException x) {
    // handle error
} finally {
    if (fis != null) {
        try {
            fis.close();
        } catch (IOException x) {
            // Forward to handler
        }
    }
}
```

### 异常

IDS13-EX0: 当数据由使用相同平台和默认字符编码的 Java 应用程序生成，并通过安全通信通道传输时，接收端可以省略显式字符编码（有关详细信息，请参见 MSC00-J）。

### 风险评估

在执行文件或网络 I/O 时未指定字符编码可能导致数据损坏。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| IDS13-J | 低 | 不太可能 | 中等 | P2 | L3 |

自动检测 对此漏洞进行可靠的自动检测不可行。

### 参考文献

[Encodings 2006]

本页故意留空

## 声明和初始化 (DCL)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| DCL00-J. 防止类初始化循环 | 75 |
| DCL01-J. 不要重用 Java 标准库中的公共标识符 | 79 |
| DCL02-J. 将所有增强 for 语句的循环变量声明为 final | 81 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DCL00-J | 低 | 不太可能 | 中等 | P2 | L3 |
| DCL01-J | 低 | 不太可能 | 中等 | P2 | L3 |
| DCL02-J | 低 | 不太可能 | 低 | P3 | L3 |

### DCL00-J. 防止类初始化循环

根据 Java 语言规范 (JLS) §12.4，“类和接口的初始化” [JLS 2005]：

类的初始化包括执行其静态初始化器以及类中声明的静态字段（类变量）的初始化器。

换句话说，静态字段的存在会触发类的初始化。但是，静态字段也可能依赖于另一个类的静态初始化，从而可能创建初始化循环。JLS 还在 8.8.3.2，“类变量的初始化器” [JLS 2005] 中指出：

在运行时，首先初始化为 final 且使用编译时常量值初始化的静态变量。

此说法可能具有误导性，因为它不适用于使用在后续阶段初始化的静态 final 字段值的实例。将字段声明为 static final 不足以保证其在被读取之前已完全初始化。

一般而言，程序应该（在安全敏感的程序中必须）消除所有类初始化循环。

### 非合规代码示例（类内循环）

此非合规代码示例包含一个类内初始化循环。

```java
public class Cycle {
private final int balance;
private static final Cycle c = new Cycle();
// Random deposit
private static final int deposit = (int) (Math.random() * 100);

public Cycle() {
balance = deposit - 10; // Subtract processing fee
}

public static void main(String[] args) {
System.out.println("The account balance is: " + c.balance);
}
}
```

Cycle 类声明了一个私有静态 final 类变量，该变量初始化为 Cycle 类的新实例。静态初始化器保证在首次使用静态类成员或首次调用构造函数之前被调用一次。

程序员的意图是通过从存入的金额中减去处理费来计算账户余额。但是，c 类变量的初始化发生在 deposit 字段初始化之前，因为它在词汇上出现在 deposit 字段初始化之前。因此，构造函数看到的 deposit 值，



在c的静态初始化期间调用时，deposit的初始值为0，而不是随机值。因此，余额始终计算为-10。

JLS允许实现忽略此类递归初始化循环的可能性 [Bloch 2005a]。

### 合规解决方案（类内循环）

此合规解决方案更改了类Cycle的初始化顺序，以便在不创建任何依赖循环的情况下初始化字段。具体来说，c的初始化在词法上放在deposit初始化之后，因此在deposit完全初始化后按时间发生。

```
public class Cycle {
    private final int balance;
    // Random deposit
    private static final int deposit = (int) (Math.random() * 100);
    // Inserted after initialization of required fields
    private static final Cycle c = new Cycle();
    public Cycle() {
        balance = deposit - 10; // Subtract processing fee
    }
    public static void main(String[] args) {
        System.out.println("The account balance is: " + c.balance);
    }
}
```

当涉及许多字段时，此类初始化循环变得隐蔽。因此，确保控制流中没有此类循环非常重要。

虽然此合规解决方案防止了初始化循环，但它依赖于声明顺序，因此很脆弱；软件的后续维护者可能不知道必须保持声明顺序以保持正确性。因此，此类依赖必须在代码中明确记录。

### 不合规代码示例（类间循环）

此不合规代码示例声明了两个类，其静态变量的值相互依赖。当类一起查看时（如这里所示），循环很明显，但分别查看类时容易遗漏。

```
class A {
public static final int a = B.b + 1;
// ...
}

class B {
public static final int b = A.a + 1;
// ...
}
```

类的初始化顺序可能不同，因此会导致A.a和B.b计算出不同的值。当类A首先初始化时，A.a的值为2，B.b的值为1。当类B首先初始化时，这些值会颠倒。

### 合规解决方案（类间循环）

此合规解决方案通过消除一个依赖来打破类间循环。

```
class A {
public static final int a = 2;
// ...
}
// class B unchanged: b = A.a + 1
```

循环打破后，无论初始化顺序如何，初始值始终为A.a = 2和B.b = 3。

### 风险评估

初始化循环可能导致意外结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DCL00-J | 低 | 不太可能 | 中等 | P2 | L3 |

### 相关指南

CERT C++安全编码标准
DCL14-CPP. 避免假设翻译单元之间的初始化顺序
ISO/IEC TR 24772:2010
变量初始化 [LAV]

### 参考文献

- [JLS 2005] §8.3.2.1, 类变量的初始化器
- §12.4, 类和接口的初始化
- [Bloch 2005a] 谜题49. 超凡脱俗
- [MITRE 2009] CWE-665. 初始化不当

### DCL01-J. 不要重用Java标准库中的公共标识符

不要重用Java标准库中公开可见的标识符、公共实用类、接口或包的名称。

当开发者使用与公共类同名的标识符（例如Vector）时，后续维护者可能不知道该标识符实际上不指java.util.Vector，并可能无意中使用自定义Vector而不是原始java.util.Vector类。自定义类型Vector可以遮蔽java.util.Vector中的类名，如JLS §6.3.2“被遮蔽的声明”中所述 [JLS 2005]。这可能导致意外的程序行为。

明确定义的导入语句可以解决这些问题。但是，当从其他包导入重用的名称定义时，使用类型按需导入声明（参见JLS §7.5.2“类型按需导入声明” [JLS 2005]）会使程序员难以确定打算使用哪个特定定义。此外，一种常见的会导致错误的做法是在编写代码后生成导入语句，通常通过IDE自动包含导入语句来实现。这会进一步增加名称的歧义。当自定义类型在Java包含路径中早于预期类型时，不会进行进一步搜索。因此，错误的类型会被静默采用。

### 不合规代码示例（类名）

此不合规代码示例实现了一个重用java.util.Vector类名的类。它试图通过重写java.util.Vector中的相应方法，为isEmpty()方法引入不同的条件以与本机旧版代码交互。如果维护者将isEmpty()方法与java.util.Vector.isEmpty()方法混淆，可能会出现意外行为。

```java
class Vector {
private int val = 1;

public boolean isEmpty() {
if (val == 1) { // compares with 1 instead of 0
return true;
} else {
return false;
}
}
// other functionality is same as java.util.Vector
}

// import java.util.Vector; omitted
public class VectorUser {
public static void main(String[] args) {
Vector v = new Vector();
if (v.isEmpty()) {
System.out.println("Vector is empty");
}
}
}
```

### 合规解决方案（类名）

此合规解决方案为类使用不同的名称，防止潜在地遮蔽Java标准库中的类。

```java
class MyVector {
// other code
}
```

当开发者和组织控制原始被遮蔽类时，最好根据Bloch的《Effective Java》[Bloch 2008]第16条“优先使用接口而非抽象类”来更改原始类的设计策略。将原始类更改为接口将允许类MyVector声明其实现假设的Vector接口。这将允许打算使用MyVector的客户端代码与使用原始Vector实现的代码保持兼容。

### 风险评估

公共标识符重用会降低代码的可读性和可维护性。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DCL01-J | 低 | 不太可能 | 中等 | P2 | L3 |

### 自动检测

自动化工具可以轻松检测重用Java标准库中表示公共类或接口的名称集合。

### 相关指南

- CERT C安全编码标准 PRE04-C. 不要重用标准头文件名
- CERT C++安全编码标准 PRE04-CPP. 不要重用标准头文件名

### 参考文献

- [JLS 2005] §6.3.2, 被遮蔽的声明 §6.3.1, 遮蔽声明 §7.5.2, 类型按需导入声明 §14.4.3, 局部变量对名称的遮蔽
- [FindBugs 2008]
- [Bloch 2005a] 谜题67. 全部串联
- [Bloch 2008] 第16条. 优先使用接口而非抽象类

### DCL02-J. 声明所有增强for语句循环变量为final

Java 5中引入的增强for语句（也称为for-each惯用法）主要用于遍历对象集合。与基本for语句不同，对循环变量的赋值不会影响对底层对象集合的遍历顺序。因此，对循环变量的赋值可能会产生开发者意图之外的效果。这为避免在for循环中对循环变量赋值提供了又一个理由。

如JLS §14.14.2“增强for语句”中所述 [JLS 2005]：

```
for (ObjType obj : someIterableItem) {
    // ...
}
```

等效于形式为

```
for (Iterator myIterator = someIterableItem.iterator();
     myIterator.hasNext();) {
    ObjType obj = myIterator.next();
    // ...
}
```

因此，对循环变量的赋值相当于修改循环体中局部变量，其初始值为循环迭代器引用的对象。这种修改不一定是错误的，但可能会模糊循环功能或表明对增强for语句底层实现的误解。

声明所有增强for语句循环变量为final。final声明会导致Java编译器标记并拒绝对循环变量的任何赋值。

### 不合规代码示例

此不合规代码示例试图使用增强for循环处理对象集合。它还打算跳过集合中一个项目的处理。

```
Collection<ProcessObj> processThese = // ...

for (ProcessObj processMe: processThese) {
    if (someCondition) { // found the item to skip
        someCondition = false;
        processMe = processMe.getNext(); // attempt to skip to next item
    }
    processMe.doTheProcessing(); // process the object
}
```

跳到下一个项目的尝试似乎成功了，因为赋值成功并且processMe的值已更新。然而，与基本for循环不同，该赋值不会改变循环的整体遍历顺序。因此，被跳过对象之后的对象会被处理两次。





请注意，如果 processMe 被声明为 final，则在尝试赋值时会导致编译器错误。

### 合规解决方案

此合规解决方案正确地处理集合中的每个对象，且每个对象处理次数不超过一次。

```
Collection<ProcessObj> processThese = // ...
for (final ProcessObj processMe: processThese) {
    if (someCondition) { // found the item to skip
        someCondition = false;
        continue; // skip by continuing to next iteration
    }
    processMe.doTheProcessing(); // process the object
}
```

### 风险评估

对增强型 for 循环（for-each 惯用法）的循环变量进行赋值，无法影响整体迭代顺序，会导致程序员困惑，并可能使数据处于脆弱或不一致的状态。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 等级 |
|---|---|---|---|---|---|
| DCL02-J | 低 | 不大可能 | 低 | P3 | L3 |

自动检测 此规则可通过静态分析轻松强制执行。

### 参考文献

[JLS 2005] §14.14.2，增强型 for 语句

此页故意留空

## 第 4 章

### 表达式 (EXP)

### 规则

| 规则 | 页码 |
| --- | --- |
| EXP00-J. 不要忽略方法返回的值 | 86 |
| EXP01-J. 永远不要解引用空指针 | 88 |
| EXP02-J. 使用两参数的 Arrays.equals() 方法比较数组内容 | 90 |
| EXP03-J. 比较装箱原始类型的值时不要使用相等运算符 | 91 |
| EXP04-J. 确保自动装箱的值具有预期类型 | 97 |
| EXP05-J. 在表达式中不要多次写入同一变量 | 100 |
| EXP06-J. 在断言中不要使用有副作用的表达式 | 103 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 等级 |
| --- | --- | --- | --- | --- | --- |
| EXP00-J | 中等 | 可能 | 中等 | P8 | L2 |
| EXP01-J | 低 | 很可能 | 高 | P3 | L3 |
| EXP02-J | 低 | 很可能 | 低 | P9 | L2 |
| EXP03-J | 低 | 很可能 | 中等 | P6 | L2 |
| EXP04-J | 低 | 可能 | 低 | P6 | L2 |
| EXP05-J | 低 | 不大可能 | 中等 | P2 | L3 |
| EXP06-J | 低 | 不大可能 | 低 | P3 | L2 |

### EXP00-J. 不要忽略方法返回的值

方法可以返回值来传达成功或失败，或更新本地对象或字段。当忽略方法返回值或调用方法未采取适当措施时，可能会产生安全风险。因此，程序不得忽略方法返回值。

当 getter 方法以动作命名时，程序员可能未意识到期望返回值。例如，ProcessBuilder.redirectErrorStream() 方法的唯一目的是通过返回值报告进程构建器是否成功合并了标准错误和标准输出。实际执行错误流重定向的方法是重载的单参数方法 ProcessBuilder.redirectErrorStream(boolean)。

### 不合规代码示例（文件删除）

此不合规代码示例尝试删除文件，但未检查操作是否成功。

```
public void deleteFile() {
    File someFile = new File("someFileName.txt");
    // do something with someFile
    someFile.delete();
}
```

### 合规解决方案

此合规解决方案检查 delete() 方法返回的布尔值，并处理任何由此产生的错误。

```
public void deleteFile() {
    File someFile = new File("someFileName.txt");
    // do something with someFile
    if (!someFile.delete()) {
        // Handle failure to delete the file
    }
}
```

### 不合规代码示例（字符串替换）

此不合规代码示例忽略了 String.replace() 方法的返回值，未能更新原始字符串。String.replace() 方法无法修改 String 的状态（因为 String 对象是不可变的）；相反，它返回对包含修改后字符串的新 String 对象的引用。

处理不可变对象方法的返回值尤其重要。虽然许多可变对象的方法通过更改对象的某些内部状态来操作，但不可变对象的方法无法更改对象，并且通常返回一个经过修改的新对象，使原始对象保持不变。

### 合规解决方案

此合规解决方案使用 String.replace() 方法的返回值正确更新 String 引用 original。

```
public class Replace {
    public static void main(String[] args) {
        String original = "insecure";
        original = original.replace('i', '9');
        System.out.println(original);
    }
}
```

### 风险评估

忽略方法返回值可能导致程序行为出乎意料。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 等级 |
|---|---|---|---|---|---|
| EXP00-J | 中等 | 可能 | 中等 | P8 | L2 |

### 相关指南

- CERT C 安全编码标准 EXP12-C. 不要忽略函数返回的值
- CERT C++ 安全编码标准 EXP12-CPP 不要忽略函数或方法返回的值
- ISO/IEC TR 24772:2010 传递参数和返回值 [CSJ]
- MITRE CWE CWE-252. 未检查的返回值

### 参考文献

- [API 2006] 方法 delete() 方法 replace()
- [Green 2008] String.replace
- [Pugh 2009] 滥用 putIfAbsent

### EXP01-J. 永远不要解引用空指针

当将 null 变量视为有效对象引用并在未检查其状态的情况下使用时，就会发生空指针解引用。此情况会导致 NullPointerException，也可能导致拒绝服务。因此，绝不能解引用空指针。

### 不合规代码示例

此不合规示例显示 Tomcat 4.1.24 版中的一个错误，最初由 Reasoning [Reasoning 2003] 发现。cardinality 方法旨在返回对象 obj 在集合 col 中出现的次数。cardinality 方法的一个有效用途是确定集合中有多少对象为 null。但是，由于集合成员身份是使用表达式 obj.equals(elt) 检查的，因此每当 obj 为 null 而 elt 不为 null 时，都必然会发生空指针解引用。

```
public static int cardinality(Object obj, final Collection col) {
    int count = 0;
    Iterator it = col.iterator();
    while (it.hasNext()) {
        Object elt = it.next();
        // null pointer dereference
        if ((null == obj && null == elt) || obj.equals(elt)) {
            count++;
        }
    }
    return count;
}
```

### 合规解决方案

此合规解决方案消除了空指针解引用。

```
public static int cardinality(Object obj, final Collection col) {
    int count = 0;
    Iterator it = col.iterator();
    while (it.hasNext()) {
        Object elt = it.next();
        if ((null == obj && null == elt) ||
            (null != obj && obj.equals(elt))) {
            count++;
        }
    }
    return count;
}
```

如这里所示的显式 null 检查是消除空指针解引用的一种可接受方法。

### 风险评估

解引用空指针可能导致拒绝服务。在多线程程序中，空指针解引用可能违反缓存一致性策略，并可能导致资源泄漏。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 等级 |
| --- | --- | --- | --- | --- | --- |
| EXP01-J | 低 | 很可能 | 高 | P3 | L3 |

自动检测 空指针解引用可能以依赖路径的方式发生。自动检测工具的局限性可能需要手动检查代码 [Hovemeyer 2007] 以检测空指针解引用实例。对于必须为非 null 的方法参数的注释可以通过辅助自动空指针解引用检测来减少手动检查的需求；强烈建议使用这些注释。

相关漏洞 特定于 JDK 1.6 版本（更新 4 之前）的 Java Web Start 应用程序和小应用程序受到一个错误的影响，该错误产生了一些值得注意的安全后果。在某些孤立的情况下，应用程序或小应用程序尝试与服务器建立 HTTPS 连接时生成了 NullPointerException [SDN 2008]。随之而来的与服务器建立安全 HTTPS 连接失败导致拒绝服务。客户端暂时被迫使用不安全的 HTTP 通道进行数据交换。





## 相关准则

- CERT C 安全编码标准 EXP34-C. 不要解引用空指针
- CERT C++ 安全编码标准 EXP34-CPP. 确保不解引用空指针
- ISO/IEC TR 24772:2010 空指针解引用 [XYH]
- MITRE CWE CWE-476. NULL 指针解引用

## 参考文献

- [API 2006] 方法 doPrivileged()
- [Hovemeyer 2007]
- [Reasoning 2003] 缺陷 ID 00-0001 空指针解引用
- [SDN 2008] 错误 ID 6514454

### EXP02-J. 使用两参数 Arrays.equals() 方法比较数组内容

数组不重写 Object.equals() 方法；equals() 方法的实现比较的是数组引用而非内容。程序必须使用两参数 Arrays.equals() 方法来比较两个数组的内容。程序在有意测试引用相等时，必须使用引用相等运算符 == 和 !=。程序也不得使用数组的 equals() 方法，因为这可能导致意外结果。

### 不符合规范的代码示例

此不符合规范的代码示例错误地使用 Object.equals() 方法来比较两个数组。

```java
public void arrayEqualsExample() {
    int[] arr1 = new int[20]; // initialized to 0
    int[] arr2 = new int[20]; // initialized to 0
    arr1.equals(arr2); // false
}
```

### 符合规范的解决方案

此符合规范的解决方案使用两参数 Arrays.equals() 方法来比较两个数组。

```java
public void arrayEqualsExample() {
    int[] arr1 = new int[20]; // initialized to 0
    int[] arr2 = new int[20]; // initialized to 0
    Arrays.equals(arr1, arr2); // true
}
```

### 风险评估

出于比较数组内容的目的而使用 equals() 方法或关系运算符会产生错误结果，这可能导致漏洞。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| EXP02-J | 低 | 可能 | 低 | P9 | L2 |

自动检测 对 Arrays.equals(...) 调用的静态检测非常简单。

### 相关准则

MITRE CWE CWE-595. 比较对象引用而非对象内容

### 参考文献

[API 2006] 类 Arrays

### EXP03-J. 比较装箱原始类型的值时不要使用相等运算符

装箱原始类型的值不能直接使用 == 和 != 运算符进行比较，因为这些运算符比较的是对象引用而非对象值。程序员可能会觉得这种行为令人惊讶，因为自动装箱会记忆（或缓存）某些原始变量的值。因此，对于已记忆的值子集，引用比较和值比较会产生相同的结果。

自动装箱会自动将原始类型的值包装为相应的包装器对象。Java 语言规范（JLS）§5.1.7，“装箱转换”[JLS 2005] 说明了自动装箱期间哪些原始值会被记忆：

如果被装箱的值 p 是 true、false、byte、范围 \u0000 到 \u007f 的 char，或介于 -128 和 127 之间的 int 或 short 数字，则令 r1 和 r2 为 p 的任意两次装箱转换的结果。总是有 r1 == r2。

| 原始类型 | 装箱类型 | 完全记忆 |
|---|---|---|
| boolean, byte | Boolean, Byte | 是 |
| char, short, int | Character, Short, Integer | 否 |

允许使用 == 和 != 运算符来比较完全记忆的装箱原始类型的值。

仅当所表示的值范围保证在 JLS 规定的完全记忆范围内时，才允许使用 == 和 != 运算符来比较未完全记忆的装箱原始类型的值。

在所有其他情况下，不允许使用 == 和 != 运算符来比较装箱原始类型的值。

请注意，JVM 实现被允许但不要求记忆其他值：

例如，内存限制较少的实现可以缓存所有字符和 short，以及 -32K 到 +32K 范围内的 int 和 long。

依赖于实现定义行为的代码不可移植。

### 不符合规范的代码示例

此不符合规范的代码示例定义了带有 compare() 方法的 Comparator [Bloch 2009]。compare() 方法接受两个装箱原始类型作为参数。使用 == 运算符来比较这两个装箱原始类型。然而，在此上下文中，它比较的是包装器对象的引用，而不是比较这些对象中持有的值。

```java
static Comparator<Integer> cmp = new Comparator<Integer>() {
    public int compare(Integer i, Integer j) {
        return i < j ? -1 : (i == j ? 0 : 1);
    }
};
```

请注意，此声明也接受原始整数，因为它们在调用站点会自动装箱。

### 符合规范的解决方案

此符合规范的解决方案使用比较运算符 <、>、<= 或 >=，因为这些运算符会导致原始值自动拆箱。不应使用 == 和 != 运算符来比较装箱原始类型。

```java
public int compare(Integer i, Integer j) {
    return i < j ? -1 : (i > j ? 1 : 0);
}
```

### 不符合规范的代码示例

此不符合规范的代码示例试图使用 == 运算符来比较 Integer 对象对的值。然而，== 运算符比较的是对象引用而非对象值。

```java
public class Wrapper {
    public static void main(String[] args) {
        Integer i1 = 100;
        Integer i2 = 100;
        Integer i3 = 1000;
        Integer i4 = 1000;
        System.out.println(i1 == i2);
        System.out.println(i1 != i2);
        System.out.println(i3 == i4);
        System.out.println(i3 != i4);
    }
}
```

Integer 类仅保证缓存 -128 到 127 之间的整数值，这可能导致使用相等运算符测试时，此范围外的等效值比较为不相等。例如，运行此程序时未缓存任何其他值的 Java 虚拟机（JVM）将输出

```
true
false
false
true
```

### 符合规范的解决方案

此符合规范的解决方案使用 equals() 方法而非 == 运算符来比较对象的值。程序现在在所有平台上都按预期输出 true、false、true、false。

```java
public class Wrapper {
    public static void main(String[] args) {
        Integer i1 = 100;
        Integer i2 = 100;
        Integer i3 = 1000;
        Integer i4 = 1000;
        System.out.println(i1.equals(i2));
        System.out.println(i1.equals(i2));
        System.out.println(i3.equals(i4));
        System.out.println(i3.equals(i4));
    }
}
```

### 不符合规范的代码示例

Java 集合仅包含对象；它们不能包含原始类型。此外，所有 Java 泛型的类型参数必须是对象类型而非原始类型。也就是说，尝试声明 ArrayList<int>（推测包含 int 类型的值）在编译时会失败，因为类型 int 不是对象类型。适当的声明应为 ArrayList<Integer>，它使用包装器类和自动装箱。

此不符合规范的代码示例尝试计算数组 list1 和 list2 中具有等效值的索引数量。请回顾，Integer 类仅要求记忆 -128 到 127 范围内的整数值；对于此范围外的任何值，它可能返回非唯一对象。因此，在比较此范围外的自动装箱整数值时，== 运算符可能返回 false，示例可能会欺骗性地输出 0。

```java
public class Wrapper {
    public static void main(String[] args) {
        // Create an array list of integers, where each element
        // is greater than 127
        ArrayList<Integer> list1 = new ArrayList<Integer>();
        for (int i = 0; i < 100; i++) {
            list1.add(i + 1000);
        }
        // Create another array list of integers, where each element
        // has the same value as the first list
        ArrayList<Integer> list2 = new ArrayList<Integer>();
        for (int i = 0; i < 10; i++) {
            list2.add(i + 1000);
        }

        // Count matching values.
        int counter = 0;
        for (int i = 0; i < 10; i++) {
            if (list1.get(i) == list2.get(i)) { // uses '=='
                counter++;
            }
        }

        // Print the counter: 0 in this example
        System.out.println(counter);
    }
}
```

然而，如果运行此代码的特定 JVM 记忆了 -32,768 到 32,767 范围内的整数值，示例中的所有 `int` 值都将自动装箱为单例 `Integer` 对象，相等性代码将按预期运行。使用引用相等而非对象相等要求所有遇到的值都落在 JVM 记忆的值区间内。JLS 缺乏对此区间的规范；相反，它指定了必须记忆的最小范围。因此，成功预测此程序的行为将需要 JVM 的实现特定细节。

### 符合规范的解决方案

此符合规范的解决方案使用 `equals()` 方法对包装对象执行值比较。它产生正确的输出 10。

```java
public class Wrapper {
    public static void main(String[] args) {
        // Create an array list of integers
        ArrayList<Integer> list1 = new ArrayList<Integer>();
        for (int i = 0; i < 10; i++) {
            list1.add(i + 1000);
        }

        // Create another array list of integers, where each element
        // has the same value as the first one
        ArrayList<Integer> list2 = new ArrayList<Integer>();
```



for (int i = 0; i < 10; i++) {
    list2.add(i + 1000);
}

// Count matching values
int counter = 0;
for (int i = 0; i < 10; i++) {
    if (list1.get(i).equals(list2.get(i))) { // uses 'equals()'
        counter++;
    }
}

// Print the counter: 10 in this example
System.out.println(counter);
}

### 不符合规范的代码示例（new Boolean）

在这个不符合规范的代码示例中，类 Boolean 的构造函数返回不同的、新实例化的对象。使用引用相等运算符来代替值比较会产生意外的结果。

```java
public void exampleEqualOperator() {
    Boolean b1 = new Boolean("true");
    Boolean b2 = new Boolean("true");

    if (b1 == b2) { // never equal
        System.out.println("Never printed");
    }
}
```

### 符合规范的解决方案（new Boolean）

在这个符合规范的解决方案中，自动装箱的 Boolean 变量的值可以使用引用相等运算符进行比较，因为 Java 语言保证 Boolean 类型被完全记忆化。因此，这些对象保证是单例。

```java
public void exampleEqualOperator() {
    Boolean b1 = true; // Or Boolean.TRUE
    Boolean b2 = true; // Or Boolean.TRUE

    if (b1 == b2) { // always equal
        System.out.println("Will always be printed");
    }
}
```

### 异常

EXP03-EX0：在程序保证仅在单一实现上执行的不寻常情况下，允许依赖于特定于实现的记忆化值范围。

### 风险评估

使用等价运算符比较装箱原始类型的值可能导致错误的比较。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| EXP03-J | 低 | 可能 | 中等 | P6 | L2 |

### 自动化检测

检测装箱原始类型对象上所有引用相等运算符的用法是简单的。确定此类用法的正确性在一般情况下是不可行的。

### 相关指南

- MITRE CWE：CWE-595。比较对象引用而不是对象内容
- CWE-597。在字符串比较中使用错误的运算符

### 参考文献

- [Bloch 2009] 4，寻找唯一
- [JLS 2005] §5.1.7，装箱转换
- [Pugh 2009] 使用 == 比较对象而非 .equals

### EXP04-J. 确保自动装箱的值具有预期的类型

装箱转换将原始类型的值转换为相应的引用类型的值。一个示例是从 int 到 Integer 的自动转换 [JLS 2005]。在需要对象参数的情况下（例如 Map 和 List 等集合类），这很方便。另一个用例是与要求其参数为对象引用而非原始类型的方法进行交互。自动转换为结果包装类型还可以减少代码中的杂乱。

当导致装箱转换的引用类型是特定的数值包装类型之一（例如 Boolean、Byte、Character、Short、Integer、Long、Float 或 Double）时，表达式会自动装箱为预期的类型。但是，当导致装箱转换的引用类型是不特定的（例如 Number 或 Object）且被转换的值是混合原始数值类型的表达式的结果时，自动装箱可能会产生意外的结果。在后一种情况下，装箱转换产生的特定包装类型是根据表达式求值所遵循的数值提升规则选择的。因此，使用原始算术表达式作为传递给具有不特定引用类型的方法参数的实际参数的程序，必须在装箱转换发生之前将表达式强制转换为预期的原始数值类型（除非预期的引用类型是表达式的结果类型）。

### 不符合规范的代码示例

这个不符合规范的代码示例打印 100 作为 HashSet 的大小，而不是预期的结果（1）。在操作 i-1 中，short 类型和 int 类型的值组合会导致结果被自动装箱为 Integer 类型的对象，而不是 Short 类型的对象。HashSet 仅包含 Short 类型的值；代码尝试删除 Integer 类型的对象。因此，remove() 操作不会产生任何效果。

```java
public class ShortSet {
  public static void main(String[] args) {
    HashSet<Short> s = new HashSet<Short>();
    for (short i = 0; i < 100; i++) {
      s.add(i);
      s.remove(i - 1); // tries to remove an Integer
    }
    System.out.println(s.size());
  }
}
```

语言的类型检查保证只能将 Short 类型的值插入到 HashSet 中。尽管如此，程序员仍然可以尝试删除任何类型的对象，因为 Collections<E>.remove() 接受 Object 类型的参数而不是 E 类型的参数。这种行为可能导致意外的对象保留或内存泄漏 [Tectalk 2007]。

### 符合规范的解决方案

从集合中删除的对象必须与集合元素的类型相同。数值提升和自动装箱可能会产生意外的对象类型。这个符合规范的解决方案使用显式强制转换为 short，与预期的装箱类型匹配。

```java
public class ShortSet {
    public static void main(String[] args) {
        HashSet<Short> s = new HashSet<Short>();
        for (short i = 0; i < 100; i++) {
            s.add(i);
            s.remove((short)(i - 1)); // removes a Short
        }
        System.out.println(s.size());
    }
}
```

### 风险评估

允许自动装箱产生非预期类型的对象可能会导致某些 API（例如 Collections 库）出现静默失败。这些失败可能导致意外的对象保留、内存泄漏或程序运行不正确。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| EXP04-J | 低 | 很可能 | 低 | P6 | L2 |

### 自动化检测

检测 Collection.remove() 的调用，其操作数与底层集合元素的类型不匹配是简单的。虽然不太可能，但这些调用中的一些可能是有意的。其余的根据启发式规则很可能是错误的。其他 API 的自动化检测可能是可行的。

### 参考文献

- [Core Java 2004] 第 5 章
- [JLS 2005] §5.1.7，装箱转换
- [TechTalk 2007] 集合的乐趣

### EXP05-J. 不要在表达式中多次写入同一个变量

根据 JLS，§15.7，“求值顺序” [JLS 2005]：

Java 编程语言保证运算符的操作数似乎以特定的求值顺序进行求值，即从左到右。

第 15.7.3 节，“求值遵循括号和优先级”补充道：

Java 编程语言实现必须尊重由括号显式指示和由运算符优先级隐式指示的求值顺序。

当表达式包含副作用时，这两个要求可能会产生意外的结果。操作数的求值从左到右进行，不考虑运算符优先级规则和指示性括号；然而，运算符的求值遵循优先级规则和括号。

表达式不得写入随后读取的内存，也不得向任何内存写入两次。请注意，内存读取和写入可以直接在表达式中的赋值中发生，也可以通过表达式中调用的方法的副作用间接发生。

### 不符合规范的代码示例（求值顺序）

这个不符合规范的代码示例展示了表达式中的副作用如何导致意外的结果。程序员打算根据不同的阈值级别编写访问控制逻辑。每个用户都有一个评级，必须高于阈值才能获得访问权限。如所示，一个简单的方法可以计算评级。预期 get() 方法为授权用户返回非零因子，为未授权用户返回零值。

在这种情况下，程序员预期最右侧的子表达式首先求值，因为 * 运算符的优先级高于 + 运算符。括号加强了这一信念。这些想法导致了一个错误的结论：每当 get() 方法返回零时，右侧求值为零。程序员预期 number 会被赋值为 0，因为最右侧的 number = get() 子表达式。因此，预期左侧子表达式中的测试会拒绝未授权用户，因为评级值（number）低于阈值 10。

然而，程序授予了未授权用户访问权限，因为包含副作用的子表达式的求值遵循从左到右的排序规则。





```
class BadPrecedence {
    public static void main(String[] args) {
        int number = 17;
        int[] threshold = new int[20];
        threshold[0] = 10;
        number = (number > threshold[0]? 0 : -2)
            == ((31 * ++number) * (number = get())));
        // ...
        if (number == 0) {
            System.out.println("Access granted");
        } else {
            System.out.println("Denied access"); // number = -2
        }
    }

    public static int get() {
        int number = 0;
        // Assign number to non zero value if authorized else 0
        return number;
    }
}
```

### 不合规代码示例（求值顺序）

此不合规代码示例重新排序了前面的表达式，使操作数的从左到右求值顺序与程序员的意图一致。

虽然这段代码按预期运行，但它在单个表达式中三次写入 number，仍属于不良实践。

```
int number = 17;
number = (31 * ++number) * (number = get()))
+ (number > threshold[0]? 0 : -2);
```

### 合规解决方案（求值顺序）

此合规解决方案使用无副作用的等效代码，并且每个表达式最多执行一次写入。生成的表达式可以重新排序，而无需担心组件表达式的求值顺序，从而使代码更易于理解和维护。

```
int number = 17;

final int authnum = get();
number = ((31 * (number + 1)) * authnum)
+ (authnum > threshold[0]? 0 : -2);
```

### 异常

- EXP05-EX0: 自增和自减运算符 (++) 和 (--) 读取数值变量，然后为变量赋予新值。这些运算符已被广泛理解，是本规则的例外。
- EXP05-EX1: 逻辑运算符 || 和 && 具有明确的短路语义，因此涉及这些运算符的表达式不违反本规则。请考虑以下代码：

```
public void exampleMethod(InputStream in) {
int i;
// Skip one char, process next
while ((i = in.read()) != -1 && (i = in.read()) != -1) {
// ...
}
}
```

虽然条件表达式看似违反本规则，但此代码是合规的，因为 && 运算符两侧的子表达式均不违反该规则。每个子表达式恰好有一次赋值和一次副作用（从 in 读取一个字符）。

### 风险评估

未能理解包含副作用的表达式的求值顺序可能导致意外输出。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| EXP05-J | 低 | 不太可能 | 中等 | P2 | L3 |

自动检测 检测涉及副作用和多个运算符优先级的所有表达式是简单的。确定此类用法的正确性在一般情况下是不可行的；启发式警告可能有用。

### 相关指南

| CERT C 安全编码标准 | EXP30-C. 不要依赖序列点之间的求值顺序 |
| CERT C++ 安全编码标准 | EXP30-CPP. 不要依赖序列点之间的求值顺序 |
| ISO/IEC TR 24772:2010 | 副作用和求值顺序 [SAM] |

### 参考文献

- [JLS 2005] §15.7，求值顺序
  §15.7.3，求值遵循括号和优先级

### EXP06-J. 在断言中不要使用带有副作用的表达式

assert 语句是将诊断测试纳入代码的便捷机制。与标准 assert 语句一起使用的表达式必须避免副作用。通常，assert 语句的行为取决于运行时属性的状态。启用时，assert 语句旨在计算其表达式参数，如果表达式结果为 false，则抛出 AssertionError。禁用时，assert 被定义为空操作；断言禁用时，评估断言中表达式所产生的任何副作用都会丢失。因此，程序不得在断言中使用带有副作用的表达式。

### 不合规代码示例

此不合规代码试图在断言中删除列表中所有空名称。但是，禁用断言时不会计算布尔表达式。

```
private ArrayList<String> names;

void process(int index) {
    assert names.remove(null); // side-effect
    // ...
}
```

### 合规解决方案

避免断言中可能出现的副作用。可以通过将布尔表达式与断言解耦来实现。

```
private ArrayList<String> names;

void process(int index) {
    boolean nullsRemoved = names.remove(null);
    assert nullsRemoved; // no side-effect
    // ...
}
```

### 风险评估

断言中的副作用会导致程序行为取决于断言是启用还是禁用。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| EXP06-J | 低 | 不太可能 | 低 | P3 | L3 |

自动检测 自动检测包含本地可见副作用的断言操作数是简单的。某些分析可能需要程序员协助来确定哪些方法调用没有副作用。

### 相关指南

- CERT C 安全编码标准 EXP31-C. 避免断言中的副作用
- CERT C++ 安全编码标准 EXP31-CPP. 避免断言中的副作用

### 参考文献

- [Tutorials 2008] 使用断言进行编程

## 数值类型和运算 (NUM)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| NUM00-J. 检测或防止整数溢出 | 106 |
| NUM01-J. 不要对同一数据执行按位运算和算术运算 | 114 |
| NUM02-J. 确保除法和模运算不会导致除以零错误 | 119 |
| NUM03-J. 使用能够完全表示无符号数据可能范围的整数类型 | 121 |
| NUM04-J. 如果需要精确计算，请不要使用浮点数 | 122 |
| NUM05-J. 不要使用非规格化数 | 125 |
| NUM06-J. 对浮点计算使用 `strictfp` 修饰符以确保跨平台一致性 | 128 |
| NUM07-J. 不要尝试与 NaN 进行比较 | 132 |
| NUM08-J. 检查浮点输入中的异常值 | 134 |
| NUM09-J. 不要将浮点变量用作循环计数器 | 136 |
| NUM10-J. 不要从浮点字面量构造 `BigDecimal` 对象 | 138 |
| NUM11-J. 不要比较或检查浮点值的字符串表示 | 139 |
| NUM12-J. 确保数值类型转换为更窄类型时不会导致数据丢失或误解 | 141 |
| NUM13-J. 在将原始整数转换为浮点数时避免精度损失 | 146 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM00-J | 中等 | 不太可能 | 中等 | P4 | L3 |
| NUM01-J | 中等 | 不太可能 | 中等 | P4 | L3 |
| NUM02-J | 低 | 可能 | 中等 | P6 | L2 |
| NUM03-J | 低 | 不太可能 | 中等 | P2 | L3 |
| NUM04-J | 低 | 可能 | 高 | P2 | L3 |
| NUM05-J | 低 | 可能 | 高 | P2 | L3 |
| NUM06-J | 低 | 不太可能 | 高 | P1 | L3 |
| NUM07-J | 低 | 可能 | 中等 | P4 | L3 |
| NUM08-J | 低 | 可能 | 中等 | P4 | L3 |
| NUM09-J | 低 | 可能 | 低 | P6 | L2 |
| NUM10-J | 低 | 可能 | 低 | P6 | L2 |
| NUM11-J | 低 | 可能 | 中等 | P6 | L2 |
| NUM12-J | 低 | 不太可能 | 中等 | P2 | L3 |
| NUM13-J | 低 | 不太可能 | 中等 | P2 | L3 |

### NUM00-J. 检测或防止整数溢出

程序不得允许数学运算超过其原始整数数据类型提供的整数范围。根据 Java 语言规范 (JLS) §4.2.2，“整数运算” [JLS 2005]：

内置整数运算符绝不会以任何方式指示溢出或下溢。如果需要对 null 引用进行拆箱转换，整数运算符可以抛出 NullPointerException。除此之外，唯一可以抛出异常的整数运算符是整数除法运算符 / 和整数余数运算符 %，当右操作数为零时它们会抛出 ArithmeticException，以及自增运算符 ++ 和自减运算符 --，如果需要装箱转换且内存不足以执行转换，它们可能会抛出 OutOfMemoryError。





Java中的整数类型、表示方式和包含范围如下表所示，该表摘自JLS，§4.2.1，“整数类型和值”[JLS 2005]：

| 类型 | 表示方式 | 包含范围 |
| :--- | :--- | :--- |
| byte | 8位有符号补码 | -128 到 127 |
| short | 16位有符号补码 | -32,768 到 32,767 |
| int | 32位有符号补码 | -2,147,483,648 到 2,147,483,647 |
| long | 64位有符号补码 | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |
| char | 表示UTF-16代码单元的16位无符号整数 | \u0000 到 \uffff (0 到 65,535) |

下表显示了整数运算符的整数溢出行为。

| 运算符 | 溢出 | 运算符 | 溢出 | 运算符 | 溢出 | 运算符 | 溢出 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| + | 是 | -= | 是 | << | 否 | < | 否 |
| - | 是 | *= | 是 | >> | 否 | > | 否 |
| * | 是 | /= | 是 | & | 否 | >= | 否 |
| / | 是 | %= | 否 | \\ | 否 | <= | 否 |
| % | 否 | <<= | 否 | ^ | 否 | == | 否 |
| ++ | 是 | >>= | 否 | ~ | 否 | != | 否 |
| -- | 是 | &= | 否 | ! | 否 | | |
| = | 否 | |= | 否 | 一元 + | 否 | | |
| += | 是 | ^= | 否 | 一元 - | 是 | | |

由于Java类型的范围不对称（每个最小值的负值比每个最大值多1），即使是像一元取反这样的操作，如果应用于最小值，也可能溢出。因为 java.lang.Math.abs() 方法返回任何数字的绝对值，如果将最小 int 或 long 作为参数传递，它也可能溢出。

当数学运算无法使用提供的整数类型表示时，Java的内置整数运算符会静默地包装结果而不指示溢出。这可能导致错误的计算和意外的结果。未考虑整数溢出已导致实际系统失败，例如在实现 compareTo() 方法时。compareTo() 方法返回值的含义仅根据其符号和是否为零来定义；返回值的大小无关紧要。因此，一种表面上正确但实际上错误的优化是减去操作数并返回结果。对于符号相反的操作数，这可能导致整数溢出，从而违反 compareTo() 协议 [Bloch 2008, Item 12]。

## 合规技术比较

以下是检测意外整数溢出的三种主要技术：

- 前置条件测试。检查每个算术运算符的输入，以确保溢出不会发生。如果执行操作会导致溢出，则抛出 ArithmeticException；否则，执行该操作。

- 上转型。将输入转换为下一个更大的原始整数类型，并在较大的大小中执行算术运算。检查每个中间结果是否溢出原始较小类型，如果范围检查失败，则抛出 ArithmeticException。请注意，范围检查必须在每个算术操作后执行；没有每个操作边界检查的较大表达式可能会溢出较大的类型。在将最终结果赋值给原始较小类型的变量之前，将最终结果向下转换为原始较小类型。此方法不能用于 long 类型，因为 long 已经是最大的原始整数类型。

- BigInteger。将输入转换为 BigInteger 类型的对象，并使用 BigInteger 方法执行所有算术运算。BigInteger 类型是 Java 标准库提供的标准任意精度整数类型。作为该类型方法实现的算术运算不会溢出；相反，它们会产生数值上正确的结果。因此，合规代码仅在将最终结果转换为原始较小类型之前执行一次范围检查，如果最终结果超出原始较小类型的范围，则抛出 ArithmeticException。

前置条件测试技术需要为每个算术操作执行不同的前置条件测试。与其他两种方法相比，这在实现和审计方面可能稍微困难一些。

上转型技术在适用时是首选方法。它所需的检查比前一种技术更简单；它比使用 BigInteger 效率高得多。不幸的是，它不能应用于涉及 long 类型的操作，因为没有更大的类型可供上转型。

BigInteger 技术在概念上是三种技术中最简单的，因为对 BigInteger 的算术运算不会溢出。然而，它要求为每个操作使用方法调用来代替原始算术运算符，这可能会模糊代码的预期含义。对 BigInteger 类型的对象的操作也可能比对原始整数类型的操作效率低得多。

## 前置条件测试

以下代码示例显示了对 int 类型参数的每个算术操作所需的前置条件检查。其他整数类型的检查类似。这些方法在否则会发生整数溢出时抛出异常；任何其他符合规范的错误处理也是可接受的。

```
static final int safeAdd(int left, int right)
throws ArithmeticException {
if (right > 0 ? left > Integer.MAX_VALUE - right
: left < Integer.MIN_VALUE - right) {
throw new ArithmeticException("Integer overflow");
}
return left + right;
}

static final int safeSubtract(int left, int right)
throws ArithmeticException {
if (right > 0 ? left < Integer.MIN_VALUE + right
: left > Integer.MAX_VALUE + right) {
throw new ArithmeticException("Integer overflow");
}
return left - right;
}

static final int safeMultiply(int left, int right)
throws ArithmeticException {
if (right > 0 ? left > Integer.MAX_VALUE/right
: left < Integer.MIN_VALUE/right
||
left < -1 ? right > Integer.MAX_VALUE/right
: right == -1
&& left == Integer.MIN_VALUE ) {
throw new ArithmeticException("Integer overflow");
}
return left * right;
}

static final int safeDivide(int left, int right)
throws ArithmeticException {
if ((left == Integer.MIN_VALUE) && (right == -1)) {
    throw new ArithmeticException("Integer overflow");
}
return left / right;
}
static final int safeNegate(int a) throws ArithmeticException {
    if (a == Integer.MIN_VALUE) {
        throw new ArithmeticException("Integer overflow");
    }
    return -a;
}
static final int safeAbs(int a) throws ArithmeticException {
    if (a == Integer.MIN_VALUE) {
        throw new ArithmeticException("Integer overflow");
    }
    return Math.abs(a);
}
```

大多数即时编译系统（JIT）可能会将这些方法调用内联。当原始类型为 char 时，可以简化这些检查。因为 char 类型的范围仅包含正值，因此可以省略所有与负值的比较。

## 不合规代码示例

此不合规代码示例中的任一操作都可能导致溢出。当发生溢出时，结果将不正确。

```
public static int multAccum(int oldAcc, int newVal, int scale) {
    // May result in overflow
    return oldAcc + (newVal * scale);
}
```

## 合规解决方案（前置条件测试）

此合规解决方案使用前置条件测试部分中定义的 safeAdd() 和 safeMultiply() 方法来执行安全的整数运算，或在溢出时抛出 ArithmeticException。

```
public static int multAccum(int oldAcc, int newVal, int scale)
    throws ArithmeticException {
    return safeAdd(oldAcc, safeMultiply(newVal, scale));
}
```

## 合规解决方案（上转型）

此合规解决方案展示了使用上转型技术检查 long 类型的值是否在 int 的可表示范围内的方法实现。较小原始整数类型的范围检查实现类似。

```java
public static long intRangeCheck(long value)
{
    if ((value < Integer.MIN_VALUE) || (value > Integer.MAX_VALUE)) {
        throw new ArithmeticException("Integer overflow");
    }
    return value;
}

public static int multAccum(int oldAcc, int newVal, int scale)
    throws ArithmeticException {
    final long res = intRangeCheck(
        ((long) oldAcc) + intRangeCheck((long) newVal * (long) scale)
    );
    return (int) res; // safe down-cast
}
```

请注意，此方法不能应用于 long 类型的值，因为 long 是最大的原始整数类型。当原始变量为 long 类型时，请改用 BigInteger 技术。

## 合规解决方案（BigInteger）

此合规解决方案使用 BigInteger 技术来检测溢出。

```java
private static final BigInteger bigMaxInt =
    BigInteger.valueOf(Integer.MAX_VALUE);
private static final BigInteger bigMinInt =
    BigInteger.valueOf(Integer.MIN_VALUE);

public static BigInteger intRangeCheck(BigInteger val)
    throws ArithmeticException {
    if (val.compareTo(bigMaxInt) == 1 ||
        val.compareTo(bigMinInt) == -1) {
        throw new ArithmeticException("Integer overflow");
    }
    return val;
}

public static int multAccum(int oldAcc, int newVal, int scale)
    throws ArithmeticException {
    BigInteger product =
```



```java
BigInteger.valueOf(newVal).multiply(BigInteger.valueOf(scale));
BigInteger res =
intRangeCheck(BigInteger.valueOf(oldAcc).add(product));
return res.intValue(); // safe conversion
}
```

### 不合规代码示例 (AtomicInteger)

对 AtomicInteger 类型对象的操作与其他整数类型存在相同的溢出问题。解决方案通常与已介绍的方案相似；然而，并发问题增加了额外的复杂性。首先，必须避免潜在的时间检查-时间使用（TOCTOU）竞态条件问题；有关更多信息，请参见规则 VNA02-J。其次，使用 AtomicInteger 会在访问它的各个线程之间创建 happens-before 关系。因此，访问次数或访问顺序的更改可能会改变整个程序的执行。在这种情况下，您必须选择接受更改后的执行，或仔细设计实现以保留对 AtomicInteger 的精确访问次数和访问顺序。

此不合规代码示例使用 AtomicInteger，它是并发实用程序的一部分。并发实用程序缺乏整数溢出检查。

```java
class InventoryManager {
private final AtomicInteger itemsInInventory =
new AtomicInteger(100);
//...
public final void nextItem() {
itemsInInventory.getAndIncrement();
}
}
```

因此，当 itemsInInventory == Integer.MAX_VALUE 时调用 nextItem() 方法，itemsInInventory 可能会回绕到 Integer.MIN_VALUE。

### 合规解决方案 (AtomicInteger)

此合规解决方案使用 AtomicInteger 提供的 get() 和 compareAndSet() 方法来保证对 itemsInInventory 共享值的成功操作。此解决方案具有以下特征：

- 对 itemsInInventory 的访问次数和顺序与不合规代码示例保持不变。
- 对 itemsInInventory 值的所有操作都在其值的临时本地副本上执行。
- 此示例中的溢出检查在内联代码中执行，而不是封装在方法调用中。这是一种可接受的替代实现。方法调用与内联代码之间的选择应根据您组织的标准和需求来决定。

```java
class InventoryManager {
private final AtomicInteger itemsInInventory =
new AtomicInteger(100);
public final void nextItem() {
while (true) {
int old = itemsInInventory.get();
if (old == Integer.MAX_VALUE) {
throw new ArithmeticException("Integer overflow");
}
int next = old + 1; // Increment
if (itemsInInventory.compareAndSet(old, next)) {
break;
}
} // end while
} // end nextItem()
}
```

compareAndSet() 方法的两个参数是调用方法时变量的预期值和预期的新值。仅当当前值与预期值相等时，才会更新变量的值 [API 2006]。有关更多详细信息，请参见规则 VNA02-J。

### 异常

- NUM00-EX0：视情况而定，整数溢出可能是良性的。例如，许多计算哈希码的算法使用模运算，故意允许发生溢出。此类良性用途必须仔细记录。
- NUM00-EX1：对于仅进行位运算而不进行算术运算的数值类型，无需防止整数溢出。有关更多信息，请参见规则 NUM01-J。

### 风险评估

未能执行适当的范围检查可能导致整数溢出，从而引起意外的程序控制流或未预料的程序行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| NUM000-J | 中等 | 不太可能 | 中等 | P4 | L3 |

**自动检测** 自动检测可能溢出的整数操作是简单的。自动确定哪些潜在溢出是真正的错误、哪些是程序员的意图是不可行的。启发式警告可能有帮助。

### 相关指南

- CERT C 安全编码标准 INT32-C。确保对有符号整数的操作不会导致溢出
- CERT C++ 安全编码标准 INT32-CPP。确保对有符号整数的操作不会导致溢出
- ISO/IEC TR 24772:2010 回绕错误 [XYV]
- MITRE CWE CWE-682. 计算错误 CWE-190. 整数溢出或回绕 CWE-190. 整数下溢（回绕或包装）

### 参考文献

- [API 2006] 类 AtomicInteger
- [Bloch 2005] 谜题 27. Shifty is
- [JLS 2005] §4.2.2，整数运算 §15.22，位运算和逻辑运算符
- [Seacord 2005] 第 5 章，整数
- [Tutorials 2008] 原始数据类型

### NUM01-J. 不要对同一数据执行位运算和算术运算

整数变量通常旨在表示数值或位集合。数值必须专用算术运算进行操作，而位集合应专用逻辑运算进行操作。然而，静态分析器经常无法确定特定整数变量的预期用途。

对同一数据执行位运算和算术运算表明对变量中存储的数据的用途存在混淆。不幸的是，位运算经常作为一种过早优化的形式执行在算术值上。位运算符包括一元运算符 ~ 和二元运算符 <<、>>、>>>、&、^ 和 |。虽然此类操作有效且可以编译，但它们可能会降低代码可读性。

### 不合规代码示例（左移）

左移和右移运算符常用于将数字乘以或除以 2 的幂。这往往为了常常是虚幻的速度提升而牺牲代码可读性和可移植性。Java 虚拟机（JVM）通常会自动进行此类优化，并且与程序员不同，JVM 可以针对当前平台的实现细节进行优化。此不合规代码示例同时包含对概念上包含数值的整数 x 的位运算和算术运算。结果是一条过早优化的语句，它将值 5x + 1 赋给 x，这正是程序员想要表达的内容。

```java
int x = 50;
x += (x << 2) + 1;
```

### 不合规代码示例（左移）

此不合规代码示例按变量隔离算术运算符和位运算符。x 变量仅参与位运算，y 变量仅参与算术运算。

```java
int x = 50;
int y = x << 2;
x += y + 1;
```

此示例不合规，因为实际数据同时执行了位运算和算术运算，尽管这些操作是在不同变量上执行的。

### 合规解决方案（左移）

在此合规解决方案中，赋值语句已修改以反映 x 的算术性质，从而更清楚地表明程序员的意图。

```java
int x = 50;
x = 5 * x + 1;
```

审阅者现在可以认识到该操作也应检查溢出。在原始的不合规代码示例中，这可能并不明显。有关更多信息，请参见规则 NUM00-J。

### 不合规代码示例（逻辑右移）

在此不合规代码示例中，程序员希望将 x 除以 4。在试图优化性能的错误尝试中，程序员使用右移运算而不是除法运算。

```c
int x = -50;
x >>>= 2;
```

>>>= 运算符是逻辑右移；它用零填充最左侧位，无论数字的原始符号如何。执行此代码序列后，x 包含一个大的正数（具体为 0x3FFFFFFF）。当被除数（本示例中的 x）包含负值时，使用逻辑右移进行除法会产生错误结果。

### 不合规代码示例（算术右移）

在此不合规代码示例中，程序员试图通过使用算术右移（>>= 运算符）来纠正前一个示例：

```c
int x = -50;
x >>= 2;
```

运行此代码序列后，x 包含的值是 –13，而不是预期的 –12。算术右移将结果值向负无穷截断，而整数除法向零截断。

### 合规解决方案（右移）

在此合规解决方案中，右移被除法替代。

```c
int x = -50;
x /= 4;
```





### 不合规代码示例

在此不合规代码示例中，程序员试图从字节数组中获取四个值并将其打包到整数变量 result 中。本示例中的整数值表示位集合，而非数值。

```
// b[] is a byte array, initialized to 0xFF
byte[] b = new byte[] {-1, -1, -1, -1};
int result = 0;
for (int i = 0; i < 4; i++) {
  result = ((result << 8) + b[i]);
}
```

在按位操作中，字节数组元素 b[i] 的值通过符号扩展被提升为 int。当字节数组元素包含负值（例如，0xFF）时，符号扩展会将 1 位传播到 int 的高 24 位。如果程序员假设 byte 是无符号类型，这种行为可能出乎意料。在此示例中，将提升后的字节值添加到 result 无法得到字节的打包整数表示 [FindBugs 2008]。

### 不合规代码示例

此不合规代码示例在执行加法之前屏蔽掉提升后的字节数组元素的高 24 位。屏蔽 byte 和 int 大小所需的位数由 JLS 指定。尽管此代码计算出正确结果，但它通过在同一数据上组合按位操作和算术操作而违反了此规则。

```
byte[] b = new byte[] {-1, -1, -1, -1};
int result = 0;
for (int i = 0; i < 4; i++) {
  result = ((result << 8) + (b[i] & 0xFF));
}
```

### 合规解决方案

此合规解决方案屏蔽掉提升后的字节数组元素的高 24 位。然后使用逻辑 OR 操作将结果与 result 组合。

```
byte[] b = new byte[] { -1, -1, -1, -1 };
int result = 0;
for (int i = 0; i < 4; i++) {
    result = ((result << 8) | (b[i] & 0xFF));
}
```

### 异常

NUM01-EX0: 按位操作可用于构建常量表达式。

```
int limit = 1 << 17 - 1; // 2^17 - 1 = 131071
```

尽管如此，从风格角度来看，最好将此类常量表达式替换为等效的十六进制常量。

```
int limit = 0x1FFFF; // 2^17 - 1 = 131071
```

NUM01-EX1: 通常按算术方式处理的数据可按位操作处理，以用于序列化或反序列化。读取或写入文件或网络套接字中的数据时，这通常是必需的。读取或写入紧密打包的字节数据结构中的数据时，也允许使用按位操作。

```
int value = /* interesting value */
byte[] bytes = new byte[4];
for (int i = 0; i < bytes.length; i++) {
    bytes[i] = value >> (i*8) & 0xFF;
}
/* bytes[] now has same bit representation as value */
```

### 风险评估

对同一变量执行按位操作和算术操作会模糊程序员的意图并降低可读性。这反过来使安全审计员或维护人员更难确定必须执行哪些检查以消除安全缺陷并确保数据完整性。例如，溢出检查对进行算术操作的数值类型至关重要，但对进行按位操作的数值类型则不那么关键。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM01-J | 中等 | 不太可能 | 中等 | P4 | L3 |

### 相关指南

- CERT C 安全编码标准 INT14-C. 避免在同一数据上执行按位操作和算术操作
- CERT C++ 安全编码标准 INT14-CPP 避免在同一数据上执行按位操作和算术操作

### 参考文献

- [Steele 1977]

### NUM02-J. 确保除法和模运算不会导致除以零错误

除法和模运算容易导致除以零错误。因此，在执行除法或模运算之前，必须检查除数是否为零。

### 不合规代码示例（除法）

/ 运算符的结果是第一个算术操作数除以第二个算术操作数所得的商。除法运算容易导致除以零错误。在补码有符号整数除法中，当被除数等于有符号整数类型的最小（负）值且除数等于 -1 时，也可能发生溢出。有关更多信息，请参见规则 NUM00-J。此不合规代码示例在对有符号操作数 num1 和 num2 进行除法时可能导致除以零错误。

```
long num1, num2, result;
/* Initialize num1 and num2 */
result = num1 / num2;
```

### 合规解决方案（除法）

此合规解决方案测试除数，以确保不存在除以零错误的可能性。

```
long num1, num2, result;
/* Initialize num1 and num2 */
if (num2 == 0) {
// handle error
} else {
result = num1 / num2;
}
```

### 不合规代码示例（模运算）

% 运算符提供两个整数类型操作数相除时的余数。此不合规代码示例在对有符号操作数 num1 和 num2 执行余数运算时可能导致除以零错误。

```
long num1, num2, result;
/* Initialize num1 and num2 */
result = num1 % num2;
```

### 合规解决方案（模运算）

此合规解决方案测试除数，以确保不存在除以零错误的可能性。

```
long num1, num2, result;
/* Initialize num1 and num2 */
if (num2 == 0) {
// handle error
} else {
result = num1 % num2;
}
```

### 风险评估

除以零或模运算除以零可能导致程序异常终止和拒绝服务（DoS）。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| NUM02-J | 低 | 很可能 | 中等 | P6 | L2 |

### 自动化检测

C 和 C++ 存在自动化检测，但 Java 尚未支持。

### 相关指南

| 标准 | 参考 |
| :--- | :--- |
| CERT C 安全编码标准 | INT33-C. 确保除法和模运算不会导致除以零错误 |
| CERT C++ 安全编码标准 | INT33-CPP. 确保除法和模运算不会导致除以零错误 |
| MITRE CWE | CWE-369. 除以零 |

### 参考文献

- [ISO/IEC 9899:1999] 第 6.5.5 节，乘法运算符
- [Seacord 05] 第 5 章，整数
- [Warren 02] 第 2 章，基础

### NUM03-J. 使用能够完全表示无符号数据可能范围的整数类型

Java 中唯一的无符号原始整数类型是 16 位 char 数据类型；所有其他原始整数类型均为有符号。为了与广泛使用无符号类型的本机语言（例如 C 或 C++）进行互操作，任何无符号值都必须读取并存储到能够完全表示无符号数据可能范围的 Java 整数类型中。例如，Java `long` 类型可用于表示从本机代码获得的所有可能的无符号 32 位整数值。

### 不合规代码示例

此不合规代码示例使用通用方法读取整数数据，而不考虑源的符号性。它假设读取的数据始终为有符号，并将最高位视为符号位。当读取的数据为无符号时，值的实际符号和大小可能被误解。

```
public static int getInteger(DataInputStream is) throws IOException {
    return is.readInt();
}
```

### 合规解决方案

此合规解决方案要求读取的值为 32 位无符号整数。它使用 readInt() 方法读取无符号整数值。readInt() 方法假设值为有符号并返回有符号 int；返回值通过符号扩展转换为 long。代码使用 & 操作屏蔽掉 long 的高 32 位，从而生成一个在 32 位无符号整数范围内的值，如预期。应选择与正在读取的无符号整数值大小匹配的掩码大小。

```
public static long getInteger(DataInputStream is) throws IOException {
    return is.readInt() & 0xFFFFFFFFL; // mask with 32 one-bits
}
```

作为一般原则，您应始终注意正在读取的数据的符号性。

### 风险评估

将无符号数据视为有符号数据会产生错误值，并可能导致数据丢失或被误解。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM03-J | 低 | 不太可能 | 中等 | P2 | L3 |

### 自动化检测

在一般情况下，自动化检测不可行。

### 参考文献

- [API 2006] 类 DataInputStream，方法 readInt
- [Harold 1997] 第 2 章，原始数据类型，跨平台问题，无符号整数
- [Hitchens 2002] 2.4.5，访问无符号数据

### NUM04-J. 如果需要精确计算，请勿使用浮点数

Java 语言提供两种原始浮点类型，float 和 double，它们分别与 IEEE 754 [IEEE 754] 指定的单精度 32 位和双精度 64 位格式值及操作相关联。每种浮点类型都具有固定且有限的尾数位数。因此，不可能精确表示任何


无理数（例如，π）。此外，由于这些类型使用二进制尾数，它们无法精确表示许多有限小数，例如 0.1，因为这些数字具有重复的二进制表示。

当需要精确计算时（例如执行货币计算时），不得使用浮点类型。相反，应使用能够完全表示所需值的替代表示。

当不需要精确计算时，可以使用浮点表示。在这些情况下，您必须仔细且有条理地估计计算的最大累积误差，以确保产生的误差在可接受的容差范围内。考虑使用数值分析来正确理解问题。有关此主题的介绍，请参阅 Goldberg 的著作 [Goldberg 1991]。

### 不合规代码示例

此不合规代码示例执行一些基本的货币计算。

```
double dollar = 1.00;
double dime = 0.10;
int number = 7;
System.out.println("A dollar less " + number + " dimes is $" +
        (dollar - number * dime) );
```

由于值 0.10 在 Java 浮点类型（或任何使用二进制尾数的浮点格式）中都没有精确表示，在大多数平台上，该程序打印：

A dollar less 7 dimes is $0.29999999999999993

### 合规解决方案

此合规解决方案使用整数类型（例如 `long`）并以分而非美元进行计算。

```
long dollar = 100;
long dime = 10;
int number = 7;
System.out.println("A dollar less " + number + " dimes is " +
        (dollar - number * dime) + " cents " );
```

此代码正确输出：

A dollar less 7 dimes is 30 cents

### 合规解决方案

此合规解决方案使用 BigDecimal 类型，该类型提供十进制值的精确表示。请注意，在大多数平台上，使用 BigDecimal 进行的计算效率低于使用原始类型进行的计算。这种效率降低的重要性因应用而异。

```
import java.math.BigDecimal;
BigDecimal dollar = new BigDecimal("1.00");
BigDecimal dime = new BigDecimal("0.1");
int number = 7;
System.out.println("A dollar less " + number + " dimes is $" +
(dollar.subtract(new BigDecimal(number).multiply(dime))));
```

此代码输出：

A dollar less 7 dimes is $0.3

### 风险评估

在需要精确计算时使用浮点表示可能会导致精度丢失和错误值。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM04-J | 低 | 可能 | 高 | P2 | L3 |

自动检测 浮点算术的自动检测很简单。但是，确定哪些代码存在精度不足的问题在一般情况下是不可行的。启发式检查（例如，标记无法精确表示的浮点字面量）可能很有用。

### 相关指南

- CERT C 安全编码标准
- FLP02-C. 当需要精确计算时避免使用浮点数

- CERT C++ 安全编码标准
- FLP02-CPP. 当需要精确计算时避免使用浮点数

- ISO/IEC TR 24772:2010
- 浮点算术 [PLF]

## 参考文献

- [Bloch 2008] 第 48 条。如果需要精确答案，请避免使用 float 和 double
- [Bloch 2005] 谜题 2。是时候改变了
- [Goldberg 1991]
- [IEEE 754] §4.2.3，浮点类型、格式和值
- [JLS 2005]

## NUM05-J. 不要使用非规格化数

Java 对浮点表示使用 IEEE 754 标准。在此表示中，float 使用 1 个符号位、8 个指数位和 23 个尾数位进行编码。double 的编码和使用方式完全相同，只不过它们使用 1 个符号位、11 个指数位和 52 个尾数位。这些位对 s（符号）、M（有效数字）和 E（指数）的值进行编码。然后按 (-1)^s * M * 2^E 计算浮点数。

通常，所有尾数位都用于表示有效数字，此外还有一个隐含且因此被省略的首位 1。因此，float 具有 24 位有效精度，double 具有 53 位有效精度。此类数称为规格化数。

当要表示的值太小而无法正常编码时，它会以非规格化形式编码，指数值为 Float.MIN_EXPONENT - 1 或 Double.MIN_EXPONENT - 1。非规格化浮点数的个位被假定为 0，并且其尾数的表示部分有一个或多个前导零。这些前导零位不再作为有效精度位；因此，非规格化浮点数的总精度低于规格化浮点数。请注意，即使在需要精度的地方使用规格化数也可能存在风险。有关更多信息，请参阅规则 NUM04-J。

使用非规格化数会严重影响浮点计算的精度；因此，不得使用非规格化数。

### 检测非规格化数

以下代码测试 float 值在 FP-严格模式下或在缺乏扩展范围支持的平台上是否为非规格化数。在存在扩展范围支持的情况下测试非规格化数取决于平台；有关更多信息，请参阅规则 NUM06-J。

```
strictfp public static boolean isDenormalized(float val) {
 if (val == 0) {
 return false;
 }
 if ((val - Float.MIN_NORMAL) && (val < Float.MIN_NORMAL)) {
 return true;
 }
 return false;
}
```

测试 double 类型的值是否为非规格化数的方法类似。

### 非规格化数的打印表示

非规格化数也可能带来麻烦，因为它们的打印表示不寻常。使用 %a 说明符格式化时，float 和规格化 double 以非零数字开头。非规格化 double 可以在尾数的小数点左侧以前导零开头。

以下是一个小程序及其输出，用于演示非规格化数的打印表示。

```
strictfp class FloatingPointFormats {
 public static void main(String[] args) {
 float x = 0x1p-125f;
 double y = 0x1p-1020;
 System.out.format("normalized float with %%e : %e\n", x);
 System.out.format("normalized float with %%a : %a\n", x);
 x = 0x1p-140f;
 System.out.format("denormalized float with %%e : %e\n", x);
 System.out.format("denormalized float with %%a : %a\n", x);
 System.out.format("normalized double with %%e : %e\n", y);
 System.out.format("normalized double with %%a : %a\n", y);
 y = 0x1p-1050;
 System.out.format("denormalized double with %%e : %e\n", y);
 System.out.format("denormalized double with %%a: 0x0.0000001p-1022\n", y);
 }
}
```

```
normalized float with %e : 2.350989e-38
normalized float with %a : 0x1.0p-125
denormalized float with %e : 7.174648e-43
denormalized float with %a : 0x1.0p-140
denormalized double with %e : 8.900295e-308
denormalized double with %a : 0x1.0p-1020
denormalized double with %e : 8.289046e-317
denormalized double with %a: 0x0.0000001p-1022
```

### 不合规代码示例

此不合规代码示例尝试将浮点数减小为非规格化值，然后恢复该值。

```
float x = 1/3.0f;
System.out.println("Original : " + x);
x = x * 7e-45f;
System.out.println("Denormalized: " + x);
x = x / 7e-45f;
System.out.println("Restored : " + x);
```

由于此操作不精确，在 FP-严格模式下运行时，此代码会产生以下输出：

Original : 0.33333334
Denormalized: 2.8E-45
Restored : 0.4

### 合规解决方案

不要使用可能使用非规格化数的代码。当 float 计算产生非规格化数时，使用 double 可以提供足够的精度。

```
double x = 1/3.0;
System.out.println("Original : " + x);
x = x * 7e-45;
System.out.println("Denormalized: " + x);
x = x / 7e-45;
System.out.println("Restored : " + x);
```

此代码在 FP-严格模式下产生以下输出：

Original : 0.3333333333333333
Denormalized: 2.3333333333333333E-45
Restored : 0.3333333333333333

### 例外

NUM05-EX0：当合适的数值分析表明计算值满足应用程序适用的所有精度和行为要求时，非规格化数是可接受的。



### 风险评估

浮点数是近似值；非规格化浮点数是精度更低的近似值。使用非规格化数可能导致意外的精度丢失，进而产生错误或意外的结果。尽管违反此规则的严重程度较低，但需要准确结果的应用程序应尽力遵守。

| 规则 | 严重程度 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| NUM05-J | 低 | 可能 | 高 | P2 | L3 |

### 相关漏洞

CVE-2010-4476 [CVE 2008] 报告了 Java 1.6 update 23 及更早版本、Java 1.5 update 27 及更早版本以及 1.4.2_29 及更早版本中 Double.parseDouble() 方法的漏洞。当此方法接收到精心构造的字符串参数时，该漏洞会导致拒绝服务。值 2.2250738585072012e-308 接近最小规格化的正双精度浮点数，当将其编码为字符串时，在转换为规格化或非规格化双精度数期间会触发估算的无限循环。

### 相关指南

The CERT C Secure Coding Standard FLP05-C. 不要使用非规格化数

### 参考文献

- [Bryant 2003] 计算机系统：程序员的视角，第 2.4 节，浮点数
- [CVE 2008] CVE-2010-4476
- [IEEE 754]

### NUM06-J. 在跨平台浮点计算中使用 strictfp 修饰符以保持一致性

Java 语言允许平台使用可用的浮点硬件，该硬件可以提供扩展的浮点支持，其指数包含的位数比标准 Java 原始类型 double 更多（在没有 strictfp 修饰符的情况下）。因此，这些平台可以表示标准浮点类型所能表示值的超集。在这样的平台上进行的浮点计算可能会产生与将浮点计算限制在 float 和 double 的标准表示时所获得的结果不同的结果。根据 JLS，§15.4，“FP-strict 表达式” [JLS 2005]：

> 非 fp-strict 求值的净效果，大致来说，是计算可能会产生“正确答案”，而在专用 float 值集或 double 值集可能导致溢出或下溢的情况下则不会。

要求在不同 JVM 和平台上进行浮点运算时获得一致结果的程序必须使用 strictfp 修饰符。此修饰符要求 JVM 和平台表现得好像所有浮点计算都使用仅限于标准 Java float 或 double 所能表示的值来执行，从而保证计算结果在所有 JVM 和平台上完全匹配。

在缺乏平台特定浮点行为的平台上，使用 strictfp 修饰符不会改变执行。但是，在提供扩展浮点支持的平台上执行时，它可能会对浮点计算的效率和结果值产生重大影响。在这些平台上，使用 strictfp 修饰符会增加中间运算溢出或下溢的可能性，因为它限制了可表示的中间值范围；它还可能降低计算效率。当可移植性是主要考虑因素时，这些问题是不可避免的。

strictfp 修饰符可用于类、方法或接口：

| 用法 | 适用对象 |
| :--- | :--- |
| 类 | 类中的所有代码（实例、变量、静态初始化器）以及嵌套类中的代码 |
| 方法 | 方法中的所有代码 |
| 接口 | 实现该接口的任何类中的所有代码 |

当包含的类、方法或接口中的任何一个声明为 strictfp 时，表达式为 FP-strict。包含浮点运算的常量表达式也会被严格求值。所有编译时常量表达式默认均为 FP-strict。

扩展 FP-strict 超类的子类不会继承严格行为。当被重写的方法不是 FP-strict 时，重写方法可以独立选择为 FP-strict，反之亦然。

### 不符合规范的代码示例

此不符合规范的代码示例不强制要求 FP-strict 计算。Double.MAX_VALUE 乘以 1.1，然后根据求值顺序通过除以 1.1 还原。如果 Double.MAX_VALUE 是平台允许的最大值，则计算将产生无穷大结果。

但是，如果平台提供扩展浮点支持，此程序可能会打印一个大致等同于 Double.MAX_VALUE 的数值结果。JVM 可能会选择将此情况视为 FP-strict；如果这样做，则会发生溢出。因为表达式不是 FP-strict，实现可以使用扩展的指数范围来表示中间结果。

```
class Example {
    public static void main(String[] args) {
        double d = Double.MAX_VALUE;
        System.out.println("This value is \"" + ((d * 1.1) / 1.1) +
            "\" cannot be represented as double.");
    }
}
```

### 符合规范的解决方案

为实现最大可移植性，请在表达式（类、方法或接口）中使用 strictfp 修饰符，以保证中间结果不会因实现定义的行为而变化。此符合规范的解决方案中的计算保证会产生无穷大，因为存在中间溢出条件，无论平台提供何种浮点支持。

```
strictfp class Example {
    public static void main(String[] args) {
        double d = Double.MAX_VALUE;
        System.out.println("This value is \"" + ((d * 1.1) / 1.1) +
            "\" cannot be represented as double.");
    }
}
```

### 不符合规范的代码示例

原生浮点硬件提供的范围大于 double。在这些平台上，JIT 可以使用浮点寄存器来保存 float 或 double 类型的值（在没有 strictfp 修饰符的情况下），尽管这些寄存器支持的指数范围大于原始类型。因此，从 float 转换为 double 可能导致有效的数值丢失。

```
class Example {
  double d = 0.0;

  public void example() {
    float f = Float.MAX_VALUE;
    float g = Float.MAX_VALUE;
    this.d = f * g;
    System.out.println("d (" + this.d + ") might not be equal to " +
        (f * g));
  }

  public static void main(String[] args) {
    Example ex = new Example();
    ex.example();
  }
}
```

如果将值存储到内存中（例如，存储到 float 类型的字段），也会发生数值丢失。

### 符合规范的解决方案

此符合规范的解决方案使用 strictfp 关键字要求严格符合标准 Java 浮点数。因此，即使在支持扩展范围指数的平台上，f * g 两次计算的中间值也与存储在 this.d 中的值相同。

```
strictfp class Example {
  double d = 0.0;

  public void example() {
    float f = Float.MAX_VALUE;
    float g = Float.MAX_VALUE;
    this.d = f * g;
    System.out.println("d (" + this.d + ") might not be equal to " +
        (f * g));
  }

  public static void main(String[] args) {
    Example ex = new Example();
    ex.example();
  }
}
```

### 例外

NUM06-EX0：此规则仅适用于要求在所有平台上获得一致浮点结果的计算。不存在此要求的应用程序无需遵守。

NUM06-EX1：当合适的数值分析表明计算出的值满足应用程序适用的所有精度和行为要求时，可以省略 strictfp 修饰符。

### 风险评估

未能使用 strictfp 修饰符可能导致与浮点操作行为相关的实现定义行为。

| 规则 | 严重程度 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| NUM06-J | 低 | 不太可能 | 高 | P1 | L3 |

### 自动检测

在一般情况下，无法可靠地自动检测违反此规则的情况。

### 相关指南

- The CERT C 安全编码标准 FLP00-C. 了解浮点数的局限性
- CERT C++ 安全编码标准 FLP00-CPP. 了解浮点数的局限性

### 参考文献

- [Darwin 2004] 确保浮点数的准确性
- [JLS 2005] §15.4，FP-strict 表达式
- [JPL 2006] 9.1.3，严格和非严格浮点算术
- [McCluskey 2001] 制作对象的深拷贝、使用 strictfp 以及优化字符串性能

### NUM07-J. 不要尝试与 NaN 进行比较

根据 JLS，§4.2.3，“浮点类型、格式和值” [JLS 2005]：

> NaN（非数字）是无序的，因此如果一个或两个操作数为 NaN，数值运算符 <、<=、> 和 >= 将返回 false。如果一个操作数为 NaN，相等运算符 == 将返回 false，如果一个操作数为 NaN，不等运算符 != 将返回 true。




由于这种无序属性通常出乎意料，不得直接与 NaN 进行比较。当程序员编写比较浮点值而不考虑 NaN 语义的代码时，可能会出现问题。例如，未能考虑输入可能为 NaN 值的输入验证检查可能会产生意外结果。有关更多信息，请参见规则 NUM08-J。

### Noncompliant Code Example

这个非合规代码示例尝试直接与 NaN 进行比较。根据 NaN 的语义，与 NaN 的所有比较都会返回 false（!= 运算符除外，它返回 true）。因此，此比较始终返回 false，"result is NaN" 消息永远不会被打印。

```java
public class NaNComparison {
    public static void main(String[] args) {
        double x = 0.0;
        double result = Math.cos(1/x); // returns NaN if input is infinity
        if (result == Double.NaN) { // comparison is always false!
            System.out.println("result is NaN");
        }
    }
}
```

### Compliant Solution

这个合规解决方案使用 Double.isNaN() 方法来检查表达式是否对应于 NaN 值。

```java
public class NaNComparison {
    public static void main(String[] args) {
        double x = 0.0;
        double result = Math.cos(1/x); // returns NaN when input is infinity
        if (Double.isNaN(result)) {
            System.out.println("result is NaN");
        }
    }
}
```

### Risk Assessment

与 NaN 值的比较可能导致意外结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM07-J | 低 | 可能 | 中等 | P4 | L3 |

### Automated Detection

浮点比较运算符的自动化检测非常直接。对无序结果的可能性是否已被正确处理进行可靠判断在一般情况下是不可行的。启发式检查可能很有用。

### Bibliography

- [FindBugs 2008] FE: 测试 NaN 相等性注定失败
- [JLS 2005] §4.2.3，浮点类型、格式和值

### NUM08-J. 检查浮点输入中的异常值

浮点数可以采用三个异常值：无穷大、负无穷大和 NaN（非数字）。这些值是由异常或其他无法解析的浮点运算产生的，例如除以零。这些异常值也可以通过 Double.valueOf(String s) 等方法直接从用户输入中获得。未能检测和处理此类异常值可能导致行为不一致。

方法 Double.valueOf(String s) 可以根据其规范返回 NaN 或无限双精度数。程序必须确保所有浮点输入（尤其是从用户处获得的输入）都不包含意外的异常值。可使用方法 Double.isNaN(double d) 和 Double.isInfinite(double d) 为此目的。

NaN 值尤其成问题，因为它们是无序的。也就是说，表达式 NaN == NaN 始终返回假。有关更多信息，请参见规则 NUM07-J。

### Noncompliant Code Example

这个非合规代码示例在未验证的情况下接受用户数据。

```java
double currentBalance; // User's cash balance
void doDeposit(String userInput) {
  double val;
  try {
    val = Double.valueOf(userInput);
  } catch (NumberFormatException e) {
    // Handle input format error
  }
  if (val >= Double.MAX_VALUE - currentBalance) {
      // Handle range error
  }
  currentBalance += val;
}
```

当为 val 输入异常值并随后在计算或作为控制值使用时，此代码将产生意外结果。例如，用户可以在命令行上输入字符串 infinity 或 NaN，这些字符串将由 Double.valueOf(String s) 解析为无穷大或 NaN 的浮点表示。使用这些值的所有后续计算都将无效，可能导致运行时异常或启用拒绝服务攻击。

在这个非合规代码示例中，为 val 输入 NaN 会导致 currentBalance 被设置为 NaN，从而损坏其值。如果此值用于其他表达式，则每个结果值也都将变为 NaN，可能损坏重要数据。

### Compliant Solution

这个合规解决方案在使用前验证浮点输入。对该值进行测试，以确保它既不是无穷大、负无穷大，也不是 NaN。

```java
double currentBalance; // User's cash balance

void doDeposit(String s){
    double val;
    try {
        val = Double.valueOf(userInput);
    } catch (NumberFormatException e) {
        // Handle number format error
    }
    if (Double.isInfinite(val)){
        // Handle infinity error
    }
    if (Double.isNaN(val)) {
        // Handle NaN error
    }
    if (val >= Double.MAX_VALUE - currentBalance) {
        // Handle range error
    }
    currentBalance += val;
}
```

### Exceptions

NUM08-EX0：偶尔，NaN、无穷大或负无穷大可能作为程序的预期输入是可接受的。在这种情况下，可能不需要显式检查。但是，此类程序必须准备好优雅地处理这些异常值，并应防止将异常值传播到未能处理异常值的其他代码。在正常操作期间允许输入异常值的选择应明确记录。

### Risk Assessment

对浮点输入进行不正确或缺失的验证可能导致计算错误和意外结果，可能导致程序行为不一致和拒绝服务。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM08-J | 低 | 可能 | 中等 | P4 | L3 |

### Automated Detection

在一般情况下，自动化检测是不可行的。有可能开发一种类似污点的分析来检测许多有趣的案例。

### Related Guidelines

- CERT C 安全编码标准 FLP04-C。检查浮点输入中的异常值
- CERT C++ 安全编码标准 FLP04-CPP。检查浮点输入中的异常值

### Bibliography

- [IEEE 754]
- [IEEE 1003.1, 2004]

### NUM09-J. 不要将浮点变量用作循环计数器

不得将浮点变量用作循环计数器。有限精度的 IEEE 754 浮点类型无法表示

- 所有简单分数的精确值。
- 所有小数的精确值，即使这些小数可以用少量数字表示。
- 大值的所有数字，这意味着递增大浮点值可能在可用精度内不会改变该值。

### Noncompliant Code Example

这个非合规代码示例将浮点变量用作循环计数器。小数 0.1 无法精确表示为 `float`，甚至无法精确表示为 `double`。

```java
for (float x = 0.1f; x <= 1.0f; x += 0.1f) {
    System.out.println(x);
}
```

因为 0.1f 被舍入到 `float` 类型值集中可表示的最近值，所以每次迭代添加到 `x` 的实际量略大于 0.1。因此，循环仅执行九次，通常无法产生预期输出。

### Compliant Solution

这个合规解决方案使用整数循环计数器，从中派生所需的浮点值。

```java
for (int count = 1; count <= 10; count += 1) {
    float x = count/10.0f;
    System.out.println(x);
}
```

### Noncompliant Code Example

这个非合规代码示例使用浮点循环计数器，其递增量通常太小，无法在给定精度下更改其值。

```java
for (float x = 10000001.0f; x <= 10000010.0f; x += 1.0f) {
    /* ... */
}
```

代码在执行时会无限循环。

### Compliant Solution

这个合规解决方案使用整数循环计数器，从中派生浮点值。此外，它使用 `double` 以确保可用精度足以表示所需值。该解决方案还在 FP-strict 模式下运行，以保证其结果的可移植性。有关更多信息，请参见 NUM06-J。





for (int count = 1; count <= 10; count += 1) {
    double x = 100000000.0 + count;
    /* ... */
}

### 风险评估

使用浮点数作为循环计数器可能导致意外行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM09-J | 低 | 可能 | 低 | P6 | L2 |

### 自动检测

自动检测浮点数循环计数器非常简单。

### 相关指南

| CERT C 安全编码标准 | FL30-C. 不要使用浮点变量作为循环计数器 |
| CERT C++ 安全编码标准 | FL30-CPP. 不要使用浮点变量作为循环计数器 |
| ISO/IEC TR 24772:2010 | 浮点运算 [PLF] |

### 参考文献

- [Bloch 2005] 谜题 34. 计数失败
- [JLS 2005] §4.2.3, 浮点类型、格式和值

### NUM10-J. 不要从浮点数字面量构造 BigDecimal 对象

十进制浮点数字面量并不总能被精确表示为 IEEE 754 浮点数值。因此，当这样做会导致不可接受的精度损失时，不得将浮点数字面量作为参数传递给 BigDecimal(double val) 构造函数。

### 不合规代码示例

此不合规代码示例将 double 值传递给 BigDecimal 构造函数。由于十进制字面量 0.1 无法被 double 精确表示，BigDecimal 的精度会受到影响。

```
// prints 0.1000000000000000055511121231257827021181583404541015625
// when run in FP-strict mode System.out.println(new BigDecimal(0.1));
```

### 合规解决方案

此合规解决方案将十进制字面量作为 String 传递，以便调用 BigDecimal(String val) 构造函数并保留精度。

```
// prints 0.1
// when run in FP-strict mode System.out.println(new BigDecimal("0.1"));
```

### 风险评估

将十进制浮点数字面量与 BigDecimal(double val) 构造函数一起使用可能导致精度损失。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM10-J | 低 | 可能 | 低 | P6 | L2 |

### 自动检测

自动检测非常简单。

### 参考文献

- [JLS 2005]

### NUM11-J. 不要比较或检查浮点数值的字符串表示形式

不得比较或检查浮点数的字符串表示形式。

### 不合规代码示例（字符串比较）

此不合规代码示例比较两个浮点数值的字符串表示形式。

```
int i = 1;
String s = Double.valueOf(i / 1000.0).toString();
if (s.equals("0.001")) {
// ...
}
```

比较出乎意料地失败，因为 s 包含字符串 "0.0010"。

### 不合规代码示例（正则表达式）

此不合规代码示例尝试通过在比较前对字符串使用正则表达式来减轻多余的尾随零。

```
int i = 1;
String s = Double.valueOf(i / 1000.0).toString();
s = s.replaceFirst("[.]0*$", "");
if (s.equals("0.001")) {
// ...
}
```

虽然上面的代码比较成功，但下面类似的代码会失败，它使用 1/10000.0 而不是 1/1000.0。生成的字符串不是 0.00010，而是 1.0E-4。

```
int i = 1;
String s = Double.valueOf(i / 10000.0).toString();
s = s.replaceFirst("[.]0*$", "");
if (s.equals("0.0001")) {
// ...
}
```

### 合规解决方案（字符串比较）

此合规解决方案使用 BigDecimal 类来避免精度损失。然后它执行数值比较，结果符合预期。

```
int i = 1;
BigDecimal d = new BigDecimal(Double.valueOf(i / 1000.0).toString());
if (d.compareTo(new BigDecimal("0.001")) == 0) {
// ...
}
```

### 风险评估

比较或检查浮点数值的字符串表示形式可能会产生意外结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM11-J | 低 | 很可能 | 中等 | P6 | L2 |

### 相关漏洞

Hibernate Validator 错误报告 HV-192 描述了对本规则的违反。

### 参考文献

- [API 2006]
- [JLS 2005]

### NUM12-J. 确保数值类型转换为较窄类型不会导致数据丢失或被误解

如果较宽类型的值超出较窄类型的取值范围，将数值类型转换为较窄类型可能导致数据丢失或被误解。因此，所有缩小转换都必须通过在转换前进行范围检查来保证安全。

Java 中有 22 种可能的缩小原始类型转换。根据 JLS，§5.1.3，“缩小原始类型转换” [JLS 2005]：

- short 转 byte 或 char
- char 转 byte 或 short
- int 转 byte、short 或 char
- long 转 byte、short、char 或 int
- float 转 byte、short、char、int 或 long
- double 转 byte、short、char、int、long 或 float

当较宽类型的值在较窄类型的范围内时，允许进行缩小原始类型转换。

### 整数缩小

整数类型范围由 JLS，§4.2.1，“整数类型和值” [JLS 2005] 定义，并且在规则 NUM00-J 中也有描述。

下表列出了整数类型缩小原始类型转换的规则。在表中，对于整数类型 T，n 表示用于表示结果类型 T 的位数（精度）。

| 从 | 到 | 描述 | 可能导致的错误 |
|---|---|---|---|
| 有符号整数 | 整数类型 T | 仅保留 n 个低位 | 数据丢失或被误解 |
| char | 整数类型 T | 仅保留 n 个低位 | 幅度错误；尽管 char 是 16 位无符号，但出现负数 |

当整数被强制转换为较窄的数据类型时，数值的大小和相应的符号可能会受到影响。因此，数据可能会丢失或被误解。

### 浮点数到整数转换

将浮点数转换为整数类型 T 是一个两步过程：

1. 将浮点数值转换为 int 或 long，如果该值为 NaN，则生成零值。否则，如果该值不是无穷大，则将其向零舍入为整数值 V：

   - 如果 T 是 long 且 V 可以表示为 long，则生成 long 值 V。
   - 如果 V 可以表示为 int，则生成 int 值 V。

否则：

   - 该值为负无穷大或太小而无法表示的值，生成 Integer.MIN_VALUE 或 Long.MIN_VALUE。
   - 该值为正无穷大或太大而无法表示的值，生成 Integer.MAX_VALUE 或 Long.MAX_VALUE。

2. 如果 T 是 byte、char 或 short，则转换结果为第一步结果向类型 T 进行缩小转换的结果。

有关更多信息，请参阅 JLS，§5.1.3，“缩小原始类型转换” [JLS 2005]。

### 其他转换

较窄的原始类型可以强制转换为较宽的类型而不影响数值的大小。有关更多信息，请参阅 JLS，§5.1.2，“扩大原始类型转换” [JLS 2005]。从 int 或 long 转换为 float 或从 long 转换为 double 可能导致精度损失（丢失最低有效位）。尽管存在此类损失，但不会发生运行时异常。

请注意，从 float 转换为 double 或从 double 转换为 float 也可能丢失有关转换值整体大小的信息。有关更多信息，请参阅规则 NUM06-J。

### 不合规代码示例（整数缩小）

在此不合规代码示例中，int 类型的值在没有范围检查的情况下被转换为 byte 类型的值。

```
class CastAway {
  public static void main(String[] args) {
    int i = 128;
    workWith(i);
  }

  public static void workWith(int i) {
    byte b = (byte) i; // b has value -128
    // work with b
  }
}
```

生成的值可能出乎意料，因为初始值（128）超出了结果类型的范围。

### 合规解决方案（整数缩小）

此合规解决方案在转换为较窄类型之前，验证存储在较宽整数类型中的值是否在较窄类型的范围内。

```
class CastAway {
  public static void workWith(int i) {
    // check if i is within byte range
    if ((i < Byte.MIN_VALUE) || (i > Byte.MAX_VALUE)) {
      throw new ArithmeticException("Value is out of range");
    }

    byte b = (byte) i;
    // work with b
  }
}
```

### 不合规代码示例（浮点数转换为整数）

此不合规代码示例中的缩小原始类型转换既会导致数值大小的损失，也会导致精度的损失。





```
float i = Float.MIN_VALUE;
float j = Float.MAX_VALUE;
short b = (short) i;
short c = (short) j;
```

最小和最大浮点值被转换为最小和最大整数值（分别为 0x80000000 和 0x7FFFFFFF）。生成的短整型值是这些值的低 16 位（0x0000 和 0xFFFF）。生成的最终值（0 和 -1）可能出乎意料。

## 合规解决方案（浮点型转整型）

此合规解决方案在转换为目标整数类型之前，会对 i 和 j 变量进行范围检查。由于两个值均超出 short 的有效范围，此代码将始终抛出 ArithmeticException。

```
float i = Float.MIN_VALUE;
float j = Float.MAX_VALUE;
if ((i < Short.MIN_VALUE) || (i > Short.MAX_VALUE) ||
    (j < Short.MIN_VALUE) || (j > Short.MAX_VALUE)) {
  throw new ArithmeticException("Value is out of range");
}

short b = (short) i;
short c = (short) j;
// other operations
```

## 不合规代码示例（double 转 float 转换）

此不合规代码示例中的缩小原始类型转换既会导致数值大小的丢失，也会导致精度的丢失。因为 Double.MAX_VALUE 大于 Float.MAX_VALUE，c 接收到的值为无穷大；因为 Double.MIN_VALUE 小于 Float.MIN_VALUE，b 接收到的值为 0。

```
double i = Double.MIN_VALUE;
double j = Double.MAX_VALUE;
float b = (float) i;
float c = (float) j;
```

## 合规解决方案（double 转 float 转换）

此合规解决方案在进行转换之前，会对 i 和 j 执行范围检查。由于两个值均超出 float 的有效范围，此代码将始终抛出 ArithmeticException。

```
double i = Double.MIN_VALUE;
double j = Double.MAX_VALUE;
if (((i < Float.MIN_VALUE) || (i > Float.MAX_VALUE)) ||
    ((j < Float.MIN_VALUE) || (j > Float.MAX_VALUE))) {
  throw new ArithmeticException ("Value is out of range");
}

float b = (float) i;
float c = (float) j;
// other operations
```

## 例外

NUM12-EX0：Java 的缩小转换定义明确且可移植。缩小对整型的影响可以在代码中轻松复现；然而，缩小对浮点类型以及浮点类型与整型之间的影响无法轻松表示。知识丰富的程序员可能会在输出既符合预期又合理的上下文中，故意应用涉及浮点类型的缩小转换。因此，当代码中包含同时记录缩小转换的使用及预期截断的注释时，允许进行缩小转换。合适的注释可能如下所示：

```
// Deliberate narrowing cast of i; possible truncation OK
```

此例外不允许在整型之间进行不带范围检查的缩小转换。以下代码示例演示了如何在不需要范围检查的情况下，从 long 执行显式缩小到 int。

```
long value = /* initialize */;
int i = (int) (value % 0x100000000); // 2^32
```

范围检查是不必要的，因为缩小转换中通常隐式的截断已被显式化。编译器会优化掉该操作，因此不会产生性能损耗。

类似操作可用于转换为其他整型。

## 风险评估

将数值转换为较窄的类型可能会导致与数值的符号和大小相关的信息丢失。因此，数据可能被错误表示或误解。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM12-J | 低 | 不大 | 中等 | P2 | L3 |

## 自动化检测

对整型进行缩小转换的自动化检测比较直接。确定此类转换是否正确反映了程序员的意图在一般情况下是不可行的。启发式警告可能会有所帮助。

## 相关指南

| 标准 | 指南 |
|---|---|
| CERT C 安全编码标准 | INT31-C. 确保整数转换不会导致数据丢失或被误解 |
| | FLP34-C. 确保浮点转换在新类型的范围内 |
| CERT C++ 安全编码标准 | INT31-CPP. 确保整数转换不会导致数据丢失或被误解 |
| | FLP34-CPP. 确保浮点转换在新类型的范围内 |
| ISO/IEC TR 24772:2010 | 数值转换错误 [FLC] |
| MITRE CWE | CWE-681. 数值类型之间的不正确转换 CWE-197. 数值截断错误 |

## 参考文献

- [Harold 1999]
- [JLS 2005] 85.1.3. 缩小原始类型转换

### NUM13-J. 避免在将原始整数转换为浮点数时丢失精度

原始类型上的以下 19 种特定转换称为扩大原始类型转换：

- byte 到 short、int、long、float 或 double
- short 到 int、long、float 或 double

- char 到 int、long、float 或 double
- int 到 long、float 或 double
- long 到 float 或 double
- float 到 double

从 int 或 long 转换为 float，或从 long 转换为 double，可能会导致精度丢失（最低有效位丢失）。在这些情况下，生成的浮点值是使用 IEEE 754 最近舍入模式对整数值进行舍入后的版本。尽管存在此类精度丢失，JLS 仍要求转换和舍入静默发生，即不抛出任何运行时异常。有关更多信息，请参阅 JLS，§5.1.2，“扩大原始类型转换” [JLS 05]。从小于 int 的整型转换为浮点类型，以及从 int 转换为 double，绝不会导致精度丢失。因此，程序必须确保从 int 或 long 转换为浮点类型，或从 long 转换为 double，不会导致所需精度的丢失。请注意，从 float 转换为 double 也可能丢失有关转换值整体大小的信息。有关更多信息，请参阅规则 NUM06-J。

## 不合规代码示例

在此不合规代码示例中，两个相同的大整数字面量作为参数传递给 subFloatFromInt() 方法。第二个参数被强制转换为 float，再强制转换回 int，并从 int 类型的值中减去。结果作为 int 类型的值返回。

由于精度丢失，此方法可能会产生意外结果。在 FP-strict 模式下，float 类型的值具有 23 位尾数、1 位符号位和 8 位指数。有关 FP-strict 模式的更多信息，请参阅 NUM06-J。指数允许 float 类型表示比 int 类型更大的范围。然而，23 位尾数意味着 float 仅支持精确表示那些表示范围在 23 位以内的整数；float 仅支持对该范围外的整数进行近似表示。

```
strictfp class WideSample {
    public static int subFloatFromInt(int op1, float op2) {
        return op1 - (int)op2;
    }

    public static void main(String[] args) {
        int result = subFloatFromInt(1234567890, 1234567890);
        // This prints -46, and not 0 as may be expected
        System.out.println(result);
    }
}
```

请注意，从 long 转换为 float 或 double 也可能导致类似的精度丢失。

## 合规解决方案（ArithmeticException）

此合规解决方案对整数参数（op1）进行范围检查，以确保其可以表示为 float 类型的值而不会丢失精度。

```java
strictfp class WideSample {
    public static int subFloatFromInt(int op1, float op2)
        throws ArithmeticException {
        // The significand can store at most 23 bits
        if ((op1 > 0x007FFFFF) || (op1 < -0x800000)) {
            throw new ArithmeticException("Insufficient precision");
        }
        return op1 - (int)op2;
    }

    public static void main(String[] args) {
        int result = subFloatFromInt(1234567890, 1234567890);
        System.out.println(result);
    }
}
```

在此示例中，subFloatFromInt() 方法抛出 ArithmeticException。这种带有适当范围检查的通用方法，可用于从 long 转换为 float 或 double。

## 合规解决方案（更宽类型）

此合规解决方案接受 double 类型的参数，而不是 float 类型的参数。在 FP-strict 模式下，double 类型的值具有 52 位尾数、1 位符号位和 11 位指数。int 及更窄类型的整数值可以转换为 double 而不会丢失精度。

```java
strictfp class WideSample {
    public static int subDoubleFromInt(int op1, double op2) {
        return op1 - (int)op2;
    }

    public static void main(String[] args) {
```



```
int result = subDoubleFromInt(1234567890, 1234567890);
// Works as expected
System.out.println(result);
}
}
```

请注意，当原始整数为 long 类型时，无法使用此合规解决方案，因为 Java 缺乏一种尾数能够表示 long 全范围的原始浮点类型。

## 异常

NUM13-EX0：当合适的数值分析表明丢失最低有效位的精度是可以接受时，允许从整数类型到浮点类型的不带范围检查的转换。

## 风险评估

将整数值转换为尾数位数少于原始整数值的浮点类型，可能会导致舍入错误。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| NUM13-J | 低 | 不太可能 | 中等 | P2 | L3 |

**自动检测** 自动检测可能丢失精度的强制类型转换是简单直接的。总体而言，可靠地判断这些强制类型转换是否正确反映了程序员的意图是不可行的。启发式警告可能会很有用。

## 相关指南

- CERT C 安全编码标准：FLP36-C. 从整数类型转换为浮点数时要警惕精度丢失
- CERT C++ 安全编码标准：FLP36-CPP. 从整数类型转换为浮点数时要警惕精度丢失

## 参考文献

- [JLS 2005] §5.1.2, 扩大原始类型转换

此页故意留空

## 面向对象 (OBJ)

### 规则

| 规则 | 页码 |
|---|---|
| OBJ00-J. 仅将带有不变量的类和方法的可扩展性限制为受信任的子类 | 152 |
| OBJ01-J. 将数据成员声明为私有并提供可访问的包装器方法 | 159 |
| OBJ02-J. 更改超类时保留子类中的依赖关系 | 162 |
| OBJ03-J. 新代码中不要混合使用泛型与非泛型原始类型 | 169 |
| OBJ04-J. 为可变类提供复制功能，以安全地允许将实例传递给非受信任代码 | 175 |
| OBJ05-J. 在返回引用之前防御性地复制私有可变类成员 | 180 |
| OBJ06-J. 防御性地复制可变输入和可变内部组件 | 185 |
| OBJ07-J. 敏感类不得允许自身被复制 | 189 |
| OBJ08-J. 不要从嵌套类中暴露外部类的私有成员 | 192 |
| OBJ09-J. 比较类而不是类名 | 194 |
| OBJ10-J. 不要使用公共静态非最终变量 | 197 |
| OBJ11-J. 对允许构造函数抛出异常要保持警惕 | 199 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| OBJ00-J | 中等 | 可能 | 中等 | P12 | L1 |
| OBJ01-J | 中等 | 可能 | 中等 | P12 | L1 |
| OBJ02-J | 中等 | 很可能 | 高 | P4 | L3 |
| OBJ03-J | 低 | 很可能 | 中等 | P4 | L3 |
| OBJ04-J | 低 | 可能 | 中等 | P6 | L2 |
| OBJ05-J | 高 | 很可能 | 中等 | P12 | L1 |
| OBJ06-J | 中等 | 很可能 | 高 | P4 | L3 |
| OBJ07-J | 中等 | 很可能 | 中等 | P8 | L2 |
| OBJ08-J | 中等 | 很可能 | 中等 | P8 | L2 |
| OBJ09-J | 高 | 不太可能 | 低 | P9 | L2 |
| OBJ10-J | 中等 | 很可能 | 中等 | P8 | L2 |
| OBJ11-J | 高 | 很可能 | 中等 | P12 | L1 |

### OBJ00-J. 仅将带有不变量的类和方法的可扩展性限制为受信任的子类

许多方法提供不变量，这些不变量可以是关于方法能做什么的任何或所有保证、关于调用方法时对象所需状态的要求，或关于方法完成时对象状态的保证。例如，计算数字余数的 % 运算符提供了以下不变量：

```
0 <= abs(a % b) < abs(b), for all integers a, b where b != 0
```

许多类也提供不变量，这些不变量是关于其对象字段在任何方法完成时的状态的保证。例如，一旦成员字段赋值后就不能修改的类称为不可变类。不可变性的一个重要后果是，这些类实例的不变量在其整个生命周期内都会被保留。

面向对象设计的一个基本原则是，扩展超类的子类必须保留超类提供的不变量。不幸的是，设计原则无法约束攻击者，攻击者可以（并且确实）构建扩展良性类并提供故意违反良性类不变量的方法的恶意类。

例如，缺少 final 修饰符的不可变类可以被恶意子类扩展，该子类可以修改 supposedly immutable 对象的状态。此外，恶意子类对象可以冒充不可变对象，而实际上仍然是可变的。此类恶意子类可能会违反客户端依赖的程序不变量，从而引入安全漏洞。

为了防止滥用，其他代码依赖的带有不变量的类应声明为 final。此外，不可变类必须声明为 final。

某些超类必须同时允许受信任子类扩展并阻止非受信任代码扩展。将此类超类声明为 final 是不可行的，因为这将阻止受信任代码所需的扩展。此类问题需要仔细设计继承。

考虑属于不同保护域的两个类：一个是恶意的，并扩展另一个受信任的类。考虑恶意子类的一个对象，对其进行受信任超类定义的方法的完全限定调用，该方法未被恶意类重写。在这种情况下，会检查受信任超类的权限以执行该方法，结果恶意对象在受信任超类的保护域内获得该方法的调用 [Gong 2003]。

一种常见的建议解决方案是在超类可实例化的每个点放置代码，以确保正在创建的实例与超类具有相同的类型。当发现类型是子类而非超类类型时，检查代码会执行安全管理器检查，以确保恶意类无法滥用超类。这种方法不安全，因为它允许恶意类添加 finalizer 并获取超类的部分初始化实例。此攻击在规则 OBJ11-J 中有详细说明。

对于非 final 类，执行安全管理器检查的方法必须作为私有构造函数的参数调用，以确保在任何超类构造函数退出之前执行安全检查。有关此技术的示例，请参见规则 OBJ11-J。

接收非受信任、非 final 输入参数的方法必须警惕其他方法或线程可能会并发修改输入对象。有些方法通过对输入对象进行本地副本来尝试防止修改。这不够，因为对象的浅拷贝仍可能允许其引用可被其他方法或线程修改的可变子对象。有些方法更进一步，对输入对象执行深拷贝。虽然这缓解了可修改子对象的问题，但该方法仍可能作为参数接收一个可变对象，该对象扩展了输入对象类并提供了不充分的复制功能。

### 不合规代码示例 (BigInteger)

此不合规代码示例使用 java.math.BigInteger 类。该类不是 final 的，因此可扩展。在对从非受信任客户端获得的 BigInteger 实例进行操作时，这可能会成为问题。例如，恶意客户端可以通过重写 BigInteger 的成员函数来构建一个虚假的可变 BigInteger 实例 [Bloch 2008]。

以下代码示例演示了此类攻击。

```
BigInteger msg = new BigInteger("123");
msg = msg.modPow(exp, m); // Always returns 1

// Malicious subclassing of class java.math.BigInteger
class BigInteger extends java.math.BigInteger {
    private int value;

    public BigInteger(String str) {
        super(str);
        value = Integer.parseInt(str);
    }

    public void setValue(int value) {
        this.value = value;
    }

    @Override public java.math.BigInteger modPow(
        java.math.BigInteger exponent, java.math.BigInteger m) {
        this.value = ((int) (Math.pow(this.doubleValue(),
            exponent.doubleValue()))) % m.intValue();
        return this;
    }
}
```

由于 setValue() 方法，此恶意 BigInteger 类显然是可变的。此外，modPow() 方法存在精度丢失问题。（有关更多信息，请参见规则 NUM00-J、NUM08-J、NUM12-J 和 NUM13-J。）任何接收此类对象并假设该对象不可变的代码都会出现意外行为。这一点尤其重要，因为 BigInteger.modPow() 方法有几个有用的加密应用。

### 不合规代码示例 (安全管理器)

此不合规代码示例在 BigInteger 类的构造函数中安装了安全管理器检查。当安全管理器检测到子类时会拒绝访问。





没有所需权限的代码正在尝试实例化超类 [SCG 2009]。它还比较类类型，以符合规则 OBJ09-J。

```java
public class BigInteger {
    public BigInteger(String str) {
        // java.lang.Object.getClass(), which is final
        Class c = getClass();
        // Confirm class type
        if (c != java.math.BigInteger.class) {
            // Check the permission needed to subclass BigInteger
            // throws a security exception if not allowed
            securityManagerCheck();
        }
        // ...
    }
}
```

不幸的是，从非 final 类的构造函数中抛出异常是不安全的，因为这允许终结器攻击。（参见规则 OBJ11-J。）

### 合规解决方案（Final）

此合规解决方案通过将不可变的 BigInteger 类声明为 final 来防止创建恶意子类。虽然此解决方案适用于本地维护的代码，但不能用于 java.math.BigInteger，因为这将需要更改 Java SE API，而该 API 已经发布且必须与以前的版本保持兼容。

```java
final class BigInteger {
    // ...
}
```

### 合规解决方案（类净化）

从不可信来源获得的非 final 类的实例必须谨慎使用，因为它们的方法可能被恶意方法覆盖。这种潜在漏洞可以通过在使用前对获取的实例进行防御性复制来缓解。此合规解决方案针对 BigInteger 参数演示了此技术 [Bloch 2008]。

```java
public static BigInteger safeInstance(BigInteger val) {
    // create a defensive copy if it is not java.math.BigInteger
    if (val.getClass() != java.math.BigInteger.class) {
        return new BigInteger(val.toByteArray());
    }
    return val;
}
```

规则 OBJ04-J 和 OBJ06-J 详细讨论了防御性复制。

### 合规解决方案（Java SE 6，公共和私有构造函数）

此合规解决方案作为向私有构造函数传递的布尔值计算的副作用，调用安全管理器检查（如规则 OBJ11-J 所示）。求值顺序规则要求安全管理器检查必须在调用私有构造函数之前执行。因此，安全管理器检查也在调用任何超类的构造函数之前执行。请注意，安全管理器检查是不考虑正在构建的对象是父类类型还是子类类型（无论是否可信）而进行的。

此解决方案防止了终结器攻击；它适用于 Java SE 6 及更高版本，在这些版本中，在 java.lang.Object 构造函数退出之前抛出异常会阻止终结器的执行（SCG 2009）。

```java
public class BigInteger {
    public BigInteger(String str) {
        // throws a security exception if not allowed
        this(str, check(this.getClass()));
    }

    private BigInteger(String str, boolean securityManagerCheck) {
        // regular construction goes here
    }

    private static boolean check(Class c) {
        // Confirm type
        if (c != java.math.BigInteger.class) {
            // Check the permission needed to subclass BigInteger
            // throws a security exception if not allowed
            securityManagerCheck();
        }
        return true;
    }
}
```

### 不合规代码示例（数据驱动执行）

特权块中的代码应尽可能简单，既为了提高可靠性，也为了简化安全审计。调用可覆盖方法允许在不修改先前审计过的类的情况下，修改在特权上下文中执行的代码。此外，调用可覆盖方法会将代码分散到多个类中，使得更难确定哪些代码必须接受审计。恶意子类无法直接利用此问题，因为一旦执行非特权代码，特权就会被撤销。尽管如此，子类的维护者可能会无意中违反基类的要求。例如，即使基类的可覆盖方法是线程安全的，子类也可能提供缺乏此属性的实现，从而导致安全漏洞。

此不合规代码示例使用反射机制在特权块中调用可覆盖的 getMethodName() 方法。

```java
public class MethodInvoker {
    public void invokeMethod() {
        AccessController.doPrivileged(new PrivilegedAction<Object>() {
            public Object run() {
                try {
                    Class<?> thisClass = MethodInvoker.class;
                    String methodName = getMethodName();
                    Method method = thisClass.getMethod(methodName, null);
                    method.invoke(new MethodInvoker(), null);
                } catch (Throwable t) {
                    // Forward to handler
                }
                return null;
            }
        });
    }

    String getMethodName() {
        return "someMethod";
    }

    public void someMethod() {
        // ...
    }
    // Other methods
}
```

子类可以覆盖 getMethodName() 以返回除 "someMethod" 以外的字符串。如果此类子类的对象运行 invokeMethod()，控制流将转向除 someMethod() 以外的方法。

### 合规解决方案（Final）

此合规解决方案将 getMethodName() 方法声明为 final，因此它不能被覆盖。

```java
final String getMethodName() {
    // ...
}
```

防止覆盖 getMethodName() 方法的替代方法包括将其声明为 private 或将封闭类声明为 final。

### 合规解决方案（禁止多态）

此合规解决方案专门调用正确的 getMethodName()，防止控制流被转移。

```java
public void invokeMethod() {
    AccessController.doPrivileged(new PrivilegedAction<Object>() {
        public Object run() {
            try {
                Class<?> thisClass = MethodInvoker.class;
                String methodName = MethodInvoker.this.getMethodName();
                Method method = thisClass.getMethod(methodName, null);
                method.invoke(new MethodInvoker(), null);
            } catch (Throwable t) {
                // Forward to handler
            }
            return null;
        }
    });
}
```

### 风险评估

允许非 final 类或方法在不检查类实例的情况下被继承，会使恶意子类滥用该类的特权。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| OBJ00-J | 中等 | 可能 | 中等 | P12 | L1 |

### 相关指南

Java 编程语言安全编码指南，第 3.0 版

指南 1-2. 限制类和方法的可扩展性

### 参考文献

- [API 2006] 类 BigInteger
- [Bloch 2008] 项目 1. 考虑使用静态工厂方法代替构造函数
- [Gong 2003] 第 6 章，强制执行安全策略
- [Lai 2008] Java 不安全性，考虑可能危及代码的细微差别
- [McGraw 1999] 第七章，规则 3，除非有充分理由，否则将所有内容设为 final
- [Ware 2008]

### OBJ01-J. 将数据成员声明为 private 并提供可访问的包装器方法

很难控制声明为 public 或 protected 的数据成员的访问方式。攻击者可能以意想不到的方式操纵此类成员。因此，数据成员必须声明为 private。使用包装器访问器方法来暴露需要在其类所在包之外访问的类成员。使用包装器方法可以对数据成员的修改进行适当的监控和控制（例如，通过防御性复制、验证输入和日志记录）。包装器方法可以保持类不变量。

### 不合规代码示例（公共原始字段）

在此不合规代码示例中，数据成员 total 使用 add() 和 remove() 方法分别跟踪添加和删除容器中的元素时的总元素数。

```java
public class Widget {
    public int total; // Number of elements
    void add() {
        if (total < Integer.MAX_VALUE) {
            total++;
            // ...
        } else {



```
throw new ArithmeticException("Overflow");
}
}
void remove() {
if (total > 0) {
total--;
// ...
} else {
throw new ArithmeticException("Overflow");
}
}
```

作为公共数据成员，total 可被外部代码独立于 add() 和 remove() 方法进行修改。从公共类中暴露字段是不良实践 [Bloch 2008]。

## 符合规范的解决方案（私有）

此符合规范的解决方案将 total 声明为私有，并提供一个公共访问器，以便所需成员可以在当前包之外访问。add() 和 remove() 方法修改其值而不违反任何当前不变式。

请注意，从访问器方法提供对私有可变对象的引用时必须小心；有关详细信息，请参见规则 OBJ05-J。

```
public class Widget {
private int total; // Declared private

public int getTotal() {
return total;
}

// definitions for add() and remove() remain the same
}
```

使用 add()、remove() 和 getTotal() 等方法来操纵私有内部状态是良好实践。这些方法可以在操纵状态之前执行其他功能，例如输入验证和安全管理器检查。

## 不符合规范的代码示例（公共可变字段）

此不符合规范的代码示例显示了一个具有公共可访问性的静态可变哈希映射。

```
public static final HashMap<Integer, String> hm =
    new HashMap<Integer, String>();
```

## 符合规范的解决方案（提供包装器并降低可变成员的可访问性）

静态的可变数据成员必须声明为私有。

```
private static final HashMap<Integer, String> hm =
    new HashMap<Integer, String>();

public static String getElement(int key) {
    return hm.get(key);
}
```

根据所需功能，包装器方法可以检索对 HashMap 的引用、HashMap 的副本或 HashMap 包含的值。此符合规范的解决方案添加了一个包装器方法，以根据 HashMap 中元素的索引返回该元素的值。

## 例外

OBJ01-J-EX0：根据 Sun 的代码约定文档 [Conventions 2009]：

适当公共实例变量的一个示例是类本质上是没有行为的数据结构。换句话说，如果你本会使用 struct 而不是类（如果 Java 支持 struct），那么将类的实例变量设为公共是合适的。

OBJ01-J-EX1：“如果类是包私有的或是私有嵌套类，那么暴露其数据字段本身并没有什么问题——前提是它们能够充分描述类所提供的抽象。与访问器方法相比，这种方法在类定义和使用它的客户端代码中都会产生更少的视觉杂乱” [Bloch 2008]。此例外适用于可变字段和不可变字段。

OBJ01-J-EX2：包含数学常量的静态 final 字段可以声明为公共。

## 风险评估

未能将数据成员声明为私有可能会破坏封装。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| OBJ01-J | 中等 | 可能 | 中等 | P12 | L1 |

## 自动检测

检测公共和受保护的数据成员是微不足道的；启发式检测访问器方法的存在或缺失是简单直接的。但是，如果不抑制本规则例外所涵盖的情况而简单地报告所有检测到的情况，将会产生过多的误报。对本规则例外进行健全的检测和应用是不可行的；然而，启发式技术可能有用。

## 相关指南

- CERT C++ 安全编码标准：OOP00-CPP. 将数据成员声明为私有
- MITRE CWE：CWE-766. 关键变量声明为公共
- Java 编程语言安全编码指南，第 3.0 版：指南 3-2. 在可修改的内部状态周围定义包装器方法

## 参考文献

- [Bloch 2008] 第 13 条。尽量减少类和成员的可访问性；第 14 条。在公共类中，使用访问器方法，而非公共字段
- [JLS 2005] §6.6，访问控制
- [Long 2005] §2.2，公共字段

### OBJ02-J. 更改超类时保留子类中的依赖关系

开发人员通常将程序逻辑分离到多个类或文件中，以模块化代码并提高可重用性。当开发人员修改超类（例如在维护期间）时，开发人员必须确保超类中的更改保留子类所依赖的所有程序不变式。未能维护所有相关不变式可能会导致安全漏洞。

## 不符合规范的代码示例

此不符合规范的代码示例依赖于一个名为 Account 的类，该类存储银行相关信息，但没有任何固有安全性。安全性被委托给子类 BankAccount。客户端应用程序必须使用 BankAccount，因为它包含安全机制。

```
private class Account {
    // Maintains all banking related data such as account balance
    private double balance = 100;

    boolean withdraw(double amount) {
      if ((balance - amount) >= 0) {
        balance -= amount;
        System.out.println("Withdrawal successful. The balance is : "
            + balance);
        return true;
      }
      return false;
    }
  }

  public class BankAccount extends Account {
    // Subclass handles authentication
    @Override boolean withdraw(double amount) {
      if (!securityCheck()) {
        throw new IllegalAccessException();
      }
      return super.withdraw(amount);
    }

    private final boolean securityCheck() {
      // check that account management may proceed
    }
  }

  public class Client {
    public static void main(String[] args) {
      Account account = new BankAccount();
      // Enforce security manager check
      boolean result = account.withdraw(200.0);
      System.out.println("Withdrawal successful? " + result);
    }
  }
```

后来，Account 类的维护者添加了一个名为 overdraft() 的新方法。但是，BankAccount 类的维护者不知道这一更改。因此，客户端应用程序变得容易受到恶意调用。例如，overdraft() 方法可以直接在 BankAccount 对象上调用，从而避免本应存在的安全检查。以下不符合规范的代码示例显示了此漏洞。

```
private class Account {
// Maintains all banking related data such as account balance
boolean overdraft() {
balance += 300; // Add 300 in case there is an overdraft
System.out.println("Added back-up amount. The balance is :"
+ balance);
return true;
}
// other Account methods
}
public class BankAccount extends Account {
// Subclass handles authentication
// NOTE: unchanged from previous version
// NOTE: lacks override of overdraft method
}
public class Client {
public static void main(String[] args) {
Account account = new BankAccount();
// Enforce security manager check
boolean result = account.withdraw(200.0);
if (!result) {
result = account.overdraft();
}
System.out.println("Withdrawal successful? " + result);
}
}
```

虽然此代码按预期工作，但它增加了一个危险的攻击向量。因为 `overdraft()` 方法上没有安全检查，恶意客户端可以在未经过身份验证的情况下调用它：

```
public class MaliciousClient {
public static void main(String[] args) {
Account account = new BankAccount();
// No security check performed
boolean result = account.overdraft();
System.out.println("Withdrawal successful? " + result);
}
}
```

## 符合规范的解决方案

在此符合规范的解决方案中，`BankAccount` 类提供了 `overdraft()` 方法的重写版本，该版本会立即失败，从而防止滥用透支功能。符合规范的解决方案的所有其他方面保持不变。

```
class BankAccount extends Account {
 // ...
 @Override void overdraft() { // override
 throw new IllegalAccessException();
 }
}
```

或者，当预期设计允许从子类直接调用父类中的新方法而不进行重写时，请直接在新方法中安装安全管理器检查。

## 不符合规范的代码示例（Calendar）

此不符合规范的代码示例重写了类 java.util.Calendar 的 after() 和 compareTo() 方法。Calendar.after() 方法返回一个布尔值，指示 Calendar 是否表示晚于指定 Object 参数所表示的时间。程序员希望扩展此功能，以便即使两个对象表示相同的日期，after() 方法也返回 true。程序员还重写了 compareTo() 方法，为客户端提供“按天比较”选项（例如，将今天的日期与一周的第一天进行比较，一周的第一天因国家而异，以检查是否是工作日）。

```
class CalendarSubclass extends Calendar {
 @Override public boolean after(Object when) {
 // correctly calls Calendar.compareTo()
 if (when instanceof Calendar &&
 super.compareTo((Calendar) when) == 0) {
 return true;
 }
 return super.after(when);
 }
 @Override public int compareTo(Calendar anotherCalendar) {
 return compareDays(this.getFirstDayOfWeek(),
 anotherCalendar.getFirstDayOfWeek());
 }
 private int compareDays(int currentFirstDayOfWeek,
 int anotherFirstDayOfWeek) {
 return currentFirstDayOfWeek > anotherFirstDayOfWeek ? 1 : (currentFirstDayOfWeek == anotherFirstDayOfWeek ? 0 : -1);
 }
 public static void main(String[] args) {
 CalendarSubclass cs1 = new CalendarSubclass();
 }
```



cs1.setTime(new Date());
// Date of last Sunday (before now)
cs1.set(Calendar.DAY_OF_WEEK, Calendar.SUNDAY);
// Wed Dec 31 19:00:00 EST 1969
CalendarSubClass cs2 = new CalendarSubClass();
// expected to print true
System.out.println(cs1.after(cs2));
}

// Implementation of other Calendar abstract methods
}

java.util.Calendar 类提供了 compareTo() 方法和 after() 方法。after() 方法在 Java API 参考 [API 2006] 中的文档如下：

after() 方法返回此 Calendar 是否表示在指定对象所表示的时间之后的时间。当且仅当 when 是 Calendar 实例时，此方法才等效于 compareTo(when) > 0。否则，该方法返回 false。

文档未说明 after() 是调用 compareTo() 还是 compareTo() 调用 after()。在 Oracle JDK 1.6 实现中，after() 的源代码如下：

```java
public boolean after(Object when) {
    return when instanceof Calendar
        && compareTo((Calendar) when) > 0;
}
```

在这种情况下，两个对象最初是使用重写的 CalendarSubClass.after() 方法进行比较的。这会调用超类 Calendar.after() 方法来完成其余的比较。但是，Calendar.after() 方法在内部会调用 compareTo() 方法，而 compareTo() 方法又会委托给 CalendarSubClass.compareTo()。因此，CalendarSubClass.after() 实际上会调用 CalendarSubClass.compareTo() 并返回 false。

子类的开发者不了解 Calendar.after() 的实现细节，并错误地假设超类的 after() 方法只会调用超类的方法，而不会调用子类中的重写方法。规则 MET05-J 描述了类似的编程错误。

此类错误通常是因为开发者对超类的实现特定细节做出了假设。即使这些假设最初是正确的，超类的实现细节也可能在没有预警的情况下发生变化。

## 合规解决方案 (Calendar)

此合规解决方案使用一种称为组合与转发（有时也称为委托）的设计模式 [Lieberman 1986]、[Gamma 1995, p. 20]。该合规解决方案引入了一个新的转发器类，其中包含一个 Calendar 类型的私有成员字段；这是组合而非继承。在此示例中，该字段引用 CalendarImplementation，即抽象 Calendar 类的一个具体可实例化实现。该合规解决方案还引入了一个名为 CompositeCalendar 的包装器类，它提供了前面不合规代码示例中 CalendarSubclass 所具有的相同重写方法。

```java
class CalendarImplementation extends Calendar {
  // ...
}

// Class ForwardingCalendar
public class ForwardingCalendar {
  private final CalendarImplementation c;

  public ForwardingCalendar(CalendarImplementation c) {
    this.c = c;
  }

  CalendarImplementation getCalendarImplementation() {
    return c;
  }

  public boolean after(Object when) {
    return c.after(when);
  }

  public int compareTo(Calendar anotherCalendar) {
    // CalendarImplementation.compareTo() will be called
    return c.compareTo(anotherCalendar);
  }
}

class CompositeCalendar extends ForwardingCalendar {
  public CompositeCalendar(CalendarImplementation ci) {
    super(ci);
  }

  @Override public boolean after(Object when) {
    // This will call the overridden version, i.e.
    // CompositeCalendar.compareTo();
    if (when instanceof Calendar &&
        super.compareTo((Calendar)when) == 0) {
      // return true if it is the first day of week
      return true;
    }
}

// Does not compare with first day of week any longer;
// Uses default comparison with epoch
return super.after(when);
}

@Override public int compareTo(Calendar anotherCalendar) {
    return compareDays(
        super.getCalendarImplementation().getFirstDayOfWeek(),
        anotherCalendar.getFirstDayOfWeek());
}

private int compareDays(int currentFirstDayOfWeek,
                        int anotherFirstDayOfWeek) {
    return (currentFirstDayOfWeek > anotherFirstDayOfWeek ? 1
        : (currentFirstDayOfWeek == anotherFirstDayOfWeek ? 0 : -1);
}

public static void main(String[] args) {
    CalendarImplementation cil = new CalendarImplementation();
    cil.setTime(new Date());
    // Day of last Sunday (before now)
    cil.set(Calendar.DAY_OF_WEEK, Calendar.SUNDAY);

    CalendarImplementation ci2 = new CalendarImplementation();
    CompositeCalendar c = new CompositeCalendar(cil);
    // expected to print true
    System.out.println(c.after(ci2));
}
}
```

请注意，ForwardingCalendar 类的每个方法都会重定向到所包含的 CalendarImplementation 类的方法，并从中接收返回值；这就是转发机制。ForwardingCalendar 类在很大程度上独立于 CalendarImplementation 类的实现。因此，对 CalendarImplementation 的未来更改不太可能破坏 ForwardingCalendar，也不太可能破坏 CompositeCalendar。对 CompositeCalendar 的重写 after() 方法的调用会按需使用 CalendarImplementation.compareTo() 方法执行必要的比较。使用 super.after(when) 会转发到 ForwardingCalendar，后者按需调用 CalendarImplementation.after() 方法。结果，java.util.Calendar.after() 按需调用 Calendar.compareTo() 方法，从而使程序正确打印 true。

## 风险评估

在未考虑对子类影响的情况下修改超类可能会引入漏洞。在未了解超类实现的情况下开发的子类可能会出现异常行为，导致数据状态不一致和控制流管理不当。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| OBJ02-J | 中等 | 可能 | 高 | P4 | L3 |

## 自动化检测

目前尚无法实现可靠的自动化检测。

## 相关漏洞

JDK 1.2 中在 java.util.Hashtable 超类引入 entrySet() 方法，使得 java.security.Provider 子类易受安全攻击。Provider 类扩展 java.util.Properties，而后者又扩展 Hashtable。Provider 类将加密算法名称（例如 "RSA"）映射到提供其实现的类。Provider 类从 Hashtable 继承 put() 和 remove() 方法，并为每个方法添加安全管理器检查。这些检查确保恶意代码无法添加或删除映射。引入 entrySet() 后，不受信任的代码就有可能从哈希表中删除映射，因为 Provider 未能重写此方法以提供必要的安全管理器检查 [SCG 2009]。这通常被称为脆弱类层次结构问题。

## 相关指南

- Java 编程语言安全编码指南，第 3.0 版，准则 1-3。了解超类如何影响子类行为

## 参考文献

- [API 2006] 类 Calendar
- [Bloch 2008] 第 16 条。优先使用组合而非继承
- [Gamma 1995] 设计模式：可复用面向对象软件的基础
- [Lieberman 1986] 在面向对象系统中使用原型对象实现共享行为

### OBJ03-J. 新代码中不要混用泛型与非泛型原始类型

在尝试保留非泛型旧代码与较新泛型代码之间的兼容性时，泛型类型的代码可以与原始类型自由一起使用。将原始类型与泛型代码一起使用会导致大多数 Java 编译器发出“未检查”警告，但仍会编译代码。当泛型和非泛型类型正确一起使用时，可以忽略这些警告；在其他情况下，这些警告可能表示潜在的不安全操作。

根据 Java 语言规范 §4.8“原始类型” [JLS 2005]：

仅出于对旧代码兼容性的让步，才允许使用原始类型。强烈不鼓励在 Java 编程语言引入泛型后编写的代码中使用原始类型。未来版本的 Java 编程语言可能会禁止使用原始类型。

当参数化类型尝试访问非参数化类型的对象时，会发生堆污染。例如，请考虑以下代码片段。

```
List l = new ArrayList();
List<String> ls = l; // Produces unchecked warning
```

仅依赖未检查警告不足以检测违反此规则的情况。根据 Java 语言规范 §4.12.2.1“堆污染” [JLS 2005]：

请注意，这并不意味着只有在实际发生未检查警告时才会发生堆污染。有可能运行一个程序，其中某些二进制文件是由旧版本 Java 编程语言的编译器编译的，或者是由允许抑制未检查警告的编译器编译的。这种做法最好也属于不健康的做法。

扩展旧类并使重写方法泛型化会失败，因为 Java 语言规范不允许这样做。

### 不合规代码示例

此不合规代码示例可以编译，但会产生一个未检查警告，因为使用了 List.add() 方法的原始类型（addToList() 方法中的 list 参数），而不是参数化类型。

```java
class ListUtility {
    private static void addToList(List list, Object obj) {
        list.add(obj); // Unchecked warning
    }

    public static void main(String[] args) {
        List<String> list = new ArrayList<String> ();
        addToList(list, 1);
        System.out.println(list.get(0));
    }
}
```





执行此代码时会抛出异常。这种情况并非因为 `List<String>` 接收了一个 Integer，而是因为 `list.get(0)` 返回的值类型不正确（是 Integer 而不是 String）。换句话说，代码在实际导致错误的操作执行后的一段时间才抛出异常，这使得调试变得复杂。

### 合规解决方案（参数化集合）

此合规解决方案通过更改 `addToList()` 方法签名来强制执行适当的类型检查，从而确保类型安全。

```java
class ListUtility {
    private static void addToList(List<String> list, String str) {
        list.add(str); // No warning generated
    }

    public static void main(String[] args) {
        List<String> list = new ArrayList<String>();
        addToList(list, "1");
        System.out.println(list.get(0));
    }
}
```

编译器阻止将 `Object` 插入到参数化列表中，因为 `addToList()` 不能使用类型不匹配的参数进行调用。因此，代码已更改为向列表添加 String 而不是 Integer。

### 合规解决方案（旧版代码）

虽然前一个合规解决方案消除了原始集合的使用，但在与旧版代码交互时，实现此解决方案可能不可行。

假设 `addToList()` 方法是无法更改的旧版代码。以下合规解决方案通过使用 `Collections.checkedList()` 方法创建列表的受检视图。该方法返回一个包装集合，在其 `add()` 方法的实现中执行运行时类型检查，然后再委托给后端 `List<String>`。可以安全地将包装集合传递给旧版 `addToList()` 方法。

```java
class ListUtility {
    private static void addToList(List list, Object obj) {
        list.add(obj); // Unchecked warning
    }

    public static void main(String[] args) {
        List<String> list = new ArrayList<String>();
        List<String> checkedList =
            Collections.checkedList(list, String.class);
        addToList(checkedList, 1);
        System.out.println(list.get(0));
    }
}
```

编译器仍会发出未检查警告，该警告仍可能被忽略。但是，代码现在在尝试将 Integer 添加到列表时会失败，从而防止程序使用无效数据继续运行。

### 不合规代码示例

此不合规代码示例可以干净地编译和运行，因为它抑制了原始 List.add() 方法产生的未检查警告。printOne() 方法旨在根据变量类型将值 1 以 int 或 double 形式打印。

```java
class ListAdder {
  @SuppressWarnings("unchecked")
  private static void addToList(List list, Object obj) {
    list.add(obj); // Unchecked warning
  }

  private static <T> void printOne(T type) {
    if ((!type instanceof Integer || type instanceof Double)) {
      System.out.println("Cannot print in the supplied type");
    }
  }

  List<T> list = new ArrayList<T>();
  addToList(list, 1);
  System.out.println(list.get(0));
}

public static void main(String[] args) {
  double d = 1;
  int i = 1;
  System.out.println(d);
  ListAdder.printOne(d);
  System.out.println(i);
  ListAdder.printOne(i);
}
```

但是，尽管列表已正确参数化，此方法始终打印 1 而从不打印 1.0，因为 int 值 1 始终在未进行类型检查的情况下添加到列表中。此代码生成以下输出：

```
1.0
1
1
1
```

### 合规解决方案

此合规解决方案对 addToList() 方法进行了泛化，消除了任何可能的类型违规。

```java
class ListAdder {
  private static <T> void addToList(List<T> list, T t) {
    list.add(t); // No warning generated
  }
}

private static <T> void printOne(T type) {
  if (type instanceof Integer) {
    List<Integer> list = new ArrayList<Integer>();
    addToList(list, 1);
    System.out.println(list.get(0));
  } else if (type instanceof Double) {
    List<Double> list = new ArrayList<Double>();
    // This will not compile if addToList(list, 1) is used
    addToList(list, 1.0);
    System.out.println(list.get(0));
  } else {
    System.out.println("Cannot print in the supplied type");
  }
}

public static void main(String[] args) {
  double d = 1;
  int i = 1;
  System.out.println(d);
  ListAdder.printOne(d);
  System.out.println(i);
  ListAdder.printOne(i);
}
}
```

此代码可以干净地编译并生成正确的输出：

```
1.0
1.0
1
1
```

如果方法 addToList() 是外部定义的（例如在库中或作为回调方法）且无法更改，则可以使用相同的合规方法 printOne()，但如果使用 addToList(1) 而不是 addToList(1.0)，则不会产生警告。当将泛型与非泛型代码混合时，必须格外小心以确保类型安全。

### 异常

OBJ03-EX0：类字面量中必须使用原始类型。例如，因为 List<Integer>.class 无效，所以可以使用原始类型 List.class [Bloch 2008]。

OBJ03-EX1：instanceof 运算符不能与泛型类型一起使用。在这种情况下，可以混合泛型和原始代码 [Bloch 2008]。

```java
if (o instanceof Set) { // Raw type
    Set<?> m = (Set<?>) o; // Wildcard type
    // ...
}
```

### 风险评估

混合泛型和非泛型代码可能会产生意外结果和异常情况。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| OBJ03-J | 低 | 可能 | 中等 | P4 | L3 |

### 参考文献

- [Bloch 2008] 第 23 条。新代码中不要使用原始类型
- [Bloch 2007]
- [Bloch 2005a] 谜题 88。原始交易
- [Darwin 2004] 8.3，使用泛型避免强制转换
- [JavaGenerics 2004]
- [JLS 2005] 第 5 章，转换和提升 §4.8，原始类型 §5.1.9，未检查转换
- [Langer 2008] 主题 3，应对旧版代码
- [Naftalin 2006a] 第 8 章，有效泛型
- [Naftalin 2006b] 不得体暴露原则
- [Schildt 2007] 创建受检集合

### OBJ04-J. 为可变类提供复制功能，以安全地允许将实例传递给不可信代码

可变类允许类外部的代码更改其实例或类字段。提供创建可变类副本的方法，以便可以将此类类的一次性实例传递给不可信代码。当其他类中的方法必须创建特定类实例的副本时，此功能很有用；有关更多详细信息，请参见规则 OBJ05-J 和 OBJ06-J。

可变类必须提供复制构造函数或返回实例副本的公共静态工厂方法。或者，final 类可以通过重写 java.lang.Object 的 clone() 方法来宣传其复制功能。clone() 方法仅对 final 类安全；非 final 类不得采用此方法。

可信调用者可以被信任在将对象实例传递给不可信代码之前使用提供的复制功能创建防御性副本。不可信调用者不能被信任创建此类防御性副本。因此，提供复制功能并不消除对从不可信代码接收的输入或返回给不可信代码的输出进行防御性副本的需求。

### 不合规代码示例

在此不合规代码示例中，MutableClass 使用类型为 Date 的可变字段 date。Date 类也是可变类。此示例不合规是因为 MutableClass 对象缺乏复制功能。

```java
public final class MutableClass {
    private Date date;
    public MutableClass(Date d) {
        this.date = d;
    }

    public void setDate(Date d) {
        this.date = d;
    }

    public Date getDate() {
        return date;
    }
}
```

当可信调用者将 MutableClass 的实例传递给不可信代码，并且不可信代码修改该实例（例如递增月份或更改时区）时，对象的状态可能与其先前状态不一致。即使没有不可信代码，在存在多个线程时也可能出现类似问题。

### 合规解决方案（复制构造函数）

此合规解决方案使用复制构造函数，在向其传递相同类型（或子类型）的参数时初始化 MutableClass 实例。

调用者通过使用现有的 MutableClass 实例作为参数调用复制构造函数来请求副本。

```java
public final class MutableClass { // Copy Constructor
    private final Date date;

    public MutableClass(MutableClass mc) {
        this.date = new Date(mc.getTime());
    }

    public MutableClass(Date d) {
        this.date = new Date(d.getTime()); // Make defensive copy
    }

    public Date getDate() {
        return (Date) date.clone(); // Copy and return
    }
}
```

当实例字段声明为 final 时，此方法很有用。调用者通过使用现有的 MutableClass 实例作为参数调用复制构造函数来请求副本。

### 合规解决方案（公共静态工厂方法）

此合规解决方案导出公共静态工厂方法 getInstance()，该方法创建并返回给定 MutableClass 对象实例的副本。





```
class MutableClass {
    private final Date date;
    private MutableClass(Date d) {
        // Noninstantiable and nonsubclassable
        this.date = new Date(d.getTime()); // Make defensive copy
    }

    public Date getDate() {
        return (Date) date.clone(); // Copy and return
    }

    public static MutableClass getInstance(MutableClass mc) {
        return new MutableClass(mc.getDate());
    }
}
```

当实例字段被声明为 final 时，此方法很有用。

## 合规方案（clone()）

此合规方案通过将 MutableClass 声明为 final、实现 Cloneable 接口，并提供一个执行对象深拷贝的 Object.clone() 方法，来提供所需的复制功能。

```
public final class MutableClass implements Cloneable {
    private final Date date;

    public MutableClass(Date d) {
        this.date = new Date(d.getTime());
    }

    public Date getDate() {
        return (Date) date.clone();
    }

    public void setDate(Date d) {
        this.date = (Date) d.clone();
    }

    public Object clone() throws CloneNotSupportedException {
        final MutableClass cloned = (MutableClass) super.clone();
        // manually copy mutable object
        cloned.date = (Date) date.clone();
        return cloned;
    }
}
```

请注意，clone() 方法必须手动克隆 Date 对象。当对象仅包含原始字段或引用不可变对象的字段时，此步骤通常不必要。但是，当字段包含唯一标识符或对象创建时间等数据时，clone() 方法必须为这些字段计算并分配适当的新值 [Bloch 2008]。

定义 clone() 方法的可变类必须声明为 final。这确保不可信代码无法声明覆盖 clone() 方法以创建伪实例的子类。clone() 方法应根据需要复制所有内部可变状态——在此合规示例中，即 Date 对象。

当不可信代码可以调用访问器方法并传递可变参数时，在将参数存储到任何实例字段之前，应对参数创建防御性副本。有关更多信息，请参见规则 OBJ06-J。在检索内部可变状态时，在将其返回给不可信代码之前，应对该状态创建防御性副本。有关更多信息，请参见规则 OBJ05-J。

如果不可信代码始终对从可变类接收的可变状态调用对象的 clone() 方法，并且仅在克隆副本上操作，那么防御性副本将是不必要的。不幸的是，不可信代码几乎没有动力这样做，而恶意代码则有充分动力表现不当。此合规方案为可信代码提供了一个 clone() 方法，并且还保证当访问器方法直接从不可信代码调用时，对象的状态不会被破坏。

## 合规方案（带 final 成员的 clone()）

当可变类的实例字段被声明为 final 且缺乏可访问的复制方法时，应提供一个 clone() 方法，如本合规方案所示。

```
public final class MutableClass implements Cloneable {
    private final Date date; // final field

    public MutableClass(Date d) {
        this.date = new Date(d.getTime()); // copy-in
    }

    public Date getDate() {
        return (Date) date.clone(); // copy and return
    }

    public Object clone() {
        Date d = (Date) date.clone();
        MutableClass cloned = new MutableClass(d);
        return cloned;
    }
}
```

调用者可以使用 clone() 方法获取此类可变类的实例。clone() 方法必须为 final 成员类创建一个新实例，并将原始状态复制到其中。需要新实例是因为成员类中可能没有可访问的复制方法。如果成员类将来发生演变，将新状态包含在手动复制中至关重要。最后，clone() 方法必须使用新创建的成员实例 (d) 创建并返回封装类 (MutableClass) 的新实例 [SCG 2009]。

定义 clone() 方法的可变类必须声明为 final。

## 合规方案（不可修改的 Date 包装器）

如果克隆或复制可变对象不可行或代价高昂，一种替代方案是创建一个不可修改的视图类。该类重写可变方法以抛出异常，从而保护可变类。

```
class UnmodifiableDateView extends Date {
    private Date date;

    public UnmodifiableDateView(Date date) {
        this.date = date;
    }

    public void setTime(Long date) {
        throw new UnsupportedOperationException();
    }

    // Override all other mutator methods
    // to throw UnsupportedOperationException
}

public final class MutableClass {
    private Date date;

    public MutableClass(Date d) {
        this.date = d;
    }

    public void setDate(Date d) {
        this.date = (Date) d.clone();
    }

    public UnmodifiableDateView getDate() {
        return new UnmodifiableDateView(date);
    }
}
```

## 异常

OBJ04-EX0：根据规则 OBJ07-J，敏感类不应可克隆。

## 风险评估

创建可变类而不提供复制功能，可能导致当实例传递给不可信代码时其实例数据被损坏。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| OBJ04-J | 低 | 可能 | 中等 | P6 | L2 |

## 自动检测

在一般情况下，可靠的自动检测不可行。启发式方法可能有用。

## 相关指南

- MITRE CWE：CWE-374。将可变对象传递给不可信方法
- CWE-375。将可变对象返回给不可信调用者
- Java 编程语言安全编码指南，第 3.0 版：指南 2-3。为可变类支持复制功能

## 参考文献

- [API 2006] 方法 clone()
- [Bloch 2008] 条目 39。在需要时创建防御性副本；条目 11。谨慎重写 clone
- [Security 2006]

### OBJ05-J. 在返回引用前防御性复制私有可变类成员

返回类内部可变成员的引用既会破坏封装性，又会提供损坏类内部状态的机会（无论是意外还是恶意），从而危及应用程序的安全。因此，程序不得返回内部可变类的引用。

返回可变内部状态防御性副本的引用，可确保调用者无法修改原始内部状态，尽管副本仍然是可变的。

## 不合规代码示例

此不合规代码示例显示了一个 getDate() 访问器方法，它返回私有 Date 对象的唯一实例。

```
class MutableClass {
    private Date d;

    public MutableClass() {
        d = new Date();
    }

    public Date getDate() {
        return d;
    }
}
```

不可信调用者可以操纵私有 Date 对象，因为返回引用会将内部可变组件暴露在 MutableClass 的信任边界之外。

```
public Date getDate() {
    return (Date) d.clone();
}
```

请注意，在构造函数执行期间执行防御性副本时，如果类可能被不可信代码子类化，则必须避免使用 clone() 方法。此限制防止执行恶意构建的 clone() 方法重写。有关更多详细信息，请参见规则 OBJ07-J。

具有公共 setter 方法（即旨在更改类字段的方法）的类必须遵循规则 OBJ06-J 中的相关建议。请注意，setter 方法可以（并且通常应该）在设置内部字段之前执行输入验证和清理。





### 不符合规范的代码示例（可变成员数组）

在这个不符合规范的代码示例中，getDate() 访问器方法返回一个 Date 对象数组。该方法在返回数组之前未能对数组进行防御性拷贝。因为数组包含对可变 Date 对象的引用，所以对数组的浅拷贝是不够的，因为攻击者可以修改数组中的 Date 对象。

```
class MutableClass {
    private Date[] date;

    public MutableClass() {
        date = new Date[20];
        for (int i = 0; i < date.length; i++) {
            date[i] = new Date();
        }
    }

    public Date[] getDate() {
        return date; // or return date.clone()
    }
}
```

### 符合规范的解决方案（深拷贝）

这个符合规范的解决方案对 date 数组创建一个深拷贝并返回该拷贝，从而保护 date 数组和单个 Date 对象。

```
class MutableClass {
    private Date[] date;

    public MutableClass() {
        date = new Date[20];
        for (int i = 0; i < date.length; i++) {
            date[i] = new Date();
        }
    }

    public Date[] getDate() {
        Date[] dates = new Date[date.length];
        for (int i = 0; i < date.length; i++) {
            dates[i] = (Date) date[i].clone();
        }
        return dates;
    }
}
```

### 不符合规范的代码示例（包含不可变对象的可变成员）

在这个不符合规范的代码示例中，类 ReturnRef 包含一个私有 Hashtable 实例字段。哈希表存储不可变但敏感的数据（例如，社会安全号码 [SSNs]）。getValues() 方法通过返回对哈希表的引用，让调用者访问哈希表。不可信的调用者可以使用此方法来访问哈希表；因此，哈希表条目可能被恶意添加、删除或替换。此外，多个线程可以执行这些修改，为竞争条件提供了充足的机会。

```java
class ReturnRef {
    // Internal state, may contain sensitive data
    private Hashtable<Integer,String> ht =
        new Hashtable<Integer,String>();

    private ReturnRef() {
        ht.put(1, "123-45-6666");
    }

    public Hashtable<Integer,String> getValues() {
        return ht;
    }

    public static void main(String[] args) {
        ReturnRef rr = new ReturnRef();
        // Prints sensitive data 123-45-6666
        Hashtable<Integer, String> ht1 = rr.getValues();
        // Untrusted caller can remove entries
        ht1.remove(1);
        // Now prints null, original entry is removed
        Hashtable<Integer, String> ht2 = rr.getValues();
    }
}
```

在返回对 ht 哈希表的引用时，此示例还阻碍了高效的垃圾回收。

### 符合规范的解决方案（浅拷贝）

对私有内部可变对象状态进行防御性拷贝。对于包含不可变数据的可变字段，浅拷贝就足够了。引用可变数据的字段通常需要深拷贝。

这个符合规范的解决方案创建并返回包含不可变 SSN 的哈希表的浅拷贝。因此，原始哈希表保持私有，任何试图修改它的行为都无效。

```
class ReturnRef {
  // ...
  private static Hashtable<Integer,String> getValues() {
    return (Hashtable<Integer, String>) ht.clone(); // shallow copy
  }
}

public static void main(String[] args) {
  ReturnRef rr = new ReturnRef();
  // Prints non-sensitive data
  Hashtable<Integer,String> ht1 = rr.getValues();
  // Untrusted caller can only modify copy
  ht1.remove(1);
  // Prints non-sensitive data
  Hashtable<Integer,String> ht2 = rr.getValues();
}
```

当哈希表包含对可变数据（如 Date 对象）的引用时，必须使用复制构造函数或方法也复制这些对象。有关详细信息，请参阅规则 OBJ04-J 和 OBJ06-J。

请注意，对哈希表的键进行深拷贝是不必要的：对引用的浅拷贝就足够了，因为哈希表的契约规定其键必须对 equals() 和 hashCode() 方法产生一致的结果。其 equals() 或 hashCode() 方法结果可能被修改的可变对象不适合作为键。

### 异常

OBJ05-EX0：当方法只使用对象的不可修改视图被调用时，该方法可以自由使用该不可修改视图而无需进行防御性拷贝。此决定应在 API 设计早期做出。请注意，此类方法的新调用者也必须仅公开不可修改视图。

### 风险评估

返回对内部对象状态（可变或不可变）的引用可能会使应用程序易受信息泄露和其对象状态损坏的影响，从而违反类不变量。在某些情况下，控制流也可能受到影响。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| OBJ05-J | 高 | 可能 | 中等 | P12 | L1 |

### 自动化检测

可靠的自动化检测不可行；启发式检查可能有用。

### 相关漏洞

Pugh [Pugh 2009] 引用了 Findbugs 静态分析工具在 JDK 1.7 早期测试版中发现的一个漏洞，其中 sun.security.x509.InvalidityDateExtension 类通过公共访问器返回了一个 Date 实例，而未创建防御性拷贝。

### 相关指南

| CERT C++ 安全编码标准 | OOP35-CPP. 不要返回对私有数据的引用。 |
| MITRE CWE | CWE-375. 向不可信调用者返回可变对象 |

### 参考文献

- [API 2006] 方法 clone()
- [Bloch 2008] 条目 39。在需要时进行防御性拷贝
- [Goetz 2006a] 3.2，发布与逸出：允许内部可变状态逸出
- [Gong 2003] 9.4，私有对象状态与对象不可变性
- [Haggar 2000] 实用 Java 最佳实践 64。在传递或接收对可变对象的对象引用时，对不可变对象使用 clone
- [Security 2006]

### OBJ06-J. 对可变输入和可变内部组件进行防御性拷贝

可变输入的特征是其值可能会变化；也就是说，多次访问可能会看到不同的值。这一特征使得潜在的攻击能够利用竞争条件。例如，当字段包含一个通过验证和安全检查的值，但在使用前发生变化时，可能会导致时间检查-时间使用（TOCTOU）漏洞。

返回对象内部可变组件的引用会给攻击者提供损坏对象状态的机会。因此，访问器方法必须返回内部可变对象的防御性拷贝（有关更多信息，请参见规则 OBJ05-J）。

### 不符合规范的代码示例

这个不符合规范的代码示例包含一个 TOCTOU 漏洞。因为 cookie 是可变输入，攻击者可以在初始检查（hasExpired() 调用）和实际使用（doLogic() 调用）之间导致其过期。

```
public final class MutableDemo {
    // java.net.HttpCookie is mutable
    public void useMutableInput(HttpCookie cookie) {
        if (cookie == null) {
            throw new NullPointerException();
        }

        // Check whether cookie has expired
        if (cookie.hasExpired()) {
            // Cookie is no longer valid,
            // handle condition by throwing an exception
        }

        // Cookie may have expired since time of check
        doLogic(cookie);
    }
}
```

### 符合规范的解决方案

这个符合规范的解决方案通过复制可变输入并对副本执行所有操作来避免 TOCTOU 漏洞。因此，攻击者对可变输入的更改无法影响副本。可接受的技术包括使用复制构造函数或实现 java.lang.Cloneable 接口并声明公共 clone 方法（对于未声明为 final 的类）。在 HttpCookie 等情况下，其中可变类声明为 final——即，它无法提供可访问的复制方法——在调用者中手动复制对象状态。有关更多信息，请参见规则 OBJ04-J。请注意，任何输入验证都必须在副本上执行，而不是在原始对象上执行。

```
public final class MutableDemo {
    // java.net.HttpCookie is mutable
    public void useMutableInput(HttpCookie cookie) {
        if (cookie == null) {
            throw new NullPointerException();
        }

        // Create copy
        cookie = (HttpCookie)cookie.clone();

        // Check whether cookie has expired
        if (cookie.hasExpired()) {
            // Cookie is no longer valid,
```



```
// handle condition by throwing an exception
}
doLogic(cookie);
}
}
```

### 合规解决方案

某些拷贝构造函数和 clone() 方法会对原始实例执行浅拷贝。例如，对数组调用 clone() 会创建一个数组实例，其元素与原始实例的值相同。这种浅拷贝对于原始类型数组是足够的，但当元素是可变对象的引用（例如 cookie 数组）时，无法防止 TOCTOU 漏洞。此类情况需要深拷贝，同时也复制被引用的对象。

此合规解决方案演示了浅拷贝（用于 int 数组）和深拷贝（用于 cookie 数组）的正确用法。

```
public void deepCopy(int[] ints, HttpCookie[] cookies) {
    if (ints == null || cookies == null) {
        throw new NullPointerException();
    }

    // Shallow copy
    int[] intsCopy = ints.clone();

    // Deep copy
    HttpCookie[] cookiesCopy = new HttpCookie[cookies.length];
    for (int i = 0; i < cookies.length; i++) {
        // Manually create copy of each element in array
        cookiesCopy[i] = (HttpCookie)cookies[i].clone();
    }

    doLogic(intsCopy, cookiesCopy);
}
```

### 不合规代码示例

当可变输入的类为非 final 类或为接口时，攻击者可以编写一个子类，恶意重写父类的 clone() 方法。攻击者的 clone() 方法随后可以破坏防御性拷贝。此不合规代码示例演示了这一弱点。

```
// java.util.Collection is an interface
public void copyInterfaceInput(Collection<String> collection) {
    doLogic(collection.clone());
}
```

### 合规解决方案

此合规解决方案通过创建非 final 可变输入的新实例来防止潜在的恶意重写，使用预期的类而不是潜在恶意参数的类。新创建的实例可以转发给任何能够修改它的代码。

```
public void copyInterfaceInput(Collection<String> collection) {
    // Convert input to trusted implementation
    collection = new ArrayList<>(collection);
    doLogic(collection);
}
```

某些对象看起来是不可变的，因为它们没有修改器方法。例如，java.lang.CharSequence 接口描述了一个不可变的字符序列。但是请注意，CharSequence 类型的变量是对实现 CharSequence 接口的某个其他类的底层对象的引用；该其他类可能是可变的。当底层对象发生变化时，CharSequence 也会随之变化。本质上，CharSequence 接口省略了允许通过该接口对对象进行变更的方法，但缺乏真正不可变性的任何保证。此类对象在使用前仍必须进行防御性拷贝。对于 CharSequence 接口的情况，一种允许的方法是使用 toString() 方法获取字符的不可变副本。可变字段不应存储在静态变量中。当没有其他选择时，应创建字段的防御性副本，以避免将其暴露给不可信代码。

### 风险评估

未能创建可变输入的副本可能导致 TOCTOU 漏洞，或将内部可变组件暴露给不可信代码。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| OBJ06-J | 中等 | 可能 | 高 | P4 | L3 |

### 相关指南

Java 编程语言安全编码指南，第 3.0 版，指南 2-2。创建可变输出的副本

## 参考文献

- [Bloch 2008] 第 39 条。在需要时进行防御性拷贝
- [Pugh 2009] 返回对内部可变状态的引用

### OBJ07-J. 包含敏感数据的类不应允许自身被复制

包含私有、机密或其他敏感数据的类最好不要被复制。如果一个类不打算被复制，那么不定义复制机制（例如拷贝构造函数）不足以防止复制。

Java 的对象克隆机制允许攻击者通过复制现有对象的内存映射（而不是执行类的构造函数）来制造类的新实例。这通常是创建新对象不可接受的方式。攻击者可以滥用 clone 功能来制造单例类的多个实例，通过子类化和克隆子类来创建线程安全问题，绕过构造函数中的安全检查，并违反关键数据的不变量。

在构造函数中具有安全检查的类必须警惕终结化攻击，如规则 OBJ11-J 所述。

不敏感但维护其他不变量的类必须意识到恶意子类访问或操纵其数据并可能使其不变量失效的可能性。有关更多信息，请参见规则 OBJ04-J。

### 不合规代码示例

此不合规代码示例定义了类 SensitiveClass，该类包含一个用于保存文件名的字符数组，以及一个初始化为 false 的布尔共享变量。此数据不打算被复制；因此，SensitiveClass 缺少拷贝构造函数。

```
class SensitiveClass {
  private char[] filename;
  private Boolean shared = false;

  SensitiveClass(String filename) {
    this.filename = filename.toCharArray();
  }

  final void replace() {
    if (shared) {
      for(int i = 0; i < filename.length; i++) {
        filename[i] = 'x';
      }
    }
  }
}
```

```
final String get() {
    if (shared) {
        shared = true;
        return String.valueOf(filename);
    } else {
        throw new IllegalStateException("Failed to get instance");
    }
}

final void printFilename() {
    System.out.println(String.valueOf(filename));
}
}
```

当客户端通过调用 get() 方法请求 String 实例时，shared 标志会被设置。为了保持数组与返回的 String 对象的一致性，随后禁止修改数组的操作。因此，当标志被设置时，旨在将数组所有元素替换为 x 的 replace() 方法无法正常执行。即使 SensitiveClass 未实现 Cloneable 接口，Java 的克隆功能也提供了一种绕过此限制的方式。

以下不合规代码示例中的恶意类可以利用此类，该类子类化非 final 的 SensitiveClass 并提供公共 clone() 方法。

```
class MaliciousSubclass extends SensitiveClass implements Cloneable {
    protected MaliciousSubclass(String filename) {
        super(filename);
    }
}

@Override public MaliciousSubclass clone() {
    // Well-behaved clone() method
    MaliciousSubclass s = null;
    try {
        s = (MaliciousSubclass) super.clone();
    } catch (Exception e) {
        System.out.println("not cloneable");
    }
    return s;
}

public static void main(String[] args) {
    MaliciousSubclass ms1 = new MaliciousSubclass("file.txt");
}
```

```
MaliciousSubclass ms2 = ms1.clone(); // Creates a copy
String s = ms1.get(); // Returns filename
System.out.println(s); // Filename is "file.txt"
ms2.replace(); // Replaces all characters with 'x'
// Both ms1.get() and ms2.get() will subsequently
// return filename = "xxxxxxxx"
ms1.printFilename(); // Filename becomes 'xxxxxxxx'
ms2.printFilename(); // Filename becomes 'xxxxxxxx'
}
```

恶意类创建实例 ms1，并通过克隆第一个实例生成第二个实例 ms2。然后通过在第一个实例上调用 get() 方法共享一个新文件名。此时，shared 标志被设置为 true。由于第二个实例 ms2 的 shared 标志未设置为 true，因此可以使用 replace() 方法修改第一个实例 ms1。这使任何安全努力付诸东流，并严重违反了类的不变量。

### 合规解决方案（最终类）

防止恶意子类的最简单方法是将 SensitiveClass 声明为 final。

```
final class SensitiveClass {
// ...
}
```

### 合规解决方案（最终 clone()）

敏感类既不应实现 Cloneable 接口，也不应提供拷贝构造函数。扩展实现 Cloneable 的超类（因此可被克隆）的敏感类必须提供一个抛出 CloneNotSupportedException 的 clone() 方法。客户端代码必须捕获并处理此异常。不实现 Cloneable 的敏感类也必须遵循此建议，因为它从 Object 继承了 clone() 方法。该类可以通过定义一个始终失败的 final clone() 方法来防止子类变得可克隆。

```
class SensitiveClass {
// ...
public final SensitiveClass clone()
throws CloneNotSupportedException {
throw new CloneNotSupportedException();
}
}
```





这个类无法防止恶意子类，但确实保护了 SensitiveClass 中的数据。其方法通过声明为 final 来受到保护。有关处理恶意子类的更多信息，请参见规则 OBJ04-J。

### 风险评估

未能将敏感类设置为不可复制，可能会允许违反类不变量，并为恶意子类提供利用代码创建新对象实例的机会，即使存在默认安全管理器（在没有自定义安全检查的情况下）。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| OBJ07-J | medium | probable | medium | P8 | L2 |

### 参考文献

- [McGraw 1998] 开发更安全 Java 代码的十二条规则
- [MITRE 2009] CWE-498. 包含敏感信息的可克隆类；CWE-491. 没有 final 的公共 cloneable() 方法（又称“对象劫持”）
- [Wheeler 2003] 10.6. Java

### OBJ08-J. 不要从嵌套类中暴露外部类的私有成员

嵌套类是指其声明出现在另一个类或接口体内的任何类。[JLS 2005]。除非语义被充分理解，否则使用嵌套类容易出错。一种常见的观念是，只有嵌套类可以访问外部类的内容。不仅嵌套类可以访问外部类的私有字段，当嵌套类被声明为 public 或包含公共方法或构造函数时，包中的任何其他类也可以访问相同的字段。因此，嵌套类不得将外部类的私有成员暴露给外部类或包。

> 根据 Java 语言规范，§8.3，“字段声明” [JLS 2005]：

请注意，超类的私有字段可能对子类可访问（例如，如果两个类都是同一个类的成员）。尽管如此，私有字段永远不会被子类继承。

### 不合规代码示例

此不合规代码示例通过内部类的 getPoint() 方法暴露了私有 (x, y) 坐标。因此，属于同一包的 AnotherClass 类也可以访问这些坐标。

```
class Coordinates {
    private int x;
    private int y;

    public class Point {
        public void getPoint() {
            System.out.println("(" + x + "," + y + ")");
        }
    }
}

class AnotherClass {
    public static void main(String[] args) {
        Coordinates c = new Coordinates();
        Coordinates.Point p = c.new Point();
        p.getPoint();
    }
}
```

### 合规解决方案

使用 private 访问修饰符来隐藏内部类及其包含的所有方法和构造函数。

```
class Coordinates {
    private int x;
    private int y;

    private class Point {
        private void getPoint() {
            System.out.println("(" + x + "," + y + ")");
        }
    }
}

class AnotherClass {
    public static void main(String[] args) {
        Coordinates c = new Coordinates();
        Coordinates.Point p = c.new Point(); // fails to compile
        p.getPoint();
    }
}
```

现在编译 AnotherClass 会导致编译错误，因为该类尝试访问私有嵌套类。

### 风险评估

当存在内部类时，Java 语言系统会削弱外部类私有成员的可访问性，这可能导致信息泄露。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| OBJ08-J | medium | probable | medium | P8 | L2 |

### 自动检测

自动检测定义非私有成员和构造函数并从外部类泄露私有数据的非私有内部类是简单直接的。

### 相关指南

- MITRE CWE CWE-492. 使用包含敏感数据的内部类

### 参考文献

- [JLS 2005] §8.1.3，内部类和封闭实例
- §8.3，字段声明
- [Long 2005] §2.3，内部类
- [McGraw 1999] 《保障 Java 安全：移动代码的业务实践》

### OBJ09-J. 比较类而不是类名

在 JVM 中，“如果两个类由同一个类加载器加载，并且具有相同的完全限定名，则它们是同一个类（因此也是同一个类型）” [JVMSpec 1999]。名称相同但包名不同的两个类是不同的，由不同类加载器加载的具有相同完全限定名的两个类也是不同的。

可能需要检查给定对象是否具有特定的类类型，或者两个对象是否具有相同的类类型，例如在实现 equals() 方法时。如果比较执行不正确，代码可能会假设两个对象属于同一个类，而实际上并非如此。因此，不得比较类名。

取决于不安全代码执行的功能，它可能容易受到混合匹配攻击。攻击者可以提供与目标类具有相同完全限定名的恶意类。如果仅基于类名比较来授予对受保护资源的访问权限，则非特权类可能会获得不当的资源访问权限。

相反，假设源自同一代码库的两个类是相同的也是容易出错的。虽然这一假设在桌面应用程序中通常被观察为正确，但在 J2EE servlet 容器中通常并非如此。容器可以在运行时使用不同的类加载器实例来部署和回调应用程序，而无需重新启动 JVM。在这种情况下，类源自同一代码库的两个对象在 JVM 中可能看起来是两个不同的类。还请注意，比较源自同一代码库的对象时，equals() 方法可能不会返回 true。

### 不合规代码示例

此不合规代码示例将对象 auth 的类名与字符串 "com.application.auth.DefaultAuthenticationHandler" 进行比较，并根据比较结果进行分支。

```
// Determine whether object auth has required/expected class object
if (auth.getClass().getName().equals(
    "com.application.auth.DefaultAuthenticationHandler")) {
    // ...
}
```

比较完全限定类名是不够的，因为不同的类加载器可以将具有相同完全限定名的不同类加载到单个 JVM 中。

### 合规解决方案

此合规解决方案将对象 auth 的类对象与当前类加载器加载的类对象进行比较，而不是仅比较类名。

```
// Determine whether object auth has required/expected class name
if (auth.getClass() == this.getClass().getClassLoader().loadClass(
    "com.application.auth.DefaultAuthenticationHandler")) {
    // ...
}
```

loadClass() 调用返回当前命名空间（由类名和定义类加载器组成）中指定名称的类，并且比较正确地在两个类对象上执行。

### 不合规代码示例

此不合规代码示例使用 equals() 方法比较 x 和 y 的类对象名称。同样，如果 x 和 y 来自不同的类加载器，则它们可能是名称相同的不同类。

```
// Determine whether objects x and y have the same class name
if (x.getClass().getName().equals(y.getClass().getName())) {
  // Objects have the same class
}
```

### 合规解决方案

此合规解决方案正确地比较了两个对象的类。

```
// Determine whether objects x and y have the same class
if (x.getClass() == y.getClass()) {
  // Objects have the same class
}
```

### 风险评估

仅使用名称比较类可能允许恶意类绕过安全检查并获得对受保护资源的访问权限。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| OBJ09-J | high | unlikely | low | P9 | L2 |

### 相关指南

- MITRE CWE CWE-486. 按名称比较类

### 参考文献

- [Christudas 2005] Java 类加载器内部机制
- [JVMSpec 1999] §2.8.1，类名
- [McGraw 1998] 开发更安全 Java 代码的十二条规则
- [Wheeler 2003] Linux 和 UNIX 的 Java 安全编程 HOW TO





### OBJ10-J. 不要使用公共静态非最终变量

客户端代码可以轻松访问公共静态字段。对这些变量的读取和写入均不会由安全管理器检查。此外，在将新值存储到这些字段之前，无法以编程方式对其进行验证。

在存在多个线程时，非最终公共静态字段可能以不一致的方式被修改。有关示例，请参见规则 TSM01-J。

不当使用公共静态字段还可能导致类型安全问题。例如，当变量定义为更通用的类型（如 java.lang.Object）时，不可信代码可以提供带有恶意方法的意外子类型 [Gong 2003]。因此，类不得包含非最终公共静态字段。

### 不符合规范的代码示例

此不符合规范的代码示例摘自 JDK v1.4.2 [FT 2008]。它声明了一个包含公共静态字段的函数表。

```
package org.apache.xpath.compiler;
public class FunctionTable {
    public static Functor m_functions;
}
```

攻击者可以按以下方式替换函数表：

```
FunctionTable.m_functions = new_table;
```

替换函数表会使攻击者能够访问 XPathContext，XPathContext 用于设置评估 XPath 表达式的参考节点。操纵 XPathContext 可能导致 XML 字段以不一致的方式被修改，从而产生意外行为。此外，由于静态变量在 Java 运行时环境（JRE）中是全局的，它们可以用作不同应用程序域之间的隐蔽通信通道（例如，通过不同类加载器加载的代码）。

此漏洞已在 JDK v1.4.2_05 中修复。

### 符合规范的解决方案

此符合规范的解决方案将 FuncLoader 静态字段声明为 final 并将其视为常量。

```
public static final Functor m_functions;
// Initialize m_functions in a constructor
```

声明为 static 和 final 的字段也适用于多线程场景。（请参见规则 TSM03-J。）但是，请记住，仅将修饰符更改为 final 可能无法防止攻击在初始化之前间接从静态 final 变量中检索错误值。（有关更多信息，请参见规则 DCL00-J。）此外，如果引用对象本身是可变的，则其各个成员也可能被更改。还可以使用包装器方法来检索 m_functions 的值，从而允许将 m_functions 声明为 private。有关更多信息，请参见规则 OBJ01-J。

### 不符合规范的代码示例（serialVersionUID）

此不符合规范的代码示例在专为序列化设计的类中使用了公共静态非最终 serialVersionUID 字段。

```
class DataSerializer implements Serializable {
    public static long serialVersionUID = 1973473122623778747L;
    // ...
}
```

### 符合规范的解决方案

此符合规范的解决方案将 serialVersionUID 字段声明为 final 和 private。

```
class DataSerializer implements Serializable {
    private static final long serialVersionUID = 1973473122623778747L;
}
```

序列化机制在内部使用 serialVersionUID 字段，因此不需要可访问的包装器方法。

### 风险评估

对公共静态变量的未经授权的修改可能导致意外行为和违反类不变量。此外，当类加载器位于同一委托链中时，静态变量可能对不同类加载器加载的代码可见，因此此类变量可用作不同应用程序域之间的隐蔽通信通道。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| OBJ10-J | 中等 | 可能 | 中等 | P8 | L2 |

### 相关指南

MITRE CWE
CWE-493. 缺少 final 修饰符的关键公共变量
CWE-500. 未标记 final 的公共静态字段

Java 编程语言安全编码指南，第 3.0 版
指南 3-1. 将公共静态字段视为常量

### 参考文献

- [FT 2008] 函数表，类 Function Table
- [Gong 2003] 9.3，静态字段
- [Nisewanger 2007] 反模式 5，滥用公共静态变量
- [Sterbenz 2006] 反模式 5，滥用公共静态变量

### OBJ11-J. 谨慎允许构造函数抛出异常

如果构造函数已开始构建对象但尚未完成，则该对象为部分初始化。只要对象未完全初始化，就必须对其他类隐藏它。

其他类可能从并发运行的线程中访问部分初始化的对象。此规则是规则 TSM01-J 的特定实例，但仅关注单线程程序。多线程程序也必须遵守规则 TSM03-J。

某些变量用法需要失败原子性。当变量构成不同对象的聚合时，通常会出现此要求，例如，规则 OBJ02-J 中描述的基于组合和转发的方法。在缺乏失败原子性的情况下，对象可能因部分初始化而处于不一致状态。

处理部分初始化对象问题有三种常见方法：

- 构造函数中的异常。一种方法是在对象的构造函数中抛出异常。不幸的是，攻击者可以恶意获取此类对象的实例。例如，使用 finalizer 构造的攻击允许攻击者在类方法受安全管理器保护的情况下，在类中调用任意方法。

- 最终字段。将初始化为对象的变量声明为 final 可防止对象部分初始化。当变量的对象可能未完全初始化时，编译器会生成警告。这也保证了多线程代码中的初始化安全性。根据 Java 语言规范，§17.5，“最终字段语义” [JLS 2005]，“当构造函数完成时，对象被视为完全初始化。只有在对象完全初始化后才能看到对象引用的线程，保证能够看到该对象最终字段的正确初始化值。”换句话说，当一个线程中执行的构造函数将最终字段初始化为已知安全值时，其他线程无法看到该对象的任何预初始化值。

- 初始化标志。此方法允许未初始化或部分初始化的对象以已知失败状态存在；此类对象通常称为僵尸对象。此解决方案容易出错，因为访问此类类时必须先检查对象是否已正确初始化。下表总结了这三种方法。

| 解决方案 | 未初始化的值 | 部分初始化的对象 |
| :--- | :--- | :--- |
| 构造函数中的异常 | 防止 | 不防止 |
| 最终字段 | 防止 | 防止 |
| 初始化标志 | 检测 | 检测 |

### 不符合规范的代码示例（Finalizer 攻击）

此不符合规范的代码示例基于 Kabutz [Kabutz 2001] 的示例，定义了 BankOperations 类的构造函数，使其使用 performSSNVerification() 方法执行 SSN 验证。performSSNVerification() 方法的实现假设攻击者不知道正确的 SSN，并简单地返回 false。

```
public class BankOperations {
    public BankOperations() {
        if (!performSSNVerification()) {
            throw new SecurityException("Access Denied!");
        }
    }

    private boolean performSSNVerification() {
        // return false;
        // Returns true if data entered is valid, else false.
        // Assume that the attacker always enters an invalid SSN.
    }
}
```

```
public void greet() {
    System.out.println(
        "Welcome user! You may now use all the features.");
    }
}

public class Storage {
    private static BankOperations bop;

    public static void store(BankOperations bo) {
        // Only store if it is initialized
        if (bop == null) {
            if (bo == null) {
                System.out.println("Invalid object!");
                System.exit(1);
            }
            bop = bo;
        }
    }
}

public class UserApp {
    public static void main(String[] args) {
        BankOperations bo;
        try {
            bo = new BankOperations();
        } catch (SecurityException ex) { bo = null; }

        Storage.store(bo);
        System.out.println("Proceed with normal logic");
    }
}
```

当 SSN 验证失败时，构造函数会抛出 SecurityException。UserApp 类适当地捕获此异常并显示“拒绝访问”消息。但是，这些预防措施无法防止恶意程序调用部分初始化类 BankOperations 的方法。

攻击的目标是捕获 BankOperations 类部分初始化对象的引用。如果恶意子类捕获 BankOperations 构造函数抛出的 SecurityException，则无法进一步利用易受攻击的代码，因为新对象实例已超出作用域。相反，攻击者可以通过扩展 BankOperations 类并重写 finalize() 方法来利用此代码。这故意违反了规则 MET12-J。





当构造函数抛出异常时，垃圾回收器会等待获取对象引用。但是，对象在 _之后_ 才能被垃圾回收，此时 finalizer 已经完成执行。攻击者的 finalizer 通过使用 this 关键字获取并存储引用。因此，攻击者可以利用被盗的实例引用恶意调用基类上的任何实例方法。此攻击甚至可以绕过安全管理器的检查。

```
public class Interceptor extends BankOperations {
    private static Interceptor stealInstance = null;

    public static Interceptor get() {
        try {
            new Interceptor();
        } catch (Exception ex) {/* ignore exception */}
        try {
            synchronized (Interceptor.class) {
                while (stealInstance == null) {
                    System.gc();
                    Interceptor.class.wait(10);
                }
            }
        } catch (InterruptedException ex) { return null; }
        return stealInstance;
    }

    public void finalize() {
        synchronized (Interceptor.class) {
            stealInstance = this;
            Interceptor.class.notify();
        }
        System.out.println("Stole the instance in finalize of " + this);
    }
}
```

```
public class AttackerApp { // Invoke class and gain access
    public static void main(String[] args) {
        Interceptor i = Interceptor.get(); // stolen instance

        // Can store the stolen object even though this should have printed
        // "Invalid Object!"
        Storage.store(i);

        // Now invoke any instance method of BankOperations class
        i.greet();
    }
    UserApp.main(args); // Invoke the original UserApp
}
```

遵守规则 ERR00-J 和 ERR03-J 可以帮助确保在 catch 块中适当初始化字段。显式将变量初始化为 null 的开发人员更有可能记录此行为，以便其他程序员或客户在需要的地方包含适当的 null 引用检查。此外，这保证了多线程场景中的初始化安全。

## 合规解决方案（Final）

```
public final class BankOperations {
// ...
}
```

## 合规解决方案（Final finalize()）

```
public class BankOperations {
public final void finalize() {
// do nothing
}
}
```

此解决方案在例外 MET12-EX1 下是允许的，该例外允许类使用空的 final finalizer 来防止 finalizer 攻击。

## 合规解决方案（Java SE 6，公共和私有构造函数）

此合规解决方案适用于 Java SE 6 及更高版本，在该版本中，如果在 java.lang.Object 构造函数退出之前抛出异常，则会阻止 finalizer 执行 [SCG 2009]。

在公共构造函数中，方法调用 performSSNVerification() 的结果作为参数传递给私有构造函数。此外，如果安全检查失败，performSSNVerification() 方法会抛出异常，而不是返回 false。

```
public class BankOperations {
public BankOperations() {
this(performSSNVerification());
}

private BankOperations(boolean secure) {
// secure is always true
// constructor without any security checks
}

private static boolean performSSNVerification() {
// Returns true if data entered is valid, else throws
// a SecurityException
// Assume that the attacker just enters invalid SSN;
// so this method always throws the exception
throw new SecurityException("Access Denied!");
}

// ... remainder of BankOperations class definition
}
```

任何构造函数中的第一条语句必须是对超类构造函数或同一类中另一个构造函数的调用。如果公共构造函数中未提供构造函数调用，则会执行超类的默认构造函数。不幸的是，如果超类构造函数在安全检查之前退出，这可能允许添加并执行 finalizer。

## 合规解决方案（初始化标志）

与抛出异常不同，此合规解决方案使用初始化标志来指示对象是否成功构造。该标志初始化为 false，并在构造函数成功完成时设置为 true。

```
class BankOperations {
private volatile boolean initialized = false;

public BankOperations() {
if (!performSSNVerification()) {
throw new SecurityException("Access Denied!");
}
this.initialized = true; // object construction successful
}

private boolean performSSNVerification() {
    return false;
}

public void greet() {
    if (this.initialized) {
        throw new SecurityException("Access Denied!");
    }

    System.out.println(
        "Welcome user! You may now use all the features.");
}
}
```

如果对象未完全构造，初始化标志将防止任何尝试访问对象方法的行为。因为每个方法都必须检查初始化标志以检测部分构造的对象，因此此解决方案会对程序造成速度惩罚。它也更难以维护，因为维护人员很容易添加一个未检查初始化标志的方法。

根据 Charlie Lai [Lai 2008]：

如果对象仅部分初始化，其内部字段可能包含安全的默认值，例如 null。即使在不受信任的环境中，这样的对象对攻击者也不太可能有用。如果开发人员认为部分初始化的对象状态是安全的，那么开发人员就不必用标志污染类。只有在这样的状态不安全，或者类中的可访问方法在不引用任何内部字段的情况下执行敏感操作时，才需要标志。

## 不合规代码示例（静态变量）

此不合规代码示例使用非 final 静态变量。即使使用了静态初始化器，Java 语言规范也不强制要求完全初始化和安全发布。请注意，在初始化期间发生异常时，变量可能会被错误地初始化。

```
class Trade {
    private static Stock s;
    static {
        try {
            s = new Stock();
        } catch (IOException e) {
            /* does not initialize s to a safe state */
        }
    }
// ...
}
```

## 合规解决方案（Final 静态变量）

此合规解决方案通过将 Stock 字段声明为 final 来保证安全发布。

```
private static final Stock s;
```

然而，与之前的合规解决方案不同，这种方法允许可能为 null 的值，但保证非 null 值引用完全初始化的对象。

## 风险评估

允许访问部分初始化的对象可能会为攻击者提供在对象终结化之前或期间复活对象的机会；因此，攻击者可以绕过安全检查。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|------|--------|--------|----------|--------|------|
| OBJ11-J | 高 | 可能 | 中等 | P12 | L1 |

### 自动化检测

此规则的自动化检测在一般情况下不可行。一些构造函数可能抛出异常的非 final 类的实例可能相对容易诊断。

### 相关漏洞

漏洞 CVE-2008-5339 描述了 Java 中的一组漏洞。在其中一个漏洞中，小程序导致对象使用 ObjectInputStream.readObject() 进行反序列化，但输入由攻击者控制。实际读取的对象是 ClassLoader 的可序列化子类，并且它有一个 readObject() 方法，该方法将对象实例存储到静态变量中；因此，对象在反序列化后存活。结果，小程序通过绕过小程序中对此的限制来构造 ClassLoader 对象，而 ClassLoader 允许它构造不受小程序安全限制约束的类。此漏洞在规则 SER08-J 中有详细描述。





## 相关指南

Java 编程语言安全编码指南，第 3.0 版

- 指南 1-2. 限制类和方法的可扩展性

- 指南 4-3. 防御非最终类的部分初始化实例

## 参考书目

- [API 2006]

- finalize()

- [Darwin 2004]

- §9.5, finalize() 方法

- [Flanagan 2005]

- §3.3, 销毁和终结对象

- [JLS 2005]

- §12.6, 类实例的终结

- §8.3.1, 字段修饰符

- §17.5, 最终字段语义

- [Kabutz 2001]

- 问题 032. 异常构造函数—复活死对象

- [Lai 2008]

- Java 不安全性：解释可能危及代码的微妙之处

本页故意留空

## 第 7 章

### 方法 (MET)

#### 规则

| 规则 | 页码 |
| :--- | :--- |
| MET00-J. 验证方法参数 | 210 |
| MET01-J. 切勿使用断言验证方法参数 | 213 |
| MET02-J. 不要使用已弃用或过时的类或方法 | 215 |
| MET03-J. 执行安全检查的方法必须声明为 private 或 final | 217 |
| MET04-J. 不要增加被覆盖或隐藏方法的可访问性 | 218 |
| MET05-J. 确保构造函数不调用可覆盖的方法 | 220 |
| MET06-J. 不要在 <clinit>() 中调用可覆盖的方法 | 223 |
| MET07-J. 永远不要声明隐藏超类或超接口中声明方法的类方法 | 226 |
| MET08-J. 确保相等的对象是可相等的 | 229 |
| MET09-J. 定义 equals() 方法的类也必须定义 hashCode() 方法 | 238 |
| MET10-J. 实现 compareTo() 方法时遵循通用协定 | 241 |
| MET11-J. 确保比较操作中使用的键是不可变的 | 243 |
| MET12-J. 不要使用终结器 | 248 |

#### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET00-J | 高 | 可能 | 高 | P9 | L2 |
| MET01-J | 中等 | 可能 | 中等 | P8 | L2 |
| MET02-J | 高 | 可能 | 中等 | P18 | L1 |
| MET03-J | 中等 | 可能 | 中等 | P8 | L2 |
| MET04-J | 中等 | 可能 | 中等 | P8 | L2 |
| MET05-J | 中等 | 可能 | 中等 | P8 | L2 |
| MET06-J | 中等 | 可能 | 低 | P12 | L1 |
| MET07-J | 低 | 不太可能 | 中等 | P2 | L3 |
| MET08-J | 低 | 不太可能 | 中等 | P2 | L3 |
| MET09-J | 低 | 不太可能 | 高 | P1 | L3 |
| MET10-J | 中等 | 不太可能 | 中等 | P4 | L3 |
| MET11-J | 低 | 可能 | 高 | P2 | L3 |
| MET12-J | 中等 | 可能 | 中等 | P8 | L2 |

## MET00-J. 验证方法参数

验证方法参数，以确保它们在方法预期设计的范围内。此做法可确保对方法参数的操作产生有效结果。未能验证方法参数可能导致计算错误、运行时异常、违反类不变量以及对象状态不一致。

调用者和被调用者对参数进行冗余测试是一种防御性编程风格，在编程社区中大多不被推荐，部分原因是出于性能考虑。相反，通常的做法是仅在每个接口的一侧进行验证。

调用者对参数的验证可以产生更快的代码，因为调用者可能知道阻止无效值被传递的不变量。相反，被调用者对参数的验证将验证代码封装在单个位置，减少代码大小，并提高验证检查一致且正确执行的可能性。

跨越信任边界接收参数的方法必须出于安全和保密原因对其参数执行被调用者验证。这适用于库的所有 public 方法，例如。其他方法，包括 private 方法，应验证那些未受信任且未验证的参数，当这些参数可能通过其参数从 public 方法传播时。

当需要防御性拷贝时，请在参数验证 *之前* 制作防御性拷贝，并验证拷贝而不是原始参数。有关更多信息，请参见规则 SER06-J。

#### 不符合规范的代码示例

在此不符合规范的代码示例中，setState() 和 useState() 未能验证其参数。恶意调用者可以向库传递无效状态，从而损坏库并暴露漏洞。

```
private Object myState = null;

// Sets some internal state in the library
void setState(Object state) {
  myState = state;
}

// Performs some action using the file passed earlier
void useState() {
  // Perform some action here
}
```

当内部状态包含或引用敏感或系统关键数据时，此类漏洞尤其严重。

#### 符合规范的解决方案

此符合规范的解决方案既验证方法参数，又在使用前验证内部状态。这有助于促进程序执行的一致性并减少漏洞的潜在可能性。

```
private Object myState = null;

// Sets some internal state in the library
void setState(Object state) {
  if (state == null) {
    } // Handle null state
  }

  // Defensive copy here when state is mutable
  if (isInvalidState(state)) {
    } // Handle invalid state
  }
  myState = state;
}
// Performs some action using the state passed earlier
void useState() {
if (myState == null) {
// Handle no state (e.g. null) condition
}
... }
```

#### 异常

MET00-EX0: 当方法的声明协定要求 _调用者_ 必须验证传递给方法的参数时，可以省略方法内部的参数验证。在这种情况下，调用者必须对该方法的所有调用执行验证。

MET00-EX1: 对于其类型足以约束参数状态的参数，可以省略参数验证。此约束应在代码中明确记录。

这可能包括其值（由其类型允许）不一定有效但仍由方法正确处理的参数。在以下代码中，参数 x 和 y 未被验证，尽管它们的乘积可能不是有效的 int。该代码是安全的，因为它充分处理了 x 和 y 的所有 int 值。

```
public int product(int x, int y) {
long result = (long) x * y;
if (result < Integer.MIN_VALUE || result > Integer.MAX_VALUE) {
// handle error
}
return (int) result;
}
```

MET00-EX2: 对所有方法的所有参数进行完整验证可能会引入超过其价值的额外成本和复杂性，除非是最关键的代码。在这种情况下，请考虑在 API 边界处进行参数验证，尤其是那些可能涉及与不可信代码交互的边界。

#### 风险评估

未能验证方法参数可能导致计算不一致、运行时异常和控制流漏洞。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET00-J | 高 | 可能 | 高 | P9 | L2 |

#### 相关指南

ISO/IEC TR 24772:2010 向库函数传递参数 [TRJ]

#### 参考书目

[Bloch 2008] 第 38 条。检查参数的有效性

## MET01-J. 切勿使用断言验证方法参数

切勿使用断言验证 public 方法的参数。根据 Java 语言规范，§14.10，“断言语句” [JLS 2005]:

> ... 断言不应用于 public 方法中的参数检查。参数检查通常是方法协定的一部分，无论断言是启用还是禁用，都必须遵守此协定。

使用断言进行参数检查的另一个问题是，错误的参数应导致适当的运行时异常（例如 IllegalArgumentException、IndexOutOfBoundsException 或 NullPointerException）。断言失败不会抛出适当的异常。

#### 不符合规范的代码示例

方法 getAbsAdd() 计算并返回参数 x 和 y 的绝对值之和。它缺少参数验证，违反了规则 MET00-J。因此，由于整数溢出或当其一个或两个参数为 Integer.MIN_VALUE 时，它可能产生错误结果。

```
public static int getAbsAdd(int x, int y) {
    return Math.abs(x) + Math.abs(y);
}
getAbsAdd(Integer.MIN_VALUE, 1);
```





### 不符合规范的代码示例

此不符合规范的代码示例使用断言来验证公共方法的参数。

```
public static int getAbsAdd(int x, int y) {
    assert x != Integer.MIN_VALUE;
    assert y != Integer.MIN_VALUE;
    int absX = Math.abs(x);
    int absY = Math.abs(y);
    assert (absX <= Integer.MAX_VALUE - absY);
    return absX + absY;
}
```

断言检查的条件是合理的。但是，当断言被禁用时，验证代码不会执行。

### 符合规范的解决方案

此符合规范的解决方案通过确保传递给 Math.abs() 的值排除 Integer.MIN_VALUE 并检查整数溢出来验证方法参数。

```
public static int getAbsAdd(int x, int y) {
    if (x == Integer.MIN_VALUE || y == Integer.MIN_VALUE) {
        throw new IllegalArgumentException();
    }
    int absX = Math.abs(x);
    int absY = Math.abs(y);
    if (absX > Integer.MAX_VALUE - absY) {
        throw new IllegalArgumentException();
    }
    return absX + absY;
}
```

或者，加法可以使用 long 类型执行，并将加法结果存储在 long 类型的局部变量中。这种替代实现需要检查以确保生成的 long 可以表示在 int 类型的范围内。后者检查失败将表明 int 版本的加法会发生溢出。

### 风险评估

未能验证方法参数可能导致计算不一致、运行时异常和控制流漏洞。

| 规则 | 严重程度 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET01-J | 中等 | 可能的 | 中等 | P8 | L2 |

### 相关指南

MITRE CWE CWE-617. 可达断言

### 参考文献

[Daconta 2003] 第 7 项。我的断言并非多余
[ESA 2005] 规则 68。显式检查方法参数的有效性，如果无效则抛出适当的异常。不要为此目的使用 assert 语句
[JLS 2005] §14.10，assert 语句

## MET02-J. 不要使用已弃用或过时的类或方法

新代码中永远不要使用已弃用的字段、方法或类。Java SE 6 文档提供了已弃用 API 的完整列表 [API 2006]。Java 还提供 @deprecated 注释来指示特定字段、方法和类的弃用。例如，java.util.Date 的许多方法（如 Date.getYear()）已被明确弃用。规则 THI05-J 描述了使用已弃用的 Thread.stop() 方法可能导致的问题。

不应使用过时的字段、方法和类。Java 没有任何指示过时的注释；尽管如此，几个类和方法被文档化为过时。例如，java.util.Dictionary 类被标记为过时；新代码应改用 java.util.Map<K, V> [API 2006]。

最后，几个类和方法对其使用施加了特定限制。例如，抽象类 java.text.Format 的所有子类都是非线程安全的。这些类在多线程代码中必须避免。

### 过时的方法和类

以下方法和类不得使用：

| 类或方法 | 替换 | 规则 |
|---|---|---|
| java.lang.Character.isJavaLetter() | java.lang.Character.isJavaIdentifierStart() | |
| java.lang.Character.isJavaLetterOrDigit() | java.lang.Character.isJavaIdentifierPart() | |
| java.lang.Character.isSpace() | java.lang.Character.isWhitespace() | |
| java.lang.Class.newInstance() | java.lang.reflect.Constructor.newInstance() | ERR06-J |
| java.util.Date (many methods) | java.util.Calendar | |
| java.util.Dictionary | java.util.Map<K, V> | |
| java.util.Properties.save() | java.util.Properties.store() | |
| java.lang.Thread.run() | java.lang.Thread.start() | THI00-J |
| java.lang.Thread.stop() | java.lang.Thread.interrupt() | THI05-J |
| java.lang.ThreadGroup (many methods) | java.util.concurrent.Executor | THI01-J |

Java 虚拟机 (JVM) 分析器接口 (JVMPI) 和 JVM 调试接口 (JVMDI) 也已弃用，并已被 JVM 工具接口 (JVMTI) 取代。有关更多信息，请参见规则 ENV05-J。

### 风险评估

在程序代码中使用已弃用或过时的类或方法可能导致错误行为。

| 规则 | 严重程度 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET02-J | 高 | 很可能的 | 中等 | P18 | L1 |

### 自动检测

检测已弃用方法的使用很简单。过时方法和非线程安全方法没有自动检测手段。

### 相关指南

- ISO/IEC TR 24772:2010 已弃用的语言特性 [MEM]
- MITRE CWE CWE-589. 调用非通用的 API

### 参考文献

- [API 2006] 已弃用的 API, Dictionary
- [SDN 2008] 错误数据库，错误 ID 4264153

## MET03-J. 执行安全检查的方法必须声明为 private 或 final

非 final 类中执行安全检查的成员方法可能会被恶意子类重写并省略检查而受到破坏。因此，此类方法必须声明为 private 或 final 以防止重写。

### 不符合规范的代码示例

此不符合规范的代码示例允许子类重写 readSensitiveFile() 方法并省略所需的安全检查。

```
public void readSensitiveFile() {
    try {
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) { // Check for permission to read file
            sm.checkRead("/temp/tempFile");
        }
        // Access the file
    } catch (SecurityException se) {
        // Log exception
    }
}
```

### 符合规范的解决方案

此符合规范的解决方案通过将 readSensitiveFile() 方法声明为 final 来防止其被重写。

```
public final void readSensitiveFile() {
    try {
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) { // Check for permission to read file
            sm.checkRead("/temp/tempFile");
        }
        // Access the file
    } catch (SecurityException se) {
        // Log exception
    }
}
```

### 符合规范的解决方案

此符合规范的解决方案通过将 readSensitiveFile() 方法声明为 private 来防止其被重写。

```
private void readSensitiveFile() {
    try {
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) { // Check for permission to read file
            sm.checkRead("/temp/tempFile");
        }
        // Access the file
    } catch (SecurityException se) {
        // Log exception
    }
}
```

### 例外

MET03-EX0：声明为 final 的类免于此规则，因为它们的成员方法不能被重写。

### 风险评估

未能将类的方法声明为 private 或 final 为恶意子类提供了绕过方法中执行的安全检查的机会。

| 规则 | 严重程度 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET03-J | 中等 | 可能的 | 中等 | P8 | L2 |

### 参考文献

[Ware 2008]

## MET04-J. 不要增加重写或隐藏方法的可访问性

增加重写或隐藏方法的可访问性允许恶意子类对受限方法提供比原本意图更广泛的访问。因此，程序只有在必要时才重写方法，并且应尽可能将方法声明为 final 以防止恶意子类化。当方法无法声明为 final 时，程序必须避免增加重写方法的可访问性。

重写或隐藏方法的访问修饰符必须提供至少与被重写或隐藏方法相同的访问权限（Java 语言规范，§8.4.8.3，“重写和隐藏的要求” [JLS 2005]）。允许的访问权限如下：

| 被重写/隐藏的方法修饰符 | 重写/隐藏的方法修饰符 |
| --- | --- |
| public | public |
| protected | protected 或 public |
| default | default 或 protected 或 public |
| private | 不可重写 |

### 不符合规范的代码示例

此不符合规范的代码示例演示了恶意子类 Sub 如何既重写其超类的 doLogic() 方法，又增加重写方法的可访问性。任何对 Sub 的使用都可以调用 doLogic() 方法，因为基类 Super 将其定义为 protected，从而允许类 Sub 通过将其自身版本的方法声明为 public 来增加 doLogic() 的可访问性。

```
class Super {
    protected void doLogic() {
        System.out.println("Super invoked");
    }
}

public class Sub extends Super {
    public void doLogic() {
        System.out.println("Sub invoked");
        // Do sensitive operations
    }
}
```

### 符合规范的解决方案

此符合规范的解决方案将 doLogic() 方法声明为 final 以防止恶意重写。

```
class Super {
    protected final void doLogic() { // declare as final
        System.out.println("Super invoked");
        // Do sensitive operations
    }
}
```





### 异常

MET04-J-EX0: 对于实现 java.lang.Cloneable 接口的类，Object.clone() 方法的可访问性应从 protected 提升到 public [SCG 2009]。

### 风险评估

子类化允许削弱访问限制，这可能会危及 Java 应用程序的安全。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET04-J | medium | probable | medium | P8 | L2 |

### 自动化检测

检测此规则的违规情况非常简单。

### 相关准则

- MITRE CWE
- CWE-487. 依赖于包级作用域
- Java 编程语言安全编码指南，第 3.0 版
- 准则 1-1. 限制类、接口、方法和字段的可访问性

### 参考书目

- [JLS 2005] 8.4.8.3，重写和隐藏的要求

## MET05-J. 确保构造函数不调用可覆盖的方法

> 根据 Java 语言规范，§12.5，“新类实例的创建”[JLS 2005]：

与 C++ 不同，Java 编程语言在创建新类实例期间并未指定方法分派的变更规则。如果在正在初始化的对象中调用了在子类中被覆盖的方法，则会使用这些覆盖方法，即使在新对象完全初始化之前也是如此。

在对象构造期间调用可覆盖方法可能导致使用未初始化的数据，从而引发运行时异常或产生意外结果。从构造函数调用可覆盖方法还可能在对象构造完成前泄露 this 引用，从而可能将未初始化或不一致的数据暴露给其他线程。有关更多信息，请参见规则 TSM01-J。因此，构造函数只能调用 final 或 private 方法。

### 不合规代码示例

此不合规代码示例会导致 doLogic() 方法使用未初始化的数据。

```java
class SuperClass {
public SuperClass () {
doLogic();
}

public void doLogic() {
System.out.println("This is superclass!");
}
}

class SubClass extends SuperClass {
private String color = null;
public SubClass() {
super();
color = "Red";
}

public void doLogic() {
System.out.println("This is subclass! The color is :" + color);
// ...
}
}

public class Overridable {
public static void main(String[] args) {
SuperClass bc = new SuperClass();
// Prints "This is superclass!"
SuperClass sc = new SubClass();
// Prints "This is subclass! The color is :null"
}
}
```

doLogic() 方法从超类的构造函数中调用。直接构造超类时，会调用超类中的 doLogic() 方法并成功执行。但是，当子类启动超类的构造时，会改为调用子类的 doLogic() 方法。在这种情况下，color 的值仍为 null，因为子类的构造函数尚未结束。

### 合规解决方案

此合规解决方案将 doLogic() 方法声明为 final，因此它不能被覆盖。

```java
class SuperClass {
  public SuperClass() {
    doLogic();
  }
  public final void doLogic() {
    System.out.println("This is superclass!");
  }
}
```

### 风险评估

允许构造函数调用可覆盖方法可能会让攻击者在对象完全初始化之前访问 this 引用，这可能导致漏洞。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET05-J | medium | probable | medium | P8 | L2 |

**自动化检测** 检测包含可覆盖方法调用的构造函数非常简单。

### 相关准则

ISO/IEC TR 24772:2010 继承 [RIP]

### 参考书目

- [ESA 2005] 规则 62. 不要在构造函数内部调用非 final 方法
- [JLS 2005] 第 8 章，类，§12.5 新类实例的创建
- [Rogue 2000] 规则 81. 不要在构造函数内部调用非 final 方法
- Java 编程语言安全编码指南，第 3.0 版 准则 4.4. 防止构造函数调用可被覆盖的方法

## MET06-J. 不要在 clone() 中调用可覆盖的方法

从 clone() 方法调用可覆盖方法是不安全的。首先，恶意子类可以覆盖该方法并影响 clone() 方法的行为。其次，受信任的子类可以在构造结束前观察（并可能修改）部分初始化状态的克隆对象。无论哪种情况，子类都可能使克隆对象、被克隆对象或两者都处于不一致状态。因此，clone() 方法只能调用 final 或 private 方法。

此规则与规则 MET05-J 密切相关。

### 不合规代码示例

此不合规代码示例展示了两个类，CloneExample 和 Sub。类 CloneExample 调用可覆盖方法 doSomething()。被覆盖的方法设置 cookies 的值；覆盖方法设置域名的值。由于多态性，子类 Sub 的 doSomething() 方法在运行时会被错误地执行两次。第一次调用来自 CloneExample.clone()，另一次来自 Sub.clone()。因此，cookies 的值从未初始化，而域名被初始化了两次。

此外，子类不仅看到处于不一致状态的克隆对象，还以一种会创建不一致副本的方式修改克隆对象。这是因为 deepCopy() 方法在 doSomething() 方法调用之后发生，而覆盖的 doSomething() 实现错误地修改了对象。

```java
class CloneExample implements Cloneable {
    HttpCookie[] cookies;

    CloneExample(HttpCookie[] c) {
        cookies = c;
    }

    public Object clone() throws CloneNotSupportedException {
        final CloneExample clone = (CloneExample) super.clone();
        clone.doSomething(); // Invokes overridable method
        clone.cookies = clone.deepCopy();
        return clone;
    }

    void doSomething() { // Overridable
        for (int i = 0; i < cookies.length; i++) {
            cookies[i].setValue("" + i);
        }
    }
}
```

```java
HttpCookie[] deepCopy() {
    if (cookies == null) {
        throw new NullPointerException();
    }

    // deep copy
    HttpCookie[] cookiesCopy = new HttpCookie[cookies.length];
    for (int i = 0; i < cookies.length; i++) {
        // Manually create a copy of each element in array
        cookiesCopy[i] = (HttpCookie) cookies[i].clone();
    }
    return cookiesCopy;
}
```

```java
class Sub extends CloneExample {
    Sub(HttpCookie[] c) {
        super(c);
    }

    public Object clone() throws CloneNotSupportedException {
        final Sub clone = (Sub) super.clone();
        clone.doSomething();
        return clone;
    }
}
```

```java
void doSomething() { // Erroneously executed
    for (int i = 0; i < cookies.length; i++) {
        cookies[i].setDomain(i + ".foo.com");
    }
}
```

```java
public static void main(String[] args)
    throws CloneNotSupportedException {
    HttpCookie[] hc = new HttpCookie[20];
    for (int i = 0; i < hc.length; i++) {
        hc[i] = new HttpCookie("cookie " + i);
    }
    CloneExample bc = new Sub(hc);
    bc.clone();
}
```

当对对象的浅拷贝调用可覆盖方法时，原始对象也会被修改。

### 合规解决方案

此合规解决方案将 doSomething() 和 deepCopy() 方法都声明为 final，防止覆盖这些方法。

```java
class CloneExample implements Cloneable {
    final void doSomething() {
        // ...
    }
    final HttpCookie[] deepCopy() {
        // ...
    }
    // ...
}
```

防止调用被覆盖方法的替代方案包括将这些方法声明为 private 或 final，或将包含这些方法的类声明为 final。

### 风险评估

在构造中的克隆对象上调用可覆盖方法可能会将类内部暴露给恶意代码，或通过在部分初始化状态下将克隆对象暴露给受信任代码来违反类不变量，从而有机会损坏克隆对象、被克隆对象或两者的状态。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| MET06-J | medium | probable | low | P12 | L1 |

**自动化检测** 自动化检测非常简单。

### 参考书目

- [Bloch 2008] 条目 11. 谨慎覆盖 clone
- [Gong 2003]





## MET07-J. 永远不要声明隐藏超类或超接口中声明的方法的类方法

当类声明静态方法 m 时，m 的声明会隐藏任何方法 m'，其中 m 的签名是 m' 签名的子签名，且 m' 的声明既在声明类的超类和超接口中，也会在其他情况下对声明类中的代码可访问（Java 语言规范，§8.4.8.2，“通过类方法隐藏” [JLS 2005]）。

当子类中定义的实例方法与超类中的另一个实例方法具有相同的名称、参数数量和类型以及返回类型时，子类方法会重写超类方法。

隐藏和重写在确定调用站点处调用哪个方法方面有所不同。对于重写，调用的方法是在运行时根据手头的特定对象实例确定的。对于隐藏，调用的方法是在编译时根据调用站点使用的特定限定名或方法调用表达式确定的。虽然 Java 语言提供了确定调用哪个方法的明确规则，但这些规则的结果往往出人意料。此外，程序员有时在语言提供方法隐藏的情况下期望方法重写。因此，程序绝不能声明隐藏超类或超接口中声明的方法的类方法。

### 不符合规范的代码示例

在此不符合规范的示例中，程序员隐藏了静态方法，而不是重写它。因此，代码在两个不同的调用站点处调用超类的 displayAccountStatus() 方法，而不是在一个调用站点处调用超类方法，在另一个调用站点处调用子类方法。

```
class GrantAccess {
public static void displayAccountStatus() {
System.out.println("Account details for admin: XX");
}
}
class GrantUserAccess extends GrantAccess {
public static void displayAccountStatus() {
System.out.println("Account details for user: XX");
}
}
public class StatMethod {
public static void choose(String username) {
    GrantAccess admin = new GrantAccess();
    GrantAccess user = new GrantUserAccess();
    if (username.equals("admin")) {
        admin.displayAccountStatus();
    } else {
        user.displayAccountStatus();
    }
}

public static void main(String[] args) {
    choose("user");
}
}
```

### 符合规范的解决方案

在此符合规范的解决方案中，程序员通过去掉 static 关键字将 displayAccountStatus() 方法声明为实例方法。因此，调用站点处的动态分派产生了预期结果。@Override 注解表示有意重写父类方法。

```
class GrantAccess {
    public void displayAccountStatus() {
        System.out.print("Account details for admin: XX");
    }
}

class GrantUserAccess extends GrantAccess {
    @Override
    public void displayAccountStatus() {
        System.out.print("Account details for user: XX");
    }
}

public class StatMethod {
    public static void choose(String username) {
        GrantAccess admin = new GrantAccess();
        GrantAccess user = new GrantUserAccess();

        if (username.equals("admin")) {
            admin.displayAccountStatus();
        } else {
            user.displayAccountStatus();
        }
    }

    public static void main(String[] args) {
        choose("user");
    }
}
```

从超类继承的方法也可以在子类中重载。重载的方法是子类特有的新方法，既不隐藏也不重写超类方法 [Tutorials 2008]。从技术上讲，私有方法不能被隐藏或重写。子类和超类中具有相同签名的私有方法不需要在返回类型或 throws 子句方面具有任何关系，这些是隐藏的必要条件 [JLS 2005]。因此，当私有方法具有不同的返回类型或 throws 子句时，隐藏不会发生。

### 例外

MET07-EX0：偶尔，API 会提供隐藏方法。调用这些方法不违反此规则，前提是所有对隐藏方法的调用都使用限定名或明确指示调用哪个特定方法的方法调用表达式。例如，如果 displayAccountStatus() 是隐藏方法，那么 choose() 方法的以下实现将是可接受的替代方案：

```
public static void choose(String username) {
    if (username.equals("admin")) {
        GrantAccess.displayAccountStatus();
    } else {
        GrantUserAccess.displayAccountStatus();
    }
}
```

### 风险评估

混淆重写和隐藏可能会产生意外结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| MET07-J | 低 | 不太可能 | 中等 | P2 | L3 |

### 自动检测

对此规则违规情况的自动检测很简单。自动确定无法避免方法隐藏的情况是不可行的。但是，确定所有对隐藏或被隐藏方法的调用是否明确指示调用哪个特定方法是简单的。

### 参考文献

- [Bloch 2005a] 谜题 48。我全是静态
- [JLS 2005] §8.4.8.2，通过类方法隐藏
- [Tutorials 2008] 重写和隐藏方法

## MET08-J. 确保被比较相等的对象是可比较的

组合或继承可用于创建一个新类，该类既封装现有类又添加一个或多个字段。当一个类以这种方式扩展另一个类时，子类的相等概念可能涉及其新字段，也可能不涉及。也就是说，在比较两个子类对象是否相等时，有时它们各自的字段也必须相等，而有时则不需要相等。根据子类的相等概念，子类可能会重写 equals()。此外，此方法必须遵循 Java 语言规范 [JLS 2005] 中规定的 equals() 的一般协议。

对象既由其标识（内存中的位置）又由其状态（实际数据）来描述。== 运算符仅比较两个对象的标识（以检查引用是否指向同一个对象）；java.lang.Object 中定义的 equals() 方法可以重写以同时比较状态。当类定义 equals() 方法时，意味着该方法比较状态。当类缺少自定义 equals() 方法（无论是局部声明还是从父类继承）时，它使用从 Object 继承的默认 Object.equals() 实现。默认 Object.equals() 实现仅比较引用，可能会产生意外结果。

equals() 方法仅适用于对象，不适用于基本类型。

枚举类型具有一组固定的不同值，可以使用 == 而不是 equals() 方法进行比较。请注意，枚举类型提供内部使用 == 的 equals() 实现；此默认实现不能被重写。更一般地说，既从超类继承 equals() 实现又不需要额外功能的子类无需重写 equals() 方法。

Java 语言规范规定的 equals() 一般使用协议确立了五个要求：

- 1. 它是自反的：对于任何引用值 x，x.equals(x) 必须返回 true。
- 2. 它是对称的：对于任何引用值 x 和 y，当且仅当 y.equals(x) 返回 true 时，x.equals(y) 才返回 true。
- 3. 它是传递的。对于任何引用值 x、y 和 z，如果 x.equals(y) 返回 true 且 y.equals(z) 返回 true，则 x.equals(z) 必须返回 true。
- 4. 它是一致的。对于任何引用值 x 和 y，对 x.equals(y) 的多次调用始终返回 true 或始终返回 false，前提是对象上用于 equals() 比较的信息未被修改。
- 5. 对于任何非 null 引用值 x，x.equals(null) 必须返回 false。

重写 equals() 方法时，绝不能违反这些要求中的任何一项。

### 不符合规范的代码示例（对称性）

此不符合规范的代码示例定义了一个包含 String 的 CaseInsensitiveString 类并重写了 equals() 方法。CaseInsensitiveString 类了解普通字符串，但 String 类不了解不区分大小写的字符串。因此，CaseInsensitiveString.equals() 方法不应尝试与 String 类的对象进行互操作。

```
public final class CaseInsensitiveString {
private String s;

public CaseInsensitiveString(String s) {
if (s == null) {
throw new NullPointerException();
}
this.s = s;
}

// This method violates symmetry
public boolean equals(Object o) {
if (o instanceof CaseInsensitiveString) {
return s.equalsIgnoreCase(((CaseInsensitiveString)o).s);
}
if (o instanceof String) { // One-way street!
return s.equalsIgnoreCase((String)o);
}
return false;
}

// Comply with MET09-J
public int hashCode() { /* ... */ }
}
```





```java
public static void main(String[] args) {
    CaseInsensitiveString cis = new CaseInsensitiveString("Java");
    String s = "java";
    System.out.println(cis.equals(s)); // Returns true
    System.out.println(s.equals(cis)); // Returns false
}
```

由于对 String 对象进行操作，CaseInsensitiveString.equals() 方法违反了第二个协定要求（对称性）。由于存在不对称性，对于仅大小写不同的 String 对象 s 和 CaseInsensitiveString 对象 cis，cis.equals(s) 返回 true，而 s.equals(cis) 返回 false。

## 合规解决方案

在这个合规解决方案中，CaseInsensitiveString.equals() 方法被简化为仅对 CaseInsensitiveString 类的实例进行操作，从而保持了对称性。

```java
public final class CaseInsensitiveString {
    private String s;

    public CaseInsensitiveString(String s) {
        if (s == null) {
            throw new NullPointerException();
        }
        this.s = s;
    }

    public boolean equals(Object o) {
        return o instanceof CaseInsensitiveString &&
               ((CaseInsensitiveString)o).s.equalsIgnoreCase(s);
    }

    public int hashCode() {/* ... */}

    public static void main(String[] args) {
        CaseInsensitiveString cis = new CaseInsensitiveString("Java");
        String s = "java";
        System.out.println(cis.equals(s)); // Returns false now
        System.out.println(s.equals(cis)); // Returns false now
    }
}
```

## 不合规代码示例（传递性）

这个不合规代码示例定义了一个扩展 Card 类的 XCard 类。

```java
public class Card {
    private final int number;

    public Card(int number) {
        this.number = number;
    }

    public boolean equals(Object o) {
        if (!(o instanceof Card)) {
            return false;
        }

        Card c = (Card)o;
        return c.number == number;
    }

    public int hashCode() { /* ... */ }
}

class XCard extends Card {
    private String type;

    public XCard(int number, String type) {
        super(number);
        this.type = type;
    }

    public boolean equals(Object o) {
        if (!(o instanceof Card)) {
            return false;
        }

        // Normal Card, do not compare type
        if (!(o instanceof XCard)) {
            return o.equals(this);
        }

        // It is an XCard, compare type as well
        XCard xc = (XCard)o;
        return super.equals(o) && xc.type == type;
    }

    public int hashCode() { /* ... */ }

    public static void main(String[] args) {
        XCard p1 = new XCard(1, "type1");
        Card p2 = new Card(1);
        XCard p3 = new XCard(1, "type2");
        System.out.println(p1.equals(p2)); // Returns true
        System.out.println(p2.equals(p3)); // Returns true
        System.out.println(p1.equals(p3)); // Returns false
        // violating transitivity
    }
}
```

在这个不合规代码示例中，p1 和 p2 相等，p2 和 p3 相等，但 p1 和 p3 不相等，违反了传递性要求。问题在于 Card 类不知道 XCard 类的存在，因此无法确定 p2 和 p3 的 type 字段具有不同的值。

## 合规解决方案

不幸的是，在这种情况下，不可能在子类中添加值或字段来扩展可实例化的类（与抽象类相对），同时仍保持 equals() 协定。应使用组合而非继承来达到预期效果 [Bloch 2008]。这个合规解决方案采用了这种方法，通过在 XCard 类中添加一个私有 card 字段并提供一个公共 viewCard() 方法。

```java
class XCard {
    private String type;
    private Card card; // Composition

    private XCard(int number, String type) {
        card = new Card(number);
        this.type = type;
    }

    public Card viewCard() {
        return card;
    }

    public boolean equals(Object o) {
        if (!(o instanceof XCard)) {
            return false;
        }

        XCard cp = (XCard)o;
        return cp.card.equals(card) && cp.type.equals(type);
    }

    public int hashCode() { /* ... */ }

    public static void main(String[] args) {
        XCard p1 = new XCard(1, "type1");
        Card p2 = new Card(1);
        XCard p3 = new XCard(1, "type2");
        XCard p4 = new XCard(1, "type1");
        System.out.println(p1.equals(p2)); // Prints false
        System.out.println(p2.equals(p3)); // Prints false
        System.out.println(p1.equals(p3)); // Prints false
        System.out.println(p1.equals(p4)); // Prints true
    }
}
```

## 不合规代码示例（一致性）

统一资源定位符（URL）既指定资源的位置，也指定访问资源的方法。根据类 URL 的 Java API 文档 [API 2006]：

如果两个 URL 对象具有相同的协议、引用等效的主机、在主机上具有相同的端口号以及相同的文件和文件片段，则它们相等。

如果两个主机名都可以解析为相同的 IP 地址，则认为两个主机等效；否则，如果任一主机名无法解析，则主机名必须不区分大小写地相等；或者两个主机名都等于 null。

已知 equals() 方法的定义行为与 HTTP 中的虚拟主机不一致。

虚拟主机允许 Web 服务器在同一台计算机上托管多个网站，有时共享相同的 IP 地址。不幸的是，在设计 URL 类时未预料到这种技术。因此，当两个完全不同的 URL 解析为相同的 IP 地址时，URL 类认为它们相等。

与 URL 对象的 equals() 方法相关的另一个风险是，其在连接互联网时使用的逻辑与断开连接时不同。连接互联网时，equals() 方法遵循 Java API 中描述的步骤；断开连接时，它对两个 URL 执行字符串比较。因此，URL.equals() 方法违反了 equals() 的一致性要求。

考虑一种违规情况，它允许组织的员工通过 http://mailwebsite.com 访问外部邮件服务。该应用程序的设计旨在通过充当临时防火墙来拒绝访问其他网站。然而，狡猾或恶意的用户仍然可以访问非法网站 http://illegitimatewebsite.com，前提是该网站与合法网站托管在同一台计算机上，因此共享相同的 IP 地址。更糟糕的是，攻击者可以注册多个网站（用于网络钓鱼目的），直到其中一个在同一台计算机上注册，从而击败防火墙。

```java
public class Filter {
    public static void main(String[] args) throws MalformedURLException {
        final URL allowed = new URL("http://mailwebsite.com");
        if (!allowed.equals(new URL(args[0]))) {
            throw new SecurityException("Access Denied");
        }
        // Else proceed
    }
}
```

## 合规解决方案（字符串）

这个合规解决方案比较两个 URL 的字符串表示，从而避免了 URL.equals() 的陷阱。

```java
public class Filter {
    public static void main(String[] args) throws MalformedURLException {
        final URL allowed = new URL("http://mailwebsite.com");
        if (allowed.toString().equals(new URL(args[0]).toString())) {
            throw new SecurityException("Access Denied");
        }
        // Else proceed
    }
}
```

这个解决方案仍然存在问题。字符串表示不同的两个 URL 仍可以引用同一资源。但是，在这种情况下，该解决方案会安全地失败，因为 equals() 协定得以保持，系统永远不会错误地接受恶意 URL。

## 合规解决方案（URI.equals()）

统一资源标识符（URI）包含用于标识资源的字符字符串；这是比 URL 更一般的概念。java.net.URI 类提供基于字符串的 equals() 和 hashCode() 方法，满足 Object.equals() 和 Object.hashCode() 的一般协定；它们不调用主机名解析，不受网络连接影响。URI 还提供 URL 所不具备的规范化和标准化方法。最后，URI.toURL() 和 URL.toURI() 方法在两个类之间提供了易于转换。程序应使用 URLs



尽可能使用 URI 而不是 URL。根据 Java API [API 2006] URI 类文档：

URI 可以是绝对 URI 也可以是相对 URI。URI 字符串根据通用语法进行解析，不考虑其指定的方案（如果有的话）。不会执行主机查找（如果有的话），也不会构建依赖方案的流处理程序。

此合规解决方案使用 URI 对象而不是 URL。当提供的字符串不是 http://mailwebsite.com 时，过滤器会适当地阻止该网站，因为比较失败。

```
public class Filter {
   public static void main(String[] args)
      throws MalformedURLException, URISyntaxException {
      final URI allowed = new URI("http://mailwebsite.com");
      if (!allowed.equals(new URI(args[0])) {
         throw new SecurityException("Access Denied");
      }
      // Else proceed
   }
}
```

此外，URI 类执行规范化（删除多余的路径段，如“.”）和路径相对化 [API 2006] 和 [Darwin 2004]。

## 不合规代码示例 (java.security.Key)

默认情况下，方法 java.lang.Object.equals() 无法比较加密密钥等复合对象。大多数 Key 类缺乏覆盖 Object 默认实现的 equals() 实现。在这种情况下，必须分别比较复合对象的组件以确保正确性。

此不合规代码示例使用 equals() 方法比较两个密钥。即使密钥实例表示相同的逻辑密钥，比较也可能返回 false。

```
private static boolean keysEqual(Key key1, Key key2) {
   if (key1.equals(key2)) {
      return true;
   }
}
```

## 合规解决方案 (java.security.Key)

此合规解决方案首先使用 equals() 方法进行测试，然后比较密钥的编码版本，以实现与提供程序无关的行为。例如，此代码可以确定 RSAPrivateKey 和 RSAPublicKeyCrtKey 是否表示等效的私钥 [Sun 2006]。

```
private static boolean keysEqual(Key key1, Key key2) {
    if (key1.equals(key2)) {
        return true;
    }

    if (Arrays.equals(key1.getEncoded(), key2.getEncoded())) {
        return true;
    }

    // More code for different types of keys here.
    // For example, the following code can check if
    // an RSAPrivateKey and an RSAPublicKeyCrtKey are equal:
    if ((key1 instanceof RSAPrivateKey) &&
        (key2 instanceof RSAPublicKey)) {
        if (((RSAKey)key1).getModulus().equals(
            ((RSAKey)key2).getModulus())) &&
            ((RSAPublicKey) key1).getPublicExponent().equals(
            (RSAPrivateKey) key2).getPrivateExponent())) {
            return true;
        }
    }
    return false;
}
```

## 异常

MET08-EX0：只要永远不比较不兼容的类型，就可以违反此规则的要求。Java 平台库（以及其他地方）中有一些类通过添加值组件来扩展可实例化类。例如，java.sql.Timestamp 扩展 java.util.Date 并添加纳秒字段。Timestamp 的 equals() 实现违反对称性，当 Timestamp 和 Date 对象用于同一集合或以其他方式混合使用时，可能导致不可预测的行为 [Bloch 2008]。

## 风险评估

覆盖 equals() 方法时违反通用协议可能导致意外结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET08-J | 低 | 不太可能 | 中等 | P2 | L3 |

## 相关指南

MITRE CWE CWE-697. 比较不足

## 参考文献

- [API 2006] 方法 equals()
- [Bloch 2008] 第 8 条。覆盖 equals 时遵守通用协议
- [Darwin 2004] 9.2，覆盖 equals() 方法
- [Harold 1997] 第 3 章，类、字符串和数组，Object 类（相等性）
- [Sun 2006] 确定两个密钥是否相等（JCA 参考指南）
- [TechTalk 2007] 集合的更多乐趣

## MET09-J. 定义 equals() 方法的类也必须定义 hashCode() 方法

覆盖 Object.equals() 方法的类也必须覆盖 Object.hashCode() 方法。java.lang.Object 类要求，任何使用 equals() 方法比较相等的两个对象，在对其调用 hashCode() 方法时都必须产生相同的整数结果 [API 2006]。

equals() 方法用于确定对象实例之间的逻辑等效性。因此，hashCode() 方法必须为所有等效对象返回相同的值。未能遵守此协议是缺陷的常见来源。

## 不合规代码示例

此不合规代码示例使用 HashMap 将信用卡号与字符串关联，随后尝试检索与信用卡号关联的字符串值。预期的检索值为 4111111111111111；实际的检索值为 null。

```
public final class CreditCard {
private final int number;

public CreditCard(int number) {
this.number = (short) number;
}

public boolean equals(Object o) {
    if (o == this) {
        return true;
    }
    if (!(o instanceof CreditCard)) {
        return false;
    }
    CreditCard cc = (CreditCard)o;
    return cc.number == number;
}

public static void main(String[] args) {
    Map<CreditCard, String> m = new HashMap<CreditCard, String>();
    m.put(new CreditCard(100), "4111111111111111");
    System.out.println(m.get(new CreditCard(100)));
}
```

此错误行为的原因是 CreditCard 类覆盖了 equals() 方法但未能覆盖 hashCode() 方法。因此，默认的 hashCode() 方法为每个对象返回不同的值，即使对象在逻辑上是等效的；这些不同的值会导致检查不同的哈希桶，从而阻止 get() 方法找到预期的值。

请注意，在 main() 中指定信用卡号会导致这些代码示例为了简洁而违反规则 MSC03-J。

## 合规解决方案

此合规解决方案覆盖 hashCode() 方法，以便为 equals() 方法认为相等的任何两个实例生成相同的值。Bloch 详细讨论了生成此类哈希函数的配方 [Bloch 2008]。

```
public final class CreditCard {
    private final int number;

    public CreditCard(int number) {
        this.number = (short) number;
    }

    public boolean equals(Object o) {
        if (o == this) {
            return true;
        }
        if (!(o instanceof CreditCard)) {
            return false;
        }
        CreditCard cc = (CreditCard)o;
        return cc.number == number;
    }

    public int hashCode() {
        int result = 17;
        result = 31 * result + number;
        return result;
    }

    public static void main(String[] args) {
        Map<CreditCard, String> m = new HashMap<CreditCard, String>();
        m.put(new CreditCard(100), "4111111111111111");
        System.out.println(m.get(new CreditCard(100)));
    }
}
```

## 风险评估

覆盖 equals() 方法而不覆盖 hashCode() 方法可能导致意外结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET09-J | 低 | 不太可能 | 高 | P1 | L3 |

**自动检测** 仅覆盖 equals() 和 hashCode() 其中一个的类的自动检测非常简单。虽然启发式技术可能有用，但在一般情况下，无法通过静态方式可靠地确定 equals() 和 hashCode() 的实现是否相互一致。

## 相关指南

MITRE CWE CWE-581. 对象模型违规：仅定义 equals 和 hashCode 其中一个

## 参考文献

- [API 2006] 类 Object
- [Bloch 2008] 第 9 条。覆盖 equals 时始终覆盖 hashCode

## MET10-J. 实现 compareTo() 方法时遵循通用协议

选择实现 Comparable 接口即表示承诺 compareTo() 方法的实现遵守该方法的通用使用协议。TreeSet 和 TreeMap 等库类接受 Comparable 对象，并使用相关的 compareTo() 方法对对象进行排序。但是，以意外方式实现 compareTo() 方法的类可能导致不良结果。

Java SE 6 API [API 2006] 中 compareTo() 的通用使用协议（已添加编号）规定：

- 1. 实现者必须确保对于所有 x 和 y，sgn(x.compareTo(y)) == -sgn(y.compareTo(x))。（这意味着如果 y.compareTo(x) 抛出异常，则 x.compareTo(y) 也必须抛出异常。）
- 2. 实现者还必须确保关系具有传递性：(x.compareTo(y) > 0 && y.compareTo(z) > 0) 意味着 x.compareTo(z) > 0。
- 3. 最后，实现者必须确保 x.compareTo(y) == 0 意味着对于所有 z，sgn(x.compareTo(z)) == sgn(y.compareTo(z))。
- 4. 强烈建议，但并非严格要求，(x.compareTo(y) == 0) == x.equals(y)。一般来说，任何实现 Comparable 接口并违反此条件的类都应明确指出这一事实。推荐的措辞是“注意：此类具有与 equals 不一致的自然顺序。”

在上述描述中，符号 sgn(expression) 表示数学符号函数，其定义为根据表达式的值是负数、零还是正数，返回 -1、0 或 1。

实现 compareTo() 方法时，实现绝不得违反前三个条件中的任何一个。实现应尽可能符合第四个条件。

## 不合规代码示例 (石头剪刀布)

此程序实现了经典的石头剪刀布游戏，使用 compareTo() 运算符来确定游戏的获胜者。

```
class GameEntry implements Comparable {
    public enum Roshambo {ROCK, PAPER, SCISSORS}
    private Roshambo value;
    public GameEntry(Roshambo value) {
```


```
this.value = value;
}

public int compareTo(Object that) {
    if (!(that instanceof Roshambo)) {
        throw new ClassCastException();
    }
    GameEntry t = (GameEntry) that;
    return (value == t.value) ? 0
        : (value == Roshambo.ROCK && t.value == Roshambo.PAPER) ? -1
        : (value == Roshambo.PAPER && t.value == Roshambo.SCISSORS) ? -1
        : (value == Roshambo.SCISSORS && t.value == Roshambo.ROCK) ? -1
        : 1;
}
```

然而，此游戏违反了必需的传递性属性，因为石头胜剪刀，剪刀胜布，但石头不胜布。

## 合规解决方案（石头剪刀布）

此合规解决方案在不使用 Comparable 接口的情况下实现了相同的游戏。

```
class GameEntry {
    public enum Roshambo {ROCK, PAPER, SCISSORS}
    private Roshambo value;

    public GameEntry(Roshambo value) {
        this.value = value;
    }

    public int beats(Object that) {
        if (!(that instanceof Roshambo)) {
            throw new ClassCastException();
        }
        GameEntry t = (GameEntry) that;
        return (value == t.value) ? 0
            : (value == Roshambo.ROCK && t.value == Roshambo.PAPER) ? -1
            : (value == Roshambo.PAPER && t.value == Roshambo.SCISSORS) ? -1
            : (value == Roshambo.SCISSORS && t.value == Roshambo.ROCK) ? -1
            : 1;
    }
}
```

## 风险评估

在实现 compareTo() 方法时违反通用协议可能导致意外结果，可能引起无效比较和信息泄露。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET10-J | 中等 | 不太可能 | 中等 | P4 | L3 |

自动检测 一般情况下，自动检测此规则的违规行为是不可行的。

## 相关指南

- CERT C++ 安全编码标准 ARR40-CPP。使用有效的排序规则
- MITRE CWE CWE-573。调用者未正确遵循规范

## 参考文献

- [API 2006] 方法 compareTo()
- [JLS 2005]

## MET11-J. 确保比较操作中使用的键是不可变的

用作有序集合和映射中键的对象应为不可变对象。当某些字段必须是可变时，equals()、hashCode() 和 compareTo() 方法在比较对象时只能考虑不可变状态。违反此规则可能导致集合中出现不一致的排序。java.util.Set<E> 和 java.util.Map<K,V> 的文档对此发出警告。例如，接口 Map 的文档指出 [API 2006]:

> 注意：当可变对象用作映射键时，必须格外小心。如果对象的值以影响 equals 比较的方式发生更改，而该对象是映射中的键，则映射的行为未指定。此禁止的一个特殊情况是，映射不得将其自身作为键包含。虽然允许映射将其自身作为值包含，但建议格外谨慎：此类映射上的 equals 和 hashCode 方法不再定义明确。

## 不合规代码示例

此不合规代码示例定义了一个可变类 Employee，包含字段 name 和 salary，其值可通过 setEmployeeName() 和 setSalary() 方法更改。equals() 方法被重写以按员工姓名提供比较功能。

```
// Mutable class Employee
class Employee {
    private String name;
    private double salary;

    Employee(String empName, double empSalary) {
        this.name = empName;
        this.salary = empSalary;
    }

    public void setEmployeeName(String empName) {
        this.name = empName;
    }

    public void setSalary(double empSalary) {
        this.salary = empSalary;
    }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Employee)) {
            return false;
        }

        Employee emp = (Employee)o;
        return emp.name.equals(name);
    }

    public int hashCode() { /* ... */ }

    // Client code
    Map<Employee, Calendar> map =
        new ConcurrentHashMap<Employee, Calendar>();
    // ...
}
```

将 Employee 对象用作映射的键是不安全的，因为在建立顺序后对象的属性可能会更改。例如，当员工的姓氏更改时，客户端可能会修改 name 字段。因此，客户端将观察到不确定的行为。

## 合规解决方案

此合规解决方案添加了一个初始化后即不可变的 final 字段 employeeID。equals() 方法基于此字段比较 Employee 对象。

```
// Mutable class Employee
class Employee {
    private String name;
    private double salary;
    private final long employeeID; // Unique for each Employee

    Employee(String name, double salary, long empID) {
        this.name = name;
        this.salary = salary;
        this.employeeID = empID;
    }

    // ... other methods

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Employee)) {
            return false;
        }

        Employee emp = (Employee)o;
        return emp.employeeID == employeeID;
    }
}

// Client code remains same
Map<Employee, Calendar> map =
    new ConcurrentHashMap<Employee, Calendar>();
// ...
```

Employee 类现在可以安全地用作客户端代码中映射的键。

## 不合规代码示例

许多程序员都会对由于序列化而导致的哈希码可变性实例感到惊讶。hashCode() 方法的协议不要求哈希码在应用程序的不同执行之间保持一致。同样，当对象被序列化随后反序列化时，其反序列化后的哈希码可能与原始哈希码不一致。

此不合规代码示例将 MyKey 类用作 Hashtable 的键索引。MyKey 类重写了 Object.equals()，但使用默认的 Object.hashCode()。根据 Java API [API 2006] 类 Hashtable 文档：

要成功从哈希表中存储和检索对象，用作键的对象必须实现 hashCode 方法和 equals 方法。

此不合规代码示例遵循了该建议，但序列化和反序列化后仍可能失败。因此，使用原始键可能无法检索反序列化后的对象值。

```
class MyKey implements Serializable {
  // Does not override hashCode()
}

class HashSer {
  public static void main(String[] args)
      throws IOException, ClassNotFoundException {
    Hashtable<MyKey, String> ht = new Hashtable<MyKey, String>();
    MyKey key = new MyKey();
    ht.put(key, "Value");
    System.out.println("Entry: " + ht.get(key));
    // Retrieve using the key, works

    // Serialize the Hashtable object
    FileOutputStream fos = new FileOutputStream("hashdata.ser");
    ObjectOutputStream oos = new ObjectOutputStream(fos);
    oos.writeObject(ht);
    oos.close();

    // Deserialize the Hashtable object
    FileInputStream fis = new FileInputStream("hashdata.ser");
    ObjectInputStream ois = new ObjectInputStream(fis);
    Hashtable<MyKey, String> ht_in =
        (Hashtable<MyKey, String>) ois.readObject();
    ois.close();

    if (ht_in.contains("Value"))
      // Check whether the object actually exists in the hash table
      System.out.println("Value was found in deserialized object.");

    if (ht_in.get(key) == null) // Gets printed
      System.out.println(
          "Object was not found when retrieved using the key.");
  }
}
```

## 合规解决方案

此合规解决方案将键值的类型更改为 Integer 对象。因此，键值在程序的多次运行、序列化和反序列化以及多个 JVM 之间保持一致。

```
class HashSer {
    public static void main(String[] args)
        throws IOException, ClassNotFoundException {
        Hashtable<Integer, String> ht = new Hashtable<Integer, String>();
        ht.put(new Integer(1), "Value");
        System.out.println("Entry: " + ht.get(1)); // Retrieve using the key

        // Serialize the Hashtable object
        FileOutputStream fos = new FileOutputStream("hashdata.ser");
        ObjectOutputStream oos = new ObjectOutputStream(fos);
        oos.writeObject(ht);
        oos.close();

        // Deserialize the Hashtable object
        FileInputStream fis = new FileInputStream("hashdata.ser");
        ObjectInputStream ois = new ObjectInputStream(fis);
        Hashtable<Integer, String> ht_in =
            (Hashtable<Integer, String>)(ois.readObject());
        ois.close();

        if (ht_in.contains("Value"))
            // Check whether the object actually exists in the Hashtable
            System.out.println("Value was found in deserialized object.");

        if (ht_in.get(1) == null) // Not printed
            System.out.println(
                "Object was not found when retrieved using the key.");
    }
}
```

该问题也可以通过在 MyKey 类中重写 hashCode() 方法来避免，但最好避免序列化已知使用实现定义参数的哈希表。

## 风险评估

未能确保比较操作中使用的键是不可变的，可能导致不确定的行为。




| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET11-J | 低 | 可能 | 高 | P2 | L3 |

### 自动化检测

可用的某些静态分析工具可以检测 compareTo() 方法从非常量字段读取的情况。如果非常量字段被修改，compareTo() 的值可能会发生变化，这可能会破坏程序不变式。

## 参考文献

- [API 2006] java.util.Interface Set<E> 和 java.util.Interface Map<K,V>

## MET12-J. 不要使用 finalizers

垃圾回收器在确定对象不可达但回收对象存储之前，会调用对象的终结器方法。执行终结器提供了一个机会，用于释放诸如打开的流、文件和网络连接等资源，这些资源可能无法通过垃圾回收器的正常操作自动释放。

与终结器相关的问题足够多，足以将其使用限制在特殊条件下：

- 终结器必须执行的时间没有固定时间，因为这取决于 JVM。唯一的保证是，任何执行的终结器方法都会在相关对象变得不可达之后（在垃圾回收的第一个周期中检测到）的某个时间点执行，并在垃圾回收器回收相关对象的存储之前（在垃圾回收器的第二个周期中）的某个时间点执行。对象的终结器执行可能在对象变得不可达之后被任意长时间延迟。因此，在对象的 finalize() 方法中调用关键时间功能（例如关闭文件句柄）是有问题的。

- JVM 可能在未对某些或所有不可达对象调用终结器的情况下终止。因此，从终结器方法更新关键持久状态的尝试可能会在没有警告的情况下失败。同样，Java 没有任何保证终结器会在进程终止时执行。System.gc()、System.runFinalization()、System.runFinalizersOnExit() 和 Runtime.runFinalizersOnExit() 等方法要么缺乏此类保证，要么因为缺乏安全性和潜在死锁风险而已被弃用。

- 根据 Java 语言规范，§12.6.2，“终结器调用无序” [JLS 2005]：

Java 编程语言对 finalize() 方法调用不施加任何顺序。终结器 [不同对象的] 可以以任何顺序调用，甚至可以并发调用。

一个后果是，运行缓慢的终结器可能会延迟队列中其他终结器的执行。此外，缺乏保证的顺序会导致维护所需程序不变式时出现重大困难。

- 终结化期间抛出的未捕获异常会被忽略。当在终结器中抛出的异常传播超出 finalize() 方法时，进程本身会立即停止，因此无法实现其唯一目的。这种终结化过程的终止可能会也可能不会阻止所有后续终结化的执行。Java 语言规范未定义此行为，将其留给各个实现。

- 导致内存泄漏的编码错误可能导致对象错误地保持可达状态；因此，它们的终结器永远不会被调用。

- 程序员可能会在 finalize() 方法中无意中复活对象的引用。当这种情况发生时，垃圾回收器必须再次确定对象是否可以释放。此外，因为 finalize() 方法已经执行过一次，垃圾回收器无法再次调用它。

- 垃圾回收通常取决于内存的可用性和使用情况，而不是取决于其他特定资源的稀缺性。因此，当内存充足时，即使存在一个可以在执行时释放稀缺资源的终结器，稀缺资源仍可能被耗尽。有关正确处理稀缺资源的更多详细信息，请参见规则 FIO04-J 和 TPS00-J。

- 终结器有助于垃圾回收是一个常见的误解。相反，它们会增加垃圾回收时间并引入空间开销。终结器通过延长许多对象的生存期，干扰现代分代垃圾回收器的操作。编程不当的终结器还可能尝试终结可达对象，这总是适得其反，并可能违反程序不变式。

- 即使程序的其余部分是单线程的，使用终结器也可能引入同步问题。finalize() 方法由垃圾回收器从其选择的一个或多个线程中调用；这些线程通常与 main() 线程不同，尽管不保证此属性。当需要终结器时，任何所需的清理数据结构都必须受到并发访问的保护。有关更多信息，请参见 Hans J. Boehm 的 JavaOne 演示文稿 [Boehm 2005]。

- 在终结器中使用锁或其他基于同步的机制可能会导致死锁或饥饿。这种可能性之所以存在，是因为无法保证或控制终结器的调用顺序或特定执行线程。

由于这些问题，新类中不得使用终结器。

### 不符合规范的代码示例（超类 finalizer()）

使用终结器的超类会对其扩展类施加额外约束。考虑 JDK 1.5 及更早版本中的一个示例。以下不符合规范的代码示例分配了一个 16MB 缓冲区，用于支持 Swing `JFrame` 对象。虽然 `JFrame` API 缺少 `finalize()` 方法，但 `JFrame` 扩展了 `AWT.Frame`，后者确实有一个 `finalize()` 方法。当 `MyFrame` 对象变得不可达时，垃圾回收器无法回收字节缓冲区的存储，因为继承的 `finalize()` 方法中的代码可能引用它。因此，字节缓冲区必须持续 *至少* 直到类 `MyFrame` 的继承 `finalize()` 方法完成执行，并且在下一个垃圾回收周期之前无法回收。

```
class MyFrame extends JFrame {
 private byte[] buffer = new byte[16 * 1024 * 1024];
 // persists for at least two GC cycles
 }
```

### 符合规范的解决方案（超类 finalizer()）

当超类定义 `finalize()` 方法时，请确保将可以立即垃圾回收的对象与必须依赖终结器的对象解耦。此符合规范的解决方案确保，一旦对象变得不可达，缓冲区即可被回收。

```
class MyFrame {
 private JFrame frame;
 private byte[] buffer = new byte[16 * 1024 * 1024]; // now decoupled
 }
```

### 不符合规范的代码示例（System.runFinalizersOnExit()）

此不符合规范的代码示例使用 System.runFinalizersOnExit() 方法来模拟垃圾回收运行。请注意，由于线程安全问题，此方法已被弃用；请参见规则 MET02-J。

根据 Java API [API 2006] 类 System 的 runFinalizersOnExit() 方法文档：

启用或禁用退出时的终结化；这样做指定，所有具有尚未自动调用的终结器的对象的终结器都将在 Java 运行时退出之前运行。默认情况下，退出时的终结化处于禁用状态。

类 SubClass 重写了受保护的 finalize() 方法并执行清理活动。可疑的是，它调用 super.finalize() 以确保其超类也被终结。毫无戒心的 BaseClass 调用 doLogic() 方法，该方法恰好在 SubClass 中被重写。这会复活对 SubClass 的引用，这不仅阻止其被垃圾回收，还阻止其调用终结器以关闭由所调用方法可能分配的新资源。如规则 MET05-J 中详细所述，如果子类的终结器已终止关键资源，则从超类调用其方法可能会导致观察到关键对象处于不一致状态。在某些情况下，这可能导致 NullPointerException。

```
class BaseClass {
    protected void finalize() throws Throwable {
        System.out.println("Superclass finalize!");
        doLogic();
    }
}

public void doLogic() throws Throwable {
    System.out.println("This is super-class!");
}

class SubClass extends BaseClass {
    private Date d; // mutable instance field

    protected SubClass() {
        d = new Date();
    }

    protected void finalize() throws Throwable {
        System.out.println("Subclass finalize!");
        try {
```





```
// cleanup resources
d = null;
} finally {
    super.finalize(); // Call BaseClass's finalizer
}
}

public void doLogic() throws Throwable {
// any resource allocations made here will persist

// inconsistent object state
System.out.println(
    "This is sub-class! The date object is: " + d);
// 'd' is already null
}
}

public class BadUse {
public static void main(String[] args) {
    try {
        BaseClass bc = new SubClass();
        // Artificially simulate finalization (do not do this)
        System.runFinalizersOnExit(true);
    } catch (Throwable t) {
    // handle error
    }
}
}
```

此代码输出：

子类 finalize！
父类 finalize！
这是子类！日期对象为：null

## 合规解决方案

Joshua Bloch [Bloch 2008] 建议显式实现 stop() 方法，使类在其生命周期结束后处于不可用状态。类中的私有字段可以指示类是否不可用。所有类方法在操作类之前都必须检查此字段。这类似于规则 OBJ11-J 中讨论的"initialized flag"-合规解决方案。一如既往，调用终止逻辑的好地方是在 finally 块中。

## 异常

MET12-EX0：在使用本机代码时可以使用终结器，因为垃圾收集器无法回收用另一种语言编写的代码所占用的内存，而且对象的生命周期通常未知。同样，本机进程不得执行任何需要立即释放资源的关键任务。

任何重写 finalize() 的子类都必须显式调用其超类的方法。终结器没有自动链式调用。处理此问题的正确方法如下。

```
protected void finalize() throws Throwable {
    try {
        //...
    } finally {
        super.finalize();
    }
}
```

更昂贵的解决方案是声明一个匿名类，以确保超类的 finalize() 方法一定会运行。此解决方案适用于 public nonfinal 类。"如果子类重写 finalize() 且不显式调用 super.finalize，终结器守护对象会强制调用 super.finalize" [JLS 2005]。

```
public class Foo {
    // The finalizeGuardian object finalizes the outer Foo object
    private final Object finalizeGuardian = new Object() {
        protected void finalize() throws Throwable {
            // Finalize outer Foo object
        }
    };
    ...
}
```

在处理本机代码时，顺序问题可能很危险。例如，如果对象 A 引用对象 B（直接或通过反射），而 B 先被终结，则 A 的终结器可能最终会解引用悬空的本机指针。要对终结器施加显式顺序，请确保在 A 的终结器结束之前 B 保持可达。可以通过在某个全局状态变量中添加对 B 的引用，并在 A 的终结器执行时将其删除来实现这一点。另一种方法是使用 java.lang.ref 引用。

MET12-EX1：如规则 OBJ11-J 所述，类可以使用空 finalize() 来防止终结器攻击。

## 风险评估

不当使用终结器可能导致垃圾回收就绪对象复活，并导致拒绝服务漏洞。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET12-J | 中等 | 可能 | 中等 | P8 | L2 |

**相关漏洞** AXIS2-4163 描述了 Axis Web 服务框架中 finalize() 方法的一个漏洞。终结器在执行自身清理之前错误地调用了 super.finalize()。当垃圾收集器运行时，这会导致 GlassFish 中出现错误。

## 相关指南

- MITRE CWE CWE-586：显式调用 Finalize()
- CWE-583：finalize() 方法声明为 public
- CWE-568：finalize() 方法未调用 super.finalize()

## 参考文献

- [API 2006] finalize()
- [Bloch 2008] 第 7 条。避免使用终结器
- [Blohm 2005]
- [Coomes 2007] "Sneaky" 内存保留
- [Darwin 2004] 第 9.5 节，终结方法
- [Flanagan 2005] 第 3.3 节，销毁和终结对象
- [JLS 2005] §12.6，类实例的终结

## 异常行为 (ERR)

### 规则

| 规则 | 页码 |
|---|---|
| ERR00-J. 不要抑制或忽略受检异常 | 256 |
| ERR01-J. 不允许异常暴露敏感信息 | 263 |
| ERR02-J. 防止记录数据时发生异常 | 268 |
| ERR03-J. 方法失败时恢复先前对象状态 | 270 |
| ERR04-J. 不要在 finally 块中突然退出 | 275 |
| ERR05-J. 不要让受检异常从 finally 块中逃逸 | 277 |
| ERR06-J. 不要抛出未声明的受检异常 | 280 |
| ERR07-J. 不要抛出 RuntimeException、Exception 或 Throwable | 285 |
| ERR08-J. 不要捕获 NullPointerException 或其任何祖先 | 288 |
| ERR09-J. 不允许不可信代码终止 JVM | 296 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR00-J | 低 | 可能 | 中等 | P4 | L3 |
| ERR01-J | 中等 | 可能 | 高 | P4 | L3 |
| ERR02-J | 中等 | 可能 | 高 | P6 | L2 |
| ERR03-J | 低 | 可能 | 高 | P2 | L3 |
| ERR04-J | 低 | 可能 | 中等 | P4 | L3 |
| ERR05-J | 低 | 不太可能 | 中等 | P2 | L3 |
| ERR06-J | 低 | 不太可能 | 高 | P1 | L3 |
| ERR07-J | 低 | 可能 | 中等 | P6 | L2 |
| ERR08-J | 中等 | 可能 | 中等 | P12 | L1 |
| ERR09-J | 低 | 不太可能 | 中等 | P2 | L3 |

### ERR00-J. 不要抑制或忽略受检异常

程序员通常通过使用空或简单的 catch 块来捕获异常，从而抑制受检异常。每个 catch 块必须确保程序仅在保持有效不变量的情况下继续。因此，catch 块必须要么从异常情况中恢复，要么重新抛出异常以允许 try 语句中最近的封闭 catch 子句恢复，要么抛出与 catch 块上下文相适应的异常。

异常会中断应用程序的预期控制流。例如，在 try 块中，抛出异常的点之后出现的任何表达式或语句的任何部分都不会被求值。因此，必须适当处理异常。抑制异常的许多理由都是无效的。例如，当无法指望客户端从根本问题中恢复时，良好的做法是允许异常向外传播，而不是捕获并抑制异常。

## 不合规代码示例

此不合规代码示例仅打印异常的堆栈跟踪。

```
try {
  //...
} catch (IOException ioe) {
  ioe.printStackTrace();
}
```

打印异常的堆栈跟踪对于调试很有用，但由此产生的程序执行相当于抑制异常。打印堆栈跟踪还可能向攻击者泄露有关进程结构和状态的信息。（有关更多信息，请参见规则 ERR01-J。）请注意，尽管此不合规代码示例通过打印堆栈跟踪来响应异常，但随后它会继续执行，仿佛未抛出异常一样。也就是说，应用程序的行为不受抛出异常的影响，只是抛出异常的点之后 try 块中出现的任何表达式或语句都不会被求值。

## 合规解决方案（交互式）

此合规解决方案通过请求用户指定另一个文件名来处理 FileNotFoundException。

```
volatile boolean validFlag = false;
do {
  try {
    // If requested file does not exist, throws FileNotFoundException
    // If requested file exists, sets validFlag to true
    validFlag = true;
  } catch (FileNotFoundException e) {
    // Ask the user for a different file name
  }
} while (validFlag != true);
// Use the file
```

为遵守规则 ERR01-J，应仅允许用户访问用户特定目录中的文件。这可以防止逃逸循环的任何其他 IOException 泄露敏感的文件系统信息。

## 合规解决方案（异常报告器）

对异常情况的适当报告取决于上下文。例如，GUI 应用程序应以图形方式报告异常，例如在错误对话框中。大多数库类应能客观地确定应如何报告异常以保持模块化；它们不能依赖 System.err、任何特定的日志记录器或窗口环境的可用性。因此，希望报告异常的库类应指定其用于报告异常的 API。此合规解决方案同时指定了用于报告异常的接口（导出 report() 方法）和库可使用的默认异常报告器类。异常报告器可以被子类重写。





```java
public interface Reporter {
    public void report(Throwable t);
}

public class ExceptionReporter {

    // Exception reporter that prints the exception
    // to the console (used as default)
    private static final Reporter PrintException = new Reporter() {
        public void report(Throwable t) {
            System.err.println(t.toString());
        }
    };

    // Stores the default reporter.
    // The default reporter can be changed by the user.
    private static Reporter Default = PrintException;

    // Helps change the default reporter back to
    // PrintException in the future
    public static Reporter getPrintException() {
        return PrintException;
    }

    public static Reporter getExceptionReporter() {
        return Default;
    }

    // May throw a SecurityException (which is unchecked)
    public static void setExceptionReporter(Reporter reporter) {
        // Custom permission
        ExceptionReporterPermission perm = new ExceptionReporterPermission("exc.reporter");
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) {
            // Check whether the caller has appropriate permissions
            sm.checkPermission(perm);
        }
        // Change the default exception reporter
        Default = reporter;
    }
}
```

setExceptionReporter() 方法通过限制只有拥有目标为 exc.reporter 的自定义权限 Exception-ReporterPermission 的调用者才能更改异常报告器，从而防止恶意代码安装更详细的报告器，该报告器可能泄露敏感信息或将异常报告发送到不当位置（例如攻击者的计算机）。

```
try {
  // ...
} catch (IOException warning) {
  ExceptionReporter.getExceptionReporter().report(warning);
  // Recover from the exception...
}
```

任何拥有所需权限的客户端代码都可以使用记录错误或提供对话框（或两者兼有）的处理程序来覆盖 Exception-Reporter。例如，使用 Swing 的 GUI 客户端可能需要使用对话框来报告异常：

```
ExceptionReporter.setExceptionReporter(new ExceptionReporter() {
  public void report(Throwable exception) {
    JOptionPane.showMessageDialog(frame,
        exception.toString(),
        exception.getClass().getName(),
        JOptionPane.ERROR_MESSAGE);
  }
});
```

## 合规解决方案（子类化异常报告器并过滤敏感异常）

出于安全原因，有时必须向用户隐藏异常（有关详细信息，请参见规则 ERR01-J）。在这种情况下，一种可接受的方法是子类化 ExceptionReporter 类，并在覆盖默认 report() 方法的同时添加 filter() 方法。

```
class MyExceptionReporter extends ExceptionReporter {
  private static final Logger logger =
      Logger.getLogger("com.organization.Log");

  public static void report(Throwable t) {
    try {
        final Throwable filteredException =
            (t instanceof NonSensitiveException_1) ? t : filter(t);
    } finally {
        // Do any necessary user reporting
        // (show dialog box or send to console)
        if (filteredException instanceof NonSensitiveCommonException) {
            logger.log(Level.FINEST, "Loggable exception occurred", t);
        }
    }
  }

  public static Exception filter(Throwable t) {
    if (t instanceof SensitiveForLoggingException_1) {
        // Do not log sensitive information (blacklist)
        return new SensitiveCommonException();
    }
    // ...
    // Return for reporting to the user
    return new NonSensitiveCommonException();
  }
}
```

report() 方法接受 Throwable 实例，因此会处理所有错误、受检异常和未受检异常。过滤机制基于白名单方法，仅将非敏感异常传播给用户。禁止出现在日志文件中的异常可以以同样的方式进行过滤（有关详细信息，请参见规则 FIO13-J）。这种方法通过报告针对抽象层定制的异常，同时记录低级原因以供将来故障分析，从而提供异常链的优势 [Bloch 2008]。

## 不合规代码示例

如果线程在休眠或等待期间被中断，会抛出 java.lang.InterruptedException。但是，Runnable 接口的 run() 方法不能抛出受检异常，必须处理 InterruptedException。这个不合规代码示例捕获并抑制了 InterruptedException。

```
class Foo implements Runnable {
    public void run() {
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            // Ignore
        }
    }
}
```

这段代码阻止了 run() 方法的调用者确定是否发生了中断异常。因此，调用方方法（如 Thread.start()）无法针对该异常采取行动 [Goetz 2006a]。同样，如果此代码在其自身线程中被调用，将阻止调用线程知道该线程已被中断。

## 合规解决方案

这个合规解决方案捕获 InterruptedException，并通过在当前线程上调用 interrupt() 方法来恢复中断状态。

```
class Foo implements Runnable {
    public void run() {
        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        }
    }
}
```

因此，调用方法（或来自调用线程的代码）可以确定已发出中断 [Goetz 2006a]。

## 例外

ERR00J-EX0：在释放资源期间发生的异常可以被抑制，前提是未能释放资源不会影响未来的程序行为。释放资源的示例包括关闭文件、网络套接字、关闭线程等等。此类资源通常在 catch 或 finally 块中释放，并在后续执行中不再重用。因此，该异常无法通过资源耗尽以外的任何途径影响未来的程序行为。当资源耗尽得到妥善处理时，清理并记录异常以供将来改进就足够了；在这种情况下，不需要额外的错误处理。

ERR00-EX1：当在特定抽象级别无法从异常情况中恢复时，该级别的代码不得处理该异常情况。在这种情况下，必须抛出适当的异常，以便更高级别的代码可以捕获该异常情况并尝试恢复。这种情况最常见的实现是省略 catch 块，允许异常正常传播：

```
// When recovery is possible at higher levels
private void doSomething() throws FileNotFoundException {
  // Requested file does not exist; throws FileNotFoundException
  // Higher level code can handle it by displaying a
  // dialog box and asking the user for the file name
}
```

某些 API 可能会限制特定方法可抛出的异常。在这种情况下，可能需要捕获异常，并将其包装在允许的异常中，或将其转换为允许的异常之一。

```
public void myMethod() throws MyProgramException {
  // ...
  try {
    // Requested file does not exist
    // User is unable to supply the file name
  } catch (FileNotFoundException e) {
    throw new MyProgramException(e);
  }
  // ...
}
```

或者，当更高级别的代码也无法从特定异常中恢复时，可以将受检异常包装在未受检异常中并重新抛出。

ERR00-EX2：在扩展 Thread 类时，可以捕获并抑制 InterruptedException [Goetz 2006a]。实现线程中断策略的代码也可以抑制中断请求 [Goetz 2006a, p. 143]。





## 风险评估

忽略或抑制异常可能导致程序状态不一致。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR00-J | 低 | 可能 | 中等 | P4 | L3 |

## 自动化检测

检测被抑制的异常很简单。准确确定哪些具体情况违反了此规则、哪些情况是对此规则的允许例外是不可行的。启发式方法可能有效。

## 相关漏洞

AMQ-1272描述了ActiveMQ服务中的一个漏洞。当ActiveMQ从Stomp客户端接收到无效用户名和密码时，会生成一个安全异常，但随后被忽略，导致客户端保持连接并拥有对ActiveMQ的完全不受限制的访问权限。

## 相关准则

- MITRE CWE CWE-390. 检测无操作的错误条件

## 参考文献

- [Bloch 2008] 第65条。不要忽略异常；第62条。记录每个方法抛出的所有异常
- [Goetz 2006a] 5.4，阻塞和可中断方法
- [JLS 2005] 第11章，异常

### ERR01-J. 不允许异常暴露敏感信息

在传播异常时未能过滤敏感信息，通常会导致信息泄露，这可能帮助攻击者开发进一步的利用方法。攻击者可以构造输入参数来暴露应用程序的内部结构和机制。异常消息文本和异常类型都可能泄露信息。例如，FileNotFoundException消息会泄露文件系统布局的信息，而异常类型会揭示请求的文件不存在。

此规则既适用于服务器端应用程序，也适用于客户端。攻击者不仅可以从易受攻击的Web服务器中获取敏感信息，还可以从使用易受攻击的Web浏览器的受害者那里获取。2004年，Schönefeld发现了Opera v7.54 Web浏览器的一个利用方法，攻击者可以在小程序中使用sun.security.krb5.Credentials类作为神谕，以“检索当前登录用户的名称，并从抛出的java.security.AccessControlException提供的信息中解析其主目录”[Schönfeld 2004]。

- https://issues.apache.org/jira/browse/AMQ-1272

所有异常都会泄露可能帮助攻击者对系统实施拒绝服务（DoS）攻击的信息。因此，程序必须过滤可能跨越信任边界传播的异常消息和异常类型。下表列出了几个有问题的异常：

| 异常名称 | 信息泄露或威胁描述 |
| :--- | :--- |
| java.io.FileNotFoundException | 底层文件系统结构，用户名枚举 |
| java.sql.SQLException | 数据库结构，用户名枚举 |
| java.net.BindException | 当不受信任的客户端可以选择服务器端口时，枚举开放端口 |
| java.util.ConcurrentModificationException | 可能提供关于线程不安全代码的信息 |
| javax.naming.InsufficientResourcesException | 服务器资源不足（可能有助于DoS） |
| java.util.MissingResourceException | 资源枚举 |
| java.util.jar.JarException | 底层文件系统结构 |
| java.security.acl.NotOwnerException | 所有者枚举 |
| java.lang.OutOfMemoryError | DoS |
| java.lang.StackOverflowError | DoS |

打印堆栈跟踪也可能导致无意中向攻击者泄露进程结构和状态的信息。当在控制台中运行的Java程序因未捕获的异常而终止时，异常的消息和堆栈跟踪会显示在控制台上；堆栈跟踪本身可能会泄露程序内部结构的敏感信息。因此，命令行程序绝不能因未捕获的异常而中止。

### 不合规代码示例（异常消息和类型泄露）

在这个不合规的代码示例中，程序必须读取用户提供的文件，但文件系统的内容和布局是敏感的。程序接受文件名作为输入参数，但未能防止任何产生的异常呈现给用户。

```java
class ExceptionExample {
    public static void main(String[] args) throws FileNotFoundException {
      // Linux stores a user's home directory path in
      // the environment variable $HOME, Windows in %APPDATA%
      FileInputStream fis =
        new FileInputStream(System.getenv("APPDATA") + args[0]);
    }
}
```

当请求的文件不存在时，FileInputStream构造函数会抛出FileNotFoundException，这允许攻击者通过反复向程序传递虚构的路径名来重建底层文件系统。

### 不合规代码示例（包装并重新抛出敏感异常）

这个不合规的代码示例记录异常，然后在重新抛出之前将其包装在一个更通用的异常中。

```java
try {
  FileInputStream fis =
    new FileInputStream(System.getenv("APPDATA") + args[0]);
} catch (FileNotFoundException e) {
  // Log the exception
  throw new IOException("Unable to retrieve file", e);
}
```

即使记录的异常对用户不可访问，原始异常仍然具有信息性，攻击者可以利用它来发现关于文件系统布局的敏感信息。

请注意，此示例也违反了规则FIO04-J，因为它未在finally块中关闭输入流。后续代码示例也为了简洁省略了此finally块。

### 不合规代码示例（清理后的异常）

这个不合规的代码示例记录异常并抛出一个不包装FileNotFoundException的自定义异常。

```java
class SecurityIOException extends IOException {/* ... */};
try {
    FileInputStream fis =
        new FileInputStream(System.getenv("APPDATA") + args[0]);
} catch (FileNotFoundException e) {
    // Log the exception
    throw new SecurityIOException();
}
```

虽然与之前的不合规代码示例相比，此异常泄露有用信息的可能性较低，但它仍然揭示了指定文件无法读取。更具体地说，程序对不存在的文件路径的反应与对有效路径的反应不同，攻击者仍然可以从该程序的行为中推断关于文件系统的敏感信息。未能限制用户输入会使系统面临暴力攻击的风险，攻击者通过发出共同覆盖可能文件名空间的查询来发现有效的文件名。导致程序返回清理后异常的文件名表示不存在的文件，而不返回异常的文件名则揭示现有文件。

### 合规解决方案（安全策略）

这个合规解决方案实施了以下策略：只有位于c:\homepath的文件才能由用户打开，且用户不得发现该目录外文件的任何信息。当文件无法打开或文件不在正确目录中时，该解决方案会发出简短的错误消息。关于c:\homepath外文件的任何信息都会被隐藏。

该合规解决方案还使用File.getCanonicalFile()方法对文件进行规范化，以简化后续的路径名比较（参见规则IDS02-J）。

```java
class ExceptionExample {
    public static void main(String[] args) {
        File file = null;
        try {
            file = new File(System.getenv("APPDATA") +
                    args[0]).getCanonicalFile();
            if (!file.getPath().startsWith("c:\\homepath")) {
                System.out.println("Invalid file");
                return;
            }
        } catch (IOException x) {
            System.out.println("Invalid file");
            return;
        }

        try {
            FileInputStream fis = new FileInputStream(file);
        } catch (FileNotFoundException x) {
            System.out.println("Invalid file");
            return;
        }
    }
}
```

### 合规解决方案（受限输入）

这个合规解决方案在以下策略下运行：只有c:\homepath\file1和c:\homepath\file2被允许由用户打开。

它还捕获Throwable，如异常ERR08-EX0所允许。它使用规则ERR00-J中描述的MyExceptionReporter类，该类过滤任何产生的异常中的敏感信息。

```java
class ExceptionExample {
    public static void main(String[] args) {
        FileInputStream fis = null;
        try {
            switch (Integer.valueOf(args[0])) {
            case 1:
                fis = new FileInputStream("c:\\homepath\\file1");
                break;
            case 2:
                fis = new FileInputStream("c:\\homepath\\file2");
                break;
            // ...
            default:
                System.out.println("Invalid option");
                break;
            }
        } catch (Throwable t) {
            MyExceptionReporter.report(t); // Sanitize
        }
    }
}
```





合规解决方案必须确保诸如 `java.security.AccessControlException` 和 `java.lang.SecurityException` 之类的安全异常继续被适当地记录和清理。有关更多信息，请参见规则 ERR02-J。规则 ERR00-J 中的 MyExceptionReporter 类演示了这种记录和清理的可接受方法。

为了可扩展性，应将 switch 语句替换为从整数到有效文件名的某种映射，或者至少是表示有效文件的枚举类型。

### 风险评估

除非小心限制信息披露，否则异常可能会无意中泄露敏感信息。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR01-J | 中等 | 可能 | 高 | P4 | L3 |

### 相关漏洞

CVE-2009-2897 描述了 SpringSource Hyperic HQ 几个版本中的多个跨站点脚本（XSS）漏洞。这些漏洞允许远程攻击者通过数值参数的无效值注入任意 Web 脚本或 HTML。它们通过输入几个无效数值参数到 Web 界面而导致的未捕获 `java.lang.NumberFormatException` 异常来演示。

### 相关准则

- C++ 安全编码标准：ERR12-CPP。不允许异常传输敏感信息
- MITRE CWE：CWE-209。通过错误消息泄露信息
- MITRE CWE：CWE-600。Servlet 中的未捕获异常
- MITRE CWE：CWE-497。将系统数据暴露给未授权的控制域

### 参考文献

- [Gong 2003] 9.1，安全异常

### ERR02-J. 防止记录数据时发生异常

在记录进行过程中抛出的异常可能会阻止成功记录，除非采取特别注意。未能考虑记录过程中的异常可能会导致安全漏洞，例如允许攻击者通过阻止关键安全异常被记录来隐藏它们。因此，程序必须确保即使在记录过程中抛出异常，数据记录也能继续正确运行。

### 不合规代码示例

此不合规代码示例将关键安全异常写入标准错误流。

```
try {
    // ...
} catch (SecurityException se) {
    System.err.println(se);
    // Recover from exception
}
```

将此类异常写入标准错误流对于记录目的来说是不够的。首先，标准错误流可能已耗尽或关闭，从而阻止记录后续异常。其次，标准错误流的信任级别可能不足以记录某些安全关键异常或错误，而不会泄露敏感信息。如果在写入安全异常时发生 I/O 错误，catch 块将抛出 IOException，关键安全异常将丢失。最后，攻击者可能伪装异常，使其与其他几个无害的异常一起发生。

同样，使用 Console.printf()、System.out.print*() 或 Throwable.printStackTrace() 输出安全异常也构成对本规则的违反。

### 合规解决方案

此合规解决方案使用 java.util.logging.Logger，即 JDK 1.4 及更高版本提供的默认日志记录 API。使用其他合规日志记录机制（例如 log4j）也是允许的。

```
try {
    // ...
} catch (SecurityException se) {
    logger.log(Level.SEVERE, se);
    // Recover from exception
}
```

通常，整个程序只需要一个记录器。

### 风险评估

数据记录期间抛出的异常可能导致数据丢失并可能隐藏安全问题。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR02-J | 中等 | 很可能 | 高 | P6 | L2 |

### 相关漏洞

HARMONY-5981 描述了 Java HARMONY 实现中的一个漏洞。在此实现中，FileHandler 类可以接收日志消息，但如果一个线程关闭关联文件，第二个线程在尝试记录消息时会抛出异常。

2. https://issues.apache.org/jira/browse/HARMONY-5981

### 参考文献

- [API 2006] 类 Logger
- [JLS 2005] 第 11 章，异常
- [Ware 2008]

### ERR03-J. 方法失败时恢复先前对象状态

一般来说，对象应该——安全关键对象必须——在出现异常情况时保持一致状态。维护对象一致性的常见技术包括

- 输入验证（例如，对方法参数）
- 重新排序逻辑，以便可能导致异常情况的代码在对象被修改之前执行
- 在发生故障时使用回滚
- 对对象的临时副本执行所需操作，并且仅在成功完成后才将更改提交到原始对象
- 完全避免修改对象的需要

### 不合规代码示例

此不合规代码示例显示了一个 Dimensions 类，该类包含三个内部属性，即矩形盒子的长度、宽度和高度。getVolumePackage() 方法旨在返回在考虑包装材料后容纳盒子所需的总体积，包装材料会在每个边的尺寸上增加 2 个单位。输入验证期间会拒绝盒子尺寸（不包括包装材料）的非正值。任何尺寸都不能大于 10。另外，对象的重量作为参数传入，且不能超过 20 个单位。

考虑重量超过 20 个单位的情况。这会导致 IllegalArgumentException，由自定义错误报告程序拦截。虽然在没有此异常的情况下逻辑会恢复对象的原始状态，但回滚代码在发生异常时无法执行。因此，后续对 getVolumePackage() 的调用会产生错误结果。

```
class Dimensions {
private int length;
private int width;
private int height;
static public final int PADDING = 2;
static public final int MAX_DIMENSION = 10;

public Dimensions(int length, int width, int height) {
this.length = length;
this.width = width;
this.height = height;
}

protected int getVolumePackage(int weight) {
length += PADDING;
width += PADDING;
height += PADDING;

try {
if (length <= PADDING || width <= PADDING || height <= PADDING || length > MAX_DIMENSION + PADDING
|| width > MAX_DIMENSION + PADDING || height > MAX_DIMENSION + PADDING || weight <= 0 ||
weight > 20) {
throw new IllegalArgumentException();
}
// 12 * 12 * 12 = 1728
int volume = length * width * height;
// Revert
length -= PADDING; width -= PADDING; height -= PADDING;
return volume;
} catch (Throwable t) {
MyExceptionReporter mer = new MyExceptionReporter();
mer.report(t); // Sanitize
return -1; // Non-positive error code
}
}
}
```

```
public static void main(String[] args) {
    Dimensions d = new Dimensions(10, 10, 10);
    // Prints -1 (error)
    System.out.println(d.getVolumePackage(21));
    // Prints 2744 instead of 1728
    System.out.println(d.getVolumePackage(19));
}
```

异常 ERR00-EX0 允许此 catch 子句，因为它充当一般过滤器，将异常传递给 MyExceptionReporter 类，该类专门用于安全地报告异常，如规则 ERR00-J 所建议。虽然此代码仅抛出 IllegalArgumentException，但 catch 子句足够通用，可以处理任何异常，以防 try 块被修改为抛出其他异常。

### 合规解决方案（回滚）

此合规解决方案用在发生异常时恢复先前对象状态的代码替换了 getVolumePackage() 方法中的 catch 块。

```
// ...
} catch (Throwable t) {
    MyExceptionReporter mer = new MyExceptionReporter();
    // Sanitize
    mer.report(t);
    // Revert
    length -= PADDING; width -= PADDING; height -= PADDING;
    return -1;
}
```

### 合规解决方案（Finally 子句）

此合规解决方案使用 finally 子句执行回滚，保证无论是否发生错误都会执行回滚。

```
protected int getVolumePackage(int weight) {
    length += PADDING;
    width += PADDING;
    height += PADDING;
    try {
        if (length <= PADDING || width <= PADDING || height <= PADDING ||
            length > MAX_DIMENSION + PADDING ||
```



```
width > MAX_DIMENSION + PADDING ||
height > MAX_DIMENSION + PADDING ||
weight < 0 || weight > 20) {
  throw new IllegalArgumentException();
}

int volume = length * width * height; // 12 * 12 * 12 = 1728
return volume;
} catch (Throwable t) {
MyExceptionReporter mer = new MyExceptionReporter();
mer.report(t); // Sanitize
return -1; // Non-positive error code
finally {
// Revert
length -= PADDING; width -= PADDING; height -= PADDING;
}
}
```

### 合规解决方案（输入验证）

这个合规解决方案通过在修改对象状态之前执行输入验证，改进了之前的解决方案。请注意，try 块仅包含可能抛出异常的语句；所有其他语句都已移出 try 块。

```
protected int getVolumePackage(int weight) {
  try {
  if (length <= 0 || width <= 0 || height <= 0 ||
  length > MAX_DIMENSION || width > MAX_DIMENSION ||
  height > MAX_DIMENSION ||
  weight <= 0 || weight > 20) {
  throw new IllegalArgumentException(); // Validate first
  }
  } catch (Throwable t) {
  MyExceptionReporter mer = new MyExceptionReporter();
  mer.report(t); // Sanitize
  return -1;
  }

  length += PADDING;
  width += PADDING;
  height += PADDING;

  int volume = length * width * height;
  length -= PADDING; width -= PADDING; height -= PADDING;
  return volume;
  }
```

### 合规解决方案（未修改对象）

这个合规解决方案避免了修改对象的需要。对象的状态无法变得不一致，因此回滚也是不必要的。这种方法优于修改对象的解决方案，但对于复杂代码可能不可行。

```
protected int getVolumePackage(int weight) {
    try {
        if (length <= 0 || width <= 0 || height <= 0 ||
            length > MAX_DIMENSION || width > MAX_DIMENSION ||
            height > MAX_DIMENSION || width <= 0 || weight > 20) {
            throw new IllegalArgumentException(); // Validate first
        }
    } catch (Throwable t) {
        MyExceptionReporter mer = new MyExceptionReporter();
        mer.report(t); // Sanitize
        return -1;
    }

    int volume = (length + PADDING) * (width + PADDING) *
                 (height + PADDING);
    return volume;
}
```

### 风险评估

方法失败时未能恢复对象的先前状态，可能会导致对象处于不一致状态，并可能违反所需的状态不变量。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR03-J | 低 | 可能 | 高 | P2 | L3 |

相关漏洞 CVE-2008-0002 描述了 Apache Tomcat 几个版本中的一个漏洞。如果在参数处理期间发生异常，程序可能会停留在错误请求的上下文中，这可能允许远程攻击者获取敏感信息。在处理期间断开与 Tomcat 的连接可以触发异常。

### 相关指南

MITRE CWE CWE-460。抛出异常时的不当清理

### 参考文献

[Bloch 2008] 第 64 条。努力实现失败原子性

### ERR04-J. 不要从 finally 块中突然退出

永远不要在 finally 块中使用 return、break、continue 或 throw 语句。当程序执行进入带有 finally 块的 try 块时，无论 try 块（或任何关联的 catch 块）是否执行完毕，finally 块始终会执行。导致 finally 块突然终止的语句也会导致 try 块突然终止，并因此抑制从 try 或 catch 块抛出的任何异常 [JLS 2005]。

### 不合规代码示例

在这个不合规代码示例中，finally 块由于块中的 return 语句而突然完成。

```
class TryFinally {
  private static boolean doLogic() {
    try {
      throw new IllegalStateException();
    } finally {
      System.out.println("logic done");
      return true;
    }
  }
}
```

IllegalStateException 被由 return 语句导致的 finally 块突然终止所抑制。

### 合规解决方案

这个合规解决方案从 finally 块中删除了 return 语句。

```
class TryFinally {
  private static boolean doLogic() {
    try {
      throw new IllegalStateException();
    } finally {
      System.out.println("logic done");
    }
    // Any return statements must go here;
    // applicable only when exception is thrown conditionally
  }
}
```

### 例外

ERR04-EX0：目标位于 finally 块内的控制流语句是完全可接受的。

例如，以下代码不违反此规则，因为 break 语句退出 while 循环，但不退出 finally 块。

```
class TryFinally {
    private static boolean doLogic() {
        try {
            throw new IllegalStateException();
        } finally {
            int c;
            try {
                while (((c = input.read()) != -1) {
                    if (c > 128) {
                        break;
                    }
                }
            } catch (IOException x) {
                // forward to handler
            }
            System.out.println("logic done");
        }
        // Any return statements must go here;
        // applicable only when exception is thrown conditionally
    }
}
```

### 风险评估

从 finally 块突然退出会掩盖关联 try 和 catch 块内抛出的任何异常。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR04-J | 低 | 可能 | 中等 | P4 | L3 |

### 相关指南

MITRE CWE CWE-459。清理不完整 CWE-584。finally 块内的 return

### 参考文献

- [Bloch 2005a] 谜题 36。犹豫不决
- [Chess 2007] 8.2，管理异常，“消失的异常”
- [JLS 2005] §14.20.2，try-catch-finally 的执行

### ERR05-J. 不要让受检异常从 finally 块中逃逸

从 finally 块内部调用的方法可以抛出异常。未能捕获和处理此类异常会导致整个 try 块突然终止。这会导致在 try 块中抛出的任何异常丢失，阻止任何可能的恢复方法处理该特定问题。此外，与异常相关的控制转移可能会阻止执行 finally 块中抛出异常的点之后出现的任何表达式或语句。因此，程序必须适当处理从 finally 块内部抛出的受检异常。允许受检异常从 finally 块逃逸也违反了规则 ERR04-J。

### 不合规代码示例

这个不合规代码示例包含一个关闭读取器对象的 finally 块。程序员错误地假设 finally 块中的语句不会抛出异常，因此未能适当处理可能出现的任何异常。

```
public class Operation {
    public static void doOperation(String some_file) {
        // ... code to check or set character encoding ...
        try {
            BufferedReader reader =
                new BufferedReader(new FileReader(some_file));
            try {
                // Do operations
            } finally {
                reader.close();
                // ... Other cleanup code ...
            }
        } catch (IOException x) {
            // Forward to handler
        }
    }
}
```

close() 方法可以抛出 IOException，如果抛出，将阻止执行任何后续清理语句。编译器未能诊断出此问题，因为任何 IOException 都会被外部 catch 块捕获。此外，来自 close() 操作的异常可以掩盖在执行 do operations 块期间抛出的任何异常，阻止适当恢复。

### 合规解决方案（在 finally 块中处理异常）

这个合规解决方案在 finally 块内将 close() 方法调用封装在其自身的 try-catch 块中。因此，潜在的 IOException 可以在不允许其进一步传播的情况下进行处理。

```
public class Operation {
  public static void doOperation(String some_file) {
    // ... code to check or set character encoding ...
    try {
      BufferedReader reader =
          new BufferedReader(new FileReader(some_file));
      try {
        // Do operations
      } finally {
        reader.close();
      }
    } catch (IOException ie) {
      // Forward to handler
    } // ... Other clean-up code ...
  } catch (IOException x) {
    // Forward to handler
  }
}
```

### 合规解决方案（Java 1.7：try-with-resources）

Java 1.7 引入了一种名为 try-with-resources 的新功能，可在发生错误时自动关闭某些资源。这个合规解决方案使用 try-with-resources 来正确关闭文件。





```java
public class Operation {
    public static void doOperation(String some_file) {
        // ... code to catch or set character encoding ...
        try ( // try-with-resources
        BufferedReader reader =
            new BufferedReader(new FileReader(some_file))) {
            // do operations
        } catch (IOException ex) {
            System.err.println("thrown exception: " + ex.toString());
            Throwable[] suppressed = ex.getSuppressed();
            for (int i = 0; i < suppressed.length; i++) {
                System.err.println("suppressed exception: "
                    + suppressed[i].toString());
            }
        }
        // Forward to handler
    }

    public static void main(String[] args) {
        if (args.length < 1) {
            System.out.println("Please supply a path as an argument");
            return;
        }
        doOperation(args[0]);
    }
}
```

当 doOperation() 方法的 try 块中发生 IOException 时，它会被 catch 块捕获并作为抛出的异常打印。这包括创建 BufferedReader 时发生的异常。在关闭 reader 时发生 IOException 时，该异常也会被 catch 块捕获并作为抛出的异常打印。如果 try 块和关闭 reader 都抛出 IOException，catch 子句会捕获这两个异常，并将 try 块异常作为抛出的异常打印。关闭异常会被抑制并作为抑制的异常打印。在所有情况下，reader 都会被安全关闭。

## 风险评估

在 finally 块中未能处理异常可能会导致意外结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR05-J | 低 | 不大 | 中等 | P2 | L3 |

## 相关指南

- MITRE CWE CWE-460. 抛出异常时的不当清理
- CWE-584. finally 块内的返回
- CWE-248. 未捕获的异常
- CWE-705. 不正确的控制流作用域

## 参考文献

- [Bloch 2005a] 谜题 41. 字段与流
- [Chess 2007] 8.3, 防止资源泄漏 (Java)
- [Harold 1999]
- [J2SE 2011] try-with-resources 语句

### ERR06-J. 不要抛出未声明的受检异常

Java 要求每个方法都必须处理其执行期间可能抛出的每个受检异常，要么在 try-catch 块中处理该异常，要么声明该异常可以通过方法传播出去（通过 throws 子句）。不幸的是，存在一些允许在运行时抛出未声明的受检异常的技术。此类技术会挫败调用方方法使用 throws 子句来确定被调用方法可能传播出去的完整受检异常集合的能力。因此，不得使用此类技术来抛出未声明的受检异常。

## 不符合规范的代码示例 (Class.newInstance())

此不符合规范的代码示例会抛出未声明的受检异常。undeclaredThrow() 方法接受一个 Throwable 参数，并调用一个会抛出该参数但不声明它的函数。虽然 undeclaredThrow() 捕获了函数声明可能抛出的任何异常，但它仍会抛出给定的参数，而不考虑该参数是否是声明的异常之一。

此不符合规范的代码示例也违反了规则 ERR07-J。但是，由于例外 ERR08-EX0，它不违反规则 ERR08-J。java.lang.Class.newInstance() 的默认构造函数抛出的任何受检异常都会传播到调用方，尽管 Class.newInstance() 声明它只抛出 InstantiationException 和 IllegalAccessException。此不符合规范的代码示例演示了一种使用 Class.newInstance() 抛出任意受检和未受检异常的方法。

```java
public class NewInstance {
    private static Throwable throwable;

    private NewInstance() throws Throwable {
        throw throwable;
    }

    public static synchronized void undeclaredThrow(Throwable throwable) {
        // These exceptions should not be passed
        if (throwable instanceof IllegalAccessException ||
            throwable instanceof InstantiationException) {
            // Unchecked, no declaration required
            throw new IllegalArgumentException();
        }
        NewInstance.throwable = throwable;
        try {
            // next line throws the Throwable argument passed in above,
            // even though the throws clause of class.newInstance fails
            // to declare that this may happen
            NewInstance.class.newInstance();
        } catch (InstantiationException e) { /* unreachable */
        } catch (IllegalAccessException e) { /* unreachable */
        } finally { // Avoid memory leak
            NewInstance.throwable = null;
        }
    }
}

public class UndeclaredException {
    public static void main(String[] args) {
        // No declared checked exceptions
        NewInstance.undeclaredThrow(
            new Exception("Any checked exception"));
    }
}
```

## 不符合规范的代码示例 (Class.newInstance() 变通方法)

当程序员希望捕获并处理可能的未声明受检异常时，编译器拒绝相信在特定上下文中会抛出任何此类异常。此不符合规范的代码示例试图捕获 Class.newInstance() 抛出的未声明受检异常。它捕获 Exception 并动态检查捕获的异常是否是可能的受检异常的实例（仔细重新抛出所有其他异常）。

```java
public static void main(String[] args) {
    try {
        NewInstance.undeclaredThrow(
            new IOException("Any checked exception"));
    } catch (Throwable e) {
        if (e instanceof IOException) {
            System.out.println("IOException occurred");
        } else if (e instanceof RuntimeException) {
            throw (RuntimeException) e;
        } else {
            // forward to handler
        }
    }
}
```

## 符合规范的解决方案 (Constructor.newInstance())

此符合规范的解决方案使用 java.lang.reflect.Constructor.newInstance() 而不是 Class.newInstance()。Constructor.newInstance() 方法将构造函数内部抛出的任何异常包装为名为 InvocationTargetException 的受检异常。

```java
public static synchronized void undeclaredThrow(Throwable throwable) {
    // These exceptions should not be passed
    if (throwable instanceof IllegalAccessException ||
        throwable instanceof InstantiationException) {
        // Unchecked, no declaration required
        throw new IllegalArgumentException();
    }
    NewInstance.throwable = throwable;
    try {
        Constructor constructor =
            NewInstance.class.getConstructor(new Class<?>[0]);
        constructor.newInstance();
    } catch (InstantiationException e) { /* unreachable */
    } catch (IllegalAccessException e) { /* unreachable */
    } catch (InvocationTargetException e) {
        System.out.println("Exception thrown: "
            + e.getCause().toString());
    } finally { // Avoid memory leak
        NewInstance.throwable = null;
    }
}
```

## 不符合规范的代码示例 (sun.misc.Unsafe)

此不符合规范的代码示例不安全，既因为它可以抛出未声明的受检异常，也因为它使用了 sun.misc.Unsafe 类。所有 sun.* 类都不受支持且未记录，因为使用它们可能导致可移植性和向后兼容性问题。

由引导类加载器加载的类具有调用静态工厂方法 Unsafe.getUnsafe() 所需的权限。在不修改 sun.boot.class.path 系统属性的情况下，安排由引导类加载器加载任意类可能会很困难。但是，另一种获取访问权限的方法是通过反射更改持有 Unsafe 实例的字段的可访问性。这仅在当前安全管理器允许时才有效（这将违反规则 ENV03-J）。在获得 Unsafe 访问权限后，程序可以通过调用 Unsafe.throwException() 方法抛出未声明的受检异常。

```java
import java.io.IOException;
import java.lang.reflect.Field;
import sun.misc.Unsafe;

public class UnsafeCode {
    public static void main(String[] args)
        throws SecurityException, NoSuchFieldException,
        IllegalArgumentException, IllegalAccessException {
        Field f = Unsafe.class.getDeclaredField("theUnsafe");
        f.setAccessible(true);
        Unsafe u = (Unsafe) f.get(null);
        u.throwException(
            new IOException("No need to declare this checked exception"));
    }
}
```





## 非合规代码示例（通用异常）

带有参数化异常声明的泛型类型的未检查强制转换也可能导致意外的受检异常。除非警告被抑制，否则编译器会诊断所有此类强制转换。

```java
interface Thr<EXC extends Exception> {
    void fn() throws EXC;
}

public class UndeclaredGen {
    static void undeclaredThrow() throws RuntimeException {
        @SuppressWarnings("unchecked") // Suppresses warnings
        Thr<RuntimeException> thr = (Thr<RuntimeException>)(Thr)
            new Thr<IOException>() {
                public void fn() throws IOException {
                    throw new IOException();
                }
            };
        thr.fn();
    }

    public static void main(String[] args) {
        undeclaredThrow();
    }
}
```

## 非合规代码示例（Thread.stop(Throwable)）

根据 Java API [API 2006]，类 Thread：

[Thread.stop()] 可用于生成其目标线程无法处理的异常（包括线程在没有此方法的情况下不可能抛出的受检异常）。例如，以下方法在行为上与 Java 的 throw 操作相同，但绕过了编译器试图保证调用方法已声明其可能抛出的所有受检异常的尝试：

```java
static void sneakyThrow(Throwable t) {
    Thread.currentThread().stop(t);
}
```

请注意，Thread.stop() 的两个版本都已弃用，因此此代码也违反了规则 MET02-J。

## 非合规代码示例（字节码操纵）

还可以反汇编一个类，删除任何声明的受检异常，然后重新组装该类，以便在使用该类时在运行时抛出受检异常 [Roubtsov 2003a]。针对声明受检异常的类进行编译并在运行时提供缺少该声明的类，也可能导致未声明的受检异常。通过精心构造的 sun.corba.Bridge 类使用也可能产生未声明的受检异常。所有这些做法都违反了此规则。

## 风险评估

未能记录未声明的受检异常可能导致调用者无法处理的受检异常，从而违反安全属性。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR06-J | 低 | 不太可能 | 高 | P1 | L3 |

## 相关指南

- MITRE CWE CWE-703. 对异常条件的不当检查或处理 CWE-248. 未捕获的异常

## 参考文献

- [Bloch 2008] 项目 2. 面对许多构造函数参数时考虑使用构建器
- [Goetz 2004b]
- [JLS 2005] 第 11 章，异常
- [Roubtsov 2003a]
- [Schwarz 2004]
- [Venners 2003] 受检异常的可扩展性

### ERR07-J. 不要抛出 RuntimeException、Exception 或 Throwable

方法不得抛出 RuntimeException、Exception 或 Throwable。处理这些异常需要捕获 RuntimeException，而规则 ERR08-J 禁止这样做。此外，抛出 RuntimeException 可能导致微妙的错误；例如，调用者无法检查异常以确定抛出原因，因此无法尝试恢复。

方法可以抛出从 Exception 或 RuntimeException 派生的特定异常。请注意，为单个 throw 语句专门构建异常类是允许的。

## 非合规代码示例

此非合规代码示例中的 isCapitalized() 方法接受一个字符串，当字符串由大写字母后跟小写字母组成时返回 true。当传入 null 字符串参数时，该方法还会抛出 RuntimeException。

```java
boolean isCapitalized(String s) {
if (s == null) {
throw new RuntimeException("Null String");
}
if (s.equals("")) {
return true;
}
String first = s.substring(0, 1);
String rest = s.substring(1);
return (first.equals(first.toUpperCase()) &&
rest.equals(rest.toLowerCase()));
}
```

调用方法也必须违反规则 ERR08-J 才能确定是否抛出了 RuntimeException。

## 合规解决方案

此合规解决方案抛出 NullPointerException 以表示特定的异常条件。

```java
boolean isCapitalized(String s) {
if (s == null) {
throw new NullPointerException();
}
if (s.equals("")) {
return true;
}
String first = s.substring(0, 1);
String rest = s.substring(1);
return (first.equals(first.toUpperCase()) &&
rest.equals(rest.toLowerCase()));
}
```

请注意，null 检查是多余的；如果将其删除，随后对 s.equals("") 的调用在 s 为 null 时会抛出 NullPointerException。但是，null 检查明确指示了程序员的意图。更复杂的代码可能需要显式测试不变量和适当的 throw 语句。

## 非合规代码示例

此非合规代码示例在 doSomething() 方法声明的 throws 子句中指定了 Exception 类。

```java
private void doSomething() throws Exception {
//...
}
```

## 合规解决方案

此合规解决方案在 doSomething() 方法声明的 throws 子句中声明了一个更具体的异常类。

```java
private void doSomething() throws IOException {
//...
}
```

## 例外

ERR07-J-EX0：为符合安全策略而清理异常的类被允许将特定异常转换为更通用的异常。这种转换在某些情况下可能导致抛出 RuntimeException、Exception 或 Throwable，具体取决于安全策略的要求。

## 风险评估

抛出 RuntimeException、Exception 或 Throwable 阻止类捕获预期异常而不同时捕获其他非预期异常。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR07-J | 低 | 可能 | 中等 | P6 | L2 |

## 相关指南

- MITRE CWE CWE-397. 通用异常的 throws 声明

## 参考文献

- [Goetz 2004b]
- [Tutorials 2008] 未检查异常——争议

### ERR08-J. 不要捕获 NullPointerException 或其任何祖先

程序不得捕获 java.lang.NullPointerException。运行时抛出的 NullPointerException 异常表明存在必须在应用程序代码中修复的底层空指针解引用（有关更多信息，请参见规则 EXP01-J）。通过捕获 NullPointerException 而不是修复底层问题来处理底层空指针解引用，出于多种原因是不合适的。首先，捕获 NullPointerException 相比仅添加必要的 null 检查会增加显著更多的性能开销 [Bloch 2008]。其次，当 try 块中的多个表达式都可能抛出 NullPointerException 时，很难或不可能确定哪个表达式对异常负责，因为 NullPointerException 块会处理 try 块中任何位置抛出的任何 NullPointerException。第三，抛出 NullPointerException 后，程序很少仍处于预期且可用的状态。在先捕获并记录（或更糟的是，抑制）异常后尝试继续执行很少成功。

同样，程序不得捕获 RuntimeException、Exception 或 Throwable。几乎没有任何方法能够处理所有可能的运行时异常。当方法捕获 RuntimeException 时，它可能会收到设计者未预料的异常，包括 NullPointerException 和 ArrayIndexOutOfBoundsException。许多 catch 子句只是记录或忽略封装的异常条件并尝试恢复正常执行；这种做法通常违反规则 ERR00-J。运行时异常通常表明程序中应由开发者修复的错误，并且经常导致控制流漏洞。

## 非合规代码示例（NullPointerException）

此非合规代码示例定义了一个 isName() 方法，该方法接受一个 String 参数，如果给定字符串是有效名称则返回 true。有效名称定义为由一个或多个空格分隔的两个大写单词。该方法不检查给定字符串是否为 null，而是捕获 NullPointerException 并返回 false。





## 合规解决方案

此合规解决方案显式检查 String 参数是否为 null，而不是捕获 NullPointerException。

```java
boolean isName(String s) {
if (s == null) {
return false;
}
String names[] = s.split(" ");
if (names.length != 2) {
return false;
}
return (isCapitalized(names[0]) && isCapitalized(names[1]));
}
```

## 合规解决方案

此合规解决方案省略对 null 引用的显式检查，并允许抛出 NullPointerException。

```java
boolean isName(String s) /* throws NullPointerException */ {
String names[] = s.split(" ");
if (names.length != 2) {
return false;
}
return (isCapitalized(names[0]) && isCapitalized(names[1]));
}
```

省略 null 检查意味着程序比返回 false 并让调用方法发现 null 值时失败得更快。在没有 null 检查的情况下抛出 NullPointerException 的方法必须提供前提条件，即传递给它的参数不为 null。

## 不合规代码示例（显式 null 检查）

此不合规代码示例源自 Henney [Henney 2003] 描述的日志服务 Null 对象设计模式。日志服务由两个类组成：一个使用 FileLog 类将触发活动的详细信息打印到磁盘文件，另一个使用 ConsoleLog 类打印到控制台。接口 Log 定义了由各日志类实现的 write() 方法。方法选择在运行时以多态方式发生。随后由 Service 类使用日志基础架构。

```java
public interface Log {
void write(String messageToLog);
}

public class FileLog implements Log {
private final FileWriter out;

FileLog(String logFileName) throws IOException {
out = new FileWriter(logFileName, true);
}

public void write(String messageToLog) {
// write message to file
}
}

public class ConsoleLog implements Log {
public void write(String messageToLog) {
System.out.println(messageToLog); // write message to console
}
}

class Service {
private Log log;

Service() {
this.log = null; // no logger
}

Service(Log log) {
this.log = log; // set the specified logger
}
}
```

```java
public void handle() {
try {
log.write("Request received and handled");
} catch (NullPointerException npe) {
// Ignore
}
}

public static void main(String[] args) throws IOException {
Service s = new Service(new FileLog("logfile.log"));
s.handle();

s = new Service(new ConsoleLog());
s.handle();
}
```

每个 Service 对象都必须支持 Log 对象可能为 null 的可能性，因为客户端可能选择不执行日志记录。此不合规代码示例使用忽略 NullPointerException 的 try-catch 块来消除 null 检查。

这种设计选择违反了规则 ERR00-J，抑制了真实的 NullPointerException 发生。它还违反了异常应仅用于异常情况的设计原则，因为忽略 null Log 对象是服务器正常操作的一部分。

## 合规解决方案（Null 对象模式）

Null 对象设计模式为代码中使用显式 null 检查提供了一种替代方案。它通过使用显式、安全的 null 对象而不是 null 引用来减少对显式 null 检查的需求。

此合规解决方案修改了 Service 类的无参构造函数，以使用由额外类 Log.NULL 提供的不执行任何操作的行为；其他类保持不变。

```java
public interface Log {
public static final Log NULL = new Log() {
public void write(String messageToLog) {
// do nothing
}
};
void write(String messageToLog);
}

class Service {
private final Log log = Log.NULL;
// ...
}
```

将 log 引用声明为 final 可确保其值在初始化期间赋值。一种可接受的替代实现使用访问器方法来控制与当前 log 引用的所有交互。设置 log 的访问器方法确保使用 null 对象代替 null 引用。获取 log 的访问器方法确保检索到的任何实例要么是实际记录器，要么是 null 对象（但绝不是 null 引用）。null 对象的实例是不可变的，并且本质上是线程安全的。

某些系统设计要求从方法返回值，而不是实现不执行任何操作的行为。一种可接受的方法是使用异常值对象，在方法返回前抛出异常 [Cunningham 1995]。这可以是返回 null 的有用替代方案。

在分布式环境中，必须按值传递 null 对象，以确保远程系统在每次访问 null 对象时避免远程调用参数求值的开销。分布式环境的 null 对象代码还必须实现 Serializable 接口。

使用此模式的代码必须明确记录，以确保安全关键消息永远不会因为模式被误用而被丢弃。

## 不合规代码示例（除法）

此不合规代码示例假设 division() 方法的原始版本声明仅抛出 ArithmeticException。但是，调用方捕获更通用的 Exception 类型来报告算术问题，而不是捕获特定的 ArithmeticException 类型。这种做法有风险，因为对方法签名的未来更改可能会添加到调用方必须处理的潜在异常列表中。在此示例中，division() 方法的修订版可以在 ArithmeticException 之外抛出 IOException。但是，编译器无法诊断缺少相应的处理程序，因为调用方法已经因捕获 Exception 而捕获 IOException。因此，恢复过程可能不适合抛出的特定异常类型。此外，开发人员未能预料到捕获 Exception 也会捕获未检查异常。

```java
public class DivideException {
  public static void division(int totalSum, int totalNumber)
      throws ArithmeticException, IOException {
    int average = totalSum / totalNumber;
    // Additional operations that may throw IOException...
    System.out.println("Average: " + average);
  }
}

public static void main(String[] args) {
  try {
    division(200, 5);
    division(200, 0); // Divide by zero
  } catch (Exception e) {
    System.out.println("Divide by zero exception : "
        + e.getMessage());
  }
}
```

## 不合规代码示例

此不合规代码示例试图通过专门捕获 ArithmeticException 来解决问题。但是，它继续捕获 Exception，因此捕获了未预料的已检查异常和未预料的运行时异常。

```java
try {
  division(200, 5);
  division(200, 0); // Divide by zero
} catch (ArithmeticException ae) {
  throw new DivideByZeroException();
} catch (Exception e) {
  System.out.println("Exception occurred : " + e.getMessage());
}
```

请注意，DivideByZeroException 是扩展 Exception 的自定义异常类型。

## 合规解决方案

此合规解决方案仅捕获特定的预期异常（ArithmeticException 和 IOException）。所有其他异常都允许向上传播到调用栈。

```java
import java.io.IOException;

public class DivideException {
    public static void main(String[] args) {
        try {
            division(200, 5);
            division(200, 0); // Divide by zero
        } catch (ArithmeticException ae) {
            // DivideByZeroException extends Exception so is checked
            throw new DivideByZeroException();
        } catch (IOException ex) {
            ExceptionReporter.report(ex);
        }
    }

    public static void division(int totalSum, int totalNumber)
        throws ArithmeticException, IOException {
        int average = totalSum / totalNumber;
        // Additional operations that may throw IOException...
        System.out.println("Average: " + average);
    }
}
```

ExceptionReporter 类在规则 ERR00-J 中有记录。

## 合规解决方案（Java 1.7）

Java 1.7 允许单个 catch 块捕获不同类型的多个异常，从而防止冗余代码。此合规解决方案捕获特定的预期异常（ArithmeticException 和 IOException），并使用一个 catch 子句处理它们。所有其他异常都允许传播到堆栈上 try 语句的下一个 catch 子句。

```java
import java.io.IOException;

public class DivideException {
    public static void main(String[] args) {
        try {
            division(200, 5);
            division(200, 0); // Divide by zero
        } catch (ArithmeticException | IOException ex) {
            ExceptionReporter.report(ex);
        }
    }
}
```





```
public static void division(int totalSum, int totalNumber)
throws ArithmeticException, IOException {
int average = totalSum / totalNumber;
// Additional operations that may throw IOException...
System.out.println("Average: " + average);
}
```

## 异常

ERR08J-EX0: catch 块可以捕获所有异常，以便在重新抛出之前对其进行处理（例如，在调用堆栈离开信任边界之前过滤异常中的敏感信息）。有关更多信息，请参阅规则 ERR01-J 和弱点 CWE 7 及 CWE 388。在这种情况下，catch 块应捕获 Throwable 而非 Exception 或 RuntimeException。

This code sample catches all exceptions and wraps them in a custom DoSomethingException before rethrowing them.

```
class DoSomethingException extends Exception {
public DoSomethingException(Throwable cause) {
super(cause);
}
// other methods
};
private void doSomething() throws DoSomethingException {
try {
// code that might throw an Exception
} catch (Throwable t) {
throw new DoSomethingException(t);
}
}
```

Exception wrapping is a common technique to safely handle unknown exceptions. For another example, see rule ERR06-J.

ERR08J-EX1: Task processing threads such as worker threads in a thread pool or the Swing event dispatch thread are permitted to catch RuntimeException when they call untrusted code through an abstraction such as the Runnable interface [Goetz 2006a, p. 161].

ERR08J-EX2: Systems that require substantial fault tolerance or graceful degradation are permitted to catch and log general exceptions such as `Throwable` at appropriate levels of abstraction. For example:

- A real-time control system that catches and logs all exceptions at the outermost layer, followed by warm-starting the system so that real-time control can continue. Such approaches are clearly justified when program termination would have safety-critical or mission-critical consequences.

- A system that catches all exceptions that propagate out of each major subsystem, logs the exceptions for later debugging, and subsequently shuts down the failing subsystem (perhaps replacing it with a much simpler, limited-functionality version) while continuing other services.

### 风险评估

Catching `NullPointerException` may mask an underlying null dereference, degrade application performance, and result in code that is hard to understand and maintain. Likewise, catching `RuntimeException`, `Exception`, or `Throwable` may unintentionally trap other exception types and prevent them from being handled properly.

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR08-J | 中 | 可能 | 中 | P12 | L1 |

### ERR09-J. 不允许不可信代码终止 JVM

Invocation of `System.exit()` terminates the Java Virtual Machine (JVM), consequently terminating all running programs and threads. This can result in denial of service (DoS) attacks. For example, a call to `System.exit()` that is embedded in Java Server Pages (JSP) code can cause a web server to terminate, preventing further service for users. Programs must prevent both inadvertent and malicious calls to `System.exit()`. Additionally, programs should perform necessary cleanup actions when forcibly terminated (for example, by using the Windows Task Manager, POSIX `kill` command, or other mechanisms).

### 不符合规范的代码示例

This noncompliant code example uses `System.exit()` to forcibly shutdown the JVM and terminate the running process. The program lacks a security manager; consequently, it lacks the capability to check whether the caller is permitted to invoke `System.exit()`.

```
public class InterceptExit {
public static void main(String[] args) {
// ...
System.exit(1); // Abrupt exit
System.out.println("This never executes");
}
}
```

### 符合规范的解决方案

This compliant solution installs a custom security manager PasswordSecurityManager that overrides the checkExit() method defined in the SecurityManager class. This override is required to enable invocation of cleanup code before allowing the exit. The default checkExit() method in the SecurityManager class lacks this facility.

```
class PasswordSecurityManager extends SecurityManager {
private boolean isExitAllowedFlag;
public PasswordSecurityManager() {
super();
isExitAllowedFlag = false;
}
public boolean isExitAllowed() {
return isExitAllowedFlag;
}
@Override
public void checkExit(int status) {
if (!isExitAllowed()) {
throw new SecurityException();
}
super.checkExit(status);
}
public void setExitAllowed(boolean f) {
isExitAllowedFlag = f;
}
public static void main(String[] args) {
PasswordSecurityManager secManager =
new PasswordSecurityManager();
System.setSecurityManager(secManager);
try {
System.exit(1); // Abrupt exit call
} catch (Throwable x) {
    if (x instanceof SecurityException) {
        System.out.println("Intercepted System.exit()");
        // Log exception
    } else { // Forward to exception handler
    }
}
// ...
secManager.setExitAllowed(true); // Permit exit
// System.exit() will work subsequently
// ...
}
}
```

This implementation uses an internal flag to track whether the exit is permitted. The method setExitAllowed() sets this flag. The checkExit() method throws a SecurityException when the flag is unset (that is, false). Because this flag is not initially set, normal exception processing bypasses the initial call to System.exit(). The program catches the SecurityException and performs mandatory cleanup operations, including logging the exception. The System.exit() method is enabled only after cleanup is complete.

### 异常

ERR09-EX0: It is permissible for a command-line utility to call System.exit(), for example, when the required number of arguments are not input [Bloch 2008, ESA 2005].

### 风险评估

Allowing unauthorized calls to System.exit() may lead to denial of service.

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ERR09-J | 低 | 不太可能 | 中 | P2 | L3 |

### 相关指南

MITRE CWE CWE-382, J2EE bad practices: Use of System.exit()

## 参考文献

- [API 2006] Method checkExit(), class Runtime, method addShutdownHook
- [Austin 2000] Writing a Security Manager
- [Darwin 2004] 9.5, The Finalize Method
- [ESA 2005] Rule 78. Restrict the use of the System.exit method
- [Goetz 2006a] 7.4, JVM Shutdown
- [Kalinovsky 2004] Chapter 16, Intercepting a Call to System.exit

本页故意留空

## 可见性和原子性 (VNA)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| VNA00-J. Ensure visibility when accessing shared primitive variables | 302 |
| VNA01-J. Ensure visibility of shared references to immutable objects | 306 |
| VNA02-J. Ensure that compound operations on shared variables are atomic | 309 |
| VNA03-J. Do not assume that a group of calls to independently atomic methods is atomic | 317 |
| VNA04-J. Ensure that calls to chained methods are atomic | 323 |
| VNA05-J. Ensure atomicity when reading and writing 64-bit values | 328 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VNA00-J | 中 | 可能 | 中 | P8 | L2 |
| VNA01-J | 低 | 可能 | 中 | P4 | L3 |
| VNA02-J | 中 | 可能 | 中 | P8 | L2 |
| VNA03-J | 低 | 可能 | 中 | P4 | L3 |
| VNA04-J | 低 | 可能 | 中 | P4 | L3 |
| VNA05-J | 低 | 不太可能 | 中 | P2 | L3 |

### VNA00-J. 访问共享原始变量时确保可见性

Reading a shared primitive variable in one thread may not yield the value of the most recent write to the variable from another thread. Consequently, the thread may observe a stale value of the shared variable. To ensure the visibility of the most recent update, either the variable must be declared volatile or the reads and writes must be synchronized.

Declaring a shared variable volatile guarantees visibility in a thread-safe manner only when both of the following conditions are met:

- A write to a variable is independent from its current value.
- A write to a variable is independent from the result of any nonatomic compound operations involving reads and writes of other variables. (See rule VNA02-J for more information.)

The first condition can be relaxed when you can be sure that only one thread will ever update the value of the variable [Goetz 2006a]. However, code that relies on single-thread confinement is error prone and difficult to maintain. This design approach is permitted under this rule but is discouraged.

Synchronizing the code makes it easier to reason about its behavior and is frequently more secure than simply using the volatile keyword. However, synchronization has somewhat higher performance overhead and can result in thread contention and deadlocks when used excessively.

Declaring a variable volatile or correctly synchronizing the code both guarantee that 64-bit primitive long and double variables are accessed atomically. For more information on sharing those variables among multiple threads, see rule VNA05-J.

### 不符合规范的代码示例（非 volatile 标志）

This noncompliant code example uses a shutdown() method to set the nonvolatile done flag that is checked in the run() method.





```java
final class ControlledStop implements Runnable {
    private boolean done = false;

    @Override public void run() {
        while (!done) {
            try {
                // ...
                Thread.currentThread().sleep(1000); // Do something
            } catch (InterruptedException ie) {
                Thread.currentThread().interrupt(); // Reset interrupted status
            }
        }
    }

    public void shutdown() {
        done = true;
    }
}
```

如果一个线程调用 shutdown() 方法来设置标志，第二个线程可能无法观察到该更改。因此，第二个线程可能观察到 done 仍为 false 并错误地调用 sleep() 方法。当编译器和即时编译器（JITs）确定 done 的值从未由同一线程修改时，它们被允许优化代码，从而导致无限循环。

### 合规解决方案 (Volatile)

在此合规解决方案中，done 标志被声明为 volatile，以确保写入对其他线程可见。

```java
final class ControlledStop implements Runnable {
    private volatile boolean done = false;

    @Override public void run() {
        while (!done) {
            try {
                // ...
                Thread.currentThread().sleep(1000); // Do something
            } catch (InterruptedException ie) {
                Thread.currentThread().interrupt(); // Reset interrupted status
            }
        }
    }

    public void shutdown() {
        done = true;
    }
}
```

### 合规解决方案 (AtomicBoolean)

在此合规解决方案中，done 标志被声明为 java.util.concurrent.atomic.AtomicBoolean 类型。原子类型也保证写入对其他线程可见。

```java
final class ControlledStop implements Runnable {
    private final AtomicBoolean done = new AtomicBoolean(false);

    @Override public void run() {
        while (!done.get()) {
            try {
                // ...
                Thread.currentThread().sleep(1000); // Do something
            } catch (InterruptedException ie) {
                Thread.currentThread().interrupt(); // Reset interrupted status
            }
        }
    }

    public void shutdown() {
        done.set(true);
    }
}
```

### 合规解决方案 (synchronized)

此合规解决方案使用 Class 对象的内置锁来确保更新对其他线程可见。

```java
final class ControlledStop implements Runnable {
    private boolean done = false;

    @Override public void run() {
        while (!isDone()) {
            try {
                // ...
                Thread.currentThread().sleep(1000); // Do something
            } catch (InterruptedException ie) {
                Thread.currentThread().interrupt(); // Reset interrupted status
            }
        }
    }

    public synchronized boolean isDone() {
        return done;
    }

    public synchronized void shutdown() {
        done = true;
    }
}
```

虽然这是一个可接受的合规解决方案，但内置锁会导致线程阻塞并可能引入竞争。另一方面，声明为 volatile 的共享变量不会阻塞。过度同步也会使程序容易发生死锁。

在 volatile 关键字或 java.util.concurrent.atomic.Atomic* 字段不适用的情况下，同步是一个更安全的替代方案，例如当变量的新值取决于其当前值时。有关更多信息，请参见规则 VNA02-J。

遵守规则 LCK00-J 可以通过确保不可信的调用者无法访问锁对象来降低误用的可能性。

### 例外

VNA00-EX0：Class 对象由虚拟机创建；其初始化始终先于任何后续使用。因此，Class 对象的跨线程可见性默认已经得到保证。

### 风险评估

未能确保共享原始变量的可见性可能导致线程观察到变量的过时值。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| VNA00-J | 中等 | 可能 | 中等 | P8 | L2 |

**自动检测** 某些静态分析工具能够检测此规则的违规情况。

### 相关指南

- MITRE CWE CWE-667. 不正确的锁定 CWE-413. 不正确的资源锁定 CWE-567. 多线程上下文中对共享数据的不同步访问

### 参考文献

- [Bloch 2008] 第 66 条。同步对共享可变数据的访问
- [Goetz 2006a] 3.4.2，示例：使用 Volatile 发布不可变对象
- [JLS 2005] 第 17 章，线程和锁 §17.4.5，先行-发生顺序 §17.4.3，程序和程序顺序 §17.4.8，执行和因果性要求
- [JPL 2006] 14.10.3，先行-发生关系

### VNA01-J. 确保对不可变对象的共享引用的可见性

一个常见的误解是，对不可变对象的共享引用在更新后会立即对多个线程可见。例如，开发人员可能错误地认为，仅包含引用不可变对象的字段的类本身也是不可变的，因此是线程安全的。

《Java 编程语言》第四版 [JPL 2006] 第 14.10.2 节“最终字段和安全性”指出：

问题在于，虽然共享对象是不可变的，但用于访问共享对象的引用本身是共享的，并且通常是可变的。因此，正确同步的程序必须同步对该共享引用的访问，但程序通常不这样做，因为程序员没有认识到这样做的必要性。

对不可变对象和可变对象的引用都必须对所有线程可见。不可变对象可以安全地在多个线程之间共享。但是，对可变对象的引用可能在对象完全构建之前就变得可见。规则 TSM03-J 描述了特定于可变对象的对象构建和可见性问题。

### 不符合规范的代码示例

此不符合规范的代码示例包含不可变的 Helper 类：

```java
// Immutable Helper
public final class Helper {
    private final int n;

    public Helper(int n) {
        this.n = n;
    }
}
```

以及可变的 Foo 类：

```java
final class Foo {
    private Helper helper;

    public Helper getHelper() {
        return helper;
    }

    public void setHelper(int num) {
        helper = new Helper(num);
    }
}
```

getHelper() 方法发布了可变的 helper 字段。由于 Helper 类是不可变的，因此在初始化后无法更改。此外，由于 Helper 是不可变的，其引用变得可见之前始终会正确构建，符合规则 TSM03-J。不幸的是，单独的线程可能会观察到 Foo 类中 helper 字段的过时引用。

### 合规解决方案 (Synchronization)

此合规解决方案同步了 Foo 类的方法，以确保没有线程看到过时的 Helper 引用。

```java
final class Foo {
    private Helper helper;

    public synchronized Helper getHelper() {
        return helper;
    }

    public synchronized void setHelper(int num) {
        helper = new Helper(num);
    }
}
```

不可变的 Helper 类保持不变。

### 合规解决方案 (Volatile)

通过将不可变成员对象声明为 volatile，可以使其引用可见。

```java
final class Foo {
    private volatile Helper helper;

    public Helper getHelper() {
        return helper;
    }

    public void setHelper(int num) {
        helper = new Helper(num);
    }
}
```

不可变的 Helper 类保持不变。

### 合规解决方案 (java.util.concurrent 实用工具)

此合规解决方案将对不可变 Helper 对象的可变引用包装在可以原子更新的 AtomicReference 包装器中。

```java
final class Foo {
    private final AtomicReference<Helper> helperRef =
        new AtomicReference<Helper>();
    public Helper getHelper() {
        return helperRef.get();
    }
    public void setHelper(int num) {
        helperRef.set(new Helper(num));
    }
}
```

不可变的 Helper 类保持不变。

### 风险评估

错误地假设仅包含对不可变对象的引用的类本身也是不可变的，可能会导致严重的线程安全问题。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VNA01-J | 低 | 可能 | 中等 | P4 | L3 |

### 参考文献

- [API 2006]
- [JPL 2006] 14.10.2，最终字段和安全性

### VNA02-J. 确保对共享变量的复合操作是原子的

复合操作是由多个离散操作组成的操作。包含后缀或前缀递增 (++)、后缀或前缀递减 (--)、或复合赋值运算符的表达式始终会产生复合操作。复合赋值表达式使用 *=、/=、%=、+=、-=、<<=、>>=、>>>=、&=、^= 和 |= 等运算符 [JLS 2005]。对共享变量的复合操作必须以原子方式执行，以防止数据竞争和竞态条件。

有关属于线程安全类的独立原子方法的调用分组的原子性信息，请参见规则 VNA03-J。





Java语言规范也允许对64位值的读写操作是非原子的。有关更多信息，请参见规则VNA05-J。

### 不符合规范的代码示例（逻辑否定）

此不符合规范的代码示例声明了一个共享的布尔型`flag`变量，并提供一个`toggle()`方法来对`flag`的当前值进行取反。

```
final class Flag {
  private boolean flag = true;
  public void toggle() { // Unsafe
    flag = !flag;
  }
  public boolean getFlag() { // Unsafe
    return flag;
  }
}
```

执行此代码可能导致数据竞争，因为`flag`的值被读取、取反并写回。

例如，考虑两个线程调用`toggle()`的情况。两次切换`flag`的预期效果是将其恢复到原始值。但是，以下场景会使`flag`处于错误状态：

| 时间 | flag= | 线程 | 操作 |
|---|---|---|---|
| 1 | true | t1 | 将flag的当前值true读入临时变量 |
| 2 | true | t2 | 将flag的当前值（仍为）true读入临时变量 |
| 3 | true | t1 | 将临时变量切换为false |
| 4 | true | t2 | 将临时变量切换为false |
| 5 | false | t1 | 将临时变量的值写入flag |
| 6 | false | t2 | 将临时变量的值写入flag |

因此，t1的调用效果未体现在flag中；程序的行为就像只调用了一次`toggle()`，而不是两次。

### 不符合规范的代码示例（按位取反）

`toggle()`方法也可以使用复合赋值运算符`^=`来对`flag`的当前值进行取反。

```
final class Flag {
    private boolean flag = true;

    public void toggle() { // Unsafe
        flag ^= true; // Same as flag = !flag;
    }

    public boolean getFlag() { // Unsafe
        return flag;
    }
}
```

此代码也不是线程安全的。存在数据竞争，因为`^=`是一个非原子复合操作。

### 不符合规范的代码示例（Volatile）

将`flag`声明为`volatile`也无法解决问题：

```
final class Flag {
    private volatile boolean flag = true;

    public void toggle() { // Unsafe
        flag ^= true;
    }

    public boolean getFlag() { // Safe
        return flag;
    }
}
```

此代码仍不适合多线程使用，因为将变量声明为`volatile`无法保证对该变量的复合操作的原子性。

### 符合规范的解决方案（同步）

此符合规范的解决方案将`toggle()`和`getFlag()`方法都声明为`synchronized`。

```
final class Flag {
    private boolean flag = true;

    public synchronized void toggle() {
        flag ^= true; // Same as flag = !flag;
    }

    public synchronized boolean getFlag() {
        return flag;
    }
}
```

此解决方案使用对实例（即`this`）的锁来保护对`flag`字段的读写。此外，同步确保更改对所有线程可见。现在，只有两种可能的执行顺序，其中一种在以下场景中显示：

| 时间 | flag= | 线程 | 操作 |
|---|---|---|---|
| 1 | true | t1 | 将flag的当前值true读入临时变量 |
| 2 | true | t1 | 将临时变量切换为false |
| 3 | false | t1 | 将临时变量的值写入flag |
| 4 | false | t2 | 将flag的当前值false读入临时变量 |
| 5 | false | t2 | 将临时变量切换为true |
| 6 | true | t2 | 将临时变量的值写入flag |

第二种执行顺序涉及相同的操作，但`t2`在`t1`之前开始并完成。

遵守规则LCK00-J可以通过确保不可信的调用者无法访问锁对象来减少误用的可能性。

### 符合规范的解决方案（volatile读取，同步写入）

在此符合规范的解决方案中，`getFlag()`方法未同步，且`flag`声明为`volatile`。此解决方案符合规范，因为`getFlag()`方法中对`flag`的读取是原子操作，且`volatile`修饰符保证可见性。`toggle()`方法仍需要同步，因为它执行非原子操作。

```
final class Flag {
    private volatile boolean flag = true;

    public synchronized void toggle() {
        flag ^= true; // Same as flag = !flag;
    }

    public boolean getFlag() {
        return flag;
    }
}
```

此方法不得用于执行除返回`volatile`字段值之外的任何其他操作的getter方法（未使用同步）。除非读取性能至关重要，否则此技术可能不比同步具有显著优势[Goetz 2006a]。

### 符合规范的解决方案（读写锁）

此符合规范的解决方案使用读写锁来确保原子性和可见性。

```
final class Flag {
    private boolean flag = true;
    private final ReadWriteLock lock = new ReentrantReadWriteLock();
    private final Lock readLock = lock.readLock();
    private final Lock writeLock = lock.writeLock();

    public void toggle() {
        writeLock.lock();
        try {
            flag ^= true; // Same as flag = !flag;
        } finally {
            writeLock.unlock();
        }
    }

    public boolean getFlag() {
        readLock.lock();
        try {
            return flag;
        } finally {
            readLock.unlock();
        }
    }
}
```

读写锁允许多个读取器或单个写入器访问共享状态，但绝不允许两者同时进行。根据Goetz [Goetz 2006a]：

> 在实践中，读写锁可以提高多处理器系统上频繁访问的以读为主的数据结构的性能；在其他条件下，由于其复杂性更高，其性能略逊于独占锁。

对应用程序进行性能分析可以确定读写锁的适用性。

### 符合规范的解决方案（AtomicBoolean）

此符合规范的解决方案将`flag`声明为`AtomicBoolean`类型。

```
import java.util.concurrent.atomic.AtomicBoolean;

final class Flag {
    private AtomicBoolean flag = new AtomicBoolean(true);

    public void toggle() {
        boolean temp;
        do {
            temp = flag.get();
        } while (!flag.compareAndSet(temp, !temp));
    }

    public AtomicBoolean getFlag() {
        return flag;
    }
}
```

`flag`变量使用`AtomicBoolean`类的`compareAndSet()`方法进行更新。所有更新对其他线程可见。

### 不符合规范的代码示例（原始类型的加法）

在此不符合规范的代码示例中，多个线程可以调用`setValues()`方法来设置`a`和`b`字段。由于此类未测试整数溢出，`Adder`类的用户必须确保传递给`setValues()`方法的参数相加不会溢出。（有关更多信息，请参见规则NUM00-J。）

```
final class Adder {
    private int a;
    private int b;

    public int getSum() {
        return a + b;
    }

    public void setValues(int a, int b) {
        this.a = a;
        this.b = b;
    }
}
```

`getSum()`方法包含竞态条件。例如，当`a`和`b`当前分别具有值`0`和`Integer.MAX_VALUE`，并且一个线程调用`getSum()`而另一个线程调用`setValues(Integer.MAX_VALUE, 0)`时，`getSum()`方法可能返回`0`或`Integer.MAX_VALUE`，或者可能发生溢出。当第一个线程在第二个线程将`a`的值设置为`Integer.MAX_VALUE`但尚未将`b`的值设置为`0`之后读取`a`和`b`时，将发生溢出。

请注意，将变量声明为`volatile`无法解决此问题，因为这些复合操作涉及多个变量的读取和写入。

### 不符合规范的代码示例（原子整数的加法）

在此不符合规范的代码示例中，`a`和`b`被替换为原子整数。

```
final class Adder {
    private final AtomicInteger a = new AtomicInteger();
    private final AtomicInteger b = new AtomicInteger();

    public int getSum() {
        // Check for overflow
        return a.get() + b.get();
    }

    public void setValues(int a, int b) {
        this.a.set(a);
        this.b.set(b);
    }
}
```

简单地将两个`int`字段替换为原子整数无法消除竞态条件，因为复合操作`a.get() + b.get()`仍然是非原子的。





### 合规解决方案（加法）

此合规解决方案同步 setValues() 和 getSum() 方法以确保原子性。

```
final class Adder {
    private int a;
    private int b;

    public synchronized int getSum() {
        // Check for overflow
        return a + b;
    }

    public synchronized void setValues(int a, int b) {
        this.a = a;
        this.b = b;
    }
}
```

同步方法内的操作现在相对于其他锁定该对象监视器（即其内置锁）的同步方法是原子的。例如，现在可以向同步的 getSum() 方法添加溢出检查，而不会引入竞态条件的可能性。

### 风险评估

当对共享变量的操作不是原子的时，可能会产生意外结果。例如，信息可能会无意中泄露，因为一个用户可能会收到关于其他用户的信息。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| VNA02-J | 中等 | 可能 | 中等 | P8 | L2 |

**自动检测** 一些可用工具可以通过检测锁集为空的实例字段来诊断对此规则的违反。

一些可用的静态分析工具可以检测对并发共享值的非原子更新实例。更新的结果由线程执行的交错决定。这些工具可以检测在未持有适当锁的情况下访问线程共享数据的实例，可能会导致竞态条件。

### 相关指南

- MITRE CWE
- CWE-667. 锁定不当
- CWE-413. 资源锁定不当
- CWE-366. 线程内竞态条件
- CWE-567. 多线程上下文中对共享数据的未同步访问

### 参考文献

- [API 2006] 类 AtomicInteger
- [Bloch 2008] 第 66 条。同步对共享可变数据的访问
- [Goetz 2006a] 2.3，锁定
- [JLS 2005] 第 17 章，线程和锁
- §17.4.5，先行-发生顺序
- §17.4.3，程序和程序顺序
- §17.4.8，执行和因果性要求
- [Lea 2000a] 第 2.2.7 节，Java 内存模型
- 第 2.1.1.1 节，对象和锁
- [Tutorials 2008] Java 并发教程

### VNA03-J. 不要假设对独立原子方法的一组调用是原子的

一致的锁定策略保证多个线程不能同时访问或修改共享数据。当两个或多个操作必须作为单个原子操作执行时，必须使用内置同步或 java.util.concurrent 实用程序实现一致的锁定策略。在没有此类策略的情况下，代码容易发生竞态条件。

鉴于涉及多个对象的不变式，程序员可能错误地假设一组单独原子的操作在没有额外锁定的情况下也是集体原子的。同样，程序员可能错误地假设使用线程安全的 Collection 就足以在没有额外同步的情况下保持涉及集合元素的不变式。线程安全的类只能保证其单个方法的原子性。对这些方法调用的分组需要额外的同步。

例如，考虑一种场景：标准线程安全 API 缺乏一个方法来同时在 Hashtable 中查找特定人员的记录并更新该人员的薪资信息。在这种情况下，两个方法调用必须原子执行。

枚举和迭代器也需要对集合对象进行显式同步（客户端锁定）或使用私有 final 锁对象。

对共享变量的复合操作也是非原子的。有关更多信息，请参见规则 VNA02-J。

规则 VNA04-J 描述了此规则的一个专用案例。

### 不合规代码示例（AtomicReference）

此不合规代码示例将对 BigInteger 对象的引用包装在线程安全的 AtomicReference 对象中。

```
final class Adder {
    private final AtomicReference<BigInteger> first;
    private final AtomicReference<BigInteger> second;

    public Adder(BigInteger f, BigInteger s) {
        first = new AtomicReference<BigInteger>(f);
        second = new AtomicReference<BigInteger>(s);
    }

    public void update(BigInteger f, BigInteger s) { // Unsafe
        first.set(f);
        second.set(s);
    }

    public BigInteger add() { // Unsafe
        return first.get().add(second.get());
    }
}
```

AtomicReference 是可以原子更新的对象引用。但是，组合多个原子引用的操作是非原子的。在此不合规代码示例中，一个线程可能会调用 update()，而第二个线程可能会调用 add()。这可能导致 add() 方法将 first 的新值与 second 的旧值相加，从而产生错误的结果。

### 合规解决方案（方法同步）

```
final class Adder {
  // ...
  private final AtomicReference<BigInteger> first;
  private final AtomicReference<BigInteger> second;

  public Adder(BigInteger f, BigInteger s) {
    first = new AtomicReference<BigInteger>(f);
    second = new AtomicReference<BigInteger>(s);
  }

  public synchronized void update(BigInteger f, BigInteger s){
    first.set(f);
    second.set(s);
  }

  public synchronized BigInteger add() {
    return first.get().add(second.get());
  }
}
```

### 不合规代码示例（synchronizedList()）

此不合规代码示例使用非线程安全的 java.util.ArrayList<> 集合。但是，该示例使用 Collections.synchronizedList() 作为 ArrayList 的同步包装器。随后，它使用数组而不是迭代器来遍历 ArrayList，以避免 ConcurrentModificationException。

```
final class IPHolder {
  private final List<InetAddress> ips =
      Collections.synchronizedList(new ArrayList<InetAddress>());

  public void addAndPrintIPAddresses(InetAddress address) {
    ips.add(address);
    InetAddress[] addressCopy =
        (InetAddress[]) ips.toArray(new InetAddress[0]);
    // Iterate through array addressCopy ...
  }
}
```

单独来看，add() 和 toArray() 集合方法是原子的。但是，当连续调用时（如在 addAndPrintIPAddresses() 方法中所示），无法保证组合操作是原子的。addAndPrintIPAddresses() 方法包含一个竞态条件，允许一个线程向列表添加元素，而第二个线程在第一个线程完成之前竞争进入并修改列表。因此，addressCopy 数组可能包含比预期更多的 IP 地址。

### 合规解决方案（同步块）

通过对底层列表的锁进行同步，可以消除竞态条件。此合规解决方案将对数组列表的所有引用都封装在同步块中。

```
final class IPHolder {
    private final List<InetAddress> ips =
        Collections.synchronizedList(new ArrayList<InetAddress>());

    public void addAndPrintIPAddresses(InetAddress address) {
        synchronized (ips) {
            ips.add(address);
            InetAddress[] addressCopy =
                (InetAddress[]) ips.toArray(new InetAddress[0]);
            // Iterate through array addressCopy ...
        }
    }
}
```

此技术也称为客户端锁定 [Goetz 2006a]，因为该类持有对可能被其他类访问的对象的锁。客户端锁定并不总是合适的策略；有关更多信息，请参见规则 LCK11-J。

此代码不违反规则 LCK04-J，因为虽然它确实对集合视图（synchronizedList() 的结果）进行了同步，但底层集合不可访问，因此无法被任何代码修改。

请注意，此合规解决方案实际上并未使用 Collections.synchronizedList() 提供的同步。如果此解决方案中的其他代码未使用它，则可以将其删除。

### 不合规代码示例（synchronizedMap()）

此不合规代码示例定义了非线程安全的 KeyedCounter 类。尽管 HashMap 被包装在 synchronizedMap() 中，但整体递增操作不是原子的 [Lee 2009]。





final class KeyedCounter {
    private final Map<String, Integer> map =
        Collections.synchronizedMap(new HashMap<String, Integer>());

    public void increment(String key) {
        Integer old = map.get(key);
        int oldValue = (old == null) ? 0 : old.intValue();
        if (oldValue == Integer.MAX_VALUE) {
            throw new ArithmeticException("Out of range");
        }
        map.put(key, oldValue + 1);
    }

    public Integer getCount(String key) {
        return map.get(key);
    }
}

## 符合规范的解决方案（同步）

此符合规范的解决方案通过使用内部私有锁对象来同步 increment() 和 getCount() 方法的语句，从而确保原子性。

```java
final class KeyedCounter {
    private final Map<String, Integer> map =
        new HashMap<String, Integer>();

    private final Object lock = new Object();

    public void increment(String key) {
        synchronized (lock) {
            Integer old = map.get(key);
            int oldValue = (old == null) ? 0 : old.intValue();
            if (oldValue == Integer.MAX_VALUE) {
                throw new ArithmeticException("Out of range");
            }
            map.put(key, oldValue + 1);
        }
    }

    public Integer getCount(String key) {
        synchronized (lock) {
            return map.get(key);
        }
    }
}
```

此符合规范的解决方案避免使用 Collections.synchronizedMap()，因为对未同步的映射加锁为该应用程序提供了足够的线程安全性。规则 LCK04-J 提供了关于对 synchronizedMap() 对象加锁的更多信息。

## 符合规范的解决方案（ConcurrentHashMap）

之前的符合规范的解决方案用于多线程是安全的，但由于过度同步，无法扩展，这可能导致竞争和死锁。

此符合规范的解决方案中使用的 ConcurrentHashMap 类提供了多种用于执行原子操作的实用方法，并且通常是必须扩展的算法的不错选择 [Lee 2009]。

```java
final class KeyedCounter {
    private final ConcurrentMap<String, AtomicInteger> map =
        new ConcurrentHashMap<String, AtomicInteger>();

    public void increment(String key) {
        AtomicInteger value = new AtomicInteger();
        AtomicInteger old = map.putIfAbsent(key, value);

        if (old != null) {
            value = old;
        }

        if (value.get() == Integer.MAX_VALUE) {
            throw new ArithmeticException("Out of range");
        }

        value.incrementAndGet(); // Increment the value atomically
    }

    public Integer getCount(String key) {
        AtomicInteger value = map.get(key);
        return (value == null) ? null : value.get();
    }

    // Other accessors ...
}
```

根据 Goetz 及其同事的著作 [Goetz 2006a] 中的 § 5.2.1，“ConcurrentHashMap”：

ConcurrentHashMap 与其他并发集合一起，通过提供在迭代期间不会抛出 ConcurrentModificationException 的迭代器，进一步改进了同步集合类，从而消除了在迭代期间锁定集合的需要。ConcurrentHashMap 返回的迭代器是弱一致的，而不是快速失败的。弱一致迭代器可以容忍并发修改，遍历迭代器构造时存在的元素，并可能（但不保证）反映迭代器构造后对集合的修改。

请注意，出于性能原因，允许 ConcurrentHashMap.size() 和 ConcurrentHashMap.isEmpty() 等方法返回近似结果。当需要精确结果时，代码应避免依赖这些返回值。

## 风险评估

未能确保必须作为单个原子操作执行的两个或多个操作的原子性，可能导致多线程应用程序中出现竞争条件。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VNA03-J | 低 | 可能 | 中等 | P4 | L3 |

## 相关指南

- MITRE CWE
- CWE-362. 使用共享资源且同步不当的并发执行（“竞争条件”）
- CWE-366. 线程内的竞争条件
- CWE-662. 同步不当

## 参考文献

- [API 2006]
- [Goetz 2006a] 第 4.4.1 节，客户端锁定
- [JavaThreads 2004] 第 5.2.1 节，ConcurrentHashMap
- [Lee 2009] 第 8.2 节，同步和集合类
- 映射与复合操作

### VNA04-J. 确保对链式方法的调用是原子的

方法链是一种方便的机制，允许对同一对象的多个方法调用在单个语句中发生。方法链实现由一系列返回 this 引用的方法组成。此实现允许调用者通过在链中前一个方法的返回值上执行下一个方法调用来按链式调用方法。

虽然方法链中使用的方法可以是原子的，但它们组成的链本质上是非原子的。因此，涉及方法链的方法的调用者必须提供足够的锁定，以保证整个调用链是原子的，如规则 VNA03-J 所示。

### 不符合规范的代码示例

方法链是构建对象并设置其可选字段的有用设计模式。支持方法链的类提供多个返回 this 引用的 setter 方法。但是，如果并发访问，线程可能会观察到共享字段包含不一致的值。此不符合规范的代码示例展示了 JavaBeans 模式，该模式不是线程安全的。

```java
final class USCurrency {
 // Change requested, denomination (optional fields)
 private int quarters = 0;
 private int dimes = 0;
 private int nickels = 0;
 private int pennies = 0;
 public USCurrency() {}

 // Setter methods
 public USCurrency setQuarters(int quantity) {
 quarters = quantity;
 return this;
 }

 public USCurrency setDimes(int quantity) {
 dimes = quantity;
 return this;
 }

 public USCurrency setNickels(int quantity) {
 nickels = quantity;
 return this;
 }

 public USCurrency setPennies(int quantity) {
 pennies = quantity;
 return this;
 }
}

// Client code:
class exampleClientCode {
    private final USCurrency currency = new USCurrency();
    // ...

    public exampleClientCode() {
        Thread t1 = new Thread(new Runnable() {
            @Override public void run() {
                currency.setQuarters(1).setDimes(1);
            }
        });
        t1.start();

        Thread t2 = new Thread(new Runnable() {
            @Override public void run() {
                currency.setQuarters(2).setDimes(2);
            }
        });
        t2.start();
        //...
    }
}
```

JavaBeans 模式使用无参构造函数和一系列并行的 setter 方法来构建对象。此模式不是线程安全的，并在对象并发修改时可能导致对象状态不一致。在此不符合规范的代码示例中，客户端构建一个 USCurrency 对象并启动两个线程，这些线程使用方法链来设置 USCurrency 对象的可选值。此示例代码可能导致 USCurrency 实例处于不一致状态，例如，有两个 quarters 和一个 dime 或一个 quarter 和两个 dimes。

### 符合规范的解决方案

此符合规范的解决方案使用 Bloch [Bloch 2008] 建议的 [Gamma 1995] 生成器模式的变体，以确保对象创建的线程安全性和原子性。

```java
final class USCurrency {
    private final int quarters;
    private final int dimes;
    private final int nickels;
    private final int pennies;

    public USCurrency(Builder builder) {
        this.quarters = builder.quarters;
        this.dimes = builder.dimes;
        this.nickels = builder.nickels;
        this.pennies = builder.pennies;
    }

    // Static class member
    public static class Builder {
        private int quarters = 0;
        private int dimes = 0;
        private int nickels = 0;
        private int pennies = 0;

        public static Builder newInstance() {
            return new Builder();
        }

        private Builder() {}

        // Setter methods
        public Builder setQuarters(int quantity) {
            this.quarters = quantity;
            return this;
        }

        public Builder setDimes(int quantity) {
            this.dimes = quantity;
            return this;
        }

        public Builder setNickels(int quantity) {
            this.nickels = quantity;
            return this;
        }

        public Builder setPennies(int quantity) {
            this.pennies = quantity;
            return this;
        }

        public USCurrency build() {
            return new USCurrency(this);
        }
    }
}

// Client code:
class exampleClientCode {



```
private volatile USCurrency currency;
// ...
public exampleClientCode() {
    Thread t1 = new Thread(new Runnable() {
        @Override public void run() {
            currency = USCurrency.Builder.newInstance().
                    setQuarters(1).setDimes(1).build();
        }
    });
    t1.start();

    Thread t2 = new Thread(new Runnable() {
        @Override public void run() {
            currency = USCurrency.Builder.newInstance().
                    setQuarters(2).setDimes(2).build();
        }
    });
    t2.start();
// ...
}
```

Builder.newInstance() 工厂方法会使用所需的任何参数调用以获取 Builder 实例。可选参数通过构建器的 setter 方法设置。对象构建通过调用 build() 方法结束。此模式使 USCurrency 类不可变，因此是线程安全的。

请注意，currency 字段不能声明为 final，因为它被赋予一个新的不可变对象。但是，它声明为 volatile 以符合规则 VNA01-J。

当必须验证输入时，请确保在验证前对值进行防御性拷贝。（有关详细信息，请参见规则 OBJ06-J。）构建器类也符合规则 OBJ08-J，因为它维护了包含类作用域中定义的变量的副本。嵌套类中的私有成员优先级更高，因此保持了封装性。

### 风险评估

在多线程环境中使用方法链而不执行外部锁定可能导致非确定性行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| VNA04-J | 低 | 可能 | 中等 | P4 | L3 |

### 参考文献

- [API 2006]
- [Bloch 2008] 条目 2. 面对众多构造函数参数时，请考虑使用构建器

### VNA05-J. 读写 64 位值时确保原子性

Java 语言规范允许将 64 位 long 和 double 值视为两个 32 位值。例如，64 位写操作可以作为两个独立的 32 位操作执行。

根据 Java 语言规范，§17.7，“double 和 long 的非原子处理” [JLS 2005]：

此行为是特定于实现的；Java 虚拟机可以自由地对 long 和 double 值执行原子写入或分两部分写入。就 Java 编程语言内存模型而言，对非 volatile long 或 double 值的单次写入被视为两次独立写入：一次写入每个 32 位半部。这可能导致一种情况：一个线程从一次写入中看到 64 位值的前 32 位，而从另一次写入中看到后 32 位。

此行为可能导致在要求线程安全的代码中读取不确定的值。因此，多线程程序在读取或写入 64 位值时必须确保原子性。

### 不符合规范的代码示例

在此不符合规范的代码示例中，如果一个线程反复调用 assignValue() 方法，而另一个线程反复调用 printLong() 方法，则 printLong() 方法可能会偶尔打印一个 i 值，该值既不是零也不是 j 参数的值。

```
class LongContainer {
private long i = 0;

void assignValue(long j) {
i = j;
}

void printLong() {
    System.out.println("i = " + i);
}
```

A similar problem can occur when `i` is declared `double`.

### 符合规范的解决方案（Volatile）

此符合规范的解决方案将 `i` 声明为 volatile。对 volatile long 和 double 值的写入和读取始终是原子的。

```
class LongContainer {
    private volatile long i = 0;

    void assignValue(long j) {
        i = j;
    }

    void printLong() {
        System.out.println("i = " + i);
    }
}
```

It is important to ensure that the argument to the `assignValue()` method is obtained from a volatile variable or obtained as the result of an atomic read. Otherwise, a read of the variable argument can itself expose a vulnerability.

The semantics of `volatile` explicitly exclude any guarantee of the atomicity of compound operations that involve read-modify-write sequences such as incrementing a value. See rule VNA02-J for more information.

### 异常

VNA05-EX0：如果所有对 64 位 `long` 和 `double` 值的读取和写入都发生在同步区域内，则读/写的原子性得到保证。这要求该值仅通过类中的同步方法暴露，并且该值无法从其他代码（无论直接还是间接）访问。有关详细信息，请参见规则 VNA02。

VNA05-EX1：对于保证 64 位 `long` 和 `double` 值以原子操作读取和写入的平台，可以忽略此规则。但是，请注意，此类保证在不同平台之间不可移植。

### 风险评估

未能确保多线程应用程序中涉及 64 位值的操作的原子性，可能导致读取和写入不确定的值。但是，许多 JVM 即使在规范不要求的情况下，也会以原子方式读取和写入 64 位值。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| VNA05-J | 低 | 不太可能 | 中等 | P2 | L3 |

**自动检测** 某些静态分析工具能够检测违反此规则的情况。

### 相关指南

**MITRE CWE** CWE-667. 锁定不当

### 参考文献

- [Goetz 2006a] 3.1.2，非原子 64 位操作
- [Goetz 2004c]
- [JLS 2005] §17.7，double 和 long 的非原子处理

## 锁定 (LCK)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| LCK001-J. 使用私有 final 锁定对象同步可能与不可信代码交互的类 | 332 |
| LCK01-J. 不要对可能被重用的对象进行同步 | 339 |
| LCK02-J. 不要对 getClass() 返回的类对象进行同步 | 343 |
| LCK03-J. 不要对高级并发对象的内置锁进行同步 | 347 |
| LCK04-J. 如果底层集合可访问，请不要对集合视图进行同步 | 348 |
| LCK05-J. 同步可由不可信代码修改的静态字段的访问 | 351 |
| LCK06-J. 不要使用实例锁保护共享静态数据 | 352 |
| LCK07-J. 通过以相同顺序请求和释放锁来避免死锁 | 355 |
| LCK08-J. 确保在异常条件下释放活动持有的锁 | 365 |
| LCK09-J. 持有锁时不要执行可能阻塞的操作 | 370 |
| LCK10-J. 不要使用不正确形式的双重检查锁定惯用法 | 375 |
| LCK11-J. 使用不承诺其锁定策略的类时，避免客户端锁定 | 381 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| LCK00-J | 低 | 可能 | 中等 | P4 | L3 |
| LCK01-J | 中等 | 可能 | 中等 | P8 | L2 |
| LCK02-J | 中等 | 可能 | 中等 | P8 | L2 |
| LCK03-J | 中等 | 可能 | 中等 | P8 | L2 |
| LCK04-J | 低 | 可能 | 中等 | P4 | L3 |
| LCK05-J | 低 | 可能 | 中等 | P4 | L3 |
| LCK06-J | 中等 | 可能 | 中等 | P8 | L2 |
| LCK07-J | 低 | 很可能 | 高 | P3 | L3 |
| LCK08-J | 低 | 很可能 | 低 | P9 | L2 |
| LCK09-J | 低 | 可能 | 高 | P2 | L3 |
| LCK10-J | 低 | 可能 | 中等 | P4 | L3 |
| LCK11-J | 低 | 可能 | 中等 | P4 | L3 |

### LCK00-J. 使用私有 final 锁定对象同步可能与不可信代码交互的类

同步对共享可变变量的访问有两种方法：方法同步和块同步。声明为 synchronized 的方法和对 this 引用进行同步的块都使用对象的监视器（即其内置锁）。攻击者可以通过获取并无限期持有可访问类的内置锁来操纵系统以触发竞争和死锁，从而导致拒绝服务 (DoS)。

防止此漏洞的一种技术是私有锁定对象惯用法 [Bloch 2001]。此惯用法使用类中声明的私有 final java.lang.Object 实例关联的内置锁，而不是对象本身的内置锁。此惯用法要求在类的方法中使用同步块，而不是使用同步方法。类的方法与敌对类的方法之间的锁竞争变得不可能，因为敌对类无法访问私有 final 锁定对象。

静态方法和状态也共享此漏洞。当静态方法声明为 synchronized 时，它在其任何语句之前获取类对象的内置锁。





方法体执行完毕后，会在方法完成时释放内置锁。可访问该类或其子类对象的不可信代码，可以使用 getClass() 方法获取类对象，进而操纵类对象的内置锁。应通过在私有静态最终对象上加锁来保护静态数据。将类的可访问性降低为包私有，可为防范不可信调用者提供进一步保护。

私有锁对象惯用法也适用于为继承而设计的类。当超类请求对象监视器上的锁时，子类可能会干扰其操作。例如，子类可能会使用超类对象的内置锁来执行不相关的操作，导致锁竞争和死锁。将超类的锁定策略与子类的锁定策略分开，可确保它们不共享常见锁，并且通过支持为不相关操作使用多个锁对象来实现细粒度锁定。这提高了应用程序的整体响应能力。

需要同步的对象，在以下任何不可信代码可能的情况下，都必须使用私有锁对象惯用法，而不是使用其自身的内置锁：

- 子类化该类。
- 创建该类或其子类的对象。
- 访问或获取该类或其子类的对象实例。

其超类使用私有锁对象惯用法的子类，自身也必须使用该惯用法。但是，当类在未记录其锁定策略的情况下对类对象使用内置同步时，子类不得在其自身类对象上使用内置同步。当超类通过声明支持客户端锁定来记录其策略时，子类可以在内置锁定和使用私有锁对象惯用法之间进行选择。无论选择哪种锁定选项，子类都必须记录其锁定策略。有关信息，请参见规则 TSM00-J。

当违反这些限制中的任何一项时，对象的内置锁不可信。但是，当遵守这些限制时，私有锁对象惯用法无法增加任何额外安全性。因此，符合所有限制的对象被允许使用其自身的内置锁进行同步。但是，对于包含非原子操作的方法，使用私有锁对象惯用法的块同步优于方法同步；这些非原子操作可能涉及使用多个私有最终锁对象的更细粒度锁定方案，或者不需要同步。非原子操作可以与需要同步的操作解耦，并在同步块之外执行。出于此原因以及为了简化维护，通常优先使用私有锁对象惯用法的块同步，而不是内置同步。

## 不符合规范的代码示例（方法同步）

此不符合规范的代码示例将 SomeObject 类的实例暴露给不可信代码。

```
public class SomeObject {
    // Locks on the object's monitor
    public synchronized void changeValue() {
        // ...
    }
}

// Untrusted code
SomeObject someObject = new SomeObject();
synchronized (someObject) {
    while (true) {
        // Indefinitely delay someObject
        Thread.sleep(Integer.MAX_VALUE);
    }
}
```

不可信代码试图获取对象监视器上的锁，并在成功后引入无限延迟，阻止同步的 changeValue() 方法获取同一锁。请注意，在不可信代码中，攻击者故意违反规则 LCK09-J。

## 不符合规范的代码示例（公共非最终锁对象）

此不符合规范的代码示例尝试锁定公共非最终对象，以使用除 SomeObject 内置锁以外的锁。

```
public class SomeObject {
    public Object lock = new Object();

    public void changeValue() {
        synchronized (lock) {
            // ...
        }
    }
}
```

此更改无法防范恶意代码。例如，不可信或恶意代码可以通过更改锁对象的值来破坏正确的同步。

## 不符合规范的代码示例（公共可访问非最终锁对象）

此不符合规范的代码示例在公共可访问非最终字段上进行同步。锁字段被声明为 volatile，以便更改对其他线程可见。

```
public class SomeObject {
  private volatile Object lock = new Object();

  public void changeValue() {
    synchronized (lock) {
      // ...
    }
  }

  public void setLock(Object lockValue) {
    lock = lockValue;
  }
}
```

任何线程都可以在存在 setLock() 等访问器的情况下修改字段的值以引用不同的对象。该修改可能导致两个打算在同一对象上锁定的线程锁定不同的对象，从而允许它们以不安全的方式执行两个临界区。例如，如果在一个线程处于其临界区时更改了锁，第二个线程将锁定新对象而不是旧对象，并会错误地进入其临界区。

缺乏可用于更改锁的可访问方法的类对不可信操作是安全的。但是，它仍然容易受到程序员的无意修改。

## 不符合规范的代码示例（公共最终锁对象）

此不符合规范的代码示例使用公共最终锁对象。

```
public class SomeObject {
  public final Object lock = new Object();

  public void changeValue() {
    synchronized (lock) {
      // ...
    }
  }
}
}
// Untrusted code
SomeObject someObject = new SomeObject();
someObject.lock.wait()
```

能够创建类实例或访问已创建实例的不可信代码，可以在公共可访问锁上调用 wait() 方法，导致 changeValue() 方法中的锁立即释放。此外，如果方法从其主体调用 lock.wait() 而不测试条件谓词，则它将易受恶意通知的影响。（有关更多信息，请参见规则 THI03-J。）此不符合规范的代码示例还违反规则 OBJ01-J。

## 符合规范的解决方案（私有最终锁对象）

可能与不可信代码交互的线程安全公共类必须使用私有最终锁对象。使用内置同步的现有类必须重构为在该对象上使用块同步。在此符合规范的解决方案中，调用 changeValue() 会获取类作用域外调用者无法访问的私有最终 Object 实例上的锁。

```
public class SomeObject {
    private final Object lock = new Object(); // private final lock object

    public void changeValue() {
        synchronized (lock) { // Locks on the private Object
            ...
        }
    }
}
```

私有最终锁对象只能与块同步一起使用。块同步优于方法同步，因为无需同步的操作可以移出同步区域，从而减少锁竞争和阻塞。请注意，由于最终字段具有强可见性语义，无需将锁字段声明为 volatile。当粒度问题要求使用多个锁时，应声明并使用多个私有最终锁对象以满足粒度要求，而不是使用锁对象的可变引用以及 setter 方法。

## 不符合规范的代码示例（静态）

此不符合规范的代码示例将 SomeObject 的类对象暴露给不可信代码。

```
public class SomeObject {
  // changeValue locks on the class object's monitor
  public static synchronized void changeValue() {
    ...
  }
}

// Untrusted code
synchronized (SomeObject.class) {
  while (true) {
    Thread.sleep(Integer.MAX_VALUE); // Indefinitely delay someObject
  }
}
```

不可信代码试图获取类对象监视器上的锁，并在成功后引入无限延迟，阻止同步的 changeValue() 方法获取同一锁。

符合规范的解决方案还必须遵守规则 LCK05-J。在不可信代码中，攻击者故意违反规则 LCK09-J。

## 符合规范的解决方案（静态）

既对类对象使用内置同步，又可能与不可信代码交互的线程安全公共类，必须重构为使用静态私有最终锁对象和块同步。

```
public class SomeObject {
  private static final Object lock = new Object();

  public static void changeValue() {
    synchronized (lock) { // Locks on the private Object
      ...
    }
  }
}
```

在此符合规范的解决方案中，changeValue() 获取调用者无法访问的私有静态 Object 上的锁。





### 异常

LCK00-EX0: 当满足以下 _所有_ 条件时，类可以违反此规则：

- 它充分记录了调用者不得将此类的对象传递给不可信代码。
- 该类不能直接或间接调用任何违反此规则的不可信类对象上的方法。
- 该类的同步策略已正确记录：

当满足以下 _所有_ 条件时，客户端可以使用违反此规则的类：

- 客户端类或系统中的任何其他类都不得将违规类的对象传递给不可信代码。
- 违规类不能直接或间接调用违反此规则的不可信类的方法。

LCK00-EX1: 当类的超类记录支持客户端锁定并同步于其类对象时，该类可以以相同方式支持客户端锁定并记录此策略。

LCK00-EX2: 包私有类免于此规则，因为其可访问性可防止不可信调用者。但是，应明确记录此豁免的使用，以确保同一包中的可信代码既不重复使用锁对象，也不会意外更改锁对象。

### 风险评估

将锁对象暴露给不可信代码可能导致拒绝服务（DoS）。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| LCK00-J | 低 | 可能 | 中等 | P4 | L3 |

### 相关指南

MITRE CWE CWE-412. 不受限制的外部可访问锁 CWE-413. 不当资源锁定

### 参考文献

[Bloch 2001] 第 52 条。记录线程安全

### LCK01-J. 不要对可能被重用的对象进行同步

同步原语的误用是并发问题的常见来源。对可能被重用的对象进行同步可能导致死锁和不确定性行为。因此，程序绝不能对可能被重用的对象进行同步。

### 不符合规范的代码示例（布尔锁对象）

此不符合规范的代码示例对布尔锁对象进行同步。

```
private final Boolean initialized = Boolean.FALSE;

public void doSomething() {
    synchronized (initialized) {
        // ...
    }
}
```

布尔类型不适合用于锁定，因为它只允许两个值：true 和 false。包含相同值的布尔字面量在 Java 虚拟机（JVM）中共享布尔类的唯一实例。在此示例中，initialized 引用与值 Boolean.FALSE 对应的实例。如果任何其他代码意外地对具有此值的布尔字面量进行同步，则锁实例将被重用，系统可能变得无响应或可能发生死锁。

### 不符合规范的代码示例（装箱原始类型）

此不符合规范的代码示例对装箱的 Integer 对象进行锁定。

```
int lock = 0;
private final Integer Lock = lock; // Boxed primitive Lock is shared

public void doSomething() {
    synchronized (Lock) {
        // ...
    }
}
```

装箱类型可能对一系列整数值使用相同的实例；因此，它们与布尔常量存在相同的重用问题。当值可以表示为字节时，包装对象会被重用：JVM 实现也允许对更大范围的值重用包装对象。虽然与装箱 Integer 包装对象关联的内置锁的使用不安全，但使用 new Integer(value) 构造的 Integer 对象实例是唯一的且不会被重用。通常，对包含装箱值的任何数据类型的锁都是不安全的。

### 符合规范的解决方案（Integer）

此符合规范的解决方案对非装箱 Integer 进行锁定，使用私有锁对象惯用法的变体。doSomething() 方法使用 Integer 实例 Lock 的内置锁进行同步。

```
int lock = 0;
private final Integer Lock = new Integer(lock);

public void doSomething() {
    synchronized (Lock) {
        // ...
    }
}
```

当显式构造时，Integer 对象具有唯一引用和其自身的内置锁，该锁不仅与其他 Integer 对象不同，也与具有相同值的装箱整数不同。虽然这是一个可接受的解决方案，但它可能导致维护问题，因为开发人员可能错误地假设装箱整数也是合适的锁对象。更合适的解决方案是按照本规则的最终符合规范解决方案中所述，对私有最终锁对象进行同步。

### 不符合规范的代码示例（interned 字符串对象）

此不符合规范的代码示例对 interned 字符串对象进行锁定。

```
private final String lock = new String("LOCK").intern();

public void doSomething() {
    synchronized (lock) {
        // ...
    }
}
```

根据 Java API 类 java.lang.String 文档 [API 2006]：

当调用 intern() 方法时，如果池中已包含通过 equals(Object) 方法确定与此 String 对象相等的字符串，则返回池中的字符串。否则，将此 String 对象添加到池中并返回对此 String 对象的引用。

因此，interned 字符串对象在 JVM 中表现得像全局变量。如本不符合规范的代码示例所示，即使对象的每个实例都维护自己的锁字段，这些字段也都引用一个共享的字符串常量。对字符串常量进行锁定与对布尔常量进行锁定存在相同的重用问题。

此外，如果类可访问，任何其他包中的恶意代码都可以利用此漏洞。有关更多信息，请参见规则 LCK00-J。

### 不符合规范的代码示例（字符串字面量）

此不符合规范的代码示例对最终字符串字面量进行锁定。

```
// This bug was found in jetty-6.1.3 BoundedThreadPool
private final String lock = "LOCK";

public void doSomething() {
    synchronized (lock) {
        // ...
    }
}
```

字符串字面量是常量且会自动 intern。因此，此示例与前面的不符合规范的代码示例存在相同的陷阱。

### 符合规范的解决方案（字符串实例）

此符合规范的解决方案对非 interned 字符串实例进行锁定。

```
private final String lock = new String("LOCK");

public void doSomething() {
    synchronized (lock) {
        // ...
    }
}
```

字符串实例与字符串字面量不同。该实例具有唯一引用和其自身的内置锁，该锁与其他字符串对象实例或字面量不同。尽管如此，更好的方法是对私有最终锁对象进行同步，如下一个符合规范的解决方案所示。

### 符合规范的解决方案（私有最终锁对象）

此符合规范的解决方案对私有最终锁对象进行同步。这是 java.lang.Object 实例有用的少数情况之一。

```
private final Object lock = new Object();

public void doSomething() {
    synchronized (lock) {
        // ...
    }
}
```

有关使用 Object 作为锁的更多信息，请参见规则 LCK00-J。

### 风险评估

大量并发漏洞源于对错误类型的对象进行锁定。重要的是要考虑锁对象的属性，而不仅仅是寻找可用于同步的对象。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| LCK01-J | 中等 | 可能 | 中等 | P8 | L2 |

自动检测 一些静态分析工具可以检测此规则的违规情况。

### 参考文献

- [API 2006] 类 String, Collections
- [Findbugs 2008]
- [Miller 2009] 锁定
- [Pugh 2008] 同步
- [Tutorials 2008] 包装器实现

### LCK02-J. 不要对 getClass() 返回的类对象进行同步

对 Object.getClass() 方法的返回值进行同步可能导致意外行为。每当实现类被子类化时，子类会对子类的类型进行锁定。子类的 Class 对象与父类的 Class 对象完全不同。

> > 根据 Java 语言规范，§4.3.2，“类对象” [JLS 2005]：
> > 声明为 synchronized 的类方法会同步于与该类的 Class 对象关联的锁。

程序员如果将此理解为：使用 getClass() 的子类将对基类的 Class 对象进行同步，这是不正确的。子类实际上会对其自身的 Class 对象进行锁定，这可能与程序员的意图一致，也可能不一致。因此，程序绝不能对 getClass() 返回的类对象进行同步。

程序员的实际意图应明确记录或注释。请注意，当子类未重写可访问的不符合规范的超类方法时，它会继承该方法，这可能导致错误地得出结论：超类的内置锁在子类中可用。

当对类字面量进行同步时，相应的锁对象应对不可信代码不可访问。其他包中的调用者无法访问包私有的类对象；因此，对这些类的内置锁对象进行同步是允许的。有关更多信息，请参见规则 LCK00-J。

### 不符合规范的代码示例（getClass() 锁对象）

在此不符合规范的代码示例中，Base 类的 parse() 方法解析日期并对 getClass() 返回的类对象进行同步。Derived 类也继承 parse() 方法。但是，此继承的方法会对 Derived 的类对象进行同步，因为继承的 parse() 方法对 getClass() 的调用实际上是 this.getClass() 的调用，而 this 参数是对 Derived 类实例的引用。

Derived 类还添加了一个 doSomethingAndParse() 方法，该方法对 Base 类的类对象进行锁定，因为开发人员误解了 Base 中的 parse() 方法始终会对 Base 类对象获取锁，并且 doSomethingAndParse() 必须遵循相同的锁定策略。因此，Derived 类有两种不同的锁定策略，并且不是线程安全的。





```
class Base {
    static DateFormat format =
        DateFormat.getDateInstance(DateFormat.MEDIUM);

    public Date parse(String str) throws ParseException {
        synchronized (getClass()) {
            return format.parse(str);
        }
    }
}

class Derived extends Base {
    public Date doSomethingAndParse(String str) throws ParseException {
        synchronized (Base.class) {
            // ...
            return format.parse(str);
        }
    }
}
```

## 合规方案（类名限定）

在此合规方案中，提供锁的类名（Base）已完全限定。

```
class Base {
    static DateFormat format =
        DateFormat.getDateInstance(DateFormat.MEDIUM);

    public Date parse(String str) throws ParseException {
        synchronized (Base.class) {
            return format.parse(str);
        }
    }
}

// ...
```

此代码示例始终在 Base.class 对象上同步，即使在从 Derived 对象调用时也是如此。

## 合规方案（Class.forName()）

此合规方案使用 Class.forName() 方法在 Base 类的 Class 对象上同步。

```
class Base {
    static DateFormat format =
        DateFormat.getDateInstance(DateFormat.MEDIUM);

    public Date parse(String str) throws ParseException {
        try {
            synchronized (Class.forName("Base")) {
                return format.parse(str);
            }
        } catch (ClassNotFoundException x) {
            // "Base" not found; handle error
        }
        return null;
    }
// ...
```

使用 Class.forName() 加载类时，切勿接受不可信输入作为参数。有关更多信息，请参见规则 SEC03-J。

## 不合规代码示例（getClass() 锁对象，内部类）

此不合规代码示例在 Base 类的 parse() 方法中，对 getClass() 返回的类对象进行同步。Base 类还有一个嵌套的 Helper 类，其 doSomethingAndParse() 方法错误地对 getClass() 返回的值进行同步。

```
class Base {
    static DateFormat format =
        DateFormat.getDateInstance(DateFormat.MEDIUM);

    public Date parse(String str) throws ParseException {
        synchronized (getClass()) { // Synchronizes on Base.class
            return format.parse(str);
        }
    }

    public Date doSomething(String str) throws ParseException {
        return new Helper().doSomethingAndParse(str);
    }

    private class Helper {
        public Date doSomethingAndParse(String str) throws ParseException {
            synchronized (getClass()) { // Synchronizes on Helper.class
                // ...
                return format.parse(str);
            }
        }
    }
}
```

Helper 类中对 getClass() 的调用返回的是 Helper 类对象，而不是 Base 类对象。因此，调用 Base.parse() 的线程锁定的对象与调用 Base.doSomething() 的线程不同。由于内部类存在于包含类的外部类主体中，因此很容易忽略内部类中的并发错误。审查者可能会错误地假设这两个类具有相同的锁定策略。

## 合规方案（类名限定）

此合规方案在 parse() 和 doSomethingAndParse() 方法中使用 Base 类字面量进行同步。

```
class Base {
  // ...
  public Date parse(String str) throws ParseException {
    synchronized (Base.class) {
      return format.parse(str);
    }
  }

  private class Helper {
    public Date doSomethingAndParse(String str) throws ParseException {
      synchronized (Base.class) { // Synchronizes on Base class literal
        // ...
        return format.parse(str);
      }
    }
  }
}
```

因此，Base 和 Helper 均在 Base 的内置锁上锁定。同样，可以使用 Class.forName() 方法代替类字面量。

## 风险评估

对 getClass() 返回的类对象进行同步可能导致不确定性行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| LCK02-J | 中 | 可能 | 中 | P8 | L2 |

## 参考文献

- [API 2006]
- [Findbugs 2008]
- [Pugh 2008] 同步
- [Miller 2009] 锁定

### LCK03-J. 不要在高级并发对象的内置锁上同步

实现 java.util.concurrent.locks 包的 Lock 和 Condition 接口中的一个或两个接口的类的实例称为高级并发对象。即使在代码看似能正常工作的情况下，使用此类对象的内置锁也是一种可疑的做法。因此，与此类对象交互的程序必须仅使用接口提供的高级锁定设施；禁止使用内置锁。当代码从内置锁定重构为 java.util.concurrent 动态锁定实用程序时，通常会出现此问题。

## 不合规代码示例（ReentrantLock）

此不合规代码示例中的 doSomething() 方法在 ReentrantLock 实例的内置锁上同步，而不是在 ReentrantLock 封装的可重入互斥锁 Lock 上同步。

```
private final Lock lock = new ReentrantLock();
public void doSomething() {
    synchronized (lock) {
        // ...
    }
}
```

## 合规方案（lock() 和 unlock()）

此合规方案使用 Lock 接口提供的 lock() 和 unlock() 方法。

```
private final Lock lock = new ReentrantLock();

public void doSomething() {
    lock.lock();
    try {
        // ...
    } finally {
        lock.unlock();
    }
}
```

如果不需要 java.util.concurrent 包的动态锁定实用程序的高级功能，最好使用 Executor 框架或其他并发原语，例如同步和原子类。

## 风险评估

在高级并发实用程序的内置锁上同步可能导致因锁定策略不一致而产生的不确定性行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| LCK03-J | 中 | 可能 | 中 | P8 | L2 |

## 参考文献

- [API 2006]
- [Findbugs 2008]
- [Pugh 2008] 同步
- [Miller 2009] 锁定
- [Tutorials 2008] 包装器实现

### LCK04-J. 如果底层集合可访问，请不要在集合视图上同步

java.util.Collections 接口的文档 [API 2006] 警告在遍历其视图时未对可访问的集合对象进行同步的后果：

在遍历任何集合视图时，用户必须手动对返回的映射进行同步……不遵循此建议可能导致不确定性行为。

任何使用集合视图而非底层集合作为锁对象的类，最终可能会采用两种不同的锁定策略。当底层集合可被多个线程访问时，在集合视图上锁定的类已违反线程安全属性且不安全。因此，既需要在遍历集合视图时进行同步，又具有可访问的底层集合的程序，必须在底层集合上同步；在视图上同步违反此规则。

## 不合规代码示例（集合视图）

此不合规代码示例创建一个 HashMap 对象和两个视图对象：由 mapView 字段封装的空 HashMap 的同步视图，以及由 setView 字段封装的映射键的 set 视图。此示例在 setView 上同步 [Tutorials 2008]。

```
private final Map<Integer, String> mapView =
    Collections.synchronizedMap(new HashMap<Integer, String>());
private final Set<Integer> setView = mapView.keySet();

public Map<Integer, String> getMap() {
    return mapView;
}

public void doSomething() {
    synchronized (setView) { // Incorrectly synchronizes on setView
        for (Integer k : setView) {
            // ...
        }
    }
}
```

在此示例中，HashMap 为 mapView 所代表的同步映射提供底层集合，而 mapView 又为 setView 提供底层集合，如图 10–1 所示。

![](img/b6259be037f5d5ecef45363bf3556257_383_0.png)

图 10–1. 底层集合。





HashMap 对象不可访问，但可以通过公共 getMap() 方法访问 mapView。因为 synchronized 语句使用的是 setView 的内置锁而不是 mapView 的，另一个线程可以修改同步映射并使 k 迭代器失效。

### 合规解决方案（集合锁对象）

```
private final Map<Integer, String> mapView =
    Collections.synchronizedMap(new HashMap<Integer, String>());
private final Set<Integer> setView = mapView.keySet();

public Map<Integer, String> getMap() {
    return mapView;
}

public void doSomething() {
    synchronized (mapView) { // Synchronize on map, rather than set
        for (Integer k : setView) {
            // ...
        }
    }
}
```

此代码是合规的，因为在迭代期间无法更改映射的底层结构。

### 风险评估

对集合视图而非集合对象进行同步可能导致非确定性行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LCK04-J | 低 | 可能 | 中等 | P4 | L3 |

### 参考文献

- [API 2006] 类 Collections
- [Tutorials 2008] 包装器实现

### LCK05-J. 同步对可由不可信代码修改的静态字段的访问

既可以修改静态字段又可以从不可信代码调用的方法必须同步对该静态字段的访问。即使客户端锁定是方法的指定要求，不可信客户端也可能无法同步（无论是无意还是恶意）。因为静态字段由所有客户端共享，不可信客户端可能通过未提供适当锁定而违反协议。

> 根据 Joshua Bloch [Bloch 2008]：
> 
> 如果方法修改静态字段，则必须同步对该字段的访问，即使该方法通常仅由单个线程使用。客户端无法对此类方法执行外部同步，因为无法保证不相关的客户端也会这样做。

在处理不可信代码时，文档化的设计意图无关紧要，因为攻击者总是可以选择忽略文档。

### 不合规代码示例

此不合规代码示例未同步对静态 counter 字段的访问。

```
/* This class is not thread-safe */
public final class CountHits {
  private static int counter;
  public void incrementCounter() {
    counter++;
  }
}
```

此类定义符合规则 VNA02-J，该规则仅适用于承诺线程安全的类。但是，此类具有一个可变的静态 counter 字段，该字段由公共可访问的 incrementCounter() 方法修改。因此，此类不能被可信客户端代码安全地使用，因为不可信代码可能故意未对字段的访问进行外部同步。

### 合规解决方案

此合规解决方案使用静态私有 final 锁来保护 counter 字段，因此不依赖外部同步。此解决方案也符合规则 LCK00-J。

```
/** This class is thread-safe */
public final class CountHits {
    private static int counter;
    private static final Object lock = new Object();

    public void incrementCounter() {
        synchronized (lock) {
            counter++;
        }
    }
}
```

### 风险评估

未能对可由不可信代码修改的静态字段进行内部同步会导致同步不正确的风险，因为不可信代码的作者可能无意或恶意地忽略同步策略。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LCK05-J | 低 | 可能 | 中等 | P4 | L3 |

### 相关准则

- MITRE CWE CWE-820. 缺少同步

### 参考文献

- [API 2006]
- [Bloch 2008] 第 67 条。避免过度同步

### LCK06-J. 不要使用实例锁来保护共享静态数据

程序不得使用实例锁来保护共享静态数据，因为当创建两个或多个类实例时，实例锁无效。因此，未使用静态锁对象会使共享状态处于并发访问的无保护状态。可与不可信代码交互的类的锁对象也必须是私有且 final 的，如规则 LCK00-J 所示。

### 不合规代码示例（用于静态数据的非静态锁对象）

此不合规代码示例试图使用非静态锁对象来保护对静态 counter 字段的访问。当启动两个 Runnable 任务时，它们会创建两个锁对象实例并分别对每个实例加锁。

```
public final class CountBoxes implements Runnable {
 private static volatile int counter;
 // ...
 private final Object lock = new Object();

 @Override public void run() {
 synchronized (lock) {
 counter++;
 // ...
 }
 }

 public static void main(String[] args) {
 for (int i = 0; i < 2; i++) {
 new Thread(new CountBoxes()).start();
 }
 }
}
```

此示例无法防止任一线程观察到 counter 的不一致值，因为在没有适当同步的情况下，volatile 字段上的递增操作不是原子的。（有关详细信息，请参见规则 VNA02-J。）

### 不合规代码示例（用于静态数据的方法同步）

此不合规代码示例使用方法同步来保护对静态类 counter 字段的访问。

```
public final class CountBoxes implements Runnable {
 private static volatile int counter;
 // ...

 public synchronized void run() {
 counter++;
 // ...
 }
 // ...
}
```

在此情况下，方法同步使用与类的每个实例关联的内置锁，而不是与类本身关联的内置锁。因此，使用不同 Runnable 实例构造的线程可能会观察到 counter 的不一致值。

### 合规解决方案（静态锁对象）

此合规解决方案通过对静态对象加锁来确保递增操作的原子性。

```
public class CountBoxes implements Runnable {
    private static int counter;
    // ...
    private static final Object lock = new Object();

    public void run() {
        synchronized (lock) {
            counter++;
            // ...
        }
    }
    // ...
}
```

使用同步时，无需将 counter 变量声明为 volatile。

### 风险评估

使用实例锁来保护共享静态数据可能导致非确定性行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LCK06-J | 中等 | 可能 | 中等 | P8 | L2 |

自动检测 某些静态分析工具可以检测此规则的违规情况。

### 相关准则

- MITRE CWE CWE-667，不正确的锁定

### 参考文献

- [API 2006]

### LCK07-J. 通过以相同顺序请求和释放锁来避免死锁

为了避免多线程 Java 程序中的数据损坏，必须保护共享数据免受并发修改和访问。可以使用同步方法、同步块或 java.util.concurrent 动态锁对象在对象级别执行锁定。但是，过度使用锁定可能导致死锁。

Java 既不防止死锁也不要求检测死锁 [JLS 2005]。当两个或多个线程以不同顺序请求和释放锁时，可能会发生死锁。因此，程序必须通过以相同顺序获取和释放锁来避免死锁。此外，同步应仅限于绝对必要的情况。例如，applet 中的 paint()、dispose()、stop() 和 destroy() 方法绝不应同步，因为它们始终从专用线程调用和触发。此外，Thread.stop() 和 Thread.destroy() 方法已弃用；有关详细信息，请参见规则 THI05-J。

此规则也适用于需要使用有限资源集的程序。例如，当两个或多个线程相互等待释放数据库连接等资源时，可能会出现活跃性问题。可以通过让每个等待线程以随机间隔重试操作，直到成功获取资源来解决这些问题。

### 不合规代码示例（不同的锁顺序）

此不合规代码示例可能因过度同步而死锁。balanceAmount 字段表示特定 BankAccount 对象可用的总余额。用户可以启动一个操作，以原子方式将指定金额从一个账户转移到另一个账户。

```
final class BankAccount {
private double balanceAmount; // Total amount in bank account

BankAccount(double balance) {
this.balanceAmount = balance;
}

// Deposits the amount from this object instance
// to BankAccount instance argument ba
private void depositAmount(BankAccount ba, double amount) {
synchronized (this) {
synchronized (ba) {
if (amount > balanceAmount) {
```





```
throw new IllegalArgumentException(
    "Transfer cannot be completed"
);
}
ba.balanceAmount += amount;
this.balanceAmount -= amount;
}
}
public static void initiateTransfer(final BankAccount first,
    final BankAccount second, final double amount) {
Thread transfer = new Thread(new Runnable() {
    public void run() {
    first.depositAmount(second, amount);
    }
});
transfer.start();
}
```

此类的对象容易发生死锁。拥有两个银行账户的攻击者可以构造两个线程，从两个不同的 BankAccount 对象实例 a 和 b 发起余额转账。例如，考虑以下代码：

```
BankAccount a = new BankAccount(5000);
BankAccount b = new BankAccount(6000);
initiateTransfer(a, b, 1000); // starts thread 1
initiateTransfer(b, a, 1000); // starts thread 2
```

每个转账都在其自身的线程中执行。第一个线程通过将金额存入账户 b 然后从账户 a 提取相同金额，以原子方式将金额从 a 转移到 b。第二个线程执行反向操作；也就是说，它将金额从 b 转移到 a。在执行 depositAmount() 时，第一个线程获取对象 a 的锁。第二个线程可能在第一个线程之前获取对象 b 的锁。随后，第一个线程将请求对象 b 的锁，该锁已由第二个线程持有。第二个线程将请求对象 a 的锁，该锁已由第一个线程持有。这构成了死锁条件，因为两个线程都无法继续。

此不合规代码示例可能会死锁，也可能不会，具体取决于平台的调度细节。当 (1) 两个线程以不同顺序请求相同的两个锁，且 (2) 每个线程都获得一个阻止另一个线程完成其转账的锁时，就会发生死锁。当两个线程请求相同的两个锁，但一个线程在另一个线程开始之前完成其转账时，可以避免死锁。同样，如果两个线程以相同顺序请求相同的两个锁（如果两者都将资金从一个账户转移到第二个账户，就会发生这种情况），或者涉及不同账户的两个转账并发发生，也可以避免死锁。

## 合规解决方案（私有静态最终锁对象）

此合规解决方案在执行任何账户转账之前，通过在私有静态最终锁对象上同步来避免死锁。

```
final class BankAccount {
    private double balanceAmount; // Total amount in bank account
    private static final Object lock = new Object();

    BankAccount(double balance) {
        this.balanceAmount = balance;
    }

    // Deposits the amount from this object instance
    // to BankAccount instance argument ba
    private void depositAmount(BankAccount ba, double amount) {
        synchronized (lock) {
            if (amount > balanceAmount) {
                throw new IllegalArgumentException(
                        "Transfer cannot be completed");
            }
            ba.balanceAmount += amount;
            this.balanceAmount -= amount;
        }
    }

    public static void initiateTransfer(final BankAccount first,
            final BankAccount second, final double amount) {
        Thread transfer = new Thread(new Runnable() {
            @Override public void run() {
                first.depositAmount(second, amount);
            }
        });
        transfer.start();
    }
}
```

在此场景中，当两个线程使用两个不同的 BankAccount 对象同时尝试向对方账户转账时，不会发生死锁。一个线程将获取私有锁，完成其转账，并在另一个线程能够继续之前释放锁。

此解决方案会带来性能损失，因为私有静态锁将系统限制为顺序执行转账。涉及四个不同账户（具有不同目标账户）的两个转账无法并发执行。随着 BankAccount 对象数量的增加，此损失会显著增加。因此，此解决方案无法很好地扩展。

## 合规解决方案（有序锁）

此合规解决方案确保多个锁以相同顺序获取和释放。它要求对 BankAccount 对象具有一致的顺序。因此，BankAccount 类实现 java.lang.Comparable 接口并重写 compareTo() 方法。

```
final class BankAccount implements Comparable<BankAccount> {
    private double balanceAmount; // Total amount in bank account
    private final Object lock;

    private final long id; // Unique for each BankAccount
    private static long nextID = 0; // Next unused ID

    BankAccount(double balance) {
        this.balanceAmount = balance;
        this.lock = new Object();
        this.id = this.nextID++;
    }

    @Override public int compareTo(BankAccount ba) {
        return (this.id > ba.id) ? 1 : (this.id < ba.id) ? -1 : 0;
    }

    // Deposits the amount from this object instance
    // to BankAccount instance argument ba
    public void depositAmount(BankAccount ba, double amount) {
        BankAccount former, latter;
        if (compareTo(ba) < 0) {
            former = this;
            latter = ba;
        } else {
            former = ba;
            latter = this;
        }
        synchronized (former) {
            synchronized (latter) {
                if (amount > balanceAmount) {
                    throw new IllegalArgumentException(
                            "Transfer cannot be completed");
                }
                ba.balanceAmount += amount;
                this.balanceAmount -= amount;
            }
        }
    }

    public static void initiateTransfer(final BankAccount first,
            final BankAccount second, final double amount) {
        Thread transfer = new Thread(new Runnable() {
            @Override public void run() {
                first.depositAmount(second, amount);
            }});
        transfer.start();
    }
}
```

每当发生转账时，两个 BankAccount 对象都会被排序，以便先获取第一个对象的锁，再获取第二个对象的锁。当两个线程尝试在同一两个账户之间进行转账时，它们都会先尝试获取第一个账户的锁，再获取第二个账户的锁。因此，一个线程会获取两个锁，完成转账，并在另一个线程能够继续之前释放两个锁。

与之前的合规解决方案不同，此解决方案允许多个并发转账，只要转账涉及不同的账户。

## 合规解决方案（ReentrantLock）

在此合规解决方案中，每个 BankAccount 都有一个 java.util.concurrent.locks.ReentrantLock。这种设计允许 depositAmount() 方法尝试获取两个账户的锁，如果失败则释放锁，并在必要时稍后重试。

```
final class BankAccount {
    private double balanceAmount; // Total amount in bank account
    private final Lock lock = new ReentrantLock();
    private final Random number = new Random(123L);

    BankAccount(double balance) {
        this.balanceAmount = balance;
    }

    // Deposits amount from this object instance
    // to BankAccount instance argument ba
    private void depositAmount(BankAccount ba, double amount)
            throws InterruptedException {

        while (true) {
            if (this.lock.tryLock()) {
                try {
                    if (ba.lock.tryLock()) {
                        try {
                            if (amount > balanceAmount) {
                                throw new IllegalArgumentException(
                                        "Transfer cannot be completed");
                            }
                            ba.balanceAmount += amount;
                            this.balanceAmount -= amount;
                            break;
                        } finally {
                            ba.lock.unlock();
                        }
                    }
                } finally {
                    this.lock.unlock();
                }
            }
        }

        int n = number.nextInt(1000);
        int TIME = 1000 + n; // 1 second + random delay to prevent livelock
        Thread.sleep(TIME);
    }

    public static void initiateTransfer(final BankAccount first,
            final BankAccount second, final double amount) {

        Thread transfer = new Thread(new Runnable() {
            public void run() {
                try {
                    first.depositAmount(second, amount);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt(); // Reset interrupted status
                }
            }
        });
    }
}
```




} });
 transfer.start();
 }

在此合规解决方案中，死锁是不可能的，因为锁永远不会被无限期地持有。如果当前对象的锁已被获取但第二个锁不可用，则会释放第一个锁，并且线程会休眠指定的时间，然后再次尝试获取锁。

使用此锁定策略的代码行为与使用传统监视器锁的同步代码类似。ReentrantLock 还提供多种其他功能。例如，当另一个线程已经持有锁时，tryLock() 方法会立即返回 false。此外，java.util.concurrent.locks.ReentrantReadWriteLock 类具有多读者/单写者语义，当某些线程需要锁来写入信息而其他线程需要锁来并发读取信息时，它非常有用。

## 不合规代码示例（不同的锁顺序，递归）

以下不可变 WebRequest 类封装了服务器接收到的 Web 请求：

```java
// Immutable WebRequest
public final class WebRequest {
  private final long bandwidth;
  private final long responseTime;

  public WebRequest(long bandwidth, long responseTime) {
    this.bandwidth = bandwidth;
    this.responseTime = responseTime;
  }

  public long getBandwidth() {
    return bandwidth;
  }

  public long getResponseTime() {
    return responseTime;
  }
}
```

每个请求都关联一个响应时间，以及完成请求所需的网络带宽测量值。

此不合规代码示例监控 Web 请求，并提供用于计算处理传入请求所需的平均带宽和响应时间的例程。

```java
public final class WebRequestAnalyzer {
    private final Vector<WebRequest> requests = new Vector<WebRequest>();

    public boolean addWebRequest(WebRequest request) {
        return requests.add(new WebRequest(request.getBandwidth(),
                request.getResponseTime()));
    }

    public double getAverageBandwidth() {
        if (requests.size() == 0) {
            throw new IllegalStateException("The vector is empty!");
        }
        return calculateAverageBandwidth(0, 0);
    }

    public double getAverageResponseTime() {
        if (requests.size() == 0) {
            throw new IllegalStateException("The vector is empty!");
        }
        return calculateAverageResponseTime(requests.size() - 1, 0);
    }

    private double calculateAverageBandwidth(int i, long bandwidth) {
        if (i == requests.size()) {
            return bandwidth / requests.size();
        }
        synchronized (requests.elementAt(i)) {
            bandwidth += requests.get(i).getBandwidth();
            // Acquires locks in increasing order
            return calculateAverageBandwidth(++i, bandwidth);
        }
    }

    private double calculateAverageResponseTime(int i, long responseTime) {
        if (i == -1) {
            return responseTime / requests.size();
        }
        synchronized (requests.elementAt(i)) {
            responseTime += requests.get(i).getResponseTime();
            // Acquires locks in decreasing order
            return calculateAverageResponseTime(--i, responseTime);
        }
    }
}
```

监控应用程序围绕 `WebRequestAnalyzer` 类构建，该类使用 `requests` 向量维护 Web 请求列表，并包含 `addWebRequest()` setter 方法。任何线程都可以通过调用 `getAverageBandwidth()` 和 `getAverageResponseTime()` 方法来请求所有 Web 请求的平均带宽或平均响应时间。

这些方法通过在向量的各个元素（Web 请求）上持有锁来使用细粒度锁定。这些锁允许在计算仍在进行时添加新请求。因此，当方法返回结果时报告的统计数据是准确的。

不幸的是，此不合规代码示例容易发生死锁，因为这些方法的同步区域中的递归调用以相反的数值顺序获取内置锁。也就是说，`calculateAverageBandwidth()` 从索引 0 到 `requests.size() - 1` 请求锁，而 `calculateAverageResponseTime()` 则从 `index requests.size() - 1` 到 0 请求锁。由于递归，两种方法都不会释放先前获取的锁。当两个线程以不按顺序的方式调用这些方法时，就会发生死锁，因为一个线程调用 `calculateAverageBandwidth()`，而另一个线程在任一方法执行完毕之前调用 `calculateAverageResponseTime()`。

例如，当向量中有 20 个请求，并且一个线程调用 `getAverageBandwidth()` 时，该线程会获取向量中第一个元素 `WebRequest` 0 的内置锁。同时，如果第二个线程调用 `getAverageResponseTime()`，它会获取向量中最后一个元素 `WebRequest` 19 的内置锁。因此，会发生死锁，因为两个线程都无法获取继续其计算所需的所有锁。

请注意，`addWebRequest()` 方法也与 `calculateAverageResponseTime()` 存在竞争条件。在遍历向量时，可以向向量添加新元素，从而使先前计算的结果无效。可以通过在向量的最后一个元素（当其至少包含一个元素时）上加锁，然后再在该元素上插入来防止此竞争条件。

## 合规解决方案

在此合规解决方案中，两个计算方法以相同的顺序获取和释放锁，从向量中的第一个 Web 请求开始。

```java
public final class WebRequestAnalyzer {
    private final Vector<WebRequest> requests = new Vector<WebRequest>();

    public boolean addWebRequest(WebRequest request) {
        return requests.add(new WebRequest(request.getBandwidth(),
                request.getResponseTime()));
    }

    public double getAverageBandwidth() {
        if (requests.size() == 0) {
            throw new IllegalStateException("The vector is empty!");
        }
        return calculateAverageBandwidth(0, 0);
    }

    public double getAverageResponseTime() {
        if (requests.size() == 0) {
            throw new IllegalStateException("The vector is empty!");
        }
        return calculateAverageResponseTime(0, 0);
    }

    private double calculateAverageBandwidth(int i, long bandwidth) {
        if (i == requests.size()) {
            return bandwidth / requests.size();
        }
        synchronized (requests.elementAt(i)) {
            // Acquires locks in increasing order
            bandwidth += requests.get(i).getBandwidth();
            return calculateAverageBandwidth(++i, bandwidth);
        }
    }

    private double calculateAverageResponseTime(int i, long responseTime) {
        if (i == requests.size()) {
            return responseTime / requests.size();
        }
        synchronized (requests.elementAt(i)) {
            // Acquires locks in increasing order
            responseTime += requests.get(i).getResponseTime();
            return calculateAverageResponseTime(++i, responseTime);
        }
    }
}
```

因此，当一个线程正在计算平均带宽或响应时间时，另一个线程无法干扰或引起死锁。每个线程必须首先在第一个 Web 请求上同步，这在任何先前的计算完成之前都无法发生。

在 addWebRequest() 中对向量的最后一个元素加锁是不必要的，原因有二。首先，所有方法都按递增顺序获取锁。其次，对向量的更新会反映在计算结果中。

## 风险评估

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| LCK07-J | 低 | 可能 | 高 | P3 | L3 |

## 自动检测

某些静态分析工具可以检测对此规则的违反。

## 相关指南

- CERT C 安全编码标准 CON35-C. 通过按预定义顺序加锁来避免死锁
- MITRE CWE CWE-833. 死锁

## 参考文献

- [JLS 2005] 第 17 章，线程和锁
- [Halloway 2000]

### LCK08-J. 确保在异常条件下释放主动持有的锁

异常条件可能会绕过锁的释放，从而导致死锁。

根据 Java API [API 2006]:

> ReentrantLock 由最后成功锁定但尚未解锁它的线程拥有。当锁未由另一个线程拥有时，调用 lock 的线程将返回并成功获取锁。

因此，任何线程中未释放的锁都将阻止其他线程获取同一锁。程序必须在异常条件下释放所有主动持有的锁。用于方法和块同步的类对象的内置锁会在异常条件下（例如线程异常终止）自动释放。

## 不合规代码示例（受检异常）

此不合规代码示例使用 ReentrantLock 保护资源，但在对打开的文件执行操作时发生异常时未能释放锁。当抛出异常时，控制权转移到 catch 块，对 unlock() 的调用无法执行。




```
public final class Client {
    public void doSomething(File file) {
        final Lock lock = new ReentrantLock();
        InputStream in = null;
        try {
            lock.lock();
            in = new FileInputStream(file);

            // Perform operations on the open file

            lock.unlock();
        } catch (FileNotFoundException x) {
            // Handle exception
        } finally {
            if (in != null) {
                try {
                    in.close();
                } catch (IOException x) {
                    // Handle exception
                }
            }
        }
    }
}
```

### 合规解决方案（finally 块）

此合规解决方案在获取锁后立即将可能抛出异常的操作封装在 try 块中。锁在 try 块之前立即获取，这保证了在 finally 块执行时锁被持有。在 finally 块中调用 lock.unlock() 可确保无论是否发生异常，锁都会被释放。

```
public final class Client {
    public void doSomething(File file) {
        final Lock lock = new ReentrantLock();
        InputStream in = null;
        lock.lock();
        try {
            in = new FileInputStream(file);

            // Perform operations on the open file
        } catch (FileNotFoundException fnf) {
            // Forward to handler
        } finally {
            lock.unlock();
            if (in != null) {
                try {
                    in.close();
                } catch (IOException e) {
                    // Forward to handler
                }
            }
        }
    }
}
```

### 合规解决方案（执行周围惯用法）

执行周围惯用法提供了一种通用机制来执行资源分配和清理操作，以便客户端可以专注于仅指定所需功能。此惯用法减少了客户端代码中的杂乱，并为资源管理提供了一种安全机制。

在此合规解决方案中，客户端的 doSomething() 方法通过实现 LockAction 接口的 doSomethingWithFile() 方法仅提供所需功能，而无需管理锁的获取和释放或文件的打开和关闭操作。ReentrantLockAction 类封装了所有资源管理操作。

```
public interface LockAction {
    void doSomethingWithFile(InputStream in);
}

public final class ReentrantLockAction {
    public static void doSomething(File file, LockAction action) {
        Lock lock = new ReentrantLock();
        InputStream in = null;
        lock.lock();
        try {
            in = new FileInputStream(file);
            action.doSomethingWithFile(in);
        } catch (FileNotFoundException fnf) {
            // Forward to handler
        } finally {
            lock.unlock();
        }

        if (in != null) {
            try {
                in.close();
            } catch (IOException e) {
                // Forward to handler
            }
        }
    }
}

public final class Client {
    public void doSomething(File file) {
        ReentrantLockAction.doSomething(file, new LockAction() {
            public void doSomethingWithFile(InputStream in) {
                // Perform operations on the open file
            }
        });
    }
}
```

### 不合规代码示例（未检查异常）

此不合规代码示例使用 ReentrantLock 来保护 java.util.Date 实例——请回顾，java.util.Date 在设计上是线程不安全的。

```
final class DateHandler {
    private final Date date = new Date();
    final Lock lock = new ReentrantLock();

    public void doSomething(String str) {
        lock.lock();
        String dateString = date.toString();
        if (str.equals(dateString)) {
            // ...
        }
        // ...
        lock.unlock();
    }
}
```

因为 `doSomething()` 方法未检查 `str` 是否为 null 引用，可能会发生运行时异常，从而阻止锁被释放。

### 合规解决方案（finally 块）

此合规解决方案将所有可能抛出异常的操作封装在 try 块中，并在相关的 finally 块中释放锁。因此，即使发生运行时异常，锁也会被释放。

```
final class DateHandler {
    private final Date date = new Date();
    final Lock lock = new ReentrantLock();

    public void doSomething(String str) {
        lock.lock();
        try {
            String dateString = date.toString();
            if (str != null && str.equals(dateString)) {
                // ...
            }
            // ...
        } finally {
            lock.unlock();
        }
    }
}
```

doSomething() 方法还通过确保字符串不包含 null 引用来避免抛出 NullPointerException。

### 风险评估

在异常情况下未能释放锁可能导致线程饥饿和死锁。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|------|--------|--------|----------|--------|------|
| LCK08-J | 低 | 可能 | 低 | P9 | L2 |

### 相关漏洞

GERONIMO-2234 问题报告描述了 Geronimo 应用服务器中的一个漏洞。如果用户单击密钥库 portlet，用户将在没有警告的情况下锁定默认密钥库。这会导致生成崩溃和堆栈跟踪。此外，服务器无法重新启动，因为锁从未被清除。

### 相关指南

- MITRE CWE CWE-883. 死锁

### 参考文献

- [API 2006] 类 ReentrantLock

### LCK09-J. 持有锁时不得执行可能阻塞的操作

在执行耗时或阻塞操作时持有锁会严重降低系统性能，并可能导致饥饿。此外，如果相互依赖的线程无限期阻塞，可能会导致死锁。阻塞操作包括网络、文件和控制台 I/O（例如 Console.readLine()）以及对象序列化。无限期延迟线程也构成阻塞操作。因此，程序在持有锁时不得执行阻塞操作。

当 JVM 与通过不可靠网络运行的文件系统交互时，文件 I/O 可能会带来巨大的性能损失。在这种情况下，持有锁时应避免通过网络进行文件 I/O。可能会阻塞等待输出流锁或 I/O 完成的文件操作（例如日志记录）可以在专用线程中执行，以加快任务处理。日志请求可以添加到队列中，假设队列的 put() 操作相比文件 I/O 开销很小 [Goetz 2006a]。

- 1. https://issues.apache.org/jira/browse/GERONIMO-2234

### 不合规代码示例（延迟线程）

此不合规代码示例定义一个接受时间参数的实用方法。

```
public synchronized void doSomething(long time)
        throws InterruptedException {
    // ...
    Thread.sleep(time);
}
```

由于该方法是 synchronized 的，当线程挂起时，其他线程无法使用该类的 synchronized 方法。当前对象的监视器继续被持有，因为 Thread.sleep() 方法缺乏同步语义。

### 合规解决方案（内置锁）

此合规解决方案定义带有超时参数而非时间值的 doSomething() 方法。使用 Object.wait() 而非 Thread.sleep() 允许设置一个超时期间，在此期间通知可能会唤醒线程。

```
public synchronized void doSomething(long timeout)
        throws InterruptedException {
    // ...
    while (<condition does not hold>) {
        wait(timeout); // Immediately releases the current monitor
    }
}
```

进入等待状态时，当前对象的监视器会立即释放。超时期间结束后，线程在重新获取当前对象的监视器后恢复执行。

根据 Java API 类 Object 文档 [API 2006]：

请注意，wait 方法会将当前线程放入此对象的等待集中，因此仅解锁此对象；当前线程可能正在同步的任何其他对象在线程等待期间保持锁定。此方法只应由此对象监视器的所有者线程调用。

程序必须确保持有其他对象锁的线程在进入等待状态之前适当释放这些锁。有关等待和通知的更多指导，请参阅规则 THI03-J 和 THI02-J。

### 不合规代码示例（网络 I/O）

此不合规代码示例定义一个 sendPage() 方法，用于将 Page 对象从服务器发送到客户端。当多个线程请求并发访问时，该方法是 synchronized 的，以保护 pageBuff 数组。

```java
// Class Page is defined separately.
// It stores and returns the Page name via getName()
Page[] pageBuff = new Page[MAX_PAGE_SIZE];

public synchronized boolean sendPage(Socket socket, String pageName)
        throws IOException {
    // Get the output stream to write the Page to
    ObjectOutputStream out =
            new ObjectOutputStream(socket.getOutputStream());

    // Find the Page requested by the client
    // (this operation requires synchronization
    Page targetPage = null;
    for (Page p : pageBuff) {
        if (p.getName().compareTo(pageName) == 0) {
            targetPage = p;
        }
    }

    // Requested Page does not exist
    if (targetPage == null) {
        return false;
    }

    // Send the Page to the client
    // (does not require any synchronization)
    out.writeObject(targetPage);
}
```




out.flush();
out.close();
return true;
}

在同步的 sendPage() 方法中调用 writeObject() 可能会在高延迟网络或网络连接本身存在丢包的情况下，导致延迟和类似死锁的情况。

## 合规解决方案

此合规解决方案将过程分解为一系列步骤：

- 1. 对需要同步的数据结构执行操作。
- 2. 创建要发送的对象的副本。
- 3. 在单独的非同步方法中执行网络调用。

在此合规解决方案中，非同步的 sendPage() 方法调用同步的 getPage() 方法从 pageBuff 数组中检索请求的 Page。检索到 Page 后，sendPage() 调用非同步的 deliverPage() 方法将 Page 交付给客户端。

```
// No synchronization
public boolean sendPage(Socket socket, String pageName) {
    Page targetPage = getPage(pageName);

    if (targetPage == null){
        return false;
    }
    return deliverPage(socket, targetPage);
}

// Requires synchronization
private synchronized Page getPage(String pageName) {
    Page targetPage = null;

    for (Page p : pageBuff) {
        if (p.getName().equals(pageName)) {
            targetPage = p;
        }
    }
    return targetPage;
}
```

// Return false if an error occurs, true if successful
public boolean deliverPage(Socket socket, Page page) {
  ObjectOutputStream out = null;
  boolean result = true;
  try {
    // Get the output stream to write the Page to
    out = new ObjectOutputStream(socket.getOutputStream());
    // Send the page to the client
    out.writeObject(page);
    out.flush();
  } catch (IOException io) {
    result = false;
  } finally {
    if (out != null) {
      try {
        out.close();
      } catch (IOException e) {
        result = false;
      }
    }
  }
  return result;
}
```

## 异常

LCK09-EX0：为调用者提供适当终止机制的类被允许违反此规则。参见规则 THI04-J。

LCK09-EX1：需要多个锁的方法在等待其余锁可用时可以持有多个锁。这构成一个有效的例外，尽管程序员必须遵循其他适用规则，尤其是规则 LCK07-J，以避免死锁。

## 风险评估

在同步区域内执行阻塞或耗时较长的操作可能会导致系统死锁或无响应。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| LCK09-J | 低 | 可能 | 高 | P2 | L3 |

## 相关指南

CERT C 安全编码标准 CON36-C. 持有锁时不得执行可能阻塞的操作

## 参考文献

- [API 2006] 类 Object
- [Grosso 2001] 第 10 章，序列化
- [JLS 2005] 第 17 章，线程和锁
- [Rotem 2008] 分布式计算的谬误解释

### LCK10-J. 不要使用双重检查锁定习语的错误形式

延迟初始化会推迟成员字段或由成员字段引用的对象的构造，直到实际需要实例时才进行，而不是在类的构造函数中计算字段值或构造引用的对象。延迟初始化有助于打破类和实例初始化中的有害循环依赖。它还能实现其他优化 [Bloch 2005a]。

延迟初始化使用类方法或实例方法，具体取决于成员对象是否为静态。该方法检查实例是否已创建，如果未创建，则创建它。当实例已存在时，该方法直接返回该实例。

```
// Correct single threaded version using lazy initialization
final class Foo {
  private Helper helper = null;

  public Helper getHelper() {
    if (helper == null) {
      helper = new Helper();
    }
    return helper;
  } // ...
}
```

在多线程应用程序中，延迟初始化必须进行同步，以防止多个线程创建多余的成员对象实例：

```
// Correct multithreaded version using synchronization
final class Foo {
private Helper helper = null;

public synchronized Helper getHelper() {
    if (helper == null) {
        helper = new Helper();
    }
    return helper;
}
// ...
}
```

双重检查锁定习语通过将同步限制在计算字段值或为字段构造新实例的罕见情况，并在检索已创建的实例或值的常见情况下省略同步，从而提高性能。

双重检查锁定习语的错误形式包括那些允许发布未初始化或部分初始化对象的形式。因此，只有那些对 helper 引用和 Helper 实例的完整构造都正确建立 happens-before 关系的双重检查锁定习语形式才被允许。

## 不符合规范的代码示例

双重检查锁定模式使用块同步而非方法同步，并在尝试同步之前安装额外的空引用检查。此不符合规范的代码示例使用了双重检查锁定习语的错误形式。

```
// "Double-Checked Locking" idiom
final class Foo {
private Helper helper = null;
public Helper getHelper() {
    if (helper == null) {
        synchronized (this) {
            if (helper == null) {
                helper = new Helper();
            }
        }
    }
    return helper;
}

// Other methods and members...
}
```

根据 Pugh [Pugh 2004]:

初始化 Helper 对象的写入和对 helper 字段的写入可以乱序执行或被感知为乱序。结果，调用 getHelper() 的线程可能会看到指向 Helper 对象的非空引用，但看到 helper 对象字段的默认值，而不是构造函数中设置的值。

即使编译器没有重排这些写入，在多处理器上，处理器或内存系统也可能重排这些写入，如在另一个处理器上运行的线程所感知的那样。

此代码还违反了规则 TSM03-J。

## 合规解决方案（Volatile）

此合规解决方案将 helper 字段声明为 volatile。

```
// Works with acquire/release semantics for volatile
// Broken under JDK 1.4 and earlier
final class Foo {
  private volatile Helper helper = null;

  public Helper getHelper() {
    if (helper == null) {
      synchronized (this) {
        if (helper == null) {
          helper = new Helper();
        }
      }
    }
    return helper;
  }
}
```

当线程初始化 Helper 对象时，该线程与任何检索并返回该实例的其他线程之间建立 happens-before 关系 [Pugh 2004, Manson 2004]。

## 合规解决方案（静态初始化）

此合规解决方案在静态变量的声明中初始化 helper 字段 [Manson 2006]。

```
final class Foo {
private static final Helper helper = new Helper();
public static Helper getHelper() {
return helper;
}
}
```

在声明时或从静态初始化器中初始化的静态变量，保证在对其他线程可见之前已完全构造。然而，此解决方案放弃了延迟初始化的优势。

## 合规解决方案（按需初始化持有者类习语）

此合规解决方案使用按需初始化持有者类习语，该习语通过在静态 Holder 内部类中声明静态变量来隐式包含延迟初始化。

```
final class Foo {
// Lazy initialization
private static class Holder {
static Helper helper = new Helper();
}
public static Helper getInstance() {
return Holder.helper;
}
}
```

静态 helper 字段的初始化被推迟到调用 getInstance() 方法时。所需的 happens-before 关系由类加载器加载和初始化 Holder 实例的操作以及Java内存模型提供的保证共同创建。与双重检查锁定习语相比，此习语是延迟初始化静态字段的更好选择 [Bloch 2008]。然而，此习语不能用于延迟初始化实例字段 [Bloch 2001]。

## 合规解决方案（ThreadLocal 存储）

此合规解决方案（最初由 Alexander Terekhov [Pugh 2004] 提出）使用 ThreadLocal 对象来跟踪每个单独线程是否已参与


创建所需 happens-before 关系的同步。每个线程仅在同步的 createHelper() 方法中将非空值存储到其线程局部 perThreadInstance 中；因此，任何看到空值的线程都必须通过调用 createHelper() 来建立必要的 happens-before 关系。

```java
final class Foo {
    private final ThreadLocal<Foo> perThreadInstance =
            new ThreadLocal<Foo>();
    private Helper helper = null;

    public Helper getHelper() {
        if (perThreadInstance.get() == null) {
            createHelper();
        }
        return helper;
    }

    private synchronized void createHelper() {
        if (helper == null) {
            helper = new Helper();
        }
        // Any non-null value can be used as an argument to set()
        perThreadInstance.set(this);
    }
}
```

### 合规解决方案（不可变）

在此合规解决方案中，假设 Helper 类是不可变的。Java 内存模型（JMM）保证不可变对象在对任何其他线程可见之前已完全构造。此外，getHelper() 方法中的块同步足以确保所有能够看到 helper 字段非空值的方法都对 helper 引用的更新具有适当的 happens-before 关系。这种同步与前述 JMM 保证相结合，确保只有完全初始化的 Helper 对象对看到非空值的线程可见。因此，此合规解决方案正确地创建了所需的两个 happens-before 关系。

```java
public final class Helper {
    private final int n;

    public Helper(int n) {
        this.n = n;
    }
}
```

```
// Other fields and methods, all fields are final
}

final class Foo {
    private Helper helper = null;

    public Helper getHelper() {
        if (helper == null) {
            synchronized (this) {
                if (helper == null) {
                    helper = new Helper();
                }
            }
        }
        return helper;
    }
}
```

### 异常

LCK10-EX0：对于 32 位原始值（例如 `int` 或 `Float`），允许使用双重检查锁定习语的非合规形式 [Pugh 2004]，尽管不鼓励这种用法。非合规形式在看到原始值已初始化版本的线程之间建立了必要的 happens-before 关系。第二个 happens-before 关系（用于引用对象字段的初始化）没有实际价值，因为对最多 32 位原始值的非同步读写保证是原子的。因此，在这种情况下，非合规形式建立了唯一需要的 happens-before 关系。但是，请注意，非合规形式对 `long` 或 `double` 无效，因为对 64 位原始值的非同步读写缺乏原子性保证，因此需要第二个 happens-before 关系来保证所有线程只看到完全赋值的 64 位值。（参见规则 VNA05-J。）

### 风险评估

使用双重检查锁定习语的错误形式可能导致同步问题，并可能暴露部分初始化的对象。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LCK10-J | 低 | 可能 | 中等 | P4 | L3 |

### 相关指南

MITRE CWE CWE-609. 双重检查锁定

### 参考文献

- [API 2006]
- [Bloch 2001] 第 48 条。同步对共享可变数据的访问
- [Bloch 2008] 第 71 条。审慎使用延迟初始化
- [JLS 2005] §12.4. 类和接口的初始化
- [Pugh 2004]

### LCK11-J. 使用不承诺其锁定策略的类时避免客户端锁定

根据 Goetz 及其同事 [Goetz 2006a]：

客户端锁定涉及使用对象 X 用于保护其自身状态的锁来保护使用某个对象 X 的客户端代码。要使用客户端锁定，您必须知道 X 使用什么锁。

当线程安全类承诺并明确记录其锁定策略时，客户端锁定是可以接受的，但 Goetz 及其同事警告不要滥用它 [Goetz 2006a]：

如果为类添加另一个原子操作的扩展很脆弱，因为它将类的锁定代码分布在对象层次结构中的多个类上，那么客户端锁定更加脆弱，因为它涉及将类 C 的锁定代码放入与 C 完全无关的类中。在不承诺其锁定策略的类上使用客户端锁定时应格外小心。

支持客户端锁定的类的文档应明确说明其适用性。例如，类 `java.util.concurrent.ConcurrentHashMap <K, V>` 不应用于客户端锁定，因为其文档 [API 2006] 说明：

但是，尽管所有操作都是线程安全的，检索操作不涉及锁定，也没有任何支持以阻止所有访问的方式锁定整个表。在依赖其线程安全但不依赖其同步细节的程序中，此类与 `HashTable` 完全互操作。

仅当类的文档推荐时，才允许使用客户端锁定。例如，java.util.Collections 类的 synchronizedList() 包装器方法的文档 [API 2006] 说明：

为了保证串行访问，至关重要的是，对支撑列表的所有访问都通过返回的列表完成。用户在遍历返回的列表时必须手动对其进行同步。不遵循此建议可能导致非确定性行为。

当支撑列表对不受信任的客户端不可访问时，此建议与规则 LCK04-J 一致。

### 不合规代码示例（内置锁）

此不合规代码示例使用了一个无法重构的线程安全 Book 类。重构可能不可能，例如，当源代码无法审查或该类是无法扩展的通用库的一部分时。

```java
final class Book {
    // Could change its locking policy in the future
    // to use private final locks
    private final String title;
    private Calendar dateIssued;
    private Calendar dateDue;

    Book(String title) {
        this.title = title;
    }

    public synchronized void issue(int days) {
        dateIssued = Calendar.getInstance();
        dateDue = Calendar.getInstance();
        dateDue.add(dateIssued.DATE, days);
    }

    public synchronized Calendar getDueDate() {
        return dateDue;
    }
}
```

该类未承诺其锁定策略（即，它保留在不通知的情况下更改其锁定策略的权利）。此外，它未记录调用者可以安全地使用客户端锁定。BookWrapper 客户端类在 renew() 方法中通过对 Book 实例进行同步来使用客户端锁定。

```
// Client
public class BookWrapper {
    private final Book book;

    BookWrapper(Book book) {
        this.book = book;
    }

    public void issue(int days) {
        book.issue(days);
    }

    public Calendar getDueDate() {
        return book.getDueDate();
    }

    public void renew() {
        synchronized (book) {
        if (book.getDueDate().before(Calendar.getInstance())) {
            throw new IllegalStateException("Book overdue");
        } else {
            book.issue(14); // Issue book for 14 days
        }
        }
    }
}
```

如果 Book 类将来更改其同步策略，BookWrapper 类的锁定策略可能会悄然失效。例如，如果 Book 被修改为使用规则 LCK00-J 推荐的私有最终锁对象，则 BookWrapper 类的锁定策略将失效。这是因为调用 BookWrapper.getDueDate() 的线程将使用其新锁定策略对线程安全的 Book 执行操作。然而，调用 renew() 方法的线程将始终对 Book 实例的内置锁进行同步。因此，实现将使用两个不同的锁。

### 合规解决方案（私有最终锁对象）

此合规解决方案使用私有最终锁对象，并使用此锁同步 BookWrapper 类的方法。





```java
public final class BookWrapper {
    private final Book book;
    private final Object lock = new Object();

    BookWrapper(Book book) {
        this.book = book;
    }

    public void issue(int days) {
        synchronized (lock) {
            book.issue(days);
        }
    }

    public Calendar getDueDate() {
        synchronized (lock) {
            return book.getDueDate();
        }
    }

    public void renew() {
        synchronized (lock) {
            if (book.getDueDate().before(Calendar.getInstance())) {
                throw new IllegalStateException("Book overdue");
            } else {
                book.issue(14); // Issue book for 14 days
            }
        }
    }
}
```

BookWrapper 类的锁定策略现在与 Book 实例的锁定策略独立。

## 不合规代码示例（类扩展和可访问成员锁）

Goetz 及其同事描述了使用类扩展为线程安全类添加功能的脆弱性 [Goetz 2006a]：

与直接向类中添加代码相比，扩展更为脆弱，因为同步策略的实现现在分布在多个分别维护的源文件中。如果基础类通过选择不同的锁来保护其状态变量而更改其同步策略，子类将会微妙且静默地崩溃，因为它不再使用正确的锁来控制对基类状态的并发访问。

在这个不合规代码示例中，PrintableIPAddressList 类扩展了线程安全的 IPAddressList 类。PrintableIPAddressList 在 addAndPrintIPAddresses() 方法中对 IPAddressList.ips 进行加锁。这是客户端加锁的另一个示例，因为子类正在使用由其超类拥有和加锁的对象。

```java
// This class could change its locking policy in the future,
// for example, if new non-atomic methods are added
class IPAddressList {
  private final List<InetAddress> ips =
      Collections.synchronizedList(new ArrayList<InetAddress>());

  public List<InetAddress> getList() {
    return ips; // No defensive copies required
               // as visibility is package-private
  }

  public void addIPAddress(InetAddress address) {
    ips.add(address);
  }
}

class PrintableIPAddressList extends IPAddressList {
  public void addAndPrintIPAddresses(InetAddress address) {
    synchronized (getList()) {
      addIPAddress(address);
      InetAddress[] ia =
          (InetAddress[]) getList().toArray(new InetAddress[0]);
      // ...
    }
  }
}
```

如果按照规则 LCK00-J 的建议，将 IPAddressList 类修改为在私有 final 锁对象上阻止同步，则 PrintableIPAddressList 子类将会静默崩溃。此外，如果使用了 Collections.synchronizedList() 之类的包装器，客户端将难以确定被包装的类的类型 [Goetz 2006a]。

## 合规解决方案（组合）

这个合规解决方案包装了 IPAddressList 类的一个对象，并提供同步访问器来操作对象的状态。组合提供封装优势，通常开销极小。有关组合的更多信息，请参阅规则 OBJ02-J。

```java
// Class IPAddressList remains unchanged
class PrintableIPAddressList {
    private final IPAddressList ips;

    public PrintableIPAddressList(IPAddressList list) {
        this.ips = list;
    }

    public synchronized void addIPAddress(InetAddress address) {
        ips.addIPAddress(address);
    }

    public synchronized void addAndPrintIPAddresses(InetAddress address) {
        addIPAddress(address);
        InetAddress[] ia =
        // (InetAddress[]) ips.getList().toArray(new InetAddress[0]);
        ...
    }
}
```

在这种情况下，组合允许 PrintableIPAddressList 类使用其自身的内置锁，与底层列表类的锁独立。底层集合不需要线程安全，因为 PrintableIPAddressList 包装器通过发布其自身的同步等效方法来防止直接访问其方法。即使底层类在将来更改其锁定策略，这种方法也能提供一致的加锁 [Goetz 2006a]。

## 风险评估

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LCK11-J | 低 | 可能 | 中等 | P4 | L3 |

## 参考文献

- [API 2006] 类 Vector、类 WeakReference、类 ConcurrentHashMap<K, V>
- [JavaThreads 2004] 8.2，同步和集合类
- [Goetz 2006a] 4.4.1，客户端加锁；4.4.2，组合；以及 5.2.1，ConcurrentHashMap
- [Lee 2009] Map & 复合操作

## 线程 API (THI)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| THI00-J. 不要调用 Thread.run() | 388 |
| THI01-J. 不要调用 ThreadGroup 方法 | 390 |
| THI02-J. 通知所有等待线程而非单个线程 | 394 |
| THI03-J. 始终在循环中调用 wait() 和 await() 方法 | 401 |
| THI04-J. 确保执行阻塞操作的线程可以被终止 | 404 |
| THI05-J. 不要使用 Thread.stop() 来终止线程 | 412 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| THI00-J | 低 | 可能 | 中等 | P4 | L3 |
| THI01-J | 低 | 可能 | 中等 | P4 | L3 |
| THI02-J | 低 | 不太可能 | 中等 | P2 | L3 |
| THI03-J | 低 | 不太可能 | 中等 | P2 | L3 |
| THI04-J | 低 | 可能 | 中等 | P4 | L3 |
| THI05-J | 低 | 可能 | 中等 | P4 | L3 |

### THI00-J. 不要调用 Thread.run()

线程启动可能会产生误导，因为代码看似正在正确执行其功能，但实际上是由错误的线程执行的。调用 `Thread.start()` 方法指示 Java 运行时使用启动的线程来开始执行线程的 `run()` 方法。直接调用 `Thread` 对象的 `run()` 方法是不正确的。当直接调用 `Thread` 对象的 `run()` 方法时，`run()` 方法中的语句由当前线程执行，而不是由新创建的线程执行。此外，如果 `Thread` 对象是通过实例化未重写 `run()` 方法的 `Thread` 子类构造的，而不是从 `Runnable` 对象构造的，那么对子类的 `run()` 方法的任何调用都将调用 `Thread.run()`，而 `Thread.run()` 什么也不做。因此，程序不得直接调用 `Thread` 对象的 `run()` 方法。

### 不合规代码示例

这个不合规代码示例在当前线程的上下文中显式调用 `run()`。

```java
public final class Foo implements Runnable {
    @Override public void run() {
        // ...
    }

    public static void main(String[] args) {
        Foo foo = new Foo();
        new Thread(foo).run();
    }
}
```

新创建的线程从未启动，因为错误地假设 `run()` 会启动新线程。因此，`run()` 方法中的语句由当前线程执行，而不是由新线程执行。

### 合规解决方案

这个合规解决方案正确地使用 `start()` 方法告诉 Java 运行时启动一个新线程。

```java
public final class Foo implements Runnable {
    @Override public void run() {
        // ...
    }

    public static void main(String[] args) {
        Foo foo = new Foo();
        new Thread(foo).start();
    }
}
```

### 异常

THI00-EX0：在单元测试期间可以直接调用 run() 方法。请注意，此方法不能用于测试类是否适用于多线程使用。

给定一个使用 runnable 参数构造的 Thread 对象，在调用 Thread.run() 方法时，可以将 Thread 对象强制转换为 Runnable 以消除分析器诊断。

```java
public void sampleRunTest() {
    Thread thread = new Thread(new Runnable() {
        @Override public void run() {
            // ...
        }
    });
    ((Runnable) thread).run(); // THI00-EX0: Does not start a new thread
}
```

在调用 run() 方法之前将线程强制转换为 Runnable，可以记录显式调用 Thread.run() 是故意的。强烈建议在调用旁边添加解释性注释。

THI00-EX1：涉及启动新线程的运行时系统代码被允许直接调用 Thread 对象的 run() 方法；这是可正常工作的 Java 运行时系统的明显必要条件。请注意，此异常适用于用户编写代码的可能性极小。





### 风险评估

启动线程不正确可能导致意外行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| THI00-J | 低 | 可能 | 中等 | P4 | L3 |

### 自动化检测

对 Thread.run() 方法直接调用的自动化检测很简单。对允许的特定调用进行可靠的自动化判定可能不可行。启发式方法可能有用。

### 相关指南

- MITRE CWE CWE-572. 调用 Thread.run() 而不是 start()

### 参考文献

- [API 2006] 接口 Runnable 和类 Thread

### THI01-J. 不要调用 ThreadGroup 方法

Java 中的每个线程在创建时都会被分配到一个线程组。这些组由 java.lang.ThreadGroup 类实现。当未显式指定线程组名称时，Java 虚拟机 (JVM) 会分配主默认组 [Tutorials 2008]。ThreadGroup 类的便捷方法可用于一次性操作属于某个线程组的所有线程。例如，ThreadGroup.interrupt() 方法会中断线程组中的所有线程。线程组还通过将线程限制在组内，使其避免与其他组中的线程干扰，从而帮助加强分层安全性 [JavaThreads 2004]。

尽管线程组有助于保持线程有序，但程序员很少从中受益，因为 ThreadGroup 类的许多方法已被弃用（例如，allowThreadSuspend()、resume()、stop() 和 suspend()）。此外，许多未弃用的方法已过时，因为它们提供的理想功能很少。具有讽刺意味的是，少数 ThreadGroup 方法甚至不是线程安全的 [Bloch 2001]。

不安全但未弃用的方法包括

- ThreadGroup.activeCount()

根据 Java API，activeCount() 方法 [API 2006]：

返回该线程组中活动线程数量的估计值。

此方法常用作线程枚举的前置步骤。从未启动的线程仍然驻留在线程组中，并被视为活动线程。活动计数也受某些系统线程存在与否的影响 [API 2006]。因此，activeCount() 方法可能无法反映线程组中实际运行的任务数量。

- ThreadGroup.enumerate()

根据 Java API，ThreadGroup 类文档 [API 2006]：

> [enumerate() 方法] 将该线程组及其子组中的每个活动线程复制到指定数组中。应用程序应使用 activeCount 方法来估计数组应有多大。如果数组太短无法容纳所有线程，则多余的线程将被静默忽略。

使用 ThreadGroup API 关闭线程也存在陷阱。因为 stop() 方法已被弃用，程序需要替代方法来停止线程。根据《Java 编程语言》[JPL 2006]：

> 一种方法是，启动终止的线程加入其他线程，从而知道这些线程何时终止。但是，应用程序可能需要维护其创建的线程列表，因为仅仅检查 ThreadGroup 可能会返回不会终止且 join 不会返回的库线程。

Executor 框架为管理线程的逻辑分组提供了更好的 API，并为处理关闭和线程异常提供了安全设施 [Bloch 2008]。因此，程序不得调用 ThreadGroup 方法。

### 不符合规范的代码示例

此不符合规范的代码示例包含一个 NetworkHandler 类，该类维护一个控制器线程。控制器线程将每个新请求委派给工作线程。为了演示本示例中的竞态条件，控制器线程通过从其 run() 方法依次启动三个线程来处理三个请求。所有线程都定义为属于 Chief 线程组。

```
final class HandleRequest implements Runnable {
public void run() {
// Do something
}
}
```

```java
public final class NetworkHandler implements Runnable {
private static ThreadGroup tg = new ThreadGroup("Chief");

@Override public void run() {
new Thread(tg, new HandleRequest(), "thread1").start();
new Thread(tg, new HandleRequest(), "thread2").start();
new Thread(tg, new HandleRequest(), "thread3").start();
}

public static void printActiveCount(int point) {
System.out.println("Active Threads in Thread Group " + tg.getName() +
" at point(" + point + ")." + " " + tg.activeCount());
}

public static void printEnumeratedThreads(Thread[] ta, int len) {
System.out.println("Enumerating all threads...");
for (int i = 0; i < len; i++) {
System.out.println("Thread " + i + " = " + ta[i].getName());
}
}

public static void main(String[] args) throws InterruptedException {
// Start thread controller
Thread thread = new Thread(tg, new NetworkHandler(), "controller");
thread.start();

// Gets the active count (insecure)
Thread[] ta = new Thread[tg.activeCount()];

printActiveCount(1); // P1
// Delay to demonstrate TOCTOU condition (race window)
Thread.sleep(1000);
// P2: the thread count changes as new threads are initiated
printActiveCount(2);
// Incorrectly uses the (now stale) thread count obtained at P1
int n = tg.enumerate(ta);
// Silently ignores newly initiated threads
printEnumeratedThreads(ta, n); // (between P1 and P2)

// This code destroys the thread group if it does
// not have any live threads
for (Thread thr : ta) {
thr.interrupt();
while(thr.isAlive());
}
tg.destroy();
}
}
```

此实现包含时间检查-时间使用（TOCTOU）漏洞，因为它在不确保原子性的情况下获取计数并枚举列表。如果在 main() 方法中调用 activeCount() 之后、调用 enumerate() 之前发生一个或多个新请求，则组中的线程总数会增加，但枚举列表 ta 只会包含初始数量，即两个线程引用：main 和 controller。因此，程序将无法计入 Chief 线程组中新启动的线程。

对 ta 数组的任何后续使用都不安全。例如，调用 destroy() 方法销毁线程组及其子组将无法按预期工作。调用 destroy() 的前提条件是线程组必须为空且没有正在执行的线程。代码试图通过中断线程组中的每个线程来符合前提条件。但是，在调用 destroy() 方法时，线程组不会为空，从而抛出 java.lang.IllegalThreadStateException。

### 符合规范的解决方案

此符合规范的解决方案使用固定线程池而不是 ThreadGroup 来分组其三个任务。java.util.concurrent.ExecutorService 接口提供用于管理线程池的方法。尽管该接口缺少查找活跃执行线程数量或枚举线程的方法，但逻辑分组有助于控制整个组的行为。例如，调用 shutdownPool() 方法会终止特定线程池所属的所有线程。

```java
public final class NetworkHandler {
    private final ExecutorService executor;
    NetworkHandler(int poolSize) {
        this.executor = Executors.newFixedThreadPool(poolSize);
    }
    public void startThreads() {
        for (int i = 0; i < 3; i++) {
            executor.execute(new HandleRequest());
        }
    }
    public void shutdownPool() {
        executor.shutdown();
    }
    public static void main(String[] args) {
        NetworkHandler nh = new NetworkHandler(3);
        nh.startThreads();
        nh.shutdownPool();
    }
}
```

在 Java SE 5.0 之前，需要在单独线程中捕获未捕获异常的应用程序必须扩展 ThreadGroup 类，因为这是提供所需功能的唯一直接方法。具体来说，应用程序的 UncaughtExceptionHandler 只能通过子类化 ThreadGroup 来控制。在较新版本的 Java 中，UncaughtExceptionHandler 使用由 Thread 类封装的接口按线程基础进行维护。因此，ThreadGroup 类提供的独特功能很少 [Goetz 2006a]，[Bloch 2008]。有关在线程池中使用未捕获异常处理程序的更多信息，请参阅 TPS03-J。

### 风险评估

使用 ThreadGroup API 可能导致竞态条件、内存泄漏和对象状态不一致。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| THI01-J | 低 | 可能 | 中等 | P4 | L3 |

### 参考文献

- [API 2006] 方法 activeCount 和 enumerate；类 ThreadGroup 和 Thread
- [Bloch 2001] 第 53 条。避免使用线程组
- [Bloch 2008] 第 73 条。避免使用线程组
- [Goetz 2006a] 第 7.3.1 节，未捕获异常处理程序
- [JavaThreads 2004] 第 13.1 节，ThreadGroups
- [JPL 2006] 第 23.3.3 节，关闭策略
- [SDN 2006] Bug ID 4089701 和 4229558
- [Tutorials 2008]

### THI02-J. 通知所有等待线程而非单个线程

调用 Object.wait() 的线程期望在其条件谓词变为真时醒来并恢复执行。为了符合 THI03-J，等待线程在接收到通知时必须测试其条件谓词，如果谓词为假，则必须恢复等待。




java.lang.Object 包的 notify() 和 notifyAll() 方法分别用于唤醒一个等待线程或多个等待线程。这些方法必须由持有与等待线程相同对象锁的线程调用；如果从任何其他线程调用，这些方法会抛出 IllegalMonitorStateException。notifyAll() 方法会唤醒在对象锁上等待的所有线程，并允许条件谓词为 true 的线程恢复执行。此外，如果所有条件谓词计算结果为 true 的线程在进入等待状态之前持有特定锁，那么在被通知后，只有其中一个线程会重新获取锁。推测，其他线程将恢复等待。notify() 方法只唤醒一个线程，不保证通知哪个特定线程。所选线程如果其条件谓词不满足，则被允许恢复等待；这往往违背了通知的目的。

因此，仅在满足以下所有条件时，才允许调用 notify() 方法：

- 所有等待线程具有相同的条件谓词。
- 所有线程在唤醒后执行相同的操作集。也就是说，对于 notify() 的单次调用，可以选择任意一个线程唤醒并恢复。
- 通知时只需要唤醒一个线程。

这些条件由提供无状态服务或实用程序的相同线程满足。

java.util.concurrent.locks 实用程序提供 Condition.signal() 和 Condition.signalAll() 方法，以唤醒在 Condition.await() 调用上阻塞的线程。使用 java.util.concurrent.locks Lock 对象时，需要 Condition 对象。虽然 Lock 对象允许使用 Object.wait()、Object.notify() 和 Object.notifyAll() 方法，但规则 LCK03-J 禁止此类用法。使用 Lock 对象进行同步的代码使用与 Lock 对象关联的一个或多个 Condition 对象，而不是使用其自身的内置锁。这些对象直接与 Lock 对象强制执行的锁定策略交互。因此，await()、signal() 和 signalAll() 方法用于替代 wait()、notify() 和 notifyAll() 方法。

除非满足以下所有条件，否则不得使用 signal() 方法：

- 每个等待线程的 Condition 对象相同。
- 所有线程在唤醒后必须执行相同的操作集。这意味着，对于 signal() 的单次调用，可以选择任意一个线程唤醒并恢复。
- 接收到信号时只需要唤醒一个线程。

或满足以下所有条件：

- 每个线程使用唯一的 Condition 对象。
- 每个 Condition 对象都与同一个 Lock 对象关联。

安全使用时，signal() 方法的性能优于 signalAll()。

## 不合规代码示例 (notify())

此不合规代码示例展示了多个线程正在执行一个复杂的多步骤过程。每个线程执行由 time 字段标识的步骤。每个线程等待 time 字段指示该执行相应线程步骤的时间。执行步骤后，每个线程先递增 time，然后通知负责下一步骤的线程。

```java
public final class ProcessStep implements Runnable {
    private static final Object lock = new Object();
    private static int time = 0;
    private final int step; // Perform operations when field time
    // reaches this value

    public ProcessStep(int step) {
        this.step = step;
    }

    @Override public void run() {
        try {
            synchronized (lock) {
                while (time != step) {
                    lock.wait();
                }
            }

            // Perform operations
            time++;
            lock.notify();
        } catch (InterruptedException ie) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        }
    }

    public static void main(String[] args) {
        for (int i = 4; i >= 0; --i) {
            new Thread(new ProcessStep(i)).start();
        }
    }
}
```

此不合规代码示例违反了活性属性。每个线程都有不同的条件谓词，因为每个线程在继续之前都要求 step 具有不同的值。Object.notify() 方法一次只唤醒一个线程。除非它碰巧唤醒了需要执行下一步骤的线程，否则程序将发生死锁。

## 合规解决方案 (notifyAll())

在此合规解决方案中，每个线程完成其步骤，然后调用 notifyAll() 来通知等待线程。准备就绪的线程可以执行其任务，而所有条件谓词为 false（循环条件表达式为 true）的线程会立即恢复等待。

仅修改了不合规代码示例中的 run() 方法，如下所示：

```java
public final class ProcessStep implements Runnable {
    private static final Object lock = new Object();
    private static int time = 0;
    private final int step; // Perform operations when field time
    // reaches this value

    public ProcessStep(int step) {
        this.step = step;
    }

    @Override public void run() {
        try {
            synchronized (lock) {
                while (time != step) {
                    lock.wait();
                }
            }

            // Perform operations
            time++;
            lock.notifyAll(); // Use notifyAll() instead of notify()
        } catch (InterruptedException ie) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        }
    }
}
```

## 不合规代码示例 (Condition 接口)

此不合规代码示例与 notify() 的不合规代码示例类似，但使用 Condition 接口进行等待和通知。

```java
public class ProcessStep implements Runnable {
    private static final Lock lock = new ReentrantLock();
    private static final Condition condition = lock.newCondition();
    private static int time = 0;
    private final int step; // Perform operations when field time
    // reaches this value

    public ProcessStep(int step) {
        this.step = step;
    }

    @Override public void run() {
        lock.lock();
        try {
            while (time != step) {
                condition.await();
            }

            // Perform operations

            time++;
            condition.signal();
        } catch (InterruptedException ie) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        } finally {
            lock.unlock();
        }
    }

    public static void main(String[] args) {
        for (int i = 4; i > 0; i--) {
            new Thread(new ProcessStep(i)).start();
        }
    }
}
```

与 Object.notify() 类似，signal() 方法可能会唤醒任意线程。

## 合规解决方案 (signalAll())

此合规解决方案使用 signalAll() 方法来通知所有等待线程。在 await() 返回之前，当前线程会重新获取与此条件关联的锁。当线程返回时，保证它持有此锁 [API 2006]。准备就绪的线程可以执行其任务，而所有条件谓词为 false 的线程恢复等待。

仅修改了不合规代码示例中的 run() 方法，如下所示：

```java
public class ProcessStep implements Runnable {
    private static final Lock lock = new ReentrantLock();
    private static final Condition condition = lock.newCondition();
    private static int time = 0;
    private final int step; // Perform operations when field time
    // reaches this value

    public ProcessStep(int step) {
        this.step = step;
    }

    @Override public void run() {
        lock.lock();
        try {
            while (time != step) {
                condition.await();
            }

            // Perform operations
            time++;
            condition.signalAll();
        } catch (InterruptedException ie) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        } finally {
            lock.unlock();
        }
    }
}
```

## 合规解决方案 (每个线程唯一 Condition)

此合规解决方案为每个线程分配其自己的条件。所有 Condition 对象都对所有线程可访问。

```java
// Declare class as final because its constructor throws an exception
public final class ProcessStep implements Runnable {
    private static final Lock lock = new ReentrantLock();
    private static int time = 0;
    private final int step; // Perform operations when field time
    // reaches this value

    private static final int MAX_STEPS = 5;
    private static final Condition[] conditions = new Condition[MAX_STEPS];
}
```


```
public ProcessStep(int step) {
    if (step >= MAX_STEPS) {
        this.step = step;
        conditions[step] = lock.newCondition();
    } else {
        throw new IllegalArgumentException("Too many threads");
    }
}

@Override public void run() {
    Lock.lock();
    try {
        while (time != step) {
            conditions[step].await();
        }
    }
    // Perform operations
    time++;
    if (step + 1 < conditions.length) {
        conditions[step + 1].signal();
    }
} catch (InterruptedException ie) {
    Thread.currentThread().interrupt(); // Reset interrupted status
} finally {
    lock.unlock();
}

public static void main(String[] args) {
    for (int i = MAX_STEPS - 1; i >= 0; i--) {
        ProcessStep ps = new ProcessStep(i);
        new Thread(ps).start();
    }
}
}
```

尽管使用了 signal() 方法，但只有与唯一 Condition 变量对应的条件谓词的线程才会唤醒。

此合规解决方案仅在不可信代码无法使用此类的实例创建线程时才安全。

## 风险评估

通知单个线程而非所有等待线程可能会违反系统的活性属性。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| THI02-J | 低 | 不大 | 中 | P2 | L3 |

## 相关指南

CERT C 安全编码标准 CON38-C. 通知所有在条件变量上等待的线程，而非单个线程

## 参考文献

- [API 2006] java.util.concurrent.locks.Condition 接口
- [JLS 2005] 第 17 章，线程与锁
- [Goetz 2006a] 第 14.2.4 节，通知
- [Bloch 2001] 条目 50. 切勿在循环外调用 wait

### THI03-J. 始终在循环中调用 wait() 和 await() 方法

Object.wait() 方法暂时放弃对锁的占有，以便其他可能正在请求该锁的线程可以继续执行。Object.wait() 必须始终从同步块或同步方法中调用。等待线程仅在被通知后才会恢复执行，这通常是由其他线程调用 notify() 或 notifyAll() 方法所致。wait() 方法必须从检查条件谓词是否成立的循环中调用。请注意，条件谓词是循环中条件表达式的否定。例如，从向量中移除元素的条件谓词是 !isEmpty()，而 while 循环条件的条件表达式是 isEmpty()。下面是在向量为空时调用 wait() 方法的正确方式：

```
private Vector vector;
// ...
public synchronized void consumeElement() throws InterruptedException {
    synchronized (vector) {
        while (vector.isEmpty()) {
            vector.wait();
        }
    }
    // Resume when condition holds
}
```

通知机制会通知等待线程，并允许其检查其条件谓词。在另一个线程中调用 notify() 或 notifyAll() 无法精确确定哪个等待线程将被恢复。条件谓词语句允许被通知的线程在接收到通知时确定是否应恢复执行。当线程需要阻塞直到条件变为 true 时，条件谓词也很有用，例如，在读取数据之前等待输入流上的数据到达。

在使用 wait/notify 机制时，安全性和活性都是需要关注的问题。安全性属性要求所有对象在多线程环境中保持一致的状态 [Lea 2000a]。活性属性要求每个操作或方法调用都能不受中断地执行完成。

为保证活性，程序必须在调用 wait() 方法之前测试 while 循环条件。这种早期检查用于确定另一个线程是否已经满足条件谓词并发送了通知。在发送通知后调用 wait() 方法会导致无限期阻塞。

为保证安全性，程序必须在从 wait() 方法返回后测试 while 循环条件。虽然 wait() 的设计意图是阻塞直到收到通知，但它仍必须包裹在循环中，以防止以下漏洞 [Bloch 2001]：

- 线程中间人——第三个线程可以在发送通知与接收线程恢复执行之间的间隔期间获取共享对象的锁。第三个线程可以更改对象的状态，使其处于不一致状态。这是一种 TOCTOU 竞争条件。
- 恶意通知——当条件谓词为 false 时，可能会收到随机或恶意的通知。此类通知会取消 wait()。
- 误送通知——接收到 notifyAll() 信号后线程执行的顺序未指定。因此，不相关的线程可能开始执行并发现其条件谓词已满足。因此，它可能会恢复执行，尽管它本应保持休眠。
- 虚假唤醒——某些 JVM 实现容易发生虚假唤醒，导致等待线程在没有收到通知的情况下醒来 [API 2006]。

出于这些原因，程序必须在 wait() 方法返回后检查条件谓词。while 循环是在调用 wait() 之前和之后检查条件谓词的最佳选择。

同样，Condition 接口的 await() 方法也必须在循环中调用。根据 Java API [API 2006]，接口 Condition：

在等待 Condition 时，出于对底层平台语义的让步，通常允许发生“虚假唤醒”。这对大多数应用程序的实际影响很小，因为 Condition 应始终在循环中等待，并测试正在等待的状态谓词。实现可以消除虚假唤醒的可能性，但建议应用程序开发人员始终假设它们可能发生，并且始终在循环中等待。

新代码应使用 java.util.concurrent.locks 锁和并发工具来代替 wait/notify 机制。但是，符合此规则其他要求的旧代码被允许依赖 wait/notify 机制。

## 不合规代码示例

此不合规代码示例在传统的 if 块中调用 wait() 方法，并在收到通知后未检查后置条件。如果通知是意外或恶意的，线程可能会过早唤醒。

```
synchronized (object) {
    if (<condition does not holds>) {
        object.wait();
    }
    // Proceed when condition holds
}
```

## 合规解决方案

此合规解决方案在 while 循环中调用 wait() 方法，以在调用 wait() 之前和之后都检查条件。

```
synchronized (object) {
    while (<condition does not hold>) {
        object.wait();
    }
    // Proceed when condition holds
}
```

java.util.concurrent.locks.Condition.await() 方法的调用也必须包裹在类似的循环中。

## 风险评估

未能将 wait() 或 await() 方法包裹在 while 循环中可能导致无限期阻塞和拒绝服务 (DoS)。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| THI03-J | 低 | 不大 | 中 | P2 | L3 |

## 参考文献

- [API 2006] 类 Object
- [Bloch 2001] 条目 50. 切勿在循环外调用 wait
- [Lea 2000a] 3.2.2，监视器机制；1.3.2，活性
- [Goetz 2006a] 第 14.2 节，使用条件队列

### THI04-J. 确保执行阻塞操作的线程可以被终止

在网络或文件 I/O 操作上阻塞的线程和任务必须为调用者提供显式终止机制，以防止 DoS 漏洞。

## 不合规代码示例（阻塞 I/O，volatile 标志）

此不合规代码示例使用 volatile done 标志来指示可以安全地关闭线程，如规则 THI05-J 所建议。但是，当线程因调用 readLine() 方法而阻塞在网络 I/O 上时，它无法在网络 I/O 完成之前响应新设置的标志。因此，线程终止可能会无限期延迟。

```
// Thread-safe class
public final class SocketReader implements Runnable {
    private final Socket socket;
    private final BufferedReader in;
    private volatile boolean done = false;
    private final Object lock = new Object();

    public SocketReader(String host, int port) throws IOException {
        this.socket = new Socket(host, port);
        this.in = new BufferedReader(
                new InputStreamReader(this.socket.getInputStream())
        );
    }
}
```





// Only one thread can use the socket at a particular time
@Override public void run() {
    try {
        synchronized (lock) {
            readData();
        }
    } catch (IOException ie) {
        // Forward to handler
    }
}

public void readData() throws IOException {
    String string;
    while (!done && (string = in.readLine()) != null) {
        // Blocks until end of stream (null)
    }
}

public void shutdown() {
    done = true;
}

public static void main(String[] args)
    throws IOException, InterruptedException {
    SocketReader reader = new SocketReader("somehost", 25);
    Thread thread = new Thread(reader);
    thread.start();
    Thread.sleep(1000);
    reader.shutdown(); // Shutdown the thread
}
```

## 不符合规范的代码示例（阻塞 I/O，可中断）

此不符合规范的代码示例与前一个示例类似，但使用线程中断来关闭线程。java.net.Socket 上的网络 I/O 对线程中断无响应。

```
// Thread-safe class
public final class SocketReader implements Runnable {
    // other methods...

    public void readData() throws IOException {
        String string;
        while (!Thread.interrupted() && (string = in.readLine()) != null) {
// Blocks until end of stream (null)
}
}

public static void main(String[] args)
throws IOException, InterruptedException {
SocketReader reader = new SocketReader("somehost", 25);
Thread thread = new Thread(reader);
thread.start();
Thread.sleep(1000);
thread.interrupt(); // Interrupt the thread
}
}
```

## 符合规范的解决方案（关闭套接字连接）

此符合规范的解决方案通过在 shutdown() 方法中关闭套接字来终止阻塞的网络 I/O。当套接字关闭时，readLine() 方法会抛出 SocketException，从而允许线程继续执行。请注意，无法在同时干净且立即停止线程的同时保持连接活跃。

```
public final class SocketReader implements Runnable {
// other methods...

public void readData() throws IOException {
try {
while ((String s = in.readLine()) != null) {
// Blocks until end of stream (null)
}
} finally {
shutdown();
}
}

public void shutdown() throws IOException {
socket.close();
}

public static void main(String[] args)
throws IOException, InterruptedException {
SocketReader reader = new SocketReader("somehost", 25);
Thread thread = new Thread(reader);
thread.start();
Thread.sleep(1000);
reader.shutdown();
}
}
```

After the shutdown() method is called from main(), the finally block in readData() executes and calls shutdown() again, closing the socket for a second time. However, when the socket has already been closed, this second call does nothing.

When performing asynchronous I/O, a java.nio.channels.Selector can be unblocked by invoking either its close() or its wakeup() method.

When additional operations must be performed after emerging from the blocked state, use a boolean flag to indicate pending termination. When supplementing the code with such a flag, the shutdown() method should also set the flag to false so that the thread can cleanly exit from the while loop.

## 符合规范的解决方案（可中断通道）

此符合规范的解决方案使用可中断通道 java.nio.channels.SocketChannel，而不是 Socket 连接。如果执行网络 I/O 的线程在读取数据时使用 Thread.interrupt() 方法被中断，则该线程会收到 ClosedByInterruptException，并且通道会立即关闭。线程的中断状态也会被设置。

```
public final class SocketReader implements Runnable {
    private final SocketChannel sc;
    private final Object lock = new Object();

    public SocketReader(String host, int port) throws IOException {
        sc = SocketChannel.open(new InetSocketAddress(host, port));
    }

    @Override public void run() {
        ByteBuffer buf = ByteBuffer.allocate(1024);
        try {
            synchronized (lock) {
                while (!Thread.interrupted()) {
                    sc.read(buf);
                    // ...
                }
            }
        }
    } catch (IOException ie) {
        // Forward to handler
    }
}

public static void main(String[] args)
    throws IOException, InterruptedException {
    SocketReader reader = new SocketReader("somehost", 25);
    Thread thread = new Thread(reader);
    thread.start();
    Thread.sleep(1000);
    thread.interrupt();
}
}
```

This technique interrupts the current thread. However, it stops the thread only because the code polls the thread's interrupted status with the Thread.interrupted() method and terminates the thread when it is interrupted. Using a SocketChannel ensures that the condition in the while loop is tested as soon as an interruption is received, even though the read is normally a blocking operation. Similarly, invoking the interrupt() method of a thread blocked on a java.nio.channels.Selector also causes that thread to awaken.

## 不符合规范的代码示例（数据库连接）

此不符合规范的代码示例展示了一个线程安全的 DBConnector 类，该类为每个线程创建一个 JDBC 连接。每个连接属于一个线程，不被其他线程共享。这是一种常见用例，因为 JDBC 连接旨在单线程使用。

```
public final class DBConnector implements Runnable {
    private final String query;

    DBConnector(String query) {
        this.query = query;
    }

    @Override public void run() {
        Connection connection;
        try {
            // Username and password are hard coded for brevity
            connection = DriverManager.getConnection(
"jdbc:driver:name",
"username",
"password"
);
Statement stmt = connection.createStatement();
ResultSet rs = stmt.executeQuery(query);
// ...
} catch (SQLException e) {
// Forward to handler
}
// ...
}

public static void main(String[] args) throws InterruptedException {
DBConnector connector = new DBConnector("suitable query");
Thread thread = new Thread(connector);
thread.start();
Thread.sleep(5000);
thread.interrupt();
}
}
```

Database connections, like sockets, lack inherent interruptibility. Consequently, this design fails to support the client's attempts to cancel a task by closing the resource when the corresponding thread is blocked on a long-running query, such as a join.

## 符合规范的解决方案（Statement.cancel()）

此符合规范的解决方案在连接周围使用 ThreadLocal 包装器，以便调用 initialValue() 方法的线程使用唯一的连接实例。这种方法允许提供 cancelStatement()，以便其他线程或客户端在需要时中断长时间运行的查询。cancelStatement() 方法调用 Statement.cancel() 方法。

```
public final class DBConnector implements Runnable {
private final String query;
private volatile Statement stmt;

DBConnector(String query) {
this.query = query;
if (getConnection() != null) {
try {
stmt = getConnection().createStatement();
} catch (SQLException e) {
// Forward to handler
}
}

private static final ThreadLocal<Connection> connectionHolder =
new ThreadLocal<Connection>() {
Connection connection = null;
@Override public Connection initialValue() {
try {
// ...
connection = DriverManager.getConnection(
"jdbc:driver:name",
"username",
"password");
} catch (SQLException e) {
// Forward to handler
}
return connection;
};
};

public Connection getConnection() {
return connectionHolder.get();
}

public boolean cancelStatement() { // Allows client to cancel statement
if (stmt != null) {
try {
stmt.cancel();
return true;
} catch (SQLException e) {
// Forward to handler
}
}
return false;
}

@Override public void run() {
try {
if ((stmt == null) || (stmt.getConnection() != getConnection())) {
throw new IllegalStateException();
}
ResultSet rs = stmt.executeQuery(query);
// ...
} catch (SQLException e) {
// Forward to handler
}
// ...
}
public static void main(String[] args) throws InterruptedException {
DBConnector connector = new DBConnector("suitable query");
Thread thread = new Thread(connector);
thread.start();
Thread.sleep(5000);
connector.cancelStatement();
}
}
```

The Statement.cancel() method cancels the query, provided the database management system (DBMS) and driver both support cancellation. It is impossible to cancel the query if either the DBMS or the driver fail to support cancellation.

According to the Java API, interface Statement documentation [API 2006]:

By default, only one ResultSet object per Statement object can be open at the same time. As a result, if the reading of one ResultSet object is interleaved with the reading of another, each must have been generated by different Statement objects.

This compliant solution ensures that only one ResultSet is associated with the Statement belonging to an instance, and consequently, only one thread can access the query results.

## 风险评估

Failure to provide facilities for thread termination can cause nonresponsiveness and DoS.

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| THI04-J | 低 | 可能 | 中等 | P4 | L3 |

## 参考文献

[API 2006] 类 Thread，方法 stop，接口 ExecutorService

[Darwin 2004] 24.3，停止线程

[JDK7 2008] Java 线程原语弃用





[JPL 2006] 14.12.1, 不要停止; 23.3.3, 关闭策略
[JavaThreads 2004] 2.4, 停止线程的两种方法
[Goetz 2006a] 第 7 章, 取消和关闭

### THI05-J. 不要使用 Thread.stop() 来终止线程

当线程被允许正常退出时，线程会保持类不变量。当程序员认为任务已完成、请求已取消，或程序或 JVM 必须迅速关闭时，他们常试图突然终止线程。

某些线程 API 是为了方便线程弃用、恢复和终止而引入的，但后来因固有的设计缺陷而被弃用。例如，`Thread.stop()` 方法会导致线程立即抛出 `ThreadDeath` 异常，这通常会停止线程。有关弃用方法的更多信息可在规则 MET02-J 中找到。

调用 `Thread.stop()` 会导致释放线程已获取的所有锁，可能会暴露由这些锁保护的对象，而这些对象可能处于不一致状态。线程可能会捕获 `ThreadDeath` 异常，并使用 `finally` 块来尝试修复不一致的对象或对象。然而，这需要仔细检查所有同步方法和块，因为 `ThreadDeath` 异常可能在线程执行的任何点抛出。此外，代码必须受到保护，以防止在执行 `catch` 或 `finally` 块时可能发生的 `ThreadDeath` 异常 [Sun 1999]。因此，程序不得调用 `Thread.stop()`。

从安全策略文件中删除 `java.lang.RuntimePermission stopThread` 权限可防止使用 `Thread.stop()` 方法停止线程。虽然这种方法保证了程序不能使用 `Thread.stop()` 方法，但仍然强烈不推荐。现有的受信任的自定义代码如果使用 `Thread.stop()` 方法，大概依赖于系统执行此操作的能力。此外，系统可能无法正确处理由此产生的安全异常。另外，第三方库也可能依赖于使用 `Thread.stop()` 方法。

有关在 JVM 突然关闭时防止数据损坏的信息，请参阅规则 MET09-J。

## 不符合规范的代码示例（已弃用的 Thread.stop()）

此不符合规范的代码示例显示一个线程，该线程用伪随机数填充向量。在给定的时间量后，线程被强制停止。

```java
public final class Container implements Runnable {
    private final Vector<Integer> vector = new Vector<Integer>(1000);

    public Vector<Integer> getVector() {
        return vector;
    }

    @Override
    public synchronized void run() {
        Random number = new Random(123L);
        int i = vector.capacity();
        while (i > 0) {
            vector.add(number.nextInt(100));
            i--;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Thread thread = new Thread(new Container());
        thread.start();
        Thread.sleep(5000);
        thread.stop();
    }
}
```

由于 Vector 类是线程安全的，多个线程对其共享实例执行的操作预期会使其保持一致状态。例如，Vector.size() 方法始终返回向量中的正确元素数量，即使在对向量进行并发更改后也是如此，因为向量实例使用其自身的内置锁来防止其他线程在其状态暂时不一致时访问它。

然而，Thread.stop() 方法会导致线程停止其正在执行的操作并抛出 ThreadDeath 异常。随后释放所有已获取的锁 [API 2006]。如果线程在被停止时正在向向量中添加新整数，则向量将在处于不一致状态时变得可访问。例如，这可能导致 Vector.size() 返回不正确的元素计数，因为元素计数在添加元素后才递增。

## 符合规范的解决方案（Volatile 标志）

此符合规范的解决方案使用 volatile 标志来请求线程终止。shutdown() 访问器方法用于将标志设置为 true。线程的 run() 方法轮询 done 标志，并在其设置时终止。

```java
public final class Container implements Runnable {
    private final Vector<Integer> vector = new Vector<Integer>(1000);
    private volatile boolean done = false;

    public Vector<Integer> getVector() {
        return vector;
    }

    public void shutdown() {
        done = true;
    }

    @Override
    public synchronized void run() {
        Random number = new Random(123L);
        int i = vector.capacity();
        while (!done && i-- > 0) {
            vector.add(number.nextInt(100));
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Container container = new Container();
        Thread thread = new Thread(container);
        thread.start();
        Thread.sleep(5000);
        container.shutdown();
    }
}
```

## 符合规范的解决方案（可中断）

在此符合规范的解决方案中，从 main() 调用 Thread.interrupt() 方法来终止线程。调用 Thread.interrupt() 会设置一个内部中断状态标志。线程使用 Thread.interrupted() 方法轮询该标志，如果当前线程已被中断，该方法既返回 true 又清除中断状态标志。

```java
public final class Container implements Runnable {
    private final Vector<Integer> vector = new Vector<Integer>(1000);

    public Vector<Integer> getVector() {
        return vector;
    }

    @Override
    public synchronized void run() {
        Random number = new Random(123L);
        int i = vector.capacity();
        while (!Thread.interrupted() && i > 0) {
            vector.add(number.nextInt(100));
            i--;
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Container c = new Container();
        Thread thread = new Thread(c);
        thread.start();
        Thread.sleep(5000);
        thread.interrupt();
    }
}
```

线程可使用中断来执行取消和关闭以外的任务。因此，只有在预先知道线程的中断策略时，才应中断线程。未能这样做可能导致中断请求失败。

## 风险评估

强制停止线程可能导致对象状态不一致。如果未按要求执行清理操作，关键资源也可能泄漏。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| THI05-J | 低 | 可能 | 中等 | P4 | L3 |

## 相关指南

- CERT C 安全编码标准 POS47-C. 不要使用可以异步取消的线程
- MITRE CWE CWE-705. 控制流作用域不正确

## 参考文献

- [API 2006] 类 Thread, 方法 stop, 接口 ExecutorService
- [Sun 1999]
- [Darwin 2004] 24.3, 停止线程
- [JDK7 2008] 并发实用程序, 更多信息: Java 线程原语弃用
- [JPL 2006] 14.12.1, 不要停止; 23.3.3, 关闭策略
- [JavaThreads 2004] 2.4, 停止线程的两种方法
- [Goetz 2006a] 第 7 章, 取消和关闭

本页故意留空

## 线程池 (TPS)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| TPS001-J. 在流量突增期间使用线程池以实现服务的优雅降级 | 418 |
| TPS01-J. 不要在有界线程池中执行相互依赖的任务 | 421 |
| TPS02-J. 确保提交到线程池的任务可中断 | 428 |
| TPS03-J. 确保在线程池中执行的任务不会静默失败 | 431 |
| TPS04-J. 使用线程池时确保 ThreadLocal 变量被重新初始化 | 436 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TPS001-J | 低 | 可能 | 高 | P2 | L3 |
| TPS01-J | 低 | 可能 | 中等 | P4 | L3 |
| TPS02-J | 低 | 可能 | 中等 | P4 | L3 |
| TPS03-J | 低 | 可能 | 中等 | P4 | L3 |
| TPS04-J | 中等 | 可能 | 高 | P4 | L3 |





### TPS00-J. 使用线程池以在流量突发期间实现服务的优雅降级

Many programs must address the problem of handling a series of incoming requests. One simple concurrency strategy is the thread-per-message design pattern, which uses a new thread for each request [Lea 2000a]. This pattern is generally preferred over sequential executions of time-consuming, I/O-bound, session-based, or isolated tasks.

However, the pattern also introduces overheads not seen in sequential execution, including the time and resources required for thread creation and scheduling, for task processing, for resource allocation and deallocation, and for frequent context switching [Lea 2000a]. Furthermore, an attacker can cause a denial of service (DoS) by overwhelming the system with too many requests all at once, causing the system to become unresponsive rather than degrading gracefully. From a safety perspective, one component can exhaust all resources because of an intermittent error, consequently starving all other components.

Thread pools allow a system to limit the maximum number of simultaneous requests that it processes to a number that it can comfortably serve rather than terminating all services when presented with a deluge of requests. Thread pools overcome these issues by controlling the maximum number of worker threads that can execute concurrently. Each object that supports thread pools accepts a Runnable or Callable<?> task and stores it in a temporary queue until resources become available. Additionally, thread life-cycle management overhead is minimized because the threads in a thread pool can be reused and can be efficiently added to or removed from the pool.

Programs that use multiple threads to service requests should—and programs that may be subjected to DoS attacks must—ensure graceful degradation of service during traffic bursts. Use of thread pools is one acceptable approach to meeting this requirement.

### 不符合规范的代码示例（线程每消息）

This noncompliant code example demonstrates the thread-per-message design pattern. The RequestHandler class provides a public static factory method so that callers can obtain a RequestHandler instance. The handleRequest() method is subsequently invoked to handle each request in its own thread.

```
class Helper {
    public void handle(Socket socket) {
        // ...
    }
}

final class RequestHandler {
    private final Helper helper = new Helper();
    private final ServerSocket server;

    private RequestHandler(int port) throws IOException {
        server = new ServerSocket(port);
    }

    public static RequestHandler newInstance() throws IOException {
        return new RequestHandler(0); // Selects next available port
    }

    public void handleRequest() {
        new Thread(new Runnable() {
            public void run() {
                try {
                    helper.handle(server.accept());
                } catch (IOException e) {
                    // Forward to handler
                }
            }
        }).start();
    }
}
```

### 符合规范的解决方案（线程池）

This compliant solution uses a fixed thread pool that places a strict limit on the number of concurrently executing threads. Tasks submitted to the pool are stored in an internal queue. This prevents the system from being overwhelmed when attempting to respond to all incoming requests and allows it to degrade gracefully by serving a fixed maximum number of simultaneous clients [Tutorials 2008].

```
// class Helper remains unchanged
final class RequestHandler {
    private final Helper helper = new Helper();
    private final ServerSocket server;
    private final ExecutorService exec;

    private RequestHandler(int port, int poolSize) throws IOException {
        server = new ServerSocket(port);
        exec = Executors.newFixedThreadPool(poolSize);
    }

    public static RequestHandler newInstance(int poolSize)
        throws IOException {
      return new RequestHandler(0, poolSize);
    }

    public void handleRequest() {
      Future<?> future = exec.submit(new Runnable() {
        @Override public void run() {
          try {
            helper.handle(server.accept());
          } catch (IOException e) {
            // Forward to handler
          }
        }
      });
    }

    // ... other methods such as shutting down the thread pool
    // and task cancellation ...
}
```

According to the Java API documentation for the Executor interface [API 2006]:

> [The interface Executor is] an object that executes submitted Runnable tasks. This interface provides a way of decoupling task submission from the mechanics of how each task will be run, including details of thread use, scheduling, etc. An Executor is normally used instead of explicitly creating threads.

The ExecutorService interface used in this compliant solution derives from the java.util.concurrent.Executor interface. The ExecutorService.submit() method allows callers to obtain a Future<?> object. This object both encapsulates the as-yet unknown result of an asynchronous computation and also enables callers to perform additional functions such as task cancellation.

The choice of newFixedThreadPool is not always appropriate. Refer to the Java API documentation for guidance on choosing among the following methods to meet specific design requirements [API 2006]:

- newFixedThreadPool()
- newCachedThreadPool()
- newSingleThreadExecutor()
- newScheduledThreadPool()

### 风险评估

Using simplistic concurrency primitives to process an unbounded number of requests could result in severe performance degradation, deadlock, or system resource exhaustion and DoS.

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| TPS00-J | 低 | 可能 | 高 | P2 | L3 |

### 相关指南

- MITRE CWE CWE-405. 非对称资源消耗（放大）
- CWE-410. 资源池不足

### 参考文献

- [API 2006] 接口 Executor
- [Lea 2000a] 4.1.3, 线程每消息; 4.1.4, 工作线程
- [Tutorials 2008] 线程池
- [Goetz 2006a] 第 8 章, 应用线程池

### TPS01-J. 不要在有界线程池中执行相互依赖的任务

Bounded thread pools allow the programmer to specify an upper limit on the number of threads that can concurrently execute in a thread pool. Programs must not use threads from a bounded thread pool to execute tasks that depend on the completion of other tasks in the pool.

A form of deadlock called thread-starvation deadlock arises when all the threads executing in the pool are blocked on tasks that are waiting on an internal queue for an available thread in which to execute. Thread-starvation deadlock occurs when currently executing tasks submit other tasks to a thread pool and wait for them to complete and the thread pool lacks the capacity to accommodate all the tasks at once.

This problem can be confusing because the program can function correctly when fewer threads are needed. The issue can be mitigated, in some cases, by choosing a larger pool size. However, determining a suitable size may be difficult or even impossible.

Similarly, threads in a thread pool may fail to be recycled when two executing tasks each require the other to complete before they can terminate. A blocking operation within a subtask can also lead to unbounded queue growth [Goetz 2006a].

### 不符合规范的代码示例（相互依赖的子任务）

This noncompliant code example is vulnerable to thread-starvation deadlock. It consists of the ValidationService class, which performs various input validation tasks such as checking whether a user-supplied field exists in a back-end database.

The fieldAggregator() method accepts a variable number of String arguments and creates a task corresponding to each argument to enable concurrent processing. The task performs input validation using the ValidateInput class.

In turn, the ValidateInput class attempts to sanitize the input by creating a subtask for each request using the SanitizeInput class. All tasks are executed in the same thread pool. The fieldAggregator() method blocks until all the tasks have finished executing and, when all results are available, returns the aggregated results as a StringBuilder object to the caller.

```
public final class ValidationService {
    private final ExecutorService pool;
    public ValidationService(int poolSize) {
        pool = Executors.newFixedThreadPool(poolSize);
    }
    public void shutdown() {
        pool.shutdown();
    }
    public StringBuilder fieldAggregator(String... inputs)
        throws InterruptedException, ExecutionException {
        StringBuilder sb = new StringBuilder();
        // Stores the results
        Future<String>[] results = new Future[inputs.length];
        // Submits the tasks to thread pool
        for (int i = 0; i < inputs.length; i++) {
            results[i] = pool.submit(
                new ValidateInput<String>(inputs[i], pool));
        }
        for (int i = 0; i < inputs.length; i++) { // Aggregates the results
            sb.append(results[i].get());
        }
        return sb;
    }
}
```



```java
public final class ValidateInput<V> implements Callable<V> {
    private final V input;
    private final ExecutorService pool;

    ValidateInput(V input, ExecutorService pool) {
        this.input = input;
        this.pool = pool;
    }

    @Override public V call() throws Exception {
        // If validation fails, throw an exception here
        // Subtask
        Future<V> future = pool.submit(new SanitizeInput<V>(input));
        return (V) future.get();
    }
}

public final class SanitizeInput<V> implements Callable<V> {
    private final V input;

    SanitizeInput(V input) {
        this.input = input;
    }

    @Override public V call() throws Exception {
        // Sanitize input and return
        return (V) input;
    }
}
```

假设，例如，池大小设置为六。ValidationService.fieldAggregator() 方法被调用以验证六个参数；因此，它向线程池提交六个任务。每个任务提交一个相应的子任务来清理输入。SanitizeInput 子任务必须在原始六个任务返回结果之前执行。然而，这是不可能的，因为线程池中的所有六个线程都被阻塞。此外，当线程池包含活动任务时，shutdown() 方法无法关闭线程池。当使用单线程 Executor 时，也可能发生线程饥饿死锁，例如，当调用者创建多个子任务并等待结果时。

## 合规解决方案（无相互依赖任务）

此合规解决方案修改了 ValidateInput<V> 类，使得 SanitizeInput 任务在与 ValidateInput 任务相同的线程中执行，而不是在单独的线程中。因此，ValidateInput 和 SanitizeInput 任务是独立的；这消除了它们相互等待完成的需要。SanitizeInput 类也已修改，以省略实现 Callable 接口。

```java
public final class ValidationService {
// ...
public StringBuilder fieldAggregator(String... inputs)
throws InterruptedException, ExecutionException {
// ...
for (int i = 0; i < inputs.length; i++) {
// Don't pass-in thread length
results[i] = pool.submit(new ValidateInput<String>(inputs[i]));
}
// ...
}
}
// Does not use same thread pool
public final class ValidateInput<V> implements Callable<V> {
    private final V input;
    ValidateInput(V input) {
        this.input = input;
    }
    @Override public V call() throws Exception {
        // If validation fails, throw an exception here
        return (V) new SanitizeInput().sanitize(input);
    }
}
public final class SanitizeInput<V> { // No longer a Callable task
    public SanitizeInput() {}
    public V sanitize(V input) {
        // Sanitize input and return
        return input;
    }
}
```

通过选择较大的线程池大小，可以部分缓解线程饥饿问题。然而，不可信的调用者仍可通过提供更多输入来使系统不堪重载。（参见规则 TPS00-J。）

请注意，具有进一步约束的操作（例如特定时间打开的数据库连接总数或 ResultSet 对象总数）会对可用线程池大小施加上限，因为每个线程会一直阻塞直到资源可用。

可以使用私有静态 ThreadLocal 变量来维护每个线程中的局部状态。在使用线程池时，ThreadLocal 变量的生存期应由相应的任务界定 [Goetz 2006a]。此外，程序不得使用这些变量在任务之间进行通信。在线程池中使用 ThreadLocal 变量还有其他限制；有关更多信息，请参见规则 TPS04-J。

## 不合规代码示例（子任务）

此不合规代码示例包含一系列在共享线程池中执行的子任务 [Gafter 2006]。BrowserManager 类调用 perUser()，该方法启动调用 perProfile() 的任务。perProfile() 方法启动调用 perTab() 的任务，而 perTab 反过来启动调用 doSomething() 的任务。然后 BrowserManager 等待任务完成。线程可以按任何顺序调用 doSomething()，前提是 count 正确记录执行的方法数量。

```java
public final class BrowserManager {
    private final ExecutorService pool = Executors.newFixedThreadPool(10);
    private final int numberOfTimes;
    private static AtomicInteger count = new AtomicInteger(); // count = 0

    public BrowserManager(int n) {
        numberOfTimes = n;
    }

    public void perUser() {
        methodInvoker(numberOfTimes, "perProfile");
        pool.shutdown();
    }

    public void perProfile() {
        methodInvoker(numberOfTimes, "perTab");
    }

    public void perTab() {
        methodInvoker(numberOfTimes, "doSomething");
    }

    public void doSomething() {
        System.out.println(count.getAndIncrement());
    }

    public void methodInvoker(int n, final String method) {
        final BrowserManager manager = this;
        Callable<Object> callable = new Callable<Object>() {
            @Override public Object call() throws Exception {
                Method meth = manager.getClass().getMethod(method);
                return meth.invoke(manager);
            }
        };
        Collection<Callable<Object>> collection =
            Collections.nCopies(n, callable);
        try {
            Collection<Future<Object>> futures = pool.invokeAll(collection);
        } catch (InterruptedException e) {
            // Forward to handler
            Thread.currentThread().interrupt(); // Reset interrupted status
        }
        // ...
    }

    public static void main(String[] args) {
        BrowserManager manager = new BrowserManager(5);
        manager.perUser();
    }
}
```

不幸的是，此程序容易发生线程饥饿死锁。例如，如果每个 perUser 任务生成五个 perProfile 任务，而每个 perProfile 任务生成一个 perTab 任务，则线程池将耗尽，perTab() 将无法分配任何其他线程来调用 doSomething() 方法。

## 合规解决方案（CallerRunsPolicy）

此合规解决方案选择并调度任务以执行，避免线程饥饿死锁。它在 ThreadPoolExecutor 上设置 CallerRunsPolicy 并使用 SynchronousQueue [Gafter 2006]。该策略规定，当线程池没有可用线程时，任何后续任务都将在提交任务的线程中运行。

```java
public final class BrowserManager {
    private final static ThreadPoolExecutor pool =
        new ThreadPoolExecutor(0, 10, 60L, TimeUnit.SECONDS,
            new SynchronousQueue<Runnable>());

    private final int numberOfTimes;
    private static AtomicInteger count = new AtomicInteger(); // count = 0

    static {
        pool.setRejectedExecutionHandler(
            new ThreadPoolExecutor.CallerRunsPolicy());
    }

    // ...
}
```

根据 Goetz 及其同事 [Goetz 2006a]：

SynchronousQueue 根本不是真正的队列，而是一种管理线程之间交接的机制。要将元素放入 SynchronousQueue，必须已有另一个线程在等待接受交接。如果没有线程在等待，但当前池大小小于最大值，ThreadPoolExecutor 会创建一个新线程；否则，任务将根据饱和策略被拒绝。

根据 Java API [API 2006]，CallerRunsPolicy 类是：

一种用于处理被拒绝任务的处理程序，它直接在 execute 方法的调用线程中运行被拒绝的任务，除非执行器已关闭，在这种情况下，任务将被丢弃。

在此合规解决方案中，当线程池已满时，有其他任务等待接受交接的任务会被添加到 SynchronousQueue。例如，对应于 perTab() 的任务会被添加到 SynchronousQueue，因为对应于 perProfile() 的任务正在等待接收交接。一旦池已满，其他任务将根据生效的饱和策略被拒绝。由于使用 CallerRunsPolicy 来处理这些被拒绝的任务，所有被拒绝的任务都在启动初始任务的主线程中执行。当所有对应于 perTab() 的线程都执行完毕后，下一组对应于 perProfile() 的任务会被添加到 SynchronousQueue，因为交接随后由 perUser() 任务使用。

CallerRunsPolicy 允许在面对大量请求时通过将工作负载从线程池分发到工作队列来实现服务的优雅降级。由于提交的任务除等待其他任务完成外，不能因任何其他原因阻塞，该策略保证当前线程可以按顺序处理多个任务。如果任务因其他原因（例如网络 I/O）阻塞，该策略将无法防止线程饥饿死锁。此外，这种方法避免了无界队列增长，因为 SynchronousQueue 避免无限期存储任务以供将来执行，所有任务要么由当前线程处理，要么由线程池中的线程处理。

此合规解决方案受线程调度器的影响，可能会以非最优方式调度任务。然而，它避免了线程饥饿死锁。

## 风险评估

在线程池中执行相互依赖的任务可能导致拒绝服务。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|------|----------|------------|------------------|----------|-------|
| TPS01-J | 低 | 可能 | 中等 | P4 | L3 |





## 参考文献

- [API 2006]
- [Gafter 2006] 线程池难题
- [Goetz 2006a] 8.3.2, 管理排队任务; 8.3.3, 饱和策略; 5.3.3, 双端队列与工作窃取

### TPS02-J. 确保提交到线程池的任务可中断

程序 _只能_ 将支持使用 `Thread.interrupt()` 中断的任务提交到需要关闭线程池或取消池中单个线程的线程池中。程序不得将不支持中断的任务提交到此类线程池中。根据 Java API 接口 [API 2006]，`java.util.concurrent.ExecutorService.shutdownNow()` 方法：

... 尝试停止所有正在执行的任务，停止处理等待中的任务，并返回等待执行的任务列表。除了尽力停止处理正在执行的任务外，不提供任何保证。例如，典型实现将通过 `Thread.interrupt()` 取消，因此任何未响应中断的任务可能永远不会终止。

### 不符合规范的代码示例（关闭线程池）

```java
public final class SocketReader implements Runnable { // Thread-safe class
    private final Socket socket;
    private final BufferedReader in;
    private final Object lock = new Object();

    public SocketReader(String host, int port) throws IOException {
        this.socket = new Socket(host, port);
        this.in = new BufferedReader(
            new InputStreamReader(this.socket.getInputStream())
        );
    }

    // Only one thread can use the socket at a particular time
    @Override public void run() {
        try {
            synchronized (lock) {
                readData();
            }
        } catch (IOException ie) {
            // Forward to handler
        }
    }

    public void readData() throws IOException {
        String string;
        try {
            while ((string = in.readLine()) != null) {
                // Blocks until end of stream (null)
            }
        } finally {
            shutdown();
        }
    }

    public void shutdown() throws IOException {
        socket.close();
    }
}

public final class PoolService {
    private final ExecutorService pool;

    public PoolService(int poolSize) {
        pool = Executors.newFixedThreadPool(poolSize);
    }

    public void doSomething() throws InterruptedException, IOException {
        pool.submit(new SocketReader("somehost", 8080));
        // ...
        List<Runnable> awaitingTasks = pool.shutdownNow();
    }

    public static void main(String[])
        throws InterruptedException, IOException {
        PoolService service = new PoolService(5);
        service.doSomething();
    }
}
```

shutdownNow() 方法可能无法关闭线程池，因为该任务不支持使用 Thread.interrupt() 方法进行中断，并且 shutdown() 方法必须等待所有执行中的任务完成。

同样，使用除 Thread.interrupted() 之外的其他机制来确定何时关闭的任务，对 shutdown() 或 shutdownNow() 无响应。例如，检查 volatile 标志以确定是否可以安全关闭的任务对这些方法无响应。规则 THI05-J 提供了有关使用标志终止线程的更多信息。

### 符合规范的解决方案（提交可中断任务）

此符合规范的解决方案定义了 SocketReader 类的可中断版本，该版本被实例化并提交到线程池。

```java
public final class SocketReader implements Runnable {
    private final SocketChannel sc;
    private final Object lock = new Object();

    public SocketReader(String host, int port) throws IOException {
        sc = SocketChannel.open(new InetSocketAddress(host, port));
    }

    @Override public void run() {
        ByteBuffer buf = ByteBuffer.allocate(1024);
        try {
            synchronized (lock) {
                while (!Thread.interrupted()) {
                    sc.read(buf);
                    // ...
                }
            }
        } catch (IOException ie) {
            // Forward to handler
        }
    }
}

public final class PoolService {
    // ...
}
```

### 例外

TPS02-EX0: 执行无阻塞的短时间运行任务可豁免此规则。

### 风险评估

提交不可中断的任务可能会阻止线程池关闭，从而可能导致拒绝服务（DoS）。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TPS02-J | 低 | 可能 | 中等 | P4 | L3 |

### 参考文献

- [API 2006] 接口 ExecutorService
- [Goetz 2006a] 第 7 章，取消与关闭

### TPS03-J. 确保在线程池中执行的任务不会静默失败

线程池中的所有任务都必须提供一种机制，以便在异常终止时通知应用程序。未这样做不会导致资源泄漏，因为池中的线程仍会被回收，但这会使故障诊断变得极其困难或不可能。

在应用程序级别处理异常的最佳方法是使用异常处理程序。处理程序可以执行诊断操作、清理并关闭 JVM，或者仅记录故障详细信息。

### 不符合规范的代码示例（任务异常终止）

此不符合规范的代码示例由封装线程池的 PoolService 类和可运行的 Task 类组成。Task.run() 方法可以抛出运行时异常，例如 NullPointerException。

```java
final class PoolService {
    private final ExecutorService pool = Executors.newFixedThreadPool(10);

    public void doSomething() {
        pool.execute(new Task());
    }
}

final class Task implements Runnable {
    @Override public void run() {
        // ...
        throw new NullPointerException();
        // ...
    }
}
```

当任务因运行时异常而意外终止时，该任务未能通知应用程序。此外，它缺乏恢复机制。因此，如果 Task 抛出 NullPointerException，该异常将被忽略。

### 符合规范的解决方案（ThreadPoolExecutor 钩子）

通过重写 java.util.concurrent.ThreadPoolExecutor 类的 afterExecute() 钩子，可以执行特定于任务的恢复或清理操作。当任务通过执行 run() 方法中的所有语句成功完成，或因异常而停止时，都会调用此钩子。某些实现可能无法捕获 java.lang.Error。（有关更多信息，请参阅 Bug ID 6450211 [SDN 2008]。）使用此方法时，请用重写 afterExecute() 钩子的自定义 ThreadPoolExecutor 替换执行器服务：

```java
final class PoolService {
  // The values have been hard coded for brevity
  ExecutorService pool = new CustomThreadPoolExecutor(
      10, 10, TimeUnit.SECONDS, new ArrayBlockingQueue<Runnable>(10));
  // ...
}

class CustomThreadPoolExecutor extends ThreadPoolExecutor {
  // ... Constructor ...
  public CustomThreadPoolExecutor(
      int corePoolSize, int maximumPoolSize, long keepAliveTime,
      TimeUnit unit, BlockingQueue<Runnable> workQueue) {
    super(corePoolSize, maximumPoolSize, keepAliveTime, unit, workQueue);
  }

  @Override
  public void afterExecute(Runnable r, Throwable t) {
    super.afterExecute(r, t);
    if (t == null) {
      // Exception occurred, forward to handler
    }
    // ... Perform task-specific clean-up actions
  }

  @Override
  public void terminated() {
    super.terminated();
    // ... Perform final clean-up actions
  }
}
```

### 符合规范的解决方案（未捕获异常处理程序）

此符合规范的解决方案代表线程池设置未捕获异常处理程序。在构建期间，将 ThreadFactory 参数传递给线程池。工厂负责创建新线程并代表它们设置未捕获异常处理程序。Task 类与不符合规范的代码示例保持不变。

```java
final class PoolService {
    private static final ThreadFactory factory =
        new ExceptionThreadFactory(new MyExceptionHandler());
    private static final ExecutorService pool =
        Executors.newFixedThreadPool(10, factory);

    public void doSomething() {
        pool.execute(new Task()); // Task is a runnable class
    }

    public static class ExceptionThreadFactory implements ThreadFactory {
        private static final ThreadFactory defaultFactory =
            Executors.defaultThreadFactory();
        private final Thread.UncaughtExceptionHandler handler;

        public ExceptionThreadFactory(
            Thread.UncaughtExceptionHandler handler) {
            this.handler = handler;
        }
    }
}
```



@Override public Thread newThread(Runnable run) {
    Thread thread = defaultFactory.newThread(run);
    thread.setUncaughtExceptionHandler(handler);
    return thread;
}

public static class MyExceptionHandler extends ExceptionReporter
    implements Thread.UncaughtExceptionHandler {
    // ...

    @Override public void uncaughtException(Thread thread, Throwable t) {
        // Recovery or logging code
    }
}

ExecutorService.submit() 方法可以用于（代替 execute() 方法）向线程池提交任务并获取 Future 对象。当任务通过 ExecutorService.submit() 提交时，抛出的异常永远不会到达未捕获异常处理程序，因为抛出的异常被视为返回状态的一部分，因此会被包装在 ExecutionException 中，并由 Future.get() 重新抛出 [Goetz 2006a]。

### 合规解决方案（Future<V> 和 submit()）

此合规解决方案调用 ExecutorService.submit() 方法来提交任务，以便可以获取 Future 对象。它使用 Future 对象让任务重新抛出异常，以便可以在本地处理。

```java
final class PoolService {
    private final ExecutorService pool = Executors.newFixedThreadPool(10);

    public void doSomething() {
        Future<?> future = pool.submit(new Task());

        // ...

        try {
            future.get();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        } catch (ExecutionException e) {
            Throwable exception = e.getCause();
            // Forward to exception reporter
        }
    }
}
```

此外，任何阻止 doSomething() 获取 Future 值的异常都可以按需处理。

### 异常

TPS03-EX0：仅在所有可运行和可调用任务的代码都经过审计以确保不可能出现异常情况时，才允许违反此规则。尽管如此，安装特定于任务或全局的异常处理程序以启动恢复或记录任何异常情况，仍然是良好的做法。

### 风险评估

未能提供一种机制来报告线程池中的任务因异常情况而失败，可能会使诊断问题变得困难或不可能。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| TPS03-J | 低 | 可能 | 中等 | P4 | L3 |

### 相关指南

MITRE CWE CWE-392。缺少错误条件报告

### 参考文献

- [API 2006] 接口 ExecutorService, ThreadFactory；类 Thread
- [Goetz 2006a] 第 7.3 章，处理异常线程终止

### TPS04-J. 使用线程池时确保重新初始化 ThreadLocal 变量

java.lang.ThreadLocal<T> 类提供线程局部变量。根据 Java API [API 2006]：

这些变量与它们的普通对应物不同之处在于，每个访问其中一个（通过其 get 或 set 方法）的线程都有自己独立初始化的变量副本。ThreadLocal 实例通常是希望将状态与线程关联的类中的私有静态字段（例如，用户 ID 或事务 ID）。

在需要由线程池中的多个线程执行的类中，使用 ThreadLocal 对象需要小心。线程池技术允许重用线程以减少线程创建开销，或者在创建无界数量的线程会降低系统可靠性时使用。进入池中的每个任务都期望看到 ThreadLocal 对象处于其初始默认状态。但是，当 ThreadLocal 对象在随后被提供以供重用的线程上被修改时，在重用线程上执行的下一个任务会看到 ThreadLocal 对象的状态已被先前在该线程上执行的任务修改 [JPL 2006]。

程序必须确保在线程池中的线程上执行的每个任务只能看到正确初始化的 ThreadLocal 对象实例。

### 不合规代码示例

此不合规代码示例包含一个天数枚举（Day）和两个类（Diary 和 DiaryPool）。Diary 类使用 ThreadLocal 变量来存储特定于线程的信息，例如每个任务的当前天数。当前天数的初始值为星期一；之后可以通过调用 setDay() 方法进行更改。该类还包含一个 threadSpecificTask() 实例方法，用于执行特定于线程的任务。

DiaryPool 类包含 doSomething1() 和 doSomething2() 方法，每个方法都启动一个线程。doSomething1() 方法将天数的初始（默认）值更改为星期五并调用 threadSpecificTask()。另一方面，doSomething2() 依赖于天数的初始值（星期一）并调用 threadSpecificTask()。main() 方法使用 doSomething1() 创建一个线程，并使用 doSomething2() 创建两个线程。

```java
public enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY;
}

public final class Diary {
    private static final ThreadLocal<Day> days =
        new ThreadLocal<Day>() {
            // Initialize to Monday
            protected Day initialValue() {
                return Day.MONDAY;
            }
        };

    private static Day currentDay() {
        return days.get();
    }

    public static void setDay(Day newDay) {
        days.set(newDay);
    }

    // Performs some thread-specific task
    public void threadSpecificTask() {
        // Do task ...
    }
}

public final class DiaryPool {
    final int numOfThreads = 2; // Maximum number of threads allowed in pool
    final Executor exec;
    final Diary diary;

    DiaryPool() {
        exec = (Executor) Executors.newFixedThreadPool(numOfThreads);
        diary = new Diary();
    }

    public void doSomething1() {
        exec.execute(new Runnable() {
            @Override public void run() {
                diary.setDay(Day.FRIDAY);
                diary.threadSpecificTask();
            }
        });
    }

    public void doSomething2() {
        exec.execute(new Runnable() {
            @Override public void run() {
                diary.threadSpecificTask();
            }
        });
    }
}
```

DiaryPool 类创建一个线程池，该池重用固定数量的线程来处理共享无界队列中的任务。在任何时刻，活跃处理任务的线程数量不超过 numOfThreads。如果在所有线程都活跃时提交了其他任务，它们将在队列中等待，直到有线程可用。当线程被回收时，线程的线程局部状态会保留。

下表显示了一种可能的执行顺序：

| 时间 | 任务 | 池线程 | 提交方法 | 天数 |
|---|---|---|---|---|
| 1 | t1 | 1 | doSomething1() | 星期五 |
| 2 | t2 | 2 | doSomething2() | 星期一 |
| 3 | t3 | 1 | doSomething2() | 星期五 |

在这种执行顺序中，预期从 doSomething2() 启动的两个任务（t2 和 t3）会将当前天数观察为星期一。但是，因为池线程 1 被重用，t1 观察到的天数是星期五。

### 不合规代码示例（增加线程池大小）

此不合规代码示例将线程池大小从两个增加到三个，试图缓解该问题。

```java
public final class DiaryPool {
    final int numOfThreads = 3;
    // ...
}
```

虽然增加线程池大小解决了此示例中的问题，但它无法扩展，因为如果可以向池中提交其他任务，则更改线程池大小是不够的。

```java
public static void main(String[] args) {
    DiaryPool dp = new DiaryPool();
    dp.doSomething1(); // Thread 1, requires current day as Friday
    dp.doSomething2(); // Thread 2, requires current day as Monday
    dp.doSomething2(); // Thread 3, requires current day as Monday
}
```

### 合规解决方案（try-finally 子句）

此合规解决方案向 Diary 类添加了 removeDay() 方法，并将 DiaryPool 类中 doSomething1() 方法中的语句包装在 try-finally 块中。finally 块通过从中移除当前线程的值来恢复线程局部 days 对象的初始状态。

```java
public final class Diary {
    // ...

    public static void removeDay() {
        days.remove();
    }
}

public final class DiaryPool {
    // ...

    public void doSomething1() {
        exec.execute(new Runnable() {
            @Override public void run() {
                try {
                    Diary.setDay(Day.FRIDAY);
                    diary.threadSpecificTask();
                } finally {
                    Diary.removeDay(); // Diary.setDay(Day.MONDAY)
                    // can also be used
                }
            }
        });
    }

    // ...
}
```

如果线程局部变量再次由同一线程读取，则会使用 initialValue() 方法重新初始化，除非任务已显式设置了变量的值 [API 2006]。此解决方案将维护责任转移给客户端（DiaryPool），但在无法修改 Diary 类时是一个不错的选择。

### 合规解决方案（beforeExecute()）

此合规解决方案使用自定义 ThreadPoolExecutor，它扩展 ThreadPoolExecutor 并覆盖 beforeExecute() 方法。beforeExecute() 方法在指定线程中执行 Runnable 任务之前被调用。该方法在线程 t 执行任务 r 之前重新初始化线程局部变量。





```java
class CustomThreadPoolExecutor extends ThreadPoolExecutor {
public CustomThreadPoolExecutor(int corePoolSize,
int maximumPoolSize, long keepAliveTime,
TimeUnit unit, BlockingQueue<Runnable> workQueue) {
super(corePoolSize, maximumPoolSize, keepAliveTime,
unit, workQueue);
}
}

@Override
public void beforeExecute(Thread t, Runnable r) {
if (t == null || r == null) {
throw new NullPointerException();
}
Diary.setDay(Day.MONDAY);
super.beforeExecute(t, r);
}
}

public final class DiaryPool {
// ...
DiaryPool() {
exec = new CustomThreadPoolExecutor(NumOfthreads, NumOfthreads,
10, TimeUnit.SECONDS, new ArrayBlockingQueue<Runnable>(10));
diary = new Diary();
}
// ...
}
```

### 例外

TPS04-EX0: 无需重新初始化在初始化后状态不变的 ThreadLocal 对象。例如，ThreadLocal 对象的初始值可能只表示一种类型的数据库连接。

### 风险评估

在线程池中由不同任务执行且未重新初始化的使用 ThreadLocal 数据的对象，在被重用时可能处于意外状态。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| TPS04-J | 中 | 可能 | 高 | P4 | L3 |

### 参考文献

- [API 2006] 类 java.lang.ThreadLocal<T>
- [JPL 2006] 14.13，ThreadLocal 变量

## 线程安全杂项 (TSM)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| TSM00-J. 不得使用非线程安全方法覆盖线程安全方法 | 442 |
| TSM01-J. 对象构造期间不得让 this 引用逸出 | 445 |
| TSM02-J. 类初始化期间不得使用后台线程 | 454 |
| TSM03-J. 不得发布部分初始化的对象 | 459 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TSM00-J | 低 | 可能 | 中 | P4 | L3 |
| TSM01-J | 中 | 可能 | 高 | P4 | L3 |
| TSM02-J | 低 | 可能 | 高 | P2 | L3 |
| TSM03-J | 中 | 可能 | 中 | P8 | L2 |

### TSM00-J. 不得使用非线程安全方法覆盖线程安全方法

使用非线程安全方法覆盖线程安全方法，可能导致依赖父类承诺的线程安全性的客户端无意中对子类实例进行操作时出现不当的同步。例如，当子类提供不适合并发使用的实现时，可能会违反被覆盖的同步方法的契约。这种覆盖很容易导致难以诊断的错误。因此，程序不得使用不适合并发使用的方法覆盖线程安全方法。

专为继承而设计的类的锁定策略应始终记录在案。随后可以使用这些信息来确定子类的适当锁定策略（参见规则 LCK00-J 和 LCK11-J）。

### 不符合规范的代码示例（同步方法）

此不符合规范的代码示例使用 Derived 类中的非同步方法覆盖了 Base 类中的 synchronized doSomething() 方法。

```
class Base {
public synchronized void doSomething() {
// ...
}
}

class Derived extends Base {
@Override public void doSomething() {
// ...
}
}
```

Base 类的 doSomething() 方法可以被多个线程安全地使用，但 Derived 子类的实例不能。

这种编程错误可能难以诊断，因为接受 Base 实例的线程也可以接受其子类的实例。因此，客户端可能不知道自己正在操作线程安全类的子类的线程不安全实例。

### 符合规范的解决方案（同步方法）

此符合规范的解决方案对子类的 doSomething() 方法进行了同步。

```
class Base {
public synchronized void doSomething() {
// ...
}
}

class Derived extends Base {
@Override public synchronized void doSomething() {
// ...
}
}
```

此解决方案也符合规则 LCK00-J，因为该类的可访问性是包私有的。当不可信代码无法渗透到包中时，允许使用包私有可访问性。

### 符合规范的解决方案（私有最终锁对象）

此符合规范的解决方案通过使用在私有最终锁对象上同步的方法覆盖 Base 类的 synchronized doSomething() 方法，确保 Derived 类是线程安全的。

```
class Base {
public synchronized void doSomething() {
// ...
}
}

class Derived extends Base {
private final Object lock = new Object();

@Override public void doSomething() {
synchronized (lock) {
// ...
}
}
}
```

这是一个可接受的解决方案，前提是 Derived 类的锁定策略与 Base 类一致。

### 不符合规范的代码示例（私有锁）

此不符合规范的代码示例在 Base 类中定义了一个 doSomething() 方法，该方法按照规则 LCK00-J 使用私有最终锁。

```
class Base {
    private final Object lock = new Object();

    public void doSomething() {
        synchronized (lock) {
            // ...
        }
    }
}

class Derived extends Base {
    @Override public void doSomething() {
        try {
            super.doSomething();
        } finally {
            logger.log(Level.FINE, "Did something");
        }
    }
}
```

多个线程可能导致日志条目的顺序与任务执行的顺序不同。因此，Derived 类的 doSomething() 方法不能被多个线程安全地使用，因为它不是线程安全的。

### 符合规范的解决方案（私有锁）

此符合规范的解决方案使用子类自己的私有最终锁对象来同步子类的 doSomething() 方法。

```
class Base {
    private final Object lock = new Object();

    public void doSomething() {
        synchronized (lock) {
            // ...
        }
    }
}

class Derived extends Base {
    private final Object lock = new Object();

    @Override public void doSomething() {
        synchronized (lock) {
            try {
                super.doSomething();
            } finally {
                logger.log(Level.FINE, "Did something");
            }
        }
    }
}
```

请注意，Base 和 Derived 对象维护各自不同的锁，这些锁对彼此的类不可见。因此，Derived 可以提供独立于 Base 的线程安全保证。

### 风险评估

使用不适合并发访问的方法覆盖线程安全方法可能导致意外行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TSM00-J | 低 | 可能 | 中 | P4 | L3 |

### 参考文献

[API 2006]
[SDN 2008] Sun 错误数据库，错误 ID 4294756

### TSM01-J. 对象构造期间不得让 this 引用逸出

根据 Java 语言规范 §15.8.3，this [JLS 2005]：

当用作主表达式时，关键字 this 表示一个值，该值是对调用实例方法的对象（§15.12）或正在构造的对象的引用。this 的类型是关键字 this 出现的类 C。在运行时，实际引用对象的类可以是类 C 或 C 的任何子类。

当 this 引用在其当前作用域之外可用时，认为它已逸出。以下是 this 引用可能逸出的常见方式：

- 从正在构造其对象的类的构造函数中调用的非私有、可覆盖方法中返回 this。（有关详细信息，请参见规则 MET05-J。）
- 从可变类的非私有方法中返回 this，这允许调用者间接操作对象的状态。这通常发生在方法链实现中；有关详细信息，请参见规则 VNA04-J。
- 将 this 作为参数传递给正在构造其对象的类的构造函数中调用的外部方法。
- 使用内部类。除非内部类被声明为 static，否则内部类隐式持有对其外部类实例的引用。
- 通过从正在构造其对象的类的构造函数中将 this 分配给公共静态变量来发布。
- 从构造函数中抛出异常。这样做可能导致代码易受终结器攻击；有关详细信息，请参见规则 OBJ11-J。
- 将内部对象状态传递给外部方法。这使该方法能够获取内部成员对象的 this 引用。

本规则描述了在对象构造期间允许 this 引用逸出的潜在后果，包括竞争条件和不当初始化。例如，将字段声明为 final 通常可确保所有线程都看到处于完全初始化状态的字段；但是，在对象构造期间允许 this 引用逸出可能会将字段以未初始化或部分初始化的状态暴露给其他线程。规则 TSM03-J 描述了各种安全发布机制提供的保证，依赖于遵守本规则。因此，程序不得在对象构造期间允许 this 引用逸出。

一般来说，检测 this 引用可能超出当前上下文范围泄露的情况非常重要。特别是，应仔细审查公共变量和方法。

### 不符合规范的代码示例（初始化前发布）

此不符合规范的代码示例通过将 this 引用存储在公共静态 volatile 类字段中，在初始化完成之前发布了该引用。因此，其他线程可以获得部分初始化的 Publisher 实例。





final class Publisher {
    public static volatile Publisher published;
    int num;
    Publisher(int number) {
        published = this;
        // Initialization
        this.num = number;
        // ...
    }
}

如果对象的初始化（及其构造）依赖于构造函数中的安全检查，当不受信任的调用者获得部分初始化的实例时，安全检查可能被绕过。有关更多信息，请参见规则 OBJ11-J。

## 不符合规范的代码示例（非 volatile 公共静态字段）

此不符合规范的代码示例在构造函数的最后一条语句中发布了 `this` 引用。它仍然存在漏洞，因为 `published` 字段具有公共可访问性，且程序员未将其声明为 volatile。

```java
final class Publisher {
    public static Publisher published;
    int num;
    Publisher(int number) {
        // Initialization
        this.num = number;
        // ...
        published = this;
    }
}
```

由于该字段既非 volatile 也非 final，构造函数中的语句可能会被编译器重新排序，从而导致 `this` 引用在初始化语句执行之前就被发布。

## 符合规范的解决方案（volatile 字段并在初始化后发布）

此符合规范的解决方案既将 `published` 字段声明为 volatile，又将其可访问性降低为包私有，以便当前包作用域之外的调用者无法获得 `this` 引用。

```java
final class Publisher {
    static volatile Publisher published;
    int num;

    Publisher(int number) {
        // Initialization
        this.num = number;
        // ...
        published = this;
    }
}
```

构造函数在初始化结束后发布 `this` 引用。但是，实例化 `Publisher` 的调用者必须确保在 `num` 字段初始化之前无法看到其默认值；否则将违反规则 TSM03-J。因此，持有 `Publisher` 引用的字段可能需要在调用者中声明为 volatile。

当 `published` 字段未声明为 volatile 时，初始化语句可能会被重新排序。但是，Java 编译器禁止将字段同时声明为 volatile 和 final。

类 `Publisher` 也必须声明为 final；否则，子类可以调用其构造函数，并在子类初始化结束之前发布 `this` 引用。

## 符合规范的解决方案（公共静态工厂方法）

此符合规范的解决方案消除了内部成员字段，并提供了一个 `newInstance()` 工厂方法，用于创建并返回 `Publisher` 实例。

```java
final class Publisher {
    final int num;

    private Publisher(int number) {
        // Initialization
        this.num = number;
    }

    public static Publisher newInstance(int number) {
        Publisher published = new Publisher(number);
        return published;
    }
}
```

此方法确保线程无法看到不一致的 `Publisher` 实例。`num` 字段也声明为 final，使类不可变，从而消除了获得部分初始化对象的可能性。

## 不符合规范的代码示例（处理程序）

此不符合规范的代码示例定义了 `ExceptionReporter` 接口：

```java
public interface ExceptionReporter {
    public void setExceptionReporter(ExceptionReporter er);
    public void report(Throwable exception);
}
```

该接口由 `DefaultExceptionReporter` 类实现，该类在过滤掉任何敏感信息后报告异常。有关更多信息，请参见规则 ERR00-J。

`DefaultExceptionReporter` 构造函数在对象构造结束之前过早地发布了 `this` 引用。这发生在构造函数的最后一条语句中（`er.setExceptionReporter(this)`），该语句设置异常报告器。由于它是构造函数的最后一条语句，这可能被误认为是无害的。

```java
// Class DefaultExceptionReporter
public class DefaultExceptionReporter implements ExceptionReporter {
    public DefaultExceptionReporter(ExceptionReporter er) {
        // Carry out initialization
        // Incorrectly publishes the "this" reference
        er.setExceptionReporter(this);
    }
    // Implementation of setExceptionReporter() and report()
}
```

`MyExceptionReporter` 类子类化 `DefaultExceptionReporter`，旨在添加一个日志机制，在报告异常之前记录关键消息。

```java
// Class MyExceptionReporter derives from DefaultExceptionReporter
public class MyExceptionReporter extends DefaultExceptionReporter {
    private final Logger logger;

    public MyExceptionReporter(ExceptionReporter er) {
        super(er); // Calls superclass's constructor
        // Obtain the default logger
        logger = Logger.getLogger("com.organization.Log");
    }

    public void report(Throwable t) {
        logger.log(Level.FINEST, "Loggable exception occurred", t);
    }
}
```

`MyExceptionReporter` 构造函数调用 `DefaultExceptionReporter` 父类的构造函数（强制性的第一步），该构造函数在子类初始化结束之前发布了异常报告器。请注意，子类初始化包括获取默认日志记录器的实例。发布异常报告器相当于从那时起设置它以接收和处理异常。

当在 `MyExceptionReporter` 子类中调用 `Logger.getLogger()` 之前发生异常时，日志记录将失败，因为取消引用未初始化的 `logger` 字段会生成 `NullPointerException`，该异常可能本身被报告机制消耗而未被记录。

这种错误行为源于即将到来的异常与 `MyExceptionReporter` 初始化之间的竞争条件。如果异常到达得太早，它将发现 `MyExceptionReporter` 对象处于不一致状态。这种行为尤其违反直觉，因为 `logger` 已声明为 final，因此观察到未初始化的值将是出乎意料的。

过早发布事件监听器会导致类似问题；监听器可以在子类初始化完成之前接收事件通知。

## 符合规范的解决方案

与从 `DefaultExceptionReporter` 构造函数中发布 `this` 引用不同，此符合规范的解决方案向 `DefaultExceptionReporter` 添加了一个 `publishExceptionReporter()` 方法，以允许设置异常报告器。该方法可以在子类初始化结束后在子类实例上调用。

```java
public class DefaultExceptionReporter implements ExceptionReporter {
    public DefaultExceptionReporter(ExceptionReporter er) {
        // ...
    }

    // Should be called after subclass's initialization is over
    public void publishExceptionReporter() {
        setExceptionReporter(this); // Registers this exception reporter
    }

    // Implementation of setExceptionReporter() and report()
}
```

`MyExceptionReporter` 子类继承 `publishExceptionReporter()` 方法。实例化 `MyExceptionReporter` 的调用者可以使用生成的实例在初始化完成后设置异常报告器。

```java
// Class MyExceptionReporter derives from DefaultExceptionReporter
public class MyExceptionReporter extends DefaultExceptionReporter {
    private final Logger logger;

    public MyExceptionReporter(ExceptionReporter er) {
        super(er); // Calls superclass's constructor
        logger = Logger.getLogger("com.organization.Log");
    }

    // Implementations of publishExceptionReporter(),
    // setExceptionReporter() and report()
    // are inherited
}
```

此方法确保在构造函数完全初始化子类并启用日志记录之前，无法设置报告器。

## 不符合规范的代码示例（内部类）

内部类保留外部对象 `this` 引用的副本。因此，`this` 引用可能泄露到作用域之外 [Goetz 2002]。此不符合规范的代码示例使用 `DefaultExceptionReporter` 类的不同实现。构造函数使用匿名内部类来发布一个调用 `filter()` 方法的异常报告器。

```java
public class DefaultExceptionReporter implements ExceptionReporter {
    public DefaultExceptionReporter(ExceptionReporter er) {
        er.setExceptionReporter(new DefaultExceptionReporter(er) {
            public void report(Throwable t) {
```




filter(t);
}});
}
// Default implementations of setExceptionReporter() and report()
}

其他线程可以看到外部类的 this 引用，因为它由内部类发布。此外，如果类被子类化，处理程序的不合规代码示例中描述的问题将再次出现。

### 合规解决方案

使用私有构造函数和公共静态工厂方法，安全地发布从构造函数内部调用 filter() 方法的异常报告器 [Goetz 2006a]。

```
public class DefaultExceptionReporter implements ExceptionReporter {
private final DefaultExceptionReporter defaultER;

private DefaultExceptionReporter(ExceptionReporter excr) {
defaultER = new DefaultExceptionReporter(excr) {
public void report(Throwable t) {
filter(t);
}
};
}

public static DefaultExceptionReporter newInstance(
ExceptionReporter excr) {
DefaultExceptionReporter der = new DefaultExceptionReporter(excr);
excr.setExceptionReporter(der.defaultER);
return der;
}
// Default implementations of setExceptionReporter() and report()
}
```

由于构造函数是私有的，不可信代码无法创建该类的实例；因此，this 引用无法逸出。使用公共静态工厂方法创建新实例还可以防止对内部对象状态的不可信操作以及部分初始化对象的发布。有关更多信息，请参见规则 TSM03-J。

### 不合规代码示例（线程）

此不合规代码示例在构造函数内部启动一个线程。

```
final class ThreadStarter implements Runnable {
  public ThreadStarter() {
    Thread thread = new Thread(this);
    thread.start();
  }

  @Override public void run() {
    // ...
  }
}
```

新线程可以访问当前对象的 this 引用 [Goetz 2002]、[Goetz 2006a]。值得注意的是，Thread() 构造函数与 ThreadStarter 类无关。

### 合规解决方案（线程）

此合规解决方案在方法中而非构造函数中创建并启动线程。

```
final class ThreadStarter implements Runnable {
  public void startThread() {
    Thread thread = new Thread(this);
    thread.start();
  }

  @Override public void run() {
    // ...
  }
}
```

### 异常

TSM01-EX0：在构造函数中创建线程是安全的，前提是线程在对象构造完成之前不启动，因为对线程调用 start() 发生在已启动线程中的任何操作之前 [JLS 2005]。

尽管此代码示例在构造函数中创建了引用 this 的线程，但该线程仅在从 startThread() 方法调用其 start() 方法时才启动 [Goetz 2002]、[Goetz 2006a]。

```
final class ThreadStarter implements Runnable {
    Thread thread;
    public ThreadStarter() {
        thread = new Thread(this);
    }
    public void startThread() {
        thread.start();
    }
    @Override public void run() {
        // ...
    }
}
```

TSM01-EX1：规则 TSM02-J 中描述的 ObjectPreserver 模式 [Grand 2002] 的使用是安全的，并且是允许的。

### 风险评估

允许 this 引用逸出可能导致初始化不当和运行时异常。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|------|--------|--------|----------|--------|------|
| TSM01-J | 中等 | 可能 | 高 | P4 | L3 |

### 参考文献

- [JLS 2005] 关键字 this
- [Goetz 2002]
- [Goetz 2006a] 第 3.2 节，发布与逸出
- [Grand 2002] 第 5 章，创建型模式，单例

### TSM02-J. 类初始化期间不要使用后台线程

在类初始化期间启动和使用后台线程可能导致类初始化循环和死锁。例如，负责执行类初始化的主线程可能会阻塞等待后台线程，而后台线程又会等待主线程完成类初始化。例如，在类初始化期间在后台线程中建立数据库连接时可能会出现此问题 [Bloch 2005b]。因此，程序必须确保在启动任何线程之前类初始化已完成。

### 不合规代码示例（后台线程）

在此不合规代码示例中，静态初始化器作为类初始化的一部分启动一个后台线程。后台线程尝试初始化数据库连接，但应等待 ConnectionFactory 类的所有成员（包括 dbConnection）都已初始化。

```
public final class ConnectionFactory {
    private static Connection dbConnection;
    // Other fields ...

    static {
        Thread dbInitializerThread = new Thread(new Runnable() {
            @Override public void run() {
                // Initialize the database connection
                try {
                    dbConnection = DriverManager.getConnection("connection string");
                } catch (SQLException e) {
                    dbConnection = null;
                }
            }
        });
        // Other initialization, for example, start other threads

        dbInitializerThread.start();
        try {
            dbInitializerThread.join();
        } catch (InterruptedException ie) {
            throw new AssertionError(ie);
        }
    }

    public static Connection getConnection() {
        if (dbConnection == null) {
            throw new IllegalStateException("Error initializing connection");
        }
        return dbConnection;
    }
}
```

```
public static void main(String[] args) {
    // ...
    Connection connection = getConnection();
}
```

静态初始化的字段在对其他线程可见之前保证已完全构造（有关更多信息，请参见规则 TSM03-J）。因此，后台线程必须等待主（或前台）线程完成初始化后才能继续。但是，ConnectionFactory 类的主线程调用 join() 方法，该方法等待后台线程完成。这种相互依赖会导致类初始化循环，从而导致死锁情况 [Bloch 2005b]。

同样，从构造函数启动线程也是不合适的（有关更多信息，请参见规则 TSM01-J）。创建执行重复任务的计时器，并从负责初始化的代码中启动这些计时器，也会引入活跃性问题。

### 合规解决方案（静态初始化器，无后台线程）

此合规解决方案在主线程上初始化所有字段，而不是从静态初始化器生成后台线程。

```
public final class ConnectionFactory {
    private static Connection dbConnection;
    // Other fields ...

    static {
        // Initialize a database connection
        try {
            dbConnection = DriverManager.getConnection("connection string");
        } catch (SQLException e) {
            dbConnection = null;
        }
    }
    // Other initialization (do not start any threads)
}
// ...
```

### 合规解决方案（ThreadLocal）

此合规解决方案从 ThreadLocal 对象初始化数据库连接，以便每个线程都可以获得其自己的唯一连接实例。

```
public final class ConnectionFactory {
    private static final ThreadLocal<Connection> connectionHolder =
        new ThreadLocal<Connection>() {
            @Override public Connection initialValue() {
                try {
                    Connection dbConnection =
                        DriverManager.getConnection("connection string");
                    return dbConnection;
                } catch (SQLException e) {
                    return null;
                }
            }
        };
    // Other fields ...
    static {
        // Other initialization (do not start any threads)
    }
    public static Connection getConnection() {
        Connection connection = connectionHolder.get();
        if (connection == null) {
            throw new IllegalStateException("Error initializing connection");
        }
        return connection;
    }
    public static void main(String[] args) {
        // ...
        Connection connection = getConnection();
    }
}
```

静态初始化器可用于初始化任何共享类字段。或者，可以从 initialValue() 方法初始化字段。

### 异常

TSM02-EX0：程序在类初始化期间可以启动后台线程（或多个线程），前提是该线程无法访问任何字段。例如，以下 ObjectPreserver 类（基于 [Grand 2002]）提供了一种存储对象引用的机制，即使对象不再被取消引用，也可以防止对象被垃圾回收。




```java
public final class ObjectPreserver implements Runnable {
    private static final ObjectPreserver lifeLine = new ObjectPreserver();

    private ObjectPreserver() {
        Thread thread = new Thread(this);
        thread.setDaemon(true);
        thread.start(); // Keep this object alive
    }

    // Neither this class nor HashMap will be garbage-collected.
    // References from HashMap to other objects
    // will also exhibit this property
    private static final ConcurrentHashMap<Integer, Object> protectedMap =
        new ConcurrentHashMap<Integer, Object>();

    public synchronized void run() {
        try {
            wait();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt(); // Reset interrupted status
        }
    }

    // Objects passed to this method will be preserved until
    // the unpreserveObject() method is called
    public static void preserveObject(Object obj) {
        protectedMap.put(0, obj);
    }

    // Returns the same instance every time
    public static Object getObject() {
        return protectedMap.get(0);
    }

    // Unprotect the objects so that they can be garbage-collected
    public static void unpreserveObject() {
        protectedMap.remove(0);
    }
}
```

这是一个单例类（有关如何防御性地编写单例类的更多信息，请参见规则 MSC07-J）。初始化涉及使用类的当前实例创建后台线程。该线程通过调用 Object.wait() 无限期等待。因此，此对象将在 Java 虚拟机（JVM）的剩余生命周期内持续存在。由于该对象由守护线程管理，该线程不会干扰 JVM 的正常关闭。

虽然初始化涉及后台线程，但该线程既不访问字段，也不会创建任何活跃性或安全问题。因此，此代码是该规则的一个安全且有用的例外。

## 风险评估

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| TSM02-J | 低 | 可能 | 高 | P2 | L3 |

## 参考文献

- [Bloch 2005b] 8, 懒初始化
- [Grand 2002] 第 5 章，创建型模式，单例

### TSM03-J. 不要发布部分初始化的对象

在共享对象初始化期间，该对象只能由构建它的线程访问。但是，一旦初始化完成，就可以安全地发布该对象（即使其对其他线程可见）。Java 内存模型（JMM）允许多个线程在对象初始化开始但尚未结束后观察该对象。因此，程序必须防止发布部分初始化的对象。

该规则禁止在初始化结束之前发布指向部分初始化的成员对象实例的引用。它专门适用于多线程代码的安全性。规则 TSM01-J 禁止当前对象的 this 引用从其构造函数中逸出。规则 OBJ11-J 描述了即使在单线程程序中发布部分初始化的对象的后果。

## 不符合规范的代码示例

此不符合规范的代码示例在 Foo 类的 initialize() 方法中构建一个 Helper 对象。Helper 对象的字段由其构造函数初始化。

```java
class Foo {
private Helper helper;
public Helper getHelper() {
return helper;
}
public void initialize() {
helper = new Helper(42);
}
public class Helper {
private int n;
public Helper(int n) {
this.n = n;
}
} // ...
}
```

如果在 initialize() 方法执行之前，某个线程使用 getHelper() 方法访问 helper，则该线程将观察到未初始化的 helper 字段。之后，如果一个线程调用 initialize() 而另一个线程调用 getHelper()，第二个线程可能会观察到以下情况之一：

- helper 引用为 null
- 一个完全初始化的 Helper 对象，其 n 字段设置为 42
- 一个部分初始化的 Helper 对象，其 n 字段未初始化，包含默认值 0

特别是，JMM 允许编译器为新的 Helper 对象分配内存，并在初始化新的 Helper 对象之前，将指向该内存的引用分配给 helper 字段。换句话说，编译器可以重新排序对 helper 实例字段的写入和初始化 Helper 对象的写入（即 this.n = n），使前者先发生。这可能会暴露一个竞争窗口，在此期间其他线程可以观察到部分初始化的 Helper 对象实例。

还有一个单独的问题：如果多个线程调用 initialize()，将创建多个 Helper 对象。这仅仅是一个性能问题——正确性将得到保留。每个对象的 n 字段都将被正确初始化，未使用的 Helper 对象（或对象）最终将被垃圾回收。

## 符合规范的解决方案（同步）

适当使用方法同步可以防止发布指向部分初始化对象的引用，如本符合规范的解决方案所示。

```java
class Foo {
    private Helper helper;

    public synchronized Helper getHelper() {
        return helper;
    }

    public synchronized void initialize() {
        helper = new Helper(42);
    }
}
```

同步两个方法可保证它们不能并发执行。如果一个线程在另一个线程调用 getHelper() 之前不久调用 initialize()，则同步的 initialize() 方法将始终先完成。synchronized 关键字在两个线程之间建立 happens-before 关系。因此，调用 getHelper() 的线程将看到完全初始化的 Helper 对象或不存在的 Helper 对象（即 helper 包含 null 引用）。这种方法既保证了不可变成员的正确发布，也保证了可变成员的正确发布。

## 符合规范的解决方案（final 字段）

JMM 保证，声明为 final 的字段的完全初始化值会安全地发布到每个读取这些值的线程，时间不迟于对象构造函数结束时。

```java
class Foo {
    private final Helper helper;

    public Helper getHelper() {
        return helper;
    }

    public Foo() {
        // Point 1
        helper = new Helper(42);
        // Point 2
    }
}
```

然而，此解决方案要求从 Foo 的构造函数向 helper 分配新的 Helper 实例。根据 Java 语言规范，§17.5.2，“构造期间读取 final 字段” [JLS 2005]：

在构造该对象的线程中，读取对象的 final 字段，其顺序相对于构造函数中该字段的初始化，遵循通常的 happens-before 规则。如果读取发生在构造函数中设置该字段之后，则它看到 final 字段被赋予的值；否则，它看到默认值。

因此，对 helper 实例的引用应在 Foo 类的构造函数完成之前保持未发布状态。有关更多信息，请参见规则 TSM01-J。

## 符合规范的解决方案（final 字段和线程安全组合）

某些集合类提供对包含元素的线程安全访问。当将 Helper 对象插入此类集合时，可以保证在其引用可见之前已完全初始化。本符合规范的解决方案将 helper 字段封装在 Vector<Helper> 中。

```java
class Foo {
  private final Vector<Helper> helper;
  public Foo() {
    helper = new Vector<Helper>();
  }
  public Helper getHelper() {
    if (helper.isEmpty()) {
      initialize();
    }
    return helper.elementAt(0);
  }
  public synchronized void initialize() {
    if (helper.isEmpty()) {
      helper.add(new Helper(42));
    }
  }
}
```

helper 字段声明为 final，以保证在任何访问发生之前始终创建向量。可以通过调用同步的 initialize() 方法安全地对其进行初始化，该方法确保只向向量中添加一个 Helper 对象。





如果在 initialize() 之前调用，getHelper() 通过有条件地调用 initialize() 避免了空指针解引用的可能性。虽然 getHelper() 中的 isEmpty() 调用是在未同步的上下文中进行的（这允许多个线程决定必须调用 initialize()），但可能导致向向量中添加第二个对象的竞争条件仍然是不可能的。同步的 initialize() 方法在添加新的 Helper 对象之前也会检查 helper 是否为空，并且任何时候最多只有一个线程可以执行 initialize()。因此，只有第一个执行 initialize() 的线程才能看到空向量，且 getHelper() 方法可以安全地省略其自身的任何同步。

## Compliant Solution (Static Initialization)

在此符合方案中，helper 字段被静态初始化，确保字段引用的对象在其引用变得可见之前已完全初始化。

```
// Immutable Foo
final class Foo {
    private static final Helper helper = new Helper(42);

    public static Helper getHelper() {
        return helper;
    }
}
```

helper 字段应声明为 final，以记录类的不可变性。

根据 JSR-133，§ 9.2.3，“静态 final 字段”[JSR-133 2004]：

类初始化规则确保任何读取静态字段的线程都将与该类的静态初始化同步，而静态初始化是设置静态 final 字段的唯一位置。因此，JMM 中不需要为静态 final 字段制定特殊规则。

## Compliant Solution (Immutable Object—Final Fields, Volatile Reference)

JMM 保证对象的任何 final 字段在已发布对象变得可见之前都已完全初始化 [Goetz 2006a]。通过将 n 声明为 final，Helper 类被设为不可变。此外，如果 helper 字段根据规则 VNA01-J 声明为 volatile，则保证 Helper 的引用仅在 Helper 完全初始化后才对任何调用 getHelper() 的线程可见。

```
class Foo {
    private volatile Helper helper;
    public Helper getHelper() {
        return helper;
    }
    public void initialize() {
        helper = new Helper(42);
    }
}
// Immutable Helper
public final class Helper {
    private final int n;
    private Helper(int n) {
        this.n = n;
    }
    // ...
}
```

此符合方案要求 helper 被声明为 volatile，且类 Helper 是不可变的。如果 helper 字段不是 volatile，则将违反规则 VNA01-J。

提供一个返回 Helper 新实例的公共静态工厂方法既被允许也被鼓励。这种方法允许在私有构造函数中创建 Helper 实例。

## Compliant Solution (Mutable Thread-Safe Object, Volatile Reference)

当 Helper 可变但线程安全时，可以通过在 Foo 类中将 helper 字段声明为 volatile 来安全地发布它。

```
class Foo {
    private volatile Helper helper;
    public Helper getHelper() {
        return helper;
    }
    public void initialize() {
        helper = new Helper(42);
    }
}
```

```
// Mutable but thread-safe Helper
public class Helper {
    private volatile int n;
    private final Object lock = new Object();

    public Helper(int n) {
        this.n = n;
    }

    public void setN(int value) {
        synchronized (lock) {
            n = value;
        }
    }
}
```

为了确保初始发布后可变成员的可见性，需要同步，因为 Helper 对象在构造后可以改变状态。此符合方案同步 setN() 方法以保证 n 字段的可见性。

如果 Helper 类同步不正确，在 Foo 类中将 helper 声明为 volatile 只能保证 Helper 初始发布的可见性；可见性保证将排除后续状态更改的可见性。因此，仅靠 volatile 引用不足以发布非线程安全的对象。

如果 Foo 类中的 helper 字段未声明为 volatile，则必须将 n 字段声明为 volatile，以在 n 的初始化和将 Helper 写入 helper 字段之间建立 happens-before 关系。仅在调用者（类 Foo）不可信以声明 helper volatile 时才需要此操作。

由于 Helper 类被声明为 public，它使用私有锁来处理同步，以符合规则 LCK00-J。

### Exceptions

TSM03-EX0：防止部分初始化对象被使用的类可以发布部分初始化对象。例如，可以通过在初始化代码的最后一条语句中设置一个 volatile 布尔标志，并在允许类方法执行之前检查标志是否已设置来实现此功能。

以下符合方案展示了此技术：

```
public class Helper {
    private int n;
    private volatile boolean initialized; // Defaults to false

    public Helper(int n) {
        this.n = n;
        this.initialized = true;
    }

    public void doSomething() {
        if (!initialized) {
            throw new SecurityException(
                "Cannot use partially initialized instance");
        }
        // ...
    }
    // ...
}
```

此技术确保，如果在初始化完成之前发布了对 `Helper` 对象实例的引用，则该实例将无法使用，因为 `Helper` 中的每个方法都会检查标志以确定初始化是否完成。

### Risk Assessment

未能同步对共享可变数据的访问可能导致不同线程观察到对象的不同状态，或观察到部分初始化的对象。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| TSM03-J | 中等 | 可能 | 中等 | P8 | L2 |

### Bibliography

- [API 2006]
- [Bloch 2001] 第 48 条。同步对共享可变数据的访问
- [Goetz 2006a] 第 3.5.3 节，安全发布惯用法
- [Goetz 2007] 模式 #2，一次性安全发布
- [JPL 2006] 14.10.2，final 字段与安全性
- [Pugh 2004]

## Input Output (FIO)

### Rules

| 规则 | 页码 |
| :--- | :--- |
| FIO00-J. 不要在共享目录中操作文件 | 468 |
| FIO01-J. 使用适当的访问权限创建文件 | 478 |
| FIO02-J. 检测并处理文件相关错误 | 481 |
| FIO03-J. 在终止前删除临时文件 | 483 |
| FIO04-J. 在资源不再需要时关闭资源 | 487 |
| FIO05-J. 不要将使用 `wrap()` 或 `duplicate()` 方法创建的缓冲区暴露给不可信代码 | 493 |
| FIO06-J. 不要在单个 `InputStream` 上创建多个缓冲包装器 | 496 |
| FIO07-J. 不要让外部进程在输入和输出流上阻塞 | 500 |
| FIO08-J. 使用 `int` 捕获读取字符或字节的方法的返回值 | 504 |
| FIO09-J. 不要依赖 `write()` 方法输出 0 到 255 范围之外的整数 | 507 |
| FIO10-J. 使用 `read()` 填充数组时，确保数组已填满 | 509 |
| FIO11-J. 不要尝试将原始二进制数据作为字符数据读取 | 511 |
| FIO12-J. 提供读取和写入小端序数据的方法 | 513 |
| FIO13-J. 不要在信任边界外记录敏感信息 | 516 |
| FIO14-J. 在程序终止时执行适当的清理 | 519 |

## Risk Assessment Summary

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO00-J | 中等 | 不太可能 | 中等 | P4 | L3 |
| FIO01-J | 中等 | 可能 | 高 | P4 | L3 |
| FIO02-J | 中等 | 可能 | 高 | P4 | L3 |
| FIO03-J | 中等 | 可能 | 中等 | P8 | L2 |
| FIO04-J | 低 | 可能 | 中等 | P4 | L3 |
| FIO05-J | 中等 | 很可能 | 低 | P18 | L1 |
| FIO06-J | 低 | 不太可能 | 中等 | P2 | L3 |
| FIO07-J | 低 | 可能 | 中等 | P4 | L3 |
| FIO08-J | 高 | 可能 | 中等 | P12 | L1 |
| FIO09-J | 低 | 不太可能 | 中等 | P2 | L3 |
| FIO10-J | 低 | 不太可能 | 中等 | P2 | L3 |
| FIO11-J | 低 | 不太可能 | 中等 | P2 | L3 |
| FIO12-J | 低 | 不太可能 | 低 | P3 | L3 |
| FIO13-J | 中等 | 可能 | 高 | P4 | L3 |
| FIO14-J | 中等 | 很可能 | 中等 | P12 | L1 |

### FIO00-J. 不要在共享目录中操作文件

多用户系统允许具有不同权限的多个用户共享文件系统。在此类环境中，每个用户都必须能够确定哪些文件是共享的，哪些是私有的，并且每个用户都必须能够强制执行这些决定。

不幸的是，攻击者可以利用各种文件系统漏洞来获取其权限不足的文件访问权限，尤其是在操作位于多个用户可以创建、移动或删除文件的共享目录中的文件时。当这些程序以提升的权限运行时，也可能发生权限提升。攻击者可以利用许多文件系统属性和功能，包括文件链接、设备文件和共享文件访问。为了防止漏洞，程序只能在安全目录中操作文件。

如果只有用户和系统管理员被允许在目录内创建、移动或删除文件，则该目录相对于特定用户是安全的。此外，每个父目录本身必须是安全目录，直到包括根目录。在大多数系统中，主目录或用户目录默认是安全的，只有共享目录是不安全的。





## 文件链接

许多操作系统支持文件链接，包括符号（软）链接、硬链接、捷径、影子、别名和接合点。符号链接可以在 POSIX 中使用 `ln -s` 命令创建，硬链接使用 `ln` 命令。在 POSIX 系统上，硬链接与普通文件无法区分。

Windows NTFS（新技术文件系统）支持三种文件链接类型：硬链接、接合点和符号链接。符号链接从 Windows Vista 开始在 NTFS 中可用。

文件链接可能会为那些未考虑所打开文件实际上可能是指向不同文件的链接这一可能性的程序创建安全问题。当易受攻击的程序以提升的权限运行时，这尤其危险。在创建新文件时，以提升的权限运行的应用程序可能会错误地覆盖位于共享目录之外的现有文件。

## 设备文件

在许多操作系统上，文件名可用于访问设备文件。设备文件用于访问硬件和外设。保留的 MS-DOS 设备名包括 AUX、CON、PRN、COM1 和 LPT1。字符特殊文件和块特殊文件是 POSIX 设备文件，它们将对文件的操作定向到相应的设备驱动程序。

对仅用于普通字符或二进制文件的设备文件执行操作可能导致崩溃和拒绝服务（DoS）攻击。例如，当 Windows 尝试将设备名解释为文件资源时，它会执行无效的资源访问，这通常会导致崩溃 [Howard 2002]。

当攻击者可以以未经授权的方式访问它们时，POSIX 中的设备文件可能存在安全风险。例如，如果恶意程序可以读取或写入 /dev/kmem 设备，它们可能能够更改自身的优先级、用户 ID 或其进程的其他属性，或者它们可能只是使系统崩溃。同样，访问其他进程正在使用的磁盘设备、磁带设备、网络设备和终端也可能导致问题 [Garfinke1 1996]。

在 Linux 上，可以通过尝试读取或写入设备而非文件上的数据来锁定某些应用程序。请考虑以下设备路径名：

```
/dev/mouse
/dev/console
/dev/tty0
/dev/zero
```

一个未检查这些设备的 Web 浏览器将允许攻击者创建带有类似 <IMG src="file:////dev/mouse"> 的图像标签的网站，这将锁定用户的鼠标。

## 共享文件访问

在许多系统上，文件可以同时被并发进程访问。独占访问授予锁定进程不受限制的文件访问权，同时拒绝所有其他进程的访问，从而消除了锁定区域上发生竞态条件的潜在可能性。java.nio.channels.FileLock 类可用于文件锁定。根据 Java API [API 2006] 文档：

文件锁要么是独占的，要么是共享的。共享锁阻止其他并发运行的程序获取重叠的独占锁，但允许它们获取重叠的共享锁。独占锁阻止其他程序获取任一类型的重叠锁。一旦释放，锁对其他程序可能获取的锁不再有任何影响。

共享锁支持多个进程的并发读访问；独占锁支持独占写访问。文件锁在进程之间提供保护，但不能保护单个进程内的多个线程。共享锁和独占锁都消除了锁定区域上发生跨进程竞态条件的潜在可能性。独占锁提供互斥；共享锁防止锁定文件区域的状态被更改（这是数据竞争的必需属性之一）。

Java API [API 2006] 文档指出，“锁是否实际上防止另一个程序访问锁定区域的内容取决于系统，因此未指定。”

Microsoft Windows 使用强制文件锁定机制，防止进程访问锁定的文件区域。

Linux 实现了强制锁和建议锁。建议锁不由操作系统强制执行，这从安全角度降低了它们的价值。不幸的是，Linux 中的强制文件锁通常不切实际，因为

- 强制锁定仅由某些网络文件系统支持。
- 文件系统必须以支持强制锁定的方式挂载，默认情况下处于禁用状态。
- 锁定依赖于组 ID 位，该位可以被另一个进程关闭（从而击败锁）。
- 如果持有锁的进程关闭文件的任何描述符，锁将被隐式释放。

## 不符合规范的代码示例

在这个不符合规范的代码示例中，攻击者可以指定锁定设备或先进先出（FIFO）文件的名称，导致程序在打开文件时挂起。

```
String file = /* provided by user */;
InputStream in = null;
try {
    in = new FileInputStream(file);
    // ...
} finally {
    try {
        if (in != null) {
            in.close();
        }
    } catch (IOException x) {
        // handle error
    }
}
```

## 不符合规范的代码示例 (Java SE 7)

这个不符合规范的代码示例使用 Java SE 7 的 try-with-resources 语句来打开文件。虽然这保证了如果抛出异常，文件将成功关闭，但它与前一个示例存在相同的漏洞。

```
String filename = /* provided by user */;
Path path = new File(filename).toPath();
try (InputStream in = Files.newInputStream(path)) {
    // read file
} catch (IOException x) {
    // handle error
}
```

## 不符合规范的代码示例 (Java SE 7: isRegularFile())

这个不符合规范的代码示例在打开文件之前先检查文件是否为普通文件（使用新的 Java SE 7 NIO.2 API）。

```
String filename = /* provided by user */;
Path path = new File(filename).toPath();
try {
    BasicFileAttributes attr =
        Files.readAttributes(path, BasicFileAttributes.class);
    // Check
    if (attr.isRegularFile()) {
        System.out.println("Not a regular file");
        return;
    }
    // other necessary checks
    // Use
    try (InputStream in = Files.newInputStream(path)) {
        // read file
    } catch (IOException x) {
        // handle error
    }
}
```

此测试仍可能被符号链接绕过。默认情况下，readAttributes() 方法会跟随符号链接并读取链接最终目标的文件属性。结果是，程序可能引用非预期的文件。

## 不符合规范的代码示例 (Java SE 7: NOFOLLOW_LINKS)

这个不符合规范的代码示例通过调用带有 NOFOLLOW_LINKS 链接选项的 readAttributes() 方法来检查文件，以防止该方法跟随符号链接。这允许检测符号链接，因为 isRegularFile() 检查是在符号链接文件上执行的，而不是在链接的最终目标上执行的。

```
String filename = /* provided by user */;
Path path = new File(filename).toPath();
try {
    BasicFileAttributes attr = Files.readAttributes(
        path, BasicFileAttributes.class, LinkOption.NOFOLLOW_LINKS);
    // Check
    if (!(attr.isRegularFile())) {
        System.out.println("Not a regular file");
        return;
    }
    // other necessary checks
    // Use
    try (InputStream in = Files.newInputStream(path)) {
        // read file
    } catch (IOException x) {
        // handle error
    }
}
```

此代码仍然易受时间检查-时间使用（TOCTOU）竞态条件的影响。例如，攻击者可以在代码完成检查但打开文件之前，将普通文件替换为文件链接或设备文件。

## 不符合规范的代码示例 (Java SE 7: Check-Use-Check)

这个不符合规范的代码示例执行必要的检查，然后打开文件。打开文件后，它会执行第二次检查，以确保文件未被移动，并且打开的文件与检查的文件相同。这降低了攻击者在检查和打开文件之间更改文件的可能性。在两次检查中，都会检查文件的 fileKey 属性。这充当识别文件的唯一键，比路径名更可靠地指示文件的身份。

SE 7 文档 [J2SE 2011] 描述了 fileKey 属性：

返回一个唯一标识给定文件的对象，如果文件键不可用，则返回 null。在某些平台或文件系统上，可以使用标识符或标识符组合来唯一标识文件。此类标识符对于支持符号链接的文件系统中的文件树遍历或允许文件作为多个目录条目的文件系统等操作很重要。例如，在 UNIX 文件系统上，通常使用设备 ID 和 inode 来实现此目的。

此方法返回的文件键只有在文件系统和文件保持静态时才能保证唯一。文件删除后文件系统是否重用标识符取决于实现，因此未指定。

此方法返回的文件键可以相等性比较，并适合用于集合中。如果文件系统和文件保持静态，并且两个文件具有非空文件锁且相同，则它们的文件键相等。

```
String filename = /* provided by user */;
Path path = new File(filename).toPath();
try {
    BasicFileAttributes attr = Files.readAttributes(
        path, BasicFileAttributes.class, LinkOption.NOFOLLOW_LINKS);
    Object fileKey = attr.fileKey();
}
// Check
if (attr.isRegularFile()) {
    System.out.println("Not a regular file");
    return;
}
// other necessary checks





```java
// Use
try (InputStream in = Files.newInputStream(path)) {
  // Check
  BasicFileAttributes attr2 = Files.readAttributes(
      path, BasicFileAttributes.class, LinkOption.NOFOLLOW_LINKS
  );
  Object fileKey2 = attr2.fileKey();
  if (fileKey1 == fileKey2) {
    System.out.println("File has been tampered with");
  }
  // read file
}
catch (IOException x) {
  // handle error
}
```

尽管这段代码竭尽全力防止攻击者成功诱骗它打开错误的文件，但它仍然存在几个漏洞：

- 第一次检查与打开操作之间仍然存在 TOCTOU 竞态条件。在此期间，攻击者可以将普通文件替换为符号链接或其他非普通文件。第二次检查可以检测到此竞态条件，但无法消除它。
- 攻击者可以通过让检查针对普通文件进行，将非普通文件替换用于打开操作，然后再将普通文件替换回来以绕过第二次检查，从而破坏此代码。此漏洞存在的原因是 Java 缺乏除文件名以外的任何机制来获取文件属性，并且文件名与文件对象的绑定在每次用于操作时都会重新确立。因此，攻击者仍然可以将良性文件替换为恶意文件，例如符号链接。
- 具有硬链接的系统允许攻击者构建一个指向受保护文件的硬链接的恶意文件。程序无法可靠地检测硬链接，并且硬链接可以挫败任何规范化尝试，而规范化尝试由规则 IDS02-J 规定。

### 合规方案 (POSIX, Java SE 7: 安全目录)

由于存在竞态条件的可能性，并且共享目录本身具有可访问性，因此文件只能在安全目录中进行操作。由于程序可能以较低权限运行且缺乏构建安全目录的设施，如果程序确定给定路径名不在安全目录中，则可能需要抛出异常。

以下是 isInSecureDir() 方法的 POSIX 特定实现。此方法确保提供的文件及其上方的所有目录均由用户或系统管理员所有，每个目录都不允许任何其他用户写入，并且给定文件上方的目录不能被任何其他用户（系统管理员除外）删除或重命名。

```java
public static boolean isInSecureDir(Path file) {
    return isInSecureDir(file, null);
}
public static boolean isInSecureDir(Path file, UserPrincipal user) {
    return isInSecureDir(file, null, 5);
}

/**
 * Indicates whether file lives in a secure directory relative
 * to the program's user
 * @param file Path to test
 * @param user Owner to test. If null, defaults to current user
 * @param symlinkDepth Number of symbolic links allowed
 * @return true if file's directory is secure
 */
public static boolean isInSecureDir(Path file, UserPrincipal user,
        int symlinkDepth) {
    if (!file.isAbsolute()) {
        file = file.toAbsolutePath();
    }
    if (symlinkDepth < 0) {
        // Too many levels of symbolic links
        return false;
    }
// Get UserPrincipal for specified user and superuser
FileSystem fileSystem =
    Paths.get(file.getRoot().toString()).getFileSystem();
UserPrincipalLookupService ups =
    fileSystem.getUserPrincipalLookupService();
UserPrincipal root = null;
try {
    root = ups.lookupPrincipalByName("root");
    if (user == null) {
        user = ups.lookupPrincipalByName(System.getProperty("user.name"));
    }
    if (root == null || user == null) {
        return false;
    }
} catch (IOException x) {
    return false;
}

// If any parent dirs (from root on down) are not secure,
// dir is not secure
for (int i = 1; i <= file.getNameCount(); i++) {
    Path partialPath = Paths.get(file.getRoot().toString(),
            file.subpath(0, i).toString());
}

try {
    if (Files.isSymbolicLink(partialPath)) {
        if (!isInSecureDir(Files.readSymbolicLink(
                partialPath),
                user, symlinkDepth - 1)) {
            // Symbolic link, linked-to dir not secure
            return false;
        }
    } else {
        UserPrincipal owner = Files.getOwner(partialPath);
        if (!user.equals(owner) && !root.equals(owner)) {
            // dir owned by someone, not secure
            return false;
        }
    }

    PosixFileAttributes attr =
            Files.readAttributes(partialPath, PosixFileAttributes.class);
    Set<PosixFilePermission> perms = attr.permissions();
    if (perms.contains(PosixFilePermission.GROUP_WRITE) ||
            perms.contains(PosixFilePermission.OTHERS_WRITE)) {
        // someone else can write files, not secure
        return false;
    }
} catch (IOException x) {
    return false;
}

return true;
}
```

在检查目录时，从根目录遍历到叶子目录非常重要，以避免危险的竞态条件：攻击者如果对至少一个目录具有权限，可以在子目录的权限验证之后但篡改目录验证之前重命名并重新创建目录。

如果路径包含任何符号链接，此方法将递归地在链接目标目录上调用自身并确保其也是安全的。如果源目录和链接目标目录都安全，则符号链接目录可能是安全的。该方法检查路径中的每个目录，确保每个目录都由当前用户或系统管理员所有，并且路径中的所有目录都阻止其他用户创建、删除或重命名文件。

在 POSIX 系统上，禁用目录的组写入和全局写入权限可以防止除目录所有者和系统管理员以外的任何人进行修改。请注意，此方法仅对与 POSIX 文件访问权限完全兼容的文件系统有效；对于具有其他权限机制的文件系统，其行为可能不正确。以下合规方案使用 isSecureDir() 方法来确保攻击者无法篡改要打开并随后删除的文件。请注意，一旦使用 isSecureDir() 检查了目录的路径名，则对该目录的所有后续文件操作都必须使用相同的路径。此合规方案还执行与先前示例相同的检查，例如确保请求的文件是普通文件，而不是符号链接、设备或其他特殊文件。

```java
String filename = /* provided by user */;
Path path = new File(filename).toPath();
try {
  if (!isSecureDir(path)) {
    System.out.println("File not in secure directory");
    return;
  }
}
BasicFileAttributes attr = Files.readAttributes(
    path, BasicFileAttributes.class, LinkOption.NOFOLLOW_LINKS);
// Check
if (!attr.isRegularFile()) {
  System.out.println("Not a regular file");
  return;
}
// other necessary checks
try (InputStream in = Files.newInputStream(path)) {
  // read file
} catch (IOException x) {
  // handle error
}
```

具有提升权限的程序可能需要将文件写入非特权用户拥有的目录。一个示例是邮件守护进程，它从一个用户读取邮件消息并将其放置在另一个用户拥有的目录中。在这种情况下，邮件守护进程在代表该用户读取或写入文件时应承担该用户的权限，在这种情况下，所有文件访问都应相对于该用户在安全目录中进行。当具有提升权限的程序必须代表自身写入文件时，这些文件应位于相对于程序权限的安全目录中（例如仅系统管理员可访问的目录）。

### 异常

FIO00-EX0：在单用户系统或没有共享目录或不存在文件系统漏洞可能性的系统上运行的程序，无需在操作文件之前确保文件保存在安全目录中。

### 风险评估

在共享目录中的文件上执行操作可能导致 DoS 攻击。如果程序具有提升权限，则可能发生权限提升漏洞利用。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO00-J | 中等 | 不太可能 | 中等 | P4 | L3 |

### 相关指南

- CERT C 安全编码标准 | FIO32-C. 不得对仅适用于文件的设备执行操作
- CERT C++ 安全编码标准 | FIO32-CPP. 不得对仅适用于文件的设备执行操作
- MITRE CWE | CWE-67. Windows 设备名称处理不当

### 参考文献

- [API 2006] 类 File，方法 createTempFile, delete, deleteOnExit
- [CVE 2011] CVE-2008-5354
- [Darwin 2004] 11.5. 创建临时文件
- [Garfinkel 1996] 第 5.6 节，设备文件
- [Howard 2002] 第 11 章，规范表示问题
- [J2SE 2011] try-with-resources 语句
- [Open Group 2004] open()
- [SDN 2008] Bug IDs 4171239, 4405521, 4635827, 4631820
- [Secunia 2008] Secunia 建议 20132

### FIO01-J. 创建具有适当访问权限的文件

多用户系统上的文件通常由特定用户所有。文件所有者可以指定系统上的哪些其他用户应被允许访问这些文件的内容。





这些文件系统使用权限和权限模型来保护文件访问。当创建文件时，文件访问权限决定谁可以访问或操作文件。当程序创建权限限制不足的文件时，攻击者可能在程序修改权限之前读取或修改文件。因此，必须使用防止未经授权的文件访问的访问权限来创建文件。

### Noncompliant Code Example

FileOutputStream 和 FileWriter 的构造函数不允许程序员显式指定文件访问权限。

在此不合规代码示例中，创建的任何文件的访问权限均由实现定义，可能无法防止未经授权的访问。

```
Writer out = new FileWriter("file");
```

### Compliant Solution (Java 1.6 and Earlier)

Java 1.6 及更早版本缺乏在文件创建时指定默认权限的机制。因此，必须避免该问题或使用 Java 外部的某些机制来解决，例如使用本机代码和 Java 本机接口 (JNI)。

### Compliant Solution (Java SE 7, POSIX)

Java SE 7 新 I/O 设施 (java.nio) 提供用于管理文件访问权限的类。此外，许多创建文件的方法和构造函数接受一个参数，允许程序指定初始文件权限。

Files.newByteChannel() 方法允许以特定权限创建文件。该方法与平台无关，但实际权限与平台相关。此合规解决方案为 POSIX 平台定义了足够限制性的权限。

```
Path file = new File("file").toPath();
// Throw exception rather than overwrite existing file
Set<OpenOption> options = new HashSet<OpenOption>();
options.add(StandardOpenOption.CREATE_NEW);
options.add(StandardOpenOption.APPEND);
// File permissions should be such that only user may read/write file
Set<PosixFilePermission> perms =
PosixFilePermissions.fromString("rw-------");
FileAttribute<Set<PosixFilePermission>> attr =
PosixFilePermissions.asFileAttribute(perms);
try (SeekableByteChannel sbc =
Files.newByteChannel(file, options, attr)) {
// write data
};
```

### Exceptions

FIO01-EX0: 当在既安全又不可被不受信任用户读取的目录中创建文件时，该文件可以使用默认访问权限创建。例如，如果整个文件系统受信任或仅对受信任用户可访问，则可能出现这种情况。有关安全目录的定义，请参见规则 FIO00-J。

FIO01-EX1: 不包含特权信息的文件无需使用特定访问权限创建。

### Risk Assessment

创建权限限制不足的文件可能导致信息泄露。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO01-J | 中等 | 可能 | 高 | P4 | L3 |

### Related Guidelines

| | |
| :--- | :--- |
| CERT C++ 安全编码标准 | FIO06-CPP. 使用适当的访问权限创建文件 |
| CERT C 安全编码标准 | FIO06-C. 使用适当的访问权限创建文件 |
| ISO/IEC TR 24772:2010 | 缺失或不一致的访问控制 [XZN] |
| MITRE CWE | CWE-279. 执行时分配的权限不正确 |
| | CWE-276. 默认权限不正确 |
| | CWE-732. 关键资源的权限分配不正确 |

### Bibliography

- [API 2006]
- [CVE]
- [Dowd 2006] 第 9 章，UNIX 1：权限和文件
- [J2SE 2011]
- [OpenBSD]
- [Open Group 2004] open 函数和 umask 函数
- [Viega 2003] 第 2.7 节，限制 UNIX 上新文件的访问权限

### FIO02-J. 检测并处理文件相关错误

Java 的文件操作方法通常使用返回值而不是抛出异常来指示失败。Java 7 的 Java 教程 [Tutorials 2008] 指出：

> 在 Java SE 7 发布之前，java.io.File 类是用于文件 I/O 的机制，但它有几个缺点。

其中一个缺点是：

> 许多方法在失败时不会抛出异常，因此无法获得有用的错误消息。例如，如果文件删除失败，程序将收到“删除失败”，但不会知道是因为文件不存在、用户没有权限，还是出现了其他问题。

因此，忽略文件操作返回值的程序通常无法检测这些操作是否失败。Java 程序必须检查执行文件 I/O 的方法的返回值（这是规则 EXP00-J 的一个特定实例）。

### Noncompliant Code Example (delete())

此不合规代码示例尝试删除指定文件，但不指示其成功与否。Java 平台，标准版 6 API 规范 [API 2006] 要求 File.delete() 仅在程序缺乏删除文件的授权时抛出 SecurityException。不会抛出其他异常，因此删除可能会静默失败。

```
File file = new File(args[0]);
file.delete();
```

### Compliant Solution

此合规解决方案检查 delete() 的返回值。

```
File file = new File(args[0]);
if (!file.delete()) {
    System.out.println("Deletion failed");
}
```

### Compliant Solution (Java SE 7)

此合规解决方案使用 Java SE 7 的 java.nio.file.Files.delete() 方法来删除文件。

```
Path file = new File(args[0]).toPath();
try {
    Files.delete(file);
} catch (IOException x) {
    System.out.println("Deletion failed");
    // handle error
}
```

Java SE 7 文档 [J2SE 2011] 定义 Files.delete() 抛出以下异常：

| 异常 | 原因 |
| :--- | :--- |
| NoSuchFileException | 文件不存在 |
| DirectoryNotEmptyException | 文件是目录，且由于目录非空而无法以其他方式删除 |
| IOException | 发生 I/O 错误 |
| SecurityException | 在默认提供程序且安装了安全管理器的情况下，将调用 SecurityManager.checkDelete(String) 方法来检查对文件的删除访问权限 |

### Risk Assessment

未能检查执行文件 I/O 的方法的返回值可能导致意外行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO02-J | 中等 | 可能 | 高 | P4 | L3 |

### Related Guidelines

- CERT C 安全编码标准 FIO04-C. 检测并处理输入和输出错误
- CERT C++ 安全编码标准 FIO04-CPP：检测并处理输入和输出错误

### Bibliography

- [API 2006] File.delete()
- [J2SE 2011] Files.delete()
- [Seacord 2005] 第 7 章，文件 I/O

### FIO03-J. 终止前删除临时文件

临时文件可用于

- 在进程之间共享数据。
- 存储辅助程序数据（例如，以保留内存）。
- 动态构建和/或加载类、JAR 文件和本机库。

程序员经常在所有人都可写入的目录中创建临时文件；示例包括 POSIX 上的 /tmp 和 /var/tmp 以及 Windows 上的 C:\TEMP。此类目录中的文件可能会定期清除，例如每天晚上或在重启期间。但是，有权访问本地文件系统的攻击者可以利用共享目录中文件上的操作，前提是这些文件创建不安全或在使用后仍可访问。例如，攻击者既能预测临时文件的名称，又能更改或替换该文件，则可以利用 TOCTOU 竞争条件导致在程序代码中创建临时文件失败，或导致程序操作攻击者确定的文件。当易受攻击的进程以提升的权限运行时，此利用尤其危险，因为攻击者可以操作易受攻击的进程可访问的任何文件。在多用户系统上，用户也可能被攻击者诱骗，无意中操作自己的文件。因此，临时文件管理必须遵守规则 FIO00-J。

许多创建临时文件的程序试图为其提供唯一且不可预测的文件名。这是减轻在不安全或共享目录中创建文件风险的常见尝试。如果文件名可预测，攻击者可以猜测或预测要创建的文件的名称，并可以创建一个同名链接到通常不可访问的文件。但是，当临时文件在安全目录中创建时，攻击者无法篡改它们。因此，对不可预测名称的需求被消除。

临时文件是文件，因此必须符合其他规则中规定的文件操作要求，包括规则 FIO00-J 和 FIO01-J。此外，



临时文件有额外要求，即必须在程序终止前删除。

在不再需要临时文件时将其删除，可以回收文件名和其他资源（如二级存储）。

每个程序都有责任确保在正常运行期间删除临时文件。

没有万无一失的方法可以保证在异常终止的情况下删除孤立文件，即使存在 finally 块，因为 finally 块可能无法执行。

出于这个原因，许多系统使用临时文件清理实用程序来扫描临时目录并删除旧文件。

此类实用程序可以由系统管理员手动调用，也可以由系统进程定期调用。

但是，这些实用程序本身经常容易受到基于文件的漏洞利用。

## 不符合规范的代码示例

对于本示例及后续代码示例，假设文件是在符合规则 FIO00-J 的安全目录中创建的，并且具有符合规则 FIO01-J 的适当访问权限。这两项要求都可以在 JVM 之外管理。

此不符合规范的代码示例在完成时未能删除文件。

```
class TempFile {
public static void main(String[] args) throws IOException{
File f = new File("tempnam.tmp");
if (f.exists()) {
System.out.println("This file already exists");
return;
}
FileOutputStream fop = null;
try {
fop = new FileOutputStream(f);
String str = "Data";
fop.write(str.getBytes());
finally {
if (fop != null) {
try {
fop.close();
} catch (IOException x) {
// handle error
}
}
}
}
}
}
```

## 不符合规范的代码示例 (createTempFile(), deleteOnExit())

此不符合规范的代码示例调用 File.createTempFile() 方法，该方法基于两个参数（前缀和扩展名）生成唯一的临时文件名。这是目前专门设计并提供用于生成唯一文件名的唯一方法，尽管生成的名称可以轻易预测。如果需要随机文件名，可以使用随机数生成器来生成前缀。

此示例还使用 deleteOnExit() 方法，以确保在 Java 虚拟机 (JVM) 终止时删除临时文件。但是，根据 Java API [API 2006] 类 java.io.File 方法 deleteOnExit() 文档。

仅在 Java 语言规范定义的虚拟机正常终止时才会尝试删除。一旦请求删除，就无法取消请求。因此，应谨慎使用此方法。注意：此方法不应用于文件锁定，因为生成的协议无法可靠工作。

因此，如果 JVM 意外终止，则不会删除文件。基于 Windows 系统的一个长期存在的错误（报告为 Bug ID: 4171239 [SDN 2008]）会导致 JVM 在关闭关联流或 RandomAccessFile 之前调用 deleteOnExit() 时无法删除文件。

```
class TempFile {
  public static void main(String[] args) throws IOException{
    File f = File.createTempFile("tempnam", ".tmp");
    FileOutputStream fop = null;
    try {
      fop = new FileOutputStream(f);
      String str = "Date";
      fop.write(str.getBytes());
      fop.flush();
    } finally {
      // Stream still open; file will
      // not be deleted on Windows systems
      // Delete the file when the JVM terminates
      f.deleteOnExit();
    }

    if (fop != null) {
      try {
fop.close();
} catch (IOException x) {
// handle error
}
}
}
}
}
```

## 符合规范的解决方案 (Java SE 7: delete_on_close)

此符合规范的解决方案使用 Java SE 7 NIO2 包中的多个方法创建临时文件。它使用 createTempFile() 方法，该方法创建不可预测的名称。（创建名称的实际方法由实现定义且未记录。）文件使用 try-with-resources 构造打开，无论是否发生异常，该构造都会自动关闭文件。最后，使用 Java SE 7 DELETE_ON_CLOSE 选项打开文件，该选项在关闭文件时自动删除文件。

```
class TempFile {
  public static void main(String[] args) {
    Path tempFile = null;
    try {
      tempFile = Files.createTempFile("tempnam", ".tmp");
      try (BufferedWriter writer =
             Files.newBufferedWriter(tempFile, Charset.forName("UTF8"),
                                     StandardOpenOption.DELETE_ON_CLOSE)) {
        // write to file
      }
      System.out.println("Temporary file write done, file erased");
    } catch (FileAlreadyExistsException x) {
      System.err.println("File exists: " + tempFile);
    } catch (IOException x) {
      // Some other sort of failure, such as permissions.
      System.err.println("Error creating temporary file: " + x);
    }
  }
}
```

## 符合规范的解决方案

当没有可用于存储临时文件的安全目录时，可以通过使用替代机制来避免在不安全目录中使用临时文件所导致的漏洞，包括

- 其他 IPC 机制，例如套接字和远程过程调用。
- 底层 JNI。
- 内存映射文件。
- 用于在同一 JVM 内共享堆数据的线程（仅适用于 Java 进程之间的数据共享）。

## 风险评估

在终止前未能删除临时文件可能导致信息泄露和资源耗尽

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FIO03-J | 中等 | 可能 | 中等 | P8 | L2 |

## 相关指南

- CERT C 安全编码标准：FIO43-C. 不要在共享目录中创建临时文件
- CERT C++ 安全编码标准：FIO43-CPP. 不要在共享目录中创建临时文件
- MITRE CWE：CWE-377. 不安全的临时文件
- MITRE CWE：CWE-459. 清理不完整

## 参考文献

- [API 2006] 类 File，方法 createTempFile、delete、deleteOnExit
- [Darwin 2004] 11.5，创建瞬态文件
- [J2SE 2011]
- [SDN 2008] Bug IDs 4171239, 4405521, 4635827, 4631820
- [Secunia 2008] Secunia 建议 20132

### FIO04-J. 不再需要资源时关闭资源

Java 垃圾回收器被调用以释放未引用但尚未释放的内存。但是，垃圾回收器无法释放非内存资源，例如打开的文件描述符和数据库连接。因此，未能释放此类资源可能导致资源耗尽攻击。此外，程序在等待 finalize() 释放 Lock 或 Semaphore 对象等资源时可能会出现资源饥饿。之所以会发生这种情况，是因为 Java 没有关于 finalize() 方法何时执行的任何时间保证，除了“在程序终止前的某个时间点”。最后，输出流可能会缓存对象引用，这些缓存对象在输出流关闭后才会被垃圾回收。因此，输出流应在使用后立即关闭。

当程序依赖 finalize() 来释放系统资源，或者对程序的哪个部分负责释放系统资源存在混淆时，程序可能会泄漏资源。在繁忙的系统中，在对象调用 finalize() 方法之前的延迟提供了一个漏洞窗口，攻击者可能利用该窗口发起 DoS 攻击。因此，由于使用终结器不合适，除原始内存以外的资源必须在非终结器方法中显式释放。有关避免使用终结器的更多原因，请参见规则 MET12-J。

请注意，在 Windows 系统上，尝试删除打开的文件会静默失败。有关更多信息，请参见规则 FIO03-J。

## 不符合规范的代码示例 (文件句柄)

此不符合规范的代码示例打开文件并使用它，但未能显式关闭文件。

```
public int processFile(String fileName)
 throws IOException, FileNotFoundException {
 FileInputStream stream = new FileInputStream(fileName);
 BufferedReader bufRead =
 new BufferedReader(new InputStreamReader(stream));
 String line;
 while ((line = bufRead.readLine()) != null) {
 sendLine(line);
 }
 return 1;
}
```

## 符合规范的解决方案

此符合规范的解决方案会释放所有已获取的资源，无论是否发生任何异常。即使对 bufRead 取消引用可能导致异常，FileInputStream 对象也会按要求关闭。

```
try {
 final FileInputStream stream = new FileInputStream(fileName);
 try {
 final BufferedReader bufRead =
 new BufferedReader(new InputStreamReader(stream));
```





```java
String line;
while ((line = bufRead.readLine()) != null) {
    sendLine(line);
}
} finally {
    if (stream != null) {
        try {
            stream.close();
        } catch (IOException e) {
            // forward to handler
        }
    }
}
} catch (IOException e) {
    // forward to handler
}
```

### 符合规范的解决方案（Java SE 7：try-with-resources）

此符合规范的解决方案使用 Java SE 7 引入的 try-with-resources 语句，释放所有已获取的资源，无论可能发生任何异常。

```java
try (FileInputStream stream = new FileInputStream(fileName);
     BufferedReader bufRead =
     new BufferedReader(new InputStreamReader(stream))) {
    String line;
    while ((line = bufRead.readLine()) != null) {
        sendLine(line);
    }
} catch (IOException e) {
    // forward to handler
}
```

try-with-resources 构造将任何 IOException 发送到 catch 子句，在其中将其转发到异常处理程序。这包括资源分配期间生成的异常（即，创建 FileInputStream 或 BufferedReader）。它还包括 while 循环执行期间抛出的任何 IOException。最后，它包括关闭 bufRead 或 stream 时生成的任何 IOException。

### 不符合规范的代码示例（SQL 连接）

在数据库连接的情况下，资源池耗尽的问题会被加剧。许多数据库服务器仅允许固定数量的连接，具体取决于配置和许可。因此，未能释放数据库连接可能导致可用连接迅速耗尽。此不符合规范的代码示例在执行 SQL 语句或处理结果期间发生错误时未能关闭连接。

```java
public void getResults(String sqlQuery) {
    try {
        Connection conn = getConnection();
        Statement stmt = conn.createStatement();
        ResultSet rs = stmt.executeQuery(sqlQuery);
        processResults(rs);
        stmt.close();
        conn.close();
    } catch (SQLException e) { /* forward to handler */ }
}
```

### 不符合规范的代码示例

此不符合规范的代码示例试图通过在 finally 块中添加清理代码来解决数据库连接耗尽的问题。但是，rs、stmt 或 conn 可能为 null，导致 finally 块中的代码抛出 NullPointerException。

```java
Statement stmt = null;
ResultSet rs = null;
Connection conn = getConnection();
try {
    stmt = conn.createStatement();
    rs = stmt.executeQuery(sqlQuery);
    processResults(rs);
} catch(SQLException e) {
    // forward to handler
} finally {
    rs.close();
    stmt.close();
    conn.close();
}
```

### 不符合规范的代码示例

在此不符合规范的代码示例中，对 rs.close() 或 stmt.close() 的调用可能会抛出 SQLException。因此，conn.close() 永远不会被调用。这违反了规则 ERR05-J。

```java
Statement stmt = null;
ResultSet rs = null;
Connection conn = getConnection();
try {
    stmt = conn.createStatement();
    rs = stmt.executeQuery(sqlQuery);
    processResults(rs);
} catch (SQLException e) {
    // forward to handler
} finally {
    if (rs != null) {
        rs.close();
    }
    if (stmt != null) {
        stmt.close();
    }
    if (conn != null) {
        conn.close();
    }
}
```

### 符合规范的解决方案

此符合规范的解决方案确保按要求释放资源。

```java
Statement stmt = null;
ResultSet rs = null;
Connection conn = getConnection();
try {
    stmt = conn.createStatement();
    rs = stmt.executeQuery(sqlQuery);
    processResults(rs);
} catch (SQLException e) {
    // forward to handler
} finally {
    try {
        if (rs != null) {rs.close();}
    } catch (SQLException e) {
        // forward to handler
    } finally {
        try {
            if (stmt != null) {stmt.close();}
        } catch (SQLException e) {
            // forward to handler
        } finally {
            try {
                if (conn != null) {conn.close();}
            } catch (SQLException e) {
                // forward to handler
            }
        }
    }
}
```

### 符合规范的解决方案（Java SE 7：try-with-resources）

此符合规范的解决方案使用 Java SE 7 引入的 try-with-resources 构造，确保按要求释放资源。

```java
try (Connection conn = getConnection();
     Statement stmt = conn.createStatement();
     ResultSet rs = stmt.executeQuery(sqlQuery)) {
    processResults(rs);
} catch (SQLException e) {
    // forward to handler
}
```

try-with-resources 构造将任何 SQLException 发送到 catch 子句，在其中将其转发到异常处理程序。这包括资源分配期间生成的异常（即，创建 Connection、Statement 或 ResultSet）。它还包括 processResults() 抛出的任何 SQLException。最后，它包括关闭 rs、stmt 或 conn 时生成的任何 SQLException。

### 风险评估

未在不再需要时显式释放非内存系统资源可能导致资源耗尽。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|------|----------|------------|------------------|----------|-------|
| FIO04-J | 低 | 可能 | 中等 | P4 | L3 |

**自动检测** 虽然在一般情况下对此漏洞进行可靠的自动检测可能不可行，但许多有趣的案例可以被可靠地检测。一些静态分析工具可以检测存在套接字资源泄漏或表示文件或其他系统资源的流泄漏的情况。

### 相关指南

- CERT C 安全编码标准：FIO42-C。确保在不再需要文件时正确关闭它们
- CERT C++ 安全编码标准：FIO42-CPP。确保在不再需要文件时正确关闭它们
- MITRE CWE：CWE-404。不当的资源关闭或释放
- CWE-459。清理不完整
- CWE-770。资源分配无限制或无节流
- CWE-405。非对称资源消耗（放大）

### 参考文献

- [API 2006] 类 Object
- [Goetz 2006b]
- [J2SE 2011] try-with-resources 语句

### FIO05-J. 不要将使用 wrap() 或 duplicate() 方法创建的缓冲区暴露给不可信代码

java.nio 包中定义的缓冲区类（如 IntBuffer、CharBuffer 和 ByteBuffer）定义了多种 wrap() 方法，这些方法将相应原始数据类型的数组包装到缓冲区中，并将缓冲区作为 Buffer 对象返回。虽然这些方法创建了一个新的 Buffer 对象，但新的 Buffer 是由给定的输入数组支持的。根据这些方法的 Java API [API 2006]：

新缓冲区将由给定的字符数组支持；也就是说，对缓冲区的修改会导致数组被修改，反之亦然。

将这些缓冲区暴露给不可信代码会将支持数组暴露给恶意修改。同样，duplicate() 方法创建由原始缓冲区的支持数组支持的其他缓冲区；将此类其他缓冲区暴露给不可信代码会提供相同的恶意修改机会。

### 不符合规范的代码示例（wrap()）

此不符合规范的代码示例声明一个 char 数组，将其包装在 Buffer 中，并通过 getBufferCopy() 方法将该 Buffer 暴露给不可信代码。

```java
final class Wrap {
    private char[] dataArray;

    public Wrap() {
        dataArray = new char[10];
        // Initialize
    }

    public CharBuffer getBufferCopy() {
        return CharBuffer.wrap(dataArray);
    }
}
```

### 符合规范的解决方案（asReadOnlyBuffer()）

此符合规范的解决方案以只读 CharBuffer 的形式返回 char 数组的只读视图。CharBuffer 的标准库实现保证，尝试修改只读 CharBuffer 的元素会导致 java.nio.ReadOnlyBufferException。

```java
final class Wrap {
    private char[] dataArray;

    public Wrap() {
        dataArray = new char[10];
        // Initialize
    }

    public CharBuffer getBufferCopy() {
        return CharBuffer.wrap(dataArray).asReadOnlyBuffer();
    }
}
```

### 符合规范的解决方案（副本）

此符合规范的解决方案分配一个新的 CharBuffer，并在返回副本之前显式地将 char 数组的内容复制到其中。因此，恶意调用者可以修改数组的副本，但无法修改原始数组。

```java
final class Wrap {
    private char[] dataArray;
    public Wrap() {
```



```
dataArray = new char[10];
// Initialize
}

public CharBuffer getBufferCopy() {
CharBuffer cb = CharBuffer.allocate(dataArray.length);
cb.put(dataArray);
return cb;
}
}
```

## 不符合规范的代码示例 (duplicate())

此不符合规范的代码示例调用 `duplicate()` 方法来创建并返回 `CharBuffer` 的副本。如 `duplicate()` 方法的契约所述，返回的缓冲区与原始缓冲区共享同一个数组。因此，如果调用方修改了底层数组的元素，这些修改也会影响原始缓冲区。

```
final class Dup {
CharBuffer cb;
public Dup() {
cb = CharBuffer.allocate(10);
} // Initialize

public CharBuffer getBufferCopy() {
return cb.duplicate();
}
}
```

## 符合规范的解决方案 (asReadOnlyBuffer())

此符合规范的解决方案向不可信代码暴露 `CharBuffer` 的只读视图。

```
final class Dup {
CharBuffer cb;
public Dup() {
cb = CharBuffer.allocate(10);
}
// Initialize
public CharBuffer getBufferCopy() {
    return cb.asReadOnlyBuffer();
}
}
```

## 风险评估

使用 `wrap()` 或 `duplicate()` 方法创建的缓冲区若被暴露，可能允许不可信的调用方修改原始数据的内容。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO05-J | 中等 | 可能 | 低 | P18 | L1 |

自动检测 对此漏洞进行可靠的自动检测不可行。启发式方法可能有用。

## 参考文献

- [API 2006] 类 CharBuffer
- [Hitchens 2002] 2.3 复制缓冲区

### FIO06-J. 不要在单个 InputStream 上创建多个缓冲包装器

Java 输入类（如 `Scanner` 和 `BufferedInputStream`）通过缓冲底层输入流来实现快速、非阻塞 I/O。程序可以在 `InputStream` 上创建多个包装器。然而，围绕单个输入流使用多个包装器的程序，其行为可能取决于包装器是否允许前瞻，从而表现出不可预测性。攻击者可以利用这种行为差异，例如重定向 `System.in`（来自文件）或使用 `System.setIn()` 方法重定向 `System.in`。一般来说，任何支持非阻塞缓冲 I/O 的输入流都易受这种误用的影响。

输入流不得拥有多个缓冲包装器。相反，每个输入流应创建并仅使用一个包装器，可以将其作为参数传递给需要它的方法，或将其声明为类变量。

## 不符合规范的代码示例

此不符合规范的代码示例在 `System.in` 上创建了多个 `BufferedInputStream` 包装器，尽管只有一个 `BufferedInputStream` 的声明。`getChar()` 方法在每次调用时都会创建一个新的 `BufferedInputStream`。在一次调用期间从底层流读取并放入缓冲区的数据，无法放回底层流以供第二次调用访问。因此，`getChar()` 某次执行结束时缓冲区中剩余的数据将丢失。虽然此不符合规范的代码示例使用的是 `BufferedInputStream`，但任何缓冲包装器都是不安全的；例如，使用 `Scanner` 时也可利用此条件进行攻击。

```
public final class Inputlibrary {
    public static char getChar() throws EOFException, IOException {
        // wrapper
        BufferedInputStream in = new BufferedInputStream(System.in);
        int input = in.read();
        if (input == -1) {
            throw new EOFException();
        }
        // Down casting is permitted because InputStream
        // guarantees read() in range
        // 0..255 if it is not -1
        return (char) input;
    }

    public static void main(String[] args) {
        try {
            // Either redirect input from the console or use
            // System.setIn(new FileInputStream("input.dat"));
            System.out.print("Enter first initial: ");
            char first = getChar();
            System.out.println("Your first initial is " + first);
            System.out.print("Enter last initial: ");
            char last = getChar();
            System.out.println("Your last initial is " + last);
        } catch (EOFException e) {
            System.err.println("ERROR");
            // Forward to handler
        } catch (IOException e) {
            System.err.println("ERROR");
            // Forward to handler
        }
    }
}
```

## 实现细节 (POSIX)

在 Java 1.6.0 下编译并从命令行运行时，该程序能成功读取两个字符并将其打印出来。但是，当将文件重定向到标准输入时，程序会抛出 `EOFException`，因为第二次调用 `getChar()` 在遇到流结束时发现没有可读取的字符。

乍看之下，似乎可以使用 `BufferedInputStream` 的 `mark()` 和 `reset()` 方法来替换已读取的字节。然而，这些方法通过操作 `BufferedInputStream` 的内部缓冲区（而非直接操作底层流）来提供前瞻功能。由于示例代码在每次调用 `getChar()` 时都会创建一个新的 `BufferedInputStream`，因此之前的 `BufferedInputStream` 的内部缓冲区会丢失。

## 符合规范的解决方案 (类变量)

在 `System.in` 上创建并仅使用一个 `BufferedInputStream`。此符合规范的解决方案通过将其声明为类变量，确保所有方法都可以访问该 `BufferedInputStream`。

```
public final class Inputlibrary {
    private static BufferedInputStream in =
            new BufferedInputStream(System.in);

    public static char getChar() throws EOFException, IOException {
        int input = in.read();
        if (input == -1) {
            throw new EOFException();
        }

        in.skip(1); // This statement is to advance to the next line
        // The noncompliant code example deceptively
        // appeared to work without it (in some cases)
        return (char) input;
    }

    public static void main(String[] args) {
        try {
            System.out.print("Enter first initial: ");
            char first = getChar();
            System.out.println("Your first initial is " + first);
            System.out.print("Enter last initial: ");
            char last = getChar();
            System.out.println("Your last initial is " + last);
        } catch (EOFException e) {
            System.err.println("ERROR");
            // Forward to handler
        } catch (IOException e) {
            System.err.println("ERROR");
            // Forward to handler
        }
    }
}
```

## 实现细节 (POSIX)

在 Java 1.6.0 下编译并从命令行运行时，该程序能成功读取两个字符并将其打印出来。与不符合规范的代码示例不同，当将文件重定向到标准输入运行时，该程序也能产生正确的输出。

## 符合规范的解决方案 (可访问的类变量)

此符合规范的解决方案同时使用 `System.in` 和 `InputLibrary` 类，后者在 `System.in` 周围创建了一个缓冲包装器。由于 `InputLibrary` 类和程序的其余部分必须共享一个缓冲包装器，因此 `InputLibrary` 类必须导出对该包装器的引用。`InputLibrary` 类外部的代码必须使用导出的包装器，而不是在 `System.in` 周围创建并使用其自己的额外缓冲包装器。

```
public final class Inputlibrary {
    private static BufferedInputStream in =
        new BufferedInputStream(System.in);

    static BufferedInputStream getBufferedWrapper() {
        return in;
    }
}

// ...other methods
}

// Some code that requires user input from System.in
class AppCode {
    private static BufferedInputStream in;

    AppCode() {
        in = Inputlibrary.getBufferedWrapper();
    }

    // ...other methods
}
```

请注意，默认情况下从流读取不是线程安全的操作；因此，此符合规范的解决方案在多线程环境中可能不适用。在这种情况下，需要显式同步。

## 风险评估

在 `InputStream` 周围创建多个缓冲包装器，在重定向 `InputStream` 时可能导致程序行为出乎意料。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO06-J | 低 | 不太可能 | 中等 | P2 | L3 |

自动检测 在一般情况下，对此漏洞进行可靠的自动检测不可行。启发式方法可能有用。

## 参考文献

- [API 2006] 方法 read
- [API 2006] 类 BufferedInputStream

### FIO07-J. 不要让外部进程在输入和输出流上阻塞

`java.lang.Runtime` 类的 `exec()` 方法及相关的 `ProcessBuilder.start()` 方法可用于调用外部程序。在运行期间，这些程序由 `java.lang.Process` 对象表示。该进程包含一个输入流、一个输出流和一个错误流。由于 `Process` 对象允许 Java 程序与其外部进程通信，因此该进程的输入流是一个 `OutputStream` 对象，可通过 `Process.getOutputStream()` 方法访问。同样，该进程的输出流和错误流均由 `InputStream` 对象表示，可通过 `Process.getInputStream()` 和 `Process.getErrorStream()` 方法访问。

这些进程可能需要向其输入流发送输入，并且也可能在其输出流、错误流或两者上产生输出。对这些外部进程处理不当可能导致意外异常、DoS 和其他安全问题。

尝试在空输入流上读取输入的进程将阻塞，直到提供输入为止。因此，在调用此类进程时必须提供输入。

外部进程的输出可能会耗尽为其输出流或错误流预留的可用缓冲区。发生这种情况时，Java 程序也可能阻塞外部进程，从而阻止 Java 程序和外部进程的任何前进进展。请注意，许多平台限制了输出流可用的缓冲区大小。因此，在调用外部进程时，如果该进程向其输出流发送任何数据，输出


流必须被清空。同样，如果进程向其错误流发送任何数据，错误流也必须被清空。

### 不合规代码示例 (exitValue())

此不合规代码示例使用外部命令 notemaker 调用一个假设的跨平台记事本应用程序。notemaker 应用程序不读取其输入流，但将输出发送到其输出流和错误流。

此不合规代码示例使用 exec() 方法调用 notemaker，该方法返回一个 Process 对象。exitValue() 方法返回已终止进程的退出值，但在活动进程上调用时会抛出 IllegalThreadStateException。由于此不合规示例程序未等待 notemaker 进程终止，对 exitValue() 的调用可能会抛出 IllegalThreadStateException。

```java
public class Exec {
  public static void main(String args[]) throws IOException {
    Runtime rt = Runtime.getRuntime();
    Process proc = rt.exec("notemaker");
    int exitVal = proc.exitValue();
  }
}
```

### 不合规代码示例 (waitFor())

在此不合规代码示例中，waitFor() 方法会阻塞调用线程，直到 notemaker 进程终止。这防止了前一个示例中的 IllegalThreadStateException。但是，示例程序在终止前可能会经历任意延迟。notemaker 进程的输出可能会耗尽输出流或错误流的可用缓冲区，因为在等待进程完成期间不会读取任何流。如果任一缓冲区变满，它还可以阻塞 notemaker 进程，从而阻止 notemaker 进程和 Java 程序的所有进展。

```java
public class Exec {
  public static void main(String args[])
      throws IOException, InterruptedException {
    Runtime rt = Runtime.getRuntime();
    Process proc = rt.exec("notemaker");
    int exitVal = proc.waitFor();
  }
}
```

### 不合规代码示例 (进程输出流)

此不合规代码示例正确地清空了进程的输出流，从而防止输出流缓冲区变满并阻塞。但是，它忽略了进程的错误流，该流也可能填满并导致进程阻塞。

```
public class Exec {
public static void main(String args[])
throws IOException, InterruptedException {
Runtime rt = Runtime.getRuntime();
Process proc = rt.exec("notemaker");
InputStream is = proc.getInputStream();
int c;
while ((c = is.read()) != -1) {
System.out.print((char) c);
}
int exitVal = proc.waitFor();
}
}
```

### 合规解决方案 (redirectErrorStream())

此合规解决方案将进程的错误流重定向到其输出流。因此，程序可以清空单个输出流，而无需担心阻塞。

```
public class Exec {
public static void main(String args[])
throws IOException, InterruptedException {
ProcessBuilder pb = new ProcessBuilder("notemaker");
pb = pb.redirectErrorStream(true);
Process proc = pb.start();
InputStream is = proc.getInputStream();
int c;
while ((c = is.read()) != -1) {
System.out.print((char) c);
}
int exitVal = proc.waitFor();
}
}
```

### 合规解决方案 (进程输出流和错误流)

此合规解决方案生成两个线程来消耗进程的输出流和错误流。因此，进程无法在这些流上无限期阻塞。

当单独处理输出流和错误流时，必须独立地清空它们。未能这样做可能导致程序无限期阻塞。

```java
class StreamGobbler extends Thread {
InputStream is;
PrintStream os;

StreamGobbler(InputStream is, PrintStream os) {
this.is = is;
this.os = os;
}

public void run() {
try {
int c;
while ((c = is.read()) != -1)
os.print((char) c);
} catch (IOException x) {
// handle error
}
}
}

public class Exec {
public static void main(String[] args)
throws IOException, InterruptedException {
Runtime rt = Runtime.getRuntime();
Process proc = rt.exec("notemaker");

// Any error message?
StreamGobbler errorGobbler =
new StreamGobbler(proc.getErrorStream(), System.err);

// Any output?
StreamGobbler outputGobbler =
new StreamGobbler(proc.getInputStream(), System.out);

errorGobbler.start();
outputGobbler.start();

// Any error?
int exitVal = proc.waitFor();
errorGobbler.join(); // Handle condition where the
outputGobbler.join(); // process ends before the threads finish
}
}
```

### 例外

FIO07-EX0：向永不从其输入流读取输入的进程提供输入失败是无害的，甚至可能有益。未能清空永不向其输出流或错误流发送输出的进程的输出流或错误流同样无害，甚至可能有益。因此，程序可以忽略保证不会使用这些流的进程的输入、输出或错误流。

### 风险评估

未能正确管理外部进程的 I/O 流可能导致运行时异常和 DoS 漏洞。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FIO07-J | 低 | 可能 | 中等 | P4 | L3 |

- 相关漏洞 GROOVY-3275

### 参考文献

- [API 2006] 方法 exec()
- [Daconta 2000]
- [Daconta 2003] 陷阱 1

### FIO08-J. 使用 int 捕获读取字符或字节的方法的返回值

抽象的 InputStream.read() 方法从输入源读取一个字节，并将其值作为 int 返回，范围为 0 到 255。仅当已到达输入流末尾时，它才会返回 –1。类似的 Reader.read() 方法读取一个字符，并将其值作为 int 返回，范围为 0 到 65,535。它也仅当已到达流末尾时才返回 –1。这两个方法旨在由子类重写。

这些方法常用于从流中读取字节或字符。不幸的是，许多程序员在检查是否已到达流末尾（由返回值 –1 指示）之前，就过早地将返回的 int 转换回 byte 或 char。程序必须在将返回值缩小为 byte 或 char 之前检查流末尾（例如，–1）。

此规则适用于任何提供 read() 方法实现的 InputStream 或 Reader 子类。此规则是规则 NUM12-J 的特定实例。

### 不合规代码示例 (byte)

此不合规代码示例将 read() 方法返回的值直接强制转换为 byte 类型，然后将其与 –1 进行比较，试图检测流末尾。此转换导致 c 的值为 0xFFFF（例如，Character.MAX_VALUE），而不是 –1。因此，流末尾的测试永远不会评估为 true（因为 char 类型是无符号的，c 的值被 0 扩展为 0x0000FFFF）。

```
FileInputStream in;
// initialize stream
byte data;
while ((data = (byte) in.read()) != -1) {
    // ...
}
```

当此不合规代码示例中的 read() 方法返回字节值 0xFF 时，返回的字节值与用于指示流末尾的 –1 值无法区分，因为在与 –1 比较之前，字节值会被提升并符号扩展为 int。

### 合规解决方案 (byte)

使用 int 类型的变量来捕获字节输入方法的返回值。当 read() 返回的值不是 –1 时，可以安全地将其强制转换为 byte 类型。当 read() 返回 0xFF 时，比较将 0x000000FF 与 0xFFFFFFFF 进行测试并失败。

```
FileInputStream in;
// initialize stream
int inbuff;
byte data;
while ((inbuff = in.read()) != -1) {
    data = (byte) inbuff;
    // ...
}
```

### 不合规代码示例 (char)

此不合规代码示例将 read() 方法返回的 int 类型值直接强制转换为 char 类型，然后将其与 –1 进行比较，试图检测流末尾。此转换导致 c 的值为 0xFFFF（即 Character.MAX_VALUE），而不是 –1。因此，流末尾的测试永远不会评估为 true。




FileReader in;
// initialize stream
char c;
while ((c = (char) in.read()) != -1) {
// ...
}

### 符合方案 (char)

使用 int 类型的变量来捕获字符输入方法的返回值。当 read() 返回的值不是 -1 时，可以安全地将其强制转换为 char 类型。

```
FileReader in;
// initialize stream
int inbuff;
char data;
while ((inbuff = in.read()) != -1) {
data = (char) inbuff;
// ...
}
```

### 风险评估

历史上，使用窄类型来捕获字节输入方法的返回值导致了重大漏洞，包括命令注入攻击；请参见 CA-1996-22 公告。¹ 因此，此错误的严重性为高。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FIO08-J | 高 | 可能 | 中等 | P1 | L1 |

自动检测 某些静态分析工具可以检测此规则的违反情况。

### 相关指南

- CERT C 安全编码标准 FIO34-C. 使用 int 来捕获字符 IO 函数的返回值
- CERT C++ 安全编码标准 FIO34-CPP. 使用 int 来捕获字符 IO 函数的返回值

1. http://www.cert.org/advisories/CA-1996-22.html

### 参考书目

- [API 2006] 类 InputStream
- [JLS 2005] §4.2 原始类型和值
- [Pugh 2008] 等待结束

### FIO09-J. 不要依赖 write() 方法输出 0 到 255 范围之外的整数

write() 方法定义于 java.io.OutputStream 类，接受一个 int 类型的参数，其值必须在 0 到 255 范围内。由于 int 类型的值可能超出此范围，未进行范围检查可能导致参数的高位被截断。

write() 方法的一般契约规定，它向输出流写入一个字节。要写入的字节构成传递给 write() 方法的参数 b 的八个低位；b 的 24 个高位被忽略（有关更多信息，请参见 [API 2006] java.io.OutputStream.write()）。

### 不符合规范的代码示例

此不符合规范的代码示例接受用户输入的值而不进行验证。任何不在 0 到 255 范围内的值都会被截断。例如，在基于 ASCII 的系统上，write(303) 打印 /，因为使用了 303 的低 8 位，而忽略了 24 个高位（303 % 256 = 47，即 / 的 ASCII 码）。也就是说，结果是输入除以 256 的余数。

```
class ConsoleWrite {
  public static void main(String[] args) {
    // Any input value > 255 will result in unexpected output
    System.out.write(Integer.valueOf(args[0]));
    System.out.flush();
  }
}
```

### 符合方案（范围检查输入）

此符合规范的方案仅在输入整数在适当范围内时才打印相应的字符。如果输入超出 int 可表示的范围，Integer.valueOf() 方法会抛出 NumberFormatException。如果输入可以由 int 表示但超出 write() 所需的范围，此代码会抛出 ArithmeticException。

```
class FileWrite {
  public static void main(String[] args)
    throws NumberFormatException, IOException {
  // Perform range checking
  int value = Integer.valueOf(args[0]);
  if (value < 0 || value > 255) {
    throw new ArithmeticException("Value is out of range");
  }
  System.out.write(value);
  System.out.flush();
  }
}
```

### 符合方案（writeInt()）

此符合规范的方案使用 DataOutputStream 类的 writeInt() 方法，可以输出可表示为 int 的整个值范围。

```
class FileWrite {
  public static void main(String[] args)
    throws NumberFormatException, IOException {
  DataOutputStream dos = new DataOutputStream(System.out);
  dos.writeInt(Integer.valueOf(args[0].toString()));
  System.out.flush();
  }
}
```

### 风险评估

使用 write() 方法输出 0 到 255 范围之外的整数会导致截断。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO09-J | 低 | 不太可能 | 中等 | P2 | L3 |

自动检测 对 write() 方法的所有使用进行自动检测非常简单。准确判断截断行为是否正确在一般情况下是不可行的。启发式检查可能有用。

### 相关指南

MITRE CWE CWE-252. 未检查的返回值

### 参考书目

[API 2006] 方法 write()

[Harold 1999]

### FIO10-J. 使用 read() 填充数组时，确保数组被填满

InputStream 和 Reader 类及其子类的 read 方法的契约在填充字节或字符数组方面比较复杂。根据 InputStream 类的 Java API [API 2006]，read(byte[] b, int off, int len) 方法提供以下行为：

此方法的默认实现会阻塞，直到读取了请求的输入数据量 len、检测到文件末尾或抛出异常。鼓励子类提供此方法的更高效实现。

但是，read(byte[] b) 方法：

从输入流读取若干字节并将其存储到缓冲区数组 b 中。实际读取的字节数作为整数返回。读取的字节数最多等于 b 的长度。

read() 方法一旦找到可用的输入数据就会返回。因此，这些方法可能在数组填满之前停止读取数据，因为可用数据可能不足以填充数组。

忽略 read() 方法返回的结果违反了 EXP00-J 规则。即使考虑了返回值，也可能出现安全问题，因为 read() 方法的默认行为不保证填满整个缓冲区数组。因此，使用 read() 填充数组时，程序必须检查 read() 的返回值，并且必须处理数组仅部分填充的情况。在这种情况下，程序可以尝试填充数组的其余部分，或仅使用已填充的数组子集，或抛出异常。

此规则仅适用于接受数组参数的 read() 方法。要读取单个字节，请使用不接受参数并返回 int 的 InputStream.read() 方法。要读取单个字符，请使用不接受参数并将读取的字符作为 int 返回的 Reader.read() 方法。

### 不符合规范的代码示例 (read())

此不符合规范的代码示例尝试从 InputStream 读取 1024 个采用 UTF-8 编码的字节并将其作为 String 返回。它明确指定用于构建字符串的字符编码，符合 IDS13-J 规则。

```
public static String readBytes(InputStream in) throws IOException {
    byte[] data = new byte[1024];
    if ((in.read(data)) == -1) {
        throw new EOFException();
    }
    return new String(data, "UTF-8");
}
```

程序员对 read() 方法一般契约的误解可能导致无法完整读取预期数据。数据可能小于 1024 字节，并且输入流中可能还有其他数据可用。

### 符合方案（多次调用 read()）

此符合规范的方案将所有所需字节读入缓冲区，考虑已读取的字节总数并调整剩余字节的偏移量，从而确保完整读取所需数据。它还通过推迟构建结果字符串直到数据完全读取，避免将多字节编码字符拆分到不同缓冲区中。（有关更多信息，请参见 IDS10-J 规则。）

```
public static String readBytes(InputStream in) throws IOException {
    int offset = 0;
    int bytesRead = 0;
    byte[] data = new byte[1024];
    while ((bytesRead = in.read(data, offset, data.length - offset))
        != -1) {
        offset += bytesRead;
        if (offset >= data.length) {
            break;
        }
    }
    String str = new String(data, "UTF-8");
    return str;
}
```





## 符合规范的解决方案 (readFully())

DataInputStream 类的无参数和单参数 readFully() 方法保证要么读取所有请求的数据，要么抛出异常。如果在读取所需字节数之前检测到输入结束，这些方法会抛出 EOFException；如果发生其他 I/O 错误，则抛出 IOException。

```
public static String readBytes(FileInputStream fis)
        throws IOException {
    byte[] data = new byte[1024];
    DataInputStream dis = new DataInputStream(fis);
    dis.readFully(data);
    String str = new String(data, "UTF-8");
    return str;
}
```

## 风险评估

read() 方法的使用不当可能导致读取错误数量的字节，或字符序列被错误地解释。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| FIO10-J | 低 | 不太可能 | 中等 | P2 | L3 |

## 相关指南

- MITRE CWE CWE-135. 多字节字符串长度计算错误

## 参考文献

- [API 2006] 类 InputStream, DataInputStream
- [Chess 2007] 8.1, 使用返回代码处理错误
- [Harold 1999] 第 7 章，数据流，读取字节数组
- [Phillips 2005]

### FIO11-J. 不要尝试将原始二进制数据读取为字符数据

在 Java 中，字节数组常用于传输原始二进制数据以及字符编码数据。尝试将原始二进制数据当作字符编码数据读取通常会失败，因为某些字节超出了默认或指定的编码方案，因此无法表示有效字符。例如，将包含不可表示字节的加密密钥转换为字符编码数据以进行传输可能会导致错误。

## 不符合规范的代码示例

这个不符合规范的代码示例试图将表示 BigInteger 的字节数组转换为 String。因为某些字节不表示有效字符，生成的 String 表示会丢失信息。将 String 转换回 BigInteger 会产生不同的值。

```
BigInteger x = new BigInteger("530500452766");
// convert x to a String
byte[] byteArray = x.toByteArray();
String s = new String(byteArray);
// convert s back to a BigInteger
byteArray = s.getBytes();
x = new BigInteger(byteArray);
```

当此程序在默认字符编码为 US-ASCII 的 Linux 平台上运行时，字符串 s 的值变成了 (?)??，因为某些字符不可打印。转换回 BigInteger 时，x 的值变成了 14983005837010134046858109。

## 符合规范的解决方案

这个符合规范的解决方案首先生成 BigInteger 对象的 String 表示，然后将 String 对象转换为字节数组。输入时此过程是相反的。因为 String 对象中的文本表示是由 BigInteger 类生成的，所以它包含有效字符。

```
BigInteger x = new BigInteger("530500452766");
String s = x.toString(); // valid character data
try {
  byte[] byteArray = s.getBytes("UTF-8");
  // ns prints "530500452766"
  String ns = new String(byteArray, "UTF-8");
  // construct the original BigInteger
  BigInteger x1 = new BigInteger(ns);
} catch (UnsupportedEncodingException ex) {
  // handle error
}
```

不要尝试将 String 对象转换为字节数组以获取原始 BigInteger。字符编码数据可能会产生一个字节数组，当转换为 BigInteger 时，会产生完全不同的值。

## 异常

FIO11-EX0: 预期为有效字符串的二进制数据可以被读取并转换为字符串。如何安全地执行此操作在规则 IDS13-J 中有说明。另请参见规则 IDS10-J。

## 风险评估

尝试将包含二进制数据的字节数组当作字符数据读取可能会产生错误的结果。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FIO11-J | 低 | 不太可能 | 中等 | P2 | L3 |

## 参考文献

- [API 2006] 类 String

### FIO12-J. 提供读写小端序数据的方法

在 Java 中，数据以大端序格式（也称为网络字节序）存储。也就是说，所有数据都按从最高有效位到最低有效位的顺序依次表示。JDK 1.4 之前的 JDK 版本需要定义自定义方法来管理字节顺序反转，以保持与小端序系统的兼容性。在包含大端序和小端序机器的网络环境中交换数据，或使用 JNI 与其他语言协作时，正确处理与字节顺序相关的问题至关重要。未能处理字节顺序问题可能导致程序出现意外行为。

## 不符合规范的代码示例

类 java.io.DataInputStream 和类 java.io.DataOutputStream 定义的读取方法（readByte()、readShort()、readInt()、readLong()、readFloat() 和 readDouble()）以及相应的写入方法仅针对大端序数据操作。在与 C 或 C++ 等传统语言协作时使用这些方法是不安全的，因为这些语言不提供任何关于字节序的保证。这个不符合规范的代码示例展示了这种差异。

```
try {
    DataInputStream dis = null;
    try {
        dis = new DataInputStream(new FileInputStream("data"));
// Little-endian data might be read as big-endian
int serialNumber = dis.readInt();
} catch (IOException x) {
// handle error
}
finally {
if (dis != null) {
try {
dis.close();
} catch (IOException e) {
// handle error
}
}
}
}
```

## 符合规范的解决方案 (ByteBuffer)

这个符合规范的解决方案使用类 ByteBuffer 提供的方法（参见 [API 2006] ByteBuffer）从原始输入值中正确提取 int。它使用 ByteBuffer 包装输入字节数组，将字节顺序设置为小端序，并提取 int。结果存储在整数 serialNumber 中。类 ByteBuffer 为其他数值类型提供类似的 get 和 put 方法。

```
try {
DataInputStream dis = null;
try {
dis = new DataInputStream(new FileInputStream("data"));
byte[] buffer = new byte[4];
int bytesRead = dis.read(buffer); // Bytes are read into buffer
if (bytesRead != 4) {
throw new IOException("Unexpected End of Stream");
}
}
finally {
if (dis != null) {
try {
dis.close();
} catch (IOException x) {
// handle error
}
}
}
} catch (IOException x) {
// handle error
}
```

## 符合规范的解决方案 (定义特殊用途方法)

另一种符合规范的解决方案是定义读取和写入方法，在从文件读取或写入文件时支持必要的字节交换。在此示例中，readLittleEndianInteger() 方法将四个字节读入字节缓冲区，然后按正确顺序将整数拼接起来。writeLittleEndianInteger() 方法通过反复强制转换整数来获取字节，以便在连续右移时提取最低有效字节。可以通过定义大小为 8 的字节缓冲区来处理长整型值。

```
// Read method
public static int readLittleEndianInteger(InputStream ips)
    throws IOException {
  byte[] buffer = new byte[4];
  int check = ips.read(buffer);

  if (check != 4) {
    throw new IOException("Unexpected End of Stream");
  }

  int result = (buffer[3] << 24) | (buffer[2] << 16) |
               (buffer[1] << 8) | buffer[0];
  return result;
}

// Write method
public static void writeLittleEndianInteger(int i, OutputStream ops)
    throws IOException {
  byte[] buffer = new byte[4];
  buffer[0] = (byte) i;
  buffer[1] = (byte) (i >> 8);
  buffer[2] = (byte) (i >> 16);
  buffer[3] = (byte) (i >> 24);
  ops.write(buffer);
}
```

## 符合规范的解决方案 (reverseBytes())

针对 JDK 1.5+ 进行编程时，使用类 Character、Short、Integer 和 Long 中定义的 reverseBytes() 方法来反转整数值的字节顺序。请注意，类 Float 和 Double 没有此类方法。

```
public static int reverse(int i) {
  return Integer.reverseBytes(i);
}
```





## 风险评估

读取和写入数据时不考虑字节序，可能导致对数据大小和符号的误解。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FIO12-J | 低 | 不太可能 | 低 | P3 | L3 |

## 自动检测

自动检测在一般情况下不可行。

## 相关指南

MITRE CWE
CWE-198. 使用不正确的字节序

## 参考文献

- [API 2006] Class ByteBuffer：方法 wrap 和 order。Class Integer：方法 reverseBytes
- [Cohen 1981] 关于圣战与和平的恳求
- [Harold 1997] 第 2 章，原始数据类型，跨平台问题

### FIO13-J. 不要在信任边界之外记录敏感信息

日志记录对于调试、事件响应和收集取证证据至关重要。尽管如此，记录敏感数据会引发许多问题，包括利益相关者的隐私、法律对个人信息收集的限制，以及内部人员导致数据泄露的潜在风险。敏感信息包括但不限于 IP 地址、用户名和密码、电子邮件地址、信用卡号码，以及任何可个人身份识别的信息，例如社会安全号码。许多国家禁止或限制收集个人数据；其他国家仅在数据以匿名形式保存时才允许保留个人数据。因此，日志不得包含敏感数据，尤其是在法律禁止的情况下。

不幸的是，违反此规则的情况很常见。例如，在 0.8.1 版本之前，LineControl Java 客户端记录了敏感信息，包括本地用户密码，如 CVE-2005-2990 所记录。

java.util.logging 类为 JDK 1.4 及更高版本提供了基本的日志记录框架。存在其他日志记录框架，但无论选择哪种特定的日志记录框架，基本原则都适用。

2. http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2005-2990

程序通常支持不同级别的保护。某些信息（例如访问时间）可以安全地记录。某些信息可以记录，但日志文件必须限制特定管理员以外的所有人访问。其他信息（例如信用卡号码）只能以加密形式包含在日志中。某些信息（例如密码）根本不应该记录。

对于以下代码示例，日志位于所记录信息的信任边界之外。此外，正常日志消息应包含日期、时间、源事件等其他参数。出于简洁性，此信息已从以下代码示例中省略。

### 不符合规范的代码示例

在此不符合规范的代码示例中，服务器在发生安全异常时记录远程客户端的 IP 地址。这些数据可能被滥用，例如，用于构建用户浏览习惯的档案。此类日志记录可能违反许多国家的法律限制。

当日志无法包含 IP 地址时，它不应包含任何关于 SecurityException 的信息，因为这可能会泄露 IP 地址。当异常包含敏感信息时，自定义 MyExceptionReporter 类应在将控制权返回给 catch 块中的下一条语句之前提取或清除它（请参阅规则 ERR00-J）。

```
public void logRemoteIPAddress(String name) {
    Logger logger = Logger.getLogger("com.organization.Log");
    InetAddress machine = null;
    try {
        machine = InetAddress.getByName(name);
    } catch (UnknownHostException e) {
        Exception e = MyExceptionReporter.handle(e);
    } catch (SecurityException e) {
        Exception e = MyExceptionReporter.handle(e);
        logger.severe(name + " : " + machine.getHostAddress() + " : " +
                e.toString());
    }
}
```

### 符合规范的解决方案

此符合规范的解决方案不记录安全异常，除了 MyExceptionReporter 隐式执行的日志记录之外。

```
// ...
catch (SecurityException e) {
    Exception e = MyExceptionReporter.handle(e);
}
```

### 不符合规范的代码示例

出于安全原因，带有敏感信息的日志消息不应打印到控制台显示（敏感信息的一个可能示例是乘客年龄）。java.util.logging.Logger 类支持不同的日志级别，可用于对此类信息进行分类。这些级别为 FINEST、FINER、FINE、CONFIG、INFO、WARNING 和 SEVERE。默认情况下，INFO、WARNING 和 SEVERE 级别将消息打印到控制台，最终用户和系统管理员可以访问控制台。

如果我们假设乘客年龄可以出现在当前系统的日志文件中，但不能出现在控制台显示上，则此代码示例不符合规范。

```
logger.info("Age: " + passengerAge);
```

### 符合规范的解决方案

此符合规范的解决方案在 FINEST 级别记录乘客年龄，以防止此信息在控制台上显示。如前所述，我们假设年龄可能出现在系统日志文件中，但不会出现在控制台上。

```
// make sure that all handlers only print
// log messages rated INFO or higher
Handler handlers[] = logger.getHandlers();
for (int i = 0; i < handlers.length; i++) {
    handlers[i].setLevel(Level.INFO);
}
// ...
logger.finest("Age: " + passengerAge);
```

## 风险评估

记录敏感信息可能违反系统安全策略，并且当日志级别不正确或日志文件不安全时，可能违反用户隐私。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FIO13-J | 中等 | 可能 | 高 | P4 | L3 |

## 相关指南

- MITRE CWE
- CWE-532. 通过日志文件泄露信息
- CWE-533. 通过服务器日志文件泄露信息
- CWE-359. 隐私违规
- CWE-542. 通过清理日志文件泄露信息

## 参考文献

- [API 2006] Class java.util.logging.Logger
- [Chess 2007] 11.1，隐私与法规：处理私人信息
- [CVE 2011] CVE-2005-2990
- [Sun 2006] Java 日志记录概述

### FIO14-J. 在程序终止时执行适当的清理

当检测到某些类型的错误时，例如不可恢复的逻辑错误，与其冒着在不确定状态下继续执行导致数据损坏的风险，不如采取适当的策略：让系统快速关闭，以便操作员可以在确定状态下重新启动它。

> 第 6.46 节，“终止策略 [REU]”，出自 [ISO/IEC TR 24772-2010]：
>
> 检测到故障时，系统可以以多种方式做出反应。最快速且最明显的方式是硬故障，也称为快速失败或停止故障。对检测到的故障的反应是立即停止系统。或者，对检测到的故障的反应可能是软故障。系统将在存在故障的情况下继续运行，但系统性能会下降。用于高可用性环境（如电话交换中心、电子商务或其他“始终可用”应用程序）的系统可能会采用软故障方法。在软故障方法中实际执行的操作可能因系统是用于安全关键或安全关键目的而异。对于故障安全系统（如飞行控制器、交通信号灯或医疗监控系统），不会努力满足正常操作要求，而是限制故障造成的损害或危险。对于安全故障系统（如密码学系统），在检测到故障时将保持最大安全性，可能通过拒绝服务。

还有：

系统中故障的反应可能取决于故障源部分的关键性。当程序由多个任务组成时，每个任务可能是关键的，也可能不是。如果任务是关键的，它可能可以由程序的其余部分重新启动，也可能不可以。理想情况下，检测到自身故障的任务应该能够停止并保留其资源供程序其余部分使用，停止并清理其资源，或停止整个程序。任务终止的延迟以及任务是否可以忽略终止信号应明确指定。对故障的反应不一致可能是潜在的漏洞。





Java 为程序终止提供了两种选项：Runtime.exit()（这等同于 System.exit()）和 Runtime.halt()。

## Runtime.exit()

Runtime.exit() 是退出程序的典型方式。根据 Java API [API 06]，Runtime.exit() 通过启动其关闭序列来终止当前运行的 Java 虚拟机。此方法不会正常返回。参数用作状态码；按照惯例，非零状态码表示异常终止。

虚拟机的关闭序列包含两个阶段。在第一阶段，所有已注册的关闭钩子（如果有）会以未指定的顺序启动，并允许并发运行直到完成。在第二阶段，如果已启用退出时终结，则会运行所有未调用的终结器。一旦执行此操作，虚拟机就会停止。

如果在虚拟机已开始其关闭序列后调用此方法，那么如果正在运行关闭钩子，此方法将无限期阻塞。如果关闭钩子已运行且已启用退出时终结，那么如果状态码非零，此方法将使用给定的状态码停止虚拟机；否则，它将无限期阻塞。

System.exit() 方法是调用此方法的常规且便捷的方式。

Runtime.addShutdownHook() 方法可用于自定义 Runtime.exit() 以在程序终止时执行其他操作。

此方法使用一个 Thread，该线程必须已初始化但未启动。当 JVM 开始关闭时，线程会启动。因为 JVM 通常有固定的关闭时间，这些线程不应长时间运行，也不应尝试用户交互。

## Runtime.halt()

Runtime.halt() 与 Runtime.exit() 类似，但不会运行关闭钩子或终结器。根据 Java API [API 06]，Runtime.halt() 强制终止当前运行的 Java 虚拟机。此方法不会正常返回。

应极其谨慎地使用此方法。与 exit 方法不同，此方法不会导致启动关闭钩子，并且如果已启用退出时终结，也不会运行未调用的终结器。如果关闭序列已启动，则此方法不会等待任何正在运行的关闭钩子或终结器完成工作。

Java 程序在退出时不会刷新未写入的缓冲数据或关闭打开的文件，因此程序必须手动执行这些操作。程序还必须执行涉及外部资源的任何其他清理操作，例如释放共享锁。

## 不符合规范的代码示例

此示例创建一个新文件，向其中输出一些文本，并使用 Runtime.exit() 突然退出。因此，文件可能会在文本实际写入之前被关闭。

```java
public class CreateFile {
    public static void main(String[] args)
        throws FileNotFoundException {
        final PrintStream out =
            new PrintStream(new BufferedOutputStream(
                new FileOutputStream("foo.txt")));
        out.println("hello");
        Runtime.getRuntime().exit(1);
    }
}
```

## 符合规范的解决方案（Close()）

此解决方案在退出前显式关闭文件。

```java
public class CreateFile {
    public static void main(String[] args)
        throws FileNotFoundException {
        final PrintStream out =
            new PrintStream(new BufferedOutputStream(
                new FileOutputStream("foo.txt")));
        try {
            out.println("hello");
        } finally {
            try {
                out.close();
            } catch (IOException x) {
                // handle error
            }
        }
        Runtime.getRuntime().exit(1);
    }
}
```

## 符合规范的解决方案（关闭钩子）

此符合规范的解决方案添加一个关闭钩子来关闭文件。该钩子由 Runtime.exit() 调用，并在 JVM 停止之前被调用。

```java
public class CreateFile {
    public static void main(String[] args)
        throws FileNotFoundException {
        final PrintStream out =
            new PrintStream(new BufferedOutputStream(
                new FileOutputStream("foo.txt")));
        Runtime.getRuntime().addShutdownHook(new Thread(new Runnable() {
            public void run() {
                out.close();
            }
        }));
        out.println("hello");
        Runtime.getRuntime().exit(1);
    }
}
```

## 不符合规范的代码示例（Runtime.halt()）

此不符合规范的代码示例调用 Runtime.halt() 而不是 Runtime.exit()。Runtime.halt() 方法在不调用任何关闭钩子的情况下停止 JVM；因此，文件未被正确写入或关闭。

```java
public class CreateFile {
    public static void main(String[] args)
        throws FileNotFoundException {
        final PrintStream out =
            new PrintStream(new BufferedOutputStream(
                new FileOutputStream("foo.txt")));
        Runtime.getRuntime().addShutdownHook(new Thread(new Runnable() {
            public void run() {
                out.close();
            }
        }));
        out.println("hello");
        Runtime.getRuntime().halt(1);
    }
}
```

## 不符合规范的代码示例（信号）

当用户强制退出程序时，例如按下 Ctrl + C 键或使用 kill 命令，JVM 会突然终止。虽然无法捕获此事件，但程序在退出前仍应执行任何强制性清理操作。此不符合规范的代码示例未能做到这一点。

```java
public class InterceptExit {
    public static void main(String[] args)
        throws FileNotFoundException {
        InputStream in = null;
        try {
            in = new FileInputStream("file");
            System.out.println("Regular code block");
            // Abrupt exit such as ctrl + c key pressed
            System.out.println("This never executes");
        }
        finally {
            if (in != null) {
                try {
                    in.close(); // this never executes either
                }
                catch (IOException x) {
                    // handle error
                }
            }
        }
    }
}
```

## 符合规范的解决方案（addShutdownHook()）

使用 java.lang.Runtime 的 addShutdownHook() 方法来协助在发生突然终止时执行清理操作。当启动突然终止时，JVM 会启动关闭钩子线程；关闭钩子与其他 JVM 线程并发运行。

根据 Java API [API 2006]，类 Runtime，方法 addShutdownHook()：

关闭钩子只是一个已初始化但未启动的线程。当虚拟机开始其关闭序列时，它会以未指定的顺序启动所有已注册的关闭钩子，并让它们并发运行。当所有钩子都完成后，如果已启用退出时终结，它将运行所有未调用的终结器。最后，虚拟机将停止。一旦关闭序列开始，只能通过调用 halt 方法来停止，该方法强制终止虚拟机。一旦关闭序列开始，就无法注册新的关闭钩子或注销先前注册的钩子。

必须采取一些预防措施，因为 JVM 在关闭期间可能处于敏感状态。关闭钩子线程应该

- 轻量且简单。
- 线程安全。
- 访问数据时持有锁，完成后释放这些锁。
- 避免依赖系统服务，因为服务本身可能正在关闭（例如，日志记录器可能从另一个钩子关闭）。

为了避免关闭操作之间的竞争条件或死锁，最好通过使用单个关闭钩子从一个线程运行一系列关闭任务 [Goetz 2006a]。此符合规范的解决方案展示了安装钩子的标准方法。

```java
public class Hook {
    public static void main(String[] args) {
        try {
            final InputStream in = new FileInputStream("file");
            Runtime.getRuntime().addShutdownHook(new Thread() {
                public void run() {
                    // Log shutdown and close all resources
                    in.close();
                }
            });
        } // ...

        // catch (IOException x) {
        // handle error
        // catch (FileNotFoundException x) {
        // handle error
        }
    }
}
```

JVM 可能因外部原因而中止，例如外部 SIGKILL 信号（POSIX）或 TerminateProcess() 调用（Windows），或由本地方法导致的内存损坏。在此类情况下，关闭钩子可能无法按预期执行，因为 JVM 无法保证它们会按预期执行。

## 风险评估

在程序终止时未能执行必要的清理操作可能会导致系统处于不一致状态。





| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| FIO14-J | 中等 | 很可能 | 中等 | P12 | L1 |

### 相关指南

- CERT C 安全编码标准 ERR04-C. 选择适当的终止策略
- CERT C++ 安全编码标准 ERR04-CPP. 选择适当的终止策略
- ISO/IEC TR 24772:2010 终止策略 [REU]
- MITRE CWE CWE-705. 控制流作用域不正确

### 参考文献

- [API 2006] 类 Runtime
- [ISO/IEC TR 24772:2010] 第 6.46 节，终止策略 [REU]

## Serialization (SER)

### 规则

| 规则 | 页码 |
| :--- | :--- |
| SER00-J. 类演进期间保持序列化兼容性 | 528 |
| SER01-J. 不得偏离序列化方法的正确签名 | 531 |
| SER02-J. 在跨越信任边界发送前先对敏感对象签名再封装 | 534 |
| SER03-J. 不要序列化未加密的敏感数据 | 541 |
| SER04-J. 不允许序列化和反序列化绕过安全管理器 | 546 |
| SER05-J. 不要序列化内部类的实例 | 549 |
| SER06-J. 在反序列化期间对私有可变组件进行防御性拷贝 | 551 |
| SER07-J. 不要为实现定义的不变量使用默认序列化形式 | 553 |
| SER08-J. 在从特权上下文反序列化之前最小化特权 | 558 |
| SER09-J. 不要从 readObject 方法调用可重写的方法 | 562 |
| SER10-J. 在序列化期间避免内存和资源泄漏 | 563 |
| SER11-J. 防止外部化对象被覆盖 | 566 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SER00-J | 低 | 可能 | 高 | P2 | L3 |
| SER01-J | 高 | 很可能 | 低 | P27 | L1 |
| SER02-J | 中等 | 可能 | 高 | P4 | L3 |
| SER03-J | 中等 | 很可能 | 高 | P6 | L2 |
| SER04-J | 高 | 可能 | 高 | P6 | L2 |
| SER05-J | 中等 | 很可能 | 中等 | P12 | L1 |
| SER06-J | 低 | 可能 | 中等 | P4 | L3 |
| SER07-J | 中等 | 可能 | 高 | P4 | L3 |
| SER08-J | 高 | 很可能 | 中等 | P18 | L1 |
| SER09-J | 低 | 可能 | 中等 | P4 | L3 |
| SER10-J | 低 | 不太可能 | 低 | P3 | L3 |
| SER11-J | 低 | 可能 | 低 | P6 | L2 |

### SER00-J. 类演进期间保持序列化兼容性

一旦某个特定类的对象被序列化，该类代码的未来重构往往会变得棘手。具体来说，现有的序列化形式（编码表示）成为对象已发布 API 的一部分，并且必须无限期地支持。从安全角度来看，这可能会带来麻烦；它不仅会促进死代码，还迫使提供商在其产品生命周期内维护兼容的代码库。

实现 `Serializable` 但未重写其功能的类被认为使用了默认序列化形式。如果类发生更改，旧版本类用户生成的字节流将与新实现不兼容。程序必须在类演进期间保持序列化兼容性。一种可接受的方法是使用自定义序列化形式，这使实现者无需在新演进版本之外维护原始序列化形式和相应的类版本。

### 不合规代码示例

此不合规代码示例实现了一个带有名为 `numOfWeapons` 的可序列化字段的 `GameWeapon` 类，并使用默认序列化形式。对类内部表示的任何更改都可能破坏现有的序列化形式。

```
class GameWeapon implements Serializable {
    int numOfWeapons = 10;

    public String toString() {
        return String.valueOf(numOfWeapons);
    }
}
```

由于此类不提供 serialVersionUID，Java 虚拟机（JVM）将使用实现定义的方法为其分配一个。如果类定义更改，serialVersionUID 也很可能会更改。因此，当版本 ID 不同时，JVM 将拒绝将对象的序列化形式与类定义关联。

### 合规解决方案 (serialVersionUID)

在此解决方案中，类具有一个显式的 serialVersionUID，其中包含特定于此类版本的唯一编号。JVM 会尽力反序列化任何具有相同类名和版本 ID 的序列化对象。

```
class GameWeapon implements Serializable {
    private static final long serialVersionUID = 24L;

    int numOfWeapons = 10;

    public String toString() {
        return String.valueOf(numOfWeapons);
    }
}
```

### 合规解决方案 (serialPersistentFields)

理想情况下，Serializable 应仅针对稳定类实现。保持原始序列化形式并允许类演进的一种方法是借助 serialPersistentFields 使用自定义序列化。static 和 transient 限定符指定哪些字段不应被序列化，而 serialPersistentFields 字段指定哪些字段应被序列化。它还使类无需在类实现中定义可序列化字段，从而将当前实现与整体逻辑解耦。新字段可以轻松添加，而不会破坏跨版本的兼容性。

```
class WeaponStore implements Serializable {
    int numOfWeapons = 10; // Total number of weapons
}

public class GameWeapon implements Serializable {
    WeaponStore ws = new WeaponStore();
    private static final ObjectStreamField[] serialPersistentFields
        = {new ObjectStreamField("ws", WeaponStore.class)};

    private void readObject(ObjectInputStream ois) throws IOException {
        try {
            ObjectInputStream.GetField gf = ois.readFields();
            this.ws = (WeaponStore) gf.get("ws", ws);
        } catch (ClassNotFoundException e) { /* Forward to handler */ }
    }

    private void writeObject(ObjectOutputStream oos) throws IOException {
        ObjectOutputStream.PutField pfs = oos.putFields();
        pfs.put("ws", ws);
        oos.writeFields();
    }

    public String toString() {
        return String.valueOf(ws);
    }
}
```

### 风险评估

未能在各版本之间提供一致的序列化机制可能会限制类的可扩展性。如果扩展了类，可能会导致兼容性问题。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SER00-J | 低 | 可能 | 高 | P2 | L3 |

自动检测 使用默认序列化形式的类的自动检测非常简单。

### 相关指南

MITRE CWE CWE-589. 调用非通用 API

### 参考文献

- [API 2006]
- [Bloch 2008] 第 74 条。审慎实现序列化
- [Harold 2006] 13.7.5，serialPersistentFields
- [Sun 2006] 序列化规范，1.5，为类定义可序列化字段，以及 1.7，访问类的可序列化字段

### SER01-J. 不得偏离序列化方法的正确签名

在对象序列化和反序列化期间需要特殊处理的类必须实现具有完全以下签名的特殊方法 [API 2006]：

```
private void writeObject(java.io.ObjectOutputStream out)
    throws IOException;
private void readObject(java.io.ObjectInputStream in)
    throws IOException, ClassNotFoundException;
private void readObjectNoData() throws ObjectStreamException;
```

请注意，这些方法对于任何可序列化类都必须声明为 private。可序列化类还可以实现 readResolve() 和 writeReplace() 方法。根据序列化规范 [Sun 2006]，readResolve() 和 writeReplace() 方法文档：

对于 Serializable 和 Externalizable 类，readResolve 方法允许类在对象返回给调用者之前替换/解析从流中读取的对象。通过实现 readResolve 方法，类可以直接控制其自身实例被反序列化时的类型和实例。

对于 Serializable 和 Externalizable 类，writeReplace 方法允许对象的类在对象写入流之前提名其自身的替换项。通过实现 writeReplace 方法，类可以直接控制其自身实例被序列化时的类型和实例。

可以为 readResolve() 和 writeReplace() 方法添加任何访问说明符。但是，如果这些方法声明为 private，扩展类无法调用或重写它们。同样，如果这些方法声明为 static，扩展类无法重写这些方法；它们只能隐藏它们。

偏离这些方法签名会生成在对象序列化或反序列化期间不会被调用的方法。此类方法，尤其是如果声明为 public，可能会被不可信代码访问。





与大多数接口不同，Serializable 不定义其要求的方法签名。接口仅允许公共字段和方法，而 readObject()、readObjectNoData() 和 writeObject() 必须声明为私有。同样，Serializable 接口不阻止 readResolve() 和 writeReplace() 方法被声明为 static、public 或 private。因此，Java 序列化机制无法让编译器识别这些方法中任何一个的不正确方法签名。

## 不合规代码示例 (readObject(), writeObject())

此不合规代码示例展示了一个带有私有构造函数的类 Ser，表明类外部的代码不应能够创建其实例。该类实现 java.io.Serializable 并定义公共 readObject() 和 writeObject() 方法。因此，不可信代码可以通过 readObject() 获取重组后的对象，并可以通过 writeObject() 向流写入。

```java
public class Ser implements Serializable {
 private final long serialVersionUID = 123456789;
 private Ser() {
 // initialize
 }
 public static void writeObject(final ObjectOutputStream stream)
 throws IOException {
 stream.defaultWriteObject();
 }
 public static void readObject(final ObjectInputStream stream)
 throws IOException, ClassNotFoundException {
 stream.defaultReadObject();
 }
}
```

同样，省略 static 关键字不足以使此示例安全；JVM 将不会检测到这两个方法，导致无法使用自定义序列化形式。

## 合规解决方案 (readObject(), writeObject())

此合规解决方案将 readObject() 和 writeObject() 方法声明为私有且非静态，从而限制写入可访问性。

```java
private void writeObject(final ObjectOutputStream stream)
 throws IOException {
 stream.defaultWriteObject();
 }
private void readObject(final ObjectInputStream stream)
 throws IOException, ClassNotFoundException {
 stream.defaultReadObject();
 }
```

降低可访问性还可防止对这两个方法的恶意重写。

## 不合规代码示例 (readResolve(), writeReplace())

此不合规代码示例将 readResolve() 和 writeReplace() 方法声明为私有。

```java
class Extendable implements Serializable {
 private Object readResolve() {
 // ...
 }

 private Object writeReplace() {
 // ...
 }
}
```

## 不合规代码示例 (readResolve(), writeReplace())

此不合规代码示例将 readResolve() 和 writeReplace() 方法声明为 static。

```java
class Extendable implements Serializable {
 protected static Object readResolve() {
 // ...
 }

 protected static Object writeReplace() {
 // ...
 }
}
```

## 合规解决方案 (readResolve(), writeReplace())

此合规解决方案将两个方法声明为 protected 并消除 static 关键字，以便子类可以继承它们。

```java
class Extendable implements Serializable {
protected Object readResolve() {
// ...
}

protected Object writeReplace() {
// ...
}
}
```

## 风险评估

偏离序列化方法的正确签名可能导致意外行为。未能限制 readObject() 和 writeObject() 方法的可访问性可能使代码易受不可信调用的影响。将 readResolve() 和 writeReplace() 方法声明为 static 或 private 可能迫使子类静默忽略它们，而将它们声明为 public 则允许不可信代码调用它们。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SER01-J | 高 | 可能 | 低 | P27 | L1 |

## 相关指南

MITRE CWE CWE-502. 不可信数据的反序列化

## 参考文献

- [API 2006] Serializable
- [Sun 2006] 序列化规范
- [Ware 2008]

## SER02-J. 先签名后封装敏感对象，再跨越信任边界发送

敏感数据必须受到保护，防止窃听和恶意篡改。经过强加密的混淆传输对象 [Steel 2005] 可以保护数据。这种方法称为对对象进行缩放。为保证对象完整性，请对封装对象应用数字签名。

封装和签名对象是在以下情况下保护数据的首选机制：

- 序列化或传输敏感数据。
- 缺少安全通信通道（例如 SSL（安全套接字层）），或对于有限事务来说成本过高。
- 敏感数据必须长时间持久化（例如，在硬盘上）。

避免使用自制加密算法；此类几乎肯定会引入不必要的漏洞。在 readObject() 和 writeObject() 方法中应用自制“加密”的应用程序是反模式的典型示例。

本规则适用于敏感信息的有意序列化。规则 SER03-J 旨在防止敏感信息的无意序列化。

## 不合规代码示例

本规则的代码示例均基于以下代码示例。

```java
class SerializableMap<K,V> implements Serializable {
    final static long serialVersionUID = -2648720192864531932L;
    private Map<K,V> map;

    public SerializableMap() {
        map = new HashMap<K,V>();
    }

    public Object getData(K key) {
        return map.get(key);
    }

    public void setData(K key, V data) {
        map.put(key, data);
    }
}

public class MapSerializer {
    public static SerializableMap<String, Integer> buildMap() {
        SerializableMap<String, Integer> map = new SerializableMap<>();
        map.setData("John Doe", new Integer(123456789));
        map.setData("Richard Roe", new Integer(246813579));
        return map;
    }

    public static void InspectMap(SerializableMap<String, Integer> map) {
        System.out.println("John Doe's number is " + map.getData("John Doe"));
        System.out.println("Richard Roe's number is " + map.getData("Richard Roe"));
    }
}
```

```java
public static void main(String[] args) {
// ...
}
```

此代码示例定义了一个可序列化映射、一个用于向映射填充值的方法，以及一个用于检查映射中这些值的方法。

此不合规代码示例仅对映射进行序列化，然后再反序列化。因此，映射可以被序列化并在不同业务层之间传输。不幸的是，该示例在二进制数据传输过程中缺乏针对字节流操纵攻击的任何防护措施。同样，任何人都可以对序列化流数据进行逆向工程，以恢复 HashMap 中的数据。

```java
public static void main(String[] args)
throws IOException, ClassNotFoundException {
// Build map
SerializableMap<String, Integer> map = buildMap();
// Serialize map
ObjectOutputStream out =
new ObjectOutputStream(new FileOutputStream("data"));
out.writeObject(map);
out.close();
// Deserialize map
ObjectInputStream in =
new ObjectInputStream(new FileInputStream("data"));
map = (SerializableMap<String, Integer>) in.readObject();
in.close();
// Inspect map
InspectMap(map);
}
```

如果映射中的数据是敏感的，此示例也将违反规则 SER03-J。

## 不合规代码示例 (Seal)

此不合规代码示例使用 javax.crypto.SealedObject 类提供消息机密性。该类封装一个序列化对象并对其进行加密（或封装）。必须使用采用安全加密密钥和填充方案的强加密算法来初始化 Cipher 对象参数。seal() 和 unseal() 实用方法分别提供加密和解密功能。

此不合规代码示例将映射加密为 SealedObject，使数据对窥探者不可访问。但是，该程序未对数据进行签名，使得无法对其进行身份验证。

```java
public static void main(String[] args)
    throws IOException, GeneralSecurityException,
           ClassNotFoundException {
  // Build map
  SerializableMap<String, Integer> map = buildMap();

  // Generate sealing key & seal map
  KeyGenerator generator;
  generator = KeyGenerator.getInstance("AES");
  generator.init(new SecureRandom());
  Key key = generator.generateKey();

  Cipher cipher = Cipher.getInstance("AES");
  cipher.init(Cipher.ENCRYPT_MODE, key);
  SealedObject sealedMap = new SealedObject(map, cipher);

  // Serialize map
  ObjectOutputStream out =
      new ObjectOutputStream(new FileOutputStream("data"));
  out.writeObject(sealedMap);
  out.close();

  // Deserialize map
  ObjectInputStream in =
      new ObjectInputStream(new FileInputStream("data"));
  sealedMap = (SealedObject) in.readObject();
  in.close();

  // Unseal map
  cipher = Cipher.getInstance("AES");
  cipher.init(Cipher.DECRYPT_MODE, key);
  map = (SerializableMap<String, Integer>) sealedMap.getObject(cipher);

  // Inspect map
  InspectMap(map);
}
```

## 不合规代码示例 (Seal Then Sign)

此不合规代码示例使用 java.security.SignedObject 类在必须确保对象完整性时对对象进行签名。传递给 SignedObject() 方法以对对象进行签名的两个新参数是 Signature 和一个私钥 derived



从 KeyPair 对象。要验证签名，需将 PublicKey 以及 Signature 参数传递给 SignedObject.verify() 方法。

此不合规代码示例对对象进行签名并将其密封。根据 Abadi 和 Needham [Abadi 1996]:

> When a principal signs material that has already been encrypted, it should not be inferred that the principal knows the content of the message. On the other hand, it is proper to infer that the principal that signs a message and then encrypts it for privacy knows the content of the message.

当主体对已加密材料进行签名时，不应推断该主体知道消息内容。另一方面，可以推断对消息进行签名然后为保护隐私而加密的主体知道消息内容。

任何恶意方都可以从发起方拦截原始签名的加密消息，去除签名，并将其自身签名添加到加密消息中。恶意方和接收方均无法获知原始消息的内容，因为该消息先被加密后被签名（只有在验证签名后才能解密）。除非通过安全通道获取合法发送方的公钥，否则接收方无法确认发送方身份。国际电报电话咨询委员会（CCITT）X.509 标准的三种协议中有一种容易受到此类攻击 [CCITT 1988]。

由于签名发生在密封之后，不能假设签名者是对象的真正发起方。

```
public static void main(String[] args)
    throws IOException, GeneralSecurityException,
    ClassNotFoundException {
    // Build map
    SerializableMap<String, Integer> map = buildMap();

    // Generate sealing key & seal map
    KeyGenerator generator;
    generator = KeyGenerator.getInstance("AES");
    generator.init(new SecureRandom());
    Key key = generator.generateKey();
    Cipher cipher = Cipher.getInstance("AES");
    cipher.init(Cipher.ENCRYPT_MODE, key);
    SealedObject sealedMap = new SealedObject(map, cipher);

    // Generate public/private key pair and sign map
    KeyPairGenerator kpg = KeyPairGenerator.getInstance("DSA");
    KeyPair kp = kpg.generateKeyPair();
    Signature sig = Signature.getInstance("SHA1withDSA");
    SignedObject signedMap =
        new SignedObject(sealedMap, kp.getPrivate(), sig);
}

// Serialize map
ObjectOutputStream out =
    new ObjectOutputStream(new FileOutputStream("data"));
out.writeObject(signedMap);
out.close();

// Deserialize map
ObjectInputStream in =
    new ObjectInputStream(new FileInputStream("data"));
signedMap = (SignedObject) in.readObject();
in.close();

// Verify signature and retrieve map
if (!signedMap.verify(kp.getPublic(), sig)) {
    throw new GeneralSecurityException("Map failed verification");
}
sealedMap = (SealedObject) signedMap.getObject();

// Unseal map
cipher = Cipher.getInstance("AES");
cipher.init(Cipher.DECRYPT_MODE, key);
map = (SerializableMap<String, Integer>) sealedMap.getObject(cipher);
// Inspect map
InspectMap(map);
}
```

### 合规解决方案（先签名后密封）

此合规解决方案在密封之前正确地对对象进行签名。这除了提供对中间人攻击的防护外，还为对象提供了真实性保证。

```
public static void main(String[] args)
    throws IOException, GeneralSecurityException,
    ClassNotFoundException {
// Build map
SerializableMap<String, Integer> map = buildMap();

// Generate signing public/private key pair & sign map
KeyPairGenerator kpg = KeyPairGenerator.getInstance("DSA");
KeyPair kp = kpg.generateKeyPair();
Signature sig = Signature.getInstance("SHA1withDSA");
SignedObject signedMap = new SignedObject(map, kp.getPrivate(), sig);

// Generate sealing key & seal map
KeyGenerator generator;
generator = KeyGenerator.getInstance("AES");
generator.init(new SecureRandom());
Key key = generator.generateKey();
Cipher cipher = Cipher.getInstance("AES");
cipher.init(Cipher.ENCRYPT_MODE, key);
SealedObject sealedMap = new SealedObject(signedMap, cipher);

// Serialize map
ObjectOutputStream out =
    new ObjectOutputStream(new FileOutputStream("data"));
out.writeObject(sealedMap);
out.close();

// Deserialize map
ObjectInputStream in =
    new ObjectInputStream(new FileInputStream("data"));
sealedMap = (SealedObject) in.readObject();
in.close();

// Unseal map
cipher = Cipher.getInstance("AES");
cipher.init(Cipher.DECRYPT_MODE, key);
signedMap = (SignedObject) sealedMap.getObject(cipher);

// Verify signature and retrieve map
if (!signedMap.verify(kp.getPublic(), sig)) {
    throw new GeneralSecurityException("Map failed verification");
}
map = (SerializableMap<String, Integer>) signedMap.getObject();

// Inspect map
InspectMap(map);
}
```

### 异常

SER02-EX0: 对密封对象进行签名的合理用途是认证从其他地方传递的密封对象的真实性。这代表了对*密封对象本身*的承诺，而不是对其内容的承诺 [Abadi 1996]。

SER02-EX1: 仅对必须跨越信任边界的对象才需要签名和密封。从不离开信任边界的对象无需签名或密封。例如，当整个网络位于信任边界内时，从不离开该网络的对象无需签名或密封。

### 风险评估

在传输过程中未能先签名后密封对象可能导致对象完整性或机密性丢失。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SER02-J | 中等 | 可能 | 高 | P4 | L3 |

**自动检测** 此规则在一般情况下不适合静态分析。

### 相关指南

MITRE CWE CWE-319. 明文传输敏感信息

### 参考文献

- [API 2006]
- [Gong 2003] 9.10, 密封对象
- [Harold 1999] 第 11 章，对象序列化，密封对象
- [Neward 2004] 项目 64. 使用 SignedObject 提供序列化对象的完整性 项目 65. 使用 SealedObject 提供可序列化对象的机密性
- [Steel 2005] 第 10 章，保护业务层，混淆传输对象

## SER03-J. 不要序列化未加密的敏感数据

虽然序列化允许将对象状态保存为字节序列，并在稍后重新构建，但它不提供保护序列化数据的机制。获得序列化数据访问权限的攻击者可以利用它来发现敏感信息并确定对象的实现细节。攻击者还可以修改序列化数据，试图在恶意数据被反序列化时破坏系统。因此，序列化的敏感数据可能会暴露，而不考虑原始代码中使用的访问限定符（例如 private 关键字）。此外，安全管理器无法保证反序列化数据的完整性。

绝不应序列化的敏感数据示例包括加密密钥、数字证书以及在序列化时可能持有敏感数据引用的类。

此规则旨在防止敏感信息的无意序列化。

规则 SER02-J 适用于敏感信息的有意序列化。

### 不合规代码示例

类 Point 的数据成员是私有的。假设坐标是敏感的，它们在数据流中的存在会使其暴露于恶意篡改。

```
public class Point {
private double x;
private double y;

public Point(double x, double y) {
this.x = x;
this.y = y;
}

public Point() {
// no-argument constructor
}
}

public class Coordinates extends Point implements Serializable {
public static void main(String[] args) {
FileOutputStream fout = null;
try {
Point p = new Point(5, 2);
fout = new FileOutputStream("point.ser");
ObjectOutputStream oout = new ObjectOutputStream(fout);
oout.writeObject(p);
} catch (Throwable t) {
// Forward to handler
}
finally {
if (fout != null) {
try {
fout.close();
} catch (IOException x) {
// handle error
}
}
}
}
}
```

在没有敏感数据的情况下，类可以通过简单实现 java.io.Serializable 接口来进行序列化。这样做表明，对象的序列化不会导致任何安全问题。请注意，任何派生子类也会继承此接口，因此也可序列化。此方法不适用于包含敏感数据的任何类。





## 合规解决方案

当序列化包含敏感数据的类时，程序必须确保敏感数据从序列化形式中被省略。这包括抑制包含敏感数据的数据成员的序列化，以及对不可序列化或敏感对象的引用的序列化。

该合规解决方案既避免了不正确序列化的可能性，又通过将相关成员声明为 transient 来保护敏感数据成员免受意外序列化，以便它们从默认序列化机制要序列化的字段列表中被省略。

```
public class Point {
    private transient double x; // declared transient
    private transient double y; // declared transient
    public Point(double x, double y) {
        this.x = x;
        this.y = y;
    }
    public Point() {
        // no-argument constructor
    }
}

public class Coordinates extends Point implements Serializable {
    public static void main(String[] args) {
        try {
            Point p = new Point(5,2);
            FileOutputStream fout = new FileOutputStream("point.ser");
            ObjectOutputStream oout = new ObjectOutputStream(fout);
            oout.writeObject(p);
            oout.close();
        } catch (Exception e) {
            // Forward to handler
        } finally {
            if (fout != null) {
                try {
                    fout.close();
                } catch (IOException x) {
                    // handle error
                }
            }
        }
    }
}
```

其他合规解决方案包括：

- 开发 writeObject()、writeReplace() 和 writeExternal() 方法的自定义实现，以防止敏感字段被写入序列化流。
- 定义 serialPersistentFields 数组字段，并确保敏感字段从数组中省略：（参见规则 SER00-J。）

## 不合规代码示例

序列化可能被恶意使用，例如，返回单例类对象的多个实例。在这个不合规代码示例中（基于 [Bloch 2005a]），子类 SensitiveClass 无意中变得可序列化，因为它扩展了实现 Serializable 的 java.lang.Number 类。

```
public class SensitiveClass extends Number {
    // ...implement abstract methods, such as Number.doubleValue()...

    private static final SensitiveClass INSTANCE = new SensitiveClass();
    public static SensitiveClass getInstance() {
        return INSTANCE;
    }

    private SensitiveClass() {
        // Perform security checks and parameter validation
    }

    protected int getBalance() {
        int balance = 1000;
        return balance;
    }
}

class Malicious {
    public static void main(String[] args) {
        SensitiveClass sc =
            (SensitiveClass) deepCopy(SensitiveClass.getInstance());
        // Prints false; indicates new instance
        System.out.println(sc == SensitiveClass.getInstance());
        System.out.println("Balance = " + sc.getBalance());
    }

    // This method should not be used in production code
    static public Object deepCopy(Object obj) {
        try {
            ByteArrayOutputStream bos = new ByteArrayOutputStream();
            new ObjectOutputStream(bos).writeObject(obj);
            ByteArrayInputStream bin =
                new ByteArrayInputStream(bos.toByteArray());
            return new ObjectInputStream(bin).readObject();
        } catch (Exception e) {
            throw new IllegalArgumentException(e);
        }
    }
}
```

有关单例类的更多信息，请参见规则 MSC07-J。

## 合规解决方案

应尽可能避免扩展实现 Serializable 的类或接口。当有必要扩展此类类时，可以通过在子类 SensitiveClass 中定义的自定义 writeObject() 或 readResolve() 方法中抛出 NotSerializableException 来禁止子类的不当序列化。请注意，自定义 writeObject() 或 readResolve() 方法必须声明为 final，以防止恶意子类覆盖它们。

```
class SensitiveClass extends Number {
// ...
private final Object readResolve() throws NotSerializableException {
    throw new NotSerializableException();
}
}
```

## 异常

SER03-EX0：已正确加密的敏感数据可以被序列化。

## 风险评估

如果敏感数据可以被序列化，它可能通过不安全的连接传输、存储在不安全的位置，或被不当披露。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SER03-J | 中等 | 可能 | 高 | P6 | L2 |

## 相关指南

| MITRE CWE | CWE-499. 包含敏感数据的可序列化类 |
| | CWE-502. 不可信数据的反序列化 |
| Java 编程语言安全编码指南，第 3.0 版 | 指南 5-2. 在序列化期间保护敏感数据 |

## 参考文献

- [Bloch 2005a] 谜题 83. 失读的一神论
- [Bloch 2001] 项目 1. 使用私有构造函数强制实施单例属性
- [Graemer 2000] 发现 Java 序列化 API 的秘密
- [Harold 1999]
- [JLS 2005] 瞬态修饰符
- [Long 2005] 第 2.4 节，序列化
- [Sun 2006] 序列化规范，A.4，防止敏感数据的序列化

## SER04-J. 不允许序列化和反序列化绕过安全管理器

序列化和反序列化功能可能被利用来绕过安全管理器检查。可序列化类可能出于各种原因在其构造函数中包含安全管理器检查，包括防止不可信代码修改类的内部状态。此类安全管理器检查必须在任何可以构造类实例的地方复制。例如，如果类允许调用者在安全检查的前提下检索敏感内部状态，则必须在反序列化期间复制这些检查。这确保攻击者无法通过反序列化对象来提取敏感信息。

## 不合规代码示例

在这个不合规代码示例中，安全管理器检查在构造函数中使用，但在用于序列化-反序列化过程的 writeObject() 和 readObject() 方法中被省略。这种省略允许不可信代码恶意创建类的实例。

```
public final class Hometown implements Serializable {
    // Private internal state
    private String town;
    private static final String UNKNOWN = "UNKNOWN";

    void performSecurityManagerCheck() throws AccessDeniedException {
        // ...
    }
    void validateInput(String newCC) throws InvalidInputException {
        // ...
    }
    public Hometown() {
        performSecurityManagerCheck();
        // Initialize town to default value
        town = UNKNOWN;
    }
    // Allows callers to retrieve internal state
    String getValue() {
        performSecurityManagerCheck();
        return town;
    }
    // Allows callers to modify (private) internal state
    public void changeTown(String newTown) {
        if (town.equals(newTown)) {
            // No change
            return;
        } else {
            performSecurityManagerCheck();
            validateInput(newTown);
            town = newTown;
        }
    }
    private void writeObject(ObjectOutputStream out) throws IOException {
        out.writeObject(town);
    }
    private void readObject(ObjectInputStream in) throws IOException {
        in.defaultReadObject();
        // If the deserialized name does not match
        // the default value normally
        // created at construction time, duplicate the checks
        if (!UNKNOWN.equals(town)) {
            validateInput(town);
        }
    }
}
```

尽管有安全管理器检查，但此示例中的数据并不敏感。序列化未加密的敏感数据违反规则 SER03-J。

AccessDeniedException 和 InvalidInputException 都是安全异常，可以由任何方法抛出而无需 throws 声明。

## 合规解决方案

该合规解决方案在所有可以修改或检索内部状态的构造函数和方法中实现所需的安全管理器检查。因此，攻击者无法创建对象的修改实例（使用反序列化）或读取序列化字节流以揭示序列化数据。

```
public final class Hometown implements Serializable {
    // ... all methods the same except the following:

    // writeObject() correctly enforces checks during serialization
    private void writeObject(ObjectOutputStream out) throws IOException {
        performSecurityManagerCheck();
        out.writeObject(town);
    }

    // readObject() correctly enforces checks during deserialization
    private void readObject(ObjectInputStream in) throws IOException {
        in.defaultReadObject();
        // If the deserialized name does not match
        // the default value normally
        // created at construction time, duplicate the checks
        if (!UNKNOWN.equals(town)) {
            performSecurityManagerCheck();
            validateInput(town);
        }
    }
}
```

有关实现 performSecurityManagerCheck() 方法的信息，请参见规则 SEC04-J，该方法对于防止终结器攻击非常重要。

ObjectInputStream.defaultReadObject() 使用输入流中的数据填充对象的字段。由于每个字段都被递归反序列化，因此 this 引用可能会逃离反序列化例程的控制。如果引用对象在其构造函数或字段初始化器中发布 this 引用，则可能发生这种情况。有关更多信息，请参见规则 TSM01-J。要符合要求，递归反序列化的子对象不得发布 this 对象引用。





## 风险评估

允许序列化或反序列化绕过安全管理器可能导致在未执行所需安全检查的情况下构建类。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SER04-J | 高 | 可能 | 高 | P6 | L2 |

## 相关指南

Java编程语言安全编码指南，第3.0版，指南5-4，在类的序列化和反序列化期间复制强制执行的SecurityManager检查

## 参考文献

[Long 2005] 第2.4节，序列化

## SER05-J. 不要序列化内部类的实例

“内部类是未显式或隐式声明为static的嵌套类”[JLS 2005]。内部类（包括局部类和匿名类）的序列化容易出错。根据序列化规范[Sun 2006]：

- 在非静态上下文中声明的内部类序列化，如果包含对封闭类实例的隐含非瞬态引用，会导致其关联的外部类实例被序列化。
- Java编译器为实现内部类生成的合成字段依赖于实现，不同编译器之间可能有所不同；此类字段的差异可能会破坏兼容性，并导致默认serialVersionUID值冲突。分配给局部内部类和匿名内部类的名称也依赖于实现，不同编译器之间可能有所不同。
- 因为内部类除了编译时常量字段外不能声明静态成员，所以它们无法使用serialPersistentFields机制来指定可序列化字段。
- 因为与外部实例关联的内部类没有无参构造函数（此类内部类的构造函数隐式将封闭实例作为前置参数接受），所以它们无法实现Externalizable。Externalizable接口要求实现对象使用writeExternal()和readExternal()方法手动保存和恢复其状态。

因此，程序不得序列化内部类。

由于这些问题都不适用于静态成员类，因此允许序列化静态成员类。

## 不符合规范的代码示例

在这个不符合规范的代码示例中，当序列化内部类时，外部类中包含的字段会被序列化。

```
public class OuterSer implements Serializable {
 private int rank;
 class InnerSer implements Serializable {
 protected String name;
 //...
 }
}
```

## 符合规范的解决方案

此符合规范的解决方案中的InnerSer类故意未实现Serializable接口。

```
public class OuterSer implements Serializable {
 private int rank;
 class InnerSer {
 protected String name;
 //...
 }
}
```

## 符合规范的解决方案

可以将内部类声明为static以防止其被序列化。静态内部类也可以实现Serializable。

```
public class OuterSer implements Serializable {
 private int rank;
 static class InnerSer implements Serializable {
 protected String name;
 //...
 }
}
```

## 风险评估

内部类的序列化可能引入平台依赖性，并可能导致外部类实例的序列化。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SER05-J | 中等 | 可能 | 中等 | P12 | L1 |

## SER06-J. 在反序列化期间对私有可变组件进行防御性副本

每个带有私有可变实例变量的可序列化类都必须在readObject()方法中对其进行防御性副本。攻击者可以篡改此类类的序列化形式，向字节流追加额外引用。反序列化时，此字节流可能允许创建一个类实例，其内部变量引用由攻击者控制。因此，该类实例可以发生变异并违反其类不变式。

此规则是规则OBJ06-J的一个实例，该规则适用于构造函数和其他接受不可信可变参数的方法。此规则将相同的原则应用于反序列化的可变字段。

## 不符合规范的代码示例

这个不符合规范的代码示例未能对可变Date对象date进行防御性副本。攻击者可能能够创建MutableSer的实例，其date对象包含Date的恶意子类，其方法可以执行攻击者指定的操作。任何依赖于子对象不可变性的代码都易受攻击。

```
class MutableSer implements Serializable {
    private static final Date epoch = new Date(0);
    private Date date = null; // Mutable component

    public MutableSer(Date d) {
        // Constructor performs defensive copying
        date = new Date(d.getTime());
    }

    private void readObject(ObjectInputStream ois)
        throws IOException, ClassNotFoundException {
        ois.defaultReadObject();
        // Perform validation if necessary
    }
}
```

## 符合规范的解决方案

此符合规范的解决方案在readObject()方法中创建可变Date对象date的防御性副本。请注意使用逐字段输入和对传入字段进行验证。此外，请注意此符合规范的解决方案不足以保护敏感数据（有关更多信息，请参见规则SER03-J）。

```
private void readObject(ObjectInputStream ois)
throws IOException, ClassNotFoundException {
ObjectInputStream.GetFields fields = ois.readFields();
Date inDate = (Date) fields.getField("date", epoch);
// Defensively copy the mutable component
date = new Date(inDate.getTime());
// Perform validation if necessary
}
```

没有必要复制不可变子对象。此外，避免使用子对象的clone()方法，因为当子对象的类不是final时它可以被重写，并且只生成浅表副本。子对象本身的引用必须是非final的，以便可以进行防御性复制。也不建议将writeUnshared()和readUnshared()方法用作替代方案[Bloch 2008]。

## 风险评估

在反序列化期间未能对可变组件进行防御性复制可能会违反对象的不可变性契约。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SER06-J | 低 | 可能 | 中等 | P4 | L3 |

## 相关指南

MITRE CWE CWE-502. 不可信数据的反序列化

## 参考文献

- [API 2006]
- [Bloch 2008] 第76条。以防御性方式编写readObject方法
- [Sun 2006] 序列化规范，A.6，保护未共享的反序列化对象

## SER07-J. 不要对实现定义的不变式使用默认序列化形式

序列化可能被恶意使用，例如，违反类的预期不变式。反序列化等同于对象构造；因此，在对象构造期间强制执行的所有不变式也必须在反序列化期间强制执行。默认序列化形式缺乏对类不变式的任何强制执行；因此，程序不得对任何具有实现定义不变式的类使用默认序列化形式。

反序列化过程在不调用类的任何构造函数的情况下创建类的新实例。因此，构造函数中的任何输入验证检查都会被绕过。此外，瞬态字段和静态字段可能无法反映其真实值，因为这些字段在序列化过程中被绕过，因此无法从对象流中恢复。结果，任何具有瞬态字段或在其构造函数中执行验证检查的类，在反序列化时也必须执行类似的验证检查。

验证反序列化的对象可以确定对象状态在定义的范围内，并确保所有瞬态字段和静态字段具有其默认安全值。但是，声明为final且包含常量值的字段在反序列化后将包含正确值而不是默认值。例如，字段private transient final n = 42在反序列化后的值将是42而不是0。反序列化为所有其他情况生成默认值。

## 不符合规范的代码示例（单例）

在这个不符合规范的代码示例[Bloch 2005a]中，具有单例语义的类使用默认序列化形式，该形式未能强制执行任何实现定义的不变式。因此，恶意代码可以创建第二个实例，尽管该类应该只有一个实例。出于本示例的目的，我们假设该类仅包含非敏感数据。

```
public class NumberData extends Number {
 // ...implement abstract Number methods, like Number.doubleValue()...

 private static final NumberData INSTANCE = new NumberData();
 public static NumberData getInstance() {
 return INSTANCE;
 }
}


```
private NumberData() {
    // Perform security checks and parameter validation
}

protected int printData() {
    int data = 1000;
    // print data
    return data;
}
}

class Malicious {
    public static void main(String[] args) {
        NumberData sc = (NumberData) deepCopy(NumberData.getInstance());
        // Prints false; indicates new instance
        System.out.println(sc == NumberData.getInstance());
        System.out.println("Balance = " + sc.printData());
    }
}

// This method should not be used in production code
public static Object deepCopy(Object obj) {
    try {
        ByteArrayOutputStream bos = new ByteArrayOutputStream();
        new ObjectOutputStream(bos).writeObject(obj);
        ByteArrayInputStream bin =
            new ByteArrayInputStream(bos.toByteArray());
        return new ObjectInputStream(bin).readObject();
    } catch (Exception e) {
        throw new IllegalArgumentException(e);
    }
}
```

## 合规解决方案

此合规解决方案使用枚举，并添加自定义 readResolve() 方法，用当前执行中的适当单例引用替换反序列化的实例。更复杂的情况可能还需要自定义 writeObject() 或 readObject() 方法，用于替代或补充自定义 readResolve() 方法。

```
public enum NumberEnum {
    INSTANCE;
    NumberData number = new NumberData();
    // ...

protected final Object readResolve() throws NotSerializableException {
    return INSTANCE;
}
}
public class NumberData extends Number {
// ...
}
```

此合规解决方案使用组合而非扩展 Number 类。
有关单例类的更多信息，请参阅规则 MSC07-J。

## 不合规代码示例

此不合规代码示例使用自定义 readObject() 方法，但反序列化后未执行输入验证。系统设计要求任何彩票的最大票号为 20,000。但是，攻击者可以操纵序列化数组，在反序列化时生成不同的数字。

```
public class Lottery implements Serializable {
    private int ticket = 1;
    private SecureRandom draw = new SecureRandom();

    public Lottery(int ticket) {
        this.ticket = (int) (Math.abs(ticket % 20000) + 1);
    }

    public int getTicket() {
        return this.ticket;
    }

    public int roll() {
        this.ticket = (int) ((Math.abs(draw.nextInt()) % 20000) + 1);
        return this.ticket;
    }

    public static void main(String[] args) {
        Lottery l = new Lottery(2);
        for (int i = 0; i < 10; i++) {
            l.roll();
            System.out.println(l.getTicket());
        }
    }
}

private void readObject(ObjectInputStream in)
throws IOException, ClassNotFoundException {
in.defaultReadObject();
}
```

## 合规解决方案

构造函数中执行的任何输入验证，也必须在可反序列化对象的任何位置实现。此合规解决方案通过使用 readFields() 方法和 ObjectInputStream.GetField() 构造函数读取对象的所有字段，来执行逐字段验证。在将每个字段的值分配给正在构建的对象之前，必须对其进行完全验证。对于更复杂的不变量，可能需要将多个字段值读入局部变量，以便启用依赖于字段值组合的检查。

```
public final class Lottery implements Serializable {
// ...
private synchronized void readObject(java.io.ObjectInputStream s)
throws IOException, ClassNotFoundException {
ObjectInputStream.GetField fields = s.readFields();
int ticket = fields.get("ticket", 0);
if (ticket > 20000 || ticket < 0) {
throw new InvalidObjectException("Not in range!");
}
// Validate draw
this.ticket = ticket;
}
}
```

请注意，必须将类声明为 final，以防止恶意子类执行终结器攻击。（有关终结器攻击的信息，请参阅规则 OBJ11-J。）对于可扩展类，可接受的替代方案是使用一个标志，指示实例是否安全可用。验证后设置该标志，并且在执行任何操作之前必须在每个方法中检查它。此外，任何瞬态或静态字段都必须在 readObject() 中显式设置为适当值。

请注意，此合规解决方案不足以保护敏感数据。有关更多信息，请参阅规则 SER03-J。

## 合规解决方案（瞬态）

此合规解决方案将字段标记为 transient，因此它们不会被序列化。readObject() 方法使用 roll() 方法对其进行初始化。由于其字段为私有且子类无法篡改，因此此类无需声明为 final。

```
public class Lottery implements Serializable {
    private transient int ticket = 1;
    private transient SecureRandom draw = new SecureRandom();

    public Lottery(int ticket) {
        this.ticket = (int) (Math.abs(ticket % 20000) + 1);
    }

    public int getTicket() {
        return this.ticket;
    }

    public int roll() {
        this.ticket = (int) ((Math.abs(draw.nextInt()) % 20000) + 1);
        return this.ticket;
    }

    public static void main(String[] args) {
        Lottery l = new Lottery(2);
        for (int i = 0; i < 10; i++) {
            l.roll();
            System.out.println(l.getTicket());
        }
    }

    private void readObject(ObjectInputStream in)
            throws IOException, ClassNotFoundException {
        in.defaultReadObject();
        this.draw = new SecureRandom();
        this.roll();
    }
}
```

## 合规解决方案（不可序列化）

此合规解决方案仅不将 Lottery 类标记为可序列化。

```
public final class Lottery {
 // ...
 }
```

## 风险评估

对具有实现定义不变量的任何类使用默认序列化形式，可能导致类不变量遭到恶意篡改。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SER07-J | 中等 | 可能 | 高 | P4 | L3 |

## 相关准则

- MITRE CWE CWE-502. 未受信数据的反序列化 Java 编程语言安全编码指南，第 3.0 版 准则 5-3. 将反序列化视同对象构造

## 参考文献

- [API 2006] Class Object, Class Hashtable
- [Bloch 2008] 第 75 条。考虑使用自定义序列化形式
- [Greanier 2000]
- [Harold 1999] 第 11 章，对象序列化，验证
- [Hawtin 2008] 反模式 8. 认为反序列化与构造无关

## SER08-J. 在从特权上下文反序列化前最小化权限

从特权上下文无限制地进行反序列化，会允许攻击者提供精心构造的输入，在反序列化后，可生成攻击者原本无权构造的对象。一个示例是构造敏感对象，例如自定义类加载器。因此，应避免从特权上下文进行反序列化。当反序列化需要特权时，程序必须剥离除预期用途所需的最小权限集之外的所有权限。

### 不合规代码示例（CVE-2008-5353: ZoneInfo）

CVE-2008-5353 描述了 Sami Koivu [CVE 2011] 于 2008 年 8 月发现的 Java 漏洞。Julien Tinnes 随后编写了一个漏洞利用程序，允许在运行易受攻击 Java 版本的多个平台上执行任意代码。该问题源于从特权上下文中反序列化不受信任的输入。该漏洞涉及 sun.util.Calendar.ZoneInfo 类，由于该类可序列化，因此由 ObjectInputStream 类的 readObject() 方法进行反序列化。

小程序的默认安全模型不允许访问 sun.util.calendar.ZoneInfo，因为不允许小程序调用 sun 包中任何类的任何方法。因此，在 JDK 1.6 u11 之前，无签名小程序反序列化 ZoneInfo 对象的可接受方法是从特权上下文（例如 doPrivileged() 块）中执行调用。这构成漏洞，因为无法保证能够知道序列化流中包含的是合法的 ZoneInfo 对象还是恶意可序列化类。易受攻击的代码将恶意对象强制转换为 ZoneInfo 类型，如果实际反序列化的类不是 ZoneInfo 对象，这通常会导致 ClassCastException。然而，此异常影响不大，因为可以将新创建对象的引用存储在静态上下文中，以便垃圾回收器无法对其进行处理。

不可序列化的类可以被扩展，其子类可以变为可序列化。此外，如果子类派生自可序列化类，则子类会自动变为可序列化。在反序列化子类期间，JVM 会调用最派生的未直接或间接实现 java.io.Serializable 的超类的无参数构造函数。这允许它修复该超类的状态。在以下代码片段中，反序列化 C 时会调用类 A 的无参数构造函数，因为 A 未实现 Serializable。随后，会调用 Object 的构造函数。此过程无法以编程方式执行，因此 JVM 在运行时生成等效字节码。通常，当子类调用超类的构造函数时，子类会保留在堆栈上。然而，在反序列化中不会发生这种情况。仅存在未经验证的字节码。这允许绕过超类构造函数中的任何安全检查，因为完整的执行链未受到审查。

```
class A { // has Object as superclass
A(int x) { }
A() { }
}
```

```
class B extends A implements Serializable {
B(int x) { super(x); }
}
```

```
class C extends B {
C(int x) { super(x); }
}
```

此时，堆栈上没有子类代码，超类的构造函数在无限制的情况下执行，因为 doPrivileged() 允许直接调用者施加



其全部权限。因为直接调用者 java.util.Calendar 是受信任的，它表现出完全的系统权限。

自定义类加载器可用于利用此漏洞。实例化类加载器对象需要特殊权限，这些权限由 SecurityManager 强制执行的安全策略提供。未签名的小程序默认无法执行此步骤。但是，如果未签名的小程序可以执行自定义类加载器的构造函数，它可以有效地绕过所有安全检查（它作为漏洞的直接结果拥有所需的权限）。自定义类加载器可以设计为扩展系统类加载器，破坏安全性，并执行禁止的操作，例如读取或删除用户文件系统上的文件。此外，构造函数中的合法安全检查是没有意义的，因为代码被授予了所有权限。以下不合规代码示例说明了此漏洞。

```java
try {
    ZoneInfo zi = (ZoneInfo) AccessController.doPrivileged(
        new PrivilegedExceptionAction() {
            public Object run() throws Exception {
                return input.readObject();
            }
        });
    if (zi != null) {
        zone = zi;
    }
} catch (Exception e) {
    // handle error
}
```

### 合规解决方案 (CVE-2008-5353: Zoneinfo)

此漏洞在 JDK v1.6 u11 中通过定义新的 AccessControlContext INSTANCE（带有新的 ProtectionDomain）进行了修复。ProtectionDomain 封装了名为 accessClassInPackage.sun.util.calendar 的 RuntimePermission。因此，代码被授予访问 sun.util.calendar 类所需的最小权限集。这种白名单方法保证了在所有其他无效访问情况下都会抛出安全异常。代码还使用 doPrivileged() 的两参数形式，它会剥离 ProtectionDomain 中指定之外的所有权限。

```java
private static class CalendarAccessControlContext {
    private static final AccessControlContext INSTANCE;
    static {
        RuntimePermission perm =
            new RuntimePermission("accessClassInPackage.sun.util.calendar");
        PermissionCollection perms = perm.newPermissionCollection();
        perms.add(perm);
        INSTANCE = new AccessControlContext(new ProtectionDomain[] {
            new ProtectionDomain(null, perms)
        });
    }
}
// ...
try {
    zi = AccessController.doPrivileged(
        new PrivilegedExceptionAction<ZoneInfo>() {
            public ZoneInfo run() throws Exception {
                return (ZoneInfo) input.readObject();
            }
        }, Calendar.AccessControlContext.INSTANCE);
} catch (PrivilegedActionException pae) { /* ... */ }
if (zi != null) {
    zone = zi;
}
}
```

### 风险评估

从不受限制的特权上下文反序列化对象可能导致任意代码执行。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|------|--------|--------|----------|--------|------|
| SER08-J | 高 | 可能 | 中等 | P18 | L1 |

### 相关指南

MITRE CWE CWE-250. 带不必要权限的执行

### 参考文献

- [API 2006]
- [CVE 2011] CVE-2008-5353

## SER09-J. 不要从 readObject() 方法中调用可覆盖的方法

从 readObject() 方法中调用可覆盖的方法可能允许覆盖方法在子类完全构造之前读取子类的状态，因为基类首先被反序列化，随后是子类。因此，readObject() 不得调用任何可覆盖的方法。

另请参见相关规则 MET06-J。

### 不合规代码示例

此不合规代码示例从 readObject() 方法中调用可覆盖的方法。

```java
private void readObject(final ObjectInputStream stream)
        throws IOException, ClassNotFoundException {
    overridableMethod();
    stream.defaultReadObject();
}

public void overridableMethod() {
    // ...
}
```

### 合规解决方案

此合规解决方案移除了对可覆盖方法的调用。当移除此类调用不可行时，将方法声明为 private 或 final。

```java
private void readObject(final ObjectInputStream stream)
        throws IOException, ClassNotFoundException {
    stream.defaultReadObject();
}
```

### 异常

SER09-EX0: readObject() 方法可以调用类 java.io.ObjectInputStream 中的可覆盖方法 defaultReadObject() 和 readFields() [SCG 2009]。

### 风险评估

从 readObject() 方法中调用可覆盖的方法可能导致初始化错误。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|------|--------|--------|----------|--------|------|
| SER09-J | 低 | 很可能 | 中等 | P4 | L3 |

### 相关指南

Java 编程语言安全编码指南，第 3.0 版，指南 4-4. 防止构造函数调用可覆盖的方法

### 参考文献

- [API 2006]
- [Bloch 2008] 第 17 条. 为继承设计并文档化，否则禁止继承

## SER10-J. 避免在序列化期间发生内存和资源泄漏

序列化可以延长对象的生命周期，从而阻止其垃圾回收。ObjectOutputStream 通过保留对写入流的每个对象的引用（或句柄），确保每个对象只写入流一次。当先前写入的对象随后再次写入流时，它会被替换为流中最初写入数据的引用。请注意，这种替换发生时不考虑对象内容在期间是否已更改。这需要维护一个引用表来跟踪先前序列化的对象。这个引用表阻止了先前序列化对象的垃圾回收，因为垃圾回收器无法回收被活动引用所引用的对象实例。

对于可能包含任意对象图的数据，这种行为既可取又正确，尤其是在图在序列化之前已完全分配和构造的情况下。然而，在序列化缺乏对其他正在序列化对象的引用且可以在序列化开始后部分或完全分配的数据时，这可能导致内存耗尽。一个这样的示例是序列化来自外部传感器的数据流。在这种情况下，程序必须采取额外措施以避免内存耗尽。也就是说，读取独立序列化数据的程序必须在读取之间重置引用表，以防止内存耗尽。

此规则是更通用规则 MSC05-J 的一个特例。

### 不合规代码示例

此不合规代码示例读取并序列化来自外部传感器的数据。每次调用 readSensorData() 方法都会返回一个新创建的 SensorData 实例，每个实例包含一兆字节的数据。SensorData 实例是纯数据流，包含数据和数组，但缺乏对其他 SensorData 对象的引用。

如前所述，ObjectOutputStream 维护先前写入对象的缓存。因此，所有 SensorData 对象都保持活动状态，直到缓存本身被垃圾回收。这可能导致 OutOfMemoryError，因为在向流写入新对象时流仍然保持打开。

```java
class SensorData implements Serializable {
    // 1 MB of data per instance!
    ...
    public static SensorData readSensorData() {...}
    public static boolean isAvailable() {...}
}

class SerializeSensorData {
    public static void main(String[] args) throws IOException {
        ObjectOutputStream out = null;
        try {
            out = new ObjectOutputStream(
                new BufferedOutputStream(new FileOutputStream("ser.dat")));
            while (SensorData.isAvailable()) {
                // note that each SensorData is 1 MB in size
                SensorData sd = SensorData.readSensorData();
                out.writeObject(sd);
            }
        } finally {
            if (out != null) {
                out.close();
            }
        }
    }
}
```

### 合规解决方案

此合规解决方案通过在每次写入后重置输出流，利用传感器数据的已知属性。重置会清除输出流的内部对象缓存；因此，缓存不再维护对先前写入的 SensorData 对象的引用。垃圾回收器可以回收不再需要的 SensorData 实例。





```java
class SerializeSensorData {
public static void main(String[] args) throws IOException {
ObjectOutputStream out = null;
try {
out = new ObjectOutputStream(
new BufferedOutputStream(new FileOutputStream("ser.dat")));
while (SensorData.isAvailable()) {
// note that each SensorData object is 1 MB in size
SensorData sd = SensorData.readSensorData();
out.writeObject(sd);
out.reset(); // reset the stream
}
} finally {
if (out != null) {
out.close();
}
}
}
}
```

## 风险评估

序列化过程中的内存和资源泄露可能导致资源耗尽攻击或使 JVM 崩溃。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SER10-J | 低 | 不太可能 | 低 | P3 | L3 |

## 相关准则

- MITRE CWE CWE-400. 不受控的资源消耗（又称“资源耗尽”）
- CWE-770. 无限制或无节流的资源分配

## 参考文献

- [API 2006]
- [Harold 2006] 13.4, 性能
- [Sun 2006] 序列化规范

## SER11-J. 防止外部化对象被覆盖

实现 Externalizable 接口的类必须提供 readExternal() 和 writeExternal() 方法。这些方法的访问权限为包私有或公有，因此可受信代码和不可受信代码均可调用。因此，程序必须确保这些方法仅在预定时执行，且不能在程序执行过程中的任意点覆盖对象的内部状态。

### 不符合规范的代码示例

此不符合规范的代码示例允许任何调用者随时重置对象的值，因为 readExternal() 方法必然被声明为公有，且缺乏对敌对调用者的保护。

```java
public void readExternal(ObjectInput in)
    throws IOException, ClassNotFoundException {
  // Read instance fields
  this.name = (String) in.readObject();
  this.UID = in.readInt();
  //...
}
```

### 符合规范的解决方案

此符合规范的解决方案通过使用布尔标志来防止多次初始化，该标志在实例字段填充后设置。它还通过在私有锁对象上同步来防止竞态条件（参见规则 LCK00-J）。

```java
private final Object lock = new Object();
private boolean initialized = false;

public void readExternal(ObjectInput in)
    throws IOException, ClassNotFoundException {
  synchronized (lock) {
    if (!initialized) {
      // Read instance fields
      this.name = (String) in.readObject();
      this.UID = in.readInt();
      //...
      initialized = true;
    } else {
      throw new IllegalStateException();
    }
  }
}
```

请注意，此符合规范的解决方案不足以保护敏感数据。

## 风险评估

未能防止外部化对象被覆盖可能会损坏对象的状态。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SER11-J | 低 | 可能 | 低 | P6 | L2 |

## 参考文献

- [API 2006]
- [Sun 2006] 序列化规范，A.7, 防止外部化对象被覆盖

此页故意留空

## 平台安全 (SEC)

### 规则

| 规则 | 页面 |
| :--- | :--- |
| SEC00-J. 不允许特权块在信任边界之间泄露敏感信息 | 570 |
| SEC01-J. 不允许特权块中存在被污染的变量 | 574 |
| SEC02-J. 不要基于不可受信的来源进行安全检查 | 577 |
| SEC03-J. 在允许不可受信代码加载任意类后，不要加载受信类 | 579 |
| SEC04-J. 使用安全管理器检查保护敏感操作 | 582 |
| SEC05-J. 不要使用反射来增加类、方法或字段的可访问性 | 585 |
| SEC06-J. 不要依赖 URLClassLoader 和 java.util.jar 提供的默认自动签名验证 | 592 |
| SEC07-J. 编写自定义类加载器时，调用超类的 getPermissions() 方法 | 597 |
| SEC08-J. 为本地方法定义包装器 | 599 |

## 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SEC00-J | 中等 | 很可能 | 高 | P6 | L2 |
| SEC01-J | 高 | 很可能 | 低 | P27 | L1 |
| SEC02-J | 高 | 可能 | 中等 | P12 | L1 |
| SEC03-J | 高 | 可能 | 中等 | P12 | L1 |
| SEC04-J | 高 | 可能 | 中等 | P12 | L1 |
| SEC05-J | 高 | 可能 | 中等 | P12 | L1 |
| SEC06-J | 高 | 可能 | 中等 | P12 | L1 |
| SEC07-J | 高 | 可能 | 低 | P18 | L1 |
| SEC08-J | 中等 | 可能 | 高 | P4 | L3 |

### SEC00-J. 不允许特权块在信任边界之间泄露敏感信息

java.security.AccessController 类是 Java 安全机制的一部分；它负责强制执行适用的安全策略。该类的静态 doPrivileged() 方法以放宽的安全策略执行代码块。doPrivileged() 方法会停止对调用链中更下游的权限检查。因此，任何调用 doPrivileged() 的方法都必须对其提供给 doPrivileged() 的代码块承担自身安全强制执行的责任。同样，doPrivileged() 方法中的代码不得泄露敏感信息或功能。

例如，假设一个 Web 应用程序必须为 Web 服务维护一个敏感密码文件，并且还要运行不可受信代码。该应用程序可以强制执行安全策略，防止其自身大部分代码以及所有不可受信代码访问该敏感文件。由于它还必须提供添加和更改密码的机制，因此可以调用 doPrivileged() 方法，暂时允许不可受信代码访问敏感文件以用于管理密码。在这种情况下，任何特权块都必须防止任何关于密码的信息对不可受信代码可访问。

### 不符合规范的代码示例

在此不符合规范的代码示例中，doPrivileged() 方法从 openPasswordFile() 方法调用。openPasswordFile() 方法是特权的，并向其调用者返回敏感密码文件的 FileInputStream。由于该方法是公有的，可能会被不可受信的调用者调用。

```java
public class PasswordManager {
    public static void changePassword() throws FileNotFoundException {
        FileInputStream fin = openPasswordFile();
        // test old password with password in file contents; change password
        // then close the password file
    }

    public static FileInputStream openPasswordFile()
        throws FileNotFoundException {
        final String password_file = "password";
        FileInputStream fin = null;
        try {
            fin = AccessController.doPrivileged(
                new PrivilegedExceptionAction<FileInputStream>() {
                    public FileInputStream run() throws FileNotFoundException {
                        // Sensitive action; can't be done outside privileged block
                        FileInputStream in = new FileInputStream(password_file);
                        return in;
                    }
                });
        } catch (PrivilegedActionException x) {
            Exception cause = x.getException();
            if (cause instanceof FileNotFoundException) {
                throw (FileNotFoundException) cause;
            } else {
                throw new Error("Unexpected exception type", cause);
            }
        }
        return fin;
    }
}
```

### 符合规范的解决方案

一般而言，当包含特权块的任何方法将字段（例如对象引用）暴露在其自身边界之外时，不可受信调用者利用程序就变得微不足道。

此符合规范的解决方案通过将 openPasswordFile() 声明为私有来缓解漏洞。因此，不可受信调用者可以调用 changePassword()，但不能直接调用 openPasswordFile() 方法。





```java
public class PasswordManager {
    public static void changePassword() throws FileNotFoundException {
        // ...
    }

    private static FileInputStream openPasswordFile()
        throws FileNotFoundException {
        // ...
    }
}
```

### 合规解决方案（隐藏异常）

之前的不合规代码示例和之前的合规解决方案在密码文件缺失时都会抛出 FileNotFoundException。如果密码文件的存在本身被视为敏感信息，则也不允许该异常泄露到受信任代码之外。

此合规解决方案会抑制该异常，使数组包含单个 null 值以指示文件不存在。它使用较简单的 PrivilegedAction 类，而不是 PrivilegedExceptionAction，以防止异常从 doPrivileged() 块中传播出来。对于不返回任何值的特权操作，建议使用 Void 返回类型。

```java
class PasswordManager {
    public static void changePassword() {
        FileInputStream fin = openPasswordFile();
        if (fin == null) {
            // no password file; handle error
        }

        // test old password with password in file contents; change password
    }

    private static FileInputStream openPasswordFile() {
        final String passwordFile = "password";
        final FileInputStream fin[] = { null };
        AccessController.doPrivileged(new PrivilegedAction<Void>() {
            public Void run() {
                try {
                    // Sensitive action; can't be done outside
                    // doPrivileged() block
                    fin[0] = new FileInputStream(passwordFile);
                } catch (FileNotFoundException x) {
                    // report to handler
                }
                return null;
            }
        });
        return fin[0];
    }
}
```

### 风险评估

从 doPrivileged() 块内部返回对敏感资源的引用可能会破坏封装和隔离，并泄露功能。任何可以直接调用特权代码并获取对敏感资源或字段引用的调用者都可能恶意修改其元素。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| SEC00-J | 中等 | 可能 | 高 | P6 | L2 |

### 自动化检测

识别敏感信息需要程序员的协助；完全自动化地识别敏感信息已超出当前技术水平。

假设用户对敏感信息进行了标记，可以对 doPrivileged() 块进行逃逸分析，以证明其中没有任何敏感信息泄露。可使用类似于线程角色分析中采用的方法，来识别必须或不得从 doPrivileged() 块中调用的方法。

### 相关指南

| MITRE CWE | CWE-266. 权限分配不当 |
| | CWE-272. 最小权限原则违反 |
| Java 编程语言安全编码指南，第 3.0 版 | 指南 6-2. 安全调用 java.security.AccessController.doPrivileged() |

### 参考文献

- [API 2006] 方法 doPrivileged()
- [Gong 2003] 第 6.4 节，AccessController，和第 9.5 节，特权代码

### SEC01-J. 不允许在特权块中使用受污染的变量

不要在特权块中对未经验证或不可信的数据（也称为*受污染*数据）进行操作。攻击者可以提供恶意输入，导致权限提升攻击。适当的缓解措施包括（在适当时）硬编码值而非接受参数，以及在执行特权操作之前验证或清理数据（参见规则 IDS00-J。）

### 不合规代码示例

此不合规代码示例将受污染的路径或文件名作为参数接受。攻击者可以通过将受保护文件的路径名作为参数提供给此方法来访问该文件。

```java
private void privilegedMethod(final String filename)
    throws FileNotFoundException {
  try {
    FileInputStream fis =
        (FileInputStream) AccessController.doPrivileged(
            new PrivilegedExceptionAction() {
              public FileInputStream run() throws FileNotFoundException {
                return new FileInputStream(filename);
              }
            });
    // do something with the file and then close it
  } catch (PrivilegedActionException e) {
    // forward to handler
  }
}
```

### 合规解决方案（输入验证）

此合规解决方案调用 cleanAFilenameAndPath() 方法来清理恶意输入。清理方法成功完成表示输入是可接受的，可以执行 doPrivileged() 块。

```java
private void privilegedMethod(final String filename)
    throws FileNotFoundException {
  final String cleanFilename;
  try {
    cleanFilename = cleanAFilenameAndPath(filename);
  } catch (/* exception as per spec of cleanFileNameAndPath */) {
    // log or forward to handler as appropriate based on specification
    // of cleanFileNameAndPath
  }
  try {
    FileInputStream fis =
        (FileInputStream) AccessController.doPrivileged(
            new PrivilegedExceptionAction() {
                public FileInputStream run() throws FileNotFoundException {
                    return new FileInputStream(cleanFilename);
                }
            });
    // do something with the file and then close it
  } catch (PrivilegedActionException e) {
    // forward to handler
  }
}
```

此方法的一个潜在缺点是，编写有效的清理方法可能比较困难。此方法的一个好处是，它与*污点分析*配合使用效果良好（有关本规则的自动化检测部分）。有关如何执行安全文件操作的更多信息，请参见规则 FIO00-J。

### 合规解决方案（内置文件名和路径）

对受污染输入进行清理始终存在数据未被完全清理的风险。文件和路径名等效以及目录遍历都是源于对路径和文件名输入清理不当的常见漏洞示例（参见规则 IDS02-J）。要求非特权用户访问任意受保护文件（或其他资源）的设计始终值得怀疑。请考虑替代方案，例如使用硬编码的资源名称，或仅允许用户从间接映射到资源名称的选项列表中进行选择。

此合规解决方案既显式硬编码了文件名，又将特权块中使用的变量限制在同一方法中。这确保了无法通过利用特权方法加载任何恶意文件。

```java
static final String FILEPATH = "/path/to/protected/file.fn.ext";

private void privilegedMethod() throws FileNotFoundException {
    try {
        FileInputStream fis =
            (FileInputStream) AccessController.doPrivileged(
                new PrivilegedExceptionAction() {
                    public FileInputStream run() throws FileNotFoundException {
                        return new FileInputStream(FILEPATH);
                    }
                });
        // do something with the file and then close it
    } catch (PrivilegedActionException e) {
        // forward to handler and log
    }
}
```

### 风险评估

在特权操作中允许受污染的输入可能导致权限提升攻击。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | --- | --- | --- | :--- |
| SEC01-J | 高 | 可能 | 低 | P27 | L1 |

**自动化检测** 支持*污点分析*的工具可确保代码用法与第一个合规解决方案基本相似。典型的污点分析假设存在一个或多个方法，可对潜在受污染的输入进行*清理*，提供未受污染的输出（或适当的错误）。污点分析随后确保仅在 `doPrivileged()` 块中使用未受污染的数据。请注意，静态分析必然假设清理方法始终成功，而实际上情况可能并非如此。

### 相关指南

- **MITRE CWE**
  - CWE-266. 权限分配不当
  - CWE-272. 最小权限原则违反
  - CWE-732. 关键资源权限分配不当
- **Java 编程语言安全编码指南，第 3.0 版**
  - 指南 6-2. 安全调用 java.security.AccessController.doPrivileged

### 参考文献

- [API 2006] 方法 doPrivileged()
- [Gong 2003] 第 6.4 节，AccessController，和第 9.5 节，特权代码
- [Jovanovic 2006] Pixy：用于检测 Web 应用程序漏洞的静态分析工具





### SEC02-J. 不要基于不可信来源进行安全检查

基于不可信来源的安全检查可能被绕过。在执行安全检查之前，必须对任何不可信对象或参数进行防御性拷贝。拷贝操作必须是深拷贝；`clone()` 方法的实现可能产生浅拷贝，该拷贝仍可能被攻破。此外，`clone()` 方法的实现可能由攻击者提供。有关更多信息，请参见规则 OBJ06-J。

## 不符合规范的代码示例

此不符合规范的代码示例描述了 Java 1.5 `java.io` 包中的一个安全漏洞。在此版本中，`java.io.File` 不是 final 类，允许攻击者通过扩展合法的 `File` 类来提供不可信参数。以这种方式，可以重写 `getPath()` 方法，使得安全检查在第一次调用时通过，但第二次时值会改变以引用敏感文件（例如 `/etc/passwd`）。这是时间-检查，时间-使用（TOCTOU）漏洞的一个示例。

```
public RandomAccessFile openFile(final java.io.File f) {
    askUserPermission(f.getPath());
    // ...
    return (RandomAccessFile) AccessController.doPrivileged() {
        public Object run() {
            return new RandomAccessFile(f.getPath());
        }
    };
}
```

攻击者可以按如下方式扩展 `java.io.File`：

```
public class BadFile extends java.io.File {
    private int count;
    public String getPath() {
        return (++count == 1) ? "/tmp/foo" : "/etc/passwd";
    }
}
```

## 符合规范的解决方案（Final）

可以通过将 `java.io.File` 声明为 final 来缓解此漏洞。

## 符合规范的解决方案（拷贝）

此符合规范的解决方案确保尽管 `java.io.File` 对象不是 final，也可以被信任。该解决方案使用标准构造函数创建一个新的 File 对象。这确保在 File 对象上调用的任何方法都是标准库方法，而不是由攻击者提供的重写方法。

```
public RandomAccessFile openFile(java.io.File f) {
    final java.io.File copy = new java.io.File(f.getPath());
    askUserPermission(copy.getPath());
    // ...
    return AccessController.doPrivileged() {
        public Object run() {
            return new RandomAccessFile(copy.getPath());
        }
    }
}
```

请注意，使用 clone() 方法而不是 openFile() 方法会拷贝攻击者的类，这是不可取的。（请参见规则 OBJ06-J。）

## 风险评估

基于不可信来源进行安全检查可能导致检查被绕过。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SEC02-J | 高 | 可能 | 中等 | P1 | L1 |

## 相关指南

- ISO/IEC TR 24772:2010 身份验证逻辑错误 [XZO]
- MITRE CWE CWE-302. 通过假定不可变数据进行身份验证绕过
- CWE-470. 使用外部控制的输入来选择类或代码（“不安全反射”）

## 参考文献

- [Stenzberg 2006]

### SEC03-J. 在允许不可信代码加载任意类后，不要加载受信任类

程序使用的 Java 类不一定在程序启动时加载。许多 Java 虚拟机（JVM）仅在需要类时才加载它们。

如果允许不可信代码加载类，它可能具备加载受信任代码所需的敏感类的能力。如果受信任代码尚未加载这些类，后续尝试可能导致不可信类替换敏感类。因此，如果程序允许不可信代码加载类，它必须首先预加载其需要的任何敏感类。一旦正确加载，这些敏感类就不能被不可信代码替换。

## 不符合规范的代码示例（Tomcat）

此不符合规范的代码示例显示了多个版本的 Tomcat HTTP Web 服务器中存在的漏洞（在版本 6.0.20 中修复），该漏洞允许不可信 Web 应用程序覆盖系统用于处理部署在 Tomcat 实例上的其他 Web 应用程序的 web.xml、context.xml 和标签库描述符（TLD）文件的默认 XML 解析器。因此，在特定情况下，安装解析器的不可信 Web 应用程序可能查看和/或修改这些文件。

此不符合规范的代码示例显示了 org.apache.catalina.startup.ContextConfig 类中与初始化新 Digester 实例相关的代码。“Digester 通过将一系列元素嵌套模式与在解析开始前添加的 Rules 进行匹配来处理 XML 输入流” [Tomcat 2009]。初始化 Digester 的代码如下：

```
protected static Digester webDigester = null;

if (webDigester == null) {
    webDigester = createWebDigester();
}
```

createWebDigester() 方法负责创建 Digester。该方法调用 createWebXMLDigester()，后者调用 DigesterFactory.newDigester() 方法。该方法创建新的 digester 实例并将布尔标志 useContextClassLoader 设置为 true。

```
// This method exists in the class DigesterFactory and is called by
// ContextConfig.createWebXmlDigester()
// which is in turn called by ContextConfig.createWebDigester().
// webDigester finally contains the value of digester defined
// in this method.
public static Digester newDigester(boolean xmlValidation,
                                 boolean xmlNamespaceAware,
                                 RuleSet rule) {
    Digester digester = new Digester();
    // ...
    digester.setUseContextClassLoader(true);
    // ...
    return digester;
}
```

useContextClassLoader 标志由 Digester 用于决定在加载新类时使用哪个 ClassLoader。当为 true 时，它使用 WebappClassLoader，该加载器是不可信的，因为它加载各种 Web 应用程序请求的任何类。

```
public ClassLoader getClassLoader() {
    // ...
    if (this.useContextClassLoader) {
        // Uses the context class loader which was previously set
        // to the WebappClassLoader
        ClassLoader classLoader =
            Thread.currentThread().getContextClassLoader();
    }
    return classLoader;
}
```

随后，Tomcat 调用 Digester.getParser() 方法来处理 web.xml 和其他文件：

```
// Digester.getParser() calls this method.
// It is defined in class Digester
public SAXParserFactory getFactory() {
    if (factory == null) {
        // Uses WebappClassLoader
        factory = SAXParserFactory.newInstance();
    }
}

// ...
}
return (factory);
}
```

根本问题是，newInstance() 方法是代表 Web 应用程序的类加载器（即 WebappClassLoader）被调用的，并且在 Tomcat 加载其所需的所有类之前加载了类。如果 Web 应用程序已加载其自己的木马 javax.xml.parsers.SAXParserFactory，当 Tomcat 尝试访问 SAXParserFactory 时，它访问的是 Web 应用程序安装的木马 SAXParserFactory，而不是 Tomcat 依赖的标准 Java SAXParserFactory。

## 符合规范的解决方案（Tomcat）

在此符合规范的解决方案中，Tomcat 在创建 Digester 时初始化 SAXParserFactory。这保证了 SAXParserFactory 是使用容器的类加载器而不是 WebappClassLoader 构建的。

webDigester 也被声明为 final。这防止任何子类将新对象引用分配给 webDigester。（有关更多信息，请参见规则 OBJ10-J。）它还防止竞态条件，即另一个线程可能在 webDigester 完全初始化之前访问它。（有关更多信息，请参见规则 OBJ11-J。）

```
protected static final Digester webDigester = init();
protected Digester init() {
    Digester digester = createWebDigester();
    // Does not use the context ClassLoader at initialization
    digester.getParser();
    return digester;
}
```

即使 Tomcat 服务器在尝试处理 web.xml 和其他文件时继续使用 WebappClassLoader 来创建解析器实例，init() 中对 getParser() 的显式调用也确保默认解析器已在先前的初始化期间设置且不能被替换。由于这是一次性设置，未来更改解析器的尝试都是徒劳的。

请注意，Class.newInstance() 方法要求类包含无参数构造函数。如果不满足此要求，将导致运行时异常，这间接防止了安全漏洞。





## 风险评估

允许不可信代码加载类，使得不可信代码能够用木马类替换良性类。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SEC03-J | 高 | 可能 | 中等 | P12 | L1 |

## 相关指南

Java 编程语言安全编码指南，第 3.0 版 指南 6-3。安全调用依赖于直接调用者类加载器的绕过 SecurityManager 检查的标准 API

## 参考文献

- [CVE 2011] CVE-2009-0783
- [Gong 2003] 第 4.3.2 节，类加载器委派层次结构
- [JLS 2005] §4.3.2，类对象
- [Tomcat 2009] Bug ID 29936，API 类 org.apache.tomcat.util.digest.Digester，v 6.0.20 中的安全修复

### SEC04-J. 使用安全管理器检查保护敏感操作

敏感操作必须受到安全管理器检查的保护。

## 不合规代码示例

此不合规代码示例实例化一个 Hashtable 并定义 removeEntry() 方法以允许移除其条目。该方法被视为敏感，可能是因为哈希表包含敏感信息。但是，该方法是 public 且非 final 的，这使其暴露于恶意调用者。

```
class SensitiveHash {
    Hashtable<Integer,String> ht = new Hashtable<Integer,String>();
    public void removeEntry(Object key) {
        ht.remove(key);
    }
}
```

## 合规解决方案

此合规解决方案安装安全检查，以防止 Hashtable 实例中的条目被恶意移除。如果调用者缺少 java.security.SecurityPermission removeKeyPermission，则抛出 SecurityException。

```
class SensitiveHash {
    Hashtable<Integer, String> ht = new Hashtable<Integer, String>();

    void removeEntry(Object key) {
        check("removeKeyPermission");
        ht.remove(key);
    }

    private void check(String directive) {
        SecurityManager sm = System.getSecurityManager();
        if (sm != null) {
            sm.checkSecurityAccess(directive);
        }
    }
}
```

SecurityManager.checkSecurityAccess() 方法确定特定权限控制的操作是否被允许。

## 不合规代码示例 (check*())

此不合规代码示例使用 SecurityManager.checkRead() 方法检查文件系统中是否可以读取文件 schema.dtd。check*() 方法缺乏对细粒度访问控制的支持。例如，check*() 方法不足以强制执行允许读取所有 dtd 扩展名文件并禁止读取所有其他文件的策略。非 JDK 代码不得使用 check*() 方法，因为 Java 库的默认实现已经使用这些方法来保护敏感操作。

```
SecurityManager sm = System.getSecurityManager();
if (sm != null) { // check whether file may be read
    sm.checkRead("/local/schema.dtd");
}
```

## 合规解决方案 (checkPermission())

Java SE 1.2 向 SecurityManager 类添加了两个方法——checkPermission(Permission perm) 和 checkPermission(Permission perm, Object context)。

此更改的动机包括

- 消除在方法名称中硬编码检查名称的需求。
- 将检查 Java 运行时的复杂算法和代码封装在单个 checkPermission() 方法中。
- 通过子类化 Permission 类来支持引入其他权限。

单参数 checkPermission() 方法使用当前执行线程环境的上下文来执行检查。如果上下文具有本地策略文件中定义的权限，则检查成功；否则，抛出 SecurityException。

此合规解决方案展示了单参数 checkPermission() 方法，并允许读取本地目录中扩展名为 dtd 的文件。DTDPermission 是一种自定义权限，用于强制执行此级别的访问控制。即使将操作 read 的 java.io.FilePermission 授予应用程序，DTD 文件仍需接受额外的访问控制。

```
SecurityManager sm = System.getSecurityManager();
if (sm != null) { //check whether file can be read or not
DTDPermission perm = new DTDPermission("/local/", "readDTD");
sm.checkPermission(perm);
}
```

## 合规解决方案 (多线程)

偶尔，安全检查代码存在于一个上下文中（例如工作线程），而检查必须在另一个上下文中进行，例如另一个线程。在这种情况下使用两参数 checkPermission() 方法。它接受 AccessControlContext 实例作为上下文参数。有效权限仅为该上下文实例的权限，而不是两个上下文权限的交集。

单参数和双参数 checkPermission() 方法都委托给单参数 java.security.AccessController.checkPermission(Permission perm) 方法。直接调用时，此方法仅作用于当前执行上下文，因此不会取代安全管理器的双参数版本。

从不同上下文进行安全检查的更清晰方法是，使用 java.security.AccessController.getContext() 方法获取必须执行检查的执行上下文的快照，该方法返回一个 AccessControlContext 对象。AccessControlContext 类本身定义了一个 checkPermission() 方法，它封装一个上下文，而不是将当前执行上下文作为参数接受。这允许在稍后执行检查，如下例所示。

```
// Take the snapshot of the required context,
// store in acc and pass it to another context
AccessControlContext acc = AccessController.getContext();

// Accept acc in another context and invoke checkPermission() on it
acc.checkPermission(perm);
```

## 风险评估

未能在执行敏感操作的代码中强制实施安全检查，可能导致敏感数据被恶意篡改。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SEC04-J | 高 | 可能 | 中等 | P12 | L1 |

## 自动化检测

识别敏感操作需要程序员的协助；完全自动化地识别敏感操作已超出当前技术水平。

在了解哪些操作是敏感的，以及每个操作必须强制执行哪些特定安全检查的前提下，自动化工具可以合理地强制执行以下不变量：仅从已执行所需安全检查的上下文中调用敏感操作。

## 参考文献

- [API 2006]

### SEC05-J. 不要使用反射来增加类、方法或字段的可访问性

反射使 Java 程序能够分析和修改自身。特别是，程序可以发现字段变量的值并更改它们 [Forman 2005]、[Sun 2002]。Java 反射 API 包含一个方法，它允许在反射下访问通常不可访问的字段。以下代码打印 SomeClass 类对象 someObject 的所有字段的名称和值：

```
Field fields[] = SomeClass.getDeclaredFields();
for (Field field : fields) {
    if ((Modifier.isPublic(field.getModifiers())) {
        field.setAccessible(true);
    }
    System.out.print("Field: " + field.getName());
    System.out.println(", value: " + field.get(someObject));
}
```

字段可以按如下方式设置为新值：

```
String newValue = reader.readLine();
field.set(someObject, returnValue(newValue, field.getType())));
```

使用默认安全管理器时，它会阻止在反射下访问通常不可访问的字段。在这种情况下，默认安全管理器会抛出 java.security.AccessControlException。但是，可以授予带有操作 suppressAccessChecks 的 java.lang.reflect.ReflectPermission 以覆盖此默认行为。

例如，虽然通常会阻止对象访问另一个类的私有成员或调用其私有方法，但 java.lang.reflect 包所属的 API 允许对象在执行语言定义的访问检查的前提下这样做。但是，重要的是要注意，这些访问检查仅考虑直接调用者的语言级可见性。因此，不谨慎的程序员可能会为不可信调用者创造特权升级攻击的机会。

下表列出了应谨慎使用的 API [SCG 2009]。

## 反映语言检查的 API

- java.lang.Class.newInstance()
- java.lang.reflect.Constructor.newInstance()
- java.lang.reflect.Field.get*()
- java.lang.reflect.Field.set*()
- java.lang.reflect.Method.invoke()
- java.util.concurrent.atomic.AtomicIntegerFieldUpdater.newUpdater()
- java.util.concurrent.atomic.AtomicLongFieldUpdater.newUpdater()
- java.util.concurrent.atomic.AtomicReferenceFieldUpdater.newUpdater()

因为 java.lang.reflect.Field 类的 setAccessible() 和 getAccessible() 方法用于指示 JVM 覆盖语言访问检查，它们执行标准（且更严格）的安全管理器检查，因此缺乏



本规则讨论的漏洞。尽管如此，这些方法应仅在极其谨慎的情况下使用。其余的 set(*) 和 get(*) 字段反射方法仅执行语言访问检查，并且存在漏洞。

使用反射会使安全分析变得复杂，并容易引入安全漏洞。因此，在可行的情况下，程序员应避免使用反射 API。在必须使用反射时，应格外谨慎。特别是，除非类、方法和字段在不使用反射的情况下已经可访问，否则不得使用反射来提供对它们的访问。例如，除非字段已通过其他方式（如 getter 和 setter 方法）可访问和可修改，否则不允许使用反射来访问或修改字段。

本规则与规则 MET04-J 类似，但它警告不要使用反射，而非继承，来破坏可访问性。

## 不符合规范的代码示例

在此不符合规范的代码示例中，私有字段 i 和 j 可以通过 Field 对象使用反射进行修改。此外，任何类都可以通过 zeroField() 方法使用反射来修改这些字段。但是，只有类 FieldExample 可以在不使用反射的情况下修改这些字段。

- 通过为无效或不可访问的字段名称抛出异常来泄露字段名称信息。有关更多信息，请参见规则 ERR01-J。本示例通过在方法末尾捕获相关异常来符合规则 ERR01-J。
- 访问 zeroField() 可见但对攻击方法隐藏的潜在敏感数据。这种权限提升攻击在代码审查期间可能难以发现，因为正在访问的特定字段由攻击者代码中的字符串控制，而不是本地可见的源代码。

```
class FieldExample {
private int i = 3;
private int j = 4;

public String toString() {
return "FieldExample: i=" + i + ", j=" + j;
}

public void zeroIO() {
this.i = 0;
}
}
```

```
public void zeroField(String fieldName) {
try {
    Field f = this.getClass().getDeclaredField(fieldName);
    // Subsequent access to field f passes language access checks
    // because zeroField() could have accessed the field via
    // ordinary field references
    f.setInt(this, 0);
    // log appropriately or throw sanitized exception; see EXC06-J
} catch (NoSuchFieldException ex) {
    // report to handler
} catch (IllegalAccessException ex) {
    // report to handler
}
}

public static void main(String[] args) {
    FieldExample fe = new FieldExample();
    System.out.println(fe.toString());
    for (String arg : args) {
        fe.zeroField(arg);
        System.out.println(fe.toString());
    }
}
}
```

## 符合规范的解决方案（私有）

当必须使用反射时，请确保直接调用者（方法）通过将其声明为 private 或 final 而与敌对代码隔离，如本符合规范的解决方案所示。

```
class FieldExample {
// ...
private void zeroField(String fieldName) {
    // ...
}
}
```

请注意，当通过使用 java.lang.reflect.Field.setAccessible() 覆盖语言访问检查时，直接调用者甚至可以访问其他类的私有字段。因此，永远不要授予操作 suppressAccessChecks 的 ReflectPermission 权限；这可确保安全管理器阻止访问其他类私有字段的尝试。

## 符合规范的解决方案（非反射）

当类必须使用反射来提供对字段的访问时，它还必须使用非反射接口提供相同的访问。本符合规范的解决方案提供了有限的 setter 方法，授予所有调用者在不使用反射的情况下将其字段清零的能力。如果这些 setter 方法符合所有其他规则或安全策略，则使用反射也符合本规则。

```
class FieldExample {
// ...

public void zeroField(String fieldName) {
// ...
}

public void zeroI() {
this.i = 0;
}

public void zeroJ() {
this.i = 0;
}
}
```

## 不符合规范的代码示例

在此不符合规范的代码示例中，程序员的意图是阻止 Safe 包外的代码创建任意类的新实例。因此，Trusted 类使用包私有构造函数。但是，由于 API 是公共的，攻击者可以将 Trusted.class 本身作为参数传递给 create() 方法，从而绕过阻止包外代码调用包私有构造函数的语言访问检查。create() 方法返回 Trusted 类的未授权实例。

```
package Safe;
public class Trusted {
Trusted() {} // package private constructor
public static <T> T create(Class<T> c)
    throws InstantiationException, IllegalAccessException {
    return c.newInstance();
}

package Attacker;
import Safe.Trusted;

public class Attack {
    public static void main(String[] args)
        throws InstantiationException, IllegalAccessException {
        System.out.println(Trusted.create(Trusted.class)); // succeeds
    }
}
```

在存在安全管理器 s 的情况下，Class.newInstance() 方法会在以下情况抛出安全异常：(a) s.checkMemberAccess(this, Member.PUBLIC) 拒绝创建此类的新实例；或 (b) 调用者的类加载器不是当前类的类加载器的相同加载器或祖先加载器，并且调用 s.checkPackageAccess() 拒绝访问此类的包。

checkMemberAccess() 方法允许访问与调用者具有相同类加载器的公共成员和类。但是，类加载器比较通常不够充分；例如，按惯例，所有小应用程序共享相同的类加载器，因此允许恶意小应用程序在此情况下通过安全检查。

## 符合规范的解决方案（访问权限降低）

本符合规范的解决方案将 create() 方法的访问权限降低为包私有，防止包外的调用者使用该方法绕过语言访问检查来创建 Trusted 类的实例。能够使用反射创建 Trusted 类实例的调用者可以直接调用 Trusted() 构造函数。

```
package Safe;
public class Trusted {
    Trusted() {} // package private constructor
    static <T> T create(Class<T> c)
        throws InstantiationException, IllegalAccessException {
        return c.newInstance();
    }
}
```

## 符合规范的解决方案（安全管理器检查）

本符合规范的解决方案使用 getConstructors() 方法来检查作为参数提供的类是否具有公共构造函数。当存在公共构造函数时，安全问题无关紧要，因为此类构造函数即使对恶意代码也是可访问的。当不存在公共构造函数时，create() 方法使用安全管理器的 checkPackageAccess() 方法，以确保执行链中的所有调用者都有足够的权限来访问包 Safe 中定义的类及其各自的成员。

```
import java.beans.Beans;
import java.io.IOException;
package Safe;

public class Trusted {
Trusted() {}

public static <T> T create(Class<T> c)
throws InstantiationException, IllegalAccessException {
if (c.getConstructors().length == 0) { // No public constructors
SecurityManager sm = System.getSecurityManager();
if (sm != null) {
// throws an exception when access is not allowed
sm.checkPackageAccess("Safe");
}
}
return c.newInstance(); // Safe to return
}
}
```

本符合规范的解决方案的缺点是，必须授予该类反射权限，以允许调用 getConstructors()。

## 符合规范的解决方案（java.beans 包）

本符合规范的解决方案使用 java.beans.Beans API 来检查正在接收的 Class 对象是否具有任何公共构造函数。

```
public class Trusted {
Trusted() {}

public static <T> T create(Class<T> c)
throws IOException, ClassNotFoundException {
```





```
// Executes without exception only if there are public constructors
ClassLoader cl = new SafeClassLoader();
Object b = Beans.instantiate(cl, c.getName());
return c.cast(b);
}
```

Beans.instantiate() 方法仅在被实例化的类具有公共构造函数时才会成功；否则，它会抛出 IllegalAccessException。该方法使用类加载器参数以及要实例化的类的名称。与之前的合规解决方案不同，这种方法避免了对任何反射权限的需求。

## 风险评估

滥用仅针对直接调用者执行语言访问检查的 API 可能会破坏数据封装、泄露敏感信息或允许权限提升攻击。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SEC05-J | 高 | 可能 | 中等 | P1 | L1 |

## 相关指南

- Java 编程语言安全编码指南，第 3.0 版 指南 6-5。注意执行针对直接调用者的 Java 语言访问检查的标准 API

## 参考文献

- [Chan 1999] java.lang.reflect.AccessibleObject

### SEC06-J. 不要依赖 URLClassLoader 和 java.util.jar 提供的默认自动签名验证

仅当代码需要提升的权限来执行一项或多项任务时，才应对其签名。有关更多信息，请参见规则 ENV00-J。

例如，小程序被禁止与除其来源主机以外的任何主机建立 HTTP 连接。当小程序需要与外部主机建立 HTTP 连接以下载插件或扩展时，其供应商可能会提供签名代码，而不是强制用户任意分配其所需的权限。因为执行提升权限的签名代码可能非常危险，验证其来源的真实性至关重要。

基于 Java 的技术通常使用 Java 存档（JAR）功能来打包文件，以实现与平台无关的部署。例如，JAR 文件是 Enterprise JavaBeans (EJB)、MIDlets (J2ME) 和 WebLogic Server J2EE 应用程序的首选分发方式。Java Web Start 提供的点击式安装也依赖 JAR 文件格式进行打包。供应商在需要时会对其 JAR 文件进行签名。这证明了代码的真实性，但不能保证代码的安全性。

根据 Java 教程 [Tutorials 2008]：

如果你要创建将要签名的小程序代码，则需要将其放在 JAR 文件中。如果你创建的应用程序代码可能会因在安全管理器下运行而受到类似限制，情况亦然。之所以需要 JAR 文件，是因为当策略文件指定由特定实体签名的代码被允许执行一项或多项操作（例如特定的文件读取或写入）时，代码预期来自签名的 JAR 文件。（“签名代码”一词是“出现在已签名 JAR 文件中的类文件中的代码”的简称。）

客户端代码可能缺乏对代码签名的编程检查。例如，URLClassLoader 及其子类的实例以及 java.util.jar 会自动验证签名 JAR 文件的签名。开发人员实现的自定义类加载器可能缺少此检查。此外，即使在 URLClassLoader 的情况下，自动验证也会执行完整性检查；它无法对加载的类进行身份验证，因为该检查使用 JAR 中包含的公钥而不验证该公钥。合法的 JAR 文件可能会被包含不同公钥以及相应修改的摘要值的恶意 JAR 文件所替换。

默认自动签名验证过程仍可使用，但不够充分。使用默认自动签名验证过程的系统必须执行其他检查，以确保签名正确（例如，将其与已知受信任的签名进行比较）。

### 不合规代码示例

此不合规代码示例演示了 JarRunner 应用程序，可用于动态执行驻留在 JAR 文件中的特定类（The Java Tutorials [Tutorials 2008] 中类的精简版本）。它创建了一个 JarClassLoader，用于通过不受信任的网络（例如 Internet）加载应用程序更新、插件或补丁。用于获取代码的 URL 指定为第一个参数（例如，http://www.securecoding.org/software-updates.jar）；任何其他参数指定要传递给加载的类的参数。JarRunner 使用反射来调用加载的类的 main() 方法。不幸的是，默认情况下，JarClassLoader 使用 JAR 文件中包含的公钥来验证签名。

```java
public class JarRunner {
    public static void main(String[] args)
        throws IOException, ClassNotFoundException,
        NoSuchMethodException, InvocationTargetException {
        URL url = new URL(args[0]);

        // Create the class loader for the application jar file
        JarClassLoader cl = new JarClassLoader(url);

        // Get the application's main class name
        String name = cl.getMainClassName();

        // Get arguments for the application
        String[] newArgs = new String[args.length - 1];
        System.arraycopy(args, 1, newArgs, 0, newArgs.length);

        // Invoke application's main class
        cl.invokeClass(name, newArgs);
    }
}

final class JarClassLoader extends URLClassLoader {
    private URL url;

    public JarClassLoader(URL url) {
        super(new URL[] { url });
        this.url = url;
    }

    public String getMainClassName() throws IOException {
        URL u = new URL("jar:" + url + "!/");
        JarURLConnection uc = (JarURLConnection) u.openConnection();
        Attributes attr = uc.getMainAttributes();
        return attr != null ?
            attr.getValue(Attributes.Name.MAIN_CLASS) : null;
    }

    public void invokeClass(String name, String[] args)
        throws ClassNotFoundException, NoSuchMethodException,
        InvocationTargetException {
        Class c = loadClass(name);
        Method m = c.getMethod("main", new Class[] { args.getClass() });
        m.setAccessible(true);
        int mods = m.getModifiers();
        if (m.getReturnType() != void.class || !Modifier.isStatic(mods) ||
            !Modifier.isPublic(mods)) {
            throw new NoSuchMethodException("main");
        }
        try {
            m.invoke(null, new Object[] { args });
        } catch (IllegalAccessException e) {
            System.out.println("Access denied");
        }
    }
}
```

### 合规解决方案 (jarsigner)

用户可以（但通常不会）在命令行中显式检查 JAR 文件签名。这可能是需要手动安装 JAR 文件的程序的充分解决方案。任何恶意篡改都会在使用 -verify 选项调用 jarsigner 工具时导致 SecurityException。

```
jarsigner -verify signed-updates-jar-file.jar
```

### 合规解决方案 (证书链)

当本地系统无法可靠地验证签名时，调用程序必须通过从正在加载的类的 Code-Source 获取证书链并检查任何证书是否属于受信任的签名者（其证书已事先安全获取并存储在本地密钥库中）来以编程方式验证签名。此合规解决方案演示了 invokeClass() 方法所需的修改。

```java
public void invokeClass(String name, String[] args)
    throws ClassNotFoundException, NoSuchMethodException,
    InvocationTargetException, GeneralSecurityException,
    IOException {
    Class c = loadClass(name);
    Certificate[] certs =
        c.getProtectionDomain().getCodeSource().getCertificates();
    if (certs == null) {
        // return, do not execute if unsigned
        System.out.println("No signature!");
        return;
    }
    KeyStore ks = KeyStore.getInstance("JKS");
    ks.load(new FileInputStream(System.getProperty(
        "user.home") + File.separator + "keystore.jks"),
        "loadkeystorepassword".toCharArray());
    // user is the alias
    Certificate pubCert = ks.getCertificate("user");
    // check with the trusted public key, else throws exception
    certs[0].verify(pubCert.getPublicKey());
}
```

由于 invokeClass() 方法现在在其 throws 子句中有两个额外的异常，因此 main() 方法中的 catch 块必须相应更改。

URLClassLoader 及其所有子类默认仅获得足够的权限，以与创建 URLClassLoader 对象时指定的 URL 进行交互。这意味着加载的代码只能与指定的主机进行交互。然而，这无法完全降低风险，因为加载的代码可能已获得允许执行其他敏感操作（例如更新现有本地 JAR 文件）的权限。

### 风险评估

无论是手动还是以编程方式，未能验证数字签名都可能导致执行恶意代码。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| SEC06-J | 高 | 可能 | 中等 | P1 | L1 |

### 自动化检测

在完全通用的情况下，自动化检测不可行。然而，类似于 Design Fragments [Fairbanks 07] 的方法可以帮助程序员和静态分析工具。

### 相关指南

- ISO/IEC TR 24772:2010 签名验证不当 [XZR]
- MITRE CWE CWE-300. 非端点可访问的通道（又称“中间人”）





- CWE-319. 敏感信息明文传输
- CWE-494. 未经完整性检查的代码下载
- CWE-347. 加密签名验证不当

## 参考文献

- [API 2006]
- [Bea 2008]
- [Eclipse 2008] JAR签名与签名捆绑包及防范恶意代码
- [Fairbanks 2007]
- [Flanagan 2005] 第24章，java.util.jar包
- [Gong 2003] 12.8.3，jarsigner
- [Halloway 2001]
- [JarSpec 2008] 签名验证
- [Oaks 2001] 第12章，数字签名，已签名类
- [Muchow 2001]
- [Tutorials 2008] JarRunner类，课程：用于安全代码和文件交换的API和工具使用以及验证已签名JAR文件

### SEC07-J. 编写自定义类加载器时调用超类的getPermissions()方法

当自定义类加载器必须重写getPermissions()方法时，实现必须在向代码源分配任意权限之前，通过显式调用超类的getPermissions()方法来咨询默认系统策略。忽略超类getPermissions()的自定义类加载器可能会以提升的特权加载不受信任的类。

### 不合规代码示例

此不合规代码示例展示了扩展URLClassLoader类的自定义类加载器片段。它重写了getPermissions()方法，但不调用其超类更严格的getPermissions()方法。因此，使用此自定义类加载器定义的类的权限与系统策略文件中指定的权限完全独立。实际上，该类的权限会覆盖它们。

```
protected PermissionCollection getPermissions(CodeSource cs) {
    PermissionCollection pc = new Permissions();
    // allow exit from the VM anytime
    pc.add(new RuntimePermission("exitVM"));
    return pc;
}
```

### 合规解决方案

在此合规解决方案中，getPermissions()方法调用super.getPermissions()。因此，默认系统安全策略被应用，此外还应用自定义策略。

```
protected PermissionCollection getPermissions(CodeSource cs) {
    PermissionCollection pc = super.getPermissions(cs);
    // allow exit from the VM anytime
    pc.add(new RuntimePermission("exitVM"));
    return pc;
}
```

### 风险评估

在定义自定义类加载器时未能咨询默认系统策略违反了防御性编程的原则，并可能导致定义具有非预期权限的类。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 等级 |
|---|---|---|---|---|---|
| SEC07-J | 高 | 可能 | 低 | P18 | L1 |

### 自动化检测

可以使用FindBugs风格的启发式检查器发现对此规则的违规。与所有启发式检查一样，实现低误报率至关重要。

### 参考文献

- [API 2006] 类ClassLoader
- [Oaks 2001]
- [Security 2006]

### SEC08-J. 在原生方法周围定义包装器

原生方法在Java中定义，并使用C和C++等语言编写[JNI 2006]。增加的可扩展性以牺牲灵活性和可移植性为代价，因为代码不再符合Java强制执行的策略。原生方法已被用于执行平台特定操作、与旧版库代码交互以及提高程序性能[Bloch 2008]。

定义包装器方法有助于安装适当的安全管理器检查、验证传递给原生代码的参数、验证返回值、防御性复制可变输入以及清理不受信任的数据。因此，每个原生方法必须是私有的，并且只能由包装器方法调用。

### 不合规代码示例

在此不合规代码示例中，nativeOperation()方法既是原生的又是公共的；因此，不受信任的调用者可以调用它。原生方法调用会绕过安全管理器检查。

此示例包括doOperation()包装器方法，它调用nativeOperation()原生方法但未提供输入验证或安全检查。

```
public final class NativeMethod {

// public native method
public native void nativeOperation(byte[] data, int offset, int len);

// Wrapper method that lacks security checks and input validation
public void doOperation(byte[] data, int offset, int len) {
nativeOperation(data, offset, len);
}

static {
// load native library in static initializer of class
System.loadLibrary("NativeMethodLib");
}
}
```

### 合规解决方案

此合规解决方案将原生方法声明为私有。doOperation()包装器方法检查权限，对可变输入数组data创建防御性副本，并检查参数的范围。因此，nativeOperation()方法随后

使用安全输入进行调用。请注意，验证检查必须生成符合原生方法输入要求的输出。

```
public final class NativeMethodWrapper {

    // private native method
    private native void nativeOperation(byte[] data, int offset, int len);

    // wrapper method performs SecurityManager and input validation checks
    public void doOperation(byte[] data, int offset, int len) {
    // permission needed to invoke native method
    securityManagerCheck();

    if (data == null) {
    throw new NullPointerException();
    }

    // copy mutable input
    data = data.clone();

    // validate input
    if ((offset < 0) || (len < 0) || (offset > (data.length - len))) {
    throw new IllegalArgumentException();
    }

    nativeOperation(data, offset, len);
    }

    static {
    // load native library in static initializer of class
    System.loadLibrary("NativeMethodLib");
    }
}
```

### 异常

SEC08-EX0: 不需要安全管理器检查、参数或返回值验证，或可变输入防御性复制的原生方法（例如，标准C函数int rand(void））无需包装。

### 风险评估

未能在原生方法周围定义包装器可能会允许非特权调用者调用它们并利用原生库中固有的漏洞，例如缓冲区溢出。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 等级 |
|---|---|---|---|---|---|
| SEC08-J | 中等 | 可能 | 高 | P4 | L3 |

### 自动化检测

在完全通用的情况下，自动检测不可行。然而，类似于设计片段[Fairbanks 07]的方法可以帮助程序员和静态分析工具。

### 相关指南

- MITRE CWE
- Java编程语言安全编码指南，第3.0版
- CWE-111. 直接使用不安全的JNI
- 指南3-3. 在原生方法周围定义包装器

### 参考文献

- [Fairbanks 2007]
- [JNI 2006]
- [Liang 1997]
- [Macgregor 1998] 第2.2.3节，接口和架构

本页故意留空

## 运行时环境（ENV）

### 规则

| 规则 | 页码 |
| :--- | :--- |
| ENV00-J. 不要对仅执行非特权操作的代码进行签名 | 604 |
| ENV01-J. 将所有安全敏感代码放在单个JAR中并对其签名和密封 | 606 |
| ENV02-J. 不要信任环境变量的值 | 610 |
| ENV03-J. 不要授予危险的权限组合 | 613 |
| ENV04-J. 不要禁用字节码验证 | 617 |
| ENV05-J. 不要部署可被远程监控的应用程序 | 618 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 等级 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ENV00-J | 高 | 可能 | 中等 | P12 | L1 |
| ENV01-J | 高 | 可能 | 中等 | P12 | L1 |
| ENV02-J | 低 | 很可能 | 低 | P9 | L2 |
| ENV03-J | 高 | 很可能 | 低 | P27 | L1 |
| ENV04-J | 高 | 很可能 | 低 | P27 | L1 |
| ENV05-J | 高 | 可能 | 低 | P18 | L1 |

### ENV00-J. 不要对仅执行非特权操作的代码进行签名

Java使用代码签名作为向代码授予提升特权的要求。许多安全策略允许已签名代码以提升特权运行。例如，已签名的Java小程序可以逃离默认沙箱限制。因此，用户可以向特定代码库或由特定签名者签名的所有代码授予显式权限。这种方法将安全控制权交到用户手中，用户可以选择以完全或受限权限运行应用程序。

然而，代码签名也有其自身的问题。根据Schneier [Schneier 2000]：

> 首先，用户不知道如何决定某个特定签名者是否可信。其次，仅仅因为一个组件已签名并不意味着它是安全的。第三，仅仅因为两个组件分别已签名并不意味着将它们一起使用是安全的；许多意外的有害交互可以被利用。第四，“安全”并非非黑即白的事情；存在不同程度的安全。第五，攻击证据（代码上的签名）存储在受攻击的计算机上这一事实大多无用。攻击者可以在攻击期间删除或修改签名，或者简单地重新格式化存储签名的驱动器。

代码签名被用来验证代码的来源以及验证代码的完整性。它依赖于认证机构（CA）来确认主体签名者的身份。不应期望天真的用户理解证书和公钥基础设施（PKI）的工作原理。

用户通常将数字签名与代码执行的安全性联系起来，信任代码不会对他们造成伤害。问题在于当已签名代码中发现漏洞时。由于许多系统被配置为永久信任某些签名组织，因此当下载由受信任组织签名的内容时，这些系统无法通知其用户，即使该内容包含漏洞。攻击者可以向用户提供合法签名的易受攻击内容，意图利用该内容。

例如，考虑已签名的Java小程序。当证书被验证时，在广泛使用的平台上，用户会看到一个安全对话框，其中选项“始终信任来自发布者的内容”默认被选中。该对话框主要询问



### 异常

ENV00-J-EX1: 拥有内部 PKI 并将代码签名用于内部开发活动（例如，促进代码签入和跟踪开发者活动）的组织可以对非特权代码进行签名。此代码库不应迁移到生产环境。内部签名使用的密钥必须与用于签署对外提供代码的密钥不同。

### 风险评估

对非特权代码进行签名违反了最小权限原则，因为它可以绕过小程序和 JNLP 应用程序安全策略中定义的安全限制，例如。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ENV00-J | 高 | 可能 | 中等 | P12 | L1 |

### 自动化检测

检测哪些代码应被视为特权或敏感需要程序员协助。以已识别的特权代码为起点，自动化工具可以计算从该点可调用的所有代码的闭包。此类工具可以合理地确定签名代码集是否既包含该完整闭包，又排除所有其他代码。

### 相关指南

ISO/IEC TR 24772:2010 遵循最小权限原则 [XYN]

### 参考文献

- [Dormann 2008]
- [McGraw 1999]
- [Schneier 2000]

## 附录 C，仅对特权代码进行签名

### ENV01-J. 将所有安全敏感代码放在单个 JAR 中并对其签名和密封

在 Java SE 6 和 Java SE 7 中，特权代码必须使用 AccessController 机制，或者由用户信任的所有者（或提供者）签名。如果特权代码直接或间接调用另一个包中的代码，攻击者可能会将特权代码与恶意代码关联。受信任的 JAR 文件通常包含本身不需要提升权限但依赖于特权代码的代码；此类代码称为安全敏感代码。如果攻击者能够将安全敏感代码与恶意代码关联，则可能会无意中导致错误行为。这称为混合匹配攻击。

执行不受信任的代码会导致权限丢失。当受信任代码调用不受信任的代码，而该代码尝试执行安全策略未授予权限的某些操作时，该操作不被允许。但是，特权代码可能使用存在于不受信任容器中的类，且该类仅允许非特权操作。如果攻击者将不受信任容器中的类替换为恶意实现，则受信任代码可能会检索到错误结果，并导致特权代码按攻击者的意图表现不当。

根据 Java API [EMA 2008]：

> JAR 中密封的包指定该包中定义的所有类必须来自同一个 JAR。否则，将抛出 SecurityException。

密封 JAR 文件会自动强制执行将特权代码保持在一起的要求。此外，尽量减少类及其成员的可访问性也很重要（参见规则 OBJ02-J）。

### 不符合规范的代码示例（特权代码）

此不符合规范的代码示例包含一个 doPrivileged() 块，并调用在不同的不受信任 JAR 文件中的类中定义的方法。

```
package trusted;
import untrusted.RetValue;
public class MixMatch {
  private void privilegedMethod() throws IOException {
    try {
        AccessController.doPrivileged(
            new PrivilegedExceptionAction<FileInputStream>() {
                public FileInputStream run() throws FileNotFoundException {
                    final FileInputStream fis = new FileInputStream("file.txt");
                    try {
                        RetValue rt = new RetValue();
                        if (rt.getValue() == 1) {
                            // do something with sensitive file
                        } finally {
                            fis.close();
                        }
                    }
                };
            } catch (PrivilegedActionException e) {
                // forward to handler and log
            }
        }

        public static void main(String[] args) throws IOException {
            MixMatch mm = new MixMatch();
            mm.privilegedMethod();
        }
    }

// In another JAR file:
package untrusted;

class RetValue {
    public int getValue() {
        return 1;
    }
}
```

攻击者可以提供 RetValue 类的实现，使特权代码使用错误的返回值。尽管 MixMatch 类仅由受信任的签名代码组成，但攻击者仍可以通过恶意部署包含不受信任的 RetValue 类的有效签名 JAR 文件来导致此行为。

此示例几乎违反了规则 SEC01-J，但并未违反。相反，它在其 doPrivileged() 块中允许潜在受污染的代码，这是一个类似的问题。

### 不符合规范的代码示例（安全敏感代码）

此不符合规范的代码示例通过将 RetValue 类的使用移到 doPrivileged() 块之外，改进了前一个示例。

```
package trusted;

import untrusted.RetValue;

public class MixMatch {
    private void privilegedMethod() throws IOException {
        try {
            final FileInputStream fis = AccessController.doPrivileged(
                new PrivilegedExceptionAction<FileInputStream>() {
                    public FileInputStream run() throws FileNotFoundException {
                        return new FileInputStream("file.txt");
                    }
                }
            );
            try {
                RetValue rt = new RetValue();
                if (rt.getValue() == 1) {
                    // do something with sensitive file
                }
                finally {
                    fis.close();
                }
            } catch (PrivilegedActionException e) {
                // forward to handler and log
            }
        }
    }

    public static void main(String[] args) throws IOException {
        MixMatch mm = new MixMatch();
        mm.privilegedMethod();
    }
}

// In another JAR file:
package untrusted;

class RetValue {
    public int getValue() {
        return 1;
    }
}
```

尽管 RetValue 类仅在 doPrivileged() 块之外使用，但 RetValue.getValue() 的行为会影响在 doPrivileged() 块中打开的文件上操作的安全敏感代码的行为。因此，攻击者仍可以使用 RetValue 的恶意实现来利用安全敏感代码。

### 符合规范的解决方案

此符合规范的解决方案将所有安全敏感代码合并到同一个包和同一个 JAR 文件中。它还将 getValue() 方法的可访问性降低到包私有。密封包是防止攻击者插入任何流氓类所必需的。

```
package trusted;
public class MixMatch {
// ...
}
// In the same signed & sealed JAR file:
package trusted;
class RetValue {
int getValue() {
return 1;
}
}
```

要密封包，请在 JAR 文件的清单文件头中使用 sealed 属性，如下所示。

```
Name: trusted/ // package name
Sealed: true // sealed attribute
```

### 异常

ENV01-J-EX0: 独立的特权代码组及其关联的安全敏感代码（以下简称“组”）可以放置在单独的密封包中，甚至放置在单独的 JAR 文件中，但需满足以下启用条件：

- 这些独立组中的任何一个组中的代码都不得对任何其他组中的任何代码具有动态或静态依赖。这意味着来自一个组的代码不能调用任何其他组中的代码，无论是直接还是间接调用。





- 任何单个组的所有代码都包含在一个或多个密封包中。
- 任何单个组的所有代码都包含在一个签名的JAR文件中。

### 风险评估

未能将所有特权代码放在同一个包中并密封该包，可能导致混合匹配攻击。

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| ENV01-J | 高 | 可能 | 中等 | P12 | L1 |

**自动化检测** 检测应被视为特权或敏感的代码需要程序员协助。以已识别的特权代码为起点，自动化工具可以计算从该点可调用的所有代码的闭包。此类工具可以合理地确定该闭包中的所有代码是否存在于单个包中。进一步检查该包是否密封也是可行的。

### 相关指南

MITRE CWE CWE-349. 与受信任数据一起接受多余的非受信任数据

### 参考文献

- [API 2006]
- [McGraw 1999] 规则7. 如果必须对代码进行签名，请将其全部放入一个存档文件中
- [Ware 2008]

### ENV02-J. 不要信任环境变量的值

环境变量和系统属性都提供键与其对应值之间的用户定义映射，并可用于将这些值从环境传递到进程。根据Java API [API 2006] java.lang.System类文档：

环境变量具有更全局的效果，因为它们对定义它们的进程的所有后代可见，而不仅仅是直接的Java子进程。它们在不同操作系统上可能具有微妙不同的语义，例如大小写不敏感。出于这些原因，环境变量更可能产生意外的副作用。最好尽可能使用系统属性。当需要全局效果，或外部系统接口要求环境变量（例如PATH）时，应使用环境变量。

在比其环境更受信任的域中执行的程序必须假设环境变量的值是不可信的，并且在使用前必须对任何环境变量值进行清理和验证。

系统属性的默认值由Java虚拟机（JVM）在启动时设置，可以被视为受信任的。但是，它们可能被来自不可信来源（例如配置文件）的属性覆盖。来自不可信来源的系统属性在使用前必须进行清理和验证。

《Java教程》[Campione 1996] 说明：

为了最大化可移植性，当同一值在系统属性中可用时，绝不要引用环境变量。例如，如果操作系统提供用户名，它将始终可用于系统属性 user.name。

实际上，依赖环境变量不仅仅是可移植性问题。攻击者可以使用诸如 java.lang.ProcessBuilder 类之类的机制，基本上控制进入程序的所有环境变量。

因此，当环境变量包含通过其他方式（包括系统属性）可用的信息时，不得使用该环境变量。最后，在没有适当验证的情况下不得使用环境变量。

### 不符合规范的代码示例

此不符合规范的代码示例尝试使用环境变量获取用户名。

```
String username = System.getenv("USER");
```

首先，这是一个可移植性问题。《Java教程》[Campione 1996] 进一步建议：

环境变量的使用方式也各不相同。例如，Windows 在名为 USERNAME 的环境变量中提供用户名，而 UNIX 实现可能在 USER、LOGNAME 或两者中提供用户名。

其次，攻击者可以将 USER 环境变量设置为任意自己选择的值来执行此程序。以下代码示例在 POSIX 平台上正是这样做的：

```
public static void main(String args[]) {
if (args.length == 1) {
System.err.println("Please supply a user name as the argument");
}
return;
}
String user = args[0];
ProcessBuilder pb = new ProcessBuilder();
pb.command("/usr/bin/printenv");
Map<String,String> environment = pb.environment();
environment.put("USER", user);
pb.redirectErrorStream(true);
try {
    Process process = pb.start();
    InputStream in = process.getInputStream();
    int c;
    while ((c = in.read()) != -1) {
        System.out.print((char) c);
    }
    int exitVal = process.waitFor();
} catch (IOException x) {
    // forward to handler
} catch (InterruptedException x) {
    // forward to handler
}
}
```

此程序运行 POSIX /usr/bin/printenv 命令，该命令打印出所有环境变量及其值。它接受一个单一参数字符串，并将 USER 环境变量设置为该字符串。printenv 程序随后的输出将指示 USER 环境变量已设置为请求的字符串。

### 符合规范的解决方案

此符合规范的解决方案使用 user.name 系统属性获取用户名：Java虚拟机（JVM）在初始化时将此系统属性设置为正确的用户名，即使 USER 环境变量已设置为错误值或缺失。

```
String username = System.getProperty("user.name");
```

### 风险评估

如果未正确清理，不可信的环境变量可为注入和其他攻击提供数据。

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| ENV02-J | 低 | 可能 | 低 | P9 | L2 |

### 参考文献

- [API 2006]
- [Campione 1996]

### ENV03-J. 不要授予危险的权限组合

某些权限组合可能会产生显著的能力增加，不应授予。其他权限应仅授予特殊代码。

### AllPermission

权限 java.security.AllPermission 向代码授予所有可能的权限。此功能的加入是为了在常规测试期间以及当一组代码完全受信任时，减少管理大量权限的负担。代码通常通过安全策略文件被授予 AllPermission；也可以以编程方式将 AllPermission 与 ProtectionDomain 关联。此权限在生产环境中很危险。绝不要将 AllPermission 授予不可信代码。

### ReflectPermission, suppressAccessChecks

在目标 suppressAccessChecks 上授予 ReflectPermission 时，当允许的类尝试操作另一个类的包私有、受保护或私有成员时，会抑制所有标准Java语言访问检查。因此，允许的类可以获得检查任意类的任何字段或调用任何方法的权限 [Reflect 2006]。因此，绝不要将目标 suppressAccessChecks 的 ReflectPermission 授予。

根据Java SE 6开发工具包中的技术说明《权限》[Permissions 2008]，ReflectPermission 部分，目标 suppressAccessChecks：

> > 警告：在将此权限授予代码之前应格外小心，因为它提供访问类中字段和调用方法的能力。这不仅包括公共字段和方法，还包括受保护和私有字段和方法。

### RuntimePermission, createClassLoader

应用于目标 createClassLoader 的权限 java.lang.RuntimePermission 授予代码创建 ClassLoader 对象的权限。这非常危险，因为恶意代码可以创建自己的自定义类加载器，并通过为类分配任意权限来加载类。自定义类加载器可以定义一个类（或 ProtectionDomain），其权限可以覆盖系统范围安全策略文件中指定的任何限制。

Java™ SE 6 开发工具包 (JDK) 中的《权限》[Permissions 2008] 说明：

这是一个授予时极其危险的权限。能够实例化自己的类加载器的恶意应用程序随后可以将自己的恶意类加载到系统中。这些新加载的类可以由类加载器放置到任何保护域中，从而自动授予这些类该域的权限。

### 不符合规范的代码示例（安全策略文件）

此不符合规范的示例向 klb 库授予 AllPermission。

```
// Grant the klb library AllPermission
grant codeBase "file:${klb.home}/j2se/home/klib.jar" {
  permission java.security.AllPermission;
};
```

权限本身在安全管理器使用的安全策略文件中指定。程序代码可以通过子类化 java.security.Permission 类或其任何子类（例如 BasicPermission）来获取权限对象。代码可以使用生成的对象将 AllPermission 授予 ProtectionDomain。

### 符合规范的解决方案

此符合规范的解决方案展示了可用于强制执行细粒度权限的策略文件。

```
grant codeBase
  "file:${klb.home}/j2se/home/klib.jar", signedBy "Admin" {
  permission java.io.FilePermission "/tmp/*", "read";
  permission java.io.SocketPermission "*", "connect";
};
```





要检查调用者是否拥有所需权限，标准 Java API 会使用如下所示的代码：

```
// Security manager check
FilePermission perm =
    new java.io.FilePermission("/tmp/JavaFile", "read");
AccessController.checkPermission(perm);
// ...
```

始终为代码分配适当的权限。当标准权限的粒度不足时，定义自定义权限。

### 不符合规范的代码示例（PermissionCollection）

此不符合规范的代码示例展示了在自定义类加载器中定义的重写 getPermissions() 方法。它向其加载的任何类授予目标为 suppressAccessChecks 的 java.lang.ReflectPermission。

```
protected PermissionCollection getPermissions(CodeSource cs) {
    PermissionCollection pc = super.getPermissions(cs);
    // permission to create a class loader
    pc.add(new ReflectPermission("suppressAccessChecks"));
    // other permissions
    return pc;
}
```

### 符合规范的解决方案

此符合规范的解决方案不会向其加载的任何类授予目标为 suppressAccessChecks 的 java.lang.ReflectPermission。

```
protected PermissionCollection getPermissions(CodeSource cs) {
    PermissionCollection pc = super.getPermissions(cs);
    // other permissions
    return pc;
}
```

### 例外情况

ENV03-EX0：可能需要向受信任的库代码授予 AllPermission，以便回调按预期工作。例如，向可选 Java 包（扩展库）授予 AllPermission 是常见做法，也是可以接受的：

```
// Standard extensions extend the core platform
// and are granted all permissions by default
grant codeBase "file:${java.ext.dirs}/*" {
    permission java.security.AllPermission;
};
```

### 风险评估

向不可信代码授予 AllPermission 允许其执行特权操作。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ENV03-J | 高 | 可能 | 低 | P27 | L1 |

**自动检测** 对危险权限潜在用途的静态检测是一项简单的搜索。自动确定此类用途的正确性是不可行的。

**相关漏洞** CVE-2007-5342 描述了 Apache Tomcat 5.5.9 到 5.5.25 以及 6.0.0 到 6.0.15 中的一个漏洞。JULI 日志组件中使用的安全策略未能限制 Web 应用程序的某些权限。攻击者可以修改 org.apache.juli1.FileHandler 处理程序中的日志级别、目录或前缀属性，从而修改日志配置选项并覆盖任意文件。

### 相关指南

MITRE CWE CWE-732。关键资源的权限分配不正确

### 参考文献

- [API 2006] 类 AllPermission、ReflectPermission、RuntimePermission
- [Gong 2003]
- [Long 2005] 第 2.5 节，反射
- [Permissions 2008] 第 ReflectPermission 节
- [Reflect 2006]
- [Security 2006] 安全架构，第 RuntimePermission 节

### ENV04-J. 不要禁用字节码验证

当 Java 源代码被编译时，它会被转换为字节码，保存到一个或多个类文件中，并由 JVM 执行。Java 类文件可能在一台机器上编译并在另一台机器上执行。生成正确的类文件被称为 *符合规范*。当 JVM 加载类文件时，它无法知道该类文件是否符合规范。该类文件可能由其他进程创建，或者攻击者可能篡改了符合规范的类文件。

Java 字节码验证器是 JVM 的一个内部组件，负责检测不符合规范的 Java 字节码。它确保类文件采用正确的 Java 类格式，避免非法类型转换，操作数栈下溢不可能发生，并且每个方法最终都会从操作数栈中移除该方法推入的所有内容。

用户通常假设从可信来源获得的 Java 类文件是符合规范的，因此可以安全执行。这种信念可能会错误地导致他们认为字节码验证对于此类类是多余的活动。因此，他们可能会禁用字节码验证，从而破坏 Java 的安全性和安全保证。字节码验证器不得被禁用。

### 不符合规范的代码示例

字节码验证过程默认运行。JVM 命令行上的 `-Xverify:none` 标志会禁用验证过程。此不符合规范的代码示例使用该标志来禁用字节码验证。

```
java -Xverify:none ApplicationName
```

### 符合规范的解决方案

大多数 JVM 实现默认执行字节码验证；动态类加载期间也会执行该操作。

在命令行上指定 `-Xverify:all` 标志要求 JVM 启用字节码验证（即使原本会被禁用），如本符合规范的解决方案所示。

```
java -Xverify:all ApplicationName
```

### 例外情况

ENV04-J-EX0：在 Java 2 系统上，原始类加载器被允许省略对从引导类路径加载的类进行字节码验证。这些系统类通过平台和文件系统保护进行保护，而不是通过字节码验证过程。

### 风险评估

字节码验证确保字节码包含 Java 语言规范要求的许多安全检查。省略验证步骤可能允许执行不安全的 Java 代码。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ENV04-J | 高 | 可能 | 低 | P27 | L1 |

**自动检测** 一般情况下，对该规则的静态检查是不可行的。

### 参考文献

- [Oaks 2001] 字节码验证器
- [Pistoia 2004] 第 7.3 节，类文件验证器

### ENV05-J. 不要部署可被远程监控的应用程序

Java 提供了多个 API，允许外部程序监控正在运行的 Java 程序。这些 API 还允许不同主机上的程序远程监控 Java 程序。此类功能对于调试程序或微调其性能非常方便。但是，如果在启用远程监控的情况下在生产环境中部署 Java 程序，攻击者可以连接到 JVM 并检查其行为和数据，包括可能敏感的信息。攻击者还可以控制程序的行为。因此，在生产环境中运行 Java 程序时，必须禁用远程监控。

### JVM 工具接口 (JVMTI)

Java 5 引入了 JVM 工具接口 (JVMTI) [Sun 2004d]，取代了 JVM 分析器接口 (JVMPI) 和 JVM 调试接口 (JVMDI)，后两者现已弃用。

JVMTI 包含大量设施，用于了解正在运行的 JVM 的内部情况，包括用于监控和修改正在运行的 Java 程序的设施。这些设施相当低级，需要使用 Java 本机接口 (JNI) 和 C 语言编程。但是，它们提供了访问通常不可访问字段的机会。此外，还有可以更改正在运行的 Java 程序行为的设施（例如，线程可以被挂起或停止）。JVMTI 分析工具还可以测量线程执行所需的时间，使应用程序易受时序攻击。

JVMTI 通过与正在运行的 JVM 通信的代理来工作。这些代理必须在 JVM 启动时加载，通常通过命令行选项 –agentlib: 或 –agentpath: 指定。但是，代理可以在环境变量中指定，尽管在安全是关注点时可以禁用此功能。JVMTI 始终处于启用状态，JVMTI 代理可以在默认安全管理器下运行，无需授予任何权限。

### Java 平台调试器架构 (JPDA)

Java 平台调试器架构 (JPDA) 基于 JVMTI，并在 Java 系统运行时提供高级调试设施 [JPDA 2004]。

JPDA 设施与反射 API 类似，该 API 在规则 SEC05-J 中有所描述。

具体来说，JPDA 提供获取和设置字段及数组值的方法。不强制执行访问控制，因此即使是私有字段的值也可以通过 JPDA 由远程进程设置。

在默认安全管理器下进行调试必须授予各种权限。以下策略文件用于在默认安全管理器下运行 JPDA Trace 演示：

```
grant {
  permission java.io.FilePermission "traceoutput.txt", "read,write";
  permission java.io.FilePermission "C:/Program Files/Java/jdk1.5.0_04/jre/tools.jar", "read";
  permission java.io.FilePermission "C:/Program", "read,execute";
  permission java.lang.RuntimePermission "modifyThread";
  permission java.lang.RuntimePermission "modifyThreadGroup";
  permission java.lang.RuntimePermission "accessClassInPackage.sun.misc";
  permission java.lang.RuntimePermission "loadLibrary.dt_shmem";
  permission java.util.PropertyPermission "java.home", "read";
  permission java.net.SocketPermission "<localhost>", "resolve";
  permission com.sun.jdi.JDIPermission "virtualMachineManager";
};
```

由于 JPDA 支持远程调试，远程主机可以访问调试器。攻击者可以利用此功能研究敏感信息或修改正在运行的 Java 应用程序的行为，除非启用了适当的保护。安全管理器可以确保只有已知的受信任主机才能获得使用调试器接口的权限。

### Java SE 监控和管理功能

Java 包含用于监控和管理 JVM 的大量设施 [JMX 2006]。具体来说，Java 管理扩展 (JMX) API 使监控和控制类加载、线程状态和堆栈跟踪、死锁检测、内存使用、垃圾回收、操作系统信息及其他操作成为可能 [Sun 2004a]。它还具有用于日志监控和管理的设施。





Java SE 监控和管理功能分为四大类：

- JMX 技术：此技术充当本地和远程监控与管理的底层接口。
- JVM 的插桩：这些设施基于 JMX 规范，可开箱即用地监控和管理 JVM。
- 监控和管理 API：这些设施使用 java.lang.management 包提供监控和管理接口。应用程序可以使用此包来监控自身，或允许符合 JMX 技术的工具对其进行监控和管理。
- 监控和管理工具：JConsole 等工具实现 JMX 接口以提供监控和管理设施。

这些设施可以本地（运行 JVM 的机器上）或远程使用。启动 JVM 时，本地监控和管理默认处于启用状态；远程监控和管理则不是。要远程监控和管理 JVM，必须在启动时设置各种系统属性（可以在命令行或配置文件中设置）。

启用远程监控和管理时，访问默认受密码控制。但是，可以禁用密码控制。禁用密码身份验证是不安全的，因为任何能够发现 JMX 服务正在监听的端口号的用户都可以监控和控制 JVM 上运行的 Java 应用程序 [JMXG 2006]。

JVM 远程监控和管理设施默认使用安全通信通道（安全套接字层 [SSL]）。但是，如果攻击者在合法的 RMI 注册服务器启动之前，在被监控机器上启动一个虚假的远程方法调用（RMI）注册服务器，则 JMX 密码可能会被截获。此外，在使用远程监控和管理时可以禁用 SSL，这同样可能危及安全。有关更多详细信息和缓解策略，请参阅《Java SE 监控和管理指南》[JMXG 2006]。

还有机制要求对远程服务器进行适当的身份验证。但是，用户可能会启用远程监控和管理但不启用任何安全性来启动 JVM；这将使 JVM 暴露在外部攻击之下。虽然意外启用远程监控和管理的可能性不大，但用户可能没有意识到，启动这样启用且没有任何安全性的 JVM 可能会使其 JVM 暴露于攻击之中。

如果被利用，监控和管理设施可能会严重危及 Java 应用程序的安全性。例如，攻击者可以获取已加载类数量和运行线程数、线程状态以及活动线程跟踪、系统属性、VM 参数和内存消耗等信息。

## 不合规代码示例 (JVMTI)

在此不合规代码示例中，JVMTI 通过与运行中的 JVM 通信的代理来工作。这些代理通常通过命令行选项 `-agentlib` 或 `-agentpath` 在 JVM 启动时加载。在以下命令中，`libname` 是要加载的库的名称，而选项在启动时传递给代理。

```
${JDK_PATH}/bin/java -agentlib:libname=options ApplicationName
```

某些 JVM 允许在 JVM 已经运行时启动代理。在生产环境中这是不安全的。有关启用/禁用此功能的平台特定信息，请参阅 JVMTI 文档 [JVMTI 2006]。

支持环境变量的平台允许在该类变量中指定代理。“在安全是关注点的情况下，平台可能会禁用此功能；例如，当有效用户或组 ID 与实际 ID 不同时，参考实现会在 UNIX 系统上禁用此功能” [JVMTI 2006]。

代理可能在默认安全管理器下运行，而无需授予任何权限。虽然 JVMTI 对调试器和分析器很有用，但这种访问级别对于已部署的生产代码来说是不合适的。

## 不合规代码示例 (JPDA)

此不合规代码示例使用命令行参数调用 JVM，以便运行中的调试器应用程序可以通过在传输地址 `mysharedmemory` 上使用共享内存监听连接来对其进行调试。

```
${JDK_PATH}/bin/java -agentlib:jdwp=transport=dt_shmem,
address=mysharedmemory ApplicationName
```

同样，命令行参数 `-Xrunjdwp`（等效于 `-agentlib`）和 `-Xdebug`（由 `jdb` 工具使用）也会启用应用程序调试。

## 不合规代码示例 (JVM 监控)

此不合规代码示例使用命令行参数调用 JVM，允许通过端口 8000 进行远程监控。当密码较弱或 SSL 协议使用不当，这可能导致安全漏洞。

```
${JDK_PATH}/bin/java
-Dcom.sun.management.jmxremote.port=8000 ApplicationName
```

## 合规解决方案

此合规解决方案在未启用任何代理的情况下启动 JVM。在生产机器上避免使用 -agentlib、-Xrunjdwp 和 -Xdebug 命令行参数。此合规解决方案还安装默认安全管理器。

```
${JDK_PATH}/bin/java -Djava.security.manager ApplicationName
```

以适合您平台的方式清除环境变量 JAVA_TOOL_OPTIONS，例如，将其设置为空字符串值。这可防止 JVMTI 代理通过此机制接收参数。命令行参数 -Xnoagent 也可用于禁用旧 Java 调试器（oldjdb）支持的调试功能。

此合规解决方案禁用远程机器的监控。默认情况下，Java 6 中启用本地监控。在早期版本中，必须设置系统属性 com.sun.management.jmxremote 才能启用本地监控。虽然可以使用不受支持的 -XX:+DisableAttachMechanism 命令行选项来禁用本地 Java 工具监控 JVM，但始终可以使用本机调试器和其他工具进行监控。幸运的是，监控工具所需的权限至少与 JVM 进程所有者拥有的权限一样多，从而降低了通过权限提升进行本地利用的威胁。

本地监控使用临时文件，并将文件权限设置为 JVM 进程所有者的权限。确保运行 JVM 的系统上已实施适当的文件保护，以便临时文件被适当访问。有关更多信息，请参阅规则 FIO03-J。

《Java SE 监控和管理指南》[JMXG 2006] 提供了进一步的建议：

> 使用 jconsole 进行本地监控对于开发和原型设计很有用。不建议在生产环境中本地使用 jconsole，因为 jconsole 本身会消耗大量系统资源。相反，应在远程系统上使用 jconsole，以将其与被监控平台隔离。

将 jconsole 移至远程系统可将其系统资源负载从生产环境中移除。

## 不合规代码示例 (远程调试)

远程调试需要使用套接字作为传输（transport=dt_socket）。远程调试还需要指定应用程序类型（server=y，其中 y 表示 JVM 是服务器并正在等待调试器应用程序连接到它）以及要监听的端口号（address=9000）。

```
${JDK_PATH}/bin/java -agentlib:jdwp=transport=dt_socket,
server=n,address=9000 ApplicationName
```

远程调试很危险，因为攻击者可以伪造客户端 IP 地址并连接到 JPDA 主机。根据攻击者在网络中的位置，他或她可以通过嗅探 JPDA 主机发送到伪造 IP 地址的网络流量来提取调试信息。

## 合规解决方案 (远程调试)

通过修改安全策略文件，仅向受信任主机授予适当权限，从而将远程调试限制在受信任主机。例如，仅为 JPDA 主机指定权限 java.net.SocketPermission，并从其他主机中删除该权限。

JPDA 主机可以充当服务器或客户端。当攻击者无法嗅探网络以确定使用 JPDA 主机的机器身份（例如，通过使用安全通道）时，请将 JPDA 主机指定为客户端，并将调试器应用程序指定为服务器，方法是将 server 参数的值更改为 n。

此合规解决方案允许 JPDA 主机连接到受信任的调试器应用程序。

```
${JDK_PATH}/bin/java -agentlib:jdwp=transport=dt_socket,
server=y,address=9000 ApplicationName
```

当有必要以启用调试的方式运行 JVM 时，避免授予应用程序不需要的权限。特别是，避免向任意主机授予套接字权限，即，省略权限 java.net.SocketPermission "*", "connect,accept"。

## 例外

ENV05-EX0: 如果可以保证本地信任边界之外的任何程序都无法访问 pro-



gram。例如，如果程序位于既完全受信任又与任何不受信任网络（包括互联网）断开连接的本地网络上，则允许远程监控。

## 风险评估

部署启用了 JVMTI、JPDA 或远程监控的 Java 应用程序可能允许攻击者监视或修改其行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| ENV05-J | 高 | 可能 | 低 | P18 | L1 |

自动检测 该规则不适合自动化静态分析。

相关漏洞 CVE-2010-4495 描述了 TIBCO ActiveMatrix 产品线中的一个漏洞，其中 JMX 连接处理中的缺陷允许远程用户执行任意代码、导致拒绝服务或获取潜在敏感信息。

## 参考文献

- [JMX 2006]
- [JMXG 2006]
- [JPDA 2004]
- [JVMTI 2006]
- [Long 2005] 第 2.6 节，JVM 工具接口；第 2.7 节，调试；第 2.8 节，监控与管理
- [Reflect 2006] 反射，Sun Microsystems, Inc. (2006)

## 第 18 章

### 杂项 (MSC)

### 规则

| 规则 | 页码 |
| --- | --- |
| MSC00-J. 使用 SSLSocket 而非 Socket 进行安全数据交换 | 626 |
| MSC01-J. 不要使用空的无限循环 | 630 |
| MSC02-J. 生成强随机数 | 632 |
| MSC03-J. 永远不要硬编码敏感信息 | 635 |
| MSC04-J. 不要泄露内存 | 638 |
| MSC05-J. 不要耗尽堆空间 | 647 |
| MSC06-J. 在迭代进行时不要修改底层集合 | 653 |
| MSC07-J. 防止单例对象多次实例化 | 657 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| --- | --- | --- | --- | --- | --- |
| MSC00-J | 中等 | 很可能 | 高 | P6 | L2 |
| MSC01-J | 低 | 不太可能 | 中等 | P2 | L3 |
| MSC02-J | 高 | 可能 | 中等 | P12 | L1 |
| MSC03-J | 高 | 可能 | 中等 | P12 | L1 |
| MSC04-J | 低 | 不太可能 | 高 | P1 | L3 |
| MSC05-J | 低 | 可能 | 中等 | P4 | L3 |
| MSC06-J | 低 | 可能 | 中等 | P4 | L3 |
| MSC07-J | 低 | 不太可能 | 中等 | P2 | L3 |

### MSC00-J. 使用 SSLSocket 而非 Socket 进行安全数据交换

程序在通过不安全通信通道传输敏感数据时，必须使用 javax.net.ssl.SSLSocket 类而非 java.net.Socket 类。SSLSocket 类提供诸如安全套接层/传输层安全（SSL/TLS）之类的安全协议，以确保通道不易受到窃听和恶意篡改。

SSLSocket 包含而 Socket 类未提供的主要保护措施为 [Java API]：

- 完整性保护：SSL 防止主动窃听者修改消息。
- 身份验证：在大多数模式下，SSL 提供对等身份验证。服务器通常会经过身份验证，客户端可根据服务器请求进行身份验证。
- 机密性（隐私保护）：在大多数模式下，SSL 加密客户端和服务器之间发送的数据。这保护了数据的机密性，使被动窃听者无法观察财务或个人信息等敏感数据。

同时，为安全远程方法调用（RMI）通信使用 SSL 也很重要，因为 RMI 依赖于对象序列化，且序列化数据在传输过程中必须受到保护。Gong、Ellison 和 Dageforde [Gong 2003] 描述了如何使用 SSLSocket 保护 RMI 通信。

请注意，本规则不提供关于通过套接字发送的数据完整性的任何保证。有关确保数据完整性的信息，请参见规则 SER02-J。

### 不符合规范的代码示例

此不符合规范的代码示例展示了服务器应用程序使用普通套接字，未能保护传输中的敏感信息。相应的客户端应用程序的不安全代码位于服务器代码之后。

```
// Exception handling has been omitted for the sake of brevity
class EchoServer {
    public static void main(String[] args) throws IOException {
        ServerSocket serverSocket = null;
        try {
            serverSocket = new ServerSocket(9999);
            Socket socket = serverSocket.accept();
            PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
            BufferedReader in = new BufferedReader(
                new InputStreamReader(socket.getInputStream()));
            String inputLine;
            while ((inputLine = in.readLine()) != null) {
                System.out.println(inputLine);
                out.println(inputLine);
            }
        } finally {
            if (serverSocket != null) {
                try {
                    serverSocket.close();
                } catch (IOException x) {
                    // handle error
                }
            }
        }
    }
}

class EchoClient {
    public static void main(String[] args)
        throws UnknownHostException, IOException {
        Socket socket = null;
        try {
            socket = new Socket("localhost", 9999);
            PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
            BufferedReader in = new BufferedReader(
                new InputStreamReader(socket.getInputStream()));
            BufferedReader stdIn = new BufferedReader(
                new InputStreamReader(System.in));
            String userInput;
            while ((userInput = stdIn.readLine()) != null) {
                out.println(userInput);
                System.out.println(in.readLine());
            }
        } finally {
            if (socket != null) {
                try {
                    socket.close();
                } catch (IOException x) {
                    // handle error
                }
            }
        }
    }
}
```

请注意，套接字已根据规则 ERR05-J 正确关闭。

### 符合规范的解决方案

此符合规范的解决方案使用 SSLSocket 通过 SSL/TLS 安全协议保护数据包。

```
// Exception handling has been omitted for the sake of brevity
class EchoServer {
    public static void main(String[] args) throws IOException {
        SSLServerSocket sslServerSocket = null;
        try {
            SSLServerSocketFactory sslServerSocketFactory =
                (SSLServerSocketFactory) SSLServerSocketFactory.getDefault();
            sslServerSocket = (SSLServerSocket) sslServerSocketFactory.
                createServerSocket(9999);
            SSLSocket sslSocket = (SSLSocket) sslServerSocket.accept();
            PrintWriter out = new PrintWriter(sslSocket.getOutputStream(), true);
            BufferedReader in = new BufferedReader(
                new InputStreamReader(sslSocket.getInputStream()));
            String inputLine;
            while ((inputLine = in.readLine()) != null) {
                System.out.println(inputLine);
                out.println(inputLine);
            }
        } finally {
            if (sslServerSocket != null) {
                try {
                    sslServerSocket.close();
                } catch (IOException x) {
                    // handle error
                }
            }
        }
    }
}

class EchoClient {
    public static void main(String[] args) throws IOException {
        SSLSocket sslSocket = null;
        try {
            SSLSocketFactory sslSocketFactory =
            (SSLSocketFactory) SSLSocketFactory.getDefault();
            sslSocket =
            (SSLSocket) sslSocketFactory.createSocket("localhost", 9999);
            PrintWriter out = new PrintWriter(sslSocket.getOutputStream(), true);
            BufferedReader in = new BufferedReader(
            new InputStreamReader(sslSocket.getInputStream()));
            BufferedReader stdIn = new BufferedReader(
            new InputStreamReader(System.in));
            String userInput;
            while ((userInput = stdIn.readLine()) != null) {
                out.println(userInput);
                System.out.println(in.readLine());
            }
        } finally {
            if (sslSocket != null) {
                try {
                    sslSocket.close();
                } catch (IOException x) {
                    // handle error
                }
            }
        }
    }
}
```

使用 SSLSocket 的程序如果尝试连接未使用 SSL 的端口，将无限期阻塞。同样，不使用 SSLSocket 的程序在尝试通过使用 SSL 的端口建立连接时也会阻塞。





### Exceptions

MSC00-EX0: 由于 SSLSocket 提供了确保数据包安全传输的机制，可能会导致显著的性能开销。在以下情况下，普通套接字已足够：

- 通过套接字发送的数据不敏感。
- 数据敏感，但已正确加密。有关更多信息，请参见规则 SER02-J。
- 套接字的网络路径从不跨越信任边界。例如，当套接字的两个端点位于同一本地网络内且整个网络受到信任时，就会发生这种情况。

### Risk Assessment

使用明文套接字无法提供通过这些套接字传输的数据的机密性和完整性的任何保证。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC00-J | 中等 | 可能 | 高 | P6 | L2 |

### Automated Detection

自动检测的一般情况似乎不可行，因为确定哪些特定数据可能通过套接字传输无法静态计算。引入自定义 API 以通过安全套接字传递敏感数据的方法可能可行。用户对敏感数据进行标记是这种方法的必要要求。

### Related Guidelines

MITRE CWE CWE-311. 未加密敏感数据

### Bibliography

- [API 2006]
- [Gong 2003] 11.3.3, 保护 RMI 通信
- [Ware 2008]

### MSC01-J. 不要使用空的无限循环

具有空循环体的无限循环会消耗 CPU 周期但不执行任何操作。优化编译器和即时编译系统（JIT）被允许（可能出乎意料地）移除此类循环。因此，程序不得包含具有空循环体的无限循环。

### Noncompliant Code Example

此不符合规范的代码示例实现了一个空闲任务，该任务持续执行循环，但在循环内不执行任何指令。优化编译器或 JIT 可能会移除本示例中的 while 循环。

```
public int nop() {
    while (true) {}
}
```

### Compliant Solution (Thread.sleep())

此符合规范的解决方案通过在 while 循环中调用 Thread.sleep() 来避免使用无意义的无限循环。循环体包含语义上有意义的操作，因此无法被优化掉。

```
public final int DURATION=10000; // in milliseconds
public void nop() throws InterruptedException {
    while (true) {
        // Useful operations
        Thread.sleep(DURATION);
    }
}
```

### Compliant Solution (yield())

此符合规范的解决方案调用 Thread.yield()，这会导致运行此方法的线程始终让出给其他线程。

```
public void nop() {
    while (true) {
        Thread.yield();
    }
}
```

### Risk Assessment

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC01-J | 低 | 不太可能 | 中等 | P2 | L3 |

### Related Guidelines

CERT C Secure Coding Standard MSC40-C. 不要使用空的无限循环

### Bibliography

[API 2006]

### MSC02-J. 生成强随机数

伪随机数生成器（PRNG）使用确定性数学算法生成具有良好统计特性的一组数字。但是，生成的数字序列无法实现真正的随机性。PRNG 通常以算术种子值开始。算法使用此种子生成输出值和一个新种子，新种子用于生成下一个值，以此类推。

Java API 提供了一个 PRNG，即 java.util.Random 类。此 PRNG 可移植且可重复。因此，使用相同种子创建的两个 java.util.Random 类实例将在所有 Java 实现中生成相同的数字序列。种子值通常在应用程序初始化或每次系统重启后被重用。在其他情况下，种子是从系统时钟获取的当前时间派生的。攻击者可以通过对易受攻击的目标进行一些侦察来了解种子的值，然后构建查找表来估计未来的种子值。

因此，java.util.Random 类不得用于安全关键型应用程序或保护敏感数据。应使用更安全的随机数生成器，例如 java.security.SecureRandom 类。

### Noncompliant Code Example

此不符合规范的代码示例使用了不安全的 java.util.Random 类。该类为每个给定的种子值生成相同的数字序列；因此，数字序列是可预测的。

```
import java.util.Random;
// ...
Random number = new Random(123L);
//...
for (int i = 0; i < 20; i++) {
  // Generate another random integer in the range [0, 20]
  int n = number.nextInt(21);
  System.out.println(n);
}
```

### Compliant Solution

此符合规范的解决方案使用 java.security.SecureRandom 类来生成高质量的随机数。

```
import java.security.SecureRandom;
import java.security.NoSuchAlgorithmException;
// ...
public static void main(String args[]) {
    try {
        SecureRandom number = SecureRandom.getInstance("SHA1PRNG");
        // Generate 20 integers 0..20
        for (int i = 0; i < 20; i++) {
            System.out.println(number.nextInt(21));
        }
    } catch (NoSuchAlgorithmException nsae) {
        // Forward to handler
    }
}
```

### Exceptions

MSC02-EX0: 对 java.util.Random 使用默认构造函数会应用一个种子值，该值“很可能与任何其他对此构造函数的调用不同”[API 2006]，并可能略微提高安全性。因此，它仅可用于处理非敏感数据的非关键型应用程序。Java 的默认种子使用系统的毫秒时间。使用时，需要对此异常进行明确的文档记录。

```
import java.util.Random;
// ...
Random number = new Random(); // only used for demo purposes
int n;
// ...
for (int i = 0; i < 20; i++) {
    // Re-seed generator
    number = new Random();
    // Generate another random integer in the range [0, 20]
    n = number.nextInt(21);
    System.out.println(n);
}
```

对于非关键情况，例如为游戏或单元测试增加一些随机性，使用 Random 类是可以接受的。但是，值得重申的是，生成的低熵随机数不够随机，无法用于安全关键型应用程序，例如加密。

MSC02-EX1: 在某些情况下，需要可预测的伪随机数序列，例如在运行程序行为的回归测试时。允许在这些情况下使用不安全的 java.util.Random 类。但是，安全相关的应用程序仅可出于测试目的调用此异常；此异常不得应用于生产环境。

### Risk Assessment

可预测的随机数序列会削弱加密等关键型应用程序的安全性。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC02-J | 高 | 可能 | 中等 | P12 | L1 |

### Related Vulnerabilities

- CVE-2006-6969

### Related Guidelines

- CERT C Secure Coding Standard: MSC30-C. 不要使用 rand() 函数生成伪随机数
- CERT C++ Secure Coding Standard: MSC30-CPP. 不要使用 rand() 函数生成伪随机数
- MITRE CWE: CWE-327, 使用已损坏或有风险的加密算法
- MITRE CWE: CWE-330, 使用不充分的随机值
- MITRE CWE: CWE-332, PRNG 中熵不足
- MITRE CWE: CWE-336, PRNG 中使用相同的种子
- MITRE CWE: CWE-337, PRNG 中使用可预测的种子

### Bibliography

- [API 2006] 类 Random
- [API 2006] 类 SecureRandom
- [Find Bugs 2008] BC. 仅创建和使用一次的 Random 对象
- [Monsch 2006]

### MSC03-J. 永不要硬编码敏感信息

硬编码敏感信息（如密码、服务器 IP 地址和加密密钥）可能会将信息暴露给攻击者。任何有权访问类文件的人都可以反编译它们并发现敏感信息。因此，程序不得硬编码敏感信息。

硬编码敏感信息还增加了管理和适应代码更改的需求。例如，更改已部署程序中的硬编码密码可能需要分发补丁 [Chess 2007]。

### Noncompliant Code Example

此不符合规范的代码示例在常量 String 中包含硬编码的服务器 IP 地址。

```
class IPAddress {
    String ipAddress = new String("172.16.254.1");
    public static void main(String[] args) {
        // ...
    }
}
```

恶意用户可以使用 javap -c IPAddress 命令反汇编该类并发现硬编码的服务器 IP 地址。反汇编器的输出以明文形式揭示了服务器 IP 地址 172.16.254.1：

```
Compiled from "IPAddress.java"
class IPAddress extends java.lang.Object{
java.lang.String ipAddress;

IPAddress();
Code:
 0: aload_0
 1: invokespecial #1; //Method java/lang/Object."<init>":()V
 4: aload_0
 5: new #2; //class java/lang/String
 8: dup
 9: ldc #3; //String 172.16.254.1
 11: invokespecial #4; //Method java/lang/String."<init>":(Ljava/lang/String;)V
 14: putfield #5; //Field IPAddress:Ljava/lang/String;
 17: return
```





```
public static void main(java.lang.String[]);
Code:
0: return
}
```

## 合规解决方案

此合规解决方案从安全目录中的外部文件检索服务器 IP 地址。通过在使用后立即从内存中清除服务器 IP 地址，进一步限制暴露。

```
class IPAddress {
  public static void main(String[] args) throws IOException {
    char[] ipAddress = new char[100];
    BufferedReader br = new BufferedReader(new InputStreamReader(
        new FileInputStream("serveripaddress.txt")));
    // Reads the server IP address into the char array,
    // returns the number of bytes read
    int n = br.read(ipAddress);
    // Validate server IP address
    // Manually clear out the server IP address
    // immediately after use
    for (int i = n - 1; i >= 0; i--) {
      ipAddress[i] = 0;
    }
    br.close();
  }
}
```

为进一步限制敏感服务器 IP 地址的暴露时间，请将 BufferedReader 替换为可在使用后立即清除的直接本机输入/输出 (NIO) 缓冲区。

## 不合规代码示例（硬编码数据库密码）

在此不合规代码示例中，SQL 连接请求的用户名和密码字段被硬编码。

```
public final Connection getConnection() throws SQLException {
  return DriverManager.getConnection(
      "jdbc:mysql://localhost/dbName",
      "username", "password");
}
```

请注意，带有一个和两个参数的 java.sql.DriverManager.getConnection() 方法也可能被错误使用。

## 合规解决方案

此合规解决方案从安全目录中的配置文件读取用户名和密码。

```
public final Connection getConnection() throws SQLException {
    char[] username = new char[16];
    char[] password = new char[16];
    // Username and password are read at runtime from a secure config file
    return DriverManager.getConnection(
        "jdbc:mysql://localhost/dbName",
        username, password);
    for (int i = username.length - 1; i >= 0; i--) {
        username[i] = 0;
    }
    for (int i = password.length - 1; i >= 0; i--) {
        password[i] = 0;
    }
}
```

也允许在运行时提示用户输入用户名和密码。

## 风险评估

硬编码敏感信息会将该信息暴露给攻击者。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC03-J | 高 | 可能 | 中等 | P12 | L1 |

## 相关漏洞

GERONIMO-2925 描述了 WAS CE 工具中的一个漏洞，该工具基于 Apache Geronimo。它使用高级加密标准 (AES) 加密密码，但使用了对所有 WAS CE 服务器实例都相同的硬编码密钥。因此，任何可以下载该软件的人都会获得该工具每个实例的密钥。通过让该工具的每个新安装生成其自身的唯一密钥并从此开始使用，解决了此漏洞。

- http://issues.apache.org/jira/browse/GERONIMO-2925

## 相关指南

| 标准 | 描述 |
| :--- | :--- |
| CERT C Secure Coding Standard | MSC18-C. 处理程序代码中的敏感数据（如密码）时要小心 |
| ISO/IEC TR 24772:2010 | 硬编码密码 [XY] |
| MITRE CWE | CWE-259. 使用硬编码密码 |
| | CWE-798. 使用硬编码凭据 |

## 参考文献

- [Chess 2007] 11.2, 外发密码：将密码保留在源代码之外
- [Fortify 2008] 不安全的移动代码：数据库访问
- [Gong 2003] 9.4, 私有对象状态和对象不可变性

### MSC04-J. 不要泄漏内存

编程错误可能会阻止对不再与程序操作相关的对象进行垃圾回收。垃圾回收器只回收不可达对象；因此，存在仍未使用的可达对象表明内存管理不当。耗尽所有可用堆空间可能导致 OutOfMemoryError，这通常会导致程序终止。

过度的内存泄漏可能导致内存耗尽和拒绝服务 (DoS)，必须避免。有关更多信息，请参见规则 MSC05-J。

## 不合规代码示例（差一编程错误）

此不合规代码示例中的向量对象会泄漏内存。移除向量元素的条件被错误地写成 n > 0，而不是 n >= 0。因此，该方法每次调用都无法移除一个元素，并迅速耗尽可用堆空间。

```
public class Leak {
  static Vector vector = new Vector();

  public void useVector(int count) {
    for (int n = 0; n < count; n++) {
      vector.add(Integer.toString(n));
    }
  }
}
```

```
// ...
for (int n = count - 1; n > 0; n--) { // Free the memory
    vector.removeElementAt(n);
}
}

public static void main(String[] args) throws IOException {
    Leak le = new Leak();
    int i = 1;
    while (true) {
        System.out.println("Iteration: " + i);
        le.useVector(1);
        i++;
    }
}

```

## 合规解决方案 (=>)

此合规解决方案通过将循环条件更改为 n >= 0 来纠正此错误。

```
public void useVector(int count) {
    for (int n = 0; n < count; n++) {
        vector.add(Integer.toString(n));
    }
    // ...
    for (int n = count - 1; n >= 0; n--) {
        vector.removeElementAt(n);
    }
}
```

## 合规解决方案 (clear())

在可能的情况下，优先使用标准语言语义。此合规解决方案使用 vector.clear() 方法，该方法移除所有元素。

```
public void useVector(int count) {
    for (int n = 0; n < count; n++) {
        vector.add(Integer.toString(n));
    }
    // ...
    vector.clear(); // Clear the vector
}
```

## 不合规代码示例（非局部实例字段）

此不合规代码示例声明并分配了仅在 doSomething() 方法中使用的 HashMap 实例字段。

```
public class Storer {
 private HashMap<Integer,String> hm = new HashMap<Integer, String>();

 private void doSomething() {
 // hm is used only here and never referenced again
 hm.put(1, "java");
 // ...
 }
}
```

程序员可能会惊讶地发现，HashMap 会在 Storer 实例的整个生命周期内持续存在。

## 合规解决方案（缩小实例字段范围）

此合规解决方案将 HashMap 声明为 doSomething() 方法内的局部变量。hm 局部变量在方法返回后被消除。当局部变量持有对 HashMap 的唯一引用时，垃圾回收器可以回收其关联的存储。

```
public class Storer {
 private void doSomething() {
 HashMap<Integer,String> hm = new HashMap<Integer, String>();
 hm.put(1,"java");
 // ...
 }
}
```

将实例字段本地化或限制在较窄的范围内可以简化垃圾回收；当今的分代垃圾回收器对短生命周期对象的处理效果良好。

## 不合规代码示例（失效监听器）

此不合规代码示例称为失效监听器 [Goetz 2005a]，演示了意外的对象保留。即使 readSomething() 方法完成后，按钮仍会持有 reader 对象的引用，尽管 reader 对象永远不会再次使用。因此，垃圾回收器无法回收 reader 对象。内部类也会出现类似问题，因为它们持有对封闭类的隐式引用。

```
public class LapseEvent extends JApplet {
    JButton button;
    public void init() {
        button = new JButton("Click Me");
        getContentPane().add(button, BorderLayout.CENTER);
        Reader reader = new Reader();
        button.addActionListener(reader);
        try {
            reader.readSomething();
        } catch (IOException e) {
            // Handle exception
        }
    }
}

class Reader implements ActionListener {
    public void actionPerformed(ActionEvent e) {
        Toolkit.getDefaultToolkit().beep();
    }
    public void readSomething() throws IOException {
        // Read from file
    }
}
```

## 不合规代码示例（移除前异常）

此不合规代码示例尝试通过使用 removeActionListener() 方法移除 reader。

```
Reader reader = new Reader();
button.addActionListener(reader);
try {
    reader.readSomething(); // Can skip next line of code
    // Dereferenced, but control flow can change
    button.removeActionListener(reader);
} catch (IOException e) {
    // Forward to handler
}
```





如果 readSomething() 方法抛出异常，则永远不会执行 removeActionListener() 语句。

## 合规解决方案（Finally 块）

此合规解决方案使用 finally 块来确保移除 reader 对象的引用。

```java
Reader reader = new Reader();
button.addActionListener(reader);
try {
    reader.readSomething();
} catch (IOException e) {
    // Handle exception
}
finally {
    button.removeActionListener(reader); // Always executed
}
```

## 不合规代码示例（成员对象泄漏）

此不合规代码示例实现了一个栈数据结构 [Bloch 2008]，在元素被弹出栈后仍继续持有对元素的引用。

```java
public class Stack {
    private Object[] elements;
    private int size = 0;
    public Stack(int initialCapacity) {
        this.elements = new Object[initialCapacity];
    }

    public void push(Object e) {
        ensureCapacity();
        elements[size++] = e;
    }

    public Object pop() { // This method causes memory leaks
        if (size == 0) {
            throw new EmptyStackException();
        }
        return elements[--size];
    }

    /* Ensure space for at least one more element, roughly
     * doubling the capacity each time the array needs to grow.
     */
    private void ensureCapacity() {
        if (elements.length == size) {
            Object[] oldElements = elements;
            elements = new Object[2 * elements.length + 1];
            System.arraycopy(oldElements, 0, elements, 0, size);
        }
    }
}
```

即使元素被弹出，对象引用仍保留在栈中。此类过时的引用会导致对象保持存活；因此，这些对象无法被垃圾回收。

## 合规解决方案（null）

此合规解决方案将 null 赋值给所有过时的引用。

```java
public Object pop() {
    if (size == 0) {
        throw new EmptyStackException(); // Ensures object consistency
    }
    Object result = elements[--size];
    elements[size] = null; // Eliminate obsolete reference
    return result;
}
```

然后，垃圾回收器可以将先前从栈中引用的单个对象纳入待释放对象列表。

虽然这些示例看起来微不足道，且在生产代码中可能不代表重大问题，但处理包含许多大型记录的哈希表等数据结构时，过时的引用仍然是一个问题。为类数组的自定义数据结构赋予 null 是明智的；对单个对象引用或局部变量这样做是不必要的，因为垃圾回收器会自动处理这些情况 [Comnes 2007]。

## 不合规代码示例（强引用）

过时对象谬误的一种常见变体是意外地在映射等集合中保留对象。在此不合规代码示例中，服务器维护所有已提交安全连接的临时元数据。

```java
class HashMetaData {
    private Map<SSLSocket, InetAddress> m = Collections.synchronizedMap(
        new HashMap<SSLSocket, InetAddress>());

    public void storeTempConnection(SSLSocket sock, InetAddress ip) {
        m.put(sock, ip);
    }

    public void removeTempConnection(SSLSocket sock) {
        m.remove(sock);
    }
}
```

有可能在不从该映射中移除的情况下关闭套接字。因此，在对这些套接字调用 removeTempConnection() 之前，此映射可能包含失效的套接字。在没有通知逻辑的情况下，无法确定何时调用 removeTempConnection()。此外，将原始对象或引用对象（套接字连接）设为 null 十分麻烦。

## 合规解决方案（弱引用）

此合规解决方案使用弱引用以允许及时的垃圾回收。

```java
// ...
private Map<SSLSocket, InetAddress> m = Collections.synchronizedMap(
    new WeakHashMap<SSLSocket, InetAddress>()
);
```

强引用阻止垃圾回收器回收存储在容器对象（例如 Map）中的对象。根据 Java API [API 2006]，弱引用对象"不会阻止其引用对象"被设为可终结、终结，然后被回收。

WeakHashMap 对象中保存的键通过弱引用来引用。当对象缺乏强引用时，它们就有资格进行垃圾回收。因此，使用弱引用允许代码引用引用对象而不延迟引用对象的垃圾回收。此方法仅适用于对象的生命周期要求与键的生命周期相同的情况。

仅仅通过使用弱引用来促进不再需要的对象的垃圾回收是不够的。程序还必须修剪数据结构，以便能够容纳更多存活的条目。一种修剪技术是调用 WeakHashMap 的 get() 方法并移除任何对应于 null 返回值的条目（轮询）。使用引用队列是一种更高效的方法 [Goetz 2005b]。

## 合规解决方案（引用队列）

当引用对象被垃圾回收时，引用队列会提供通知。当引用对象被垃圾回收时，HashMap 会继续强引用 WeakReference 对象和相应的映射值（HashMap 中的每个条目）。

当垃圾回收器清除对对象的引用时，它会将相应的 WeakReference 对象添加到引用队列中。WeakReference 对象会保留在引用队列中，直到对队列执行某些操作（例如 poll() 或 remove()）。执行此类操作后，WeakReference 对象（在哈希映射中）也会被垃圾回收。或者，可以使用以下代码手动执行此两步过程：

```java
class HashMetaData {
    private Map<WeakReference<SSLSocket>, InetAddress> m =
        Collections.synchronizedMap(
            new HashMap<WeakReference<SSLSocket>, InetAddress>());
    ReferenceQueue queue = new ReferenceQueue();

    public void storeTempConnection(SSLSocket sock, InetAddress ip) {
        WeakReference<SSLSocket> wr =
            new WeakReference<SSLSocket>(sock, queue);

        // poll for dead entries before adding more
        while ((wr = (WeakReference) queue.poll()) != null) {
            // Removes the WeakReference object and the value (not the referent)
            m.remove(wr);
        }
        m.put(wr, ip);
    }

    public void removeTempConnection(SSLSocket sock) {
        m.remove(sock);
    }
}
```

请注意，WeakReference 的两参数构造函数接受一个 Queue 参数，并且必须用于执行直接队列处理。应在插入之前修剪失效条目。

## 合规解决方案（软引用）

也允许使用软引用。软引用保证在发生 OutOfMemoryError 之前会回收引用对象，并且引用对象会保持存活直到内存开始耗尽。

```java
class HashMetaData {
    private Map<SoftReference<SSLSocket>, InetAddress> m =
        Collections.synchronizedMap(
            new HashMap<SoftReference<SSLSocket>, InetAddress>());
    ReferenceQueue queue = new ReferenceQueue();

    public void storeTempConnection(SSLSocket sock, InetAddress ip) {
        SoftReference<SSLSocket> sr =
            new SoftReference<SSLSocket>(sock, queue);
        while ((sr = (SoftReference) queue.poll()) != null) {
            // Removes the WeakReference object and the value (not the referent)
            m.remove(sr);
        }
        m.put(sr, ip);
    }

    public void removeTempConnection(SSLSocket socket) {
        m.remove(sock);
    }
}
```

弱引用的垃圾回收比软引用更积极。因此，在内存使用效率至关重要的应用中应优先使用弱引用，而在严重依赖缓存的应用中应优先使用软引用。

## 风险评估

Java 应用程序中的内存泄漏可能被用于 DoS 攻击。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC04-J | 低 | 不太可能 | 高 | P1 | L3 |

## 相关指南

- ISO/IEC TR 24772:2010 内存泄漏 [XYL]
- MITRE CWE CWE-401. 在移除最后一个引用之前不当释放内存（“内存泄漏”）

## 参考文献

- [API 2006] 类 Vector，类 WeakReference
- [Bloch 2008] 第 6 条。消除过时的对象引用
- [Comnes 2007] 内存泄漏避免





[Goetz 2005a] 失效的监听器
[Goetz 2005b] 全局映射与引用队列中的内存泄漏
[Gupta 2005]

### MSC05-J. 不要耗尽堆空间

当 Java 程序尝试使用的堆空间超过可用空间时，会发生 Java OutOfMemoryError。除其他原因外，此错误可能由以下原因引起：

- 内存泄漏（参见规则 MSC04-J）。
- 无限循环
- 可用的默认堆内存有限。
- 常见数据结构（哈希表、向量等）的实现不正确。
- 无界反序列化。
- 将大量对象写入 ObjectOutputStream（参见规则 SER10-J）。
- 创建大量线程。
- 解压缩文件（参见规则 IDS04-J）。

这些原因中有些与平台相关且难以预见。其他一些则相对容易预见，例如从文件读取数据。因此，程序不得以可能导致程序耗尽内存的方式接受不可信的输入：

### 不符合规范的代码示例（readLine()）

此不符合规范的代码示例从文件中读取文本行，并将每一行添加到向量中，直到遇到包含单词 "quit" 的行。

```java
class ReadNames {
private Vector<String> names = new Vector<String>();
private final InputStreamReader input;
private final BufferedReader reader;

public ReadNames(String filename) throws IOException {
this.input = new FileReader(filename);
this.reader = new BufferedReader(input);
}

public void addNames() throws IOException {
try {
String newName;
while (((newName = reader.readLine()) != null) &&
(!(newName.equalsIgnoreCase("quit")))) {
names.addElement(newName);
System.out.println("adding " + newName);
}
finally {
input.close();
}
}
public static void main(String[] args) throws IOException {
if (args.length != 1) {
System.out.println("Arguments: [filename]");
return;
}
ShowHeapError demo = new ShowHeapError(args[0]);
demo.addNames();
}
}
```

此代码对程序执行所需的内存空间未设置上限。因此，程序可能以两种方式轻易耗尽可用的堆空间。首先，攻击者可以在文件中提供任意多行，导致向量不断增长直到内存耗尽。其次，攻击者可以只提供一行任意长的内容，导致 readLine() 方法耗尽内存。根据 Java API 文档 [API 2006]，BufferedReader.readLine() 方法

读取一行文本。行被视为由以下任意一个终止：换行符 ('\n')、回车符 ('\r')，或紧随其后的换行符的回车符。

任何使用此方法的代码都易受资源耗尽攻击，因为用户可以输入任意长度的字符串。

### 符合规范的解决方案（Java SE 7：限制文件大小）

此符合规范的解决方案对正在读取的文件大小施加限制。这是通过 Java SE 7 中新增的 Files.size() 方法实现的。如果文件在限制范围内，我们可以假设标准 readLine() 方法不会耗尽内存，而 while 循环也不会耗尽内存。

```java
class ReadNames {
    public static final int fileSizeLimit = 1000000;

    public ReadNames(String filename) throws IOException {
        if (Files.size(Paths.get(filename)) > fileSizeLimit) {
            throw new IOException("File too large");
        }
        this.input = new FileReader(filename);
        this.reader = new BufferedReader(input);
    }

    // ... other methods

    public static String readLimitedLine(Reader reader, int limit)
            throws IOException {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < limit; i++) {
            int c = reader.read();
            if (c == -1) {
                return null;
            }
            if (((char) c == '\n') || ((char) c == '\r')) {
                break;
            }
            sb.append((char) c);
        }
        return sb.toString();
    }

    public static final int lineLengthLimit = 1024;
    public static final int lineCountLimit = 1000000;

    public void addNames() throws IOException {
        try {
            String newName;
            for (int i = 0; i < lineCountLimit; i++) {
                newName = readLimitedLine(reader, lineLengthLimit);
                if (newName == null || newName.equalsIgnoreCase("quit")) {
                    break;
                }
                names.addElement(newName);
                System.out.println("adding " + newName);
            }
        } finally {
            input.close();
        }
    }
}
```

### 符合规范的解决方案（限制长度输入）

此符合规范的解决方案同时限制每行的长度和要添加到向量中的项目总数。（它不依赖任何 Java SE 7 功能。）

readLimitedLine() 方法接受一个数值限制，指示一行中可能存在的字符总数。如果一行包含更多字符，则该行会被截断，字符将在下次调用时返回。这防止了攻击者通过提供没有换行符的输入来耗尽内存。

### 不符合规范的代码示例

在使用并行垃圾收集器的服务器级机器上，Java SE 6 [Sun 2006] 的默认初始堆大小和最大堆大小如下：

- 初始堆大小：机器物理内存的 1/64 或某个合理的最小值，取较大者。
- 最大堆大小：物理内存的 1/4 或 1GB，取较小者。

此不符合规范的代码示例所需的堆内存超过了默认可用内存。

```java
/* Assuming the heap size as 512 MB
* (calculated as 1/4th of 2 GB RAM = 512 MB)
* Considering long values being entered (64 bits each,
* the max number of elements would be 512 MB/64bits =
* 67108864)
*/
public class ReadNames {
// Accepts unknown number of records
Vector<Long> names = new Vector<Long>();
long newID = 0;
int count = 67108865;
int i = 0;
InputStreamReader input = new InputStreamReader(System.in);
Scanner reader = new Scanner(input);

public void addNames() {
  try {
    do {
      // Adding unknown number of records to a list
      // The user can enter more IDs than the heap can support and,
      // as a result, exhaust the heap. Assume that the record ID
      // is a 64 bit long value
      System.out.print("Enter record ID (To quit, enter -1): ");
      newID = reader.nextLong();

      names.addElement(newID);
      i++;
    } while (i < count || newID != -1);
  }
  finally {
    input.close();
  }
}

public static void main(String[] args) {
  ShowHeapError demo = new ShowHeapError();
  demo.addNames();
}
}
```

### 符合规范的解决方案

一个简单的符合规范的解决方案是减少要读取的名称数量。

```java
// ...
int count = 1000000;
// ...
```

### 符合规范的解决方案

可以通过确保没有无限循环、内存泄漏和不必要的对象保留来避免 OutOfMemoryError。当事先知道内存需求时，可以使用以下运行时参数 [Java 2006] 根据要求定制堆大小：

```java
java -Xms<initial heap size> -Xmx<maximum heap size>
```

例如，

```java
java -Xms128m -Xmx512m ShowHeapError
```

此处初始堆大小设置为 128MB，最大堆大小设置为 512MB。这些设置可以通过 Java 控制面板或命令行更改。它们无法通过应用程序本身进行调整。

### 风险评估

假设堆空间无限可能导致拒绝服务（DoS）。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC05-J | 低 | 可能 | 中等 | P4 | L3 |

相关漏洞 Apache Geronimo 中由 GERONIMO-4224 描述的错误会导致 WebAccessLogViewer 在访问日志文件过大时抛出 OutOfMemoryError 异常。

### 相关指南

| CERT C 安全编码标准 | MEM11-C. 不要假设堆空间无限 |
| CERT C++ 安全编码标准 | MEM12-CPP. 不要假设堆空间无限 |
| ISO/IEC TR 24772:2010 | 资源耗尽 [XZP] |
| MITRE CWE | CWE-400. 不受控的资源消耗（“资源耗尽”） CWE-770. 没有限制或节流的资源分配 |





## 参考文献

- [API 2006] 类 ObjectInputStream 和 ObjectOutputStream
- [Java 2006] Java—Java 应用程序启动器，增加堆大小的语法
- [SDN 2011] 序列化常见问题解答
- [Sun 2003] 第 5 章，调整 Java 运行时系统，调整 Java 堆
- [Sun 2006] 垃圾回收自适应调整，初始和最大堆大小的默认值

### MSC06-J. 进行迭代时不要修改底层集合

根据 Java API 文档 [API 2006] 中 `Iterator.remove()` 方法的说明：

> 如果在迭代进行过程中，以调用此方法以外的任何方式修改了底层集合，则迭代器的行为未指定。

单线程程序中的并发修改通常是迭代过程中插入或删除元素导致的。多线程程序还增加了一种可能性：一个线程在迭代集合时，另一线程可能修改该集合。两种情况都会导致未定义行为。许多实现在检测到并发修改时会抛出 ConcurrentModificationException。

根据 Java API 文档 [API 2006] 中 ConcurrentModificationException 的说明：

通常不允许一个线程在另一线程迭代 Collection 时修改它。一般而言，在这种情况下迭代结果未定义。某些 Iterator 实现（包括 JRE 提供的所有通用集合实现的迭代器）在检测到此行为时可能会抛出此异常。执行此操作的迭代器称为快速失败迭代器，因为它们会快速且干净地失败，而不是在未来不确定的时间冒任意非确定性行为的风险。

请注意，无法保证快速失败行为，因为一般来说，在存在未同步的并发修改时，不可能做出任何硬性保证。快速失败操作会尽力抛出 ConcurrentModificationException。因此，编写依赖此异常来保证正确性的程序是错误的：ConcurrentModificationException 应仅用于检测错误。

依赖 ConcurrentModificationException 不足以防止在同时迭代集合时修改底层集合所导致的未定义行为。快速失败行为可能仅在处理任意数量的元素后才发生。在《Java 并发编程实战》[Goetz 2006a] 中，Goetz 及其同事指出：

> [快速失败迭代器] 通过将修改计数与集合关联来实现：如果在迭代过程中修改计数发生变化，hasNext 或 next 会抛出 ConcurrentModificationException。然而，此检查未进行同步，因此存在看到修改计数过时值的风险，从而……迭代器未意识到已进行修改。这是一种刻意的设计权衡，旨在降低并发修改检测代码的性能影响。

请注意，增强 for 循环（for-each 惯用法）内部使用 Iterator。因此，增强 for 循环也可能参与并发修改问题，尽管它们没有明显的迭代器。

## 非合规代码示例（单线程）

此非合规代码示例（基于 Sun 开发者网络 [SDN 2011] 错误报告 6687277）在迭代 ArrayList 的同时使用 Collections.remove() 方法从 ArrayList 中删除元素。其结果行为未指定。

```
class BadIterator {
public static void main(String[] args) {
List<String> list = new ArrayList<String>();
list.add("one");
list.add("two");

Iterator iter = list.iterator();
while (iter.hasNext()) {
String s = (String)iter.next();
if (s.equals("one")) {
list.remove(s);
}
}
}
}
```

## 合规解决方案（iterator.remove()）

Iterator.remove() 方法从底层 Collection 中删除迭代器返回的最后一个元素。其行为已完全指定，因此可以在迭代集合时安全地调用它。

```
// ...
if (s.equals("one")) {
    iter.remove();
}
// ...
```

## 非合规代码示例（多线程）

虽然在单线程环境中可接受，但此非合规代码示例在多线程环境中不安全，因为另一线程可能在当前线程迭代 widgetList 时修改 widgetList。此外，doSomething() 方法可能在迭代期间修改集合。

```
List<Widget> widgetList = new ArrayList<Widget>();
public void widgetOperation() {
    // May throw ConcurrentModificationException
    for (Widget w : widgetList) {
        doSomething(w);
    }
}
```

## 合规解决方案（线程安全集合）

此合规解决方案将 ArrayList 包装在同步集合中，以便所有修改都受锁定机制约束。

```
List<Widget> widgetList =
    Collections.synchronizedList(new ArrayList<Widget>());
public void widgetOperation() {
    for (Widget w : widgetList) {
        doSomething(w);
    }
}
```

必须正确实现此方法，以避免饥饿、死锁和可扩展性问题 [Goetz 2006a]。

## 合规解决方案（深拷贝）

此合规解决方案在迭代可变 widgetList 之前创建其深拷贝。

```
List<Widget> widgetList = new ArrayList<Widget>();

public void widgetOperation() {
    List<Widget> deepCopy = new ArrayList<Widget>();
    synchronized (widgetList) { // Client-side locking
        for (Object obj : widgetList) {
            deepCopy.add(obj.clone());
        }
    }

    for (Widget w : deepCopy) {
        doSomething(w);
    }
}
```

对列表创建深拷贝可防止原始列表中的底层更改影响正在进行的迭代。“由于克隆是线程私有的，在迭代期间没有其他线程可以修改它，从而消除了 ConcurrentModificationException 的可能性（克隆操作本身期间仍必须锁定集合）” [Goetz 2006a]。然而，此方法通常比其他技术更昂贵。还存在操作过时数据的风险，这可能影响代码的正确性。

## 合规解决方案（CopyOnWriteArrayList）

CopyOnWriteArrayList 数据结构通过对底层数组制作新副本来实现所有变更操作。它是完全线程安全的，并针对遍历操作远多于变更操作的情况进行了优化。请注意，对此类列表的遍历始终会看到迭代器（或增强 for 循环）创建时列表的状态；后续对列表的修改对正在进行的遍历不可见。因此，当列表变更频繁或新值应反映在正在进行的遍历时，此解决方案不合适。

```
List<Widget> widgetList = new CopyOnWriteArrayList<Widget>();

public void widgetOperation() {
    for (Widget w : widgetList) {
        doSomething(w);
    }
}
```

## 风险评估

在迭代集合时修改它会导致未定义行为。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| MSC06-J | 低 | 可能 | 中等 | P4 | L3 |

### 自动检测

某些静态分析工具可以检测在迭代器的源容器被修改后仍在使用迭代器的情况。

### 相关漏洞

Apache Harmony 错误 HARMONY-6236 记录了在给定并发集合作为输入时 ArrayList 出现故障的情况。

## 参考文献

- [API 2006] 类 ConcurrentModificationException
- [SDN 2011] Sun 错误数据库，错误 ID 6687277
- [Goetz 2006a] 5.1.2. 迭代器和 ConcurrentModificationException

### MSC07-J. 防止单例对象多次实例化

Gamma 等人的开创性著作 [Gamma 1995] 简洁地描述了单例设计模式的意图：

> > 确保一个类只有一个实例，并提供访问它的全局访问点。

由于只有一个 Singleton 实例，“Singleton 的任何实例字段在每个类中只出现一次，就像静态字段一样。单例通常控制对数据库连接或套接字等资源的访问” [Fox 2001]。单例的其他应用包括维护性能统计信息、系统监控和日志记录、实现打印机缓冲器，甚至确保同一时间只播放一个音频文件。仅包含静态方法的类是单例模式的良好候选者。

单例模式通常使用封装私有静态类字段的类的单个实例。可以使用延迟初始化创建该实例，这意味着实例不是在类加载时创建，而是在首次使用时创建。





实现单例设计模式的类必须防止多次实例化。相关技术包括

- 将其构造函数设为私有。
- 采用锁机制，防止初始化例程被多个线程同时运行。
- 确保类不可序列化。
- 确保类不可克隆。
- 防止类被垃圾回收，如果它是由自定义类加载器加载的。

## 不符合规范的代码示例（非私有构造函数）

此不符合规范的代码示例使用非私有构造函数来实例化单例。

```
class MySingleton {
    private static MySingleton Instance;
    protected MySingleton() {
        Instance = new MySingleton();
    }
    public static synchronized MySingleton getInstance() {
        return Instance;
    }
}
```

恶意子类可能会将构造函数的可访问性从 protected 扩展到 public，允许不可信代码创建单例的多个实例。另外，类字段 Instance 未声明为 final。

## 符合规范的解决方案（私有构造函数）

此符合规范的解决方案将构造函数的可访问性降低为私有，并立即初始化字段 Instance，从而允许将其声明为 final。单例构造函数必须是私有。

```
class MySingleton {
    private static final MySingleton Instance = new MySingleton();

    private MySingleton() {
        // private constructor prevents instantiation by untrusted callers
    }

    public static synchronized MySingleton getInstance() {
        return Instance;
    }
}
```

MySingleton 类无需声明为 final，因为它具有私有构造函数。

## 不符合规范的代码示例（跨线程可见性）

当 getter 方法负责在必要时初始化单例；并且 getter 方法被两个或多个线程同时调用时，可能会创建多个单例类实例。

```
class MySingleton {
    private static MySingleton Instance;

    private MySingleton() {
        // private constructor prevents instantiation by untrusted callers
    }

    // Lazy initialization
    public static MySingleton getInstance() { // Not synchronized
        if (Instance == null) {
            Instance = new MySingleton();
        }
        return Instance;
    }
}
```

多线程程序中的单例初始化方法必须采用某种形式的锁定，以防止构建多个单例对象。

## 不符合规范的代码示例（不恰当的同步）

即使单例构造被封装在同步块中，也可能创建多个实例。

```
public static MySingleton getInstance() {
    if (Instance == null) {
        synchronized (MySingleton.class) {
            Instance = new MySingleton();
        }
    }
    return Instance;
}
```

这是因为两个或多个线程可能同时在 if 条件中看到字段 Instance 为 null，并一次一个地进入同步块。

## 符合规范的解决方案（同步方法）

为解决多个线程创建多个单例实例的问题，请将 getInstance() 设为同步方法。

```
class MySingleton {
    private static MySingleton Instance;

    private MySingleton() {
        // private constructor prevents instantiation by untrusted callers
    }

    // Lazy initialization
    public static synchronized MySingleton getInstance() {
        if (Instance == null) {
            Instance = new MySingleton();
        }
        return Instance;
    }
}
```

## 符合规范的解决方案（双重检查锁定）

实现线程安全单例的另一个符合规范的解决方案是正确使用双重检查锁定惯用法。

```
class MySingleton {
    private static volatile MySingleton Instance;

    private MySingleton() {
        // private constructor prevents instantiation by untrusted callers
    }

    // Double-checked locking
    public static MySingleton getInstance() {
        if (Instance == null) {
            synchronized (MySingleton.class) {
                if (Instance == null) {
                    Instance = new MySingleton();
                }
            }
        }
        return Instance;
    }
}
```

此设计模式常被错误实现。有关双重检查锁定惯用法正确使用的更多详细信息，请参阅规则 LCK10-J。

## 符合规范的解决方案（按需初始化持有者类惯用法）

此符合规范的解决方案使用静态内部类来创建单例实例。

```
class MySingleton {
    static class SingletonHolder {
        static MySingleton instance = new MySingleton();
    }

    public static MySingleton getInstance() {
        return SingletonHolder.instance;
    }
}
```

这被称为按需初始化持有者类惯用法。有关更多信息，请参阅规则 LCK10-J。

## 不符合规范的代码示例（可序列化）

此不符合规范的代码示例实现 java.io.Serializable 接口，允许类被序列化。反序列化类意味着可以创建单例的多个实例。

```
class MySingleton implements Serializable {
    private static final long serialVersionUID = 6825273283542226860L;
    private static MySingleton Instance;

    private MySingleton() {
        // private constructor prevents instantiation by untrusted callers
    }

    // Lazy initialization
    public static synchronized MySingleton getInstance() {
        if (Instance == null) {
            Instance = new MySingleton();
        }
        return Instance;
    }
}
```

单例的构造函数无法安装检查来强制执行类仅实例化一次的要求，因为序列化可以绕过对象的构造函数。

## 不符合规范的代码示例（readResolve() 方法）

添加返回原始实例的 readResolve() 方法不足以强制执行单例属性。即使所有字段都声明为 transient 或 static，这也是不安全的。

```
class MySingleton implements Serializable {
    private static final long serialVersionUID = 6825273283542226860L;
    private static MySingleton Instance;

    private MySingleton() {
        // private constructor prevents instantiation by untrusted callers
    }

    // Lazy initialization
    public static synchronized MySingleton getInstance() {
        if (Instance == null) {
            Instance = new MySingleton();
        }
        return Instance;
    }

    private Object readResolve() {
        return Instance;
    }
}
```

在运行时，攻击者可以添加一个读取精心构造的序列化流的类：

```
public class Untrusted implements Serializable {
    public static MySingleton captured;
    public MySingleton capture;

    public Untrusted(MySingleton capture) {
        this.capture = capture;
    }

    private void readObject(java.io.ObjectInputStream in)
            throws IOException {
        in.defaultReadObject();
        captured = capture;
    }
}
```

精心构造的流可以通过序列化以下类来生成：

```
public final class MySingleton implements java.io.Serializable {
    private static final long serialVersionUID =
            6825273283542226860L;
    public Untrusted untrusted =
            new Untrusted(this); // Additional serial field

    public MySingleton() { }
}
```

在反序列化时，字段 MySingleton.untrusted 在调用 MySingleton.readResolve() 之前被重建。因此，Untrusted.captured 被分配给精心构造流的反序列化实例，而不是 MySingleton.Instance。当攻击者可以添加类来利用现有可序列化类的单例保证时，此问题非常危险。

## 不符合规范的代码示例（非瞬态实例字段）

此可序列化的不符合规范代码示例使用非瞬态实例字段 str。

```
class MySingleton implements Serializable {
    private static final long serialVersionUID = 2787342337386756967L;
    private static MySingleton Instance;

    // non-transient instance field
    private String[] str = {"one", "two", "three"};

    private MySingleton() {
        // private constructor prevents instantiation by untrusted callers
    }

    public void displayStr() {
        System.out.println(Arrays.toString(str));
    }

    private Object readResolve() {
        return Instance;
    }
}
```

"如果单例包含非瞬态对象引用字段，则该字段的内容将在单例的 readResolve 方法运行之前被反序列化。这允许精心构造的流在对象引用字段的内容被反序列化时，'窃取'对原始反序列化单例的引用" [Bloch 2008]。

## 符合规范的解决方案（枚举类型）

有状态的单例类必须不可序列化。作为预防措施，可序列化的类不得在其非瞬态或非静态实例变量中保存对单例对象的引用。这防止单例被间接序列化。Bloch [Bloch 2008] 建议在不可或缺可序列化单例时，使用枚举类型作为传统实现的替代方案。

```
public enum MySingleton {
    private static MySingleton Instance;
    // non-transient field
    private String[] str = {"one", "two", "three"};
    public void displayStr() {
        System.out.println(Arrays.toString(str));
    }
}
```

这种方法在功能上等同于，但比常见实现要安全得多。它既确保在任何时刻只存在一个对象实例，又提供序列化属性（因为 java.lang.Enum<E> 扩展 java.io.Serializable）。





## 不符合规范的代码示例（可克隆单例）

当单例类直接或通过继承实现 java.lang.Cloneable 时，可以通过使用对象的 clone() 方法对其进行克隆来创建单例的副本。此不符合规范的代码示例展示了一个实现 java.lang.Cloneable 接口的单例。

```
class MySingleton implements Cloneable {
    private static MySingleton Instance;

    private MySingleton() {
        // private constructor prevents
        // instantiation by untrusted callers
    }

    // Lazy initialization
    public static synchronized MySingleton getInstance() {
        if (Instance == null) {
            Instance = new MySingleton();
        }
        return Instance;
    }
}
```

## 符合规范的解决方案（重写 clone() 方法）

通过不实现 Cloneable 接口且不派生自已实现该接口的类，避免使单例类可克隆。

当单例类必须通过继承间接实现 Cloneable 接口时，必须重写对象的 clone() 方法，使其抛出 CloneNotSupportedException 异常 [Daconta 2003]。

```
class MySingleton implements Cloneable {
    private static MySingleton Instance;

    private MySingleton() {
        // private constructor prevents instantiation by untrusted callers
    }

    // Lazy initialization
    public static synchronized MySingleton getInstance() {
        if (Instance == null) {
            Instance = new MySingleton();
        }
        return Instance;
    }
    public Object clone() throws CloneNotSupportedException {
        throw new CloneNotSupportedException();
    }
}
```

有关防止 clone() 方法被滥用的更多详细信息，请参见规则 OBJ07-J。

## 不符合规范的代码示例（垃圾回收）

当类不再可达时，可能会被垃圾回收。当程序必须在整个生命周期内保持单例属性时，这种行为可能会带来问题。

当类加载器有资格进行垃圾回收时，静态单例即有资格被垃圾回收。这通常发生在使用非标准（自定义）类加载器加载单例时。此不符合规范的代码示例从不同作用域打印单例对象的不同哈希码值。

```
{
    ClassLoader cl1 = new MyClassLoader();
    Class class1 = cl1.loadClass(MySingleton.class.getName());
    Method classMethod =
        class1.getDeclaredMethod("getInstance", new Class[] {});
    Object singleton1 = classMethod.invoke(null, new Object[] {});
    System.out.println(singleton1.hashCode());
}

ClassLoader cl1 = new MyClassLoader();
Class class1 = cl1.loadClass(MySingleton.class.getName());
Method classMethod =
    class1.getDeclaredMethod("getInstance", new Class[] {});
Object singleton1 = classMethod.invoke(null, new Object[] {});
System.out.println(singleton1.hashCode());
```

即使要求只使用原始实例，作用域外的代码也可以创建单例类的另一个实例。

因为单例实例与用于加载它的类加载器相关联，所以在 JVM 中可能存在同一类的多个实例。这通常发生在 J2EE 容器和小程序中。从技术上讲，这些实例是彼此独立的不同类。未能防止单例的多个实例是否不安全，取决于程序的具体要求。

## 符合规范的解决方案（防止垃圾回收）

此符合规范的解决方案考虑了之前描述的垃圾回收问题。在用于加载类的 ClassLoader 对象有资格进行垃圾回收之前，该类不能被垃圾回收。防止垃圾回收的一个简单方案是确保来自活动线程到必须保留的单例对象存在直接或间接引用。

此符合规范的解决方案演示了此技术。它在所有作用域中打印一致的哈希码。它使用规则 TSM02-J 中描述的 ObjectPreserver 类 [Grand 2002]。

```
{
    ClassLoader cl1 = new MyClassLoader();
    Class class1 = cl1.loadClass(MySingleton.class.getName());
    Method class1Method =
        class1.getDeclaredMethod("getInstance", new Class[] {});
    Object singleton1 = class1Method.invoke(null, new Object[] {});
    ObjectPreserver.preserveObject(singleton1); // Preserve the object
    System.out.println(singleton1.hashCode());
}

ClassLoader cl1 = new MyClassLoader();
Class class1 = cl1.loadClass(MySingleton.class.getName());
Method class1Method =
    class1.getDeclaredMethod("getInstance", new Class[] {});
// Retrieve the preserved object
Object singleton = ObjectPreserver.getObject();
System.out.println(singleton.hashCode());
```

## 风险评估

使用不当的单例设计模式形式可能导致创建多个单例实例，并违反类的预期契约。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MSC07-J | 低 | 不太可能 | 中等 | P2 | L3 |

## 相关指南

- MITRE CWE CWE-543. 在多线程上下文中未同步地使用单例模式

## 参考文献

- [Bloch 2008] 第 3 条。使用私有构造函数或枚举类型强制实施单例属性；以及第 77 条。对于实例控制，优先使用枚举类型而非 readResolve
- [Daconta 2003] 第 15 条。避免单例陷阱
- [Darwin 2004] 9.10 强制实施单例模式
- [Fox 2001] 什么时候单例不是单例？
- [Gamma 1995] 单例
- [Grand 2002] 第 5 章，创建型模式，单例
- [JLS 2005] 第 17 章，线程和锁

## 术语表

**外来方法** 从类 C 的角度来看，外来方法是指其行为未由 C 完全指定的方法。这包括其他类中的方法，以及 C 本身中可覆盖的方法（即非 private 也非 final）[Goetz 2006a]。

**反模式** 反模式是指一种可能常被使用但在实践中无效且/或适得其反的模式 [Laplante 2005]。

**可用性** 系统或组件在需要使用时处于运行状态并可访问的程度。通常以概率表示 [IEEE Std 610.12 1990]。

**大端序** “多字节数据项始终以大端序存储，其中高字节在前” [JVMSpec 1999] 第 4 章“类文件格式”。该术语指的是乔纳森·斯威夫特的讽刺小说《格列佛游记》中小人国和比列夫斯库之间关于（是从鸡蛋的大头还是小头敲开水煮蛋）的紧张关系；它最早由丹尼·科恩应用于字节序问题 [Cohen 1981]。

**规范化** 将输入减少为其等价的最简单已知形式。

**类变量** 类变量是在类声明中使用关键字 static 声明的字段，或是在接口声明中使用或不使用关键字 static 声明的字段。当其类或接口被准备时创建类变量，并将其初始化为默认值。当其类或接口被卸载时，类变量实际上不再存在 [JLS 2005]。

**条件谓词** 由类的状态变量构成的表达式，线程继续执行必须为真。线程通过 Object.wait()、Thread.sleep() 或其他机制暂停执行，并在稍后恢复，据推测当要求为真且收到通知时 [Goetz 2006a]。

**冲突访问** 对同一变量的两次访问（读取或写入），前提是至少有一次访问是写入 [JLS 2005]。

**数据竞争** 同一变量的未由 happens-before 关系排序的冲突访问 [JLS 2005]。

**死锁** 当两个或多个线程相互等待对方的锁而阻塞时，即被认为发生了死锁。任何线程都无法取得任何进展。

**容错性** 系统或组件在存在错误输入的情况下继续正常运行的能力 [IEEE Std 610.12 1990]。

**漏洞利用** 利用安全漏洞来违反显式或隐式安全策略的一段软件或技术 [Seacord 2005a]。

**故障安全** 涉及系统或组件在发生故障时自动将自身置于安全运行模式——例如，当正常操作失败时，交通灯会恢复为所有方向闪烁红灯 [IEEE Std 610.12 1990]。

**故障软化** 涉及系统或组件在发生某些故障时继续提供部分操作能力——例如，如果黄灯故障，交通灯继续在红灯和绿灯之间交替 [IEEE Std 610.12 1990]。

**故障容忍** 系统或组件在存在硬件或软件故障的情况下继续正常运行的能力 [IEEE Std 610.12 1990]。

**先行-发生顺序** 两个操作可以通过 happens-before 关系进行排序。如果一个操作在另一个操作之前发生，则第一个操作对第二个操作可见且排在其之前.... 应当注意的是，两个操作之间存在 happens-before 关系并不一定意味着它们在实现中必须按该顺序发生。如果重排序产生的结果与合法执行一致，则不违法.... 更具体地说，如果两个操作共享 happens-before 关系，它们不一定必须与任何不共享 happens-before 关系的代码看起来是按该顺序发生的。例如，一个线程中与另一个线程中的读取存在数据竞争的写入，可能对这些读取来说看起来是乱序发生的 [JLS 2005]。

**堆内存** 可在线程之间共享的内存称为共享内存或堆内存。所有实例字段、静态字段和数组元素都存储在堆内存.... 局部变量（§14.4）、形式方法参数（§8.4.1）或异常处理程序参数永远不会在线程之间共享，且不受内存模型影响 [JLS 2005]。

**隐藏** 如果一个类字段与超类中的字段具有相同的标识符，则该类字段隐藏超类字段。隐藏的字段从该类不可访问。同样，如果一个类方法与超类中的方法具有相同的标识符但不兼容的签名，则该类方法隐藏超类方法。隐藏的方法从该类不可访问。有关正式定义，请参见 [JLS 2005] §8.4.8.2。与覆盖相对。





### immutable
当应用于对象时，这意味着其状态在初始化后不能更改。“如果满足以下条件，则对象是不可变的：

- 其状态在构造后不能修改；
- 其所有字段都是 final；并且
- 它被正确构造（this 引用在构造期间不会逸出）。

从技术上讲，可以在不将所有字段设为 final 的情况下拥有不可变对象。String 就是这样一个类，但这依赖于关于良性数据竞争的精妙推理，这需要深入理解 Java 内存模型。（好奇者：String 在首次调用 hashCode 时会惰性计算哈希码，并将其缓存在非 final 字段中，但这仅在该字段只能取一个非默认值且每次计算时都相同时才有效，因为该值是从不可变状态确定性推导出来的。）" [Goetz 2006a].

不可变对象本质上是线程安全的；它们可以在多个线程之间共享，或在无需同步的情况下发布，尽管通常需要声明包含其引用的字段为 volatile 以确保可见性。不可变对象可以包含可变子对象，前提是子对象的状态在不可变对象构造完成后不能被修改。

### 初始化安全
当对象的构造函数完成时，该对象被视为完全初始化。一个只能在对象完全初始化后才能看到其引用的线程，保证能看到该对象 final 字段的正确初始化值 [JLS 2005]。

### 实例变量
实例变量是在类声明中不使用 static 关键字声明的字段。如果类 T 有一个名为 f 的实例变量字段，那么作为类 T 或其任何子类的每个新创建对象的一部分，会创建一个新的实例变量 a 并将其初始化为默认值。当该字段所属的对象不再被引用，并且对象的任何必要终结化完成后，实例变量实际上将不再存在 [JLS 2005]。

### 中断策略
中断策略决定线程如何解释中断请求——在检测到中断时执行什么操作（如果有的话），哪些工作单元相对于中断被视为原子操作，以及它对中断的反应速度有多快 [Goetz 2006a]。

### 不变式
在程序执行的某些点被假设为真，但未正式指定的属性。它们可用于 assert 语句，或在注释中非正式指定。不变式常用于推理程序正确性。

### 活跃性
每个操作或方法调用都能执行到完成而不被中断的属性，即使这与安全性相悖。

### 记忆化
一种主要用于加速计算机程序的优化技术，通过让函数调用避免重复计算先前处理过的输入的结果 [White 2003]。

### 内存模型
“决定内存访问如何排序以及何时保证可见的规则称为 Java 编程语言的内存模型” [JPL 2006]。“给定一个程序及其执行跟踪，内存模型描述该执行跟踪是否是该程序的合法执行” [JLS 2005]。

### 规范化
将数据转换为其最简单已知（和预期）形式的有损转换。“当实现将字符串保持在规范化形式时，可以确保等价字符串具有唯一的二进制表示” [Davis 2008a]。

### 规范化 (URI)
规范化是从分层 URI 的路径组件中删除不必要的“.”和“..”段的过程。每个“.”段都会被简单删除。只有当“..”段前面是非“..”段时，才会删除“..”段。规范化对不透明 URI 没有影响 [API 2006]。

### 遮蔽（obscure）
如果两个标识符相同，但遮蔽标识符并未隐藏被遮蔽标识符，则一个作用域标识符会遮蔽包含作用域中的另一个标识符。例如，当遮蔽标识符是变量而被遮蔽标识符是类型时，就会发生这种情况。有关更多信息，请参见 [JLS 2005] §6.3.2。

### 过时引用
过时引用是指永远不会再次被解引用的引用 [Bloch 2008]。

### 开放调用
在同步区域之外调用的外来方法称为开放调用 [Bloch 2008]，[Lea 2000a]。

### 覆盖
如果类方法与超类中的方法具有兼容签名，则该类方法覆盖超类中的方法。被覆盖的方法仍可通过 super 关键字从该类访问。有关正式定义，请参见 [JLS 2005] §8.4.8.1。与隐藏（hide）相对。

### 偏序
对某些（但不一定是所有）项目对定义的顺序。例如，集合 {a, b} 和 {a, c, d} 是 {a, b, c, d} 的子集，但两者互不为子集。因此，“是……的子集”是集合上的偏序关系 [Black 2004]。

### 程序顺序
线程根据线程内语义执行线程间操作的顺序。“程序顺序[可以描述]为 .class 文件中存在的字节码的顺序，它们将基于控制流值执行”（David Holmes，JMM 邮件列表）。¹

1. https://mailman.cs.umd.edu/mailman/private/javamemorymodel-discussion/2007-September/000086.html

### 发布对象
发布对象是指使其可供当前作用域之外的代码使用，例如将其引用存储在其他代码可以找到的位置，从非私有方法返回它，或将其传递给另一个类中的方法 [Goetz 2006a]。

### 竞态条件
“一般竞争会导致非确定性执行，并且是旨在确定性的程序中的失败” [Netzer 1992]。“当计算的正确性取决于运行时多个线程的相对时序或交错时，就会发生竞态条件” [Goetz 2006a]。

### 相对化 (URI)
相对化是解析的逆运算。例如，将 URI http://java.sun.com/j2se/1.3/docs/guide/index.html 相对于基 URI http://java.sun.com/j2se/1.3 进行相对化，会得到相对 URI docs/guide/index.html [API 2006]。

### 安全发布
要安全地发布对象，必须同时使对象的引用和对象的状态对其他线程可见。正确构造的对象可以通过以下方式安全地发布：

- 从静态初始化器初始化对象引用。
- 将其引用存储到 volatile 字段中。
- 将其引用存储到 final 字段中。
- 将其引用存储到由（synchronized）锁正确保护的字段中。

[Goetz 2006a，第 3.5 节“安全发布”]

### 安全性
其主要目标是确保所有对象在多线程环境中保持一致状态 [Lea 2000a]。

### 清理
清理是一个用于验证输入并将其转换为符合复杂子系统输入要求的表示形式的术语。例如，数据库可能要求在存储之前对所有无效字符进行转义或消除。输入清理是指通过删除、替换、编码或转义字符来消除输入中不需要的字符。

### 安全缺陷
构成潜在安全风险的软件缺陷 [Seacord 2005]。

### 敏感代码
执行非受信代码禁止执行的操作的任何代码。此外，访问敏感数据的任何代码（参见 sensitive data）。例如，正确运行需要增强权限的代码通常被视为敏感代码。

### 敏感数据
必须保持安全的任何数据。此安全要求的后果包括：

- 非受信代码禁止访问敏感数据。
- 受信代码禁止将敏感数据泄露给非受信代码。

敏感数据的示例包括密码和个人身份信息。

### 顺序一致性
“顺序一致性是对程序执行中可见性和顺序的非常强的保证。在顺序一致执行中，所有单个操作（如读和写）存在一个与程序顺序一致的全序，并且每个单个操作都是原子的，并立即对每个线程可见……如果程序正确同步，则程序的所有执行都将显得是顺序一致的（§17.4.3）” [JLS 2005]。顺序一致性意味着操作的语句中不会有编译器优化。将顺序一致性作为内存模型并禁止其他原语可能过于限制，因为在这种情况下，编译器不允许进行优化和重排代码 [JLS 2005]。

### 隐藏
如果两个标识符相同且都引用变量，则一个作用域标识符会隐藏包含作用域中的另一个标识符。它们也可能都引用方法或类型。被隐藏的标识符在隐藏标识符的作用域中不可访问。有关更多信息，请参见 [JLS 2005] §6.3.1。与遮蔽（obscure）相对。

### 同步
Java 编程语言提供了多种线程间通信机制。其中最基本的方法是同步，它使用监视器实现。Java 中的每个对象都与一个监视器关联，线程可以锁定或解锁该监视器。同一时间只有一个线程可以持有监视器的锁。任何其他试图锁定该监视器的线程都会被阻塞，直到它们能够获得该监视器的锁 [JLS 2005]。

### 饥饿
一个或多个线程在较长时间内阻止其他线程访问共享资源的状况。例如，调用执行耗时操作的同步方法的线程会导致其他线程饥饿。

### 污染数据
源自非受信源或其输入包含污染数据的操作结果的数据。污染数据可以通过适当的数据验证进行清理（也称为去污）。请注意，非受信代码的所有输出都必须被视为污染数据 [Jovanovich 2006]。

### 线程安全
如果对象可以被多个线程共享而不会出现任何数据竞争的可能性，则该对象是线程安全的。“线程安全对象在内部执行同步，因此多个线程可以通过其公共接口自由访问它，而无需进一步同步” [Goetz 2006a]。不可变类按定义是线程安全的。可变类如果正确同步，也可以是线程安全的。





**全序** 针对集合中所有项对定义的序。例如，<=（小于或等于）是整数上的全序，也就是说，对于任意两个整数，其中一个小于或等于另一个 [Black 2006]。

**受信任代码** 由原始类加载器加载的代码，无论其是否构成 Java API。在本文中，此含义被扩展为包括从已知实体获得并被授予不受信任代码所不具备的权限的代码。根据此定义，不受信任代码和受信任代码可以共存于单个类加载器（不一定是原始类加载器）的命名空间中。在这种情况下，安全策略必须通过向受信任代码分配适当特权而拒绝向不受信任代码分配这些特权，来明确做出此区分。

**不受信任代码** 来源未知且执行时可能造成某些危害的代码。不受信任代码并不总是恶意的，但通常难以自动判断。因此，不受信任代码应在沙箱环境中运行。

**volatile**（易变）“对 volatile 字段（8.3.1.4）的写入在对该字段的每个后续读取之前发生” [JLS 2005]。“代表线程对 volatile 变量主副本的操作由主内存严格按照线程请求的顺序执行” [JVMSpec 1999]。对 volatile 变量的访问是顺序一致的，这也意味着这些操作免受编译器优化。声明变量为 volatile 可确保如果有任何线程修改它，所有线程都能看到该变量的最新值。volatile 保证原始值的原子读取和写入；然而，它不保证诸如变量递增（读-修改-写序列）等复合操作的原子性。

**漏洞** 允许攻击者违反显式或隐式安全策略的一组条件 [Seacord 2005]。

本页故意留空

## 参考文献

- [Abadi 1996] Martin Abadi 和 Roger Needham, 加密协议的审慎工程实践, IEEE 软件工程事务, 第 22 卷, 第 1 期, 1996, 6–15.
- [API 2006] Java 平台，标准版 6 API 规范, Sun Microsystems, 2006. 可于 http://download.oracle.com/javase/6/docs/api/ 查阅.
- [Austin 2000] Calvin Austin 和 Monica Pawlan, Java 2 平台高级编程, Addison-Wesley Longman, Boston, 2000.
- [Black 2004] Paul E. Black 和 Paul J. Tanenbaum, 部分序, 收录于《算法与数据结构词典》[在线], Paul E. Black (编), 美国国家标准与技术研究院, 2004 年 12 月 17 日. 可于 http://xlinux.nist.gov/dads/HTML/partialorder.html 查阅.
- [Black 2006] Paul E. Black 和 Paul J. Tanenbaum, 全序, 收录于《算法与数据结构词典》[在线], Paul E. Black (编), 美国国家标准与技术研究院, 2006 年 3 月 30 日. 可于 http://xlinux.nist.gov/dads/HTML/totalorder.html 查阅.
- [Bloch 2001] Joshua Bloch, 《Effective Java：编程语言指南》, Addison-Wesley Professional, Boston, 2001.
- [Bloch 2005a] Joshua Bloch 和 Neal Gafter, Java™ 陷阱：陷阱、坑点和极端案例, Addison-Wesley Professional, Boston, 2005.
- [Bloch 2005b] Joshua Bloch 和 Neal Gafter, 更多编程谜题, JavaOne 会议, 2005.
- [Bloch 2007] Joshua Bloch, 《Effective Java™ 重装上阵：这次（不）是真的》, JavaOne 会议, 2007.
- [Bloch 2008] Joshua Bloch, 《Effective Java》，第 2 版, Addison-Wesley Professional, Boston, 2008.
- [Bloch 2009] Joshua Bloch 和 Neal Gafter, 谜题回归：廉货与震撼, JavaOne 会议, 2009.
- [Boehm 2005] Hans-J. Boehm, 终结化、线程和基于 Java™ 技术的内存模型, JavaOne 会议, 2005.
- [Campione 1996] Mary Campione 和 Kathy Walrath, 《Java 教程：面向 Internet 的面向对象编程》, Addison-Wesley, Reading, MA, 1996.
- [CCITT 1988] CCITT. 《CCITT 蓝皮书》，建议 X.509 和 ISO 9594-8：目录—认证框架, 国际电信联盟, 日内瓦, 1988.
- [Chan 1999] Patrick Chan, Rosanna Lee 和 Douglas Kramer, 《Java 类库：Java 2 平台 v1.2 补充》，第 2 版，第 1 卷, Prentice Hall, Upper Saddle River, NJ, 1999.
- [Chess 2007] Brian Chess 和 Jacob West, 基于静态分析的安全编程, Addison-Wesley Professional, Boston MA, 2007.
- [Christudas 2005] Java 类加载内部机制, ONJava, 2005. 可于 http://onjava.com/pub/a/onjava/2005/01/26/classloading.html 查阅.
- [Cohen 1981] 关于圣战与和平请求, IEEE 计算机, 第 14 卷, 第 10 期, 1981.
- [Conventions 2009] Java 编程语言代码约定, Sun Microsystems, 2009. 可于 http://www.oracle.com/technetwork/java/codeconv-138413.html 查阅.
- [CVE 2011] 常见漏洞与披露, MITRE 公司, 2011. 可于 http://cve.mitre.org 查阅.
- [Coomes 2007] John Coomes, Peter Kessler 和 Tony Printezis, 垃圾回收友好型编程, Java SE 垃圾回收组, Sun Microsystems, JavaOne 会议, 2007.
- [Core Java 2004] Cay S. Horstmann 和 Gary Cornell, 《Core Java™ 2 卷 I——基础》，第 7 版, Prentice Hall PTR, Boston, 2004.
- [Cunningham 1995] Ward Cunningham, 信息完整性的 CHECKS 模式语言, 收录于《程序设计模式语言》, James O. Coplien 和 Douglas C. Schmidt (编), Addison-Wesley Professional, Reading, MA, 1995.
- [Daconta 2000] Michael C. Daconta, 当 Runtime.exec() 不起作用时, JavaWorld.com, 2000. 可于 http://www.javaworld.com/javaworld/jw-12-2000/jw-1229-traps.html 查阅.
- [Daconta 2003] Michael C. Daconta, Kevin T. Smith, Donald Avondolio 和 W. Clay Richardson, 更多 Java 陷阱, Wiley Publishing, New York, 2003.
- [Darwin 2004] Ian F. Darwin, 《Java 食谱》, O’Reilly, Sebastopol, CA, 2004.
- [Davis 2008a] Mark Davis 和 Martin Dürst, Unicode 标准附录 #15, Unicode 规范化形式, 2008. 可于 http://unicode.org/reports/tr15/ 查阅.
- [Davis 2008b] Mark Davis 和 Michel Suignard, Unicode 技术报告 #36, Unicode 安全注意事项, 2008. 可于 http://unicode.org/reports/tr36/ 查阅.
- [Dennis 1966] Jack B. Dennis 和 Earl C. Van Horn, 多道程序计算机的编程语义, ACM 通讯, 第 9 卷, 第 3 期, 1966 年 3 月, 第 143–155 页, DOI=10.1145/365230.365252. 可于 http://doi.acm.org/10.1145/365230.365252 查阅.
- [DHS 2006] 构建安全, 美国国土安全部, 2006. 可于 https://buildsecurityin.us-cert.gov/bsi/home.html 查阅.
- [Dormann 2008] Will Dormann, 签名 Java Applet 安全性：比 ActiveX 更糟?, CERT 漏洞分析博客, 2008. 可于 http://www.cert.org/blogs/certcc/2008/06/signed_java_security_worse_tha.html 查阅.
- [Doshi 2003] Gunjun Doshi, 异常处理最佳实践, ONJava.com, 2003. 可于 http://onjava.com/pub/a/onjava/2003/11/19/exceptions.html 查阅.
- [Dougherty 2009] Chad Dougherty, Kirk Sayre, Robert C. Seacord, David Svoboda 和 Kazuya Togashi, 安全设计模式, CMU/SEI-2009-TR-010, 国防技术信息中心, Ft. Belvoir, VA, 2009.
- [Eclipse 2008] Eclipse 平台, 2008.
- [Encodings 2006] 支持的编码, Sun Microsystems, 2006. 可于 http://download.oracle.com/javase/6/docs/technotes/guides/intl/encoding.doc.html 查阅.
- [EMA 2011] Java SE 6 文档，扩展机制架构, Sun Microsystems, Inc. (2011). 可于 http://download.oracle.com/javase/6/docs/technotes/guides/extensions/spec.html 查阅.
- [Enterprise 2003] O'Reilly Java 作者, *Java 企业最佳实践*, O'Reilly, Sebastopol, CA, 2003.
- [ESA 2005] Java 编码标准, 由欧洲空间局 (ESA) 软件标准化与控制委员会 (BSSC) 制定, 2005.
- [Fairbanks 2007] *设计片段*, 国防技术信息中心, Ft. Belvoir, VA, 2007. 可于 http://reports-archive.adm.cs.cmu.edu/anon/isi2007/abstracts/07-108.html 查阅.
- [FindBugs 2008] FindBugs 错误描述, 2008. 可于 http://findbugs.sourceforge.net 查阅.
- [Fisher 2003] Maydene Fisher, Jon Ellis 和 Jonathan Bruce, *JDBC API 教程与参考*，第 3 版, Addison-Wesley, Boston MA, 2003.
- [Flanagan 2005] David Flanagan, *Java 权威指南*，第 5 版, O'Reilly, Sebastopol, CA, 2005.
- [Forman 2005] Ira R. Forman 和 Nate Forman, *Java 反射实战*, Manning Publications, Greenwich, CT, 2005.
- [Fortify 2008] 影响安全的编码错误分类法, Java/JSP, Fortify Software, 2008. 可于 https://www.fortify.com/vulncat/en/vulncat/index.html 查阅.
- [Fox 2001] Joshua Fox, 什么时候单例不是单例? Sun 开发者网络, 2001. 可于 http://www.javaworld.com/javaworld/jw-01-2001/jw-0112-singleton.html 查阅.
- [FT 2008] 函数表，类 FunctionTable，字段详情，public static FuncLoader m_functions, 2008. 可于 http://www.stylusstudio.com/api/xalan-j_2_6_0/org/apache/xpath/compiler/FunctionTable.html 查阅.
- [Gafter 2006] Neal Gafter, Neal Gafter 的博客, 2006. 可于 http://gafter.blogspot.com 查阅.
- [Gamma 1995] Erich Gamma, Richard Helm, Ralph Johnson 和 John M. Vlissides, *设计模式：可复用面向对象软件的基础*, Addison-Wesley Professional, Boston, 1995.
- [Garfinkel 1996] Simon Garfinkel 和 Gene Spafford, *UNIX 与 Internet 安全实用指南*，第 2 版, O'Reilly, Sebastopol, CA, 1996.




- [Garms 2001] Jess Garms 和 Daniel Somerfield, Professional Java Security, 沃克斯出版社, 芝加哥, 2001.

- [Goetz 2002] Brian Goetz, Java 理论与实践：不要在构造期间让 this 引用逃逸, IBM developerWorks (Java 技术), 2002. 可于 http://www.ibm.com/developerworks/java/library/j-jtp0618/index.html 查阅.

- [Goetz 2004a] Brian Goetz, Java 理论与实践：垃圾回收与性能, IBM developerWorks (Java 技术), 2004. 可于 http://www.ibm.com/developerworks/java/library/j-jtp01274/index.html 查阅.

- [Goetz 2004b] Brian Goetz, Java 理论与实践：异常辩论：查还是不查？, IBM developerWorks (Java 技术), 2004. 可于 http://www.ibm.com/developerworks/java/library/j-jtp05254/index.html 查阅.

- [Goetz 2004c] Brian Goetz, Java 理论与实践：原子操作, IBM developerWorks (Java 技术), 2004. 可于 http://www.ibm.com/developerworks/java/library/j-jtp11234/. 查阅.

- [Goetz 2005a] Brian Goetz, Java 理论与实践：做一个良好的（事件）监听器，编写和支持事件监听器的准则, IBM developerWorks (Java 技术), 2005. 可于 http://www.ibm.com/developerworks/java/library/j-jtp07265/index.html 查阅.

- [Goetz 2005b] Brian Goetz, Java 理论与实践：使用弱引用堵塞内存泄漏, IBM developerWorks (Java 技术), 2005. 可于 http://www.ibm.com/developerworks/java/library/j-jtp11225/. 查阅.

- [Goetz 2006a] Brian Goetz, Tim Peierls, Joshua Bloch, Joseph Bowbeer, David Holmes, 和 Doug Lea, Java 并发编程实践, 艾迪生-韦斯利专业出版, 波士顿, 2006.

- [Goetz 2006b] Brian Goetz, Java 理论与实践：良好的内务管理实践, IBM developerWorks (Java 技术), 2006. 可于 http://www.ibm.com/developerworks/java/library/j-jtp03216/index.html 查阅.

- [Goetz 2007] Brian Goetz, Java 理论与实践：管理易变性，使用 volatile 变量的准则, IBM developerWorks (Java 技术), 2006. 可于 http://www.ibm.com/developerworks/java/library/j-jtp06197/. 查阅.

- [Goldberg 1991] David Goldberg, 每个计算机科学家都应了解的浮点运算知识, 太阳微系统公司, 1991年3月. 可于 http://download.oracle.com/docs/cd/E19957-01/806-3568/ncg_goldberg.html 查阅.

- [Gong 2003] Li Gong, Gary Ellison, 和 Mary Dageforde, 深入Java 2平台安全：架构、API设计与实现，第2版, 普伦蒂斯霍尔, 马萨诸塞州波士顿, 2003.

- [Grand 2002] Mark Grand, Java中的模式，第1卷，第2版, 约翰·威利父子出版公司, 纽约, 2002.

- [Greanier 2000] Todd Greanier, 发现Java序列化API的秘密, 太阳开发者网络(SDN), 2000. 可于 http://java.sun.com/developer/technicalArticles/Programming/Serialization/ 查阅.

- [Green 2008] Roedy Green, 加拿大心智产品Java与互联网词汇表, 2008. 可于 http://mindprod.com/jgloss/jgloss.html 查阅.

- [Grigg 2006] Jeffery Grigg, 对内部类的反思, 2006. 可于 http://www.c2.com/cgi/wiki?ReflectionOnInnerClasses 查阅.

- [Grosso 2001] William Grosso, Java RMI, 奥莱利媒体, 加利福尼亚州塞巴斯托波尔, 2001.

- [Gupta 2005] Satish Chandra Gupta 和 Rajeev Palanki, Java内存泄漏——捉我如果你能, 2005. 可于 http://www.ibm.com/developerworks/rational/library/05/0816_GuptaPalanki/ 查阅.

- [Haack 2006] Christian Haack, Erik Poll, Jan Schäfer, 和 Aleksy Schubert, Java中的不可变对象, 2006. 可于 http://pms.cs.ru.nl/iris-diglib/src/getContent.php?id=2006-Haack-ObjectsImmutable 查阅.

- [Haggar 2000] Peter Haggar, 实用Java™编程语言指南, 艾迪生-韦斯利专业出版, 马萨诸塞州波士顿, 2000.

- [Halloway 2000] Stuart Halloway, Java开发者连接技术提示, 2000年3月28日.

- [Halloway 2001] Stuart Halloway, Java开发者连接技术提示, 2001年1月30日.

- [Harold 1997] Elliotte Rusty Harold, Java秘密, 约翰·威利父子出版公司, 纽约, 1997.

- [Harold 1999] Elliotte Rusty Harold, Java I/O, 奥莱利媒体, 加利福尼亚州塞巴斯托波尔, 1999.

- [Harold 2006] Elliotte Rusty Harold, Java I/O，第2版, 奥莱利媒体, 加利福尼亚州塞巴斯托波尔, 2006.

- [Hawtin 2008] Thomas Hawtin, 安全编码反模式：防止攻击和避免漏洞, 太阳微系统公司, Make It Fly 2008, 伦敦, 2008.

- [Heffley 2004] J. Heffley 和 P. Meunier, 源代码审计软件能否识别常见漏洞并用于评估软件安全性？, 第37届夏威夷系统科学国际会议(HICSS'04)论文集，第9轨道，第9卷, IEEE计算机学会, 2004年1月.

- [Henney 2003] Kevin Henney, 空对象，无中生有, 2003. 可于 http://www.two-sdg.demon.co.uk/curbralan/papers/europopl/NullObject.pdf 查阅.

- [Hitchens 2002] Ron Hitchens, Java™ NIO, 奥莱利媒体, 加利福尼亚州塞巴斯托波尔, 2002.

- [Hornig 2007] Charles Hornig, 高级Java™全球化, JavaOne会议, 2007.

- [Hovemeyer 2007] David Hovemeyer 和 William Pugh, 发现更多空指针错误，但不要太多, 第7届ACM SIGPLAN-SIGSOFT程序分析用于软件工具和工程研讨会论文集, 2007.

- [Howard 2002] Michael Howard 和 David C. LeBlanc, 编写安全代码，第2版, 微软出版社, 华盛顿州雷德蒙德, 2002.

- [Hunt 1998] J. Hunt 和 F Long, Java的可靠性：Java中软件缺陷分析, Software IEEE Proceedings, 1998.

- [IEC 60812 2006] 系统可靠性分析技术：失效模式与影响分析(FMEA)程序，第2版. 国际电工委员会, 日内瓦, 2006.

- [IEEE 754 2006] IEEE, 二进制浮点运算标准(IEEE 754-1985), 2006. 可于 http://grouper.ieee.org/groups/754/ 查阅.

- [ISO/IEC TR 24772:2010] ISO/IEC TR 24772. 信息技术—编程语言—通过语言选择和使用避免编程语言漏洞的指南, 2010年10月.

- [J2SE 2000] Java™ 2 SDK，标准版文档, 太阳微系统公司, J2SE文档版本1.3, 太阳微系统公司, 2000.

- [J2SE 2011] Java™ SE 7文档, J2SE文档版本1.7, Oracle公司, 2011.

- [JarSpec 2008] J2SE文档版本1.5, JAR文件规范, 太阳微系统公司, 2000.

- [Java 2006] Java—Java应用程序启动器, 太阳微系统公司, 2006.

- [Java2NS 1999] Marco Pistoia, Duane F. Reller, Deepak Gupta, Milind Nagur, 和 Ashok K. Ramani, Java 2网络安全, 普伦蒂斯霍尔, 新泽西州上萨德尔河, 1999.

- [JavaGenerics 2004] Oracle, 泛型, 太阳微系统公司, 2004. 可于 http://download.oracle.com/javase/1.5.0/docs/guide/language/generics.html 查阅.

- [JavaThreads 1999] Scott Oaks 和 Henry Wong, Java线程，第2版, 奥莱利媒体, 加利福尼亚州塞巴斯托波尔, 1999.

- [JavaThreads 2004] Scott Oaks 和 Henry Wong, Java线程，第3版, 奥莱利媒体, 加利福尼亚州塞巴斯托波尔, 2004.

- [JDK7 2008] Java™平台，标准版7文档, 太阳微系统公司, 2008年12月.

- [JLS 2005] James Gosling, Bill Joy, Guy Steele, 和 Gilad Bracha, Java语言规范，第3版, Java系列, 普伦蒂斯霍尔, 新泽西州上萨德尔河, 2005. 可于 http://java.sun.com/docs/books/jls/index.html 查阅.

- [JMX 2006] Java平台监控与管理, 太阳微系统公司, 2006. 可于 http://download.oracle.com/javase/6/docs/technotes/guides/management/index.html 查阅.

- [JMXG 2006] Java SE监控与管理指南, 太阳微系统公司, 2006. 可于 http://download.oracle.com/javase/6/docs/technotes/guides/management/toc.html 查阅.

- [JNI 2006] Java本地接口, 太阳微系统公司, 2006. 可于 http://download.oracle.com/javase/6/docs/technotes/guides/jni/index.html 查阅.

- [Jovanovic 2006] Nenad Jovanovic, Christopher Kruegel, 和 Engin Kirda, Pixy：用于检测Web应用程序漏洞的静态分析工具（短文）, 2006年IEEE安全与隐私研讨会(S&P’06)论文集，第258–263页, 2006年5月21–24日.

- [JPDA 2004] Java平台调试器架构(JPDA), 太阳微系统公司, 2004. 可于 http://download.oracle.com/javase/6/docs/technotes/guides/jpda/index.html 查阅.

- [JPL 2006] Ken Arnold, James Gosling, 和 David Holmes, Java™编程语言，第4版, 艾迪生-韦斯利专业出版, 波士顿, 2006.

- [JSR-133 2004] JSR-133：Java™内存模型与线程规范, 2004. 可于 http://www.cs.umd.edu/~pugh/java/memoryModel/jsr133.pdf 查阅.

- [JVMTI 2006] Java虚拟机工具接口(JVM TI), 太阳微系统公司, 2006. 可于 http://download.oracle.com/javase/6/docs/technotes/guides/jvmti/index.html 查阅.

- [JVMSpec 1999] Java虚拟机规范, 太阳微系统公司, 1999. 可于 http://java.sun.com/docs/books/jvms/ 查阅.

- [Kabanov 2009] Jevgeni Kabanov, 终极Java谜题, 2009年2月16日. 可于 http://downgra.de/2009/02/16/the-ultimate-java-puzzler/ 查阅.

- [Kabutz 2001] Heinz M. Kabutz, Java专家通讯, 2001.

- [Kalinovsky 2004] Alex Kalinovsky, 隐蔽Java：反编译、补丁和逆向工程技术, SAMS出版公司, 波士顿, 2004.




- [Knoernschild 2001] 柯克·克诺恩希尔德, Java™ 设计：对象、UML 和流程, 艾迪生-韦斯利专业出版, 波士顿, 2001.

- [Lai 2008] 查理·赖, Java 不安全性：解释可能危及代码的微妙之处, 2008. 可在以下网址查阅：http://ieeexplore.ieee.org/xpl/freeabs_all.jsp?reload=true&arnumber=4420062.

- [Langer 2008] 安杰莉卡·朗格, 实用性——使用 Java 泛型编程, 2008. 可在以下网址查阅：http://www.angelikalanger.com/GenericsFAQ/FAQSections/ProgrammingIdioms.html.

- [Laplante 2005] 菲利普·A·拉普兰特, 科林·J·尼尔, 反模式：识别、重构与管理. 奥尔巴赫出版. 2005.

- [Lea 2000a] 道格·利亚, Java 并发编程, 第 2 版, 艾迪生-韦斯利专业出版, 波士顿, 2000.

- [Lea 2000b] 道格·利亚和威廉·普, 基于 Java™ 技术的线程的正确且高效的同步, JavaOne 会议, 2000.

- [Lea 2008] 道格·利亚, 面向编译器编写者的 JSR-133 食谱, 2008. 可在以下网址查阅：http://g.oswego.edu/dl/jmm/cookbook.html.

- [Lee 2009] 李尚珍, 马赫什·索马尼, 和德巴希斯·萨哈, 健壮且可扩展的并发编程：一线经验教训, JavaOne 会议, 2009.

- [Liang 1997] 梁胜, Java™ 原生接口：程序员指南与规范, 艾迪生-韦斯利专业出版, 麻萨诸塞州雷丁, 1997.

- [Liang 1998] 梁胜和吉拉德·布拉查, Java™ 虚拟机中的动态类加载, 第 13 届 ACM SIGPLAN 面向对象编程、系统、语言与应用会议论文集, 1998.

- [Lieberman 1986] 亨利·利伯曼, 使用原型对象在面向对象系统中实现共享行为, 面向对象编程系统、语言与应用会议论文集, 第 214–223 页 (ISSN 0362-1340), 麻省理工学院, 1986.

- [Lo 2005] 罗·家天, 维塔瓦斯·斯里萨安, 和 J·莫里斯·张, 垃圾回收中的安全问题, STSC Crosstalk, 2005 年 10 月.

- [Long 2005] 弗雷德·朗, Java 中的软件漏洞, CMU/SEI-2005-TN-044, 软件工程研究所, 卡内基梅隆大学, 2005.

- [LSOD 2002] 终极谵妄研究小组, Java 和 Java 虚拟机安全. 波兰: 终极谵妄研究小组, 2002.

- [Low 1997] 道格拉斯·洛, 通过混淆保护 Java 代码, 《Crossroads》第 4 卷, 第 3 期, 1997.

- [Macgregor 1998] 罗伯特·麦格雷戈, 戴夫·德宾, 约翰·奥利特, 和安德鲁·耶曼斯, Java 网络安全, 普伦蒂斯霍尔 PTR, 新泽西州上鞍河, 1998.

- [Mahmoud 2002] 卡赛·H·马赫穆德, 使用 Java API 压缩和解压缩数据, Oracle, 2002. 可在以下网址查阅：http://java.sun.com/developer/technicalArticles/Programming/compression/.

- [Mak 2002] 罗纳德·马克, Java 数值计算器：Java 程序员数值计算指南, 普伦蒂斯霍尔, 新泽西州上鞍河, 2002.

- [Manson 2004] 杰里米·曼森和布莱恩·格茨, JSR 133（Java 内存模型）常见问题解答, 2004. 可在以下网址查阅：http://www.cs.umd.edu/~pugh/java/memoryModel/jsr-133-faq.html#finalRight.

- [Manson 2006] 杰里米·曼森和威廉·普, Java™ 内存模型：并发的基石, JavaOne 会议, 2006.

- [Martin 1996] 罗伯特·C·马丁, 粒度, 1996. 可在以下网址查阅：http://www.objectmentor.com/resources/articles/granularity.pdf.

- [McCluskey 2001] 格伦·麦克克鲁斯基, Java 开发者连接技术提示, 2001 年 4 月 10 日.

- [McGraw 1999] 加里·麦格劳和爱德华·W·费尔滕, 保障 Java 安全：移动代码的业务实践, Wiley, 纽约, 1999.

- [McGraw 1998] 加里·麦格劳和爱德华·W·费尔滕, 开发更安全 Java 代码的十二条规则, JavaWorld.com, 1998. 可在以下网址查阅：http://www.javaworld.com/javaworld/jw-12-1998/jw-12-securityrules.html.

- [Mettler 2010a] 艾德里安·梅特勒, 大卫·瓦格纳, 和 T·克洛斯, Joe-E：面向安全的 Java 子集, 第 17 届网络与分布式系统安全研讨会, 2010.

- [Mettler 2010b] 艾德里安·梅特勒和大卫·瓦格纳, 面向对象功能 Java 子集中用于安全审查的类属性, 第 5 届 ACM SIGPLAN 编程语言与安全分析研讨会（PLAS '10）论文集, ACM, 第 7 篇, DOI=10.1145/1814217.1814224, 2010.

- [Miller 2009] 亚历克斯·米勒, Java™ 平台并发陷阱, JavaOne 会议, 2009.

- [MITRE 2011] MITRE 公司, 常见弱点枚举, 2011. 可在以下网址查阅：http://cwe.mitre.org/.

- [Mocha 2007] Mocha，Java 反编译器, 2007. 可在以下网址查阅：http://www.brouhaha.com/~eric/software/mocha/.

- [Monsch 2006] 扬·P·蒙施, 用 java.util.Random 破坏安全性, 版本 1.0, 2006.

- [MSDN 2009] 微软公司, 使用 SQL 转义序列, 2009. 可在以下网址查阅：http://msdn.microsoft.com/en-us/library/ms378045%28v=SQL.90%29.aspx.

- [Muchow 2001] 约翰·W·马肖, 使用 J2ME 进行 MIDlet 打包, ONJava.com, 2001. 可在以下网址查阅：http://onjava.com/pub/a/onjava/2001/04/26/midlet.html.

- [Müller 2002] 安德烈亚斯·米勒博士和杰弗里·西蒙斯, 异常处理：Java 1.4 中的常见问题与最佳实践, Sun Microsystems GmbH, 2002.

- [Naftalin 2006a] 莫里斯·纳夫塔林和菲利普·沃德勒, Java 泛型与集合, O’Reilly, 塞巴斯波尔, CA, 2006.

- [Naftalin 2006b] 莫里斯·纳夫塔林和菲利普·沃德勒, Java™ 泛型与集合：提高生产力的工具, JavaOne 会议, 2007.

- [Netzer 1992] 罗伯特·H·B·内策和巴顿·P·米勒, 什么是竞态条件？一些问题与形式化, 威斯康星大学麦迪逊分校, 1992.

- [Neward 2004] 特德·纽厄德, 高效企业级 Java, 艾迪生-韦斯利专业出版, 波士顿, 2004.

- [Nisewanger 2007] 杰夫·尼斯旺格, 避免反模式, JavaOne 会议, 2007.

- [Nolan 2004] 戈弗雷·诺兰, Java 反编译, Apress, 伯克利, CA, 2004.

- [Oaks 2001] 斯科特·奥克斯, Java 安全, O’Reilly, 塞巴斯波尔, CA, 2001.

- [Open Group 2004] IEEE 与开放组, 开放组基础规范第 6 版, 2004. 可在以下网址查阅：http://pubs.opengroup.org/onlinepubs/009695399/index.html.

- [Oracle 2010] Oracle 公司, Java SE 6 HotSpot 虚拟机垃圾回收调优, 2010.

- [OWASP 2005] 开放 Web 应用安全项目, 构建安全 Web 应用程序和 Web 服务指南, 2005.

- [OWASP 2007] 开放 Web 应用安全项目, Java EE 的 OWASP 十大安全风险, 2007. 可在以下网址查阅：https://www.owasp.org/images/8/89/OWASP_Top_10_2007_for_J2EE.pdf.

- [OWASP 2011] 开放 Web 应用安全项目 (OWASP), 2011. 可在以下网址查阅：https://www.owasp.org/index.php/Main_Page.

- [PCI 2010] PCI 安全标准委员会. 支付卡行业 (PCI) 数据安全标准 v2.0. 2010 年 10 月. 可在以下网址查阅：https://www.pcisecuritystandards.org/security_standards/index.php.

- [Permissions 2008] Java™ SE 6 开发工具包 (JDK) 中的权限, 太阳微系统公司, 2008. 可在以下网址查阅：http://download.oracle.com/javase/6/docs/technotes/guides/security/permissions.html.

- [Philion 2003] 保罗·菲利翁, 谨防泛型异常的危险, JavaWorld.com, 2003. 可在以下网址查阅：http://www.javaworld.com/javaworld/jw-10-2003/jw-1003-generics.html?page=2#sidebar1.

- [Phillips 2005] 艾迪生·P·菲利普斯, 我们还在统计字节吗？第 27 届国际化与 Unicode 会议, webMethods, 2005.

- [Pistoia 2004] 马尔科·皮斯托亚, 娜塔莉·纳加拉坦, 拉里·科维德, 和安东尼·纳达林, 企业级 Java 安全：构建安全的 J2EE 应用程序, 艾迪生-韦斯利专业出版, 波士顿, MA 2004.

- [Policy 2002] 太阳微系统公司, 默认策略实现与策略文件语法, 文档修订版 1.6, 2002. 可在以下网址查阅：http://download.oracle.com/javase/6/docs/technotes/guides/security/PolicyFiles.html.

- [Pugh 2004] 威廉·普, Java 内存模型（讨论参考）, 2004. 可在以下网址查阅：http://www.cs.umd.edu/~pugh/java/memoryModel/.

- [Pugh 2008] 威廉·普, 有缺陷的 Java 代码：将 WTF 代码转化为学习经验, JavaOne 会议, 2008.

- [Pugh 2009] 威廉·普, 有缺陷的 Java 代码：重要的错误, JavaOne 会议, 2009.

- [Reasoning 2003] Reasoning 检测服务缺陷数据 Tomcat v1.4.24, 2003 年 11 月 14 日. 可在以下网址查阅：http://www.reasoning.com/pdl/Tomcat_Defect_Report.pdf.

- [Reflect 2006] 太阳微系统公司, 反射, 2006. 可在以下网址查阅：http://download.oracle.com/javase/6/docs/technotes/guides/reflection/index.html.

- [Rogue 2000] 弗米伦, 安布勒, 邦加德纳, 梅茨, 米斯费尔特, 舒尔, 和汤普森, Java 风格要素, 剑桥大学出版社, 纽约, 2000.

- [Rotem 2008] 阿农·罗特姆-加尔-奥兹, 分布式计算谬误解析, 2008. 可在以下网址查阅：http://www.rgoarchitects.com/Files/fallacies.pdf.

- [Roubtsov 2003a] 弗拉基米尔·鲁布茨夫, 违反 Java 异常处理规则很容易, JavaWorld.com, 2003. 可在以下网址查阅：http://www.javaworld.com/javaworld/javaqa/2003-02/02-qa-0228-evilthrow.html.

- [Roubtsov 2003b] 弗拉基米尔·鲁布茨夫, 进入序列化神话的迷雾, JavaWorld.com, 2003. 可在以下网址查阅：http://www.javaworld.com/javaworld/javaqa/2003-06/02-qa-0627-mythser.html?page=1.





- [Saltzer 1974] J. H. Saltzer, Multics 中的保护与信息共享控制, ACM 通讯 17, 7 (1974 年 7 月): 388–402.

- [Saltzer 1975] J. H. Saltzer 和 M. D. Schroeder, 计算机系统中的信息保护, IEEE 论文集 第 63 卷, 第 9 期, 1975, 1278–1308.

- [SCG 2009] Sun Microsystems, Java 编程语言安全编码指南, 3.0 版, 2009. 可在 http://www.oracle.com/technetwork/java/seccodeguide-139067.html 查阅.

- [Schildt 2007] Herb Schildt, Herb Schildt 的 Java 编程食谱, McGraw-Hill, 纽约, 2007.

- [Schneier 2000] Bruce Schneier, 秘密与谎言——网络世界中的数字安全, Wiley, 纽约, 2000.

- [Schönefeld 2002] Marc Schönefeld. Java 字节码工程中的安全方面. BlackHat Briefings 2002, 拉斯维加斯, 2002 年 8 月.

- [Schönefeld 2004] Marc Schönefeld. Opera 7.54 中的 Java 漏洞, BUGTRAQ 邮件列表 (bugtraq@securityfocus.com), 2004 年 11 月.

- [Schwarz 2004] Don Schwarz, 避免受检异常, ONJava, 2004. 可在 http://www.oreillynet.com/onjava/blog/2004/09/avoiding_checked_exceptions.html 查阅.

- [Schweisguth 2003] Dave Schweisguth, Java 技巧 134: 捕获异常时, 不要撒网太宽, JavaWorld.com, 2003. 可在 http://www.javaworld.com/javaworld/javatips/jw-java134.html?page=2 查阅.

- [SDN 2011] Sun Microsystems, SUN 开发者网络, 1994–2008.

- [Seacord 2005] Robert C. Seacord, C 和 C++ 中的安全编码, Addison-Wesley Professional, 波士顿, 2005.

- [Seacord 2008] Robert C. Seacord, CERT C 安全编码标准, Addison-Wesley Professional, 波士顿, 2008.

- [Seacord 2010] Robert C. Seacord, William Dormann, James McCurley, Philip Miller, Robert Stoddard, David Svoboda 和 Jefferson Welch, 能源交付系统源代码分析实验室 (SCALE), CMU/SEI-2010-TR-021, 卡内基梅隆大学软件工程学院, 匹兹堡, PA, 2010 年 12 月.

- [SecArc 2006] Sun Microsystems, Java 2 平台安全架构, 2006. 可在 http://download.oracle.com/javase/6/docs/technotes/guides/security/spec/security-spec.doc.html 查阅.

- [Secunia 2008] Secunia ApS, Secunia 安全公告, 2008. 可在 http://secunia.com/advisories/ 查阅.

- [Security 2006] Sun Microsystems, Java 安全指南, 2006. 可在 http://download.oracle.com/javase/6/docs/technotes/guides/security/ 查阅.

- [SecuritySpec 2008] Sun Microsystems, Java 安全架构, 2008. 可在 http://download.oracle.com/javase/1.5.0/docs/guide/security/spec/security-specTOC.fm.html 查阅.

- [Sen 2007] Robi Sen, 避免 XPath 注入的危险, IBM developerWorks, 2007. 可在 http://www.ibm.com/developerworks/xml/library/x-xpathinjection/index.html 查阅.

- [Steel 2005] Christopher Steel, Ramesh Nagappan 和 Ray Lai, 核心安全模式: J2EE、Web 服务和身份管理的最佳实践与策略, Prentice Hall PTR, 新泽西州上沙德尔河, 2005.

- [Steele 1977] G. L. Steele, 算术移位有害论, ACM SIGPLAN 通讯 第 12 卷, 第 11 期 (1977), 61–69.

- [Steinberg 2005] Daniel H. Steinberg, 使用可变参数语言特性的 Java 开发者连接技术提示, 2005 年 1 月 4 日.

- [Sterbenz 2006] Andreas Sterbenz 和 Charlie Lai, 安全编码反模式: 避免漏洞, Sun Microsystems, JavaOne 会议, 2006.

- [Steuck 2002] Gregory Steuck, XXE (XML 外部实体) 攻击, 2002. 可在 http://www.securityfocus.com/archive/1/297714 查阅.

- [Sun 1999] 为什么 Thread.stop、Thread.suspend、Thread.resume 和 Runtime.runFinalizersOnExit 已弃用? Sun Microsystems, 1999. 可在 http://download.oracle.com/javase/1.4.2/docs/guide/misc/threadPrimitiveDeprecation.html 查阅.

- [Sun 2002] 反射, Sun Microsystems, 2002. 可在 http://download.oracle.com/javase/1.5.0/docs/guide/reflection/index.html 查阅.

- [Sun 2003] Sun Microsystems, Sun ONE 应用服务器 7 性能调优指南, 2003. 可在 http://download.oracle.com/docs/cd/E19199-01/817-2180-10/ 查阅.

- [Sun 2004a] Java 管理扩展 (JMX), Sun Microsystems, 2004. 可在 http://download.oracle.com/javase/1.5.0/docs/guide/jmx/index.html 查阅.

- [Sun 2004b] Java 对象序列化规范, 1.5.0 版, Sun Microsystems, 2004. 可在 http://download.oracle.com/javase/1.5.0/docs/guide/serialization/spec/serialTOC.html 查阅.

- [Sun 2004d] JVM 工具接口, Sun Microsystems, 2004. 可在 http://download.oracle.com/javase/1.5.0/docs/guide/jvmti/jvmti.html 查阅.

- [Sun 2006] Java™ 平台, 标准版 6 文档, Sun Microsystems, 2006. 可在 http://download.oracle.com/javase/6/docs/index.html 查阅.

- [Sun 2008] Java™ 插件和小程序架构, Sun Microsystems, 2008. 可在 http://download.oracle.com/javase/6/docs/technotes/guides/jweb/applet/applet_execution.html 查阅.

- [Sutherland 2010] Dean F. Sutherland 和 William L. Scherlis, 可组合线程着色, 第 15 届 ACM SIGPLAN 并行编程原理与实践研讨会论文集, 计算机协会, 纽约, 2010.

- [Tanenbaum 2003] Andrew S. Tanenbaum 和 Maarten Van Steen. 分布式系统: 原理与范式, 第 2 版, Prentice Hall, 新泽西州上沙德尔河, 2003.

- [TechTalk 2007] Josh Bloch 和 William Pugh, PhantomReference 威胁. 克隆体的进攻. 移位的复仇, JavaOne 会议, 2007.

- [Tomcat 2009] Apache 软件基金会, 变更日志和安全修复, Tomcat 文档, 2009. 可在 http://tomcat.apache.org/tomcat-6.0-doc/index.html 查阅.

- [Tutorials 2008] Java 教程, Sun Microsystems, 2008.

- [Unicode 2003] Unicode 联盟, Unicode 标准, 4.0.0 版, 由 Unicode 标准 4.0 版定义, Addison-Wesley, 麻萨诸塞州雷丁, 2003.

- [Unicode 2007] Unicode 联盟, Unicode 标准, 5.1.0 版, 由 Unicode 标准 5.0 版定义, Addison-Wesley, 麻萨诸塞州雷丁, 2007, 经 Unicode 5.1.0 修订.

- [Unicode 2011] Unicode 联盟. Unicode 标准, 6.0.0 版, Unicode 联盟, 加利福尼亚州山景城, 2011.

- [Venners 1997] Bill Venners, 安全与类加载器架构, JavaWorld.com, 1997. 可在 http://www.javaworld.com/javaworld/jw-09-1997/jw-09-hood.html?page=1 查阅.

- [Venners 2003] Bill Venners, 失败与异常, 与 James Gosling 的对话, 第二部分, Artima.com, 2003. 可在 http://www.artima.com/intv/solid.html 查阅.

- [W3C 2008] Tim Bray, Jean Paoli, C. M. Sperberg-McQueen, Eve Maler 和 François Yergeau, 可扩展标记语言 (XML) 1.0, 第 5 版, W3C 推荐标准, 2008. 可在 http://www.w3.org/TR/REC-xml/#include-if-valid 查阅.

- [Ware 2008] Michael S. Ware, 编写安全 Java 代码: 启发式分类法与静态分析工具评估, 硕士论文, 詹姆斯麦迪逊大学, 弗吉尼亚州哈里森堡, 2008. 可在 http://mikeware.us/thesis/ 查阅.

- [Weber 2009] Chris Weber, 利用支持 Unicode 的软件, CanSecWest, 2009 年 3 月. 可在 http://www.lookout.net/wp-content/uploads/2009/03/chris_weber_exploiting-unicode-enabled-software-v15.pdf 查阅.

- [Wheeler 2003] David A. Wheeler, Linux 和 Unix 安全编程 HOWTO, 2003. 可在 http://www.dwheeler.com/secure-programs/Secure-Programs-HOWTO/index.html 查阅.

- [White 2003] Tom White, 使用动态代理类在 Java 中实现记忆化, 2003 年 8 月. 可在 http://onjava.com/pub/a/onjava/2003/08/20/memoization.html 查阅.

- [Zukowski 2004] John Zukowski, 创建自定义安全权限, Java 开发者连接技术提示, 2004 年 5 月 18 日.

## 索引

### A

- 访问控制规则, 5
- 可访问性
  - 对被重写或隐藏方法的可访问性, 218-220
  - 通过重构提高可访问性, 585-592
- 访问权限, 创建
  - 具有适当权限的文件, 478-481
- 参数, 方法, 验证, 210-213
- 算术运算, 避免按位与, 114-119
- 数组
  - 内容比较, 90-91
  - 填充, 509-511
- ASCII 子集, 用于文件和路径名, 46-48
- 断言
  - 具有副作用的表达式, 103-104
  - 用于方法参数正确性, 213-215
- 原子类, 17-18
- 原子性
  - 对链式方法调用的原子性, 323-328
  - 对共享变量复合操作的原子性, 309-317
  - 对独立原子方法组调用的原子性, 317-323
  - 读写 64 位值时, 328-330
- 身份验证, 626
- 自动装箱值, 确保预期类型, 97-99
- await() 方法, 401-404

### B

- 后台线程, 在类初始化中, 454-459
- BigDecimal 对象, 来自浮点字面量, 138-139
- BigInteger, 108-110, 154
- "十亿笑声"攻击, 7
- 二进制数据, 作为字符数据, 511-513
- 按位取反, 311
- 按位运算, 避免算术运算和, 114-119
- 阻塞操作
  - 外部进程和, 与输入输出流, 500-504
  - 锁保持和, 370-375
  - 执行阻塞操作的线程终止, 404-412
- 有界线程池, 相互依赖任务执行, 420-427
- 装箱原始类型, 比较值, 17-18
- 缓冲包装器, 496-500
- 缓冲区暴露, 493-496
- 字节码操纵, 285
- 字节码验证, 禁用, 617-618

### C

- 规范化, 3
  - 验证前, 36-41
- 能力, 泄露, 6-7
- 链式方法, 调用原子性, 323-328
- 字符
  - 按位操作, 511-513
  - 多字节, 60-61
  - 补充字符, 61-62
- 字符拆分, 在数据结构之间, 60-66
- 受检异常
  - 从 finally 块逃逸, 277-280
  - 忽略或抑制, 256-263
  - 未声明, 抛出, 280-285
- 类
  - 原子类, 17-18
  - 初始化中的后台线程, 454-459
  - 类比较 vs. 类名比较, 194-196
  - 定义 equals() 方法, 和 hashCode() 方法, 238-240





- 类（等），续
  - 已弃用，215–216
  - 演变，维护
  - 期间序列化，528–531
  - 可扩展性，152–159
  - 初始化周期，预防，75–79
  - 加载器，21
  - 非受信任代码加载后的受信任加载，579–582
  - 可变的
    - 针对...的防御性拷贝，180–185
    - 提供复制功能，175–180
  - 嵌套的，从内部暴露外部类成员，192–194
  - 可观察的，215–216
  - 使用反射提高...的可访问性，585–592
  - 清理，155–156
  - 敏感的，复制，189–192
  - 内部实例的序列化，549–551
  - 超类
    - 在其中声明的方法，226–229
    - 更改时保留子类依赖类，162–169
  - 与非受信任代码交互时，使用私有最终锁对象的同步，332–338

- 终止时清理，519–525

- 代码签名
  - 非特权操作的，604–606

- 迭代期间的集合修改，635–657

- compareTo() 方法，241–243

- 比较操作中的键不可变性，243–248

- 在同步上的比较操作的原子性，309–317

- 并发，11–18

- 与并发相关的拒绝服务，8–9

- 机密性，626

- 一致性，234–235

- 构造函数
  - 由...抛出的异常，190–207
  - 由...调用的可覆盖方法，220–222

- 复制功能
  - 针对可变类，175–180
  - 防御性的，180–185
  - 针对可变输入和内部组件的防御性，185–189
  - 针对敏感类，189–192

## D

- DCL00-J, 75–79
- DCL01-J, 79–81
- DCL02-J, 81–83
- 死锁，通过按相同顺序请求和释放锁来避免，355–363
- 防御性拷贝
  - 针对可变类，180–185
  - 针对可变输入、可变内部组件和可变输出，185–189
  - 反序列化期间的私有可变组件，551–552
- 流量突增期间的服务降级，417–420
- 拒绝服务
  - 与并发相关的，8–9
  - ...的前兆，9
  - 通过资源耗尽，7–8
- 非规格化数
  - 避免使用，123–128
  - 检测，125–126
  - 打印表示形式，126
- 子类中的已弃用方法，
- 应用部署，与远程监控相比，618–624
- 已弃用类，215–216
- 已弃用方法，215–216
- 空指针弃用，88–90
- 反序列化
  - 期间的私有可变组件防御性拷贝，551–552
  - 之前从特权上下文最小化特权，558–561
- 设备文件，469
- 目录文件，468–478
- 破坏性分解，2
- 除以零错误，119–121
- 除法操作中的除以零错误，119–121
- 双重检查锁定习惯用法，375–381

## E

- 空：无限循环，630–632
- 编码
  - I/O两侧兼容的，71–73
  - 之间字符串数据的无损转换，68–71
- 环境变量，信任其值，610–613
- ENV00-J, 604–606
- ENV01-J, 606–610
- ENV02-J, 610–613
- ENV03-J, 613–616
- ENV04-J, 617–618
- ENV05-J, 618–624
- 装箱原始值比较中的相等运算符，91–97
- equals() 方法，238–240
- 可相等对象，相等比较，229–231
- ERR00-J, 256–299
- ERR01-J, 9, 263–268
- ERR02-J, 268–270
- ERR03-J, 270–274
- ERR04-J, 275–277
- ERR06-J, 280–285
- ERR07-J, 285–289
- ERR09-J, 9, 290–296
- 错误，过滤，检测和日志记录，481–483
- 异常，256–299
  - 已检查异常，277–280
  - 抛出未声明的异常，280–285
  - 忽略已检查异常，256–263
  - 来自...的泄漏，264–265
  - NullPointerException，捕获，288–296
  - 日志记录期间预防，268–270
  - 再次抛出，265
  - 已清理，265–266
  - 由...暴露的敏感信息，263–268
  - 已检查异常的抑制，256–263
  - 由构造函数抛出，190–207
  - 包装，265
- 异常工厂，18
- EXP00-J, 86–88
- EXP01-J, 88–90
- EXP02-J, 90–91
- EXP03-J, 91–97
- EXP04-J, 97–99
- EXP05-J, 100–103
- EXP06-J, 103–104
- 显式锁定，18
- 表达式，85–104
- 与不可变性的可扩展性限制，309–310
- 扩展到受信任子类，152–159
- 外部化对象，防止...被覆盖，566–567

## F

- 文件名，ASCII子集，46–48
- 文件
  - 具有适当访问权限的创建，478–481
  - 设备，469
  - 错误，检测和处理，481–483
  - 链接，469
  - 共享访问，470
  - 在共享目录中，468–478
  - 临时，在终止前移除，483–487
- 数据过滤，4ff
- 终结器攻击，200–203
- 终结器，248–254
- finally 块
  - 从...中移除，275–277
  - 从...中逃逸的已检查异常，277–280
- FIO00-J, 9, 468–478
- FIO01-J, 478–481
- FIO02-J, 481–483
- FIO03-J, 8, 483–487
- FIO04-J, 487–493
- FIO05-J, 493–496
- FIO06-J, 496–500
- FIO07-J, 8, 500–504
- FIO08-J, 504–507
- FIO09-J, 507–509
- FIO10-J, 509–511
- FIO11-J, 511–513
- FIO12-J, 513–516
- FIO13-J, 516–519
- FIO14-J, 8, 519–525
- 浮点输入中的特殊值，134–136
- 浮点字面量的 BigDecimal 对象，138–139
- 浮点数
  - 转换为整数，142, 146–149
  - 精度，122–125
  - 用于计算一致性的 strictfp 修饰符，128–132
- 浮点值，130–131
- 作为循环计数器的浮点变量，136–138
- 排除用户输入的格式字符串，48–50
- 增强的 for 语句，81–83

## G

- 原始泛型类型，169–175
- getClass() 方法，343–347
- getPermissions() 方法，597–598

## H

- 敏感数据的硬编码，635–638
- hashCode() 方法，228–240
- 堆内存，11
- 堆空间耗尽，647–653
- 隐藏方法，可访问性，218–220

## I

- 公共标识符的重用，79–81
- IDS00-J, 9, 24–34
- IDS01-J, 34–36
- IDS02-J, 36–41
- IDS03-J, 41–43
- IDS04-J, 8, 43–45
- IDS05-J, 46–48
- IDS06-J, 48–50
- IDS07-J, 50–54
- IDS08-J, 9, 54–59
- IDS09-J, 59–60
- IDS10-J, 60–66
- IDS11-J, 66–68
- IDS12-J, 68–71
- IDS13-J, 71–73
- 不可变对象，确保可见性，306–309
- 由线程定义的不可变不变式，553–558
- 空无限循环，630–632
- 初始化
  - 中的后台线程，454–459
  - 懒加载，375–376
  - 部分，199
- 初始化周期，预防，75–79
- 注入攻击，2–4, 21
- 内部类，恶意代码的序列化，549–551
- 共享静态数据的实例化锁，323–354
- 单例对象的多个实例化，657–668
- 整数缩小转换，141–142
- 整数溢出的检测或预防，106–114
- 溢出到255范围的整数溢出，507–509
- 整数类型，无符号数据范围，121–122
- 完整性保护，626
- 提交到线程池的任务的可中断性，427–430
- 不变式
  - 实现定义的，序列化形式，553–558
  - 到受信任子类，与...的可扩展性限制，152–159
- 迭代，与底层集合修改相比，635–657

## K

- 比较操作中键的不可变性，243–248
- 关键字，volatile，14–15, 14f, 15f

## L

- 懒加载，375–376
- LCK00-J, 8, 332–338
- LCK01-J, 8
- LCK02-J, 343–347
- LCK03-J, 347–348
- LCK04-J, 348–350
- LCK05-J, 351–352
- LCK06-J, 352–354
- LCK07-J, 9, 355–365
- LCK08-J, 9, 365–370
- LCK09-J, 9, 370–375
- LCK10-J, 375–381
- LCK11-J, 9, 381–386
- 泄漏
  - 由特权块跨越信任边界，570–573
  - 功能，6–7
  - 来自异常，264–265
  - 内存，638–647
  - 敏感数据的，4–6
  - 序列化期间，563–565
- 最小权限原则，18–19
- 里氏替换原则
- 小端数据，读写方法，513–516
- 局部性敏感，59–60
- 锁定
  - 主动持有，在异常条件下释放，365–370
  - 阻塞操作和，370–375
  - 客户端，与非承诺类，381–386
  - 死锁避免，通过按相同顺序请求和释放锁，355–365
  - 双重检查锁定，378–381
  - 显式，168
  - 互斥锁，保护共享静态数据，352–354
  - 在与非受信任代码交互的类的同步中，323–338
  - 高级并发对象上的同步，347–348
- 日志记录
  - 期间预防异常，268–270
  - 信任边界外的敏感信息，516–519
  - 未清理的用户输入，41–43
- 逻辑非，310
- 空无限循环，360–362
- 作为边界检查变量的循环计数器，138
- 循环变量，81–83

## M

- 内存
  - 并发，可见性和，11–18
  - 泄漏，638–647
- 方法
  - 可靠性，218–220
  - 对...的一组调用的原子性，317–323
  - await()，在循环内，401–404
  - 链式，调用的原子性，323–328
  - compareTo()，241–243
  - 在超接口的超类中声明的隐藏方法，226–229
  - 已弃用，215–216
  - duplicate()，493–496
  - equals() 和 hashCode()，238–240
  - 可扩展性，152–159
  - 失败，在...之后恢复先前对象状态，270–274
  - 隐藏，218–220
  - 忽略由...返回的值，86–88
  - 内在的，原子值捕获，504–507
  - 本地方法，在...周围定义包装器，599–601
  - 过时的，215–216
  - 可覆盖的
    - 构造函数调用，220–222
    - 调用
      - 在线程中，223–225
      - 在 runMethod() 中，562–563
    - 已覆盖，218–220
    - 读写小端数据，513–516
    - 使用反射提高...的可访问性，585–592
    - 序列化，作为私有或最终，217–218
    - ...的序列化代理签名，531–534
    - ThreadGroup 方法的调用，390–394
    - 线程安全，442–445
    - 参数验证，210–213
    - wait()，213–215
    - wait()，在循环内，401–404
    - wrap()，493–499
    - 包装器，可访问的，私有数据成员和，159–162
  - MET00-J, 210–213
  - MET01-J, 213–215
  - MET02-J, 215–216
  - MET03-J, 217–218
  - MET04-J, 220–220
  - MET05-J, 220–222
  - MET06-J, 223–225
  - MET07-J, 226–229
  - MET08-J, 229–238
  - MET09-J, 238–240
  - MET10-J, 241–243
  - MET11-J, 243–248
  - MET12-J, 8, 248–254
- 修饰符，strictfp，用于浮点计算一致性，128–132
- 模运算中的除以零预防，119–121
- MSC00-J, 626–630
- MSC01-J, 630–632
- MSC02-J, 632–634
- MSC03-J, 635–638
- MSC04-J, 638–647
- MSC05-J, 8, 647–653
- MSC06-J, 653–657
- MSC07-J, 657–668
- MSC08-J, 668–670
- 可变类，60–61
  - 针对...的防御性拷贝，180–185
  - 提供复制功能，175–180

## N

- 名称
  - 类，不比较类名的类比较，194–196
  - 文件，ASCII子集，46–48
  - 路径
    - ASCII子集，46–48
    - 在验证前的规范化，36–41
- NaN，与...比较的预防，132–134
- 整数缩小转换，141–142
- 取反
  - 按位，311
  - 逻辑，310
- 嵌套类，从内部暴露外部类的敏感成员，192–194
- 非最终变量，公共静态，197–199
- 非泛型原始类型，169–175
- 规范化，3
  - 在验证前，34–36
- 非数字，与...比较的预防，132–134
- 空对象模式，291–292




NullPointerException, 捕获, 288-296
空指针, 解引用, 88-90
数字
非规格化的, 125-128
避免使用, 125-128
检测, 125-126
浮点数, 122-126
浮点数的表示, 122
转换为整数, 142, 146-149
精度, 122-125
用于计算一致性的 strictfp 修饰符, 128-132
数值数据丢失及向窄类型转换, 140-141
NUM00-J. 106-114
NUM01-J. 114-119
NUM02-J. 9, 119-121
NUM03-J. 121-122
NUM04-J. 122-125
NUM05-J. 125-128
NUM06-J. 128-132
NUM07-J. 132-134
NUM08-J. 134-136
NUM09-J. 136-138
NUM10-J. 138-139
NUM11-J. 139-141
NUM12-J. 141-146
NUM13-J. 146-149

单例, 多次实例化, 657-668
重用对象的同步, 339-342
共享对不可变对象引用的可见性, 306-309
OBJ03-J. 152-159
OBJ04-J. 159-162
OBJ05-J. 162-169
OBJ03-J. 169-175
OBJ04-J. 175-180
OBJ05-J. 180-185
OBJ06-J. 185-189
OBJ07-J. 189-192
OBJ08-J. 192-194
OBJ09-J. 194-196
OBJ10-J. 196-199
OBJ11-J. 199-207
过时, 215-216
已过时的方法, 215-216
整数溢出, 检测或预防, 106-114
可覆盖方法的构造函数调用, 220-222 调用, 222-225
toRepr() 方法, 233-225
fromRepr(Object) 方法, 562-563
已覆盖方法的可访问性, 218-220

最小权限原则, 18-19
隐私保护, 626
私有数据成员, 159-162
反序列化前的权限最小化, 558-561 最小权限原则, 18-19 分离, 2
公共标识符的重用, 79-81
公共静态最终可变变量, 197-199

### R

强随机数生成, 632-634
原始类型, 泛型与参数化类型的混合, 169-175
readObject() 用于数组填充, 509-511
readObject() 方法, 从中调用可覆盖方法, 562-563
引用返回, 为可变类进行防御性拷贝, 180-185
反射, 585-592
正则表达式, 传递给正则表达式的非受信数据的清理, 54-59
远程监控与部署, 618-624
资源关闭, 487-493
资源耗尽, 在拒绝服务攻击中, 7-8
RuntimeException 的抛出, 285-288
Runtime.exec() 方法, 50-54

### S

清理, 3
类的清理, 155-156
异常的清理, 265-266
跨越信任边界传递的非受信数据的清理, 24-34
传递给正则表达式的非受信数据的清理, 54-59
SEC00-J. 570-572
SEC01-J. 574-576
SEC02-J. 577-578
SEC03-J. 578-582
SEC04-J. 582-585
SEC05-J. 585-592
SEC06-J. 592-597
SEC07-J. 597-598
SEC08-J. 599-601
安全检查
保护敏感操作
与, 582-585
非受信源和,
577-578
安全管理器, 19-21, 154-155
绕过序列化, 546-549
序列化
序列化的拷贝, 189-192
敏感数据
硬编码, 635-638
泄露, 4-6
记录, 跨越信任边界之外,
516-519
未加密数据的序列化,
541-546
信号, 在泄露之前,
跨越信任边界的转义,
边界, 534-541
敏感信息, 通过暴露,
通过异常, 263-268
序列化, 10-11
绕过安全管理器,
546-549
类演变过程中的兼容性,
演变, 528-531
私有
可变组件在
反序列化, 551-552
实现定义的
不变量, 553-558
内部类实例的
549-551
内存, 558-560
期间, 563-565
适当的签名, 531-534
未加密敏感数据的,
541-546
SER00-J. 528-531
SER01-J. 531-534
SER02-J. 534-541
SER03-J. 541-546
SER04-J. 546-549
SER05-J. 549-551
SER06-J. 551-552
SER07-J. 553-558
SER08-J. 558-561
SER09-J. 562-563
SER10-J. 8, 565-567
SER11-J. 566-567
共享目录, 468-478
共享文件访问, 470

共享内存, 11
共享变量, 复合
操作的原子性,
309-317
带有副作用的表达式, 在
断言中, 103-104
签名验证, 来自
URLClassLoader 和 java.util.jar, 592-594
单链表对象
不可变性, 657-668
Socket 与 SSLSocket, 用于安全
数据交换, 626-630
SQL 注入, 25-27
SSLSocket 与 Socket, 用于
安全数据交换, 626-630
静态字段, 访问的同步
访问, 531-532
公共静态初始化,
197-199
strictfp 修饰符, 用于浮点
计算一致性,
128-132
浮点值的字符串表示,
值, 139-141
子类
构造函数,
依赖关系的保留,
162-169
与可扩展性限制
不变量对受信任的,
152-159
超类
构造函数,
中声明的方法, 226-229
保留子类依赖关系
更改时, 162-169
补充字符, 61-62
对称性, 230-231
同步, 16-17
对静态字段访问的同步,
由非受信代码, 531-532
与可变对象交互的类的同步,
可变对象, 私有
锁对象, 332-338
对由
getClass() 方法,
343-347
对集合视图进行同步, 348-350
对高级并发对象的内置锁进行同步,
并发对象,
347-348
对重用对象的同步, 339-342

### T

特权块中的受污染变量,
块, 574-576
临时文件, 在终止前删除,
终止, 483-487
终止
在 519-525
终止时的清理, 525
临时文件删除, 的,
483-487
通过 Thread.stop() 方法终止线程,
方法, 412-415
由非受信代码, 296-299
THI00-J. 388-390
THI01-J. 390-394
THI02-J. 394-401
THI03-J. 401-404
THI04-J. 9, 404-412
THI05-J. 412-415
this 引用, 在对象构造中的逸出,
构造, 445-454
线程
构造, 445-454
ThreadGroup 方法, 390-394
ThreadLocal 变量, 435-439
线程池
有界, 相互依赖任务的执行
在其中, 426-427
用于在流量突增时优雅降级服务
在流量突增中, 417-420
提交到线程池的任务的可中断性,
到其中, 427-430
线程池中任务的静默失败,
430-434
ThreadLocal 变量
ThreadLocal, 在其中, 435-439
移除方法在其中, 435-439
Thread.stop() 方法, 388-390
线程安全对象, 442-445
Thread.stop() 方法, 412-415
TPS0-J. 8, 417-420
TPS1-J. 8, 420-427
TPS2-J. 9, 427-430
TPS3-J. 430-434
TPS4-J. 435-439
流量突增, 用于优雅降级服务的线程池
优雅降级服务
用于, 417-420
传递性, 232-233
信任, 2
信任边界
跨越信任边界的敏感数据泄露,
由特权块,
570-573
跨越信任边界之外的敏感信息记录,
外部, 516-519

非受信数据的清理
跨越信任边界传递, 24-34
在发送前对敏感对象进行签名和密封,
对象在跨越信任边界发送前,
534-541
TSML00-J. 442-443
TSML01-J. 445-454
TSML02-J. 9, 454-459
TSML03-J. 499-506
两个参数的
方法, 90-91

### U

无符号数据, 整数类型及
范围, 121-122
非受信代码
在非受信代码加载后加载受信任类,
加载, 570-582
由非受信代码终止, 296-299
URLClassLoader, 592-597

### V

验证
验证前的规范化, 36-41
定义, 3
非字符代码点的清理
在验证前, 66-68
方法参数的验证,
210-213
用于验证的断言, 213-215
验证前的规范化, 34-36

值
自动装箱, 确保预期类型,
类型, 97-99
64 位, 读写时的原子性,
写入, 328-330
装箱原始类型的比较,
91-97
浮点输入中的异常值,
输入, 134-136
浮点值的字符串表示,
表示, 139-141
方法返回的值, 忽略,
86-88

变量
表达式中多次写入同一变量,
变量, 100-103
循环计数器中的浮点数,
136-138
公共静态非最终变量, 197-199
共享变量的复合操作,
原子性, 309-317
共享原始类型, 确保可见性,
可见性, 302-306
特权块中的受污染变量,
574-576
线程池中的线程封闭,
线程池, 435-439
信任环境变量的值,
610-613
字节码验证, 禁用,
617-618

可见性, 11-18
对不可变对象共享引用的可见性,
对象, 306-309
访问共享原始类型变量时的可见性,
变量, 302-306
VNA00-J. 302-306
VNA01-J. 306-307
VNA02-J. 317-317
VNA03-J. 317-322
VNA04-J. 323-328
Volatile, 14-15, 14f, 15f

### W

wait() 方法, 401-404
可访问的包装器方法,
159-162
包装器
围绕本地方法定义包装器,
方法, 599-601
write() 方法, 用于整数输出
超出 0-255 范围,
507-509

### X

XML 外部实体攻击, 31-34
XML 注入, 28-31

### Z

零, 除以零, 119-121
"Zip 炸弹", 7
ZipInputStream, 43-45

此页故意留空

## 测试对 CERT® 安全编码标准的符合性

安全编码可能需要大量投资，尤其是在需要重构或以其他方式现代化现有软件系统时。不幸的是，由于软件消费者经常会对未经证实的说法持怀疑态度，因此很难将安全性和代码质量作为市场差异化因素来推广。

CERT® 工作人员可以通过提供对您的软件进行独立的符合性测试来提供帮助，测试标准为《CERT Oracle Java 安全编码标准》或《CERT C 安全编码标准》。通过符合性测试的软件将列在 https://www.securecoding.cert.org/registry 的符合系统注册表中。开发者有权使用 CERT 符合性测试徽章来推广相应的产品或服务。

![](img/b6259be037f5d5ecef45363bf3556257_735_0.png)

对 CERT 安全编码标准进行符合性测试，在日益关注已部署软件安全性的市场中提供了差异化优势。有关符合性测试的更多信息，请访问 CERT 网站的安全编码区域：

www.cert.org/secure-coding




## 软件工程SEI丛书

![](img/b6259be037f5d5ecef45363bf3556257_736_0.png)

- **CMMI精粹**
  Richard P. Lenz
  ISBN 0-321-46108-4

![](img/b6259be037f5d5ecef45363bf3556257_736_1.png)

- **CMMI SCAMPI精粹**
  ISBN 0-321-22876-6

![](img/b6259be037f5d5ecef45363bf3556257_736_2.png)

- **密集型软件系统中的技术债务管理**
  ISBN 0-321-11886-3

![](img/b6259be037f5d5ecef45363bf3556257_736_3.png)

- **CERT系统与网络安全实践指南**
  ISBN 0-321-37723-X

![](img/b6259be037f5d5ecef45363bf3556257_736_4.png)

- **软件安全工程：项目经理指南**
  ISBN 0-321-50917-X

![](img/b6259be037f5d5ecef45363bf3556257_736_5.png)

- **软件架构实践（第2版）**
  ISBN 0-321-15495-9

![](img/b6259be037f5d5ecef45363bf3556257_736_6.png)

- **CMMI评估**
  Mark C. Paulk
  ISBN 0-321-17935-8

![](img/b6259be037f5d5ecef45363bf3556257_736_7.png)

- **CMMI精粹**
  ISBN 0-321-27967-0

![](img/b6259be037f5d5ecef45363bf3556257_736_8.png)

- **软件架构文档化：视图及其扩展**
  ISBN 0-201-70372-6

![](img/b6259be037f5d5ecef45363bf3556257_736_9.png)

- **软件架构评估：方法与案例研究**
  ISBN 0-201-70482-X

![](img/b6259be037f5d5ecef45363bf3556257_736_10.png)

- **软件产品线：实践与模式**
  ISBN 0-201-70332-7

![](img/b6259be037f5d5ecef45363bf3556257_736_11.png)

- **人员能力成熟度模型（P-CMM）：改善劳动力指南**
  ISBN 0-201-60445-0

![](img/b6259be037f5d5ecef45363bf3556257_736_12.png)

- **软件过程度量**
  William A. Florac, Anita D. Carleton
  ISBN 0-201-60444-2

![](img/b6259be037f5d5ecef45363bf3556257_736_13.png)

- **CMMI生存指南：恰到好处的过程改进**
  ISBN 0-321-42277-5

![](img/b6259be037f5d5ecef45363bf3556257_736_14.png)

- **软件架构实践（第2版）**
  ISBN 0-201-52577-1

![](img/b6259be037f5d5ecef45363bf3556257_736_15.png)

- **风险管理：软件系统开发方法**
  Elaine M. Hall
  ISBN 0-201-25592-8

![](img/b6259be037f5d5ecef45363bf3556257_736_16.png)

- **采购CMMI（CMMI-ACQ）**
  ISBN 0-321-47717-0

![](img/b6259be037f5d5ecef45363bf3556257_736_17.png)

- **人员管理：生产力与满意度**
  ISBN 0-201-54597-7

![](img/b6259be037f5d5ecef45363bf3556257_736_18.png)

- **团队软件过程导论**
  Watts S. Humphrey
  ISBN 0-201-54809-7

![](img/b6259be037f5d5ecef45363bf3556257_736_19.png)

- **PSP：软件工程师自我改进过程**
  Watts S. Humphrey
  ISBN 0-321-30549-3

![](img/b6259be037f5d5ecef45363bf3556257_736_20.png)

- **软件过程管理**
  Watts S. Humphrey
  ISBN 0-201-18095-2

![](img/b6259be037f5d5ecef45363bf3556257_736_21.png)

- **软件工程纪律**
  Watts S. Humphrey
  ISBN 0-201-54610-8

![](img/b6259be037f5d5ecef45363bf3556257_736_22.png)

- **团队软件过程导论**
  Watts S. Humphrey
  ISBN 0-201-47719-X

![](img/b6259be037f5d5ecef45363bf3556257_736_23.png)

- **TSP：领导开发团队**
  Watts S. Humphrey
  ISBN 0-321-34962-8

![](img/b6259be037f5d5ecef45363bf3556257_736_24.png)

- **软件致胜**
  Karl E. Wiegers
  ISBN 0-201-77639-1

![](img/b6259be037f5d5ecef45363bf3556257_736_25.png)

- **TSP：辅导开发团队**
  Watts S. Humphrey
  ISBN 0-201-73113-4

![](img/b6259be037f5d5ecef45363bf3556257_736_26.png)

- **CMMI实践**
  Paul McMahon
  ISBN 0-201-61626-2

![](img/b6259be037f5d5ecef45363bf3556257_736_27.png)

- **软件采购管理**
  Richard E. Fairley
  ISBN 0-201-70454-4

![](img/b6259be037f5d5ecef45363bf3556257_736_28.png)

- **密集型软件系统架构：实践者指南**
  ISBN 0-201-73409-5

![](img/b6259be037f5d5ecef45363bf3556257_736_29.png)

- **洁净室软件工程**
  ISBN 0-201-85480-5

![](img/b6259be037f5d5ecef45363bf3556257_736_30.png)

- **遗留系统现代化：软件技术、工程流程与业务实践**
  ISBN 0-321-11884-7

![](img/b6259be037f5d5ecef45363bf3556257_736_31.png)

- **C和C++安全编程**
  Robert C. Seacord
  ISBN 0-321-33572-4

![](img/b6259be037f5d5ecef45363bf3556257_736_32.png)

- **CMMI与六西格玛：携手推进过程改进**
  ISBN 0-321-51606-7

![](img/b6259be037f5d5ecef45363bf3556257_736_33.png)

- **密集型软件系统估算：实践者指南**
  Richard D. Stutzke
  ISBN 0-201-70312-2

![](img/b6259be037f5d5ecef45363bf3556257_736_34.png)

- **构建商业软件组件**
  ISBN 0-201-70064-6

![](img/b6259be037f5d5ecef45363bf3556257_736_35.png)

- **软件架构实践**
  ISBN 0-201-17782-X

