

## Console 类

```
package httpjs; // states that this class is part of a package
import java.io.*; // for exceptions and reader objects
public class Console
{
	// create a reader object that reads from command line
	private static BufferedReader reader=
		new BufferedReader( new InputStreamReader ( System.in) );
	// read a String value from the console
	public static String readString ( )
	{
		String tmp = "";
		try {
			tmp= reader.readLine ( );
		}
		catch (IOException ioe) {
			ioe.printStackTrace ();
		}
		return tmp;
	}
	// read an int value from console
	public static int readInt ( )
	{
		int tmpInt = -99999999;
		try {
			tmpInt= Integer.parseInt( reader.readLine ( ));
		}
		catch (IOException ioe) {
			ioe.printStackTrace ();
		}
		return tmpInt;
	}
	// read double value from console
	public static double readDouble ( )
	{
		double tmpDouble = -9999999.9;
		try {
			tmpDouble= Double.parseDouble (reader.readLine ());
		}
		catch (IOException ioe) {
			ioe.printStackTrace ();
		}
		return tmpDouble;
	}
	// read char value from console
	public static char readChar ( )
	{
		char tmpChar = ' ';
		try {
		  tmpChar = reader.readLine().charAt(0);
		} catch (IOException ioe) {
		  ioe.printStackTrace();
		}
		return tmpChar;
	}
}
```

/* 注意本类中唯一的属性和所有方法都被声明为 static。这样可以避免在每个需要交互式用户输入的程序中都创建 Console 对象。

### 可能的修改

- readChar 方法实际上读取一个 String 并返回第一个字符 - 可以通过检查字符串一开始只有一个字符来使其更健壮
- 异常处理程序会生成非常描述性的错误消息（可能 - 过于描述性） - printStackTrace 调用同样可以轻松替换为自定义错误字符串。

*/

![](img/88ab59a8a914ad6d2054af193af2fe40_356_0.png)

## 进一步阅读、网站和其他资源

![](img/88ab59a8a914ad6d2054af193af2fe40_357_0.png)

> 欢迎使用 DUCK it 服务

- 吉他独奏片段
- 布鲁斯·鲍文塞
- 蒙蒂·派森
- 里基·杰维斯
- 克里斯·达克

既然我们现在已经到达本书的末尾，问题就变成了下一步去哪里。本节包含一些想法。在这里，你会找到指向书籍和网站的链接，这些链接应该能帮助你在学习更多关于编程和一般计算知识的过程中顺利前进。

本节中的所有网站在2003年12月底时都可以正常访问。网络是一个变化很快的地方，很有可能在你阅读本文时，其中一些网站已经消失或搬迁了。一个好的搜索引擎应该能帮你找到它们去了哪里。如果你发现一个网站无法访问，可以给我发邮件至 tony@tony-jenkins.co.uk，特别是如果你也找到了一个不错的替代品！所有网站也都链接自本书的网站，以及任何更改。

如今大多数人首选的搜索引擎似乎是 Google（http://www.google.com/），不仅因为它清新地没有广告。我就是用它来找到本节中的网站的 ...

- 其他有用的搜索引擎包括：
- AltaVista http://www.altavista.com/
- Excite http://www.excite.com/
- Lycos http://www.lycos.com/
- Yahoo http://www.yahoo.com/

## 更多关于 Java

如果你想了解更多关于 Java 语言的知识，最好的起点可能是由 Sun 维护的主页：

```
http://java.sun.com/
```

到现在为止，你应该已经习惯了使用这里提供的 API 文档，但这里也有大量关于 Java 历史和未来计划的有趣信息。教程集合：

```
http://developer.java.sun.com/developer/onlineTraining/
```

也将介绍 Java 的其他一些部分，你可能现在想进一步探索。

还有许多其他 Java 书籍。选择最适合你的那本书的最好方法是在书店花些时间翻阅它们。

到现在为止，你应该已经了解我非常喜欢免费的东西。幸运的是，有免费的 Java 书籍。其中最广泛使用的可能是 Bruce Eckel 的《Java编程思想》；该书的第三版可在以下电子形式获取：

```
http://www.mindview.net/Books/TIJ/
```

这本书也有其他编程语言版本。如果你想学习 C++，C++ 版本将是一个很好的起点。

## 著名人物

计算机历史上另外几位著名人物的名字已在本书的一些示例中使用。以下是一些你真的应该了解的人物：

- **查尔斯·巴贝奇** “计算之祖”。制造（或者更准确地说是试图制造）了第一批与现代计算机具有许多共同特征的机械装置。http://ei.cs.vt.edu/~history/Babbage.html
- **格蕾丝·霍珀** 编程和编译器的先驱。奇怪的是，她在1969年颁发了第一个计算机 *年度人物* 奖。http://www.sdsc.edu/ScienceWomen/hopper.html
- **艾达·洛夫莱斯** 普遍被认为是第一位计算机程序员，尽管她生活在任何我们现在可能认出是计算机的东西被制造出来之前很久。http://www.sdsc.edu/ScienceWomen/lovelace.html
- **约翰·冯·诺依曼** 计算机体系结构的先驱——冯·诺依曼架构。http://ei.cs.vt.edu/~history/VonNeumann.html
- **林纳斯·托瓦兹** 免费 Linux 操作系统背后的男人。一位著名的芬兰人。http://www.tuxedo.org/~esr/faqs/linus/
- **艾伦·图灵** 人工智能的创始人，可能现在最因其在第二次世界大战期间在布莱切利公园的工作而闻名。http://www.turing.org/
- **莫里斯·威尔克斯** 开发了计算机硬件和编程的许多基本方面。http://ei.cs.vt.edu/~history/Wilkes.html

和往常一样，一个不错的搜索引擎会找到关于这些人物的更多信息页面。

还有许多网站提供关于更多著名人物以及计算机历史的一般信息。如果你想了解更多，弗吉尼亚理工大学的网站是一个很好的起点：http://ei.cs.vt.edu/~history/

## 读者推荐

进一步阅读就到这里了。

如果你想要更多，你就得把它们发给我。在本书的网站上，你会找到一个表单来提交你最喜欢的、有用的、与编程以某种模糊方式相关的网站。把它发给我，我会把它添加到链接中。你有机会获得一点名声！

## 软件

本节描述如何获取开始编写 Java 所需的所有软件。最棒的是，这里描述的所有软件完全免费！

本节中的所有软件都可以从网络免费下载。如果这造成问题，你可以将其全部作为布莱顿大学学生资源工具包（BURKS）的一部分的一组光盘获得。BURKS 的详细信息在：

http://burks.bton.ac.uk/

BURKS 包含大量软件和其他有用内容，包括一个完整的 Linux 发行版，一个免费的 Unix 操作系统版本。该网站还包含光盘内容的镜像，因此你也可以从那里下载一切。如果你选择购买光盘，请务必告诉 John 是我介绍你来的。

此软件的大多数 Linux 版本也将作为众多 Linux 发行版之一的标准部分提供。所有这些发行版提供者的网站链接都维护在：

http://www.linux.org/

了解更多关于免费软件的信息，一个好地方是自由软件基金会的主页：

http://www.fsf.org/

当然，一台计算机需要一个操作系统。大多数免费软件非常合理地是为免费操作系统编写的。在实践中，这意味着大多数免费软件是为 Linux 以及其他免费版本的 Unix 操作系统编写的。如果你是使用不太自由的操作系统（如 Microsoft Windows）的用户，请不要惊慌；通常也有这些系统的版本可用（尽管有时它们不是最新版本）。

你可以在网站上找到所有这些免费软件的链接。你还会找到一个表单，用来告诉我你可能发现的任何其他有用的 Java 编程软件，以便我可以将其添加到列表中。

## 编译器

你首先需要的显然是一个编译器和一个 JVM。这很容易从通常的地方获得：

http://java.sun.com/

你需要的所有东西的最新版本都可以从这里下载。

## 编辑器

现在是用来编辑源代码的东西。在 Unix 世界中，最流行的编辑器是 vi。这个编辑器的一个优秀版本是 Vim，适用于大量操作系统（包括 Microsoft Windows），可在以下网址获取：

http://www.vim.org/

新程序员通常发现 Vim 的基于 Windows 的版本（称为 gvim）特别有用。Vim 有许多使编程更容易的功能；它会以有用的颜色高亮显示不同的语句，并且会自动处理缩进。本书中的所有程序都是使用 Vim 或 gvim 编写的。

严格来说，Vim 并不是免费软件。它是慈善软件。如果你下载了 Vim 并觉得有用，你受邀捐款以帮助乌干达的贫困儿童。

Windows 平台上一个流行的编辑器是程序员文件编辑器（PFE）。PFE 的开发现已停止，但最后一个版本可

