

'raw_input()' 如下一个示例所示。你选择的字符串将被复制两次。这是一个警告，建议你不要使用 'input()'，因为它可能会在结果中造成不一致，并提供黑客攻击代码的机会。

### 3.1.2 raw_input()

让我们创建另一个文件 'rawinput.py'

```python
#rawinput.py
x = raw_input("Enter a number or string: ")
print "you entered ", x
```

请测试结果，你会注意到一致性更好。通过检查错误，可以进一步改进：将 'x' 替换为 'x*x'，当你输入一个数字时，你会得到一个 'TypeError'：无法将序列乘以非 int 类型的 'str'。

### 3.1.2.1 猜数程序

```python
#guess.py
number = 10
guess = int(raw_input("Enter a number between 1 & 20: "))
if guess == number:
    print 'Congrats! Correct number is', number
elif guess < number:
    print 'No, try a little higher'
else:
    print 'No, try a little lower'
```

猜数程序将 'raw_input' 包装为名为 'int' 的整数。因此，在你输入数字并按回车后，字符串会被转换为整数。如果你将 'raw_input()' 改为 guess = raw_input("Enter an integer between 1 and 20: ")，'if else' 语句将尝试处理字符串，并默认执行最后的 else 语句。

你可以按照以下方式使用 while 语句包装此代码：

```python
#whileguess.py
number=10
while True:
    guess = int(raw_input('Enter a number between 1 & 20: '))
    if guess == number:
        print 'Congrats! Correct number is', number
        break
    elif guess < number:
        print 'No, try a little higher'
    else:
        print 'No, try a little lower'
```

注意，我添加了 break 语句，如果值为真，它将退出循环。

### 3.1.3 声明函数

最常见的声明函数是一个简单的 'hello' 语句。

```python
#hello.py
def hello():
    print "Hello"
    return
hello()
```

你使用 'hello()' 调用该函数。一个更实用的函数是处理数字的平方。

```python
def square(x):
    return x*x
print square(2) # call the function
```

你可以使用 'raw_input' 扩展此函数。

```python
#inputfunction.py
def square(x):
    return x*x
x = int(raw_input("Enter a number "))
print "input without function ",x
print "input with function ",square(2)
```

这也是局部变量与全局变量的一个温和示例，square 是函数的局部变量，而输入是全局变量。

### 3.1.4 带参数的函数

```python
#function with parameter
#functionpar.py
def areaSquare(a,b):
    return a*b
print areaSquare(2,3)
z=4
y=2
print areaSquare(z,y)
```

### 3.1.5 带默认参数的函数

带默认 'args' 的函数：

```python
#functionarg.py
def tableLeaf(a,b=5):
    return a*b
print tableLeaf(5,10)
print tableLeaf(5)
```

以下是另一种编写方式，可能更容易让其他人理解。

```python
#functionarg.py
def tableLeaf(a,b=5):
    print "area of table.:", a*b
tableLeaf(5,10)
tableLeaf(5)
```

另一个带输入的示例。

```python
#functionarg-input.py
def tableLeaf(a,b=5):
    print "area of table.:", a*b
x = int(raw_input("enter a number: "))
tableLeaf(x)
```

你可以通过添加另一个 'raw_input' 并将其赋值给 'y' 来扩展此功能。然后调用 'tableLeaf(x,y)'。

## 3.2 数据结构

### 3.2.1 help(list)

列表的功能非常广泛，从计算列表中的项目到插入、删除、追加和排序。大约有 50 个属性可用于操作列表。

```python
#mylist.py
mylist = ['cpu', 'monitor', 'printer', 'keyboard', 'mouse']
print 'mylist contains the following:',
for i in mylist:
    print i
print "I have", len(mylist), 'items in mylist'
print "I am adding ink to mylist"
mylist.append('ink')
print "mylist append: ",mylist
mylist.sort()
print "mylist sorted: ",mylist
print "first item in mylist: ",mylist[0]
print "second item in mylist: ",mylist[1]
del mylist[1]
print "removed second item in mylist: ",mylist
```

### 3.2.2 help(tuple)

元组与列表类似，但像字符串一样是不可变的。当你确定它们不会更改时，会使用它们。

```python
#mytuple.py
mytuple = ('pen', 'pencils', 'paper')
print 'mytuple contains: ',mytuple
print 'I have',len(mytuple), 'in mytuple'
drawer = ('ruler', 'paperclips', mytuple)
print 'mytuple and drawer contain: ',drawer
print 'first item in first tuple is : ',drawer[2][0]
```

### 3.2.3 打印语句中的元组

以下属性：“%s” 用于字符串，“%d” 用于整数，“%f” 用于浮点数，默认保留 6 位小数。

```python
#tupleprint.py
book = "Wheel of Time Dragon Reborn"
cost = 45.9
print 'This %s book is %d' % (book, cost)
print 'This %s book is %f' % (book, cost)
print 'This %s book is %6.4f' % (book, cost)
print 'This %s book is %6.2f' % (book, cost)
```

### 3.2.4 字典

help('dict')

字典就像一个地址簿。本示例将使用库存系统。

```python
#inventory.py
inv = {'monitors': 'two', 'printers': 5, 'keyboards':3}
print inv["printers"]
inv["printers"] = 6
print inv["printers"]
print inv
del inv["keyboards"]
print inv
for i,j in inv.iteritems():
    print i,j
```

### 3.2.5 序列

序列的主要特性是能够直接访问索引中的项目或对其进行切片。

```python
#seq.py
x = ["monitor", "keyboard", "cpu", "printer","mouse","paper",
     "cables","laptops"]
print x[0]
print x[0:1]
print x[2:5]
print x[:4]
print x[4:]
print x[-4:]
```

### 3.2.6 关于字符串的更多内容

Python 中的一切都是对象，尤其是字符串。字符串属于类 'str(object)'。

以下是最常用的功能：

- find(...)
- join(...)
- split(...)
- startswith(...)

基本字符串操作：

**请注意缩进！**

```python
#string.py
mystring = "Learning Practical Python"
if 'earning' in mystring:
    print 'found earning'
else:
    print 'did not find string pattern'
if mystring.startswith('Learn'):
    print 'found Learn startswith'
if mystring.find('earn') != -1:
    print 'found earn with find'
change = mystring.split()
print change
delimit = ','
new = delimit.join(change)
print new
comm = new.split(':')
print comm
```

## 3.3 模块

Python 自带大量模块库，可用于从数据库编程、Web 编程到图形和游戏等各种任务。模块是一个包含为重用而定义的函数和变量的文件。最早使用的模块之一是 string 模块，它包含一系列旨在操作字符串的函数。要使用模块，请按以下方式导入它：

```
import string
```

当然，string 是标准库。你可以在另一个文件中构建并保存函数，然后使用 import 加载它们。确保要导入的文件具有 'py' 扩展名。例如，这两个文件：

```python
#hellomodule.py
def hello():
    print "hello"
```

创建另一个文件 'helloprog.py' 并添加以下内容：

```python
#helloprog.py
import hellomodule
hellomodule.hello()
```

然后运行 'python ./helloprog.py'。它应该打印出 'hello'，并且还会创建一个名为 'hellomodule.pyc' 的新文件：'.pyc' 是字节编译文件。它会预编译导入的文件，以便重复使用时加载速度更快。这很有用，因为导入库的加载时间取决于库以及你使用的计算机资源。

### 3.3.1 sys 模块

这是一个重要模块，在处理参数列表时经常使用。

```python
# arg1.py
import sys
print "script name", sys.argv[0]
#print "script arg", sys.argv[1]
#print "script arg list",sys.argv[1:]
```

首先按以下方式运行脚本：*'python ./arg1.py'*。然后取消注释 'sys.argv[1]' 并运行 *python ./arg1.py hello*。取消注释最后的 'sys.argv[1:]' 并运行 *'python ./arg1.py 1 d hello'*。

输出：

```
    script name arg1.py
    script arg hello
    script arg ['1', 'a', 'hello']
```

现在你明白了，列表中的第一个字段本身就是脚本名称。循环可以轻松遍历列表。

```python
# arg.py
import sys
for i in sys.argv:
    print i
```

现在运行它：*'python ./arg.py'*

观察它如何遍历列表中的参数。你可以使用 'if' 语句控制列表。

```python
# arg2.py
import sys
if len(sys.argv) > 1:
    print "Number of arguments:", len(sys.argv)-1
    for i in sys.argv[1:]:
        print i
else:
    print "no arguments..."
```

运行上面的代码：*python ./arg2.py arg1 arg2 hello*

