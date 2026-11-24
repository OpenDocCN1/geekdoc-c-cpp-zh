

也可以声明任务类型和变量，以获取多个特定类型的任务或对任务执行进行动态控制。例如，

```
task type T is
...
end;
task body T is
...
begin
...
end T;
p,q: T;
```

声明了一个任务类型 T 和两个类型为 T 的任务 p 和 q。

除了任务（Ada 83 的一部分）之外，Ada 95 还具有称为 **受保护对象** 的监视器，它们对应于 Java 的同步对象。受保护类型或对象的声明也以类似方式分为规格说明和体。例如，受保护队列类型可以声明如下：

```
protected type Queue is -- specification
procedure enqueue (item: in ...);
entry dequeue (item: out ...);
function empty return boolean;
private
-- private data here
-- size: natural;
...
end Queue;
protected body Queue is
-- implementation of services here
end Queue;
```

如本示例所示，受保护对象内的操作分为三种不同类型：函数、过程和条目。这三者在 Java 意义上都是同步的，但存在以下差异：函数不允许更改受保护对象的局部状态，但可以由任意数量的调用者执行，前提是当前没有过程或条目正在执行。然而，过程和条目一次只能由单个调用者执行，并且没有函数可以与过程或条目同时执行（这是标准的多读者单写者协议）。

受保护对象中过程与条目的区别在于，过程始终可以执行（受互斥规则约束），而条目只能在某个条件下执行，该条件称为条目屏障。例如，dequeue 操作是一个条目，因为只有在队列非空时才能执行，而 enqueue 操作是一个过程，因为它始终可以执行（假设队列大小可以任意扩展）。如果任务调用的条目屏障已关闭（即为 false），则该任务将被挂起并放置在该条目的等待队列中，直到屏障变为打开（即为 true），此时该条目等待队列中的任务将被重新激活。（每当另一个任务退出可能更改条目屏障值的过程或条目时，都会重新评估关闭的条目。）因此，Ada 受保护对象条目对应于监视器条件变量（以及条件为真时要执行的相关代码）。Ada 条目类似于调用 wait 或 sleep 的 Java 同步方法。区别在于，Java 每个对象只有一个 wait 条目，而 Ada 每个条目都有一个等待队列。此外，Ada 运行时系统会在适当的时间自动重新计算条目屏障并唤醒等待任务，因此 Ada 中没有 notify 或 notifyAll 调用。作为条目声明的示例，我们如下详细说明前面的 Queue 体：

```
protected body Queue is
    procedure enqueue (item: in ...) is
    begin
        ...
    end enqueue;
    entry dequeue (item: out ...) when size > 0 is
    begin
        ...
    end dequeue;
    function empty return boolean is
    begin
        return size > 0;
    end empty;
end Queue;
```

作为 Ada 中受保护类型和任务使用的完整示例，图 13.10 给出了有界缓冲区问题的解决方案。

```
(1) with Text_IO; use Text_IO;
(2) procedure BoundedBuffer is
(3) type StoreType is array (positive range <>) of character;
(4) protected type Buffer (MaxBufferSize: positive) is
(5) entry insert(ch: in character);
(6) entry delete(ch: out character);
(7) function more return boolean;
(8) private
(9) store: StoreType(1..MaxBufferSize);
(10) bufferStart: integer := 1;
(11) bufferEnd: integer := 0;
(12) bufferSize: integer := 0;
(13) end Buffer;
(14) protected body Buffer is
(15) entry insert(ch: in character)
(16) when bufferSize < MaxBufferSize is
(17) begin
(18) bufferEnd := bufferEnd mod MaxBufferSize + 1;
(19) store(bufferEnd) := ch;
(20) bufferSize := bufferSize + 1;
(21) end insert;
(22) entry delete(ch: out character)
(23) when bufferSize > 0 is
(24) begin
(25) ch := store(bufferStart);
(26) bufferStart := bufferStart mod MaxBufferSize + 1;
(27) bufferSize := bufferSize - 1;
(28) end delete;
(29) function more return boolean is
(30) begin
(31) return bufferSize > 0;
(32) end more;
(33) end Buffer;
(34) buf: Buffer(5); -- buffer of size 5
(35) task producer;
(36) task body producer is
(37) ch: character;
(38) begin
(39) loop
(40) if end_of_file then exit;
(41) end if;
(42) if end_of_line then
(43) skip_line;
(44)-- use carriage return in buf to indicate new line:
(45) buf.insert(character'(Standard.Ascii.CR));
(46) else
(47) get(ch);
(48) buf.insert(ch);
(49) end if;
(50) end loop;
(51) end producer;

(52) task consumer;
(53) task body consumer is
(54) ch: character;
(55) begin
(56) while (not producer'terminated or buf.more) loop
(57) buf.delete(ch);
(58) -- carriage return indicates new line:
(59) if ch = character'(Standard.Ascii.CR) then
(60) new_line;
(61) else put(ch);
(62) end if;
(63) end loop;
(64) end consumer;

(65) begin
(66) null; -- no code needed, tasks execute automatically
(67) end BoundedBuffer;
```

![](img/85124354cf8e5cf8b578cdba2a298d9b_618_0.png)

## 13.6 消息传递

消息传递是一种用于进程同步和通信的机制，采用并行处理器的分布式模型。它由 Brinch-Hansen 等人于 1970 年左右引入。

在最基本的形式中，语言中的消息传递机制由两个操作组成：send 和 receive，可以用 C 语法定义如下：

```
void send(Process to, Message m);
void receive(Process from, Message m);
```

在这种形式下，发送进程和接收进程都必须命名。这意味着每个发送者都必须知道其接收者，反之亦然。特别是，发送进程和接收进程必须在彼此的作用域内具有名称。一种限制较少的 send 和 receive 形式取消了命名发送者和接收者的要求：

```
void send(Message m);
void receive(Message m);
```

在这种情况下，发送的消息将发送给任何愿意接收它的进程，消息将从任何发送者接收。更常见的是，消息传递机制要求 send 指定接收者，但允许 receive 从任何进程接收。这是不对称的，但它模拟了过程调用的情况，其中只有调用者必须知道被调用过程的名称，而被调用过程通常不知道其调用者。

关于 send 和 receive 操作的其他问题围绕着希望通过 send 和 receive 进行通信的进程的同步：

- 1. 发送者必须等待接收者准备好才能发送消息，还是即使没有可用接收者，发送者也可以继续执行？如果是，消息是否存储在缓冲区中以供以后接收？
- 2. 接收者必须等待直到有消息可发送，还是接收者可以接收空消息并继续执行？

在发送者和接收者都必须等待对方准备好的情况下，消息传递机制有时称为会合。当消息被缓冲时，会出现其他问题。例如，可以缓冲的消息数量是否有大小限制？由哪个进程管理缓冲区？如果由单独的进程管理缓冲区，那么在 send 和 receive 调用中命名的是缓冲区（或其管理进程），而不是发送和接收进程。在这种情况下，我们有一个邮箱机制，进程从命名（或编号）的邮箱中“投递”和“检索”消息。有时会将所有者分配给邮箱（例如，创建邮箱的进程可以成为其所有者）。在这种情况下，邮箱可能由其所有者而不是单独的进程来管理。

任何消息传递机制的关键是控制设施，以允许进程测试消息的存在、仅在某些条件下接受消息，并从多个可能的消息中进行选择。通常，这些控制结构受 Dijkstra 的 guarded if 和 guarded do 命令的影响或基于它们（参见第 9 章）。

接下来，我们将讨论 Ada 的消息传递版本，这是一种会合形式。其他形式的消息传递包括 Hoare 的通信顺序进程（CSP）语言框架及其在 occam 语言中的实现；在大型网络上分布计算的机制，例如远程过程调用（RPC）或远程方法调用（RMI，由 Java 运行时库支持）；以及各种接口标准，以促进不同计算机和操作系统之间代码执行的统一共享，例如 MPI（消息传递接口）、CORBA（公共对象请求代理体系结构）和 COM（公共对象模型）。有关这些机制的信息，请参见注释和参考文献，这些内容超出了本入门章节的范围。

### 13.6.1 Ada 中的任务会合

到目前为止，您已将 Ada 任务视为类似于 Java 线程，每个任务执行一段代码，并通过监视器内的受保护（同步）代码进行通信。然而，Ada 任务还可以通过会合机制相互传递消息。事实上，Ada83 没有监视器，因此会合是以同步方式在任务之间共享数据的唯一方法。（我们将稍后回到此问题。）

会合点由任务条目定义，它们在外观上与受保护类型条目相似，但用法（令人困惑的是）完全不同。条目在任务的规格说明中定义，就像受保护类型一样：

