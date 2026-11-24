

Contains(def266): False
Contains(def0): True

IndexOf(def114): 3

tree[3]: Deflection: 114, AppliedStress: 40, Temperature: 200, Date:
3/18/2010

此测试与您在步骤 9 和 11 中执行的测试相同，但此测试基于 TestResult 对象。项目按 Deflection 属性的值以数值顺序显示。

- 14. 按 Enter 键，然后验证控制台窗口中的输出是否与以下代码示例匹配。

```
TestDeleteRootNodeTestResults()

Before
Deflection: 0, AppliedStress: 10, Temperature: 200, Date: 3/18/2010
Deflection: 38, AppliedStress: 20, Temperature: 200, Date: 3/18/2010
Deflection: 76, AppliedStress: 30, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 50, Temperature: 200, Date: 3/18/2010
Deflection: 114, AppliedStress: 40, Temperature: 200, Date: 3/18/2010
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

- 15. 按两次 Enter 键以返回到 Visual Studio。

## 练习 2：通过编写代码实现枚举器

BinaryTree 类必须支持 C# foreach 语句，以便遍历 BinaryTree 对象的内容。您将在 BinaryTree 类中实现 IEnumerable<T> 接口的 GetEnumerator 方法，以返回 foreach 语句可使用的枚举器。

您将实现 Dispose、MoveNext 和 Reset 方法以及 Current 属性。随后，您将修改 BinaryTree 类中 GetEnumerator 方法的泛型版本，以返回此枚举器的实例，并使用 foreach 循环测试该枚举器。

本练习的主要任务如下：

- 1. 打开 CustomCollections 解决方案。
- 2. 创建 TreeEnumerator 类。
- 3. 添加类级别变量和构造函数。
- 4. 添加用于填充队列的方法。
- 5. 实现 IEnumerable<T> 和 IEnumerator 方法。
- 6. 实现 IDisposable 接口。
- 7. 修改 Tree 类以返回 TreeEnumerator 对象。
- 8. 使用 BinaryTreeTestHarness 应用程序测试解决方案。

### 任务 1：打开 CustomCollections 解决方案

- 在 E:\Labfiles\Lab 13\Ex2\Starter 文件夹中打开 CustomCollections 解决方案。

> 注意：Ex2 文件夹中的 CustomCollections 解决方案在功能上与您在练习 1 中完成的代码相同。但是，它包含更新的任务列表和更新的测试框架，以使您能够完成本练习。

### 任务 2：创建 TreeEnumerator 类

- 在 BinaryTree 项目中，添加一个名为 TreeEnumerator 的新类。此类应实现 IEnumerator 接口，并应接受类型参数 TItem，其中 TItem 类型实现 IComparable 接口。

### 任务 3：添加类级别变量和构造函数

- 1. 在 TreeEnumerator 类中，添加以下成员：

- a. 一个名为 currentData 的 Tree<TItem> 对象，初始化为 null 值。

此成员将存储在构造类时传递给该类的初始 Tree 对象数据，并将用于使用数据填充内部队列。还将存储该数据以便使内部队列能够重置。

- b. 一个名为 currentItem 的 TItem 对象，初始化为默认 TItem 对象。

此成员将存储从队列中移除的最后一项。

- c. 一个名为 enumData 的私有 Queue<TItem> 对象，初始化为 null 值。

此成员保存枚举器将遍历的项的内部队列。您将使用 Tree 对象中的项填充此队列。

- 2. 添加构造函数。构造函数应接受名为 data 的 Tree<TItem> 参数，并应使用此参数的值初始化 currentData 成员。

### 任务 4：添加用于填充队列的方法

- 在构造函数下方，添加一个名为 Populate 的新私有方法。该方法应接受名为 enumQueue 的 Queue<TItem> 参数和名为 tree 的 Tree<TItem> 参数。它不应返回值。向该方法添加代码以执行以下操作：

- a. 如果 tree 参数的 LeftTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.LeftTree 属性作为参数传递给该方法。

- b. 将 tree 参数的 tree.NodeData 属性值添加到 enumQueue 队列中。

- c. 如果 tree 参数的 RightTree 属性不为 null，则递归调用 Populate 方法，将 enumQueue 参数和 tree.RightTree 属性作为参数传递给该方法。

此代码遍历树，并按顺序将找到的每个项填充到队列中。

### 任务 5：实现 IEnumerator<T> 和 IEnumerator 方法

- 1. 在类定义中，右键单击 **IEnumerator**，指向 **实现接口**，然后单击 **显式实现接口**。

Visual Studio 将为 **IEnumerator<T>**、**IEnumerator** 和 **IDisposable** 接口公开的方法和属性生成存根。

- 2. 找到 **Current** 属性。

此属性应返回从队列中移除的最后一个 **TItem** 对象。

- 3. 在 **Current** 属性的 **get** 访问器中，使用执行以下操作的代码替换现有代码：

- a. 如果 **enumData** 成员为 **null**，则引发新的 **InvalidOperationException** 异常，消息为 "在调用 Current 之前使用 MoveNext"。

- b. 返回 **currentItem** 成员的值。

- 4. 找到 **MoveNext** 方法。该方法不接受参数并返回布尔值。

**MoveNext** 方法应确保内部队列已初始化，从内部队列中检索下一项，然后将其存储在 **currentItem** 属性中。如果操作成功，该方法返回 **true**，否则返回 **false**。

- 5. 在 **MoveNext** 方法中，使用执行以下操作的代码替换现有代码：

- a. 如果 **enumData** 对象为 **null**，则创建一个新的队列对象，然后调用 **Populate** 方法，将新的 **queue** 对象和 **currentData** 成员作为参数传递给该方法调用。

- b. 如果 **enumData** 对象包含任何值，则检索队列中的第一项，将其存储在 **currentItem** 成员中，然后返回布尔值 **true**。

- c. 在方法末尾，返回布尔值 **false**。

- 6. 找到 **Reset** 方法。该方法不接受参数，也不返回值。

此方法应将枚举器重置为其初始状态。您可以通过使用 **Tree** 对象中的数据重新填充内部队列来实现此目的。

- 7. 在 Reset 方法中，使用调用 Populate 方法的代码替换现有代码，将 enumData 和 currentData 成员作为参数传递给该方法。

- 8. 生成解决方案并更正任何错误。

### 任务 6：实现 IDisposable 接口

- 1. 在 TreeEnumerator 类中，找到 Dispose 方法。该方法不接受参数，也不返回值。

该方法应释放该类，放弃任何如果不显式释放可能无法被回收的资源，例如文件流和数据库连接。

> 注意：Queue 对象不实现 IDisposable 接口，因此您将使用 TreeEnumerator 类的 Dispose 方法来清除队列中的任何数据。

- 2. 在 Dispose 方法中，使用清除 enumQueue 队列对象的代码替换现有代码。

> 提示：使用 Queue 类的 Clear 方法来清空 Queue 对象。

- 3. 生成解决方案并更正任何错误。

### 任务 7：修改 Tree 类以返回 TreeEnumerator 对象

- 1. 在任务列表中，找到“TODO - 更新 Tree 类以返回 TreeEnumerator 类”任务，然后双击此任务。

此任务位于 Tree 类中。

- 2. 删除注释。在 GetEnumerator 方法中，使用创建并初始化新 TreeEnumerator 对象的代码替换现有代码。将 Item 类型指定为类型参数，并将当前对象作为参数传递给 TreeEnumerator 构造函数。返回创建的 TreeEnumerator 对象。

- 3. 生成解决方案并更正任何错误。

