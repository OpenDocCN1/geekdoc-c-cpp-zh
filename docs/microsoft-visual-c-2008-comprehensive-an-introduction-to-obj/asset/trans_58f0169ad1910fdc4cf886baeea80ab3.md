

public void TransactionLoop()
{
    const int MAX_WITHDRAWAL = 200;
    for(int x = 0; x < 100; ++x)
    {
        Withdraw(r.Next(1, MAX_WITHDRAWAL));
    }
}

- 5. 接下来，添加一个类来测试 BankAccount 类。该类名为 TestBankAccount，包含一个 Main() 方法。声明一个起始余额常量和一个可进行取款的账户所有者数量常量。然后声明一个数组，用于为每个所有者保存一个 Thread。用起始余额实例化一个银行账户。在循环中，将新的 Thread 放入数组的每个元素，使用 TransactionLoop() 方法作为 ThreadStart 委托。然后，在第二个循环中，启动每个 Thread。

class TestBankAccount
{
    public static void Main()
    {
        const double STARTING_BAL = 500;
        const int OWNERS = 10;
        Thread[] threads = new Thread[OWNERS];
        BankAccount acc = new BankAccount(STARTING_BAL);
        int x;
        for(x = 0; x < OWNERS; ++x)
        {
            Thread t = new Thread(new ThreadStart(acc.TransactionLoop));
            threads[x] = t;
        }
        for(x = 0; x < OWNERS; ++x)
        {
            threads[x].Start();
        }
    }
}

- 6. 将文件另存为 BankAccount.cs。编译并运行程序。图 15-22 显示了典型的执行情况。根据您的操作系统，可能会收到 BankAccount.exe 已停止工作的通知，系统会要求您单击按钮关闭程序。您可以安全地执行此操作。

```
C:\CH\Chapter.15\BankAccount
Original balance: 500
Original balance: 500
Withdraw: 58
New balance: 425
Withdraw: 93
Original balance: 500
Withdraw: 87
New balance: 245
Original balance: 245
Withdraw: 117
New balance: 128
Original balance: 128
Withdraw: 112
New balance: 16
Withdraw: 8
Original balance: 16
New balance: 8
Withdraw: 8
Original balance: 8
New balance: 5
Withdraw: 5
Original balance: 5
New balance: 4
Withdraw: 4
New balance: 493
Original balance: 4
New balance: 1
New balance: 332
Original balance: 1
New balance: 0
Original balance: 4
Withdraw: 1
New balance: -1

Unhandled Exception: System.Exception: Balance is negative
at BankAccount.Withdraw(Double amount)
at System.Threading.ThreadHelper.ThreadStart_Context(Object state)
at System.Threading.ExecutionContext.Run(ExecutionContext executionContext, ContextCallback callback, Object state)
at System.Threading.ThreadHelper.ThreadStart()
Unhandled Exception: System.Exception: Balance is negative
at BankAccount.Withdraw(Double amount)
at System.Threading.ThreadHelper.ThreadStart_Context(Object state)
at System.Threading.ExecutionContext.Run(ExecutionContext executionContext, ContextCallback callback, Object state)
at System.Threading.ThreadHelper.ThreadStart()

Unhandled Exception:
C:\CH\Chapter.15>
```

图 15-22 BankAccount 程序的典型执行

图 15-22 中的输出明显表明 BankAccount 程序运行得不太好。例如：

- 原始余额为 $500。
- 请求取款 $17。
- 第二个线程显示原始余额为 $500。
- 请求取款 $58。
- 新余额现在为 $425，比原始余额少了 $17 加上 $58。
- 第三笔交易取款 $93，但随后第四笔交易显示余额回到 $500。如果您逐条查看列表中的交易，会发现余额乱七八糟地上下波动，因为早期的线程在较晚的线程已经完成后才显示最终余额。最后，当余额低于 0 时，会抛出未处理的异常。在异常消息的第二行中，您可以看到“Balance is negative”语句。

该程序的问题可以通过少量添加来纠正。

## 通过锁定取款过程来同步银行账户应用程序

接下来，您将对 BankAccount 程序进行微小调整，以锁定取款过程，使同一时间只有一个账户所有者可以进行取款。

### 改进 BankAccount 程序：

- 1. 在文本编辑器中打开 BankAccount.cs 文件。立即将其另存为 BankAccount2.cs。
- 2. 将类名更改为 BankAccount2。同时更改构造函数名以及 Main() 方法中对 BankAccount 的两处引用，使它们匹配。
- 3. 在 Withdraw() 方法中，在取款过程周围添加 lock。在方法的左花括号之后，添加以下内容作为前两行：
  ```
  lock (this)
  {
  ```
- 4. 作为 Withdraw() 方法中的最后一行，就在右花括号之前，添加另一个右花括号来结束被锁定的语句块。换句话说，以下语句被包含在 lock 块中：
  ```
  if(balance < 0)
  {
      throw new Exception("Balance is negative");
  }
  if(balance >= amount)
  {
      Console.WriteLine("Original balance: " + balance);
      Console.WriteLine(" Withdraw: " + amount);
      balance -= amount;
      Console.WriteLine(" New balance: " + balance);
  }
  ```

- 5. 如果需要，可以在 `lock()` 块内缩进语句以改善代码外观。此步骤并非生成可运行程序所必需。

- 6. 保存文件，然后编译并运行它。图 15-23 显示了典型的执行情况。每次取款和新余额都合理，因为同一时间只有一个账户所有者可以进行取款。从一个线程访问之前余额的那一刻起，直到取款过程完成，其他线程都无法干扰。当余额达到 0 时，不再允许取款。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_731_0.png)

图 15-23 BankAccount2 程序的典型执行

## 章节摘要

- 线程是一组程序语句的执行流。C# 允许您启动（或开始）多个并发执行的线程，无论您使用的是单处理器还是多处理器机器。使用多个执行线程称为多线程。共享处理器时间的概念称为时间片。多线程程序通常运行得更快，但更重要的是，它们更加用户友好。

- Thread 对象在其生命周期中可以处于多种状态之一，包括 Unstarted、Running 和 Stopped。实例化 Thread 对象的程序会将 ThreadStart 委托传递给对象的构造函数；该委托由无参数的 void 方法初始化。

- 线程具有许多有用的属性，可提供有关线程的信息。线程可以同时处于 Background 状态和任何其他状态；您可以通过将 IsBackground 属性设置为 true 来将线程置于 Background 状态。进程必须等待所有前台线程执行完毕并进入 Stopped 状态，进程才能结束。

- 您可以创建一个包装器类，以便使用线程所使用的无参数委托方法的限制。

每个 **Thread** 都有一个优先级（或等级），用于确定对操作系统资源的优先访问权。共有五个 **ThreadPriority** 值。线程调度是操作系统为每个运行中的线程分配处理器时间的过程；线程调度程序保持最高优先级的线程运行，但也会为较低优先级的 **Thread** 分配时间，以防止饥饿。

有时多个线程需要使用共享对象。线程同步可防止共享对象引起的问题。**Monitor** 类提供锁定对象的手段，以实现对共享数据的同步访问。锁定对象意味着只有一个线程可以访问它。

## 关键术语

**线程** 是一组程序语句的执行流。

**多线程** 是在程序中使用多个执行线程的过程。

当任务 **并发** 执行时，它们在同一时间段内执行。

当任务 **并行** 执行时，它们并发执行。

**时间片轮转** 是共享处理器时间的概念。

**时间片** 是每个线程用于执行的小段处理器时间。

**Thread 类** 用于创建应用程序主线程之外的线程。

**ThreadStart 委托** 是 **Thread** 执行的方法。

当操作系统将处理器分配给线程时，即正在 **调度线程**。

**垃圾回收** 是自动内存管理；垃圾回收器释放程序不再需要的对象所占用的内存。

编程语言中的 **弃用** 功能已被更新的技术取代，不应再使用。

处于 **后台状态** 的线程在有空闲时间时运行，因为没有前台状态的线程需要 CPU 时间。

**包装器类** 是您围绕数据或方法封装的类，用于为其添加额外功能。

**密封类** 不可被扩展。

**优先级** 是对操作系统资源的优先访问等级。

**同级** 是优先级相同的 **Thread**。

**ThreadPriority 枚举** 定义了 C# 中的优先级。

**线程调度** 是操作系统为每个运行中的线程分配处理器时间的过程。

**饥饿** 是指 **Thread** 由于其他 **Thread** 的优先级而无法取得任何进展的情况。

