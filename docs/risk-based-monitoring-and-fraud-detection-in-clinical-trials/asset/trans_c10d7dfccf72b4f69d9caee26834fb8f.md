

将总查询和逾期查询、缺失页面以及计算偏差和资格违规拖放到列放置区（第 121 页的图 3.33）。这将在所有 40 个临床站点上对这些变量求和。要获取 CRF 录入响应时间和查询响应时间的平均值，首先将汇总统计量 Mean 拖到最后一列之后以创建 Mean 列（第 122 页的图 3.34）。

### 图 3.34 添加均值列

| | 随机化总和 | 总查询和 | 逾期查询和 | 缺失页面和 | 计算偏差和 | 计算资格违规和 |
|---|---|---|---|---|---|---|
| 总和 | 906 | 7565 | 485 | 29 | 163 | 589 |

现在将 CRF 录入响应时间和查询响应时间拖到此均值列，以计算 40 个站点的平均值。最后，将 Monitor 拖到第一个空白列，以生成每个监视器内的总和和平均值（第 122 页的图 3.35）。单击 Done 完成表格。转到红色三角形，然后选择 Script > 将脚本保存到脚本窗口。此脚本可用于创建监视器级数据表加载项（第 122 页的示例代码 3.4）。Script for Monitors.jsl 可从配套网站获取。在此脚本中，我使用刚刚创建的 Tabulate 调用，并添加了 `<<Make Into Data Table( Output Table( "Monitor Summary" ))` 以将数据输出到名为 Monitor Summary 的数据表。表格 `<< Close Window` 在创建数据表后关闭 Tabulate 输出窗口。行 `dtm = Data Table( "Monitor Summary" )` 创建一个引用，以便更轻松地引用我们的新数据表。后续行应与之前的示例类似：我们为查询创建两个风险指标，并使用 Distribution 对其进行汇总。请注意，在引用某些变量时，我们使用 Name 函数。这是必要的，用于屏蔽括号，使其不被解释为公式的一部分。可以进行任意数量的分析；鼓励用户修改 Script for Monitors.jsl 以在创建自己的加载项之前添加汇总图表（第 123 页的图 3.36）。

### 图 3.35 监视器级手动输入的风险指标

| 监视器 | 随机化总和 | 总查询和 | 逾期查询和 | 缺失页面和 | 计算偏差和 | 计算资格违规和 | 查询响应时间均值 | CRF 录入响应时间均值 |
|---|---|---|---|---|---|---|---|---|
| 监视器 A | 131 | 1119 | 48 | 1 | 13 | 58 | 5.840 | 3.951 |
| 监视器 B | 136 | 1325 | 76 | 1 | 13 | 40 | 5.674 | 3.780 |
| 监视器 C | 69 | 417 | 26 | 3 | 16 | 46 | 4.419 | 1.529 |
| 监视器 D | 94 | 221 | 39 | 1 | 8 | 44 | 3.951 | 0.701 |
| 监视器 E | 57 | 504 | 33 | 1 | 12 | 47 | 4.645 | 2.416 |
| 监视器 F | 79 | 412 | 32 | 3 | 17 | 41 | 10.289 | 2.894 |
| 监视器 G | 91 | 1207 | 39 | 0 | 10 | 61 | 5.894 | 0.897 |
| 监视器 H | 34 | 247 | 37 | 3 | 8 | 54 | 5.933 | 0.837 |
| 监视器 I | 91 | 702 | 56 | 2 | 16 | 77 | 8.306 | 4.922 |
| 监视器 J | 81 | 722 | 39 | 1 | 14 | 65 | 5.064 | 0.644 |
| 监视器 K | 33 | 756 | 45 | 2 | 10 | 37 | 6.382 | 6.294 |
| 监视器 L | 43 | 451 | 32 | 1 | 10 | 39 | 4.297 | 4.954 |

### 示例代码 3.4 在监视器级创建数据表和分析的脚本

```
Names Default To Here( 1 );
dt = Current Data Table();
```

```
// Tabulate to calculate summaries at Monitor Level
table = dt << Tabulate( // setting reference for tabulate platform
Add Table(
Column Table(
Analysis Columns( :Randomized, :Total Queries, :Overdue Queries, :Missing Pages,
:Computed Deviations, :Computed Eligibility Violations)
),
Column Table(
Analysis Columns( :Query Response Time, :CRF Entry Response Time ),
Statistics( Mean )
),
Row Table( Grouping Columns( :Monitor ) )
), // Note the comma. If missing will cause an error
<<Make Into Data Table( output Table( "Monitor Summary" ) )
); // Added to save tabular output to data table
```

```
table << Close Window; // Close tabulate summary
dtm = Data Table( "Monitor Summary" ); // Define reference for monitor data table
```

```
// New Variables
name1 = "Average Queries per Randomized Subject";
name2 = "Average Overdue Queries per Randomized Subject";
// Note use of Name() function to mask parentheses in variable name
dtm << New Column( name1, Format( "Fixed Dec", 8, 2 ),
Formula( Name( "Sum( Total Queries )" ) / Name( "Sum( Randomized)" ) ) );
dtm << New Column( name2, Format( "Fixed Dec", 8, 2 ),
Formula( Name( "Sum( Overdue Queries )" ) / Name( "Sum( Randomized)" ) ) );
```

```
// Distribution
dtm << Distribution(
Continuous Distribution( Column( :Average Queries per Randomized Subject ) ),
Continuous Distribution( Column( :Average Overdue Queries per Randomized Subject ) )
);
```

### 图 3.36 用于基于风险的监测的新加载项

![](img/18ac11667c06ef28be00500e68b70893_134_0.png)

## 3.5 最后的想法

在本章中，我希望能够激发分析师和审核人员的想象力，了解 Analyze、Graph 以及 Clinical > 模式发现菜单中提供的各种附加功能。我没有详细阐述的一个主题是使用 Fit Model 平台生成模型的能力，或使用 Modeling and Clinical > 预测模型菜单中包含的工具。例如，我可以使用 Fit Model 拟合泊松模型，包括 log(PatientWeek) 偏移量，以在考虑基于受试者级别捕获的风险指标的不同暴露的同时，模拟不良事件的频率。或者，我可以使用 Modeling > 分区生成二叉树，以根据可用协变量唯一分类站点或国家的风险严重程度类别。最后，Clinical > 预测模型 > 预测建模审查报告可用于定义预测建模“实验”，以在多个预测模型之间进行比较和调整参数，通过从协变量簇中选择代表性变量来减少协变量空间，或应用交叉验证技术来评估模型性能。Clinical > 预测模型 > 预测建模审查中的报告专门针对生命科学中通常见到的宽数据（变量多于观测值）场景设计。

谈到模型，我预计这将是 JMP Clinical 中基于风险的监测（RBM）功能未来发展的一个领域。虽然在风险发生时识别风险当然很有用，但预测风险阈值何时会被超过，以便在安全或质量成为问题之前进行干预，将更加有效（类似于 [5] 中所建议的）。JMP Clinical 的进一步开发将包括随时间汇总风险的功能，以更好地了解风险在临床试验过程中如何变化。此外，还将进行一些工作，将第 4 章和第 5 章中描述的欺诈检测分析结果纳入 RBM 分析和审查中。最后，我们预计用户希望安排定期的 RBM 分析和审查，以与其临床数据库的更新同步。我们设想可以在用户定义的间隔安排审查的功能。当然，用户反馈将决定要实施的功能及其优先级。

## 参考文献

- 1 TransCelerate BioPharma Inc. (2013). 立场文件：基于风险的监测方法。可于：http://transceleratebiopharmainc.com/。
- 2 Mahalanobis PC (1936). 统计学中的广义距离。印度国家科学院院刊 2: 49–55。
- 3 TransCelerate BioPharma Inc. (2014). 基于风险的监测更新 – 第 I 卷。可于：http://www.transceleratebiopharmainc.com/wp-content/uploads/2014/01/TransCelerate-RBM-Update-Volume-I-FINAL-27JAN2014.pdf
- 4 International Conference of Harmonisation. (1995). E3：临床研究报告的结构和内容。可于：http://www.ich.org/fileadmin/Public_Web_Site/ICH_Products/Guidelines/Efficacy/E3/Guideline.pdf
- 5 Pogue JM, Devereaux PJ, Thorlund K & Yusuf S. (2013). 集中统计监测：检测临床试验中的欺诈行为。临床试验 10: 225-235。

