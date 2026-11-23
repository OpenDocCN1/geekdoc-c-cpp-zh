

如果有此要求，你可以创建一个锁，并在另一个事务中更改它之前，等待一个事务释放该锁：

```
public Transactional(T value)
{
    if (Transaction.Current == null)
    {
        this.liveValue = value;
    }
    else
    {
        this.liveValue = default(T);
        GetEnlistment().Value = value;
    }
}

public Transactional()
    : this(default(T)) { }

private ResourceManager<T> GetEnlistment()
{
    Transaction tx = Transaction.Current;
    Trace.Assert(tx != null,
        "Must be invoked with ambient transaction");

    if (enlistedTransaction == null)
    {
        enlistment = new ResourceManager<T>(this, tx);
        tx.EnlistVolatile(enlistment, EnlistmentOptions.None);
        enlistedTransaction = tx;
        return enlistment;
    }
    else if (enlistedTransaction == Transaction.Current)
    {
        return enlistment;
    }
    else
    {
        throw new TransactionException(
            "This class only supports enlisting with one transaction");
    }
}
```

属性 Value 返回所包含类的值并对其进行设置。但是，在使用事务时，你不能直接设置和返回 liveValue 变量。只有当对象位于事务之外时，才会出现这种情况。为了使代码更易读，属性 Value 在其实现中使用了方法 GetValue 和 SetValue：

```
public T Value
{
    get { return GetValue(); }
    set { SetValue(value); }
}
```

方法 GetValue 检查是否存在环境事务。如果不存在，则返回 liveValue。如果存在环境事务，则前面所示的 GetEnlistment 方法返回资源管理器，并通过 Value 属性返回事务中所包含对象的临时值。

方法 SetValue 与 GetValue 非常相似；区别在于它会更改当前值或临时值：

```
protected virtual T GetValue()
{
    if (Transaction.Current == null)
    {
        return liveValue;
    }
    else
    {
        return GetEnlistment().Value;
    }
}

protected virtual void SetValue(T value)
{
    if (Transaction.Current == null)
    {
        liveValue = value;
    }
    else
    {
        GetEnlistment().Value = value;
    }
}
```

在类 Transactional<T> 中实现的 Commit 和 Rollback 方法由资源管理器调用。Commit 方法使用第一个参数接收到的临时值设置当前值，并在事务完成时将变量 enlistedTransaction 设为 null。使用 Rollback 方法时，事务也会完成，但这里会忽略临时值，并继续使用当前值：

```
internal void Commit(T value, Transaction tx)
{
    liveValue = value;
    enlistedTransaction = null;
}

internal void Rollback(Transaction tx)
{
    enlistedTransaction = null;
}
```

由于类 Transactional<T> 使用的资源管理器仅在 Transactional<T> 类本身内部使用，因此它被实现为内部类。通过构造函数，将 parent 变量设置为与事务包装器类关联。事务中使用的临时值是从当前值复制的。请记住事务的隔离要求（代码文件 CustomResource/ResourceManager.cs）：

```
using System;
using System.Diagnostics;
using System.IO;
using System.Runtime.Serialization.Formatters.Binary;
using System.Transactions;

namespace Wrox.ProCSharp.Transactions
{
    public partial class Transactional<T>
    {
        internal class ResourceManager<TI> : IEnlistmentNotification
        {
            private Transactional<TI> parent;
            private Transaction currentTransaction;

            internal ResourceManager(Transactional<TI> parent, Transaction tx)
            {
                this.parent = parent;
                Value = DeepCopy(parent.liveValue);
                currentTransaction = tx;
            }

            public TI Value { get; set; }
        }
    }
}
```

由于临时值可能在事务中更改，因此包装器类的当前值可能不会在事务中更改。在使用某些类创建副本时，可以调用由 ICloneable 接口定义的 Clone 方法。但是，由于 Clone 方法的定义方式，它允许实现创建浅拷贝或深拷贝。如果类型 T 包含引用类型并实现浅拷贝，更改临时值也会更改原始值。这将与事务的隔离性和一致性特性冲突。因此，需要深拷贝。

要执行深拷贝，方法 DeepCopy 将对象序列化到流中，并从流中反序列化对象。因为在 C# 5 中无法为类型 T 定义指示需要序列化的约束，所以类 Transactional<T> 的静态构造函数会通过检查 Type 对象的 IsSerializable 属性来检查类型是否可序列化：

```
static ResourceManager()
{
    Type t = typeof(TI);
    Trace.Assert(t.IsSerializable, "Type " + t.Name +
        " is not serializable!");
}

private TI DeepCopy(TI value)
{
    using (var stream = new MemoryStream())
    {
        var formatter = new BinaryFormatter();
        formatter.Serialize(stream, value);
        stream.Flush();
        stream.Seek(0, SeekOrigin.Begin);
        return (TI)formatter.Deserialize(stream);
    }
}
```

接口 IEnlistmentNotification 由类 ResourceManager<T> 实现。这是参与事务的要求。

Prepare 方法的实现通过调用 preparingEnlistment.Prepared() 来响应。将临时值分配给当前值不应该有问题，因此 Prepare 方法会成功。使用 Commit 方法的实现时，会调用父级的 Commit 方法，其中变量 liveValue 会被设置为事务中使用的 ResourceManager 的值。Rollback 方法只是完成工作并保持当前值不变。对于易失性资源，在 InDoubt 方法中能做的事情不多。写入日志条目可能很有用：

```
public void Prepare(PreparingEnlistment preparingEnlistment)
{
    preparingEnlistment.Prepared();
}

public void Commit(Enlistment enlistment)
{
    parent.Commit(Value, currentTransaction);
    enlistment.Done();
}

public void Rollback(Enlistment enlistment)
{
    parent.Rollback(currentTransaction);
    enlistment.Done();
}

public void InDoubt(Enlistment enlistment)
{
    enlistment.Done();
}
}
}
```

现在可以使用类 Transactional<T> 将非事务类变为事务类——例如 int 和 string，但也包括 Student 等更复杂的类——只要该类型可序列化（代码文件 CustomResource/Program.cs）：

```
using System;
using System.Transactions;

namespace Wrox.ProCSharp.Transactions
{
    class Program
    {
        static void Main()
        {
            var intVal = new Transactional<int>(1);
            var student1 = new Transactional<Student>(new Student());
            student1.Value.FirstName = "Andrew";
            student1.Value.LastName = "Wilson";

            Console.WriteLine("before the transaction, value: {0}",
                intVal.Value);
            Console.WriteLine("before the transaction, student: {0}",
                student1.Value);

            using (var scope = new TransactionScope())
            {
                intVal.Value = 2;
                Console.WriteLine("inside transaction, value: {0}",
                    intVal.Value);

                student1.Value.FirstName = "Ten";
                student1.Value.LastName = "SixtyNine";

                if (Utilities.AbortTx())
                    scope.Complete();
            }

            Console.WriteLine("outside of transaction, value: {0}",
                intVal.Value);
            Console.WriteLine("outside of transaction, student: {0}",
                student1.Value);
        }
    }
}

