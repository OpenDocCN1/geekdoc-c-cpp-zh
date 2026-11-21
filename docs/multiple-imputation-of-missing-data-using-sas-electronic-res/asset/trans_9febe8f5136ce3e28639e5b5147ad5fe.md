

ed4=educat=4;
male=(sex=1);
run;

## 8.5 用于 PROC MI ANALYZE 的 PROC SURVEYPHREG 输出数据集

第 8.5 节介绍了使用 PROC SURVEYPHREG 对前一节中插补的 NCS-R 数据拟合设计调整的 Cox 比例风险（PH）模型（Cox 1972）。Cox 模型通常用于生存分析，其中时间按连续尺度测量。该模型使用一个因变量，表示感兴趣事件的时间或审查时间（如果在观察窗口内未发生事件）（Heeringa, West, and Berglund 2010）。

主要分析目标是分析从出生到广泛性焦虑障碍诊断发病或审查年龄的时间，由性别预测并控制教育。在 NCS-R 中，由于对诊断症状发病进行回顾性测量，无症状个体的审查发生在其完成 NCS-R 调查访谈的时间点。我们使用 AGEEVENT 作为因变量，表示 GAD 发病年龄或——如果未诊断出广泛性焦虑障碍——访谈年龄。

PROC SURVEYPHREG 用于使用 Cox 模型方法分析 GAD 发病或审查的生存情况，该方法还通过使用 STRATA、CLUSTER 和 WEIGHT 语句考虑复杂样本设计。因变量语法声明 AGEEVENT*DSM_GAD(5)，表示感兴趣事件的年龄或审查年龄，并带有审查指示符。在此情况下，审查病例被识别为 GAD 诊断指示变量上的值 5 或“No”。

```sas
proc surveyphreg data=c8_imp_fcs_1;
strata str; cluster secu; weight finalp2wt;
model ageevent*dsm_gad(5)=male ed1 ed2 ed3;
ods output parameterestimates=surveyphregest;
by _imputation_;
run;
```

以下 PROC MIANALYZE 语法指定 PARMS= 语句以读入 PROC SURVEYPHREG 生成的参数数据集，并使用 EDF= 选项将使用的自由度设置为 42（NCS-R 复杂样本设计的近似完整数据自由度）。请注意，由于 SEX 和 EDUCAT 的参考类别参数化的指示变量是在 DATA 步骤中创建并直接用于 PROC SURVEYPHREG 模型语句中，因此参数估计输出及随后输入到 PROC MIANALYZE 的形式比将这些变量声明为 CLASS 语句中的类别预测变量的替代方法要简单一些。然而，两种方法都将产生相同的 Cox PH 模型参数估计值。

```sas
proc mianalyze parms=surveyphregest edf=42;
modeleffects male ed1 ed2 ed3;
run;
```

## 输出 8.9：来自 PROC MIANALYZE 的模型信息和参数估计

| | |
|---|---|
| MIANALYZE 过程 | |
| 模型信息 | |
| PARMS 数据集 | WORK.SURVEYPHREGEST |
| 插补数量 | 5 |

| 参数 | 组间方差 | 组内方差 | 总方差 | DF | 方差相对增加 | 缺失信息比例 | 相对效率 |
|---|---|---|---|---|---|---|---|
| male | 0.00001072 | 0.009744 | 0.009746 | 40.128 | 0.000132 | 0.000132 | 0.999974 |
| ed1 | 0.000026 | 0.028063 | 0.028094 | 38.828 | 0.002793 | 0.002426 | 0.994743 |
| ed2 | 0.001129 | 0.011829 | 0.011783 | 39.941 | 0.013295 | 0.013176 | 0.997372 |
| ed3 | 0.000533 | 0.016033 | 0.016072 | 38.065 | 0.039889 | 0.039046 | 0.992251 |

| 参数 | 估计值 | 标准误 | 下限 | 上限 | DF | 最小值 | 最大值 | Theta0 | H0: 参数=Theta0 的 t 值 | Pr > \|t\| |
|---|---|---|---|---|---|---|---|---|---|---|
| male | -0.561261 | 0.098720 | -0.76076 | -0.36176 | 40.128 | -0.962457 | -0.060086 | 0 | -5.69 | <.0001 |
| ed1 | -0.266756 | 0.169718 | -0.61013 | 0.076654 | 38.232 | -0.297359 | -0.233700 | 0 | -1.57 | 0.1241 |
| ed2 | -0.199316 | 0.108562 | -0.41879 | 0.02015 | 39.541 | -0.208947 | -0.179954 | 0 | -1.84 | 0.0736 |
| ed3 | 0.148490 | 0.129122 | -0.11289 | 0.40987 | 38.055 | 0.116908 | 0.178211 | 0 | 1.15 | 0.2573 |

输出 8.9 包含模型信息，回显读入过程的数据集名称和执行的插补次数：SURVEYPHREGEST 和五次重复。参数估计表包括标准误，这些标准误既在 PROC SURVEYPHREG 中进行了设计调整，又在 PROC MI ANALYZE 中进一步调整了由于插补引起的变异性。根据输出 8.9，在其他条件相同的情况下，与女性相比，男性对 GAD 发病风险有显著的负面影响。

## 8.6 总结

本章提供了 MI 过程步骤 2 中输出数据集准备的几个示例，用于输入到 PROC MIANALYZE。有多种类型的输出数据集可用作 PROC MIANALYZE 的输入，在本章中，我们提供了先前应用中未演示的过程示例。

## 参考文献

Allison, P. D. 2001. 缺失数据（社会科学定量应用）. Thousand Oaks, CA: Sage Publications.

——. 2005. 使用 PROC MI 对分类变量进行插补. SAS 用户组国际会议（SUGI）论文集. 第 30 卷，论文 113-30，1–14.

Amemiya, T. 1985. 高级计量经济学. Cambridge, MA: Harvard University Press.

Andridge, R. R., and R. J. A. Little. 2011. 调查无应答的代理模式混合分析. 官方统计杂志, 27, 2, 153–180.

Barnard, J., and D. B. Rubin. 1999. 多重插补中的小样本自由度. 生物统计学, 86, 948–955.

Bobb, J. F., D. O. Scharfstein, M. J. Daniels, F. S. Collins, and S. N. Kelada. 2011. QTL 映射中缺失表型数据的多重插补. 遗传学与分子生物学统计应用, 10, 1, 1–27.

Bodner, T. E. 2008. 缺失数据插补增加后什么会改善？结构方程建模：多学科期刊 15, 651–675.

Buck, S. F. 1960. 适用于电子计算机的多元数据缺失值估计方法. 皇家统计学会杂志，B 系列（统计方法论）, 22, 2, 302–306.

Carlin, J. B., J. C. Galati, and P. Royston. 2008. 在 Stata 中管理和分析多重插补数据的新框架. Stata 期刊, 8, 1, 49–67.

Carpenter, J. R., and M. G. Kenward. 2013. 多重插补及其应用. Chichester: Wiley.

Cox, D. R. 1972. 回归模型与生命表. 皇家统计学会杂志，B 系列, 20, 187–220, 附讨论.

Enders, C. K. 2001. 用于缺失数据的最大似然算法入门. 结构方程建模：多学科期刊, 8, 1, 128–141.

Fay, R. E. 1996. 插补调查数据分析的替代范式. 美国统计协会杂志, 91, 434, 490–498.

Gelman, A., and D. B. Rubin. 1992. 使用多序列的迭代模拟推断. 统计科学, 7, 4, 457–472.

Gelman, A., J. B. Carlin, H. S. Stern, and D. B. Rubin. 1995. 贝叶斯数据分析. London: Chapman and Hall.

Goodnight, J. H. 1979. SWEEP 算子教程. 美国统计学家, 33, 3, 149–158.

Guex, N., E. Migliavacca, and I. Xenarios. 2010. 多重插补应用于 DREAM3 磷酸蛋白组学挑战：一种获胜策略. PLoS ONE, 5, 1, e8012.

Heckman, J. J. 1976. 截断、样本选择和有限因变量统计模型的共同结构及此类模型的简单估计量. 经济社会计量年鉴, 5, 4, 475–492.

Heeringa, S. G., R. J. A. Little, and T. E. Raghunathan. 2002. 家庭财富粗化调查数据的多元插补. 载于《调查无应答》，R. M. Groves 等编. New York: Wiley.

Heeringa, S. G., B. T. West, and P. A. Berglund. 2010. 应用调查数据分析. London: Chapman and Hall.

Herzog, T. N., and D. B. Rubin. 1983. 使用多重插补处理样本调查中的无应答. 载于《样本调查中的不完整数据，第 2 卷：理论与文献》，W. G. Madow, I. Olkin, and D. B. Rubin 编. New York: Academic Press.

Hosmer, D. W., and S. Lemeshow. 2000. 应用逻辑回归，第 2 版. New York: Wiley.

Kalton, G. 1983. 调查抽样导论. Beverly Hills, CA: Sage.

