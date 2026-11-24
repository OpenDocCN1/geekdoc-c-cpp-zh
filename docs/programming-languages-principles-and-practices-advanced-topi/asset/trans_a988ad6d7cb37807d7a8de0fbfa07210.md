

```
task userInput is
entry buttonClick (button: out ButtonID);
entry keyPress (ch: out character);
end userInput;
```

任务向外部导出入口名称，方式与受保护类型相同。因此，另一个任务可以通过“调用”userInput.buttonClick(b) 或 userInput.keyPress(c) 与 userInput 进行会合。然而，入口没有代码体。相反，入口必须出现在接受语句内部，接受语句提供了入口被调用时要执行的代码。接受语句只能出现在任务体内部，其在任务体中的位置决定了何时执行。入口的调用者将等待任务到达相应的接受语句；同样，如果没有调用发生，到达接受语句的任务将等待相应的调用。因此，会合发生在被调用任务体中相应接受语句出现的位置，会合时传递的消息由入口参数表示。每个入口都有一个关联的队列，用于维护等待接受语句被执行的进程。该队列以先进先出（FIFO）方式管理。

```
task body userInput is
begin
...
-- respond to a button click request:
accept buttonClick (button: out ButtonID) do
-- get a button click while the caller waits
end buttonClick; -- caller can now continue
-- continue with further processing
...
-- now respond to a keypress request:
accept keyPress (ch: out character) do
-- get a keypress while the caller waits
end keyPress; -- caller can now continue
-- continue with further processing
end userInput;
```

执行接受语句时，调用者保持挂起状态，同时执行接受体中的代码（do 和 end 之间的语句）。接受语句不需要命名入口的调用者。因此，Ada 的消息传递机制像过程调用一样是非对称的。入口/接受机制可以完全用于同步，在这种情况下，入口不需要代码体。

通常，充当其他客户端任务服务器的任务会希望维护一组可能的入口集合，以便接受并等待其中一个入口被调用，随后处理该入口并循环回去等待下一个入口。可以选择哪些入口取决于多种条件（例如队列是否为空或缓冲区是否已满）。通过选择语句来维护要接受的入口集合。选择语句的 EBNF 如下：

```
select
[when condition =>] select-alternative
{or [when condition =>] select-alternative}
[else statement-sequence]
end select ;
```

其中，选择备选项是后跟一系列语句的接受语句，或后跟一系列语句的延迟语句（此处未描述），或终止语句。

选择语句的语义如下。对选择语句中的所有条件进行求值，求值为 true 的条件对应的选择备选项被标记为打开。如果另一个任务已为其入口执行了入口调用，则会选择打开的接受语句进行执行。如果有多个可用的接受语句，则任选一个执行。如果没有可用的打开接受语句且存在 else 部分，则执行 else 部分的语句序列。如果没有 else 部分，则任务等待某个打开接受语句的入口调用。如果没有打开的接受语句，则如果存在 else 部分，将执行 else 部分。如果没有 else 部分，则引发异常条件（参见第 9 章）。

将控制流循环回一组选择备选项并非基本选择命令的一部分，但可以通过在循环中包围选择语句轻松实现。

延续前面的示例，userInput 体可以按如下结构组织，以便作为 KeyPress 和 buttonClick 请求的服务器行为：

```
(1) task body userInput is
(2) begin
(3) loop
(4) select
(5) when buttonClicked =>
(6) -- respond to a button click request:
(7) accept buttonClick (button: out ButtonID) do
(8) -- get and return a button click
(9) -- while the caller waits
(10) end buttonClick; -- caller can now continue
(11) -- do some buttonClick cleanup
(12) or when keypressed =>
(13) -- now respond to a keypress request:
(14) accept keyPress (ch: out character) do
(15) -- get a keypress while the caller waits
(16) end keyPress; -- caller can now continue
(17) -- do some keyPress cleanup
(18)     or terminate;
(19)     end select;
(20)     end loop;
(21) end userInput;
```

请注意选择语句中的终止备选项（第 18 行）。在 Ada 中，任务终止可以通过两种方式发生。要么任务执行完毕且未创建任何仍在执行的依赖任务（即子进程），要么任务正在带有打开的终止备选项的选择语句中等待，并且其主体（创建它的父任务中的块）已执行完毕。在这种情况下，由同一主体创建的所有其他任务也必须已终止或正在终止备选项处等待，此时它们会同时终止。这样可以避免在必须等待子任务完成的父任务中编写显式同步语句（如 join 或 wait）。

当然，具有前述行为的任务，视情况而定，在 Ada 中用受保护类型编写可能更好。例如，我们可以编写有界缓冲区（图 13.10）的一个版本，它使用任务和会合来提供互斥和同步，尽管受保护类型可能更合适。代码在图 13.11 中。请注意，由于任务不同于受保护类型，不能具有返回值的函数，而必须通过入口中的参数返回值，因此图 13.11 中的缓冲区代码需要对图 13.10 中的消费者代码进行小修改。详细内容留给读者（练习 13.39）。

我们提供两个 Ada 中任务的附加示例。第一个（图 13.12）是将信号量类型实现为任务类型。请注意，在该示例中，对 signal 或 wait 等无参数入口的接受中的代码块可以为空，在这种情况下可以省略 do ... end。第二个示例（图 13.13）是一个使用任务进行并行矩阵乘法的 Ada 包。

```
task buf is
  entry insert(ch: in character);
  entry delete(ch: out character);
  entry more(notEmpty: out boolean);
end;
task body buf is
  MaxBufferSize: constant integer := 5;
  store: array (1..MaxBufferSize) of character;
  bufferStart: integer := 1;
  bufferEnd: integer := 0;
  bufferSize: integer := 0;
begin
  loop
    select
      when bufferSize < MaxBufferSize =>
        accept insert(ch: in character) do
          bufferEnd := bufferEnd mod MaxBufferSize + 1;
          store(bufferEnd) := ch;
end insert;
bufferSize := bufferSize + 1;
or when bufferSize > 0 =>
    accept delete(ch: out character) do
        ch := store(bufferStart);
    end delete;
    bufferStart := bufferStart mod MaxBufferSize + 1;
    bufferSize := bufferSize - 1;
or
    accept more(notEmpty: out boolean) do
        notEmpty := bufferSize > 0;
    end more;
or terminate;
end select;
end loop;
end buf;
```

### 图 13.11 作为 Ada 任务的有界缓冲区

```
task type Semaphore is
    entry initSem (n: in integer);
    entry wait; -- use wait instead of delay, which is reserved in Ada
    entry signal;
end;
task body Semaphore is
    count : integer;
begin
    accept initSem (n: in integer) do
        count := n;
    end initSem;
    loop
        select
        when count > 0 =>
            accept wait;
            count := count - 1 ;
        or
            accept signal;
            count := count + 1;
        or
            terminate;
        end select;
    end loop;
end Semaphore;
```

### 图 13.12 Ada 中的信号量任务类型

