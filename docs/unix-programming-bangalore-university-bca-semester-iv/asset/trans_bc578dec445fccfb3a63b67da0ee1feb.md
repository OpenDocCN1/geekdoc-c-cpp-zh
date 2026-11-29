

## 复习问题

### 概念型

- 1. 什么是 shell？
- 2. 什么是 shell 编程？
- 3. 说明不同类型的 shell。
- 4. C shell 相对于 Bourne Shell 有哪些优势？
- 5. 什么是 shell 脚本？
- 6. 什么是文件测试？
- 7. 什么是数值测试？
- 8. 什么是字符串测试？
- 9. 说明 PS1 的用法。

### 分析型

- 1. shell 有哪些特性？
- 2. 解释 Vi 编辑器中不同类型的模式。
- 3. Unix 中有哪些不同类型的 shell？
- 4. 编写 shell 的命令行处理。
- 5. 说明 shell 脚本的特性。
- 6. 关于可执行 shell 脚本写一篇简介。
- 7. 编写一个 shell 脚本，为给定文件分配文件访问权限，使用：
  - a) 符号模式
  - b) 绝对模式。
- 8. 用例子解释不同类型的 shell 变量。
- 9. 解释系统变量和用户定义变量。
- 10. 编写 read 和 echo 语句。
- 11. 关于命令替换写一篇简介。
- 12. 转义序列字符是什么？
- 13. 关于参数写一篇简介。
- 14. 用例子解释 Bourne Shell 如何处理命令行参数。
- 15. 给出 expr 命令。
- 16. 用例子解释 finger 命令。
- 17. 解释各种 test 命令。

## UNIT-4

### 条件控制结构

### 大纲

条件控制结构 – if 语句，case 语句。循环控制结构 – while，until，for 语句。跳转控制结构 – break，continue，exit。涵盖上述概念的 shell 程序。

## UNIX - SHELL 决策与循环控制

### 简介

编写 shell 脚本时，可能会出现需要在给定的两条路径中选择一条的情况。因此，你需要使用条件语句，使程序能够做出正确的决策并执行正确的操作。

Unix Shell 支持条件语句，用于根据不同条件执行不同操作。这里将解释以下两种决策语句：

- if...else 语句
- case...esac 语句

### if...else 语句

if else 语句是有用的决策语句，可用于从给定选项集中选择一个选项。

Unix Shell 支持以下形式的 if..else 语句：

- if..fi 语句
- if...else..fi 语句
- if..elif..else..fi 语句

大多数 if 语句使用前一章讨论的关系运算符来检查关系。

### case...esac 语句

你可以使用多个 if...elif 语句来执行多分支。然而，这并不总是最佳解决方案，尤其是当所有分支都取决于单个变量的值时。

Unix Shell 支持 case...esac 语句，它正好处理这种情况，并且比重复的 if...elif 语句更高效。

这里详细介绍了一种 case...esac 语句形式：

- case...esac 语句

Unix Shell 的 case...esac 与其他编程语言（如 C、C++ 和 PERL 等）中的 switch...case 语句非常相似。

## UNIX - SHELL 循环

循环是一种强大的编程工具，可让你重复执行一组命令。在本教程中，你将考察 shell 程序员可用的以下类型的循环：

- while 循环
- for 循环
- until 循环
- select 循环

你将根据不同情况使用不同循环。例如，while 循环会在给定条件保持为真时执行给定命令，而 until 循环会在给定条件变为真时执行。

一旦你有了良好的编程实践，就会根据情况开始使用合适的循环。while 和 for 循环在 C、C++ 和 PERL 等其他大多数编程语言中也可用。

### 嵌套循环

所有循环都支持嵌套概念，这意味着你可以将一个循环放入另一个相同或不同的循环中。这种嵌套可以根据你的要求进行无限次。

这里是嵌套 while 循环的示例，其他循环也可以根据编程要求以类似方式嵌套：

### 嵌套 while 循环

可以将 while 循环用作另一个 while 循环体的一部分。

### 语法：

```
while command1 ; # this is loop1, the outer loop
do
    Statement(s) to be executed if command1 is true
    while command2 ; # this is loop2, the inner loop
    do
        Statement(s) to be executed if command2 is true
    done
    Statement(s) to be executed if command1 is true
done
```

## UNIX - SHELL 循环控制

到目前为止，你已经了解了如何创建循环并使用循环来完成不同任务。有时你需要停止循环或跳过循环的迭代。

在本章中，你将学习用于控制 shell 循环的以下两个语句：

- 1. break 语句
- 2. continue 语句

### 无限循环

所有循环都有有限的生命周期，一旦条件为假或为真（取决于循环类型），它们就会退出。

如果所需条件未满足，循环可能会永远继续下去。一个永不终止地永久执行的循环会执行无限次。出于这个原因，这样的循环称为无限循环。

### 示例：

下面是一个使用 while 循环显示 0 到 9 数字的简单示例：

```
#!/bin/sh
a=10
while [ $a -lt 10 ]
do
    echo $a
    a=`expr $a + 1`
done
```

这个循环会永远继续下去，因为 a 始终大于 10，永远不会小于 10。所以这是无限循环的真实示例。

### break 语句

break 语句用于终止整个循环的执行，在执行完 break 语句之前的所有代码行之后。然后它会转到循环末尾之后的代码。

### 语法：

以下 break 语句可用于跳出循环：

```
break
```

break 命令也可以使用以下格式退出嵌套循环：

```
break n
```

这里 n 指定要退出的第 n 个外层循环。

### 示例：

下面是一个简单示例，显示当 a 变为 5 时循环就会终止：

```
#!/bin/sh

a=0

while [ $a -lt 10 ]
do
 echo $a
 if [ $a -eq 5 ]
 then
 break
 fi
 a=`expr $a + 1`
done
```

这将产生以下结果：

```
0
1
2
3
4
5
```

下面是嵌套 for 循环的简单示例。如果 var1 等于 2 且 var2 等于 0，此脚本会跳出两个循环：

```
#!/bin/sh

for var1 in 1 2 3
do
   for var2 in 0 5
   do
      if [ $var1 -eq 2 -a $var2 -eq 0 ]
      then
         break 2
      else
         echo "$var1 $var2"
      fi
   done
done
```

这将产生以下结果。在内层循环中，你有一个带参数 2 的 break 命令。这表示如果满足条件，你应该跳出外层循环，并最终也从内层循环中跳出。

```
1 0
1 5
```

### continue 语句

continue 语句与 break 命令类似，只是它会导致当前循环迭代退出，而不是整个循环。

当发生错误但你想尝试执行下一次循环迭代时，此语句很有用。

### 语法：

```
continue
```

与 break 语句类似，可以给 continue 命令提供一个整数参数，以跳过嵌套循环中的命令。

```
continue n
```

这里 n 指定要从中继续的第 n 个外层循环。

