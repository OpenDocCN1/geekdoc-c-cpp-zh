

默认情况下，新账户在一年后过期。因此，此类首先设置一个名为 expiry_days 的类变量，其值为 365，以便在后续代码中从当前日期计算过期日期。稍后你将看到，我们使用类变量来定义 expiry_days，是因为我们可以从子类为其赋予新值。

为了保持代码示例简洁清晰，此版本的 Member 类仅接受两个参数：first_name 和 last_name。

图 6-15 展示了使用名为 Joe 的假设成员测试代码的示例。打印 Joe 的 first_name、last_name 和 expiry_date，显示了当你传入 first_name Joe 和 last_name Anybody 时，你期望类所做的操作。运行代码时，expiry_date 应该是运行代码当天的一年后。

```python
import datetime as dt

# Base class is used for all kinds of Members.
class Member:
    """ The Member class attributes and methods are for everyone """
    # By default, a new account expires in one year (365 days)
    expiry_days = 365

    def __init__(self, first_name, last_name):
        # Attributes (instance variables) for everybody.
        self.first_name = first_name
        self.last_name = last_name

        # Set expiry_date from today's date.
        self.expiry_date = dt.date.today() + dt.timedelta(days=self.expiry_days)

# Outside the class now.
joe = Member('Joe', 'Anybody')
print(joe.first_name)
print(joe.last_name)
print(joe.expiry_date)
```

## 图 6-15：简化的 Member 类。

现在假设你的真实意图是创建两种不同类型的用户：管理员和普通用户。这两种类型的用户都将拥有 Member 类提供的属性。因此，通过将这些用户类型定义为 Member 的子类，你会自动赋予它们相同的属性（以及方法，如果有的话）。

## 定义子类

要定义子类，请确保将光标置于基类下方且没有缩进，因为子类不是基类的一部分，也不包含在基类内。要定义子类，请使用以下语法：

```
class subclass_name(baseclass_name):
```

将 subclass_name 替换为你想为该子类起的任何名称。将 baseclass_name 替换为在基类顶部定义的基类名称。例如，要创建一个名为 Admin 的 Member 子类，请使用以下内容：

```
class Admin(Member):
```

要创建另一个名为 User 的子类，请添加以下代码：

```
class User(Member):
```

如果将类留空，你将无法测试它们，因为会收到一条错误消息，指出类为空。但是，你可以将 pass 这个词作为每个类中的第一条命令。这是你在告诉 Python：“是的，我知道这些类是空的，但让它通过，不要抛出错误消息。”你可以在每个类上方添加注释，以提醒自己每个类的用途，如下所示：

```
# Subclass for Admins.
class Admin(Member):
    pass

# Subclass for Users.
class User(Member):
    pass
```

使用子类时，无需直接引用 Member 类。管理员和普通用户都会自动继承所有 Member 的内容。因此，例如，要创建一个名为 Annie 的 Admin，你将使用以下语法：

```
ann = Admin('Annie', 'Angst')
```

要创建一个 User，请使用 User 类和用户名执行相同的操作。例如：

```
uli = User('Uli', 'Ungula')
```

我们在图 6-16 的代码中添加了几条 `print` 语句，以便你可以查看创建这两个用户的结果。Annie 是一个 `Admin`，而 `Uli` 是一个 `User`，但两者都会自动获得分配给成员的所有属性。（`Member` 类位于图片中显示的代码上方。我们省略了它，因为它未发生更改。）

```
# Subclass for Admins.
class Admin(Member):
    pass

# Class for Users.
class User(Member):
    pass

# Outside the class now.
ann = Admin("Annie", "Angst")
print(ann.first_name)
print(ann.last_name)
print(ann.expiry_date)

uli = User("Uli", "Ungula")
print(uli.first_name)
print(uli.last_name)
print(uli.expiry_date)
```

## 图 6-16：创建和测试 Admin 和 User 类。

在这里你所学到的是，子类接受基类接受的所有不同参数，并将它们分配给属性，这与 `Person` 类相同。但到目前为止，`Admin` 和 `User` 只是成员。换句话说，每个只是一个 `Member` 对象。在现实生活中，这两种类型的成员之间可能会有一些差异。在接下来的章节中，你将学习如何实现这些差异。

## 从子类覆盖默认值

使用子类可以做的最简单的事情之一，就是为基类中具有默认值的属性赋予其他值。例如，在 `Member` 类中，我们创建了一个名为 `expiry_days` 的变量，稍后在类中用于计算过期日期。但假设你希望 `Admin` 账户永不过期（或在荒谬的很长时间后过期，以便仍然有一个日期存在）。

只需在 Admin 类中设置新的 expiry_date（你可以删除 pass 行，因为类不再为空）。这些更改在 Admin 子类中的样子可能如下：

```
# Subclass for Admins.
class Admin(Member):
    # Admin accounts don't expire for 100 years.
    expiry_days = 365.2422 * 100
```

无论你设置什么值都会覆盖默认设置，并用于计算 Admin 的过期日期。因此，普通用户仍然获得 365 天，而 Admin 获得 100 年（365 天乘以 100）。

## 从子类添加额外参数

有时子类的成员拥有其他成员没有的参数值。在这种情况下，你可能希望从子类设置一个基类中不存在的参数。这比仅更改默认值稍微复杂一些，但这是一种常见技术，因此你应该了解。以下段落将通过一个示例引导你。

首先，你的子类需要自己的 def __init__ 行，其中包含基类 __init__ 中的所有内容，加上你想要传递的任何额外内容。例如，假设管理员有一些秘密代码，你希望从 Admin 子类设置该代码。你仍然需要设置名和姓，因此 Admin 子类中的 def __init__ 行将如下所示：

```
def __init__(self, first_name, last_name, secret_code):
```

缩进级别将与其上方的行相同。

接下来，属于基类 Member 的任何参数都需要使用这种看起来有点奇怪的语法在那里设置：

```
super().__init__(param1, param2, ...)
```

请注意开头的 super() 这个词。它是对父类（也称为超类）的引用。它将当前对象视为由父类而非子类创建的对象，因此你可以调用超类的方法。

在你自己的代码中，将 param1、param2 等替换为你想要发送到基类的参数名称。你在参数中提供的信息应该是 Member 参数中已有的所有内容，不包括 self。在此示例中，Member 只期望 first_name 和 last_name，因此此示例的代码是

```
super().__init__(first_name, last_name)
```

你在第一组参数中未提供的任何内容，都可以使用以下代码分配给子类对象：

```
self.secret_code = parametername
```

将 parametername 替换为你未发送到 Member 的参数的名称。在此示例中，这将是 secret_code 参数。因此代码将是：

```
self.secret_code = secret_code
```

图 6-17 展示了一个示例，我们创建了一个名为 Annie 的 Admin 用户，并将 PRESTO 作为她的秘密代码传递。打印她的所有属性表明，她确实仍然拥有正确的过期日期加上一个秘密代码。如你所见，我们还创建了一个名为 Uli 的普通 User。Uli 的数据不受 Admin 更改的影响。

在你的工作示例中，你尚未为普通用户提供秘密代码。如果你现在尝试打印普通用户，将会收到错误，因为该 Python 代码尚未编写为容纳没有秘密代码的用户。

一个解决方案是只需记住普通用户没有秘密代码。因此，在使用应用时，永远不要尝试打印普通用户的秘密代码。但如果代码能为你优雅地处理错误，那将更好。要做到这一点，你需要确保每个用户的账户都与一个秘密代码关联。对于普通用户，秘密代码将为空，这将阻止他们访问管理员信息。只有管理员才会拥有有效的秘密代码。

如果一个成员最初作为普通成员加入，后来成为管理员，Python 代码只需将空的 secret_code 更改为有效的 secret_code 即可。

