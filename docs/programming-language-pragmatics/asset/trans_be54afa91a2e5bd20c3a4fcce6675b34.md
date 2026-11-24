

操作开始，它最终需要访问哪些数据。更糟的是，正确性取决于锁定顺序这一事实意味着基于锁的程序片段无法组合：我们不能从新的临界区内安全地调用现有的基于锁的抽象。

这些问题表明，锁可能是一种过于底层的机制。从语义角度来看，锁与临界区之间的映射是实现细节；我们真正想要的是一个可组合的原子构造。事务内存（TM）正是试图提供这一点。

## 无锁原子性

事务长期以来一直被成功地用于实现数据库操作的原子性。通常的实现是投机式的：不同线程中的事务并发执行，除非且直到它们在访问数据库中的某个共同记录时发生冲突。在没有冲突的情况下，事务完全并行运行。当发生冲突时，底层系统会在冲突线程之间进行仲裁。其中一个继续执行，并希望将其更新提交到数据库；其他事务中止并重新开始（在“回滚”迄今为止所做的工作之后）。总体效果是，事务在实现层面实现了显著的并行性，但在程序语义层面上看起来是按某个全局总序串行化的。

使用更轻量级的事务来实现内存数据结构操作原子性的想法始于1993年，当时Herlihy和Moss提出了本质上是示例13.29中提到的load_linked/store_conditional指令的多字泛化。他们的事务内存（TM）大约十年后开始重新受到关注（并获得更高级的语义），当时许多研究人员清楚地认识到，多核处理器要想取得成功，必须发展出更简单的编程技术。

TM的基本思想非常简单：程序员将代码块标记为原子—

### 示例13.47
一个简单的原子块

```
atomic {
    -- your code here
}
```

—而底层系统负责在可能时并行执行这些块。如果原子块内的代码在发生冲突时可以安全地回滚，那么实现可以基于投机。

在某些基于投机的系统中，需要等待某个前置条件的事务可以使用显式的重试原语“故意”中止自身。系统将在之前读取的某个位置被另一个线程更改之前，避免重新启动该事务。有界缓冲区的事务代码将与图13.18中的非常相似。我们只需替换

### 示例13.48
带事务的有界缓冲区

```
region buffer when full_slots < SIZE   and   region buffer when full_slots > 0
...
```

with
```
atomic
if full_slots = SIZE then retry
and
atomic
if full_slots = 0 then retry
...
...
```

TM避免了需要指定用于实现互斥的对象。它还允许将条件测试放在原子块内的任何位置。

已提出许多不同的TM实现，包括硬件和软件两种。截至2015年，IBM的z系列和p系列机器以及Intel最近版本的x86商业上提供硬件支持。语言级支持在Haskell以及几种实验性语言和方言中可用。针对C++事务扩展的正式提案正在考虑用于该语言的下一次修订，预计在2017年[Int15]。要了解TM在实践中能多大程度简化并发，还需要几年时间，但当前迹象很有希望。

## 一个示例实现

软件TM系统之间存在惊人的多样性。我们在此概述一种可能的实现，它在很大程度上基于Dice等人[DSS06]的TL2系统和Riegel等人[FRf08]的TinySTM系统。

每个活动事务都会跟踪其读取的位置以及其写入的位置和值。它还维护一个valid_time值，该值指示迄今为止其读取的所有值已知正确的最近逻辑时间。时间从全局时钟变量中获取，该变量每次事务尝试提交时增加一。最后，线程共享一个全局所有权记录表（orecs），通过对共享位置的地址进行哈希来索引。每个orec包含以下两者之一：(1) 任何被（哈希到）该orec覆盖的位置最近一次更新的逻辑时间，或(2) 当前正在尝试提交对这些位置之一的更改的事务ID。在情况(1)中，该orec被认为是未拥有的；在情况(2)中，该orec——以及由此所有哈希到它的位置——被认为是由t拥有的。

### 示例13.49 原子块的翻译

```
loop
valid_time := clock
read_set := write_map :=
try
--- your code here
commit()
break
except when abort
--- continue loop
```

在事务体中（你的代码在这里），对地址为x的位置的读取和写入被替换为对read(x)和write(x, v)的调用，使用以下代码

```
struct orec :
    owned : Boolean
    val : union (time, transaction_id)

function readx (address : value)
    if x ∈ write_map.domain then return write_map[x]
    loop
        repeat
            o : orec := orecs[hash[x]]
        until not o.owned
        t : time := o.val --- when last modified
        if t > valid_time
            --- may be inconsistent with previous reads
            validate()
        --- attempt to extend valid_time
        v : value := * x
        if o = orecs[hash[x]]
            read_set += (x)
            return v
procedure validate()
    t : time := clock
    for x : address ∈ read_set
        o : orec := orecs[hash[x]]
        if [not o.owned and o.val > valid_time]
            or [o.owned and o.val ≠ me]
            throw abort
    valid_time := t
```

```
procedure writex(x : address, v : value)
    write_map[x] := v

procedure commit()
    try
        lock_map : map address → orec :=
        done : Boolean := false
        for x : address ∈ write_map.domain
            o : orec := orecs[hash[x]]
            if o ≠ (true, me)
                if o.owned then throw abort
                if not CAS(orecs[hash[x]], o, (true, me))
                    throw abort
        lock_map[x] := o
        n : time := t + 1 fetch_and_increment(&clock)
        validate()
        done := true
        for (x, v) : (address, value) ∈ write_map
            * x := v --- write back
    finally
    --- do this however control leaves the try block
        for (x, o) : (address, orec) ∈ lock_map
            orecs[hash[x]] := if done
                then (false, n) --- update
                else o --- restore
```

如图13.19所示。还显示了在上面的try块末尾调用的commit例程。

简而言之，事务会缓冲其（投机性的）写入，直到准备好提交。然后它锁定需要写入的所有位置，验证之前读取的所有位置自那时以来未被覆盖，然后写回并解锁这些位置。始终，事务都知道其所有读取在valid_time时都是相互一致的。如果它尝试读取自valid_time以来已被更新的新位置，它会尝试将此时间扩展到全局时钟的当前值。如果它能够在提交时（在锁定所有需要更改的位置之后）执行类似的扩展，那么事务整体的累积效果将就像它在提交时瞬时发生一样。

要实现重试（未在图13.19中显示），我们可以为每个orec添加一个可选的线程列表。重试的线程会将自身添加到其read_set中每个位置的列表，然后对线程特定的信号量执行P操作。同时，任何向带有等待线程的orec提交更改的线程都会对这些线程各自的信号量执行V操作。这种机制有时会导致不必要的唤醒，但这不影响正确性。唤醒后，线程在重新启动其事务之前会从所有线程列表中移除自身。

## 挑战

在我们的示例实现中，许多细节已被略过。如果原子块内的代码抛出异常（中止除外）或执行return或退出某个外围循环的exit，示例13.49中的翻译将无法正确行为。图13.19的伪代码也未考虑事务可能嵌套的情况。

TM设计师之间仍在争论若干其他问题。对于事务内无法轻易回滚的操作（I/O、系统调用等），我们该如何处理，以及如何防止此类事务调用重试？我们如何阻止程序员创建过大的事务，以至于它们几乎总是相互冲突且无法并行运行？程序是否应该能够检测到事务正在中止？事务应如何与锁和非阻塞数据结构交互？事务与非事务代码之间的竞争应被视为程序错误吗？如果是，对可能产生的行为是否应有任何约束？任何生产级TM支持语言都需要回答这些及类似问题。

## 13.4.5 隐式同步

在几种共享内存语言中，线程对共享数据可执行的操作受到限制，使得同步可以隐含在操作本身中，而不是作为单独的显式操作出现。我们已经见过隐式同步的一个示例：HPF和Fortran 95的forall循环（示例13.10）。forall循环的独立迭代并发执行，在语义上彼此同步：每个迭代在任何迭代更新其左侧实例之前，先读取其第一个赋值语句实例中使用的所有数据。左侧更新随后发生，然后才在任何迭代读取其第二个赋值语句实例中使用的数据，以此类推。为向量机器编译forall循环虽然远非平凡，但或多或少是直接的。然而，在更传统的多处理器上，良好的性能通常取决于高质量的依赖分析，这使编译器能够识别循环内的语句实际上并不相互依赖，并可以在没有同步的情况下进行的情况。

依赖分析在其他语言中也起着至关重要的作用。在侧边栏11.1中，我们提到了纯函数式语言Sisal和pH（回顾一下

