

## 5 异常

### 5.1 异常

毫无疑问，你已经见过自己的程序崩溃。每次崩溃发生时，它都会打印出那熟悉的消息 "Traceback (most recent call last):"，后跟你的文件 'name.py'、行号以及一些额外信息，告诉你程序为什么崩溃。归根结底，检查错误既乏味又枯燥。但是，在软件开发职业生涯中继续前进之前，你必须掌握本节的基础知识。请注意，异常并非防止程序崩溃的绝对答案。代码可能非常复杂，有些问题根本无法预测。让我们看一个示例并使程序崩溃：

```python
#!/usr/bin/python
#tro.py
x=int(raw_input("Enter a number: "))
print x
```

使用任意字母（如 'a'）运行程序，你将得到以下结果：

**请注意缩进！**

```text
Enter a number: a
Traceback (most recent call last):
    File "./tro.py", line 3, in <module>
        x=int(raw_input("Enter a number: "))
ValueError: invalid literal for int() with base 10: 'a'
```

该错误是 ValueError。'raw_input' 被 int() 包装。这一行期望一个整数，而你却用一个字母替换了整数。为了引导用户输入正确类型的数据，我们使用以下信息重写 'tro.py'。

```python
#!/usr/bin/python
#tro1.py
try:
        x=int(raw_input("Enter a number: "))
        print x
except ValueError:
        print "You did not enter a number"
```

另一种写法：

```python
#!/usr/bin/python
#tro2.py
try:
    x=int(raw_input("Enter a number: "))
    print x
except:
    print "You did not enter a number"
```

这将被视为对多个异常的捕获全部。但是，这不是良好的编程实践。建议你了解可能发生的不同类型的异常。为常规代码块设置多个异常非常容易。例如：

```python
#!/usr/bin/python
#try3.py
try:
    x=int(raw_input("Enter a number: "))
    print x
except EOFError: print "why did you exit early"
except ValueError:
    print "You did not enter a number"
```

运行此程序（不要输入数字或字母），然后输入 'Ctrl-d' 退出程序。当你提前退出时，你会触发 EOF 错误或 'End Of File'。

### 5.1.1 抛出异常

有些情况下，你希望程序按预期运行，并在需要时仍然抛出异常。你可以创建自己的异常并自行抛出它们。以下演示了如何抛出自己的异常。不要忘记导入 'sys' 包。

```python
#!/usr/bin/python
#raise.py
import sys
def letterror():
    raise RuntimeError('Force the error')
def main():
    letterror()

main()
```

结果（行号可能略有不同）：

**请注意缩进！**

```text
Traceback (most recent call last):
  File "raise.py", line 7, in <module>
    main()
  File "raise.py", line 6, in main
    letserror()
  File "raise.py", line 4, in letserror
    raise RuntimeError('Force the error')
RuntimeError: Force the error
```

但这看起来不够整洁。以下是一个小修改：

**请注意缩进！**

```python
#!/usr/bin/python
#raise2.py
import sys
def letserror():
    raise RuntimeError('Force the error')
def main(num):
    try:
        letserror()
    except Exception, err:
        sys.stderr.write(str(err))
main(0)
```

你对如何打印错误消息有相当大的控制权。例如，你可以用以下内容替换 'sys.stderr.write'：`sys.stderr.write("%s\n" % str(err))`。对象 'sys.stderr' 是 Unix 标准输入、输出和错误管道的一部分。让我们将其付诸实践。以下是一个更实际的示例：

**请注意缩进！**

```python
#!/usr/bin/python
#raise3.py
import sys
def letserror():
    raise RuntimeError('Force the error')
def main(num):
    try:
        if num < 3:
            letserror()
        else:
            blah=num*num
            print "my number is", blah
    except Exception, err:
        sys.stderr.write("%s your number %s is less than 3\n" % (str(err),num))
main(2)
```

如果将 'main(2)' 改为 '3'，它将对你的数字求平方，但如果小于 '3'（< 3），将引发错误，你可以向用户提供详细解释。

### 5.1.2 finally

finally 块保证会运行，即使 try 块引发异常。这使其非常适合清理或 'close()'。例如：

**请注意缩进！**

```python
#!/usr/bin/python
#raise4.py
import sys
def letserror():
    raise RuntimeError('Force the error')
def main(num):
    try:
        if num < 3:
            letserror()
        else:
            blah=num*num
            print "my number is", blah
    except Exception, err:
        sys.stderr.write("%s your number %s is less than 3\n" % (str(err),num))
    finally:
        print "okay I could close the file or end this etc..."
main(2)
```

你会注意到，无论是否引发错误，finally 块都会运行。

### 5.1.3 最佳实践

以上列出了大量示例。至少，基础异常类 'Exception(Base Exception)' 应该被用作处理多种情况的默认解决方案。尝试使用字母、数字或无数据，以及 'ctrl-z'。

```python
try:
    x=int(raw_input("Enter a number: "))
except Exception, e:
    print e
```

### 5.1.4 忽略异常

添加 'pass'，这是一个空操作。

```python
try:
    x=int(raw_input("Enter a number: "))
except Exception, e:
    pass
```

### 5.1.5 总结

请务必掌握异常处理，因为它在排查代码问题时会帮到你，并且很可能提高你的软件开发质量。本节不需要练习，因为你应该在今后继续实践异常处理的实现。

## 6 面向对象编程

### 6.1 面向对象编程

#### 6.1.1 简介

迄今为止，你一直使用函数和语句块以过程式方式创建程序。稍作调整，你可以将函数封装到对象中，并深入理解面向对象编程范式的概念。在不知不觉中，你已经在使用面向对象编程的某些方面，但方式是过程式的。

#### 6.1.2 对象

到现在为止，你已经熟悉字符串、整数、字典和函数等特性。这些全都是对象。字符串对象具有方法，提供了操作字符串的更多方式。使用“点语法”你可以访问对象的属性，例如 "string A.lower()"。因此，从一开始我们就一直在访问每个对象的方法。你还可以创建对象的新实例，称为实例化。本质上，它们是“数据类型”，可以使用内置函数 'type' 进行测试。

```text
>>> dat='a string'
>>> print type('dat')
<type 'str'>
```

“点语法”很容易应用。检查你的 'type'，你会发现它是一个类字符串对象或 'str(object)'。以下是一个使用 'type' 轻松测试的类对象示例。不要忘记，在类语句后你仍然需要缩进文本。提示：下划线符号之间没有空格。最后，和往常一样，请注意缩进！

```text
>>> class orphan():
...     def __init__(self):
...         self.arg1=arg1
...
>>> print type(orphan)
<type 'classobj'>
>>>
```

对象通过使用属于对象的变量来存储数据。这些变量作为字段属于对象或类。函数的工作方式相同，它们被称为类的方法。因此，基本上字段和方法是类的属性。

#### 6.1.3 self 和类

使用关键字 'class' 创建类，例如 "class orphan():". 使其与函数或（方法）不同的是名称指定符 'self'。'self' 的值是名称本身，指对象本身。可以将 'self' 视为 C++ 中的指针。如果你有一个名为 'blahClass' 的类和一个名为 'blahObj' 的类实例。你调用对象的方法，如 'blahObj.method(arg1)'，Python 会将其转换为

