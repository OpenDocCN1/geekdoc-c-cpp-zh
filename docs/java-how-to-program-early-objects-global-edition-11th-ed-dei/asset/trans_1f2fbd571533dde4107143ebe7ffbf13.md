

Java SE 8 和 Java SE 9 的接口增强使得使用接口进行编程适用于几乎所有以前会使用抽象类的场景。

## 自测练习

- 10.1 在以下每个语句中填空：
- a) 如果一个类包含至少一个抽象方法，则它是一个 ______ 类。
- b) 可以从中实例化对象的类称为 ______ 类。
- c) ______ 涉及使用超类变量来调用超类和子类对象上的方法，使你能够“以一般方式进行编程”。
- d) 不是接口方法且不提供实现的方法必须使用关键字 ______ 声明。
- e) 将超类变量中存储的引用转换为子类类型称为 ______。

- 10.2 判断以下每个陈述是真是假。如果为假，请解释原因。
- a) 抽象类中的所有方法都必须声明为抽象方法。
- b) 通过子类变量调用仅子类方法是不允许的。
- c) 如果超类声明了一个抽象方法，子类必须实现该方法。
- d) 实现接口的类的对象可以被视为该接口类型的对象。

- 10.3 (Java SE 8 和 Java SE 9 接口) 在以下每个语句中填空：
- a) 在 Java SE 8 中，接口可以声明 ______ ——即带有具体实现的公共方法，指定如何执行操作。
- b) 从 Java SE 8 开始，接口可以包含 ______ 辅助方法。
- c) 从 Java SE 8 开始，任何仅包含一个方法的接口都称为 ______。
- d) 从 Java SE 9 开始，任何接口都可以包含 ______ 实例方法和静态方法。

## 自测练习答案

10.1 a) abstract。b) concrete。c) Polymorphism。d) abstract。e) downcasting。

10.2 a) False。抽象类可以包含带有实现的方法和抽象方法。b) False。使用超类变量尝试调用仅子类方法是不允许的。c) False。只有具体子类必须实现该方法。d) True。

10.3 a) default methods。b) static。c) functional interface。d) private。

## 练习

10.4 多态的一个例子是重载。讨论重载如何允许你编写名称相同但实现不同功能的通用方法。

10.5 解释如何创建一个名为 encoder/decoder 的抽象类，作为 jpeg 和 mpeg 等特定编码器类的超类。列出一些方法。

10.6 举出多态可能的不当使用示例。

10.7 讨论将超类和子类引用分配给超类和子类类型变量的三种正确方式。

10.8 比较抽象类和接口的异同。为什么要使用抽象类？为什么要使用接口？

10.9 (Java SE 8 接口) 解释默认方法如何使你能够向现有接口添加新方法，而不会破坏实现原始接口的类。

10.10 (Java SE 8 接口) 什么是函数式接口？

10.11 (Java SE 8 接口) 能够向接口添加静态方法有什么用处？

10.12 (Java SE 9 接口) 能够向接口添加私有方法有什么用处？

10.13 (工资系统修改) 修改 Figs. 10.4–10.9 中的工资系统，在类 Employee 中包含私有实例变量 birthDate。使用 Fig. 8.7 中的类 Date 表示员工的生日。为类 Date 添加 get 方法。假设每月处理一次工资。创建一个 Employee 变量数组来存储对各种员工对象的引用。在循环中，为每个 Employee 计算工资（多态地），如果当前月是 Employee 生日所在的月份，则向该人工资金额添加 $100.00 奖金。

10.14 (项目：形状层次结构) 实现 Fig. 9.3 中显示的 Shape 层次结构。每个 TwoDimensionalShape 应包含方法 getArea 以计算二维形状的面积。每个 ThreeDimensionalShape 应具有方法 getArea 和 getVolume，分别计算三维形状的表面积和体积。创建一个程序，使用指向层次结构中每个具体类对象的 Shape 引用数组。程序应打印每个数组元素所引用对象的文本描述。另外，在处理数组中所有形状的循环中，确定每个形状是 TwoDimensionalShape 还是 ThreeDimensionalShape。如果是 TwoDimensionalShape，则显示其面积。如果是 ThreeDimensionalShape，则显示其面积和体积。

10.15 (工资系统修改) 修改 Figs. 10.4–10.9 中的工资系统，添加一个额外的 Employee 子类 PieceWorker，表示按生产的商品数量计酬的员工。类 PieceWorker 应包含私有实例变量 wage（用于存储员工每件的工资）和 pieces（用于存储生产的件数）。为类 PieceWorker 提供方法 earnings 的具体实现，通过将生产的件数乘以每件工资来计算员工的收入。创建一个 Employee 变量数组来存储新 Employee 层次结构中每个具体类对象的引用。对于每个 Employee，显示其 String 表示形式和收入。

10.16 (应付账款系统修改) 在本练习中，我们修改 Figs. 10.11–10.14 中的应付账款应用程序，以包含 Figs. 10.4–10.9 中工资应用程序的完整功能。该应用程序仍应处理两个 Invoice 对象，但现在应处理四个 Employee 子类中每个类的一个对象。如果当前正在处理的对象是 BasePlusCommissionEmployee，则应用程序应将 BasePlusCommissionEmployee 的基本工资提高 10%。最后，应用程序应输出每个对象的付款金额。完成以下步骤以创建新应用程序：
- a) 修改类 HourlyEmployee (Fig. 10.6) 和 CommissionEmployee (Fig. 10.7)，将它们放在 Payable 层次结构中，作为实现 Payable 的 Employee 版本 (Fig. 10.13) 的子类。[提示：在每个子类中将方法 earnings 的名称更改为 getPaymentAmount，以便该类满足与接口 Payable 的预期契约。]
- b) 修改类 BasePlusCommissionEmployee (Fig. 10.8)，使其扩展部分 (a) 中创建的类 CommissionEmployee 版本。
- c) 修改 PayableInterfaceTest (Fig. 10.14) 以多态地处理两个 Invoices、一个 SalariedEmployee、一个 HourlyEmployee、一个 CommissionEmployee 和一个 BasePlusCommissionEmployee。首先输出每个 Payable 对象的 String 表示形式。接下来，如果对象是 BasePlusCommissionEmployee，则将其基本工资提高 10%。最后，输出每个 Payable 对象的付款金额。

10.17 (推荐项目：组合与继承的结合) 练习 9.16 要求你将第 9 章的 CommissionEmployee–BasePlusCommissionEmployee 继承层次结构重新设计为一个类 Employee，其中每个 Employee 都有一个不同的 CompensationModel 对象。在本练习中，将练习 9.16 的 CompensationModel 类重新实现为一个接口，该接口提供一个公共抽象方法 earnings，该方法不接收参数并返回一个 double。然后创建实现接口 CompensationModel 的以下类：
- a) SalariedCompensationModel—对于按固定周薪计酬的 Employees，此类应包含 weeklySalary 实例变量，并应实现方法 earnings 以返回 weeklySalary。
- b) HourlyCompensationModel—对于按小时计酬且每周工作超过 40 小时的部分获得加班费的 Employees，此类应包含 wage 和 hours 实例变量，并应根据工作小时数实现方法 earnings（参见 Fig. 10.6 中类 HourlyEmployee 的 earnings 方法）。
- c) CommissionCompensationModel—对于按佣金计酬的 Employees，此类应包含 grossSales 和 commissionRate 实例变量，并应实现方法 earnings 以返回 grossSales * commissionRate。
- d) BasePlusCommissionCompensationModel—对于既有基本工资又有佣金的 Employees，此类应包含实例变量 grossSales、commissionRate 和 baseSalary，并应实现 earnings 以返回 baseSalary + grossSales * commissionRate。

在你的测试应用程序中，使用上述每个 CompensationModel 创建 Employee 对象，然后显示每个 Employee 的收入。接下来，动态更改每个 Employee 的 CompensationModel 并重新显示每个 Employee 的收入。

4. 我们要感谢 Brian Goetz，Oracle 的 Java 语言架构师，为本练习中使用的类架构提出建议。

10.18 (推荐项目：实现 Payable 接口) 修改练习 10.17 中的类 Employee，使其实现 Fig. 10.11 中的 Payable 接口。用练习 10.17 中的 Employee 对象替换 Fig. 10.14 应用程序中的 SalariedEmployee 对象，并演示多态地处理 Employee 和 Invoice 对象。

## 有所作为

10.19 (CarbonFootprint 接口：多态) 使用接口，如你在本章所学，你可以为可能迥异的类指定相似行为。全世界的政府和公司越来越关注碳足迹（工厂燃烧各种燃料供暖、车辆燃烧燃料动力等向大气释放的二氧化碳年度排放量）。许多科学家将这些温室气体归咎于称为全球变暖的现象。创建三个不通过继承相关的小类——类 Building、Car 和 Bicycle。为每个类提供一些与其他类不共有的独特适当属性和行为。编写一个带有 getCarbonFootprint 方法的接口 CarbonFootprint。让你的每个类实现该接口，以便其 getCarbonFootprint 方法为该类计算适当的碳足迹（查阅几个解释如何计算碳足迹的网站）。编写一个应用程序，创建每个类的对象，将这些对象的引用放入 ArrayList<CarbonFootprint> 中，然后遍历 ArrayList，多态地调用每个对象的 getCarbonFootprint 方法。对于每个对象，打印一些标识信息和该对象的碳足迹。

