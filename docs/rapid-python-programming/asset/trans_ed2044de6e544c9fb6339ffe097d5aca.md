

```
python
1
2
3
ok
...
```

## 4.1.7 cPickle

cPickle 是 pickle 的一个更快版本，它是 pickle 的 'C' 编译版本。可以轻松按如下方式导入：

```python
import cPickle as pickle
```

下面是一个示例，其本质上是相同的，但在使用 idle 时，使用 'test1' 或 'print test1' 会产生不同的效果：

```python
>>> import cPickle as pickle
>>>
>>> test1 = ('I love python', 1, [1, 2, 3])
>>> test1
('I love python', 1, [1, 2, 3])
>>>
>>> part1 = pickle.dumps(test1)
>>> part1
"(S'I love python'\np1\n(lp1\nI1\naS'2'\naI3\na\ntp2\n."
>>>
>>> print part1
(S'I love python'
p1
(lp1
I1
aS'2'
aI3
a
tp2
.
>>>
```

## 4.1.8 Python with 语句

使用 'with' 语句可以减少文件流的异常处理，避免使用 'try/finally' 代码块。根据 Python 文档，'with' 语句通过 'try...finally' 块来澄清代码，以确保执行清理代码。语法如下：

```python
with expression [as variable]: with-block
```

将对表达式求值，它应返回支持上下文管理协议 '__enter__()' 和 '__exit__()' 方法的对象。

让我们将数据写入文件：

```python
with open('output.txt', 'w') as f:
    f.write("Usual Hello World!")
```

上述 'with' 语句将在嵌套代码块后自动关闭文件。

### 4.1.8.1 文件处理模式

表 0.1：
文件模式

| Modes | Description |
| --- | --- |
| r | 仅打开文件以供读取 |
| rb | 仅打开文件以供读取二进制 |
| r+ | 打开文件以供读取和写入 |
| rb+ | 打开二进制文件以供读取和写入 |
| w | 仅打开文件以供写入 |
| wb | 仅打开二进制文件以供写入 |
| a | 打开文件以供追加 |
| ab | 打开二进制文件以供追加 |
| a+ | 打开文件以供追加和读取 |
| ab+ | 打开文件以供追加和读取二进制 |

### 4.1.8.2 文件属性

表 0.3：
文件属性

| Attribute | Description |
| --- | --- |
| file.closed | 如果已关闭则返回 true |
| file.mode | 返回打开文件的访问模式 |
| file.name | 返回文件名 |
| file.softspace | 如果 print 显式需要空格则返回 false，否则返回 true。 |

示例如下：

```python
#!/usr/bin/python
#fileset.py
f = open("dat.txt", "wb")
print "Name the file: ", f.name
print "Closed or open: ", f.closed
print "mode: ", f.mode
print "Softspace: ", f.softspace
```

另请注意，运行此脚本不需要 'dat.txt'。

> > *结果：*
> > 文件名：dat.txt
> > 已关闭或打开：False
> > 模式：wb
> > 软空格：0

## 4.1.9 深度二进制操作

在处理二进制文件时，Python 存在局限性。你可以处理的最小单位是字节。在处理数据流时，这可能会带来挑战。二进制操作超出了本书的范围，并且需要扎实的计算机软件基础。

但你可以使用位运算符来评估值是 True 还是 False。例如：

```python
>>> x=3
>>> x&1!=0
True
>>> x&2!=0
True
>>> x&3!=0
True
>>> x&4!=0
False
```

### 4.1.9.1 位字符串操作

此示例使用 base2 将字符串转换为二进制：

```python
>>> print int('001101',2)
13
>>> print int('0000011001',2)
25
```

```python
>>> print "0x%x" % int('0011001',2)
0x25
```

请注意，您不需要使用 8 位。上面的示例有 7 位。然而，个位上的 9 采用了 1001，十位上的下一个 001，组成 19。

转换为字符需要最多 8 位的字符串。

```python
>>> print chr(int('1111001',2))
y
>>> print chr(int('1111011',2))
{
```

字符转换为整数。

```python
>>> print int('1111011',2)
123
>>> ord('{')
123
```

转换单个位的另一种方法。

```python
>>> 1<<0
1
>>> 1<<1
2
>>> 1<<3
8
```

十六进制字符串转换为整数

```python
>>> int('0xff',16)
255
```

Python 3 通过在字符串前添加 b'01011' 来支持二进制字面量，以表示二进制字符串。

以下是 bin()、oct() 和 hex() 转换的示例

```python
>>> x=123
>>> bin(x)
'0b1111011'
>>> oct(x)
'0173'
>>> hex(x)
'0x7b'
>>> format(x,'b')
'1111011'
>>> format(x,'o')
'173'
>>> format(x,'x')
'7b'
```

如上所示，'int()' 对象处理很多内容。*help('int')*

> > class int(object)
> >     int(x=0) -> int 或 long
> >     int(x, base=10) -> int 或 long
> > 
> >     将数字或字符串转换为整数，如果未提供参数则返回 0。
> >     如果 x 是浮点数，转换将向零截断。
> >     如果 x 超出整数范围，函数将返回 long 类型。
> > 
> >     如果 x 不是数字或给定了 base，则 x 必须是字符串或
> >     Unicode 对象，表示给定基数中的整数字面量。
> >     字面量可以前面带有 '+' 或 '-' 并被空格包围。
> >     base 默认为 10。有效基数为 0 和 2-36。基数 0 表示
> >     从字符串解释基数为整数字面量。
> >     >>> int('0b100', base=0)
> >     4

## 4.1.10 二进制结构

'struct' 的打包和解包结构。pack() 和 unpack() 需要一个字符串来定义二进制数据的结构。

```python
#mystruct.py
import struct
# i represents integer
# c represents character
bdata = struct.pack("icc", 42, b'A', b'Z')
print(bdata)
# unpack yields a tuple of data
data = struct.unpack("icc", bdata)
print(data)
```

结果：

(42, 'A', 'Z')

struct 模块在 Python 值和表示为 Python 字符串的 'C' 结构之间执行转换。Pack 和 Unpack 需要字符格式来确定结构：

| Format | Type |
| --- | --- |
| x | 无值 |
| c | char |
| b | 有符号 int |
| B | 无符号 int |
| ? | bool |
| h | short int |
| H | unsigned short |
| i | int |
| I | unsigned int |
| l | long |
| L | unsigned long |
| q | long long |
| Q | unsigned long long |
| f | float |
| d | double |
| s | char[] |
| p | char[] |
| P | void * |

以下是读取解析 JPEG 文件并提取大小的示例：

```python
#readjpg.py
import sys
import binascii
import struct
signature=[
binascii.unhexlify(b'FFD8FFD8'),
binascii.unhexlify(b'FFD8FFE0'),
binascii.unhexlify(b'FFD8FFE1')]
with open(sys.argv[1], 'rb') as file:
first_four_bytes=file.read(4)
if first_four_bytes in signature:
    print("JPEG found.")
    else: print("This is not a JPEG file.")
    print first_four_bytes
    print binascii.hexlify(first_four_bytes)
    second=file.read(1)
while (ord(second) !=0xDA):
    while (ord(second) !=0xFF): second=file.read(1)
    while (ord(second) ==0xFF): second=file.read(1)
    if (ord(second) >=0xC0 and ord(second) <=0xC3):
        print binascii.hexlify(file.read(3))
        print struct.unpack('>HH',file.read(4))
```

## 4.1.11 总结

到此，您已具备使用结构化自顶向下方法编程几乎任何东西的能力。Python 作为高级编程语言效果最佳，不适合用于大量二进制数据的低级操作。本节中的二进制示例仅作为参考，由于复杂性，本书后面将不再讨论或使用。

## 4.1.12 练习

- 编写两个文件。一个库函数，用于打开并解析您的文件，查找下面示例文件中 python 的数量。创建另一个文件来导入该库并打印行 (3-6)，并替换每个关键字 'python' 的实例。

示例文件：

```text
I love python
I will master python
python is the greatest
python pays big money
python will set you free
I will make a python script
python will be my future
All my programs will be replaced with python
only python
python python
```

