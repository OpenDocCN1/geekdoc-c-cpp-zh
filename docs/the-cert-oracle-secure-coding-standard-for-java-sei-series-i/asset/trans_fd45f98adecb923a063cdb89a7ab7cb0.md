

```
// cleanup resources
d = null;
} finally {
    super.finalize(); // Call BaseClass's finalizer
}
}

public void doLogic() throws Throwable {
// any resource allocations made here will persist

// inconsistent object state
System.out.println(
    "This is sub-class! The date object is: " + d);
// 'd' is already null
}
}

public class BadUse {
public static void main(String[] args) {
    try {
        BaseClass bc = new SubClass();
        // Artificially simulate finalization (do not do this)
        System.runFinalizersOnExit(true);
    } catch (Throwable t) {
    // handle error
    }
}
}
```

此代码输出：

子类 finalize！
父类 finalize！
这是子类！日期对象为：null

## 合规解决方案

Joshua Bloch [Bloch 2008] 建议显式实现 stop() 方法，使类在其生命周期结束后处于不可用状态。类中的私有字段可以指示类是否不可用。所有类方法在操作类之前都必须检查此字段。这类似于规则 OBJ11-J 中讨论的"initialized flag"-合规解决方案。一如既往，调用终止逻辑的好地方是在 finally 块中。

## 异常

MET12-EX0：在使用本机代码时可以使用终结器，因为垃圾收集器无法回收用另一种语言编写的代码所占用的内存，而且对象的生命周期通常未知。同样，本机进程不得执行任何需要立即释放资源的关键任务。

任何重写 finalize() 的子类都必须显式调用其超类的方法。终结器没有自动链式调用。处理此问题的正确方法如下。

```
protected void finalize() throws Throwable {
    try {
        //...
    } finally {
        super.finalize();
    }
}
```

更昂贵的解决方案是声明一个匿名类，以确保超类的 finalize() 方法一定会运行。此解决方案适用于 public nonfinal 类。"如果子类重写 finalize() 且不显式调用 super.finalize，终结器守护对象会强制调用 super.finalize" [JLS 2005]。

```
public class Foo {
    // The finalizeGuardian object finalizes the outer Foo object
    private final Object finalizeGuardian = new Object() {
        protected void finalize() throws Throwable {
            // Finalize outer Foo object
        }
    };
    ...
}
```

在处理本机代码时，顺序问题可能很危险。例如，如果对象 A 引用对象 B（直接或通过反射），而 B 先被终结，则 A 的终结器可能最终会解引用悬空的本机指针。要对终结器施加显式顺序，请确保在 A 的终结器结束之前 B 保持可达。可以通过在某个全局状态变量中添加对 B 的引用，并在 A 的终结器执行时将其删除来实现这一点。另一种方法是使用 java.lang.ref 引用。

MET12-EX1：如规则 OBJ11-J 所述，类可以使用空 finalize() 来防止终结器攻击。

## 风险评估

不当使用终结器可能导致垃圾回收就绪对象复活，并导致拒绝服务漏洞。

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| MET12-J | 中等 | 可能 | 中等 | P8 | L2 |

**相关漏洞** AXIS2-4163 描述了 Axis Web 服务框架中 finalize() 方法的一个漏洞。终结器在执行自身清理之前错误地调用了 super.finalize()。当垃圾收集器运行时，这会导致 GlassFish 中出现错误。

## 相关指南

- MITRE CWE CWE-586：显式调用 Finalize()
- CWE-583：finalize() 方法声明为 public
- CWE-568：finalize() 方法未调用 super.finalize()

## 参考文献

- [API 2006] finalize()
- [Bloch 2008] 第 7 条。避免使用终结器
- [Blohm 2005]
- [Coomes 2007] "Sneaky" 内存保留
- [Darwin 2004] 第 9.5 节，终结方法
- [Flanagan 2005] 第 3.3 节，销毁和终结对象
- [JLS 2005] §12.6，类实例的终结

## 异常行为 (ERR)

### 规则

| 规则 | 页码 |
|---|---|
| ERR00-J. 不要抑制或忽略受检异常 | 256 |
| ERR01-J. 不允许异常暴露敏感信息 | 263 |
| ERR02-J. 防止记录数据时发生异常 | 268 |
| ERR03-J. 方法失败时恢复先前对象状态 | 270 |
| ERR04-J. 不要在 finally 块中突然退出 | 275 |
| ERR05-J. 不要让受检异常从 finally 块中逃逸 | 277 |
| ERR06-J. 不要抛出未声明的受检异常 | 280 |
| ERR07-J. 不要抛出 RuntimeException、Exception 或 Throwable | 285 |
| ERR08-J. 不要捕获 NullPointerException 或其任何祖先 | 288 |
| ERR09-J. 不允许不可信代码终止 JVM | 296 |

### 风险评估摘要

| 规则 | 严重性 | 可能性 | 修复成本 | 优先级 | 级别 |
|---|---|---|---|---|---|
| ERR00-J | 低 | 可能 | 中等 | P4 | L3 |
| ERR01-J | 中等 | 可能 | 高 | P4 | L3 |
| ERR02-J | 中等 | 可能 | 高 | P6 | L2 |
| ERR03-J | 低 | 可能 | 高 | P2 | L3 |
| ERR04-J | 低 | 可能 | 中等 | P4 | L3 |
| ERR05-J | 低 | 不太可能 | 中等 | P2 | L3 |
| ERR06-J | 低 | 不太可能 | 高 | P1 | L3 |
| ERR07-J | 低 | 可能 | 中等 | P6 | L2 |
| ERR08-J | 中等 | 可能 | 中等 | P12 | L1 |
| ERR09-J | 低 | 不太可能 | 中等 | P2 | L3 |

## ERR00-J. 不要抑制或忽略受检异常

程序员通常通过使用空或简单的 catch 块来捕获异常，从而抑制受检异常。每个 catch 块必须确保程序仅在保持有效不变量的情况下继续。因此，catch 块必须要么从异常情况中恢复，要么重新抛出异常以允许 try 语句中最近的封闭 catch 子句恢复，要么抛出与 catch 块上下文相适应的异常。

异常会中断应用程序的预期控制流。例如，在 try 块中，抛出异常的点之后出现的任何表达式或语句的任何部分都不会被求值。因此，必须适当处理异常。抑制异常的许多理由都是无效的。例如，当无法指望客户端从根本问题中恢复时，良好的做法是允许异常向外传播，而不是捕获并抑制异常。

## 不合规代码示例

此不合规代码示例仅打印异常的堆栈跟踪。

```
try {
  //...
} catch (IOException ioe) {
  ioe.printStackTrace();
}
```

打印异常的堆栈跟踪对于调试很有用，但由此产生的程序执行相当于抑制异常。打印堆栈跟踪还可能向攻击者泄露有关进程结构和状态的信息。（有关更多信息，请参见规则 ERR01-J。）请注意，尽管此不合规代码示例通过打印堆栈跟踪来响应异常，但随后它会继续执行，仿佛未抛出异常一样。也就是说，应用程序的行为不受抛出异常的影响，只是抛出异常的点之后 try 块中出现的任何表达式或语句都不会被求值。

## 合规解决方案（交互式）

此合规解决方案通过请求用户指定另一个文件名来处理 FileNotFoundException。

```
volatile boolean validFlag = false;
do {
  try {
    // If requested file does not exist, throws FileNotFoundException
    // If requested file exists, sets validFlag to true
    validFlag = true;
  } catch (FileNotFoundException e) {
    // Ask the user for a different file name
  }
} while (validFlag != true);
// Use the file
```

为遵守规则 ERR01-J，应仅允许用户访问用户特定目录中的文件。这可以防止逃逸循环的任何其他 IOException 泄露敏感的文件系统信息。

## 合规解决方案（异常报告器）

对异常情况的适当报告取决于上下文。例如，GUI 应用程序应以图形方式报告异常，例如在错误对话框中。大多数库类应能客观地确定应如何报告异常以保持模块化；它们不能依赖 System.err、任何特定的日志记录器或窗口环境的可用性。因此，希望报告异常的库类应指定其用于报告异常的 API。此合规解决方案同时指定了用于报告异常的接口（导出 report() 方法）和库可使用的默认异常报告器类。异常报告器可以被子类重写。

