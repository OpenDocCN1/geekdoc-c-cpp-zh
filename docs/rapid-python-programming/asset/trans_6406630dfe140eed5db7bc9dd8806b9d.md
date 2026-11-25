

```
print result
blah.close()
```

图 0.4:
third.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_89_0.png)

另请注意，如果 '.csv' 文件过长，'textbox' 会自动换行。你可以使用 'codebox()'，它不会换行。你也可以不使用循环来执行相同的操作，因为文件本质上一开始就是一个列表。

```python
#fourth.py
from easygui import *
filename="data.csv"
file=open(filename, "r")
text = file.readlines()
file.close()
codebox("Contents" + filename, "Display File", text)
```

总而言之，使用列出的脚本（包括 'easygui' 演示），你足以快速编写基本的 GUI 应用程序。你会发现的局限性包括独特性、设计、框类型、按钮外观、框类型、消息位置、大小和字体。既然你已经了解了 EasyGui，你可以将局限性与为实现这些任务而需要编写的代码量进行权衡，以获得完全的创造控制权。目前，请修改 'easygui.py' 以更改其中一些字体和功能，直到遇到局限性为止。为了在实践中演示本课，请从上一章导入 'apartment.py' 到我们的新程序 'apt.py' 中。首先让我们回顾 'apartment3.py'：

```python
#apartment3.py
# required information:10 units with 2 bedrooms, 8 covered parking
#1 pool, x rooms, 15 people
class complex:
    def __init__(self, unit, parking, pool, rooms, people):
        self.unit=unit
        self.parking=parking
        self.pool=pool
        self.rooms=rooms
        self.people=people
    def calc(self):
        self.capacity=float(self.people)/self.rooms
        self.uncovered=100-(float(self.parking)/self.people*100)
        self.rooms=10*2
        self.freerooms=self.rooms-self.people
    def result(self):
        print "The complex is at %g capacity" % self.capacity
        print "There are %g percent people with uncovered parking" % self.uncovered
        print "We have %g rooms" % self.rooms
        print "We have %g free rooms left" % self.freerooms
if __name__=="__main__":
    myCo=complex(10,8,1,20,15)
    myCo.calc() # these are tied together initialize
    myCo.result() # these are tied together
```

我们需要添加 if 语句以在外部运行此程序。为此，你首先应检查传递给 'textbox' 函数的信息是否为列表形式。现在，我们需要更改那些 print 语句。

```python
#apartment4.py
# required information:10 units with 2 bedrooms, 8 covered parking
#1 pool, x rooms, 15 people
class complex:
    def __init__(self, unit, parking, pool, rooms, people):
        self.unit=unit
        self.parking=parking
        self.pool=pool
        self.rooms=rooms
        self.people=people
    def calc(self):
        self.capacity=float(self.people)/self.rooms
        self.uncovered=100-(float(self.parking)/self.people*100)
        self.rooms=10*2
        self.freerooms=self.rooms-self.people
    def result(self):
        a="The complex is at %g capacity "% self.capacity
        b="There are %g percent people with uncovered parking "% self.uncovered
        c="We have %g rooms "% self.rooms
        d="We have %g free rooms left"% self.freerooms
        data=[a,b,c,d]
        return data
if __name__=="__main__":
    myCo=complex(10,8,1,20,15)
    myCo.calc()
    for i in myCo.result():
        print i
```

我们有能力将程序集成到我们的 'apt.py' EasyGUI 程序中。为了整洁的展示，让我们在列表中的每个对象上添加 \n（换行），以便我们的数据分行显示。

```python
#use and import apartment4.py
#apt.py
from apartment4 import *
from easygui import *
myCo=complex(10,8,1,20,15)
myCo.calc()
data=[]
for i in myCo.result():
    data.append(i+"\n")
textbox("apt data", "Apartment Complex", data)
```

图 0.5: Apartment

![](img/500fa2fbde6ba78103d41f877ba6eb8c_92_0.png)

- 1. 已导入两个程序 'apartment.py' 和 'easygui.py'
- 2. 初始化程序 'myCo'
- 3. 创建列表 data=[]
- 4. 使用循环语句填充列表
- 5. 将 data[] 添加到我们的 'textbox' 中。

集成我们的程序以进行图形输出只需六行代码。唯一缺少的是多行输入框。请随时查看 'easygui' 中下面列出的示例。

```
multenterbox(msg="Fill in values for the fields. "
,title= " "
,fields=()
,values=()
)
```

例如：

```
msg = "Enter your personal information"
title = "Credit Card Application"
fieldNames = ["Name","Street Address","City","State","ZipCode"]
fieldValues = [] # we start with blanks for the values
fieldValues = multenterbox(msg,title,fieldNames)
```

使用上面的示例，让我们将其添加到我们的代码 'extra.py' 中。

```python
#!/usr/bin/python
#use and import apartment4.py
# extra.py
from apartment4 import *
from easygui import *
msg="Enter Fields"
title="Apartment Complex"
fieldNames=["unit","parking","pool","rooms","people"]
fieldValues=[]
fieldValues=multenterbox(msg,title,fieldNames,fieldValues)
fd=fieldValues #print fd[0]
#myCo=complex(10,8,1,20,15)
myCo=complex(int(fd[0]),int(fd[1]),int(fd[2]),int(fd[3]),int(fd[4]))
myCo.calc()
data=[]
for i in myCo.result():
    data.append(i+"\n")
textbox("apt data", "Apartment Complex", data)
```

图 0.6:
Apartment input

![](img/500fa2fbde6ba78103d41f877ba6eb8c_93_0.png)

大约用 '11' 行代码，我们为公寓综合体添加了输入字段。你可以在 'easygui.py' 文件中找到许多其他示例。你可以通过将 'fd=fieldValues' 包装为 'int(fd)' 并将每个字段添加到 'complex()' 来改进此代码。你也可以使用循环来填充这些字段。

### 8.1.1 EasyGui 已停止

Stephen Ferg 于 2013 年退出了该项目，但该项目在 2014 年后又被接手。无论如何，该框架简单且非事件驱动。获取一份代码副本，随意进行你选择的修改。

### 8.1.2 练习

- 1. 使用 'easygui' 计算任意两个整数。
- 2. 使用 'tkinter' 创建一个用于任何整数、字符、单词的查找替换程序。

## 9 Tkinter

### 9.1 Tkinter

如你已经发现，EasyGUI 对于快速项目非常出色。你在这里编写的几乎每段代码，以及你即将编写的一些代码，都可以轻松修改为 EasyGUI 界面，只需付出很少努力。既然你了解了 EasyGui 的基础知识，只需稍加额外工作，就可以高效地直接使用 Tkinter。

#### 9.1.1 基础

一个基本列表

```python
#food.py
list= ['milk', 'cheese', 'fruit', 'chicken']
print list
```

下面是我们的食物项目列表。要将其写入 'Tk GUI'，我们导入库并用以下几行代码包装代码：

```python
#fooda.py
from Tkinter import *
root=Tk()
list= ['milk', 'cheese', 'fruit', 'chicken']
print list
root.mainloop()
```

图 0.1:  
fooda.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_95_0.png)

要关闭程序，你需要使用鼠标单击刚创建的窗口右上角的 'x'。

如你所见，它并没有在窗口中确切显示项目，直到执行 'root.mainloop()' 才会出现。我们需要准备数据，以便插入到 'X' 显示或窗口显示中。

```python
#foodb.py
from Tkinter import *
root=Tk()
listb=Listbox(root)
listb.pack()
list=['milk', 'cheese', 'fruit', 'chicken']
print list
root.mainloop()
```

图 0.2:
foodb.py

![](img/500fa2fbde6ba78103d41f877ba6eb8c_96_0.png)

运行此代码时，你会注意到外观有细微差别。根窗口内有一个 'Listbox'。'listbox.pack()' 将 'listbox' 放入根窗口中以显示。我们现在需要做的就是将列表循环到 'listbox.pack()' 中。

```python
#foodc.py
from Tkinter import *
root=Tk()
listb=Listbox(root)
listb.pack()
list=['milk', 'cheese', 'fruit', 'chicken']
for item in list:
    listb.insert(END, item)
print list
root.mainloop()
```

图 0.3:
foodc.py

