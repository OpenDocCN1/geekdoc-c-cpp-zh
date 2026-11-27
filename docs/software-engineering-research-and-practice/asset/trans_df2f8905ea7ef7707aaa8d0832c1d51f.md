

或代表被建模应用程序上下文的主题。

## 3.2 人口统计构造器

人口统计信息的建模需要识别构成医院应用程序域的参与者，并定义其在健康领域中的角色和能力。为了对参与者进行建模，ArcheER指定了以下一组人口统计实体构造器，它们代表参与者在健康领域中的专业化。每种人口统计实体类型的定义如下：

- Agent: 表示与医疗保健应用程序通信的软件代理或任何设备。
- Person: 对应一种实体类型，表示被建模应用程序上下文中人员的通用描述。
- Group: 对现实世界中相互交互并被分组以表示在一起目的的部分进行建模。
- Organization: 表示健康应用程序域中所有公司的抽象。
- Role: 表示给定参与者所扮演角色的通用描述。
- Capability: 对参与者在医疗保健领域中扮演某个角色的资格进行建模。
- Party Identity: 指示参与者在医疗保健应用程序中的识别方式，并允许以多种方式识别参与者。
- Contact: 表示联系参与者的可能方式。
- Address: 指示参与者联系信息的格式。

## 3.3 医疗保健构造器

代表医疗保健信息的ArcheER建模构造器负责定义EHR的所有语义——因此，它们建模的信息代表了需要进行原型化的主要目标。对于临床护理信息的建模，ArcheER提出了以下实体类型：

- Admin Entry: 表示EHR建模中患者的所有行政信息。请注意，此实体类型涉及构成患者EHR的患者行政信息的建模要求，而不涉及健康领域服务提供商组织的行政方面。在这项工作中，对于健康服务组织的这些行政问题的建模，我们假设使用传统的ER构造器就足够了，因此，实际上，只有临床护理和人口统计信息是使用原型进行建模的。
- Observation: 表示与患者相关的任何事件或临床状态。

## 3.4 知识构造器

实体类型Knowledge解释与属性（也称为通用数据结构）相关的术语和约束。此实体允许在ArcheER模式中显示双层建模的第二级。此外，ArcheER添加了一种新的关系构造器，称为知识关系，以表达通用数据结构与实体类型Knowledge实例之间的关联。

ArcheER扩展了ER关系类型的定义，以实现原型化实体的通用结构属性与实体类型Knowledge之间直接关系的创建。我们的ArcheER提案考虑了以下关系基数：1:1、1:N和M:N。

实体类型Knowledge专门化为以下实体类型：自由文本、内部代码和术语，它们通过知识类型关系与通用数据结构直接相关。这些专业化对给定健康领域的知识进行建模——换句话说，它们代表了ArcheER双层建模的第二级。实体类型自由文本表示领域专家提供的自由文本信息，而实体类型内部代码表示健康词汇（例如，程序、账单表、疾病国际分类）的代码，用于EHR应用程序之间的信息交换。最后，实体类型术语表示旨在标准化、促进和传播健康知识的术语和概念。

## 3.5 数据输入构造器

用于定义属性的ArcheER建模构造器称为数据输入构造器，因为此类属性包含由通用数据结构表示的任何类型数据的条目。因此，通用数据结构被定义为ArcheER原型化实体的属性。对于这些数据结构的每个元素，必须指定数据类型。一个条目可以包含单个临床陈述（例如，关于当前疾病病史的简短描述），或者包含大量数据（例如，实验室测试的值列表、报告医院感染的表格数据、包含患者医院账单中所有程序、材料和药物的层次结构、完整的微生物学结果或精神科检查记录）。一个条目定义了ArcheER原型化实体属性的多种数据格式的语义。

为了对通用数据结构进行建模，ArcheER模型提供了以下类型的属性：ITEM_SINGLE：表示具有单个元素的数据结构；ITEM_LIST：表示数据项或值的列表，其中列表的每个元素可以有值或没有值，可以由名称引用，并可以有一个索引以指示其在列表中的位置。ITEM_TREE：对逻辑上表示为树的数据结构进行建模；以及ITEM_TABLE：定义具有行和列的数据结构，其中行表示元素的规范，列表示信息值。

## 3.6 ArcheER约束

一组旨在确保EHR唯一性的约束使用对象约束语言（OCL）[16]表示法指定。因此，人口统计实体与临床实体之间的关系以及患者的人口统计实体与行政实体之间的关系分别由两个约束限制：Context Clinical Care inv: Health->forAll (ocType=Role) 和 Context AdminEntry inv: Health->forAll (ocType=Role or OcType=Administrative)。因此，CareEntry和AdminEntry实体的每个实例仅通过参与者所扮演的角色与患者的人口统计信息相关联。使用角色概念对这些关系定义约束的好处在于，虽然健康领域的参与者被建模为通用实体，但其特定特征被表示为角色。这确保了人口统计信息唯一性的概念建模，因为给定参与者的新实例仅通过其所扮演的角色创建。

为了对参与者、角色和能力进行建模，我们提出了四个约束，旨在强制执行EHR的唯一性，并解释如下。约束Context Actor inv: Actor.allInstances->forAll (ar | self.actor <> ar.Actor implies self <> ar)指定参与者的唯一性约束，并强制执行ArcheER中参与者实体的每个实例都是唯一的。约束Context Actor inv: self.Actor.Role->notEmpty() implies self.Actor.Role->forAll (r1 | self.Role <> r1.Role implies self <> r1)表示每个参与者不允许拥有具有相同角色的两个实例，而Context Role inv: self.Actor.Role-> includes (self.Actor)保证为了创建给定角色的新实例，必须存在相应的参与者实例。此外，约束Context Capability inv: self.Role.Cap-> includes (self.Role)定义，对于实体Capability的每个实例，必须存在实体Role的相应实例。实体Address对实体Contact的每个实例的详细信息进行建模，因此，只有在存在实体Contact的相应实例时，实体Address的实例才能存在。这由约束Context Address inv: self.address-> includes (self.Contact)强制执行。

Administrative地址可能与人口统计信息（即实体Demographic的实例）以及临床概念（即实体ClinicalCare的实例）相关。对于与人口统计信息的关系，指定了一个约束以确保该关系始终通过实体Role的实例建立，而对于与临床护理实体的关系，必须存在实体AdminEntry。约束Context Administrative inv: demographic-> forAll (ocType=Role or ocType=AdminEntry)保证了这一点。

## 3.7 ArcheER CASE工具

ArcheERCASE是一种计算建模工具，用于基于ArcheER构建概念数据模式。它是一种图形设计软件，而不是面向技术的工具，因为使用此工具编制的数据模式和此工具的配置元数据都以XML格式存储。

![](img/c6b1bfa9df48bd78e0ae00d345623c12_250_0.png)

图 2. ArcheERCASE工具

ArcheERCASE的主要目标是为应用程序设计者提供计算机支持，以协助医疗保健应用程序的数据库建模活动。关于ArcheERCASE的详细信息，包括系统原型架构、ArcheERCASE数据字典和ArcheERCASE图形模块，可以在www.r2asistemas.com.br/ArcheER找到。图2描绘了该工具的图形环境及其图形表示法。

# 4 结果

## 4.1 实验设计

为了验证ArcheER，我们与两组不同的人类受试者进行了两次数据建模实验。在两次实验中，九名具有至少两年概念建模和数据库设计经验的巴西专业人士被要求构建两个概念模式来模拟一个问题域。该实验基于巴西北部一个紧急护理的医院场景。问题域的完整描述可在www.r2asistemas.com.br/archeER查阅。

本研究的目标不是确定HIS应用程序的最佳概念数据模型，而是更好地理解ArcheER与ER概念模型之间的一些重要差异。

