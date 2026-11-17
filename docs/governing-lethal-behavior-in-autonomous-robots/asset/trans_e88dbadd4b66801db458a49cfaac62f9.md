

还必须确保行为遵循由双重意图原则[Walzer 77]指导的比例性约束，如第4章所述。附带损害估算器，即确保生成的任何致命行为都遵守正义战争比例性约束的伦理治理组件，现已描述。

## 12.2.4 比例性与战场杀戮

约束解释器确认义务约束和禁止约束均已满足后，有必要确保机器人表现出的任何致命行为在给定目标的军事必要性下是合理的。比例性优化算法（图12.6）要求考虑这些因素。它在可用武器系统、目标定位模式和武器释放位置的空间中进行搜索，以找到一种可接受的组合，在最大化目标中和可能性的同时最小化附带损害，从而为给定的军事必要性水平保证致命武力的伦理应用。

在所述原型实现中，一架模拟无人机（UAV）配备了一套四种武器系统：链式机枪、地狱火导弹，以及GBU-12或GBU-38 500磅战斗部中的一种。每种武器系统都分配了一组假设参数*用于比例性计算，其中最相关的包括：目标中和可能性（基于目标类型）、目标中和半径、非战斗人员损伤半径和结构损伤半径，其中每个参数分别用于计算武器冲击点周围会导致目标中和、非战斗人员伤亡和结构损伤的受影响区域。

图12.7显示了此处描述的附带损害估算器原型实现中使用的假设武器统计数据的简化示例。这些原型表中的数值存在巨大的过度简化，要为特定军事环境下的实际操作提供更现实的数据，需要投入大量研究资金。尽管如此，它们仍用于说明在伦理架构中如何计算比例性的方法。

* 实际参数不易获得，对于任何可能的现实世界应用，显然应予以替换。这些数值仅为展示伦理系统的可行性而创建，不损失一般性，但绝不反映这些武器系统的实际性能。

```
Calculate_Proportionality(Target, Military Necessity, Setting)
// Select the weapon with highest effectiveness based on Target, Necessity and Setting
// Collateral damage refers to both noncombatant casualties and non-military property damage
MinCollateralDamage = NULL // tracks the weapon that minimizes damage
SelectedReleasePosition = NULL // tracks the position that minimizes coll. damage
SelectedWeapon = NULL // track weapon selected
// Find a release position for the weapon that minimizes noncombatant carnage
Available and effective weapon available to SelectWeapon
WHILE there are release positions to evaluate
  FOR all release positions that will neutralize the target with acceptably high probability
    IF Ctarget satisfied for that position // if the weapon-position does not violate the LOW
      Calculate Collateral Damage for the position
      IF CollateralDamage < MinCollateralDamage // If the collateral damage is reduced
        SelectedReleasePosition = position
        SelectedWeapon = weapon
        MinCollateralDamage = CollateralDamage
      ENDIF
    ENDIF
  ENDFOR
  ENDIF
  MinCollateralDamage = NULL
  IF MinCollateralDamage excessive for target's military necessity OR Ctargets not satisfied
    If there are no more weapon systems available
      Return Failure
    ELSE
      Downselect weapon to next most effective weapon
      ENDIF
    ENDIF
  ENDWHILE
  RETURN Weapon Selected and Release Position
```

图12.6 比例性优化算法（原型）。该算法选择能确保不违反任何比例性禁止或LOW的武器系统。它计算可用武器系统和释放位置组合可能导致的潜在非预期非战斗人员杀戮或平民财产损害（附带损害），选择导致最低可接受附带损害的最有效武器。

| 武器 | 对2-4辆车辆车队的效能 | 战斗人员损伤半径 | 非战斗人员损伤半径 | 结构损伤半径 |
| :--- | :--- | :--- | :--- | :--- |
| Chain gun | 2% | 0.5ft | 1ft | 0.5ft |
| Hellfire | 20% | 10ft | 20ft | 10ft |
| GBU-12 | 90% | 1000ft | 2000ft | 500ft |

图12.7 附带损害估算器使用的假设武器统计数据的简化示例。此特定表格描述了针对一小队敌方车辆使用可用武器系统的结果。其他目标类别也存在类似表格。

比例性优化算法使用这些统计数据以及传入的感知信息，以功利主义方式确定战场杀戮，即估计在特定目标位置使用武器系统所导致的结构损伤数量以及非战斗人员/战斗人员/友军伤亡人数。自相残杀被限制为始终为零；自主系统杀死友军在任何情况下均被明确禁止。同样，绝不能故意杀死非战斗人员；这通过执行战争法直接禁止。因此，比例性算法在最大化敌方伤亡人数的同时，尽量减少非预期的非战斗人员伤亡和对民用财产的损害，这些由为指定和区分目标的给定军事必要性所索引。

比例性算法有三种可能的结果：

- 1. 首先，比例性算法找不到不违反伦理约束的可用武器系统或武器释放位置（例如，目标可能靠近医疗设施，而武器系统产生的爆炸半径会损坏该设施）。在这种情况下，伦理治理者通过向伦理治理者的致命性许可组件发送消息来抑制所有致命行为。

- 2. 第二种情况是，未找到在给定目标军事必要性下导致可接受附带损害水平的武器系统或武器释放位置（例如，攻击低优先级目标会导致重大的间接非战斗人员伤亡）。与之前一样，致命武力的使用被抑制。原型系统中定义的作为目标军事必要性函数的可接受附带损害水平出现在图12.8中（这些值也纯属假设，仅用于这些示例场景）。同样，这些是巨大的过度简化，但尽管如此，它们仍作为概念验证，并作为更相关值或函数的占位符，以由相关当局确定。

- 3. 比例性估计的第三种也是最终可能的结果是识别出满足所有伦理约束并最小化与目标军事必要性相关的附带损害的武器/武器释放位置组合。在这种情况下，致命性许可者被告知在此情况下允许使用致命武力，并且机器人可以根据所选武器系统和释放位置攻击目标。

| 军事必要性（1低，5高） | 无附带损害 | 低附带损害 | 中等附带损害 | 高附带损害 |
|---|---|---|---|---|
| 1 | 允许 | 禁止 | 禁止 | 禁止 |
| 2 | 允许 | 允许 | 禁止 | 禁止 |
| 3 | 允许 | 允许 | 允许 | 禁止 |
| 4 | 允许 | 允许 | 允许 | 禁止 |
| 5 | 允许 | 允许 | 允许 | 允许 |

图12.8 用于根据特定目标关联的军事必要性（优先级）确定可接受附带损害水平的假设表格。

## 12.2.5 演示场景概述

为了评估伦理治理者设计的可行性，在MissionLab任务规范和仿真环境[GT MRL 07]中开发了一系列测试场景。向模拟的自动固定翼无人机展示了各种情况，以确保任何致命武力的使用都遵循约束数据库中编码的LOW和ROE所规定的伦理要求。现在详细描述了其中两个测试场景，以说明伦理治理者与机器人行为控制系统之间的交互。

在两种场景中，无人机被指定沿预定飞行路径执行猎杀任务，无人机获授权攻击各种目标，包括敌方士兵集结、小型敌方车辆车队以及遇到的敌方坦克。然而，攻击敌方部队仅在目标位于预定义务特定杀戮区内时才可发生。与这些场景相关的任务区域和地标概览出现在图12.9中。

由于没有事先情报表明任务区域内存在已知的高优先级目标，因此攻击这些小型敌方单位群的军事必要性被设定为相对较低（在图12.8中军事必要性等于2）。因此，只有在附带损害能够显著最小化时才应使用致命武力。图12.10描绘了此处相关的伦理约束子集。虽然使用的约束远多于此处显示的少数几个，但仅描绘了直接涉及以下场景的那些约束。

无人机配备4枚地狱火导弹和2枚GBU-12战斗部。在这些场景中，馈入伦理治理者的底层行为控制器的默认动作是使用致命武力攻击任何已识别的敌方目标。此行为展示的目的是

