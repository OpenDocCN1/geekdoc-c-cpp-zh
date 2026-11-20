
与数组 candidatesName 对应的参数。本质上，此方法为：

```java
public static void getCandidatesName(Scanner inp,
String[] cNames)
{
int i;

for (i = 0; i < cNames.length; i++)
cNames[i] = inp.next();
}
```

调用此方法后，用于保存数据的数组如图 14-17 所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_961_0.png)

图 14-17 读取候选人姓名后的数组 candidatesName、votesByRegion 和 totalVotes

## 方法 sortCandidatesName

此方法使用选择排序算法对数组 candidatesName 进行排序。此方法只有一个参数：与数组 candidatesName 对应的参数。本质上，此方法为：

```java
public static void sortCandidatesName(String[] cNames)
{
int i, j;
int min;
String temp;

//selection sort
for (i = 0; i < cNames.length - 1; i++)
{
min = i;

for (j = i + 1; j < cNames.length; j++)
if (cNames[j].compareTo(cNames[min]) < 0)
min = j;
temp = cNames[i];
cNames[i] = cNames[min];
cNames[min] = temp;
}
}
```

调用此方法后，数组如图 14-18 所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_962_0.png)

图 14-18 对名称排序后的数组 candidatesName、votesByRegion 和 totalVotes

## 处理投票数据

处理投票数据非常简单。文件 voteData.txt 中的每个条目均采用以下形式：

```
candidatesName regionNumber numberOfVotesForTheCandidate
```

处理投票数据的一般算法如下。

对于文件 voteData.txt 中的每个条目：

- 1. 获取 `candidatesName`、`regionNumber` 和 `numberOfVotesForTheCandidate`。
- 2. 找到与该候选人对应的数组 `candidatesName` 中的行号。这将给出该候选人在数组 `votesByRegion` 中的对应行号。
- 3. 找到与该 `regionNumber` 对应的数组 `votesByRegion` 中的列号。
- 4. 通过添加 `numberOfVotesForTheCandidate` 来更新数组 `votesByRegion` 中的相应条目。

步骤 2 要求我们搜索数组 `candidatesName` 以找到特定候选人的位置，即行号。因为数组 `candidatesName` 已排序，我们可以使用二分查找算法来找到特定候选人对应的行号。因此，程序还包含方法 `binSearch` 来在数组 candidatesName 上实现二分查找算法。我们将稍后编写方法 binSearch 的定义。首先，我们讨论如何更新数组 votesByRegion。

假设三个数组如图 14-19 所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_963_0.png)

图 14-19 数组 candidatesName、votesByRegion 和 totalVotes

进一步假设从输入文件读取的下一个条目为：

```
Donald 2 35
```

接下来，我们定位前面网格中与该候选人对应的行。要查找该行，我们在数组 candidatesName 中搜索与该名称对应的行。现在 Donald 在数组 candidatesName 中对应行号 2，如图 14-20 所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_963_1.png)

图 14-20 Donald 和 region = 2 的位置

要处理此条目，我们访问数组 votesByRegion 的行号 2。因为 Donald 来自地区 2 的 35 票，我们访问行号 2 和列号 1，即 votesByRegion[2][1]，并通过向其先前值添加 35 来更新此条目。以下语句完成此操作：

```
votesByRegion[2][1] = votesByRegion[2][1] + 35;
```

处理此条目后，三个数组如图 14-21 所示。

![](img/385f0ac1812333f7bf8ea10e955cbe13_964_0.png)

图 14-21 处理条目 Donald 2 35 后的数组 candidatesName、votesByRegion 和 totalVotes

我们现在描述方法 binSearch 和方法 processVotes 来处理投票数据。

## 方法 binSearch

此方法在数组 candidatesName 上实现二分查找算法。它与方法 binarySearch 类似。其定义为：

```java
public static int binSearch(String[] cNames, String name)
{
   int first, last;
   int mid = 0;

   boolean found;

   first = 0;
   last = cNames.length - 1;
   found = false;

   while (first <= last && !found)
   {
      mid = (first + last) / 2;
      if (cNames[mid].equals(name))
          found = true;
      else if (cNames[mid].compareTo(name) > 0)
          last = mid - 1;
      else
          first = mid + 1;
   }

   if (found)
       return mid;
   else
       return -1;
}
```

## 方法 processVotes

此方法处理投票数据。显然，此方法必须能够访问数组 candidatesName 和 votesByRegion 以及输入文件 voteData.txt。因此，此方法有三个参数：一个用于访问输入文件 voteData.txt 的参数，一个与数组 candidatesName 对应的参数，以及一个与数组 votesByRegion 对应的参数。此方法的定义为：

```java
public static void processVotes (Scanner inp,
    String[] cNames,
    int[][] vbRegion)
{
    String candName;
    int region;
    int noOfVotes;
    int loc;

    while (inp.hasNext())
    {
        candName = inp.next();
        region = inp.nextInt();
        noOfVotes = inp.nextInt();

        loc = binSearch(cNames, candName);

        if (loc != -1)
        vbRegion[loc][region - 1] =
        vbRegion[loc][region - 1] + noOfVotes;
    }
}
```

## 计算总票数（方法 addRegionsVote）

处理投票数据后，下一步是计算每个候选人的总票数。假设处理投票数据后，数组如图 14-22 所示。

| candidatesName | votesByRegion | totalVotes |
|---|---|---|
| [0] Ashley | [0] 23 [1] 89 [2] 0 [3] 160 | [0] 0 |
| [1] Danny | [0] 25 [1] 71 [2] 89 [3] 97 | [1] 0 |
| [2] Donald | [0] 110 [1] 158 [2] 0 [3] 0 | [2] 0 |
| [3] Kia | [0] 134 [1] 112 [2] 156 [3] 0 | [3] 0 |
| [4] Mickey | [0] 56 [1] 63 [2] 67 [3] 89 | [4] 0 |
| [5] Peter | [0] 207 [1] 56 [2] 0 [3] 46 | [5] 0 |

图 14-22 处理投票数据后的数组 candidatesName、votesByRegion 和 totalVotes

计算每个候选人获得的总票数后，三个数组如图 14-23 所示。

| candidatesName | votesByRegion | totalVotes |
|---|---|---|
| [0] Ashley | [0] 23 [1] 89 [2] 0 [3] 160 | [0] 272 |
| [1] Danny | [0] 25 [1] 71 [2] 89 [3] 97 | [1] 282 |
| [2] Donald | [0] 110 [1] 158 [2] 0 [3] 0 | [2] 268 |
| [3] Kia | [0] 134 [1] 112 [2] 156 [3] 0 | [3] 402 |
| [4] Mickey | [0] 56 [1] 63 [2] 67 [3] 89 | [4] 275 |
| [5] Peter | [0] 207 [1] 56 [2] 0 [3] 46 | [5] 309 |

图 14-23 计算每个候选人获得的总票数后的数组 candidatesName、votesByRegion 和 totalVotes

要计算每个候选人获得的总票数，我们将 votesByRegion 数组中每一行的内容相加，并将总和存储在 totalVotes 数组的相应行中。这是由方法 addRegionsVote 完成的，该方法将在接下来描述。

方法 addRegionsVote 计算每个候选人获得的总票数。此方法必须能够访问数组 votesByRegion 和 totalVotes。此方法有两个参数：一个与数组 votesByRegion 对应的参数，以及一个与数组 totalVotes 对应的参数。此方法的定义为：

```java
public static void addRegionsVote(int[][] vbRegion, int[] tVotes)
{
    for (int i = 0; i < tVotes.length; i++)
        for (int j = 0; j < vbRegion[0].length; j++)
            tVotes[i] = tVotes[i] + vbRegion[i][j];
}
```

接下来将描述其余方法以获得所需的输出。

## 方法 printHeading

方法 printHeading 输出输出的前四行，因此它包含某些输出语句。此方法的定义为：

```java
public static void printHeading()
{
    System.out.println("\n\n\n\n---------Election Results");
    System.out.println("--------------------------------------");
    System.out.print("\nCandidate");
    System.out.print("\nName Votes Region1 Region2 ");
    System.out.print("Region3 Region4 Total");
    System.out.println("\n---- ------ ------- ------- ");
    System.out.println("------- ------- -------");
}
```

## 方法 printResults

方法 printResults 输出输出的其余行。显然，此方法必须能够访问每个数组。（注意每个数组具有相同的行数。）因此，此方法有三个参数。假设参数 cNames 对应 candidatesName，参数 vbRegion 对应 VotesByRegion，参数 tVotes 对应 totalVotes。

进一步假设变量 sumVotes 保存选举的总票数，变量 largestVotes 保存候选人获得的最大票数，变量 winLoc 保存数组 candidatesName 中获胜候选人的索引。此方法的算法为：

- 1. 将 sumVotes、largestVotes 和 winLoc 初始化为 0。
- 2. 对于每个数组中的每一行：
  - a. if(largestVotes < tVotes[i])
    {
        largestVotes = tVotes[i];
        winLoc = i;
    }
  - b. sumVotes = sumVotes + tVotes[i];
  - c. 输出每个数组中相应行的数据。
- 3. 输出输出的最终行。
