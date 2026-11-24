

尾随空格。你可以轻松使用 strip() 方法将其删除。这一行创建一个名为 str_balance 的变量（它仍然是字符串），但删除了美元符号、逗号以及任何前导和尾随空格：

```python
# Remove $, commas, leading trailing spaces.
str_balance = (row[4].replace('$', '').replace(',', '')).strip()
```

你可以这样理解第二行：“名为 balance 的新字符串由第五列的内容组成，其中所有美元符号替换为空，所有逗号替换为空，并去除所有前导和尾随空格。” 在该行下方，你可以添加一个逗号，然后再添加一行来创建一个名为 balance 的浮点数，它使用内置的 float() 方法将 str_balance 字符串转换为浮点数。与 int() 类似，float() 也有自己的内置异常处理程序，如果它无法理解要转换为浮点数的内容，则将零作为浮点数的值存储。图 1-11 中的代码显示了转换后的所有内容，包括一行 print()，用于显示转换后所有五列的值。

![](img/dcee1ad8be3cf272156328b546ca6285_311_0.png)

图 1-11：读取 CSV 文件并转换为 Python 数据类型。

## 在 Python 中使用正则表达式

尽管本书假设你不熟悉其他编程语言，但有些读者必然会熟悉，其中一些人可能会问，为什么我们不使用 *正则表达式* 来从余额中删除美元符号和逗号，而不是使用 `replace()` 方法。对此的回答是：“因为你不需要以这种方式做，而且阅读本书的每个人都不一定知道大多数编程语言中都有名为 *正则表达式* 的东西。”

但如果你碰巧是一个正考虑提出这个问题的人，首先需要知道的是，正则表达式并不是 Python 的内置功能。因此，如果你想使用它们，需要在代码顶部添加 `import re`。在这个特定示例中，它仅使用正则表达式的替换功能，你需要在代码顶部附近添加：

```python
from re import sub
```

稍后在代码中，你可以完全删除

```python
str_balance = (row[4].replace('$', '').replace(',', '')).strip()
```

这一行，并用以下内容替换它：

```python
str_balance = (sub(r'[\$,]', '', row[4])).strip()
```

这一行与原始行的作用完全相同。它从第五列的值中删除美元符号、逗号以及任何前导和尾随空格。

## 从 CSV 到对象和字典

你已经了解如何从任何 CSV 文件读取数据，以及如何将该数据从默认的字符串数据类型转换为适当的 Python 数据类型。除此之外，你可能还希望将数据组织成一组对象（全部由同一个类生成），或者组织成一个较大字典中的一组字典。你学过的所有代码都将有用，因为完成工作都需要它们。为了减少这些示例中的代码混乱，我们将转换数据的各段代码提取到了各自的函数中。这样，你只需使用函数名并在括号中放入要转换的值即可转换一个数据项，例如：`balance(row[4])`。

### 将 CSV 导入 Python 对象

如果你希望 CSV 文件中的数据组织成一个对象列表，请按如下所示编写代码：

```python
import datetime as dt
import csv
# Use these functions to convert any string to appropriate Python data type.
# Get just the first name from full name.
def try_name(any):
    try:
        nn = any.split(', ')
        return nn[1]
    except IndexError:
        return ''
# Get just the last name from full name.
def last_name(any):
    try:
        nn = any.split(', ')
        return nn[0]
    except IndexError:
        return ''
# Convert string to integer or zero if no value.
def integer(any):
    return int(any) or 0
# Convert mm/dd/yyyy date to date or None if no valid date.
def date(any):
    try:
        return dt.datetime.strptime(any, "%m/%d/%Y").date()
    except ValueError:
        return None
# Convert string to Boolean, False if no value.
def boolean(any):
    return bool(any)
# Convert string to float, or to zero if no value.
def float(any):
    s_balance = any.replace('$', '').replace(',', '').strip()
    return float(s_balance) or 0
# Create an empty list of people.
people = []
# Define a class where each person is an object.
class Person:
    def __init__(self, id, first_name, last_name, birth_year, date_joined, is_active, balance):
        self.id = id
        self.first_name = first_name
        self.last_name = last_name
        self.birth_year = birth_year
        self.date_joined = date_joined
        self.is_active = is_active
        self.balance = balance

# Open CSV file with UTF-8 encoding, don't read in newline characters.
with open('sample.csv', encoding='utf-8', newline='') as f:

    # Set up a csv reader with a counter.
    reader = enumerate(csv.reader(f))

    # Skip the first row, which is column names.
    f.readline()

    # Loop through remaining rows one at a time. i is counter, row is
    # entire row.
    for i, row in reader:

        # From each data row in the CSV file, create a Person object with unique
        # id and appropriate data types, add to people list.
        people.append(Person(i, fname(row[0]), lname(row[0]), integer(row[1]),
        date(row[2]), boolean(row[3]), floatnum(row[4])))

    # When above loop is done, show all objects in the people list.
    for p in people:
        print(p.id, p.first_name, p.last_name, p.birth_year, p.date_joined, p.is_active, p.balance)
```

代码的工作原理如下：前几行是必需的导入语句，随后是一些用于将传入的字符串数据转换为 Python 数据类型的函数。此代码与本章之前的示例类似。我们只是将转换代码分离到不同的函数中，以便将所有内容稍微模块化：

```python
import datetime as dt
import csv

# Use these functions to convert any string to appropriate Python data type.
# Get just the first name from full name.
def try_name(any):
    try:
        nm = any.split(' ')
        return nm[0]
    except IndexError:
        return ''

# Get just the last name from full name.
def lname(any):
    try:
        nm = any.split(' ')
        return nm[0]
    except IndexError:
        return ''

# Convert string to integer or zero if no value.
def integer(any):
    return int(any or 0)

# Convert mm/dd/yyyy date to date or None if no valid date.
def date(any):
    try:
        return dt.datetime.strptime(any,"%m/%d/%Y").date()
    except ValueError:
        return None

# Convert any string to Boolean, False if no value.
def boolean(any):
    return bool(any)

# Convert string to float, or to zero if no value.
def floatation(any):
    s_balance = (any.replace('$','').replace(',','')).strip()
    return float(s_balance or 0)
```

下一行创建一个名为 people 的空列表。这只是为程序将从 CSV 文件创建的对象提供一个存储位置：

```python
# Create an empty list of people.
people = []
```

接下来，代码定义一个类，该类将用于从 CSV 文件生成每个 Person 对象：

```python
# Define a class where each person is an object.
class Person:

    def __init__(self, id, first_name, last_name, birth_year, date_joined, is_active, balance):

        self.id = id
        self.first_name = first_name
        self.last_name = last_name
        self.birth_year = birth_year
        self.date_joined = date_joined
        self.is_active = is_active
        self.balance = balance
```

实际读取 CSV 文件的操作从下一行开始。注意代码如何以编码方式打开 sample.csv 文件。newline='' 只是防止将每行末尾的换行符粘附到每行最后一个数据项上。读取器使用枚举器在读取时保持计数

