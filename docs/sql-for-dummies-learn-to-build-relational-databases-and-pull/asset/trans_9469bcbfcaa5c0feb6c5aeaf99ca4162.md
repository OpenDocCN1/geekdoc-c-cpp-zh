

exclusion from) 一个组，然后使用产生更快结果的技术。带有良好优化器的 DBMS 可能会选择更高效的方法，无论你使用哪个谓词。

IN 关键字在另一个领域也很有价值。如果 IN 是子查询的一部分，该关键字使你能够从两个表中提取信息，以获得无法从单个表中推导的结果。我将在第 12 章详细介绍子查询，但这里有一个示例，展示子查询如何使用 IN 关键字。

假设你想显示过去 30 天内购买了 F-35 产品的所有客户的姓名。客户姓名在 CUSTOMER 表中，销售交易数据在 TRANSACT 表中。你可以使用以下查询：

```
SELECT FirstName, LastName
FROM CUSTOMER
WHERE CustomerID IN
(SELECT CustomerID
FROM TRANSACT
WHERE ProductID = 'F-35'
AND TransDate >= ('CurrentDate - 30') );
```

TRANSACT 表的内部 SELECT 嵌套在 CUSTOMER 表的外部 SELECT 中。内部 SELECT 查找过去 30 天内购买 F-35 产品的所有客户的 CustomerID 编号。外部 SELECT 显示内部 SELECT 检索到的 CustomerID 的所有客户的名和姓。

## LIKE 和 NOT LIKE

你可以使用 LIKE 谓词比较两个字符串以进行部分匹配。如果你不知道要搜索的字符串的确切形式，部分匹配非常有价值。你还可以使用部分匹配来检索表中某个列包含类似字符串的多个行。

要识别部分匹配，SQL 使用两个通配符字符。百分号 (%) 可以代表零个或多个字符的任意字符串。下划线 (_) 代表任何单个字符。表 10-3 提供了一些示例，展示如何使用 LIKE。

| 语句 | 返回的值 |
| --- | --- |
| WHERE Word LIKE 'intern%' | intern |
| | internal |
| | international |
| | internet |
| | interns |
| WHERE Word LIKE '%Peace%' | Justice of the Peace |
| | Peaceful Warrior |
| WHERE Word LIKE 'T_p_' | Tape |
| | Taps |
| | Tipi |
| | Tips |
| | Tops |
| | Type |

NOT LIKE 谓词检索所有不满足部分匹配的行，包括一个或多个通配符字符，如以下示例所示：

```
WHERE Phone NOT LIKE '503%'
```

此示例返回表中电话号码不是以 503 开头的所有行。

![](img/53aa434bb0522d8a751315156b105fa3_234_0.png)

你可能想要搜索包含实际百分号或下划线的字符串。在这种情况下，你希望 SQL 将百分号解释为百分号，而不是通配符字符。你可以通过在希望 SQL 按字面意思处理的字符之前键入转义字符来进行此类搜索。你可以选择任何字符作为转义字符，只要该字符不出现在你要测试的字符串中，如以下示例所示：

```
SELECT Quote
FROM BARTLETT'S
WHERE Quote LIKE '20%%'
ESCAPE '#' ;
```

% 字符由前面的 # 符号转义，因此该语句将此符号解释为百分号，而不是通配符。你可以以同样的方式“转义”下划线——或转义字符本身。例如，前面的查询将在《巴特莱特名言集》中找到以下引语：

```
20 % of the salespeople produce 80% of the results.
```

该查询还将找到以下内容：

```
20%
```

## SIMILAR

SQL:1999 添加了 SIMILAR 谓词，它提供了一种比 LIKE 谓词更强大的查找部分匹配的方法。使用 SIMILAR 谓词，你可以将字符串与正则表达式进行比较。例如，假设你正在搜索软件兼容性表的 OperatingSystem 列，以查找 Microsoft Windows 兼容性。你可以构建如下 WHERE 子句：

```
WHERE OperatingSystem SIMILAR TO
'('Windows '(3.1|95|98|ME|CE|NT|2000|XP|Vista|7|8))'
```

此谓词检索包含任何指定 Microsoft 操作系统的所有行。

## NULL

NULL 谓词查找所选列值为 null 的所有行。在第 8 章的 FOODS 表中，几行在 Carbohydrate 列中具有 null 值。你可以使用如下语句检索它们的名称：

```
SELECT (Food)
FROM FOODS
WHERE Carbohydrate IS NULL ;
```

此查询返回以下值：

```
Beef, lean hamburger
Chicken, light meat
Opossum, roasted
Pork, ham
```

如你所料，包含 NOT 关键字会反转结果，如以下示例所示：

```
SELECT (Food)
FROM FOODS
WHERE Carbohydrate IS NOT NULL ;
```

此查询返回表中的所有行，除了前一个查询返回的四行之外。

![](img/53aa434bb0522d8a751315156b105fa3_236_0.png)

语句 Carbohydrate IS NULL 与 Carbohydrate = NULL 不同。为了说明这一点，假设在 FOODS 表的当前行中，Carbohydrate 和 Protein 都是 null。基于这一事实，你可以得出以下结论：

- Carbohydrate IS NULL 为 True。
- Protein IS NULL 为 True。
- Carbohydrate IS NULL AND Protein IS NULL 为 True。
- Carbohydrate = Protein 是 unknown。
- Carbohydrate = NULL 是非法表达式。

在比较中使用关键字 NULL 是没有意义的，因为答案始终返回为 unknown。

尽管 Carbohydrate 和 Protein 具有相同的（null）值，为什么 Carbohydrate = Protein 被定义为 unknown？因为 NULL 简单地意味着“我不知道”。你不知道 Carbohydrate 是什么，也不知道 Protein 是什么；因此你不知道那些（未知）值是否相同。也许 Carbohydrate 是 37，Protein 是 14，或者 Carbohydrate 是 93，Protein 也是 93。如果你既不知道碳水化合物值，也不知道蛋白质值，就无法说两者是否相同。

## ALL, SOME, ANY

数千年前，希腊哲学家亚里士多德制定了一套逻辑系统，成为西方许多思想的基础。这种逻辑的精髓在于从一组已知为真的前提出发，对这些前提应用有效的运算，从而得出新的真理。此过程的示例如下：

- 前提 1：所有希腊人都是人类。
- 前提 2：所有人都是必死的。
- 结论：所有希腊人都是必死的。

另一个示例：

*前提 1：* 有些希腊人是女性。
*前提 2：* 所有女性都是人类。
*结论：* 有些希腊人是人类。

为了举例第三个例子，让我以略有不同的方式陈述第二个例子中相同的逻辑思想：

如果有些希腊人是女性且所有女性都是人类，那么有些希腊人是人类。

第一个例子在两个前提中都使用了全称量词 ALL，使你能够在结论中对所有希腊人做出可靠的推论。第二个例子在一个前提中使用了存在量词 SOME，使你能够对结论中的一些希腊人做出推论。第三个例子使用了存在量词 ANY（它是 SOME 的同义词），以得出与第二个例子相同的结论。

看看 SOME、ANY 和 ALL 如何在 SQL 中应用。

考虑棒球统计中的一个例子。棒球是一项体力要求很高的运动，尤其是对投手而言。投手在比赛中必须从投手丘向本垒板投掷 90 到 150 次棒球。这种努力可能令人筋疲力尽，如果（如常见情况）投手在比赛结束前变得无效，则必须由一名后援投手替换他。投完整场比赛是一项杰出的成就，无论这种努力是否带来胜利。

## ANY 可能具有歧义

原始 SQL 使用单词 ANY 进行存在量化。这种用法被证明令人困惑且容易出错，因为英语中 any 的表示有时是全称的，有时是存在的：

- “你们中有人知道贝克街在哪里吗？”
- “我能吃的热狗比你们中任何人都多。”

第一个句子可能是在询问是否至少有一个人知道贝克街在哪里；这里 any 用作存在量词。然而，第二个句子是一句自夸，表示我能吃的热狗比你们所有人中最大胃的人能吃的还要多。在这种情况下，any 用作全称量词。

因此，对于 SQL-92 标准，开发人员保留了单词 ANY 以与早期产品兼容，但也添加了单词 SOME 作为一个不那么令人困惑的同义词。SQL 继续支持这两个存在量词。

