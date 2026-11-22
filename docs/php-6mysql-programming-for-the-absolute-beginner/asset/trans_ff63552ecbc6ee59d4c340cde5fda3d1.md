

```
if (parseList() == TRUE){
$legalBoard = FALSE;

//keep trying to build a board until you get a legal result
while ($legalBoard == FALSE){
clearBoard();
$legalBoard = fillBoard();
} // end while

//make the answer key
$key = $board;
$keyPuzzle = makeBoard($key);

//make the final puzzle
addFoils();
$puzzle = makeBoard($board);

//print out the result page
printPuzzle();
} // end parsed list if
} // end word list exists if
```

程序首先构建一个简单的关联数组来存储棋盘数据。棋盘的宽度、高度和名称都存储在一个数组中，以便轻松传递给函数。

```
//get puzzle data from HTML form
$boardData = array(
"width" => filter_input(INPUT_POST, "width"),
"height" => filter_input(INPUT_POST, "height"),
"name" => filter_input(INPUT_POST, "name")
);
```

单词列表更为复杂。一个函数将尝试将文本字段转换为单词数组，如果无法做到，则返回值 FALSE。（例如，某个单词可能太长，无法放入分配的空间。）

```
//try to get a word list from user input
if (parseList() == TRUE){
```

$legalBoard 变量描述当前是否拥有一个合法的棋盘。其初始值为 FALSE，当拥有完成的棋盘时，它将变为 TRUE。这种机制允许程序多次尝试，直到获得一个合法的棋盘。

```
$legalBoard = FALSE;
```

程序的主要逻辑是一个简单的 while 循环：

```
//keep trying to build a board until you get a legal result
while ($legalBoard == FALSE){
    clearBoard();
    $legalBoard = fillBoard();
} // end while
```

程序将清除棋盘，并运行 fillBoard() 方法。该方法返回一个布尔值：如果能够创建合法的游戏棋盘则为 TRUE，如果出现问题则为 FALSE。此过程将持续进行，直到出现一个合法的棋盘。

一旦有了合法的棋盘，其余代码将打印棋盘并准备答案密钥：

```
//make the answer key
$key = $board;
$keyPuzzle = makeBoard($key);

//make the final puzzle
addFoils();
$puzzle = makeBoard($board);

//print out the result page
printPuzzle();

} // end parsed list if
} // end word list exists if
```

即使你不完全了解事情是如何发生的，也应该能够看出程序的总体流程。一个定义良好的程序的主体部分应该让你鸟瞰整个操作。大部分细节都委托给了函数。由于函数命名相当合理，你可以先了解程序的概览，而无需担心功能细节。这是一个良好的设计原则。

本章剩余部分大部分用于解释这些函数的工作原理。请确保你已经掌握了程序流程的基本要点；然后你就会看到这一切是如何完成的。

## 解析单词列表

一项重要的早期任务涉及分析来自用户的单词列表。单词列表以由换行符（\n）字符分隔的一个长字符串形式出现。parseList() 函数将此字符串转换为单词数组。它还有其他一些重要功能，包括将每个单词转换为大写、检查不适合指定谜题大小的单词，以及删除不必要的回车符。

```
function parseList(){
    //gets word list, creates array of words from it
    //or return false if impossible

    global $word, $wordList, $boardData;

    $wordList = filter_input(INPUT_POST, "wordList");
    $itWorked = TRUE;

    //convert word list entirely to upper case
    $wordList = strtoupper($wordList);

    //split word list into array
    $word = split("\n", $wordList);

    foreach ($word as $currentWord){
        //take out trailing newline characters
        $currentWord = rtrim($currentWord);

        //stop if any words are too long to fit in puzzle
        if ((strlen($currentWord) > $boardData["width"]) &&
            (strlen($currentWord) > $boardData["height"])){
            print "$currentWord is too long for puzzle";
            $itWorked = FALSE;
        } // end if
    } // end foreach
    return $itWorked;
} // end parseList
```

我首先使用 strtoupper() 函数将整个单词列表转换为大写字母。单词搜索谜题似乎总是使用大写字母，因此我决定将所有内容都转换为该格式。

带有换行符的长字符串（通常来自文本区域）在这里不是一种有用的格式，因此我将长字符串转换为名为 $word 的数组。split() 函数非常适合这项任务。我按字符串 "\n" 进行拆分。这是换行符，因此它应该将文本区域的每一行转换为新 $word 数组的一个元素。

下一项任务是使用 foreach 循环分析数组中的每个单词。在测试程序的这部分时，很明显有时尾随换行符仍然存在，因此我使用 rtrim() 函数修剪掉任何不必要的尾随空白。

如果用户输入的单词大于谜题棋盘的高度或宽度，则无法创建谜题，因此我通过将每个单词的长度与棋盘的高度和宽度进行比较来检查这种情况。请注意，如果单词太长，我只需将 $itWorked 变量的值设置为 FALSE。

在该函数的早期，我将 $itWorked 的值初始化为 TRUE。当函数完成时，如果所有单词都足够小以适应谜题，$itWorked 仍然包含值 TRUE。如果任何单词太大，$itWorked 的值为 FALSE，程序将停止。

## 清除棋盘

单词搜索使用一种粗糙但有效的技术来生成合法的游戏棋盘（包含列表中所有单词的棋盘）。它反复创建随机棋盘，直到找到一个合法的棋盘。虽然这看起来可能是一种浪费的方法，但它比许多更复杂的方法更容易编程，并且对简单问题产生了非常好的结果。

## 在现实世界中

尽管该程序确实使用“暴力”方法来寻找良好解决方案，但你会看到代码经过许多优化，使良好解决方案更有可能出现。一个例子是，如果某个单词太长无法放入谜题，程序会停止。这防止了程序在无法将单词放入谜题时花费长时间处理。代码中的许多其他地方都会做一些工作，引导算法走向良好解决方案并避开陷阱。由于这些努力，你会发现该程序实际上在寻找单词搜索谜题方面相当出色。程序将无法创建一些谜题（尤其是在小型谜题棋盘上有许多大单词时），但该程序在构建大多数谜题方面出奇地出色。

在一次程序执行过程中，游戏棋盘通常会被重新创建多次。我需要一个可以轻松初始化或重置游戏棋盘的函数。游戏棋盘存储在一个名为 $board 的二维数组中。当棋盘为“空”时，每个单元格包含句点（.）字符。我选择这个约定是因为它在每个单元格中提供了可见内容，并提供了一个代表空单元格的字符。clearBoard() 函数设置或重置 $board 数组，使每个单元格都包含一个句点。

```
function clearBoard(){
//initialize board with a . in each cell
global $board, $boardData;

for ($row = 0; $row < $boardData["height"]; $row++){
for ($col = 0; $col < $boardData["width"]; $col++){
$board[$row][$col] = ".";
} // end col for loop
} // end row for loop
} // end clearBoard
```

这段代码是二维数组中非常常见的经典嵌套 for 循环。请注意，我使用了 for 循环而不是 foreach 循环，因为我关心循环索引。外层 for 循环遍历行。在每个行循环内部，另一个循环遍历每个列。我将值 "." 分配给当前 $row 和 $col 位置的 $board 数组。最终，"." 被放置在数组中的每个单元格。

![](img/0491b556bd59d854a92ff3f00714cc3a_208_0.png)

我通过引用 $boardData 关联数组来确定 for 循环的大小。虽然我可以用多种方式来做，但我出于几个原因选择了关联数组。最重要的是清晰度。通过这种结构，我可以轻松看出我正在处理与棋盘数据相关的高度和宽度。在此上下文中，另一个优势是便利性。由于高度、宽度和棋盘名称都存储在 $boardData 数组中，我可以对 $boardData 变量进行全局引用，所有值都会随之而来。这就像用一个变量的价格拥有三个变量。

## 填充棋盘

当然，清除棋盘的目的是用单词列表中的单词填充它。这分为两个阶段：填充棋盘和添加单词。fillBoard() 函数控制填充整个棋盘的整个过程，但将每个单词添加到棋盘的细节委托给了 addWord() 函数（你将在下一部分看到）。

