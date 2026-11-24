

## 语法 8.1 集合和字典字面量

```python
colors = { "Red", "Green", "Blue" }
```

集合和字典的元素用花括号括起来。

```python
favoriteColors = { "Romeo": "Green", "Adam": "Red" }
```

字典包含键/值对。

```python
emptyDict = {}
```

一对空花括号是一个字典。

在图 7 中，我们展示了一个项目集合的字典对象，其中键与值之间的映射由箭头指示。

![](img/750b92790cdabe8df976962ba8bc905d_438_0.png)

每个条形码（键）都与一本书（值）关联。在 Python 中，你可以将键/值对存储在字典中。

![](img/750b92790cdabe8df976962ba8bc905d_438_1.png)

图 7 一个字典

## 8.2.1 创建字典

假设你需要编写一个程序，在手机联系人列表中查找某人的电话号码。你可以使用一个字典，其中姓名作为键，电话号码作为值。字典还允许你将多个人与给定号码关联。

这里我们为包含四个条目的联系人列表创建一个小字典（参见图 8）：

```python
contacts = { "Fred": 7235591, "Mary": 3841212, "Bob": 3841212, "Sarah": 2213278 }
```

每个键/值对之间用冒号分隔。你将键/值对用花括号括起来，就像创建集合一样。当花括号包含键/值对时，它们表示一个字典，而不是集合。唯一的歧义情况是空 {}。按照惯例，它表示一个空字典，而不是空集合。

![](img/750b92790cdabe8df976962ba8bc905d_438_2.png)

图 8 包含四个条目的字典

你可以使用 dict 函数创建字典的副本：

```python
oldContacts = dict(contacts)
```

## 8.2.2 访问字典值

使用 [] 运算符访问与键关联的值。

下标运算符 [] 用于返回与键关联的值。语句
print("Fred's number is", contacts["Fred"])
打印 7235591。

in 运算符用于测试键是否在字典中。

请注意，字典不是像列表这样的序列类型容器。尽管下标运算符用于字典，但你不能通过索引或位置访问项目。值只能使用其关联的键来访问。
提供给下标运算符的键必须是字典中的有效键，否则将引发 KeyError 异常。要查找键是否存在于字典中，请使用 in（或 not in）运算符：

```python
if "John" in contacts:
    print("John's number is", contacts["John"])
else :
    print("John is not in my contact list.")
```

通常，如果键不存在，你希望使用默认值。例如，如果 Fred 没有号码，你希望改为拨打号码查询服务。与其使用 in 运算符，不如直接调用 get 方法并传递键和默认值。如果没有匹配的键，则返回默认值：

```python
number = contacts.get("Fred", 411)
print("Dial " + number)
```

## 8.2.3 添加和修改项目

可以使用 [] 运算符添加或修改新项目。

字典是一个可变容器。也就是说，你可以在创建后更改其内容。你可以使用下标运算符 [] 添加新项目，就像使用列表一样（参见图 9）：

```python
contacts["John"] = 4578102
```

要更改给定键关联的值，请在现有键上使用 [] 运算符设置新值：

```python
contacts["John"] = 2228102
```

有时你可能不知道创建字典时会包含哪些项目。你可以这样创建一个空字典：

```python
favoriteColors = {}
```

并根据需要添加新项目：

```python
favoriteColors["Juliet"] = "Blue"
favoriteColors["Adam"] = "Red"
favoriteColors["Eve"] = "Blue"
favoriteColors["Romeo"] = "Green"
```

![](img/750b92790cdabe8df976962ba8bc905d_440_0.png)

## 8.2.4 删除项目

使用 pop 方法删除字典条目。

要从字典中删除项目，请以键作为参数调用 pop 方法：

```python
contacts.pop("Fred")
```

这将删除整个项目，包括键及其关联的值（参见图 10）。

pop 方法返回被删除项目的值，因此你可以使用它或将其存储在变量中：

```python
fredsNumber = contacts.pop("Fred")
```

如果键不在字典中，pop 方法将引发 KeyError 异常。为了防止引发异常，你可以在字典中测试键：

```python
if "Fred" in contacts:
    contacts.pop("Fred")
```

## 8.2.5 遍历字典

你可以使用 for 循环遍历字典中的单个键：

```python
print("My Contacts:")
for key in contacts :
    print(key)
```

此代码片段的结果如下：

```
My Contacts:
Sarah
Bob
John
Mary
Fred
```

请注意，字典以优化效率的顺序存储其项目，这可能不是添加项目的顺序。（与集合一样，字典使用哈希表——参见专题 8.1。）

要在循环体中访问与键关联的值，可以将循环变量与下标运算符一起使用。例如，这些语句打印联系人的姓名和电话号码：

```python
print("My Contacts:")
for key in contacts :
    print("%-10s %d" % (key, contacts[key]))
```

格式如下：

```
My Contacts:
Sarah 2213278
Bob 3841212
John 4578102
Mary 3841212
Fred 7235591
```

访问键的顺序基于项目在内部存储的顺序。要按排序顺序遍历键，可以将 sorted 函数作为 for 循环的一部分使用：

```python
print("My Contacts:")
for key in sorted(contacts) :
    print("%-10s %d" % (key, contacts[key]))
```

现在，联系人列表将按姓名顺序打印：

```
My Contacts:
Bob 3841212
Fred 7235591
John 4578102
Mary 3841212
Sarah 2213278
```

你也可以使用 values 方法遍历项目的值而不是键。这对于创建包含字典中所有电话号码的列表很有用：

```python
phoneNumbers = [] # Create an empty list.
for number in contacts.values() :
    phoneNumbers.append(number)
```

或者，你可以将 values 方法的结果传递给 list 函数来创建相同的列表：phoneNumbers = list(contacts.values())

说明字典用法的一个简单示例是电话数据库，其中姓名与电话号码关联。在下面的示例程序中，findNames 函数在字典中搜索与给定号码关联的所有姓名。printAll 函数生成所有项目的字母顺序列表。

ch08/telephone.py

```python
##
# This program maintains a dictionary of name/phone number pairs.
#

def main() :
    myContacts = {'Fred': 7235591, 'Mary': 3841212,
                  'Bob': 3841212, 'Sarah': 2213278 }

    # See if Fred is in the list of contacts.
    if 'Fred' in myContacts :
        print("Number for Fred:", myContacts['Fred'])
    else :
        print("Fred is not in my contact list.")

    # Get and print a list of every contact with a given number.
    nameList = findNames(myContacts, 3841212)
    print("Names for 384-1212:", end="")
    for name in nameList :
        print(name, end=" ")
    print()

    # Print a list of all names and numbers.
    printAll(myContacts)

# Find all names associated with a given telephone number.
# @param contacts the dictionary
# @param number the telephone number to be searched
# @return the list of names
def findNames(contacts, number) :
    nameList = []
    for name in contacts :
        if contacts[name] == number :
            nameList.append(name)
    return nameList

# Print an alphabetical listing of all dictionary items.
# @param contacts the dictionary
def printAll(contacts) :
    print("All names and numbers:")
    for key in sorted(contacts) :
        print("%-10s %d" % (key, contacts[key]))

# Start the program.
main()
```

