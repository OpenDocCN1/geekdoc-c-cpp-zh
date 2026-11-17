

```
87 input("\nEmployee added - hit enter to continue...")
88 ...
89 elif choice == 3:
90 number = int(input("\nEnter employee number to remove: "))
91 if number > len(employees):
92 input("No such employee! Hit enter to continue...")
93 else:
94 del employees[number - 1]
95 input("\nEmployee removed - hit enter to continue...")
96 ...
97 elif choice == 4:
98 search_term = input("\nEnter a name, number or comment: ")
100 for x in range(0, len(employees)):
101 result = employees[x].find(search_term)
102 if result == 1:
103 print("\nEmployee number:", x + 1)
104 employees[x].show()
105 input("\nHit enter to continue...")
106 ...
107 elif choice == 5:
108 filename = input("\nEnter a filename: ")
109 save_data(filename)
```

routines, but the Dill versions will be used instead.

在这个程序中，每个员工都是一个对象；类定义包含三个属性，分别用于员工的姓名、编号和注释（程序用户想要添加的任何额外数据）。此外，每个对象都有一个 'find' 方法，它接受一个搜索参数。如果在员工数据的任何位置找到搜索参数，则该方法返回 1；否则返回 0（零）。还有一个 'show' 方法，它只是显示员工的详细信息。

我们定义例程来使用 pickle 加载和保存数据，执行一些检查并显示按回车键继续的提示（'input' 例程非常适合此目的——我们可以直接丢弃它返回的数据）。然后我们设置 'employees' 列表，它将是一个类实例列表，并启动主循环。程序根据其运行的操作系统清除屏幕，然后显示菜单并相应地响应选择。

查看第 76 到 80 行：我们设置了一个循环，遍历列表中的每个对象，并调用其 'show' 方法。对于用户来说，员工编号从 1 开始（因此第 78 行有 '+ 1'），但我们在内部知道 Python 列表是从零开始的。程序的其余部分应该相当简单——所以为什么不尝试修改它呢？你可以添加一个菜单项和一段代码来修改现有员工，询问员工编号，然后询问更新后的详细信息。或者，你可以添加另一个菜单项，提供显示特定范围员工的功能，例如从 5 开始到 10 结束。

'Dill' 模块提供与 pickle 相同的功能，但对于存储类和对象实例更加灵活。我们在第 2 行导入它，但使用 'as' 更改了程序中对它的引用方式。这样我们就可以使用熟悉的 'pickle.load' 和 'pickle.dump'

![](img/1ce1cfa4b66d7134704755403865ddaf_118_0.png)

这个现成的员工目录工具建立在本书贯穿始终的技术之上，并可以扩展以支持更多数据和功能。

## 示例程序

### 文本编辑器

你将在 zip 文件中找到下一个示例程序 'texteditor.py' —— 正如你可能从名字猜到的那样，它是一个文本编辑器。没错，得益于 Tkinter，我们可以实现一个可用的编辑器，具有文件加载和保存功能、可点击的菜单和其他功能，全部仅需 43 行代码（如果删除我们出于美观原因添加的空行，甚至更少）。

![](img/1ce1cfa4b66d7134704755403865ddaf_119_0.png)

```
from Tkinter import *
from Tkinter import scrolledtext
from Tkinter import filedialog
from Tkinter import messagebox
import sys

def open_file():
    file = filedialog.askopenfile(mode = "r")
    if file != None:
        text.delete("1.0", END)
        text.insert("1.0", file.read())
        file.close()

def save_file():
    file = filedialog.asksaveasfile(mode = "w")
    if file != None:
        file.write(text.get("1.0", END))
        file.close()

def about_dialog():
    messagebox.showinfo("About", "Version 1.0\nEnjoy!")

def exit_app():
    sys.exit(0)

root_win = Tk()
root_win.title("Text Editor")
root_win.geometry("640x480")

main_menu = Menu(root_win)
root_win.config(menu = main_menu)

file_menu = Menu(main_menu)
main_menu.add_cascade(label="File", menu = file_menu)
file_menu.add_command(label="Open", command = open_file)
file_menu.add_command(label="Save", command = save_file)
file_menu.add_command(label="About", command = about_dialog)
file_menu.add_command(label="Exit", command = exit_app)

text = scrolledtext.ScrolledText(root_win, width = 80, height = 30)
text.pack(fill = "both", expand = "yes")

root_win.mainloop()
```

让我们从第 26 行开始，这是执行的起点：我们创建一个新的根窗口并相应地设置其大小和尺寸。在第 30 和 31 行，我们创建一个新菜单并将其应用到根窗口。目前这只是一个空菜单栏，因此在第 33 和 34 行，我们在菜单栏中创建一个新项——一个 'File' 菜单。然后，从第 35 到 38 行，我们向这个 'File' 菜单添加条目，使用 'command' 参数将菜单条目与我们在文件前面定义的函数关联起来。

第 40 行在我们的根窗口内创建一个新的文本输入小部件，而第 41 行将其打包到根窗口中，指定它应该填充窗口，并在用户调整窗口大小时进行扩展。因此，我们最终得到一个填满整个窗口的文本输入框——当然，Windows 和大多数 Linux 发行版顶部的菜单栏除外。

现在我们可以查看与菜单项关联的函数了：在第 8 行，我们弹出一个对话框并要求用户选择要打开的文件；然后我们可以访问这个文件，即我们的 'file' 对象。如果打开文件成功，我们希望在添加新文本之前删除文本输入小部件中任何现有内容——所以第 10 行就是这么做的。这里的 '1.0' 指的是文本小部件内容的第一行和第一个字符，这意味着我们又要学习另一个荒谬的编号系统！没错，在 Tkinter 术语中，行号从 1 开始计数，行上的字符从零开始计数。你只需要习惯它……

因此，在第 10 行，我们从文件的开头删除到 'END'，这是一个特殊关键字，表示文件的末尾。然后在第 11 行，我们将文件的内容插入到文本区域的开头。对于保存文件，过程类似；从第 14 行开始，我们弹出一个对话框来选择要保存的文件名，然后使用 'text.get' 连同数据的开始和结束位置来获取输入小部件中的所有文本并将其写入文件。

最后，在第 21 行，对于 'About' 菜单项，我们弹出一个带有两个参数的简单对话框：标题和要显示的文本。请注意，我们可以使用 '\n' 换行符来分隔对话框内的行。就这样！我们在这里了解了 Tkinter 的更多功能，因此一旦你探索完这个程序并想要编写更多图形应用程序，请访问 https://wiki.python.org/moin/Tkinter 查看详细的资源、技巧和指南列表。

![](img/1ce1cfa4b66d7134704755403865ddaf_120_0.png)

### 标题

我们的最终程序演示了如何从互联网检索和解析信息。回到第 105 个清单中，我们创建了一个非常简单的网页‘浏览器’，它从 Web 服务器拉取 HTML 数据并在屏幕上显示——但我们并没有对数据本身做任何处理。我们基本上只是检索了一堆字节并将其打印出来。

这一次，我们将把接收到的数据处理成更易读的形式。为了实现这一点，我们将从流行的 Reddit 讨论网站获取一批标题，用户在那里发布文章链接，然后就这些文章进行讨论。首先，如果你以前从未去过 Reddit，请访问 https://www.reddit.com/r/worldnews/ 了解它的样子——你将看到一份关于世界新闻事件的标题列表，这些标题链接到各种网站上的文章。在每个标题下方，你会看到一个指向评论的链接，Reddit 用户在那里讨论新闻。

除了 Reddit 的 'worldnews' 板块（一个板块也被称为 'subreddit'）之外，还有其他板块。例如，https://www.reddit.com/r/unitedkingdom/ 用于关于英国的文章和讨论，而 https://www.reddit.com/r/python/ 则涵盖 Python 编程语言。

现在，我们将编写一个程序，从 subreddit 提取一批标题并显示它们，每 60 秒更新一次标题，以防有新标题发布。如果你有多显示器设置，可以将运行此程序的窗口放在显示器的角落，以便在工作的同时跟踪事件。或者，如果你特别有雄心，可以设置一个带有小型 LCD 显示屏的树莓派来显示标题。（有关更多树莓派项目，请参阅 https://haynes.com/en-gb/raspberry-pi-2-manual/ 的 Haynes 手册。）

如果你在 Web 浏览器中访问 'worldnews' subreddit 并查看 HTML 源代码，你会发现它非常复杂——那么我们如何从中提取标题呢？解决方案是使用该 subreddit 的 RSS ‘feed’ 或数据。RSS（富站点摘要）是一种基于 XML 的数据格式，仅包含网页的基本内容，并且比 HTML、CSS 和 JavaScript 的庞大混合体要容易处理得多。

你可以看看 RSS 长什么样：在浏览器中访问 https://www.reddit.com/r/worldnews/.rss（注意末尾的 '.rss'）并再次查看源代码。它全在一行上，所以你需要滚动一下，但你可以看到它简单得多。最重要的是，它包含我们可以为标题显示程序提取的元素：标题和链接。

下面是这个程序。要解析 RSS，我们需要 'feedparser' 模块，所以请事先使用 'pip3 install feedparser' 安装它。你将在 zip 文件中找到这个程序，文件名为 'headlines.py' —— 我们为其添加了一些额外功能，可选择显示链接并根据特定主题过滤标题。

```
import feedparser, time
import sys, os

subreddit = input("Enter the subreddit (eg 'worldnews') to view: ")
no_of_items = int(input("How many headlines do you want to show?"))
show_urls = input("Show URLs as well? y/n: ")
filter = input("Enter a word or term you want to filter out: ")

while 1:
    if sys.platform == "win32":
        os.system("cls")
    else:
        os.system("clear")

    myfeed = feedparser.parse("http://www.reddit.com/r/" + subreddit + ".rss")

    if len(myfeed['entries']) == 0:
        print("Subreddit not valid")
        sys.exit()

x = 1

for post in myfeed.entries:
    if len(filter) > 0:
        if post.title.lower().find(filter.lower()) == -1:
            print(post.title)
            if show_urls == "y":
                print(post.link)
    else:
        print(post.title)
        if show_urls == "y":
            print(post.link)
    x += 1
    if x > no_of_items:
        break

time.sleep(60)
```

