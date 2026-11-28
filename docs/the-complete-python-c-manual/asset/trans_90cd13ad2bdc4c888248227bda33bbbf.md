

## Random 模块
random 模块是你在 Python 编程生涯中很可能多次遇到的一个模块；顾名思义，它旨在创建随机数字或字母。然而，它并不是真正的随机，但足以满足大部分需要。

## 随机数
random 模块中包含众多函数，应用这些函数可以创建一些有趣且非常有用的 Python 程序。

### 步骤 1
与其他模块一样，在使用本教程中将要介绍的任何函数之前，你需要先导入 random。让我们先从打印 1 到 5 之间的一个随机数字开始：

```python
import random
print(random.randint(0,5))
```

![](img/b81521b57a17d06e8550659ac0dc5b51_71_0.png)

### 步骤 4
不过，random 模块不仅用于数字。你可以用它从列表中随机选择一个条目，列表可以包含任何内容：

```python
import random
random.choice(["Conan", "Valeria", "Belit"])
```

这将随机显示我们冒险者的名字之一，这是文本冒险游戏的一个绝佳补充。

![](img/b81521b57a17d06e8550659ac0dc5b51_71_1.png)

### 步骤 2
在我们的示例中，返回的数字是四。不过，多次输入打印函数，它将显示给定数字集合（零到五）中的不同整数值。总体效果虽然是伪随机，但对于普通程序员在其代码中使用来说已经足够。

![](img/b81521b57a17d06e8550659ac0dc5b51_71_2.png)

### 步骤 5
你可以稍微扩展之前的示例，让 random.choice() 从混合变量列表中选择。例如：

```python
import random
lst=["David", 44, "BDM Publications", 3245.23, "Pi", True, 3.14, "Python"]
rnd=random.choice(lst)
print(rnd)
```

![](img/b81521b57a17d06e8550659ac0dc5b51_71_3.png)

### 步骤 3
对于更大的数字集合，包括浮点数值，你可以使用乘号扩展范围：

```python
import random
print(random.random() *100)
```

这将显示 0 到 100 之间的浮点数，小数点后大约十五位。

![](img/b81521b57a17d06e8550659ac0dc5b51_71_4.png)

### 步骤 6
有趣的是，你还可以使用 random 模块中的一个函数来打乱列表中的项目，从而为方程式增添更多随机性：

```python
random.shuffle(lst)
print(lst)
```

这样，你可以在显示列表中的随机项目之前不断打乱列表。

![](img/b81521b57a17d06e8550659ac0dc5b51_72_0.png)

### 步骤 9
让我们使用一段示例代码，掷一万次虚拟硬币，并统计正面和反面各出现多少次：

```python
import random
output={"Heads":0, "Tails":0}
coin=list(output.keys())
for i in range(10000):
 output[random.choice(coin)]+=1
print("Heads:", output["Heads"])
print("Tails:", output["Tails"])
```

![](img/b81521b57a17d06e8550659ac0dc5b51_72_1.png)

### 步骤 7
使用 shuffle，你可以创建一个完全随机的数字列表。例如，在给定范围内：

```python
import random
lst=[[i] for i in range(20)]
random.shuffle(lst)
print(lst)
```

不断打乱列表，你每次都可以从 0 到 20 中获得不同的项目选择。

![](img/b81521b57a17d06e8550659ac0dc5b51_72_2.png)

### 步骤 10
下面是一段有趣的代码。使用包含 46 万个单词的文本文件，你可以从文件中提取用户指定数量的单词（文本文件位于：www.github.com/dwyl/english-words）：

```python
import random
print(">>>>>>>>>>>>Random Word Finder<<<<<<<<<<<")
print("\nUsing a 466K English word text file I can pick any words at random.\n")
wds=int(input("\nHow many words shall I choose?"))
with open("/home/pi/Downloads/words.txt", "rt") as f:
 words = f.readlines()
 words = [w.rstrip() for w in words]
print("---------------------------------------")
for w in random.sample(words, wds):
 print(w)
print("---------------------------------------")
```

![](img/b81521b57a17d06e8550659ac0dc5b51_72_3.png)

### 步骤 8
你还可以使用 start, stop, step 循环，以步长从给定范围中选择随机数字：

```python
import random
for i in range(10):
 print(random.randrange(0, 200, 7))
```

结果会有所不同，但你大概了解它的工作原理。

![](img/b81521b57a17d06e8550659ac0dc5b51_72_4.png)

## Tkinter 模块
虽然从命令行甚至 Shell 中运行代码完全没问题，但 Python 的功能远不止于此。Tkinter 模块使程序员能够设置图形用户界面与用户交互，而且它出人意料地强大。

### 图形用户界面入门
Tkinter 易于使用，但你可以用它做更多的事情。让我们先了解它的工作原理并写入一些代码。不久之后，你就会发现这个模块有多么强大。

### 步骤 1
Tkinter 通常内置于 Python 3 中。但是，如果在输入 `import tkinter` 时不可用，则需要从命令提示符运行 `pip install tkinter`。我们可以以不同于以前的方式导入模块，以节省输入并导入其所有内容：`import tkinter as tk` `from tkinter import *`

![](img/b81521b57a17d06e8550659ac0dc5b51_73_0.png)

### 步骤 2
不建议使用星号从模块导入所有内容，但通常不会造成任何危害。让我们先创建一个基本的 GUI 窗口，输入：`wind=Tk()` 这将创建一个小型的基本窗口。此时除了点击角落的 X 关闭窗口外，别无他事。

![](img/b81521b57a17d06e8550659ac0dc5b51_73_1.png)

### 步骤 3
理想的方法是将 mainloop() 添加到代码中以控制 Tkinter 事件循环，但我们很快就会讲到这一点。你刚刚创建了一个 Tkinter 小部件，还有几个我们可以摆弄的小部件：`btn=Button()` `btn.pack()` `btn["text"]="Hello everyone!"` 第一行关注新创建的窗口。点击回到 Shell 并继续其他行。

![](img/b81521b57a17d06e8550659ac0dc5b51_73_2.png)

### 步骤 4
你可以将上述内容合并到一个新文件中：`import tkinter as tk` `from tkinter import *` `btn=Button()` `btn.pack()` `btn["text"]="Hello everyone!"` 然后添加一些按钮交互：`def click():` `print("You just clicked me!")` `btn["command"]=click`

![](img/b81521b57a17d06e8550659ac0dc5b51_73_3.png)

### 步骤 5
保存并执行步骤 4 中的代码，将出现一个带有 'Hello everyone!' 的窗口。如果你点击 Hello everyone! 按钮，Shell 将输出文本 'You just clicked me!'。这很简单，但展示了几行代码可以实现什么。

![](img/b81521b57a17d06e8550659ac0dc5b51_74_0.png)

### 步骤 6
你还可以在 Tkinter 窗口中同时显示文本和图像。但是，仅支持 GIF、PGM 或 PPM 格式。因此，在使用代码之前，请找到一张图像并将其转换。下面是一个使用 BDM Publishing 徽标的示例：

```python
from tkinter import *

root = Tk()
logo = PhotoImage(file="/home/pi/Downloads/BDM_logo.gif")
w1 = Label(root, root.title("BDM Publications"),
           image=logo).pack(side="right")
content = """ From its humble beginnings in 2004,
the BDM brand quickly grew from a single publication
produced by a team of just two to one of the biggest
names in global bookazine publishing, for two simple
reasons. Our passion and commitment to deliver the
very best product each and every volume. While
the company has grown with a portfolio of over 250
publications delivered by our international staff,
the foundation that it has been built upon remains
the same, which is why we believe BDM isn't just
the first choice it's the only choice for the smart
consumer. """
w2 = Label(root,
           justify=LEFT,
           padx = 10,
           text=content).pack(side="left")

root.mainloop()
```

### 步骤 7
前面的代码相当冗长，主要是因为 content 变量中包含了公司网站 BDM 关于页面的一部分。你显然可以更改 content、root.title 和 图像以满足你的需求。

![](img/b81521b57a17d06e8550659ac0dc5b51_74_1.png)

### 步骤 8
你还可以创建单选按钮。试试：

```python
from tkinter import *

root = Tk()

v = IntVar()

Label(root, root.title("Options"), text="""Choose
a preferred language:""",
      justify = LEFT, padx = 20).pack()

Radiobutton(root,
            text="Python",
            padx = 20,
            variable=v,
            value=1).pack(anchor=W)

Radiobutton(root,
            text="C++",
            padx = 20,
            variable=v,
            value=2).pack(anchor=W)

mainloop()
```

### 步骤 9
你还可以创建复选框，并带有按钮和输出到 Shell：

```python
from tkinter import *
root = Tk()

def var_states():
    print("Warrior: %d,\nMage: %d" % (var1.get(),
                                      var2.get()))

Label(root, root.title("Adventure Game"),
      text=">>>>>>>>>>>>Your adventure role<<<<<<<<<<<").grid(row=0, sticky=N)
var1 = IntVar()
Checkbutton(root, text="Warrior", variable=var1).grid(row=1, sticky=W)
var2 = IntVar()
Checkbutton(root, text="Mage", variable=var2).grid(row=2, sticky=W)
Button(root, text='Quit', command=root.destroy).grid(row=3, sticky=W, pady=4)
Button(root, text='Show', command=var_states).grid(row=3, sticky=E, pady=4)

mainloop()
```

### 步骤 10
步骤 9 中的代码向 Tkinter 引入了一些新的几何元素。请注意 sticky=N、E 和 W 参数。这些参数描述了复选框和按钮的位置（北、东、南、西）。row 参数将它们放在不同的行上。试着摆弄一下，看看你会得到什么。

![](img/b81521b57a17d06e8550659ac0dc5b51_74_2.png)

