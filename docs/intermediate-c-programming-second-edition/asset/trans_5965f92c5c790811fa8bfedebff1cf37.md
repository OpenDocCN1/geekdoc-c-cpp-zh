

false，以便先前的单元格可以选择不同的值。你注意到第214-227行与第230页的move函数具有相似的结构吗？move函数调用nextDistance函数来确定进入邻居单元格是否可以缩短邻居到起点的距离。guessFillHelper函数调用isValidFill来确定填充此单元格是否违反任何规则。

```
static bool guessFillHelper(Sudoku * sud, int row, int col)
{
    bool foundCell = false;
    int findrow = row;
    int findcol = col;
    while ((foundCell == false) && (findrow < 9) && (findcol < 9))
    {
        if ((sud -> cells[findrow][findcol]) == '0') // not assigned
            foundCell = true;
        else
        {
            findcol ++;
            if (findcol == 9)
            {
                findrow ++;
                findcol = 0;
            }
        }
    }
    if (foundCell == false) // all cells filled
    {
        sud -> filled = 81;
        return true;
    }
    for (int allow = 1; allow <= 9; allow ++)
    {
        if ((sud -> allowed[findrow][findcol][allow]) == true)
        {
            char val = allow + '0';
            if (isValidFill(sud, findrow, findcol, val) == true)
            {
                sud -> cells[findrow][findcol] = val;
                if (guessFillHelper(sud, findrow, findcol) == true)
                {
                    return true;
                }
                sud -> cells[findrow][findcol] = '0'; // guess wrong, reset
            }
        }
    }
    return false;
}
```

The isValidFill function is relatively straightforward. The function checks whether the same value has been used in the same row, the same column, or the same block. If the value has already been used, this function returns false. If this value has not been used, function returns true at the end.

```
220 static bool isValidFill(Sudoku * sud, int row, int col, char val)
221 {
222 for (int colcnt = 0; colcnt < 9; colcnt ++)
223 {
224 if (colcnt != col)
225 {
226 if (sud-> cells[row][colcnt] == val) // already used
227 { return false; }
228 }
229 }
230 for (int rowcnt = 0; rowcnt < 9; rowcnt ++)
231 {
232 if (rowcnt != row)
233 {
234 if (sud -> cells[rowcnt][col] == val)
235 { return false; }
236 }
237 }
238 int rowstart = (row / 3) * 3;
239 int colstart = (col / 3) * 3;
240 for (int rowcnt = rowstart; rowcnt < rowstart + 3; rowcnt ++)
241 {
242 for (int colcnt = colstart; colcnt < colstart + 3; colcnt ++)
243 {
244 if ((rowcnt != row) && (colcnt != col))
245 {
246 if (sud -> cells[rowcnt][colcnt] == val)
247 { return false; }
248 }
249 }
250 }
251 return true;
252 }
```

数独是另一个可以“自然”使用递归的示例。数独满足第13章中解释的递归的三个基本属性。数独具有重复模式，因为每个单元格都必须遵循相同的规则。变化发生是因为单元格被逐渐填充。当所有单元格都填充时，满足停止条件。

## 25.4 设计决策

本节解释了思考过程，以便读者理解本解决方案中考虑的因素。本章解释了示例解决方案为何以这种方式编写。鼓励读者审查这些理由，并判断作者是否做出了合理的决策。

决定是选择清晰性而非效率。程序执行许多冗余计算。例如，fillSudoku在每个单元格填充后调用removeUsed。如果仅在所有已知值都填充后才调用removeUsed，则效率更高。这个示例解决方案相反地多次调用removeUsed，因为我们相信这样做可以提高清晰性。读者可以在一个单元格填充后调用其他单元格中选项的变化。

编写数独解决方案时，一个重要的问题是如何跟踪进度状态。所需的最少数据是81个单元格中存储的数字。因此，唯一需要的属性是一个名为cells的9 x 9数字数组。可以创建另一个9 x 9的true或false数组，以指示单元格的值是否已确定。所展示的解决方案不使用第二个数组；相反，解决方案使用零来指示单元格的值尚未分配。原因是有效解只能使用1到9之间的数字。因此，很容易选择一个无效值（即0）来指示单元格是否未分配。如果使用另一个数组，程序在为单元格分配值时需要更新两个数组。当两个属性相关时，保持它们一致很重要。由于可以使用一个属性（值为零或1到9）来生成另一个属性（false或true），我们决定不创建false或true数组，目的是防止不一致。请注意，节省内存不是考虑因素，因为81个false或true数组只需要一小块内存。

如果9 x 9数组是跟踪进度所需的唯一数据，那么甚至没有必要创建Sudoku结构。参考解决方案创建Sudoku是因为它有额外的属性：filled和allowed。两者都可以从cells推导出来。为什么解决方案有这两个额外属性？随着更多单元格被填充，这两个属性的值会发生变化。如果Sudoku没有这两个属性，则需要多次计算它们的值，这种计算会明显减慢程序速度。然而，我们已经说过效率不是主要考虑因素。有一个比效率更重要的原因：这两个属性可以用来跟踪程序的进度。如果filled为81，则所有单元格都已填充，程序可以停止。allowed数组的元素可用于确定每个单元格可用的值。这两个属性还可以帮助读者跟踪程序的进度。因此，尽管这两个属性可以从cells推导出来，但它们可以在程序中使用。

Sudoku结构有两个9 x 9数组，分别用于cells和allowed。cells的每个元素是'0'到'9'之间的整数（'0'表示未分配）。allowed的每个元素是一个数组，指示1到9之间的数字是否已被使用。是否最好创建另一个名为Cell的结构，并使Sudoku包含9 x 9个Cell？为什么示例解决方案不创建Cell结构？每个Cell对象只有两个属性（如果已确定则为值，以及存储允许值的数组）。创建Cell结构的优势不明显。允许值的列表取决于同一行、同一列和同一块中其他单元格存储的值。因此，允许数字的列表取决于多个单元格，应该是Sudoku的属性，而不是Cell的属性。如果Cell对象只有一个用于存储整数的属性，则没有必要创建Cell结构。

何时更新属性？显然，在从文件读取输入时应更新cells。其他属性用于解决方案。它们可以在解决方案开始时更新。也可以在createSudoku函数中更新，如程序所示。该程序在createSudoku函数中更新filled和allowed，原因有几点。首先，更新这两个属性需要遍历cells。createSudoku函数已经遍历了cells。其次，在createSudoku中更新filled和allowed反映初始状态，使这两个属性与cells保持一致。更新filled和allowed是为了为求解游戏做准备。读者可能会发现，在guessFillHelper的递归解决方案中没有更新filled和allowed。如前所述，filled和allowed可以从cells推导出来。当在guessFillHelper（第221行和第224行）中更新cells时，有必要更新filled和allowed以保持一致。更新它们需要额外代码，并使程序更复杂。更重要的是，filled用于终止递归（第209-213行），allowed用于控制考虑哪些值（第214-227行）。如果在allowed同时被使用时对其进行更新，就会产生混淆（对计算机和读者而言）。递归解决方案需要在解决方案猜测某些单元格时增加filled。如果任何猜测不正确，解决方案需要减少filled。在递归期间保持filled一致是不必要的复杂。因此，guessFillHelper不更新filled或allowed。

## 25.5 网络通信

本节解释了如何利用来自https://www.kaggle.com/bryanpark/sudoku的一百万个数独谜题。这些谜题存储在一个超过150MB的单一文件中。我们将不将它们保存在一百万个文件中，而是将它们保留在原始文件中。此外，我们将不共享这个大文件，而是创建一个可以通过互联网选择并发送其中一个谜题的程序。另一个计算机程序读取谜题，求解它，并通过互联网发送结果。

互联网从根本上改变了我们的日常生活。通过互联网，人们可以购物、分享照片、阅读新闻、观看电影，以及做更多事情。互联网可以被视为一种电话系统。互联网很复杂，许多组件使用特定协议为不同目的相互通信。对于互联网，协议可以被视为一种“语言”（如英语、法语、日语、韩语、意大利语、中文、阿拉伯语或西班牙语）。如果两台机器使用相同的协议，它们就可以通信，类似于两个人说同一种语言的情况。协议可以指定可以交换的数据类型（如文本、照片、视频和声音）、格式、目的以及对数据执行的操作。互联网是分层构建的。在最底层，电信号通过电线或无线信道传输。这些信号可以被视为类似/k/或/ʌ/的语音符号。信号被转换为比特（即零或一），类似于语音符号形成声音的方式。比特组合在一起以给出以字节表示的基本含义。语言中的等价物是声音形成单词。

表25.1：计算机网络与电话网络的类比。

| 计算机网络 | 电话 |
| :--- | :--- |
| 协议 | 语言 |
| 主机名（或IP地址） | 电话号码 |
| 端口 | 分机 |
| 服务器 | 接线员 |
| 套接字 | 电话 |

本节使用套接字交换信息。它相对基础，并允许更大的灵活性。套接字只是一个字节流，数据中没有结构。程序员需要定义数据的含义。本节使用名为TCP/IP的协议。实际上，这是两个协议：TCP代表传输控制协议，IP

