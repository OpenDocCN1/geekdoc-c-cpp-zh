
通过互联网搜索可以得知，金字塔的体积计算公式为

```
volume = 1/3 x height x base area
```

因为底面是正方形，所以有

```
base area = base length x base length
```

利用这两个公式，我们可以根据参数计算体积。

## 第5步 实现函数体。

在本示例中，函数体非常简单。注意使用 return 语句返回结果。

```
def pyramidVolume(height, baseLength):
    baseArea = baseLength * baseLength
    return height * baseArea / 3
```

## 第6步 测试你的函数。

实现函数后，你应该对其进行隔离测试。这种测试称为单元测试。手动设计测试用例，并确保函数产生正确的结果。

例如，对于高度为 9、底边长为 10 的金字塔，我们期望体积为 1/3 x 9 x 100 = 300。如果高度为 0，我们期望体积为 0。

```
def main():
    print("Volume: " + pyramidVolume(9, 10))
    print("Expected: 300")
    print("Volume: " + pyramidVolume(0, 10))
    print("Expected: 0")
```

输出表明函数按预期工作：

```
Volume: 300
Expected: 300
Volume: 0
Expected: 0
```

计算金字塔体积的完整程序如下所示。

## ch05/pyramids.py

```
##
## This program defines a function for calculating a pyramid's volume and
# provides a unit test for the function.
#
#
def main():
    print("Volume: ", pyramidVolume(9, 10))
    print("Expected: 300")
    print("Volume: ", pyramidVolume(0, 10))
    print("Expected: 0")

# Computes the volume of a pyramid whose base is a square.
# param height a float indicating the height of the pyramid
# param baseLength a float indicating the length of one side of the pyramid's base
# return the volume of the pyramid as a float
def pyramidVolume(height, baseLength):
    baseArea = baseLength * baseLength
    return height * baseArea / 3

# Start the program.
main()
```

## 已解示例 5.1 生成随机密码

![](img/750b92790cdabe8df976962ba8bc905d_256_0.png)

**问题描述** 许多网站和软件包要求你创建包含至少一个数字和一个特殊字符的密码。你的任务是编写一个程序，生成指定长度的此类密码。字符应随机选择。

![](img/750b92790cdabe8df976962ba8bc905d_256_1.png)

### 第1步 描述函数应执行的操作。

问题描述要求你编写一个程序，而不是一个函数。我们将编写一个密码生成函数，并从程序的主函数中调用它。

让我们更精确地描述该函数。它将生成包含指定数量字符的密码。我们可以包含多个数字和特殊字符，但为简单起见，我们决定每种只包含一个。我们需要决定哪些特殊字符是有效的。对于我们的解决方案，我们将使用以下集合：

- + - * / ? ! @ # $ % &

密码的其余字符是字母。为简单起见，我们将只使用英文字母的小写字母。

### 第2步 确定函数的“输入”。

只有一个参数：密码的长度。

### 第3步 确定参数变量和返回值的类型。

此时，我们有足够的信息来记录和指定函数头：

```
# Generates a random password.
# @param length an integer that specifies the length of the password
# @return a string containing the password of the given length with one
# digit and one special character
#
def makePassword(length):
```

### 第4步 编写获取所需结果的伪代码。

以下是生成密码的一种方法：

- 创建一个名为 password 的空字符串。
- 随机生成 length - 2 个字母并将其追加到 password。
- 随机生成一个数字并将其插入 password 的随机位置。
- 随机生成一个符号并将其插入 password 的随机位置。

如何生成随机字母、数字或符号？如何将数字或符号插入随机位置？我们将把这些任务委托给辅助函数。这些函数中的每一个都启动一个新的步骤序列，为了更清晰，我们将在本函数的步骤之后放置它们。

### 第5步 实现函数体。

我们需要知道第4步中描述的两个辅助函数（我们将在本函数之后完成它们）的“黑盒”描述。如下所示：

```
## Returns a string containing one character randomly chosen from a given string.
## @param characters the string from which to randomly choose a character
## @return a substring of length 1, taken at a random index
##
def randomCharacter(characters):
## Inserts one string into another at a random position.
## @param string the string into which another string is inserted
## @param toInsert the string to be inserted
## @return the string that results from inserting toInsert into string
##
def insertATRandom(string, toInsert):
```

现在我们可以将第4步中的伪代码翻译成 Python：

```
def makePassword(Length):
    password = ""
    for i in range(Length - 2):
        password = password + randomCharacter("abcdefghijklmnopqrstuvwxyz")
    randomDigit = randomCharacter("0123456789")
    password = insertATRandom(password, randomDigit)
    randomSymbol = randomCharacter("+-*?/!@#$%^&")
    password = insertATRandom(password, randomSymbol)
    return password
```

### 第6步 测试你的函数。

由于我们的函数依赖于多个辅助函数，我们必须先实现辅助函数，如以下各节所述。（如果你不想等待，可以使用编程提示 5.5 中描述的桩技术。）以下是一个调用 makePassword 函数的简单主函数：

```
def main():
    result = makePassword(8)
    print(result)
```

将所有函数放入名为 password.py 的文件中。添加对 main 的调用。运行程序几次。典型输出如下：

```
u@taar8f
i?f5idhg
ots3rvdv
```

每个输出的长度为 8，并包含一个数字和一个特殊符号。

### 针对第一个辅助函数重复上述步骤

现在是时候转向生成随机字母、数字或特殊符号的辅助函数了。

### 第1步 描述函数应执行的操作。

我们如何处理字母、数字或特殊符号之间的选择？当然，我们可以编写三个单独的函数，但最好是能用一个函数解决所有三个任务。我们可以要求一个参数，例如 1 表示字母，2 表示数字，3 表示特殊符号。但退后一步，我们可以提供一个更通用的函数，它只需从任何集合中选择一个随机字符。传递字符串 "abcdefghijklmnopqrstuvwxyz" 会生成一个随机小写字母。要获取随机数字，请改为传递字符串 "0123456789"。现在我们知道我们的函数应该做什么。给定任何字符串，它应该返回其中的一个随机字符。

### 第2步 确定函数的“输入”。

输入是任何字符串。

### 第3步 确定参数变量和返回值的类型。

输入类型显然是字符串，返回值也是字符串。函数头将是：

```
def randomCharacter(characters):
```

### 第4步 编写获取所需结果的伪代码。

n = 输入字符串 characters 的长度
r = 0 到 n - 1 之间的随机整数
返回从 r 开始的长度为 1 的 characters 子字符串

### 第5步 实现函数体。

只需将伪代码翻译成 Python：

```
def randomCharacter(characters):
    n = len(characters)
    r = randint(0, n - 1)
    return characters[r]
```

### 第6步 测试你的函数。

提供一个仅用于测试此函数的程序文件：

```
from random import randint
def main():
    for i in range(10):
        print(randomCharacter("abcdef", end=""))
    print()
def randomCharacter(characters):
    n = len(characters)
    r = randint(0, n - 1)
    return characters[r]
main()
```

运行此程序时，你可能会得到类似下面的输出：
afcdfeefac
这表明该函数工作正确。

### 针对第二个辅助函数重复上述步骤

最后，我们实现第二个辅助函数，它将包含单个字符的字符串插入到字符串的随机位置。
