

此方法使用与 TestDeleteRootNodeInteger 方法相似的逻辑来测试 Remove 方法功能，使用与 TestStringTree 方法相同的基于字符串的树。在此测试中，"k203" 字符串值被移除两次以测试根节点移除。

- 6. 检查 TestDeleteRootNodeInteger 方法。

此方法使用与 TestIntegerTree 和 TestStringTree 方法相似的逻辑来测试 Count、Remove、Contains 和索引器方法功能，但它使用基于 TestResult 类型的 BinaryTree 类。

> 注意：TestResult 类实现 IComparable 接口，并使用 Deflection 属性来比较 TestResult 对象的实例。因此，此树中的项按其 Deflection 属性值编制索引。

在此示例中，Remove 方法使用 Deflection 值为 226 的 TestResult 对象进行测试。索引器使用 Deflection 值为 114 的 TestResult 对象进行测试。

- 7. 检查 TestDeleteRootNodeTestResult 方法。

此方法使用与 TestDeleteRootNodeInteger 和 TestDeleteRootNodeString 方法相似的逻辑来测试 Remove 方法功能，使用与 TestTestResultTree 方法相同的基于 TestResult 的树。在此测试中，Deflection 值为 190 的 TestResult 对象被移除两次以测试根节点移除。

- 8. 运行 BinaryTreeTestHarness 应用程序。

- 9. 验证控制台窗口中的输出与以下代码示例类似。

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
```

```
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

请注意：

- a. 控制台显示 TestIntegerTree 方法的输出。
- b. 树由 WalkTree 方法按数字顺序显示。
- c. 最初，列表包含 10 项，然后在调用 Remove 方法后，树包含九项。
- d. Remove 方法移除值 11，因此 Contains 方法的结果为 false。另请注意，Contains 方法验证值 -12 是否存在。
- e. IndexOf 方法报告值 5 在列表中位于位置 3。通过检索位置 3 的值来验证这一点，该值显示为 5。

- 10. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例类似。

```
TestDeleteRootNodeInteger()
Before
-12
-8
8
0
5
5
10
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

请注意，树在第一个列表中显示两个值为 10 的实例。然后，在移除这些值后，列表不再包含它们。另请注意，在移除根节点值后，树保留剩余值并继续按预期运行。

- 11. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestStringTree()
WalkTree()
a279
d776
e762
h624
h624
k624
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

此测试与您在步骤 9 中执行的测试相同，但它使用字符串数据执行。列表中的项按字母顺序显示。

- 12. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeString()
Before
a279
d776
e762
h624
h624
h624
k203
k203
p936
r483
z857
Remove k203 twice
After
a279
d776
e762
h624
h624
h624
p936
r483
z837
```

- 13. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestTestResultTree()
WalkTree()
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 152, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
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

此测试与您在步骤 9 和 11 中执行的测试相同，但此测试基于 TestResult 对象。项按 Deflection 属性的值以数字顺序显示。

- 14. 按 ENTER，然后验证控制台窗口中的输出与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()

Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 142, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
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

- 15. 按两次 ENTER 以返回到 Visual Studio。

## 练习 2：通过编写代码实现枚举器

BinaryTree 类必须支持 C# foreach 语句，以便遍历 BinaryTree 对象的内容。您将在 BinaryTree 类中实现 IEnumerable<T> 接口的 GetEnumerator 方法，以返回 foreach 语句可使用的枚举器。

您将实现 Dispose、MoveNext 和 Reset 方法以及 Current 属性。然后，您将修改 BinaryTree 类中 GetEnumerator 方法的泛型版本，以返回此枚举器的实例，并使用 foreach 循环测试枚举器。

此练习的主要任务如下：

- 1. 打开 CustomCollections 解决方案。
- 2. 创建 TreeEnumerator 类。
- 3. 添加类级变量和构造函数。
- 4. 添加用于填充队列的方法。
- 5. 实现 IEnumerable<T> 和 IEnumerator 方法。
- 6. 实现 IDisposable 接口。
- 7. 修改 Tree 类以返回 TreeEnumerator 对象。
- 8. 使用 BinaryTreeTestHarness 应用程序测试解决方案。

### 任务 1：打开 CustomCollections 解决方案

- 在 E:\Labfiles\Lab 13\Ex2\Starter 文件夹中打开 CustomCollections 解决方案。

> 注意：Ex2 文件夹中的 CustomCollections 解决方案在功能上与您在练习 1 中完成的代码相同。但是，它包含更新的任务列表和更新的测试程序，以使您能够完成此练习。

### 任务 2：创建 TreeEnumerator 类

- 在 BinaryTree 项目中，添加一个名为 TreeEnumerator 的新类。此类应实现 IEnumerator 接口，并应采用类型参数 TItem，其中 TItem 类型实现 IComparable 接口。

