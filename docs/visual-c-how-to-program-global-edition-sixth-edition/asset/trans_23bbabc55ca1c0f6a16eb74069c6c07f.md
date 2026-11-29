

- j) 使用关键字 _______ 声明实例变量，指定该变量不可修改。
- k) _______ 运算符返回标识符名称的字符串表示形式。
- l) _______ 使您能够定义内置运算符如何与您自己的类型的对象一起工作。
- m) _______ 使您能够向现有类型添加新功能。

### 10.2 假设类 Book 定义了属性 Title、Author 和 Year。使用对象初始化器创建类 Book 的对象并初始化其属性。

## 自测练习答案

10.1 a) public 服务，public 接口。b) 隐藏。c) 析构函数。d) 默认构造函数。e) ToString。f) #。g) static。h) 最小特权原则。i) readonly。j) nameof。k) 运算符重载。l) 扩展方法。

```
10.2 new Book { Title = "Visual C# How to Program", Author = "Deitel", Year = 2017 }
```

## 练习

### 10.3（半球类）创建类 Hemisphere。该类具有一个默认值为 1 的属性 radius。它具有计算半球体积、曲面积和总表面积的只读属性。它具有 radius 的属性。访问器应验证 radius 是大于 0.0 且小于 12.0 的浮点数。编写一个应用来测试类 Hemisphere。

### 10.4（修改类的内部数据表示）将 Fig. 10.5 中的 Time2 类在内部表示时间为午夜以来的秒数，而不是三个整数值 hour、minute 和 second，这是完全合理的。客户端可以使用相同的公共方法和属性来获得相同的结果。修改 Fig. 10.5 中的 Time2 类，将 Time2 实现为午夜以来的秒数，并通过使用 Fig. 10.6 中的相同测试应用来显示对类的客户端不可见任何更改。

### 10.5（贬值类）创建类 DepreciatingValue。使用静态读写属性 AnnualDepreciationRate 存储所有资产的年折旧率。类的每个对象包含一个属性 ValueOfAsset，指示资产的当前值。提供方法 CalculateAnnualDepreciation，通过将 ValueOfAsset 乘以 AnnualDepreciationRate 来计算年折旧——此折旧应从 ValueOfAsset 中扣除。编写一个应用来测试类 DepreciatingValue。创建三个 DepreciatingValue 对象，asset1、asset2 和 asset3，值分别为 $55,000.00、$60,000.00 和 $77,000.00。将 AnnualDepreciationRate 设置为 10%，然后计算年折旧并显示资产的新 ValueOfAsset。然后将 AnnualDepreciationRate 设置为 11%，计算接下来三年的折旧并显示所有三个资产的新值。

### 10.6（增强类 Date）修改 Fig. 10.7 中的类 Date，对实例变量 month、day 和 year 的初始化器值执行错误检查。（类 Date 当前仅验证月和日。）您需要将自动实现的属性 Year 转换为带有关联 Year 属性的实例变量 year。提供方法 NextDay 将天数加 1。Date 对象应始终保持有效数据，并在尝试设置无效值时抛出异常。编写一个应用来测试 NextDay 方法，在循环中每次迭代时显示日期，以说明 NextDay 方法工作正确。测试以下情况：a) 增加到下个月和 b) 增加到下一年。

### 10.7（整数集合）创建类 IntegerSet。每个 IntegerSet 对象可以保存范围 0–100 内的整数。集合由布尔数组表示。如果整数 i 在集合中，则数组元素 a[i] 为 true。如果整数 j 不在集合中，则数组元素 a[j] 为 false。无参数构造函数将数组初始化为“空集”（即数组表示中所有值均为 false 的集合）。

提供以下方法：

- a) 方法 Union 创建一个第三个集合，它是两个现有集合的集合论并集（即，如果第三个集合的数组元素在任一或两个现有集合中为 true，则将其设置为 true；否则，将第三个集合的元素设置为 false）。
- b) 方法 Intersection 创建一个第三个集合，它是两个现有集合的集合论交集（即，如果第三个集合的数组元素在任一或两个现有集合中为 false，则将其设置为 false；否则，将第三个集合的元素设置为 true）。
- c) 方法 InsertElement 将新整数 k 插入集合中（通过将 a[k] 设置为 true）。
- d) 方法 DeleteElement 删除整数 m（通过将 a[m] 设置为 false）。
- e) 方法 ToString 返回一个字符串，其中包含以空格分隔的数字列表形式的集合。仅包含集合中存在的元素。使用 -- 表示空集。
- f) 方法 IsEqualTo 确定两个集合是否相等。

编写一个应用来测试类 IntegerSet。实例化多个 IntegerSet 对象。测试所有方法是否正常工作。

### 10.8（有理数）创建一个名为 Rational 的类，用于执行分数运算。

编写一个应用来测试您的类。使用整数变量表示类的私有实例变量——分子和分母。提供一个构造函数，使该类的对象在声明时可以初始化。构造函数应将分数存储为最简形式。

2/4 等效于 1/2，并将在对象中存储为分子 1 和分母 2。

提供一个带有默认值的无参数构造函数，以防未提供初始化器。提供公共方法来执行以下每个操作（所有计算结果都应存储为最简形式）：

- a) 将两个有理数相加。
- b) 将两个 Rational 数相减。
- c) 将两个 Rational 数相乘。
- d) 将两个 Rational 数相除。
- e) 以 a/b 形式显示 Rational 数，其中 a 是分子，b 是分母。
- f) 以浮点格式显示 Rational 数。（考虑提供格式化功能，使用户能够指定小数点右侧的精度位数。）

### 10.9（超大整数类）创建类 HugeInteger，它使用 40 元素的数字数组来存储每个最多 40 位的整数。提供方法 Input、ToString、Add 和 Subtract。

用于比较 HugeInteger 对象，提供以下方法：IsEqualTo、IsNotEqualTo、IsGreaterThan、IsLessThan、IsGreaterThanOrEqualTo 和 IsLessThanOrEqualTo。每个方法如果两个 HugeInteger 对象之间存在关系则返回 true，否则返回 false。提供方法 IsZero。如果您有雄心，也可提供方法 Multiply、Divide 和 Remainder。

在 Input 方法中，使用字符串方法 ToCharArray 将输入字符串转换为字符数组，然后遍历这些字符来创建您的 HugeInteger。如果您有雄心，提供方法 Multiply、Divide 和 Remainder。[注意：.NET Framework 类库包括用于任意大小整数值的类型 BigInteger。]

### 10.10（井字棋）创建类 TicTacToe，使您能够编写完整应用来玩井字棋游戏。该类包含一个私有的 3×3 整数矩形数组。构造函数应将空棋盘初始化为全 0。允许两名人类玩家。无论第一名玩家在哪里移动，在指定方格中放置 1，无论第二名玩家在哪里移动，放置 2。每次移动必须到空方格。每次移动后，确定游戏是否获胜以及是否平局。如果您有雄心，修改您的应用以让计算机为其中一名玩家移动。另外，允许玩家指定是否想先手或后手。如果您格外有雄心，开发一个在 4×4×4 棋盘上玩三维井字棋的应用。

### 10.11（类 Time2 的扩展方法）使用扩展方法为类 Time2（Fig. 10.5）提供一个 Tick 方法，将时间加一秒。Time2 对象应始终保持一致状态，因此请务必考虑并测试以下情况：

- a) 增加到下一分钟。
- b) 增加到下一小时。
- c) 增加到下一天（即，11:59:59 PM 到 12:00:00 AM）。

### 10.12（增强的复数类）使用重载的 ++ 和 -- 运算符增强类 ComplexNumber（Fig. 10.14），这些运算符使您能够递增或递减复数的实部和虚部。测试您的新重载运算符。

### 10.13（项目：用重载运算符替换 Rational 方法）修改类 Rational（练习 10.8）以声明重载运算符 +、-、* 和 /，或替换类中用于添加、减去、乘以和除以分数的方法。测试您的新重载运算符。

### 10.14（项目：用重载运算符替换 HugeInteger 方法）修改类 HugeInteger（练习 10.9）以声明重载运算符 +、-、==、!=、<、>、<= 和 >=，这些运算符替换类的方法 Add、Subtract、IsEqualTo、IsNotEqualTo、IsGreaterThan、IsLessThan、IsGreaterThanOrEqualTo 和 IsLessThanOrEqualTo。测试您的新重载运算符。如果您有雄心，为乘法 (*)、除法 (/) 和余数 (%) 提供重载运算符。

