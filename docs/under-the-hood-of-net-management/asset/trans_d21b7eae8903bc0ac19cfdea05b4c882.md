

一旦编译器施展魔法，我们就得到了清单 4.48 中的代码。

```csharp
[CompilerGenerated]
private sealed class <>c__DisplayClass4
{
    // Fields
    public Person targetEmployee;

    // Methods
    public bool <WhoReportsTo>b__3(Employee d)
    {
        return (d.ReportsTo == this.targetEmployee);
    }
}
```

清单 4.48：封装捕获变量的动态生成类。

匿名方法实际上被“封闭”在一个由编译器生成的动态类中，该类为匿名方法引用的每个外部变量包含一个成员变量。只要委托可访问，这个生成的类及其所有封闭变量都将保持活跃。这种延长的生命周期会显著推迟变量符合垃圾回收条件的时间，从而创建看起来像内存泄漏的情况。

避免与内存密集型变量一起使用闭包。

### yield 的影响

在 C# 中，yield 关键字用于生成迭代器模式的实现，在 .NET 中这是 IEnumerable 的实现。这是 C# 语言中一个有用但使用不足的特性，可以大大降低遍历惰性或动态对象集合的复杂度。使用 yield 关键字的方法必须返回 IEnumerable、IEnumerable<T>、IEnumerator 或 IEnumerator<T>。出于类型安全和语义考虑，通常更倾向于返回 IEnumerable<T>。

`yield` 语句背后实际发生的事情通常很难理解。编译器会获取使用 `yield` 语句的方法，并将其转换为实现方法逻辑的类。这个类实现了 `IEnumerator` 模式，每次调用迭代器（`MoveNext` 方法）时，都会再次调用你的原始方法。当遇到 `yield` 语句时，`MoveNext` 方法返回。这意味着你的方法将为最终返回的每个元素被调用一次。生成的代码会跟踪对方法的多次调用之间的状态。

这有几个优点。从内存角度来看，最重要的是，你永远不需要声明调用代码看似要遍历的列表。一次只需将一个项目保留在内存中，如果一次只使用一个对象，这可以带来巨大的改进。使用 `yield` 语句，你可以以更自然的方式编写逻辑，仿佛所有处理都在单个方法调用中完成，并让编译器处理多个方法调用之间的状态处理。

考虑清单 4.49 中的示例。处理逻辑以自然风格编写，使用简单的循环，但我们避免了必须一次性将列表中的所有 360 个元素都保留在内存中。根据列表中元素的大小和元素数量，这可以大幅减少内存占用。最重要的是，我们不必牺牲可读性来获得性能优势。

```csharp
public IEnumerable<AmortizationScheduleItem> CalculatePayments
    (decimal principal, int term, decimal interestRate,
    decimal monthlyPayment, DateTime startingDate)
{
    decimal totalInterest = 0;
    decimal balanceAmount = principal;
    for (int count = 0; count <= term - 1; count++)
    {
        decimal monthInterest = principal*
        ((interestRate/100m)*(1.0m/12.0m));
        decimal monthPrincipal = monthlyPayment - monthInterest;
        totalInterest += monthInterest;
        principal -= monthPrincipal;
        balanceAmount = balanceAmount - monthPrincipal;
    }

    var monthlyDetail = new AmortizationScheduleItem
    {
        Date = startingDate.AddMonths(count),
        Balance = balanceAmount,
        PrincipalPaid = monthPrincipal,
        InterestPaid = monthInterest,
        Payment = monthlyPayment,
        TotalInterest = totalInterest
    };
    yield return monthlyDetail;
}
```

清单 4.49：使用 yield 降低内存占用的直观支付计算器。

CalculatePayments 方法使用 yield 语句在计算每个项目时返回结果。通过在循环中计算所有值，我们可以轻松跟踪中间值并使用它们来构建下一个结果，但在幕后，我们并没有在单个循环中运行所有这些计算。幸运的是，我们通常可以忽略这些烦人的细节。编译器获取这个简单的方法并将其转换为类似于清单 4.50 的类。

## 第 4 章：常见内存问题

```csharp
[CompilerGenerated]
private sealed class <CalculatePayments>d__5 : IEnumerable<AmortizationScheduleItem>, IEnumerable, IEnumerator<AmortizationScheduleItem>, IEnumerator, IDisposable
{
    // Fields
    private int <>1__state;
    private AmortizationScheduleItem <>2__current;
    public decimal <>3__interestRate;
    public decimal <>3__monthlyPayment;
    public decimal <>3__principal;
    public DateTime <>3__startingDate;
    public int <>3__term;
    public Program <>4__this;
    public AmortizationScheduleItem <>g__initLocal4;
    private int <>1__initialThreadId;
    public decimal <balanceAmount>5__7;
    public int <count>5__8;
    public decimal <monthInterest>5__9;
    public AmortizationScheduleItem <monthlyDetail>5__b;

    public decimal <monthPrincipal>5__a;
    public decimal <totalInterest>5__6;
    public decimal interestRate;
    public decimal monthlyPayment;
    public DateTime startingDate;
    public int term;

    // Methods
    [DebuggerHidden]
    public <CalculatePayments>d__5(int <>1__state)
    {
        this.<>1__state = <>1__state;
        this.<>1__initialThreadId = Thread.CurrentThread.ManagedThreadId;
    }

    private bool MoveNext()
    {
        switch (this.<>1__state)
        {
        case 0:
            this.<>1__state = -1;
            this.<totalInterest>5__6 = 0M;
            this.<balanceAmount>5__7 = this.<>3__principal;
            this.<count>5__8 = 0;
            while ((this.<count>5__8 < (this.term - 1)))
            {
                this.<monthInterest>5__9 = this.<>3__principal *
                ((this.interestRate / 100M) * 0.08333M);
                this.<monthPrincipal>5__a = this.monthlyPayment -
                this.<monthInterest>5__9;
                this.<totalInterest>5__6 += this.<monthInterest>5__9;
                this.<>3__principal = this.<monthPrincipal>5__a;
                this.<balanceAmount>5__7 -= this.<monthPrincipal>5__a;
                this.<>g__initLocal4 = new AmortizationScheduleItem();
                this.<>g__initLocal4.Date =
                this.startingDate.AddMonths(this.<count>5__8);
                this.<>g__initLocal4.Balance =
                this.<balanceAmount>5__7;
                this.<>g__initLocal4.PrincipalPaid =
                this.<monthPrincipal>5__a;
                this.<>g__initLocal4.InterestPaid =
                this.<monthInterest>5__9;
                this.<>g__initLocal4.Payment = this.monthlyPayment;
                this.<>g__initLocal4.TotalInterest =
                this.<totalInterest>5__6;
                this.<monthlyDetail>5__b = this.<>g__initLocal4;
                this.<>2__current = this.<monthlyDetail>5__b;
                this.<>1__state = 1;
                return true;
            Label_0190:
                this.<>1__state = -1;
                this.<count>5__8++;
            }
            break;

        case 1:
            goto Label_0190;
        }
        return false;
    }

    [DebuggerHidden]
    IEnumerator<AmortizationScheduleItem>
    IEnumerable<AmortizationScheduleItem>.GetEnumerator()
    {
        Program.<CalculatePayments>d__5 d;
        if ((Thread.CurrentThread.ManagedThreadId ==
        this.<>1__initialThreadId) && (this.<>1__state == -2))
        {
            this.<>1__state = 0;
            d = this;
        }
        else
        {
            d = new Program.<CalculatePayments>d__5(0);
            d.<>4__this = this.<>4__this;
        }
        d.<>3__principal = this.<>3__principal;
        d.<>3__term = this.<>3__term;
        d.<>3__interestRate = this.<>3__interestRate;
        d.<>3__monthlyPayment = this.<>3__monthlyPayment;
        d.<>3__startingDate = this.<>3__startingDate;
        return d;
    }

    [DebuggerHidden]
    IEnumerator IEnumerable.GetEnumerator()
    {
        return this.System.Collections.Generic.
            IEnumerable<ConsoleApplication1.AmortizationScheduleItem>.
            GetEnumerator();
    }

    [DebuggerHidden]
    void IEnumerator.Reset()
    {
        throw new NotSupportedException();
    }

    void IDisposable.Dispose()
    {
    }

    // Properties
    AmortizationScheduleItem IEnumerator<AmortizationScheduleItem>.Current
    {
        [DebuggerHidden]
        get
        {
            return this.<>2__current;
        }
    }

    object IEnumerator.Current
    {
        [DebuggerHidden]
        get
        {
            return this.<>2__current;
        }
    }
}
```

清单 4.50：编译器展开的 yield 的影响。

