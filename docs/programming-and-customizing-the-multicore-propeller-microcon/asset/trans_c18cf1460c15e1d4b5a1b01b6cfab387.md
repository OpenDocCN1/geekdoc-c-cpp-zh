

代码片段根本不执行任何形式的语法分析或验证。我们关心的只是从字符串中去除分隔符，然后提取出字符串中的标记。例如，这是一行示例命令：

```
"sound .play 0, 100, 10"<RETURN>
```

解析器将其拆分为一个字符串指针数组，如下所示：

```
tokens[0] ->"SOUND",0
tokens[1] ->"PLAY",0
tokens[2] ->"0",0
tokens[3] ->"100",0
tokens[4] ->"10",0
```

... 同时计算 num_tokens 并将其设置为 5。请注意，字符串被转换为大写，并且逗号和空白字符已被删除。

## 命令行界面

从用户的角度来看，命令行界面是运行 VT100 仿真软件的串行终端上的提示符。如果我们希望支持完整的 VT100 命令列表，此界面将为用户提供强大的终端编辑和渲染功能。

## VT100 终端

VT100 是 Dec Equipment Corp. 在 20 世纪 70 年代开发的一种规范，用于定义大型机或小型计算机如何与“哑”终端交互。图 10-12 展示了一台复古的 VT100 终端。当时，人们买不起为每个人配备完整的计算机，因此“终端”被广泛使用。VT100 像许多其他规范一样，是一种命令语言，允许终端在屏幕上绘制文本、滚动、更改颜色、发出声音等等。这些功能足以支持用户输入、粗糙的编辑，甚至游戏！因此，大多数串行终端都支持我们所使用的 VT100 标准。当然，我们并未使用标准中的大部分内容。事实上，我们使用的 VT100 命令只有清除屏幕和将光标移至原点。VT100 命令有趣的地方在于它们如何发送到终端。有几种方法可以做到这一点，但最常用的方法是发送“ESCape”字符 27，然后是“[”和命令字符串。因此，大多数命令的形式为“ESC[xx...”，其中 xx 为 ASCII 字符。例如，清除屏幕命令是“2J”，因此要将其发送到终端，你需要向终端发送“ESC[2J”。该字符串不会打印，而是由 VT100 仿真器解释并清除屏幕。如果你有兴趣了解更多关于 VT100 命令的信息，请尝试这里的维基百科条目：http://en.wikipedia.org/wiki/VT100。

![](img/f49ac5502ff0e4268887508723e34748_398_0.png)

图 10-12 一台 DEC VT100 终端。

我们的控制台应用程序很简单；因此，它不需要也不使用许多 VT100 功能，但如果需要，这些功能是存在的。我们需要的主要功能是用户能够输入和编辑（通过 BACKSPACE），以及控制台应用程序可能需要清除屏幕、滚动或更改颜色（尚不支持）。因此，从用户的角度来看，界面是一个简单的提示符（类似于 DOS），用户可以在其中输入命令。

## 向驱动程序发送命令

前两个部分描述了用户输入如何被输入、解析为标记并存储到 tokens[...] 数组中，因此我们拥有讨论命令处理程序及其与驱动程序通信所需的一切。回顾一下，其理念是：一旦 tokens[...] 数组中包含了标记，处理程序就需要查询字符串并测试有效命令。找到后，将进入相关的处理程序，并从数组中提取字符串，将其转换为适当的格式（整数、值等等）。处理程序的下一步是通过发送带有参数的消息来调用相关驱动程序，并执行用户最初请求的命令。

整个过程相当有趣，因此让我们看几个示例来了解发生了什么：一个本地处理的命令示例和一个向驱动程序发送消息的示例。

### 本地命令处理示例

本地命令是在用户和控制台程序之间进行的，不会向驱动程序发送消息。在 CCP 中，目前只有三个本地命令：一个清除屏幕，一个打印帮助菜单，第三个重新定义提示符（我知道——多么无用——但，很酷！）。让我们来看看 CLS（清除屏幕）命令，因为它不仅是本地命令，还使用 VT100 代码，并且是 CCP 处理程序循环测试的第一个命令。以下是 CLS 处理程序的代码：

```
' Clear the terminal screen command
if ( strcmp( tokens[0], string ("CLS") ) )
    ' Send the standard VT100 command for clearscreen
    serial.tx ( RSCII_ESC )
    serial.txstring ( string ("[2J") ) ' Clear screen
    serial.txstring ( @system_start_string )
    serial.tx ( RSCII_CR )
    serial.tx ( RSCII_LF )
```

让我们花点时间来思考它的简单性。我们知道所有用户输入都已拆分为 tokens[...] 数组，因此第一个条目应该是命令本身；因此，解析器尝试在此处匹配“CLS”。假设匹配成功，将进入处理程序（忽略任何其他字符串），并简单地开始向终端发送 VT100 清除屏幕命令：“ESC [2J。”就这些！当然，没有错误处理，因此用户可以输入“CLS”以及“CLS your momma”，两者都有效，因为“your”和“momma”字符串将被忽略。如果你愿意，可以自行添加更多错误处理。

让我们再看一个本地命令：“PROMPT (string)”命令。该命令允许你将提示符重新定义为不同于“Ready>.”的内容。这纯粹是为了好玩，没有任何惊天动地的目的。以下是代码：

```
' Prompt redefinition function
elseif ( strcmp( tokens[0], string ("PROMPT") ) )
    bytemove (@prompt, tokens[1], strsize(tokens[1]) + 1 )
```

解析器尝试在此条件语句中匹配“PROMPT”，如果找到匹配项，则进入处理程序。接下来会发生一件有趣的事情：处理程序需要从 tokens[...] 数组中获取更多数据——事实上，命令之后数组中的下一个元素将是用户想要更改的提示符字符串，因此代码将 tokens[1] 用作字符串指针并更新全局提示符字符串。

### 远程命令处理示例

事情变得非常有趣了。每个远程命令都会像本地命令一样进行测试，但区别在于：命令不是在用户界面体验上本地执行某些操作，而是处理命令、提取并转换参数为适当格式，然后处理程序调用其他核心上的驱动程序。让我们从“SOUND”命令开始，因为它相对来说是最简单的之一。解析器首先查找“SOUND”。找到后，解析器需要查找子命令“PLAY”、“STOP”或“STOPALL”之一。这些子命令也可能带有参数，因此有很多内容需要处理，但如果你在每个处理程序中编写整洁的解析函数，那就轻而易举了。让我们来看看这个处理程序的代码：

```
{
(
Sound Commands
snd .play ( chan 0..4), ( freq 0..5000), ( dur in sec 0..255) - Plays the note on the requested channel, with sent frequency and duration.
snd .stop ( channel 0..4) - Stops the requested channel.
snd .stopall - Stops all channels.
})
elseif ( strcomp( tokens[0], string ( "SOUND" ) ) or strcomp( tokens[0], string ( "SND" ) ) )
' Case .PLAY
if ( strcomp( tokens[1], string( "PLAY" ) ) )
' SND [channel 0..3] [freq 0..4K] [duration 0...secs]
' Enter handler
' Channel 0..3
arg1 := atoi2( tokens[ 2 ] )
' Frequency to play
arg2 := atoi2( tokens[ 3 ] )
' Duration in seconds
arg3 := atoi2( tokens[ 4 ] )
' Issue command to sound core
if ( arg2 > 0)
snd.PlaySoundFM(arg1, sndSHAPE_SINE, arg2,
sndSAMPLE_RATE * arg3, 255, $3579_ADEF )
else
snd.StopSound( arg1 )
```

```
' Case .STOP
if ( strcmp( tokens[1], string( ".STOP" ) ) )
    ' [channel 0..3]
    ' Enter handler

    ' // Channel 0..3
    arg1 := ( atoi2( tokens[ 2 ] ) // 4)

    ' Issue command to sound core
    if ( arg1 > 0 )
        snd.StopSound( arg1 )
    ' Case .STOPALL
    if ( strcmp( tokens[1], string( ".STOPALL" ) ) )
        repeat arg1 from 0 to 3
        snd.StopSound( arg1 )

    ' // End if sound
```

这里有很多内容，因此让我们专注于一个子函数：.PLAY 代码。在前面的示例中找到类似于以下内容的高亮片段：

```
' Case .PLAY
if ( strcmp( tokens[1], string( ".PLAY" ) ) )
```

一旦找到 .PLAY 的匹配项，我们就可以开始，只需将接下来的三个值转换为表示通道、频率和持续时间的数字。这里需要更多的错误处理。目前，我假设用户在这些位置输入了数字，例如：

```
SOUND .PLAY 0, 100, 10
```

... 这将表示在通道 0 上播放 100 Hz 的音调，持续时间为 10 秒。但他可能输入了：

```
SOUND .PLAY Alpha beta zulu
```

这将被传递给解析器，我编写的自定义 atoi2(...) 转换函数将会崩溃。因此，为了使其更加健壮，将字符串转换为整数的 atoi2(...) 函数需要测试字符串是否为数字。无论如何，假设参数有效，tokens[2]、tokens[3] 和 tokens[4] 将被转换为整数，然后我们就拥有调用声音驱动程序、发送消息并进行 RFC 调用所需的一切。实际调用是使用下面复制的另一个高亮片段完成的：

