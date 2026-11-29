

### 11.5 注释：丢失卡片（Lost Card）

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_320_0.png)

丢失卡片？你以为自己在编写 SAS 程序，而不是在玩纸牌游戏。如果你记得计算机程序和数据的输入曾经是通过在计算机卡片上穿孔来实现的，这条注释就更容易理解了。丢失卡片意味着 SAS 期望再读到一行（或一张卡片）的数据，但没有找到。

如果你为每个观测读取多行数据，那么丢失卡片可能意味着你的数据有缺失行或重复行。如果你为每个观测读取两行数据，那么 SAS 会期望数据文件中的行数是偶数。如果行数是奇数，你就会收到丢失卡片的消息。要定位缺失或重复的行往往很困难，尤其是当数据文件很大时。打印出 SAS 数据集，并仔细校对数据文件，有助于找出问题所在。

**示例** 下面的例子展示了当数据缺少一行时会发生什么。原始数据给出了每个城市 7 月的常年最高和最低气温以及历史最高和最低气温记录，但最后一个城市缺少一行数据：

Nome AK
55 44
88 29
Miami FL
90 75
97 65
Raleigh NC
88 68

下面是读取这些数据的程序的 SAS 日志，每个观测读取三行：

```
1 DATA highlow;
2 INFILE 'c:\MyRawData\Temp81.dat';
3 INPUT City $ State $ / NormalHigh NormalLow / RecordHigh RecordLow;
NOTE: The infile 'c:\MyRawData\Temp81.dat' is:
     File Name=c:\MyRawData\Temp81.dat,
     RECSM=V, LRECL=256
     NOTE: LOST CARD.
     City=Raleigh State=NC NormalHigh=88 NormalLow=68 RecordHigh=. RecordLow=.
     _ERROR_=1 _N_=3
     NOTE: 8 records were read from the infile 'c:\MyRawData\Temp81.dat'.
          The minimum record length was 5.
          The maximum record length was 10.
     NOTE: The data set WORK.HIGHLOW has 2 observations and 6 variables.
     NOTE: DATA statement used (Total process time):
           real time          0.03 seconds
           cpu time           0.03 seconds
```

在这种情况下，你会得到丢失卡片的注释，并且 SAS 会打印出它为该缺失数据的观测所读取的数据值。从日志中可以看到，SAS 从文件中读取了 8 条记录，但 SAS 数据集只有 2 个观测。那个不完整的观测没有被包含进去。

**示例** 在出现丢失卡片注释的同时还出现其他消息，这是非常常见的。无效数据注释就是丢失卡片常见的副产品。如果温度数据中缺少第二行，那么你就会得到无效数据，因为 SAS 会试图把 Miami FL 当作 Nome AK 的历史最高和最低气温记录来读取。

```
Nome AK
88 29
Miami FL
90 75
97 65
Raleigh NC
88 68
105 50
```

下面是显示无效数据注释的 SAS 日志：

```
NOTE: Invalid data for RecordHigh in line 3 1-5.
NOTE: Invalid data for RecordLow in line 3 7-8.
RULE: ----+----1----+----2----+----3----+----4----+----5----+----6----+7
3
City=Nome State=AK NormalHigh=88 NormalLow=29 RecordHigh=. RecordLow=.
_ERROR_=1 _N_=1
```

**示例** 除了得到丢失卡片注释之外，还常常会出现一条提示，说明 INPUT 语句读取时越过了行尾。如果你像下面的例子那样漏掉了文件中的最后一个数字，那么你就会同时得到这两条注释：

```
Nome AK
55 44
88 29
Miami FL
90 75
97 65
Raleigh NC
88 68
105
```

当程序使用列表式输入时，SAS 会试图转到下一行去获取最后一个变量的数据。由于已经没有下一行数据了，你就会得到丢失卡片的注释。

```
NOTE: LOST CARD.
City=Raleigh State=NC NormalHigh=88 NormalLow=68 RecordHigh=105 RecordLow=. _ERROR_=1 _N_=3
NOTE: 9 records were read from the infile
'C:\MyRawData\Temp3.dat',
The minimum record length was 3,
The maximum record length was 10.
NOTE: SAS went to a new line when INPUT statement reached past the end of a line.
NOTE: The data set WORK.HIGHLOW has 2 observations and 6 variables.
```

### 11.6 注释：无效数据（Invalid Data）

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_322_0.png)

典型的 SAS 新用户看到无效数据注释时，往往会直接忽略它，或许还希望它会自行消失。考虑到这条消息本身表述明确，只要你懂得如何阅读它就很容易理解，这实在有些讽刺。

**解读这条消息** 当 SAS 无法从原始数据文件中读取数据，因为数据与 INPUT 语句不一致时，就会出现无效数据注释。这条注释几乎总是意味着有问题。例如，一个常见的错误是输入字母 O 而不是数字 0。如果该变量是数值型的，那么 SAS 就无法解释字母 O。对此，SAS 会做两件事：它把该变量的值设为缺失，并针对有问题的观测打印出类似这样的消息：

```
① NOTE: Invalid data for IDNumber in line 8 1-5.
② RULE:----+----1----+----2----+----3----+----4----+----5----+----6----+----7
③ 8       007  James Bond    SA341
④ IDNumber=.  Name=James Bond  Class=SA  Q1=3 Q2=4 Q3=1  _ERROR_=1 _N_=8
```

- 1. 第一行告诉你问题出现在哪里。具体来说，它指出了 SAS 卡住的变量名，以及 SAS 试图读取的原始数据文件的行号和列位置。在本例中，错误发生在 SAS 试图从输入文件第 8 行的第 1 至第 5 列读取名为 IDNumber 的变量时。
- 2. 下一行是一把以列为增量的标尺。数字 1 标记第 10 列，2 标记第 20 列，依此类推。在标尺下方，SAS 会输出实际的原始数据行，这样你就可以亲眼看到那个捣乱的小家伙。以标尺为参照，你可以数到出问题的那一列。此时你可以把实际的原始数据与你的 INPUT 语句进行对照，错误通常就一目了然了。IDNumber 的值本应是 0-0-7，但查看实际数据行你会发现，一个粗心的打字员把数字 0 打成了字母 O，变成了 0-O-7。这样的错误在你看来也许微不足道，但你很快就会发现，计算机在细节上挑剔得无可救药。
- 3. 仿佛这还不够，SAS 还会再打印一条信息：SAS 读取到的该观测中每个变量的值。在本例中，你可以看到 IDNumber 等于缺失，Name 等于 James Bond，等等。行末会出现两个自动变量：_ERROR_ 和 _N_。如果该观测存在数据错误，_ERROR_ 变量的值为 1，否则为 0。在无效数据注释中，_ERROR_ 始终等于 1。自动变量 _N_ 表示 SAS 循环执行 DATA 步的次数。

**不可打印字符** 有时无效数据中包含不可打印的字符。在这种情况下，SAS 会以十六进制格式向你显示原始数据。

```
NOTE: Invalid data for IdNumber in line 10 1-5.
RULE: ----+----1----+----2----+----3----+----4----+----5----+----6----+----7----+----8
1 CHAR .. Indiana Jones PI83.
2 ZONE 202224666666246667253432222222222222222222222222222222222222222222222222222222
3 NUMR E30009E491B10AFE53000983E000000000000000000000000000000000000000000000000000000
IdNumber=. Name=Indiana Jones Class=PI Q1=8 Q2=3 Q3=. _ERROR_=1 _N_=10
```

- 1. 与前面一样，SAS 会打印包含无效数据的那一行原始数据。
- 2. 在原始数据行的正下方，SAS 会打印两行包含该数据十六进制等价形式的内容。要读懂它，你并不需要理解十六进制数值。SAS 之所以这样打印数据，是因为通常的 10 个数字和 26 个字母不足以唯一表示所有计算机符号。十六进制用两个字符来表示每个符号。要读取十六进制，请从第一行（标记为 ZONE）取一个数字，再与第二行（标记为 NUMR）中对应的数字组合起来。在本例中，一个制表符混入了第 2 列，在数据行中它看起来像一个无害的句点。然而在十六进制中，制表符显示为 09，而第 1 列中真正的句点在十六进制中是 2E。¹

**可能的原因** 收到无效数据注释的常见原因包括

- 本应为数值的字段中出现了字符值（包括用字母 O 代替数字 0）
- 忘记指定某个变量为字符型（SAS 会假定它是数值型）
- 列位置指定不正确，导致数值数据中夹有空格
- 列表式输入中连续出现两个句点且中间没有空格
- 列表式输入中缺失数据没有用句点标记，导致 SAS 读取了下一个数据值
- 数值数据中含有制表符、回车换行符或换页符等特殊字符
- 使用了错误的输入格式，例如用 MMDDYY. 代替 DDMMYY.
- 用日期输入格式读取无效日期（例如 9 月 31 日）

**双问号输入格式修饰符** 有时你确实会遇到无效数据，而且对此无能为力。你知道数据是坏的，你只是希望 SAS 直接把这些值设为缺失，而不要用一堆注释塞满你的日志。在这些时候，你可以使用 ?? 输入格式修饰符。?? 输入格式修饰符会抑制无效数据注释，并防止自动变量 _ERROR_ 被设为 1。只需把这两个问号插入到有问题的变量名之后、任何输入格式或列位置指定之前即可。例如，为了避免前面针对变量 IdNumber 的无效数据注释，你可以这样在 INPUT 语句中添加 ??：

```
INPUT IdNumber ?? 1-5 Name $ 6-18 Class $ 20-21 Q1 22 Q2 23 Q3 24;
```

¹ 在 z/OS 中，制表符的十六进制表示为 05。

