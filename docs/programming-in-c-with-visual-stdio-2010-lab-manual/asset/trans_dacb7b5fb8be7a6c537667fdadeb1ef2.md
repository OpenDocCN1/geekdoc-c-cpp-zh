

在 TestIteratorsIntegers、TestIteratorsStrings 和 TestIteratorsTestResults 方法中遇到 NotImplementedException 异常。

2. 运行 BinaryTreeTestHarness 应用程序。

3. 验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIntegerTree()
WalkTree()
-12
-8
0
5
5
10
10
11
14
15
Count: 10
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

此输出与练习 1 和 2 中的 TestIntegerTree 方法输出匹配，并确认通过添加反向迭代器功能，您并未影响现有功能。

4. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15
Remove 10 twice
After
-12
-8
0
5
5
11
14
15
```

此输出与练习 1 和 2 中的 TestDeleteRootNodeInteger 方法输出匹配，并再次确认现有功能按预期工作。

5. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsIntegers()
In ascending order
-12
-8
0
5
5
10
10
11
14
15
In descending order
15
14
11
10
10
5
5
0
-8
-12
```

此输出与练习 2 中的 TestIteratorsIntegers 方法类似，但现在已实现 Reverse 方法，因此树也按降序数值显示。

6. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Count: 10
Remove("p936")
Count: 9
Contains("p936"): False
Contains("a279"): True
IndexOf("h624"): 3
tree[3]: h624
```

此输出与练习 1 和 2 中的 TestStringTree 方法输出匹配。

7. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
Remove k203 twice
After
a279
d776
e762
h624
h624
p936
r483
z837
```

此输出与练习 1 和 2 中的 TestDeleteRootNodeString 方法输出匹配。

8. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsStrings()
In ascending order
a279
d776
e762
h624
h624
k203
k203
p936
r483
z837
In descending order
z837
r483
p936
k203
k203
h624
h624
e762
d776
a279
```

此测试使用字符串数据来验证迭代器功能，所有项目均按字母顺序显示，然后按逆字母顺序显示。

9. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestTestResultTree()
WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Count: 10
Remove(def266)
Count: 9
Contains(def266): False
Contains(def0): True
IndexOf(def114): 3
tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 和 2 中的 TestTestResultTree 方法输出匹配。

10. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()
Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Remove def190 twice

After
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
```

此输出与练习 1 和 2 中的 TestDeleteRootNodeTestResults 方法输出匹配。

11. 按 ENTER，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestIteratorsTestResults()

In ascending order
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 228, AppliedStress: 70, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010

In descending order
Deflection: 342, AppliedStress: 100, Temperature: 200, Date: 3/18/2010
Deflection: 304, AppliedStress: 90, Temperature: 200, Date: 3/18/2010
Deflection: 266, AppliedStress: 80, Temperature: 200, Date: 3/18/2010
Deflection: 190, AppliedStress: 60, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
```

此测试使用 TestResult 对象数据来验证迭代器功能。因此，所有项目均按 Deflection 属性的值的数值顺序显示，然后列表被反转以按 **Deflection** 属性的值的降序数值显示数据。

12. 按两次 ENTER 以返回到 Visual Studio。

## 模块 14

## 实验说明：使用 LINQ 查询数据

内容：

- 练习 1：使用 LINQ 查询运算符 5
- 练习 2：构建动态 LINQ 查询 12

## 实验：使用 LINQ 查询数据

- 练习 1：使用 LINQ 查询运算符
- 练习 2：构建动态 LINQ 查询

| 虚拟机 | 10266A-GEN-DEV |
| 用户名 | Student |
| 密码 | Pa$$w0rd |

**预计时间：60 分钟**

### 目标

完成本实验后，您将能够：

- 使用 LINQ 查询运算符从可枚举集合中检索数据。
- 使用表达式树和 LINQ 扩展方法构建动态 LINQ 查询。

### 简介

在本实验中，您将使用 LINQ 查询运算符从集合中检索数据。然后，您将探讨如何动态构建 LINQ 查询并对其进行优化以获得更好的性能。

