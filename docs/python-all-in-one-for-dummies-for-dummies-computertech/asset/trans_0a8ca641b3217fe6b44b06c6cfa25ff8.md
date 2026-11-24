
# 定义一个名为 Member 的新类。
class Member:
    """ Create a new member. """
    def __init__(self, username, fullname):
        # Define attributes and give them values.
        self.username = username
        self.fullname = fullname

# 类在第一个未缩进行处结束。
# 创建一个名为 new_guy 的 Member 类实例
new_guy = Member('Rambo', 'Rocco Noe')
# 查看实例中的内容，以及其各个属性。
print(new_guy)
print(new_guy.username, new_guy.fullname)
print() # 仅打印一个空行。
# 更改 new_guy 的用户名，然后再次打印两个属性。
new_guy.username = "Princess"
print(new_guy.username, new_guy.fullname)

Rambo
Rocco Noe
Princess
Rocco Noe

图 6-7：更改对象属性的值。

如果你打算处理日期和时间，则需要导入 datetime 模块，因此在文件顶部（甚至在 class Member: 行之前）导入。然后你可以在类中为属性赋值的其他行之前或之后添加这些行：

```
import datetime as dt

# Define a new class named Member.
class Member:
    """ Create a new member. """
    def __init__(self, username, fullname):
        # Define attributes and give them values.
        self.username = username
        self.fullname = fullname
        # Default date_joined to today's date.
        self.date_joined = dt.date.today()
        # Set is_active to True initially.
        self.is_active = True
```

如果你忘记在代码顶部导入 datetime，运行代码时会收到错误消息，提示它不知道 dt.date.today() 是什么意思。只需在代码顶部添加导入行，然后重试即可。

## 将数据更改持久化

也许你在想，创建所有这些不同的类和对象有什么意义，因为程序一结束一切就会不复存在。如果你无法将信息“永久”存储，并用它来控制成员登录网站或其他操作，那么创建一个“成员”意味着什么？

说实话，单靠它本身并没有任何好处……但是，你使用类和对象创建和管理的所有数据都可以 _持久化_（无限期保留），并通过将这些数据存储在某种外部文件（通常是数据库）中，随时供你使用。

我们将在本书第 3 本中介绍持久化数据的相关内容。但首先，你真的需要学习核心 Python 基础知识，因为如果你不了解本书中讨论的所有内容（即本书所讲的内容），就几乎不可能理解那部分是如何工作的。

无需为 `date_joined` 和 `is_active` 属性向类传递任何新数据，因为这些值可以由代码确定。

请注意，默认值就是默认值：当你首次创建对象时，它会自动分配一个值。但这并不意味着它不能更改。你可以使用以下语法更改这些值，就像更改任何其他属性的值一样：

```
objectname.attributename = value
```

例如，假设你使用 `is_active` 属性来确定用户是否处于活动状态并可以登录你的网站。如果某个成员被证明是个讨厌的网络喷子，你不希望他再登录，那么你可以像这样将 `is_active` 属性更改为 False：

```
newmember.is_active = False
```

## 为类添加方法

你定义的任何对象都可以拥有任意数量的属性，每个属性都可以随意命名，用于存储 _关于_ 对象的信息，例如狗的品种和颜色，或汽车的品牌和型号。你还可以为任何对象定义自己的方法，方法更像是行为，而不是关于对象的事实。例如，狗可以吃、睡和叫。汽车可以行驶、停止和转弯。方法本质上只是一个函数，就像你在上一章中学到的那样。使其成为方法的是它与特定类以及从该类创建的每个特定对象相关联这一事实。

方法名称通过名称后面跟随的一对括号与对象的属性名称区分开来。要定义类中的方法，请对每个方法使用以下语法：

```
def methodname(self[, param1, param2, ...]):
```

将 methodname 替换为你选择的名称（全部小写，不含空格）。保留 self 这个词，作为对类所定义对象的引用。你也可以在 self 之后使用逗号传递参数，就像任何其他函数一样，但这完全是可选的。永远不要输入方括号（[ ]）。它们仅在语法中显示，以表示 self 之后的参数名称是允许的，但不是必需的。

让我们创建一个名为 .show_date_joined() 的方法，它以格式化字符串返回用户的姓名和加入日期。以下是定义此方法的代码示例：

```
# Define methods as functions, use self for "this" object.
def show_date_joined(self):
    return f"{self.fullname} joined on {self.date_joined:%m/%d/%y}"
```

该方法的名称是 show_date_joined。调用该方法时，它的任务只是将一些格式良好的文本组合在一起，显示成员的全名和加入日期。请确保将 def 缩进到与第一个 def 相同的级别，因为这些方法不能缩进在属性下方。

要从代码中调用该方法，请使用以下语法：

```
objectname.methodname()
```

将 objectname 替换为你引用的对象的名称。将 methodname 替换为你要调用的方法的名称。包括括号（不含空格），如果类中括号内的唯一参数是 self 参数，则将其留空。图 6-8 显示了一个完整示例。

请注意，在图 6-8 中，show_date_joined() 方法是在类内部定义的。其 def 缩进到与第一个 def 相同的级别。方法执行的代码缩进在其下方。在类外部，new_guy = Member('romo', 'Rocco Moe') 创建了一个名为 new_guy 的新成员。然后 new_guy.show_date_joined() 执行 show_date_joined() 方法，进而显示 Rocco Moe joined 12/06/18，即我运行代码的那一天。

```
import datetime as dt

# Define a new class named Member.
class Member:
    def __init__(self, username, firstname, lastname):
        # Define attributes and give them values.
        self.username = username
        self.firstname = firstname
        self.lastname = lastname
        self.fullname = firstname + " " + lastname
        # Set date_joined to today's date.
        self.date_joined = dt.date.today()
        # Set is_active to True initially.
        self.is_active = True

    # Methods for each instance created (Instance Methods)
    # A method to return a formatted string with showing date joined.
    def show_date_joined(self):
        return f"{self.fullname} joined on {self.date_joined:%m/%d/%y}"

    # The class ends at the first non-indented line.
# Create an instance of the Member class: named it new_guy.
new_guy = Member("hobbs", "Rocco Moe")
# Try out the show_date_joined method.
print(new_guy.show_date_joined())

Rocco Moe joined on 12/06/18
```

图 6-8 更改对象属性的值。

### 向方法传递参数

你可以像向函数传递数据一样，通过在括号内使用参数名称将数据传递给方法。但是，请记住 self 始终出现在第一位，并且它永远不会接收来自外部的数据。例如，假设你想创建一个名为 .activate() 的方法，如果用户被允许登录，则将其设置为 True，如果用户不允许登录，则设置为 False。无论你传入什么，都会被分配给 .is_active 属性。以下是在代码中定义该方法的示例：

```
# Method to activate (True) or deactivate (False) account.
def activate(self, yesno):
    """ True for active, False to make inactive """
    self.is_active = yesno
```

我们放入的文档字符串是可选的。但是，当你在 VS Code 中输入相关代码时，它会出现在屏幕上，因此可以很好地提醒你可以传入什么内容。执行时，该方法不会在屏幕上显示任何内容，它只是将该成员的 .is_active 属性更改为你作为 yesno 参数传入的任何值。

![](img/dcee1ad8be3cf272156328b546ca6285_243_0.png)

理解方法本质上只是一个函数很有帮助。方法与通用函数的不同之处在于，方法始终与某个类相关联。因此，它不像函数那样通用。
