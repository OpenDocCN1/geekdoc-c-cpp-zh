

num2=1
dat="ping -c 1 127.0.0.%d" % num1
dat1="ping -c 1 127.0.0.%d" % num2
#a=os.system(dat1)
#a=os.system(dat)
def mythread(x):
    a=os.system(x)
mythread(dat1)
mythread(dat)

运行时我们得到相同的结果。现在，我们将使用 Python 模块 threads。

```
>>> help('threading')
Help on module threading:

NAME
    threading - Thread module emulating a subset of Java's threading model.

FILE
    /usr/lib/python2.6/threading.py

MODULE DOCS
    http://docs.python.org/library/threading

CLASSES
    __builtin__.object
        thread._local
            _Verbose(_builtin__object)
                Thread
    class Thread(_Verbose)
    ...
```

## Ping 测试

```
#python ping2.py
from threading import Thread
import os
num1=2
num2=1
dat="ping -c 1 127.0.0.%d" % num1
dat1="ping -c 1 127.0.0.%d" % num2
def mythread(x):
    a=os.system(x)
a=Thread(target=mythread, args=(dat1,))
c=Thread(target=mythread, args=(dat,))
b=Thread(target=mythread, args=(dat,))
a.start()
b.start()
c.start()
```

## 结果如下

```
PING 127.0.0.2 (127.0.0.2) 56(84) bytes of data.
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_req=1 ttl=64 time=0.022 ms
--- 127.0.0.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.022/0.022/0.022/0.000 ms
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_req=1 ttl=64 time=0.020 ms
--- 127.0.0.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.020/0.020/0.020/0.020 ms
From 127.0.0.1 icmp_seq=1 Destination Host Unreachable
--- 127.0.0.2 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms
```

注意，我首先使用了不可达的地址。当它暂停时，另一个线程会立即启动并触发另一个线程。第一个被 ping 两次的地址有 0% 的丢包率，但第一个线程直到结束才完成。这里是另一种略有不同的线程类型。

```
>>> help('thread')
Help on built-in module thread:
NAME
thread
FILE
(built-in)
MODULE DOCS
http://docs.python.org/library/thread
DESCRIPTION
This module provides primitive operations to write multi-threaded programs.
The 'threading' module provides a more convenient interface.
CLASSES
__builtin__object
lock
exceptions.Exception(exceptions.BaseException)
error
...
```

## Ping 测试 2

```
#ping3.py
import os
import thread
num1=2
num2=1
dat="ping -c 1 127.0.0.%d" % num1
dat1="ping -c 1 127.0.0.%d" % num2
def mythread(x,y):
    a=os.system(x)
    print "thread %s" % t
    lock.release()
lock=thread.allocate_lock()
z=thread.start_new_thread(mythread, ("thread0",dat1,))
v=thread.start_new_thread(mythread, ("thread1",dat,))
```

注意，我们使用不同的语法来启动线程：

```
start_new_thread
start_new_thread(...)
start_new_thread(function, args[, kwargs])
(start_new() is an obsolete synonym)
```

我们可以在其他脚本中使用 while 循环添加更多参数。此脚本可运行，但由于循环逻辑始终为 true，它会冻结。根据计算机的性能能力，它还可能导致计算机死机。让我们看看输出。

```
python ping3.py
-1217881232
-1226269840
PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_req=1 ttl=64 time=0.025 ms
--- 127.0.0.1 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.025/0.025/0.025/0.000 ms
thread thread1
PING 127.0.0.2 (127.0.0.2) 56(84) bytes of data.
From 127.0.0.1 icmp_seq=1 Destination Host Unreachable
--- 127.0.0.2 ping statistics ---
1 packets transmitted, 0 received, +1 errors, 100% packet loss, time 0ms
thread thread0
```

```
^CTraceback (most recent call last):
File 'ping4.py', line 20, in <module>
while 1: pass
KeyboardInterrupt
```

我必须在系统死机前手动中断。看着 CPU 飙升到 100% 很有趣，但由于 while 循环无论结果如何都始终为 true，它永远不会退出。这是一个与 'z' 和 'v' 的迭代有关的逻辑错误。归根结底，处理逻辑问题花费的时间可能远多于处理实际线程问题。

循环也可以让事情变得更简单、更清晰。请记住以下几点。

```
#ping4.py
import threading
def mythread(x):
    print 'Worker: %s' % x
    return
threads=[]
for i in range(3):
    t=threading.Thread(target=mythread,args=(i,))
    threads.append(t)
    t.start()
```

## 8 EasyGUI

### 8.1 EasyGUI

EasyGUI 是快速启动并运行带有友好界面的小程序的方法。本书的目标是直接上手，通过实践学习。到目前为止，我们已使用 Python 编程语言非常快速地创建了一些简单程序。EasyGUI 允许你以线性方式编程，并在需要时弹出输入/输出对话框。你可以从 http://easygui.sourceforge.net/ 下载 'easygui'，或运行 “easy_install easygui”，或运行 “pip install python-easygui”。

下载页面包含一个 zip 文件，其中包含 'easygui.py' 和其他几个文档。我们在这里只需要 'easygui.py'。将此 easygui.py 文件放置与程序相同的目录中。下一步是确保已安装 Tkinter 包。我使用 python-tk

使用 Tkinter 编写 Python 的 'Tk' 应用程序。将 EasyGUI 视为一组充当 'Tkinter' 工具包包装器的函数或方法很有帮助，旨在让你无需了解 'Tkinter' 内部机制即可简化并快速构建 GUI。以下是你的第一个示例：

```
#first.py first graphical app
from easygui import *
msgbox("Hello World. I like EasyGui")
```

### 图 0.1: first.py

仅用两行代码，你就创建了一个图形消息框 'msgbox'。如果直接使用 'Tkinter'，这需要几行更多代码。让我们创建另一个带有图像的脚本。请确保使用 'gif' 图像，而不是 'png' 或 'jpg'，因为没有 python-pil (Python Image Library) 不支持这些格式。你可以稍后安装该库并尝试其他图像格式。

```
#second.py with image jandb.gif
from easygui import *
image="logo.gif"
msgbox("My new Logo",
ok_button="Enter", image=image)
```

### 图 0.2: second.py

最佳示例是 easygui 自带的 'demo.py'。如果没有，请运行以下代码：

```
#demo.py
from easygui import *
import sys
while 1:
    msgbox("Hello, world!")
    msg = "What is your favorite flavor?"
    title = "Ice Cream Survey"
    choices = ["Vanilla", "Chocolate", "Strawberry", "Rocky Road"]
    choice = choicebox(msg, title, choices)
# note that we convert choice to string, in case
# the user canceled the choice, and we got None.
msgbox("You chose: " + str(choice), "Survey Result")
msg = "Do you want to continue?"
title = "Please Confirm"
if ccbox(msg, title): # show a Continue/Cancel dialog
    pass # user chose Continue
else:
    sys.exit(0) # user chose Cancel
```

![](img/500fa2fbde6ba78103d41f877ba6eb8c_87_0.png)

![](img/500fa2fbde6ba78103d41f877ba6eb8c_87_1.png)

![](img/500fa2fbde6ba78103d41f877ba6eb8c_88_0.png)

![](img/500fa2fbde6ba78103d41f877ba6eb8c_88_1.png)

注意，运行 'demo.py' 时，它还会更改 'choices=[]' 的顺序，你可以通过更有创意地调整选择来修复此问题。例如：“choices=['A Vanilla', 'C Chocolate', 'B Strawberry', 'R Rocky Road']”。为了体验更实际的操作，我们将创建一个名为 'data.csv' 的 'csv' 文件以供读取。它将包含以下内容：

| 0a | 0b | 0c | 0d |
|---|---|---|---|
| 1a | 1b | 1c | 1d |
| 2a | 2b | 2c | 2d |

```
#third.py
# call data.csv
from easygui import *
result=[]
blah=open("data.csv", "r")
for i in blah.readlines():
    result.append(i)
textbox("data", "title", result)
# don't forget you can still use console
```

