

## TIBCO® 架构基础

![](img/a5bd06048ef97205a9f6cf516fba3841_0_0.png)

Paul C. Brown

由互联网档案馆于2022年数字化，由Kahle/Austin Foundation资助

## 关于《TIBCO® Architecture Fundamentals》的赞誉

> "TIBCO® Architecture Fundamentals 是任何参与分布式系统架构与设计、系统集成问题或基于服务的应用设计的人士的必读书籍。特别是，负责基于TIBCO的系统架构的解决方案架构师应该考虑阅读本书及其计划中的后续著作。"
>
> "当今TIBCO的产品组合实在太过广泛，无人能够持续详细了解其中包含的内容以及产品组合中哪些元素最适合特定的业务场景。Paul Brown在本书中提供了所需的宏观视野，帮助经验丰富的解决方案架构师和该领域的新人在TIBCO当今提供的众多技术选项中找到方向。"
>
> —Bert Hooyman, MphasiS（惠普公司）欧洲首席架构师

> "在之前的著作中，Dr. Brown 在通用环境下阐述了‘总体架构概念’。在本书中，他将其具体应用于TIBCO产品线。这将是任何使用这些工具开发解决方案的人的宝贵资源。"
>
> —Glenn Smith, Appian首席顾问

> "这份材料完全符合当今企业所需，可为所有架构团队及其交互的项目团队提供统一基准，概述期望内容以及各方角色。此外，它还及时概述了最新的TIBCO产品套件，我迫不及待想看看这方面的后续内容（侧重于BusinessEvents和BPM的材料）。"
>
> "本书详细探讨了为业务问题创建集成架构的过程。Paul试图用文字捕捉多年的项目经验，这将有助于正在熟悉建立企业架构标准的团队，也可作为当前履行此职能人员的复习材料。"
>
> "我希望我团队的所有人都阅读此书，以确保我们都在参与全球项目的架构团队所需交付成果以及TIBCO工具在实现这些解决方案中所起的作用方面保持一致。"
>
> —Joseph G. Meyer, 花旗集团架构服务与研发总监

> "Brown呈现高度复杂架构问题的方法，是迄今我遇到的最佳方法。虽然各个单独领域在其他文本中已有详细介绍，但这是我读过的唯一一本将架构问题的各个方面列出并以易读、舒适的风格描述的出版物。"
>
> —James G. Keegan Jr., Intrepico, Inc.总裁

> "我由衷推荐这本书。广度与深度的结合在技术书籍中并不常见。"
>
> —Lloyd Fischer, WellCare Health Plans高级软件架构师

## TIBCO® Architecture Fundamentals

## TIBCO® Architecture Fundamentals

Paul C. Brown

Addison-Wesley
新泽西州上鞍河 • 波士顿 • 印第安纳波利斯 • 旧金山
纽约 • 多伦多 • 蒙特利尔 • 伦敦 • 慕尼黑 • 巴黎 • 马德里
开普敦 • 悉尼 • 东京 • 新加坡 • 墨西哥城

制造商和销售商用于区分其产品的许多名称均被声明为商标。当这些名称出现在本书中，且出版商知晓商标主张时，这些名称已以首字母大写或全大写形式印刷。

TIBCO, ActiveMatrix, TIBCO Adapter, TIBCO Adapter for .NET, Information Bus, The Power of Now, TIBCO BusinessWorks™ Adapter for Database, TIBCO ActiveMatrix® Adapter for Files (Unix/Win), TIBCO ActiveMatrix™ Adapter for IBM I, TIBCO ActiveMatrix™ Adapter for Kenan BP, TIBCO ActiveMatrix™ Adapter for Lotus Notes, TIBCO ActiveMatrix™ Adapter for PeopleSoft, TIBCO ActiveMatrix™ Adapter for SAP, TIBCO ActiveMatrix™ Adapter for Siebel, TIBCO ActiveMatrix™ Adapter for TIBCO Fulfillment Processing™, TIBCO Administrator, TIBCO ActiveMatrix™ Binding Type for Adapter, TIBCO ActiveMatrix™ Binding Type for EJB, TIBCO ActiveMatrix™ BPM, TIBCO ActiveMatrix BusinessWorks™, TIBCO ActiveMatrix BusinessWorks™ BPEL Extension Pack, TIBCO ActiveMatrix BusinessWorks™ Service Engine, TIBCO ActiveMatrix BusinessWorks™ for .NET, TIBCO ActiveMatrix™ Lifecycle Governance Framework, TIBCO ActiveMatrix™ Service Bus, TIBCO ActiveMatrix™ Service Grid, TIBCO® Adapter for CICS, TIBCO Adapter for Clarify, TIBCO® Adapter for COM, TIBCO® Adapter for CORBA, TIBCO® Adapter for EJB, TIBCO® Adapter for Files I5/OS, TIBCO® Adapter for Files, TIBCO® Adapter for FTP, TIBCO® Adapter for HL7, TIBCO® Adapter for IBM MQSeries, TIBCO® Adapter for JD Edwards, TIBCO® Adapter for JMS, TIBCO® Adapter for MQSeries, TIBCO® Adapter for PeopleSoft, TIBCO® Adapter for SAP, TIBCO® Adapter for Siebel, TIBCO® Adapter for SWIFT, TIBCO® Adapter for Tuxedo, TIBCO Business Studio™, TIBCO BusinessConnect™, TIBCO BusinessEvents™, TIBCO BusinessEvents® Data Modeling, TIBCO BusinessEvents® Decision Manager, TIBCO BusinessEvents® Event Retention Services, TIBCO BusinessEvents® Standard Edition, TIBCO BusinessWorks™ Views, TIBCO BusinessWorks™ Transaction Manager™, TIBCO BusinessWorks™ SmartMapper, TIBCO BusinessWorks™ XA Transaction Manager, TIBCO Collaborative Information Manager™, TIBCO Enterprise Message Service™, TIBCO Enterprise Message Service™ Administration Toolkit, TIBCO Enterprise Message Service™ for z/OS, TIBCO EMS Client for AS/400, TIBCO EMS Client for i5/OS, TIBCO EMS Client for IBM I, TIBCO EMS Client for z/OS, TIBCO® EMS Client for z/OS (CICS), TIBCO EMS Client for z/OS (MVS), TIBCO® EMS Transport Channel for WCE, TIBCO® General Interface, TIBCO iProcess™ Business Suite, TIBCO Spotfire® and trademarks or trademarks of TIBCO Software Inc. and/or its affiliates in the United States and/or other countries.

作者和出版商在编写本书时已尽力，但不做任何明示或暗示的任何种类的担保，也不对任何错误或遗漏承担责任。对于与此处包含的信息或程序有关或由此产生的附带或后果性损害，不承担任何责任。

出版商对本批量采购或特殊销售的图书提供优惠折扣，可能包括电子版和/或针对您的业务、培训目标、市场重点和品牌需求定制的封面和内容。如需更多信息，请联系：

美国企业和政府销售部
(800) 382-3419
corporatesales@pearsonedgroup.com

如需美国境外销售，请联系：
国际销售部
international@pearson.com

访问我们的网站：informit.com/aw

美国国会图书馆图书在版编目数据

Brown, Paul C.
Business process management fundamentals / Paul C. Brown.
p. cm.
包含参考文献和索引。
ISBN-13: 978-0-321-77267-6 (pbk. : alk. paper) 1. 面向服务架构（计算机科学）2. 商业—数据处理。I. 书名。
TK5105.2.B876 2011
005—dc22
2011006244

版权所有 © 2011 Pearson Education, Inc.
版权所有。印刷于美国。本出版物受版权保护，在未获得出版商事先许可的情况下，不得以任何形式（电子、机械、影印、录制或其他）进行禁止的复制、存储在检索系统中或传输。如需了解许可信息，请写信至：
Pearson Education, Inc.
版权与合同部
501 Boylston Street, Suite 900
Boston, MA 02116
Fax: (617) 671-3447
ISBN-13: 978-0-321-77261-9
ISBN-10: 0-321-77261-X
本文在美国印第安纳州克劳福兹维尔的RR Donnelley公司印刷于再生纸上。
第一版，2011年5月

