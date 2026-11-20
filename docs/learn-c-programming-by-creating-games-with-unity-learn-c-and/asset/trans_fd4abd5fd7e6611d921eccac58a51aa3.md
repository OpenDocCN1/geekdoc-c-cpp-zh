
创建一个函数，每当玩家正确猜中一个字母时就会调用该函数。

此函数将检查所有字母是否都被准确猜中。

在这种情况下，它将保存要猜的单词，然后在获胜场景中显示它。

那么让我们来创建这个函数：

请打开脚本

在类的末尾添加以下脚本。

```
void CheckIfWordWasFound()
{

    bool condition = true;
    for (int i = 0; i < lengthOfWordToGuess; i++)
    {
        condition = condition && lettersGuessed [i];
    }
    if (condition)
    {
        PlayerPrefs.SetString ("lastWordGuessed", wordToGuess);
        SceneManager.LoadScene ("wordGameWin");
    }
}
```

在前面的代码中：

我们定义了一个名为

然后我们声明一个名为condition的布尔变量，用于确定是否找到了所有字母。

这个名为condition的变量最初设置为true。

然后我们遍历名为letterGuessed的数组中的每个变量，以检查玩家正确猜中的字母。如果单词中的某个字母未找到（即，哪怕只有一个），名为condition的变量将被设置为false。

以下代码实际上对数组中所有变量执行逻辑与运算，因为所有变量都需要为true（即，已找到）变量condition才为true；这相当于说字母1被猜中，且字母2被猜中且字母3被猜中，……，最后一个字母被猜中，那么condition为true。

```
condition = condition && lettersGuessed [i];
```

如果变量condition为true，我们将猜中的单词保存在玩家偏好设置中，以便可以在下一个场景中访问和显示它。

然后我们加载获胜场景（我们尚未创建该场景）。

我们现在可以从checkKeyboard2函数添加对此函数的调用，如下所示（新代码为粗体）：

```
score++;
PlayerPrefs.SetInt ("score", score);
updateScore ();
CheckIfWordWasFound ();
```

那么，我们只需要创建那个新场景：

请保存您的代码并检查它是否无误。

使用Project窗口，复制名为wordGameEnd的场景并重命名副本

打开名为

使用副本，重命名名为message的对象（用于显示消息的那个）并重命名副本

使用Move工具，将对象wordGuessed移动到场景中已有按钮的下方，如下图所示。

![](img/fb68fc7f519114935722abdf18d4401f_299_0.png)

图8-42：移动新的UI文本

我们可以更改名为的UI文本的文本，使其现在显示文本

我们也可以清空UI文本对象wordGuessed的文本，使界面看起来如下图所示。

![](img/fb68fc7f519114935722abdf18d4401f_300_0.png)

图8-43：修改GUI

我们现在将创建一个脚本，该脚本将附加到对象wordGuessed上，并显示玩家刚刚猜中的实际单词。

- 请创建一个名为的新C#脚本
- 将此脚本拖放到名为的对象上
- 打开此脚本。
- 在脚本开头添加此代码。

```
using TMPro;
```

### 如下修改Start函数：

```
void Start ()
{
    GetComponent().text = PlayerPrefs.GetString ("lastWordGuessed");
}
```

请保存您的脚本和场景。

将您的场景添加到构建中

![](img/fb68fc7f519114935722abdf18d4401f_301_0.png)

图8-44：将最后一个场景添加到构建设置中

我们现在可以打开主场景以测试转换到wordGameWin场景。

![](img/fb68fc7f519114935722abdf18d4401f_301_1.png)

图8-45：显示获胜屏幕

## 从文件中选择单词

此时，单词游戏基本上已经可以使用，使用随机选择的单词；话虽如此，我们使用的单词是我们需要手动更新的数组的一部分；如果你想包含100个单词，你需要手动输入它们，这可能很耗时。因此，在本节中，我们将使用一种技术，该技术包括从保存在文本文件中的预先存在的单词列表中选择一个单词。因为此类文件在互联网上可用，你几乎可以创建多种语言的单词猜谜游戏，只需修改包含这些单词的文件即可。

我们将按以下步骤进行：

- 导入一个包含单词列表的文件。
- 将此文件添加到Unity中的一个文件夹，以便可以从脚本访问它。
- 从我们的脚本访问此文件。
- 从此文件中随机选择一个单词。

那么让我们开始吧。

请在Assets文件夹中创建一个新文件夹，并将其命名为Resources。在Project窗口中选择Assets文件夹，然后从Project窗口中选择Create | Folder。重命名此文件夹

![](img/fb68fc7f519114935722abdf18d4401f_302_0.png)

图8-46：添加新文件夹

完成此操作后，请将配套网站下载的资源包中名为words.txt的文件导入到您刚刚创建的Resources文件夹中。

![](img/fb68fc7f519114935722abdf18d4401f_303_0.png)

图8-47：导入单词文件

接下来，我们将修改我们的代码：

请打开脚本

在类结束之前添加以下代码。

```
string pickAWordFromFile()
{
    TextAsset t1 = (TextAsset)Resources.Load("words",
    typeof(TextAsset));
    string s = t1.text;
    string[] words = s.Split ("\n"[0]);
    int randomWord = Random.Range (0, words.Length + 1);
    return (words[randomWord]);
}
```

在前面的代码中：

我们创建一个TextAsset类型的变量，它将指向我们刚刚导入的文本文件。

然后我们将此文件中的文本存储在名为s的变量中。

由于此文件每行包含一个单词，我们将此字符串拆分为行，因此变量words现在包含文件中所有单词（即行）的数组。

请注意，命令string.Split()将根据特定字符拆分字符串；在我们的例子中，它是行尾，在计算机术语中由\n表示。

语法words = s.Split ("\n"[0]);意味着我们根据分隔符\n（即\n）拆分名为s的字符串。

最后但同样重要的是，我们只需要从中随机选择一个单词。

请按如下修改名为initGame的函数。

```
//wordToGuess = wordsToGuess [randomNumber];
wordToGuess = pickAWordFromFile ();
```

就这样。

你现在可以再次尝试游戏并检查它是否正常工作。

然后你可以修改一些东西，例如：

你可以将尝试次数设置为要猜的单词的字母数。

你也可以在场景中显示要猜的单词

最后，你还可以使用音效来反馈所选字母是否正确。

## 本章回顾

在本章中，我们学习了如何创建一个简单的单词猜谜游戏，玩家可以在其中猜测特定单词的字母。在此过程中，我们学习了一些有趣的技能，包括：生成随机数、从文件读取单词、使用玩家偏好设置在场景之间保存信息，或检测玩家的输入。因此，我们已经涵盖了相当多的内容，帮助你开始你的第一个单词游戏！

## 检查清单

检查清单

## 测验

现在是时候测试你的知识了。请指定以下陈述是TRUE还是FALSE。答案在书的末尾。

请指定以下陈述是TRUE还是

以下代码将声明一个整数数组。
int [] i = new int [];

请指定以下陈述是TRUE还是

以下代码将声明并初始化一个字符串变量数组：
string [] wordsToGuess = {"car", "elephant", "autocar"};

请指定以下陈述是TRUE还是

以下代码将检查玩家是否按下了名为A的键。
if (Input.GetKeyDown(A))

请指定以下陈述是TRUE还是

以下代码将显示字符串中的字符数
