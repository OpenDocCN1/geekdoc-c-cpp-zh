

### 10.5.2 控制规则设计

该模糊控制器共设计了25条控制规则，如图10.54所示。

这些控制规则是基于通用控制策略的常识，使用MATLAB® Fuzzy Logic Toolbox™设计的。转到Edit|Rules菜单以打开控制规则编辑器窗口来构建这些规则。

### 10.5.3 去模糊化过程

要对任何控制系统进行实时控制，需要一个精确的控制输出。因此，必须使用去模糊化过程将模糊输出转换回精确输出。

去模糊化过程的核心是所谓的重心法（Center-Of-Gravity，COG）。如果假设u_i是隶属函数，U_i是论域，m是贡献数量，那么模糊推理系统的传统输出可以表示为

```
u = \frac{\sum_{i=1}^{m} (u_i \times U_i)}{\sum_{i=1}^{m} u_i}
```

其中u是模糊推理系统的当前精确输出，该方程称为重心法。

- 1. 如果（error是LN）且（error_rate是LN）则（PWM是LP）（1）
- 2. 如果（error是LN）且（error_rate是SN）则（PWM是LP）（1）
- 3. 如果（error是LN）且（error_rate是ZERO）则（PWM是SP）（1）
- 4. 如果（error是LN）且（error_rate是PS）则（PWM是ZERO）（1）
- 5. 如果（error是LN）且（error_rate是PM）则（PWM是SN）（1）
- 6. 如果（error是SN）且（error_rate是LN）则（PWM是LP）（1）
- 7. 如果（error是SN）且（error_rate是SN）则（PWM是SP）（1）
- 8. 如果（error是SN）且（error_rate是ZERO）则（PWM是SP）（1）
- 9. 如果（error是SN）且（error_rate是SP）则（PWM是ZERO）（1）
- 10. 如果（error是ZERO）且（error_rate是LP）则（PWM是SN）（1）
- 11. 如果（error是ZERO）且（error_rate是LN）则（PWM是LP）（1）
- 12. 如果（error是ZERO）且（error_rate是SN）则（PWM是SP）（1）
- 13. 如果（error是ZERO）且（error_rate是ZERO）则（PWM是ZERO）（1）
- 14. 如果（error是ZERO）且（error_rate是SP）则（PWM是SN）（1）
- 15. 如果（error是ZERO）且（error_rate是LP）则（PWM是LN）（1）
- 16. 如果（error是SP）且（error_rate是LN）则（PWM是LP）（1）
- 17. 如果（error是SP）且（error_rate是SN）则（PWM是ZERO）（1）
- 18. 如果（error是SP）且（error_rate是ZERO）则（PWM是SN）（1）
- 19. 如果（error是SP）且（error_rate是SP）则（PWM是SN）（1）
- 20. 如果（error是SP）且（error_rate是LP）则（PWM是LN）（1）
- 21. 如果（error是LP）且（error_rate是LN）则（PWM是ZERO）（1）
- 22. 如果（error是LP）且（error_rate是SN）则（PWM是SN）（1）
- 23. 如果（error是LP）且（error_rate是ZERO）则（PWM是LN）（1）
- 24. 如果（error是LP）且（error_rate是SP）则（PWM是LN）（1）
- 25. 如果（error是LP）且（error_rate是LP）则（PWM是LN）（1）

图10.54. 模糊控制规则。

![](img/29c1e26d256d271a32813b5132218e81_923_0.png)

图10.55. 控制规则的图形表示。（经MathWorks, Inc.许可重印）

在MATLAB® Fuzzy Logic Toolbox™的帮助下，可以根据图形输出控制向导轻松查看控制规则及其功能，如图10.55所示。在MATLAB® Fuzzy Logic Toolbox™窗口中，转到View|Rules菜单项以打开为此模糊控制器构建的所有控制规则的图形视图。还可以通过转到View|Surface菜单项来查看整个控制输出或包络线，如图10.56所示。

![](img/29c1e26d256d271a32813b5132218e81_923_1.png)

图10.56. 模糊输出曲面或包络线。（经MathWorks, Inc.许可重印）

去模糊化过程的结果是实际的精确输出。我们项目中的电机编码器速度可以通过两种不同的方式推导或计算：离线方法和在线方法。所谓离线方法是在项目运行前构建查找表。在查找表中，每个精确控制输出都可以根据当前的输入误差和误差率对唯一确定。在线方法是根据当前的误差输入和基于COG方程的控制输出实时计算控制输出。

在本项目中，我们尝试使用离线方法计算查找表，以简化此去模糊化过程并获得控制输出。

为了在项目中应用这些控制规则和去模糊化过程，我们需要借助if选择结构将它们转换为C代码。

### 10.5.4 将模糊逻辑控制器应用于直流电机控制系统

要使用查找表获得所需的控制输出，应使用if选择结构将输入误差和输出控制划分为不同的范围。根据不同的范围，可以从查找表中确定控制输出。查找表中的控制输出是精确变量。

可以从表10.23中发现，控制输出PWM值是根据其峰值而非范围分组的，这些峰值对应于上面所示COG方程中的$U_i$值，因为这是COG方法所要求的。

基于图10.54所示的控制规则，可以开发并显示输入-输出关系表，如表10.24所示。该表可视为一个二维矩阵，每个交叉单元格都是控制输出PWM或pwm(i, j)。

| 输入速度误差 | < -300 | -300 ~ -100 | -100 ~ 100 | 100 ~ 300 | > 300 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 隶属函数 | LN | SN | ZE | SP | LP |
| 输入误差率 | < -100 | -100 ~ -50 | -50 ~ 50 | 50 ~ 100 | > 100 |
| 隶属函数 | LN | SN | ZE | SP | LP |
| 输出速度 | -1500 | -1000 | 0 | 1000 | 1500 |
| 隶属函数 | LN | SN | ZE | SP | LP |

| e \ Δe | LN | SN | ZE | SP | LP |
| :--- | :--- | :--- | :--- | :--- | :--- |
| LN | LP | LP | SP | SP | ZE |
| SN | LP | SP | SP | ZE | SN |
| ZE | LP | SP | ZE | SN | LN |
| SP | LP | SP | SN | SN | LN |
| LP | ZE | SN | LN | SN | LN |

表10.25. 输入误差。

| e \ \Delta e | LN | SN | ZE | SP | LP |
|---|---|---|---|---|---|
| LN | u(0, 0) | u(0, 1) | u(0, 2) | u(0, 3) | u(0, 4) |
| SN | u(1, 0) | u(1, 1) | u(1, 2) | u(1, 3) | u(1, 4) |
| ZE | u(2, 0) | u(2, 1) | u(2, 2) | u(2, 3) | u(2, 4) |
| SP | u(3, 0) | u(3, 1) | u(3, 2) | u(3, 3) | u(3, 4) |
| LP | u(4, 0) | u(4, 1) | u(4, 2) | u(4, 3) | u(4, 4) |

根据COG方程，每个\( u_i \)都应该是MF\_e和MF\_\(\Delta e\)对之间的AND或最小值，即\( u(i, j) = \min(MF\_e, MF\_\Delta e) \)，前提是每个\( u_i \)都可以用二维矩阵中的一个元素表示，如表10.24所示。MF\_e和MF\_\(\Delta e\)分别是误差e和误差率\(\Delta e\)的隶属函数。通过这种方式，利用这两个表格，我们可以根据上面所示的COG方程轻松计算每个精确控制输出或PWM值，因为这两个表格中的每个单元格都具有一对一关系。例如，如果e是LN且\(\Delta e\)是SN，则表10.25中的\( u(0,1) \)应乘以表10.24中的单元格LP以得到pwm(0, 1)。同样，如果e是LN且\(\Delta e\)是ZE，则表10.25中的\( u(0,2) \)应乘以表10.24中的单元格SP以得到pwm(0, 2)。最后，我们可以通过将所有pwm(1, j)相加作为分子、将所有u(1, j)相加作为分母来得到精确控制输出。

这两个示例的伪代码可以表示如下：

```
If e = LN and \(\Delta e\) = SN, then the \( u_1 = u(0, 1) \times LP = \min(MF\_e, MF\_\Delta e) \times LP \).
If e = LN and \(\Delta e\) = ZE, then the \( u_2 = u(0, 2) \times SP = \min(MF\_e, MF\_\Delta e) \times SP \).
```

此外，这两条伪指令可以写成

```
If e <-300 and -100 <\(\Delta e\) < -50, then \( u_1 = min(0.5, 0.8) \times 1500 = 0.5 \times 1500 = pwm(0, 1) = 750 \).
If e <-300 and -50 <\(\Delta e\) <50, then \( u_2 = min(0.5, 1) \times 1000 = 0.5 \times 1000 = pwm(0, 2) = 500 \).
```

请参考图10.53以获取每个误差和误差率的隶属函数值。最后，控制输出可以计算为

```
\( u = \frac{u(0,1) \times LP + u(0,2) \times SP}{u(0, 0) + u(0, 2)} = \frac{0.5 \times 1500 + 0.5 \times 1000}{0.48 + 0.5} = 1276 \)
```

在本示例中，我们使用近似MF值作为实际MF值以简化此计算过程。为了使我们的项目简单易行，我们使用MATLAB® Fuzzy Logic Toolbox™来构建查找表。

基本上，使用查找表的核心是根据输入误差和误差率的不同范围预定义或预计算所有精确控制输出。换句话说，查找表中的每个控制输出不对应于当前的误差和误差率输入值，而是基于输入误差和误差率的一个范围。所有输入误差和误差率都可以划分为不同的范围，每个范围涵盖查找表中的一个精确控制输出。误差和误差率越小

