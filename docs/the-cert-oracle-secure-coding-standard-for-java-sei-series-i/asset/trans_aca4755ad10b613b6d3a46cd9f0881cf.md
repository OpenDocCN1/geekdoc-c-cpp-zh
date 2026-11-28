

```
width > MAX_DIMENSION + PADDING ||
height > MAX_DIMENSION + PADDING ||
weight < 0 || weight > 20) {
  throw new IllegalArgumentException();
}

int volume = length * width * height; // 12 * 12 * 12 = 1728
return volume;
} catch (Throwable t) {
MyExceptionReporter mer = new MyExceptionReporter();
mer.report(t); // Sanitize
return -1; // Non-positive error code
finally {
// Revert
length -= PADDING; width -= PADDING; height -= PADDING;
}
}
```

### 合规解决方案（输入验证）

这个合规解决方案通过在修改对象状态之前执行输入验证，改进了之前的解决方案。请注意，try 块仅包含可能抛出异常的语句；所有其他语句都已移出 try 块。

```
protected int getVolumePackage(int weight) {
  try {
  if (length <= 0 || width <= 0 || height <= 0 ||
  length > MAX_DIMENSION || width > MAX_DIMENSION ||
  height > MAX_DIMENSION ||
  weight <= 0 || weight > 20) {
  throw new IllegalArgumentException(); // Validate first
  }
  } catch (Throwable t) {
  MyExceptionReporter mer = new MyExceptionReporter();
  mer.report(t); // Sanitize
  return -1;
  }

  length += PADDING;
  width += PADDING;
  height += PADDING;

  int volume = length * width * height;
  length -= PADDING; width -= PADDING; height -= PADDING;
  return volume;
  }
```

### 合规解决方案（未修改对象）

这个合规解决方案避免了修改对象的需要。对象的状态无法变得不一致，因此回滚也是不必要的。这种方法优于修改对象的解决方案，但对于复杂代码可能不可行。

```
protected int getVolumePackage(int weight) {
    try {
        if (length <= 0 || width <= 0 || height <= 0 ||
            length > MAX_DIMENSION || width > MAX_DIMENSION ||
            height > MAX_DIMENSION || width <= 0 || weight > 20) {
            throw new IllegalArgumentException(); // Validate first
        }
    } catch (Throwable t) {
        MyExceptionReporter mer = new MyExceptionReporter();
        mer.report(t); // Sanitize
        return -1;
    }

    int volume = (length + PADDING) * (width + PADDING) *
                 (height + PADDING);
    return volume;
}
```

### 风险评估

方法失败时未能恢复对象的先前状态，可能会导致对象处于不一致状态，并可能违反所需的状态不变量。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR03-J | 低 | 可能 | 高 | P2 | L3 |

相关漏洞 CVE-2008-0002 描述了 Apache Tomcat 几个版本中的一个漏洞。如果在参数处理期间发生异常，程序可能会停留在错误请求的上下文中，这可能允许远程攻击者获取敏感信息。在处理期间断开与 Tomcat 的连接可以触发异常。

### 相关指南

MITRE CWE CWE-460。抛出异常时的不当清理

### 参考文献

[Bloch 2008] 第 64 条。努力实现失败原子性

## ERR04-J. 不要从 finally 块中突然退出

永远不要在 finally 块中使用 return、break、continue 或 throw 语句。当程序执行进入带有 finally 块的 try 块时，无论 try 块（或任何关联的 catch 块）是否执行完毕，finally 块始终会执行。导致 finally 块突然终止的语句也会导致 try 块突然终止，并因此抑制从 try 或 catch 块抛出的任何异常 [JLS 2005]。

### 不合规代码示例

在这个不合规代码示例中，finally 块由于块中的 return 语句而突然完成。

```
class TryFinally {
  private static boolean doLogic() {
    try {
      throw new IllegalStateException();
    } finally {
      System.out.println("logic done");
      return true;
    }
  }
}
```

IllegalStateException 被由 return 语句导致的 finally 块突然终止所抑制。

### 合规解决方案

这个合规解决方案从 finally 块中删除了 return 语句。

```
class TryFinally {
  private static boolean doLogic() {
    try {
      throw new IllegalStateException();
    } finally {
      System.out.println("logic done");
    }
    // Any return statements must go here;
    // applicable only when exception is thrown conditionally
  }
}
```

### 例外

ERR04-EX0：目标位于 finally 块内的控制流语句是完全可接受的。

例如，以下代码不违反此规则，因为 break 语句退出 while 循环，但不退出 finally 块。

```
class TryFinally {
    private static boolean doLogic() {
        try {
            throw new IllegalStateException();
        } finally {
            int c;
            try {
                while (((c = input.read()) != -1) {
                    if (c > 128) {
                        break;
                    }
                }
            } catch (IOException x) {
                // forward to handler
            }
            System.out.println("logic done");
        }
        // Any return statements must go here;
        // applicable only when exception is thrown conditionally
    }
}
```

### 风险评估

从 finally 块突然退出会掩盖关联 try 和 catch 块内抛出的任何异常。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR04-J | 低 | 可能 | 中等 | P4 | L3 |

### 相关指南

MITRE CWE CWE-459。清理不完整 CWE-584。finally 块内的 return

### 参考文献

- [Bloch 2005a] 谜题 36。犹豫不决
- [Chess 2007] 8.2，管理异常，“消失的异常”
- [JLS 2005] §14.20.2，try-catch-finally 的执行

## ERR05-J. 不要让受检异常从 finally 块中逃逸

从 finally 块内部调用的方法可以抛出异常。未能捕获和处理此类异常会导致整个 try 块突然终止。这会导致在 try 块中抛出的任何异常丢失，阻止任何可能的恢复方法处理该特定问题。此外，与异常相关的控制转移可能会阻止执行 finally 块中抛出异常的点之后出现的任何表达式或语句。因此，程序必须适当处理从 finally 块内部抛出的受检异常。允许受检异常从 finally 块逃逸也违反了规则 ERR04-J。

### 不合规代码示例

这个不合规代码示例包含一个关闭读取器对象的 finally 块。程序员错误地假设 finally 块中的语句不会抛出异常，因此未能适当处理可能出现的任何异常。

```
public class Operation {
    public static void doOperation(String some_file) {
        // ... code to check or set character encoding ...
        try {
            BufferedReader reader =
                new BufferedReader(new FileReader(some_file));
            try {
                // Do operations
            } finally {
                reader.close();
                // ... Other cleanup code ...
            }
        } catch (IOException x) {
            // Forward to handler
        }
    }
}
```

close() 方法可以抛出 IOException，如果抛出，将阻止执行任何后续清理语句。编译器未能诊断出此问题，因为任何 IOException 都会被外部 catch 块捕获。此外，来自 close() 操作的异常可以掩盖在执行 do operations 块期间抛出的任何异常，阻止适当恢复。

### 合规解决方案（在 finally 块中处理异常）

这个合规解决方案在 finally 块内将 close() 方法调用封装在其自身的 try-catch 块中。因此，潜在的 IOException 可以在不允许其进一步传播的情况下进行处理。

```
public class Operation {
  public static void doOperation(String some_file) {
    // ... code to check or set character encoding ...
    try {
      BufferedReader reader =
          new BufferedReader(new FileReader(some_file));
      try {
        // Do operations
      } finally {
        reader.close();
      }
    } catch (IOException ie) {
      // Forward to handler
    } // ... Other clean-up code ...
  } catch (IOException x) {
    // Forward to handler
  }
}
```

### 合规解决方案（Java 1.7：try-with-resources）

Java 1.7 引入了一种名为 try-with-resources 的新功能，可在发生错误时自动关闭某些资源。这个合规解决方案使用 try-with-resources 来正确关闭文件。

