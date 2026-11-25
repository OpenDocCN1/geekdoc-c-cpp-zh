

### 7.1.3 断言

断言常用于调试代码。assert 的格式为 (assert <test>, <message>)。例如。

```python
#assert.py
blah=int(raw_input("enter number greater than 3: "))
assert blah !=3, 'strange why did you enter 3'
```

结果：

```
enter number greater than 3: 3
Traceback (most recent call last):
 File "assert.py", line 9, in <module>
 assert blah !=3, 'strange why did you enter 3'
AssertionError: strange why did you enter 3
```

该语句断言某事为真。如果你输入 '3'，将引发错误，并且断言消息将通过标准输出传递。如果你有一个列表，例如：

```python
list=['hello']
assert len(list) >= 1
```

断言为真且未传递任何消息。你可能需要一个断言来强制某项内容在列表中，因为你可能设计了程序以在列表中至少有一个项目时运行。如果该列表为空，你希望程序以断言消息退出，该消息规定了程序退出的原因。

### 7.1.4 eval

'Eval' 是另一个求值字符串的函数示例。下面的程序还将演示你从来源接收字符串时缺乏信任的问题。

```python
#aaeval.py
a='a'
blah=raw_input("enter numbers: ")
print blah
print "my eval is: " eval(blah)
print "my type is: " type(blah)
```

使用以下来源分 8 次测试此程序：(3, 2.5, a, b, 'b', 2*3, '2*3', "len('hello')")

### 7.1.5 exec

这是在运行时动态执行的。根据你的目标，将 python 与 bash 或其他脚本语言混合使用可能非常有用。

```python
>>> exec 'print "hello"'
```

这是一个更实际的示例：

```python
#exec.py
code = """
def foo(x): return x+1
print 'hello world.'
"""
exec code
print foo(3)
```

结果：

hello world.
4

### 7.1.6 repr

'Repr' 只是显示对象的可打印表示。例如：

```python
#rep.py
i=[]
i.append('blah')
print repr(i)
```

如果你在编码过程中忘记了变量可能是什么，并且需要返回对象的可打印表示，这很有用。如果定义了 '__repr__'，你可以控制级别。

### 7.1.7 switch 或 case

Python 没有像许多其他编程语言那样的 switch 语句（也称为 case 语句）。搜索引擎上的博客会揭示这一点。它并非为该需求而设计。正确使用的 if/else 语句的优雅之处在于提供额外的测试以及相等性检查和默认响应。使用字典不具备这些功能，你可能会发现自己抛出异常不止一次。这是一种可能导致创造性代码的选择，激励你追求改进。下面是一个典型的 'C' 语句示例：请勿输入下面的示例代码。

```c
switch(num){
        case val1: /* code for val1 */
        break;
        case val2: /* code for val2 */
        break;
        default: /* default code nothing chosen */
        break;
}
```

这是一个 bash 中的实际示例，如果你没有安装 'C' 或不了解 'C'，可以测试一下。

```bash
function case1(){
echo "print case1 statement"
}
function case2(){
echo "print case2 statement"
}
function case3(){
echo "print case3 statement"
}
function case4(){
echo "print case4 statement"
}
echo "1) case1"
echo "2) case2"
echo "3) case3"
echo "3) case4"
echo -e "enter number 1-4: "
read blah
case $blah in
1) case1
;;
2) case2
;;
3) case3
;;
4) case4
esac
```

这是一个使用字典创建的 case 或 switch 语句示例：

```python
#case.py
print "0: exit"
print "1: sqr 4"
print "2: list 1-10"
print "3: print even list 1-10"
data=int(raw_input("Enter 0-3: "))
x=4
def exit():
    print "you exited"
def sqr():
    print x*x
def list():
    for x in range(10):
        print x
def even():
    for x in range(1,10):
        if x % 2 == 0:
            print x
blah={0: exit, 1: sqr, 2: list, 3: even }
blah[data]()
```

这可以使用 lambda 重写，但你会遇到额外的限制，例如无法打印语句。不建议在从字典中选择要运行的项目的同时向 lambda 函数传递参数。这违背了 switch 的目的。理念是编写易于理解的代码。Lambda 必须是表达式而不是语句。if-else 仍然是最佳选择。

## 7.2 使用 pass 转换为 OOP

将你的过程式程序转换为面向对象编程风格可以是一个有趣的练习。大多数时候，你只是有一个想法并想立即开始编写代码。请记住，这种方法远远落后于企业应用程序设计的标准，后者会从一开始就使用 'OOP' 对新分类进行原型设计。你的想法有可能发展成需要企业级编程范式的东西。下面的示例在转换过程中保留了代码中的注释。例如，假设你有一个公寓综合体，包含以下内容：

- 10 个带 2 个卧室的单元
- 8 个有顶停车位
- 1 个泳池
- x 个房间
- 15 人

### 计算：

```
rooms=10*2
capacity of filled rooms
uncovered parking
```

理念是先创建变量，然后开始创建计算。

```
unit=10
parking=8
pool=1
rooms=20
people=15
capacity=people/rooms
uncovered=100-(parking/people*100)
rooms=10*2
freerooms=rooms-people
```

现在所有变量都已就位，我们需要将它们打印出来。

```
print "The complex is at %g" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % rooms
print "We have %g free rooms left" % freerooms
```

创建以下脚本：

```python
#apartment.py
# required information:10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
unit=10
parking=8
pool=1
rooms=20
people=15
capacity=float(people)/rooms
uncovered=100-(float(parking)/people*100)
rooms=10*2
freerooms=rooms-people
print "The complex is at %g" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % rooms
print "We have %g free rooms left" % freerooms
```

### 7.2.1 使用 pass 转换为 OOP

创建名为 complex 的类。接下来，使用 'myCo' 调用方法对象，并用 'myCo.var' 等重命名初始变量... 注意哪些变量未被调用。

```python
#apartment1.py
# required information:10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
class complex:
    pass
myCo=complex()
myCo.unit=10
myCo.parking=8
myCo.pool=1
myCo.rooms=20
myCo.people=15
capacity=float(myCo.people)/myCo.rooms
uncovered=100-(float(myCo.parking)/myCo.people*100)
myCo.rooms=10*2
freerooms=myCo.rooms-myCo.people
print "The complex is at %g capacity" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % myCo.rooms
print "We have %g free rooms left" % freerooms
```

### 7.2.2 转换的初始化方法

创建 '__init__' 方法并添加参数。接下来，将原始变量复制粘贴到 '__init__' 方法块中，然后删除 'MyCo' 并为每个变量添加 self。删除单位值，添加参数名称，最后注释掉原始变量。

```python
#apartment2.py
# required information:10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
class complex:
    def __init__(self, unit, parking, pool, rooms, people):
        self.unit=unit
        self.parking=parking
        self.pool=pool
        self.rooms=rooms
        self.people=people
myCo=complex(10,8,1,20,15)
#myCo.unit=10
#myCo.parking=8
#myCo.pool=1
#myCo.rooms=20
#myCo.people=15
#comment out the next two blocks
capacity=float(myCo.people)/myCo.rooms
uncovered=100-(float(myCo.parking)/myCo.people*100)
myCo.rooms=10*2
freeRooms=myCo.rooms-myCo.people
print "The complex is at %g capacity" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" %myCo.rooms
print "We have %g free rooms left "%freeRooms
```

### 7.2.3 最后部分转换

请注意，在工作过程中，你正在注释掉大块代码以供转换。接下来，创建一个计算值的方法和一个打印值的方法。然后将每个变量重命名为 'self.name' 表示法，并初始化 'calc' 方法和 'print' 方法。

```python
#apartment3.py
# required information: 10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
class complex:
    def __init__(self, unit, parking, pool, rooms, people):
        self.unit=unit
        self.parking=parking
        self.pool=pool
```

