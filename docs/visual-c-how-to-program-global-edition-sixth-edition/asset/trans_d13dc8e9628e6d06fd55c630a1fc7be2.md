

- LINQ 提供程序是一组实现 LINQ 操作并使程序能够与数据源交互的类，用于执行排序、分组和筛选元素等任务。

## 第 9.2 节 使用 LINQ 查询 int 值数组

- 迭代语句关注遍历元素的过程。LINQ 指定所选元素必须满足的条件，而非获得结果所需的步骤。

- System.Linq 命名空间包含 LINQ to Objects 的类。

### 第 9.2.1 节 from 子句

- from 子句指定范围变量和要查询的数据源。范围变量表示数据源中的每个项目（一次一个）。

### 第 9.2.2 节 where 子句

- 如果 where 子句中的条件对某个元素求值为 true，则该元素将包含在结果中。

### 第 9.2.3 节 select 子句

- select 子句指定一个表达式，用于确定结果中出现的值。

### 第 9.2.4 节 遍历 LINQ 查询的结果

- foreach 语句可以遍历任何实现 IEnumerable<T> 的对象。

### 第 9.2.5 节 orderby 子句

- orderby 子句根据一个或多个表达式对结果子句进行排序，默认按升序排列。结果也可以使用 descending 修饰符按降序排序。

### 第 9.2.6 节 接口 IEnumerable<T>

- 大多数 LINQ 查询返回实现 IEnumerable<T> 接口的对象。

- C# 接口描述可用于与对象交互的成员。

- IEnumerable<T> 接口描述任何可被迭代的对象的功能，因此提供按顺序访问每个元素的方法。

- 实现接口的类必须定义接口中的每个成员。

- 数组和泛型集合实现 IEnumerable<T> 接口。

## 第 9.3 节 使用 LINQ 查询 Employee 对象数组

- LINQ 可用于任何数据类型的集合。

### 第 9.3.2 节 按多个属性对 LINQ 查询结果进行排序

- orderby 子句可以根据逗号分隔列表中指定的多个表达式对结果进行排序。

### 第 9.3.3 节 Any、First 和 Count 扩展方法

- 如果应用其上的查询中至少有一个元素，Any 方法返回 true；否则返回 false。

- First 方法返回应用其上的查询的第一个元素。在调用 First 之前，应检查查询结果是否非空。

- Count 方法返回应用其上的查询中的元素数量。

### 第 9.3.4 节 选择对象的属性

- Distinct 方法从查询结果中删除重复值。

### 第 9.3.5 节 在 LINQ 查询的 select 子句中创建新类型

- 在 select 子句中，可以选择任意数量的属性（投影），并在 new 关键字后的花括号中以逗号分隔列表指定它们，将它们封装在对象中。编译器会自动创建一个具有这些属性的新类，称为匿名类型。

## 第 9.4 节 集合简介

- .NET 集合类提供高效方法来组织、存储和检索数据，而无需了解数据的存储方式。

### 第 9.4.1 节 List<T> 集合

- List<T> 类类似于数组，但提供了更丰富的功能，例如动态调整大小。
- Add 方法将元素追加到 List 的末尾。
- Insert 方法在 List 的指定位置插入新元素。
- Count 属性返回 List 中当前的元素数量。
- 可以像数组一样对列表进行索引，方法是在对象名称后的方括号中放置索引。
- Remove 方法用于删除具有特定值的第一个元素。
- RemoveAt 方法删除指定索引处的元素。
- 如果在 List 中找到元素，Contains 方法返回 true，否则返回 false。
- Capacity 属性指示 List 在不增长的情况下可以容纳多少项。

## 第 9.5 节 使用 LINQ 查询泛型 List 集合

- LINQ to Objects 可以查询 List。

### 第 9.5.1 节 let 子句

- LINQ 的 let 子句创建新的范围变量。如果需要在 LINQ 查询中稍后使用临时结果，这很有用。
- string 类的 StartsWith 方法确定字符串是否以作为参数传递给它的字符串开头。

### 第 9.5.2 节 延迟执行

- LINQ 查询使用延迟执行——仅在访问结果时执行，而不是在创建查询时执行。

### 第 9.5.3 节 扩展方法 ToArray 和 ToList

- 有时您可能希望立即检索结果集合。LINQ 提供扩展方法 ToArray 和 ToList 以实现此目的。

### 第 9.5.4 节 集合初始化器

- 集合初始化器提供方便的语法（类似于数组初始化器）用于初始化集合。

## 术语

- List<T> 类的 Add 方法
- 匿名类型
- IEnumerable<T> 的 Any 扩展方法
- orderby 子句的 ascending 修饰符
- List<T> 类的 Capacity 属性
- 集合初始化器
- List<T> 类的 Contains 方法
- IEnumerable<T> 的 Count 扩展方法
- List<T> 类的 Count 属性
- 声明式编程
- 延迟执行
- orderby 子句的 descending 修饰符
- IEnumerable<T> 的 Distinct 扩展方法
- 动态调整大小
- 使用 LINQ 筛选集合
- IEnumerable<T> 的 First 扩展方法
- LINQ 查询的 from 子句
- IEnumerable<T> 接口
- 命令式编程
- 隐式类型的局部变量
- List<T> 类的 Insert 方法
- insert 方法
- LINQ 查询的 first 子句
- LINQ（语言集成查询）
- LINQ 提供程序
- LINQ to Objects
- List<T> 集合类
- LINQ 查询的 orderby 子句
- 谓词
- 投影
- 查询表达式
- 使用 LINQ 查询
- 范围变量
- List<T> 类的 Remove 方法
- List<T> 类的 RemoveAt 方法
- LINQ 查询的 select 子句
- string 类的 StartsWith 方法
- string 类的 ToUpper 方法
- LINQ 查询的 where 子句

## 自我复习练习

- 9.1 在以下每个语句中填空：
  - a) 使用 List 类的 ______ 属性查找 List 中的元素数量。
  - b) LINQ ______ 子句用于筛选。
  - c) ______ 是专门设计用于存储对象组并提供组织、存储和检索这些对象的方法的类。
  - d) 要将元素添加到 List 的末尾，请使用 ______ 方法。
  - e) 要从 LINQ 查询中仅获取唯一结果，请使用 ______ 方法。

- 9.2 判断以下每项是否正确。如果错误，请解释原因。
  - a) LINQ 查询中的 orderby 子句只能按升序排序。
  - b) LINQ 查询可用于数组和集合。
  - c) List 类的 Remove 方法在特定索引处删除元素。

## 自我复习练习答案

9.1 a) Count. b) where. c) Collections. d) Add. e) Distinct.

9.2 a) 错误。descending 修饰符用于使 orderby 按降序排序。
b) 正确。c) 错误。Remove 删除等于其参数的第一个元素。RemoveAt 在特定索引处删除元素。

## 练习

- 9.3（查询发票对象数组）使用本章示例 ex09_03 文件夹中提供的 Invoice 类创建 Invoice 对象数组。使用图 9.8 所示的示例数据。该类包含四个属性——PartNumber（int 类型）、PartDescription（string 类型）、正在购买的物品数量（int 类型）和 Price（decimal 类型）。对 Invoice 对象数组执行以下查询并显示结果：
  - a) 使用 LINQ 按 PartDescription 对 Invoice 对象进行排序。
  - b) 使用 LINQ 按 Price 对 Invoice 对象进行排序。
  - c) 使用 LINQ 选择 PartDescription 和 Quantity，并按 Quantity 对结果进行排序。

