
```
task userInput is
entry buttonClick (button: out ButtonID);
entry keyPress (ch: out character);
end userInput;
```

A task exports entry names to the outside world just as protected types do. Thus, another task can rendezvous with userInput by "calling" userInput.buttonClick(b) or userInput.keyPress(c). However, entries do not have code bodies. Instead, entries must appear inside an accept statement, which provides the code to execute when the entry is called. Accept statements can only appear inside the body of a task, and their position inside the body determines when they will be executed. The caller of an entry will wait for the task to reach a corresponding accept statement, and, similarly, if no call has occurred, a task that reaches an accept statement will wait for a corresponding call. Thus, a rendezvous occurs at the point in the called task’s body where the corresponding accept statement appears, and the message that is passed at the rendezvous is represented by the entry parameters. Each entry has an associated queue to maintain processes that are waiting for an accept statement to be executed. This queue is managed in a first in, first out fashion.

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

An accept statement has the following form (in EBNF notation):

```
accept entry-name [formal-parameter-list]
[do statement-sequence end [entry-name]];
```

When an accept statement is executed, the caller remains suspended while the code in the accept body is executed (the statements between the do and the end). An accept statement does not need to name the caller of the entry. Thus, Ada's message-passing mechanism is asymmetric like procedure calls. The entry/accept mechanism can be used entirely for synchronization, in which case a body of code for the entry is unnecessary.

Typically, a task that operates as a server for other client tasks will want to maintain a set of possible entries that it will accept and wait for one of these entries to be called, whereupon it will process the entry and loop back to wait for the next entry. Which entries can be selected can depend on a number of conditions (such as whether a queue is empty or a buffer is full). Maintaining a set of entries to accept is done through the select statement. The EBNF for a select statement is:

```
select
[when condition =>] select-alternative
{or [when condition =>] select-alternative}
[else statement-sequence]
end select ;
```

where a select-alternative is an accept statement followed by a sequence of statements, or a delay statement (not described here) followed by a sequence of statements, or a terminate statement.

The semantics of the select statement are as follows. All the conditions in the select statement are evaluated, and those that evaluate to true have their corresponding select alternatives tagged as open. An open accept statement is selected for execution if another task has executed an entry call for its entry. If several accepts are available, one is chosen arbitrarily. If no open accepts are available and there is an else part, the statement sequence of the else part is executed. If there is no else part, the task waits for an entry call for one of the open accepts. If there are no open accepts, then the else part is executed if it exists. If there is no else part, an exception condition is raised (see Chapter 9).

Looping back to a set of select alternatives is not part of the basic select command but can easily be achieved by surrounding a select statement with a loop.

Continuing with the previous example, the userInput body might be structured as follows to allow it to behave as a server for KeyPress and buttonClick requests:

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

Note the terminate alternative in the select statement (line 18). Termination of tasks in Ada can occur in one of two ways. Either the task executes to completion and has not created any dependent tasks (i.e., child processes) that are still executing, or the task is waiting with an open terminate alternative in a select statement, and its master (the block of its parent task in which it was created) has executed to completion. In that case, all the other tasks created by the same master must also have terminated or are waiting at a terminate alternative, in which case they all terminate simultaneously. This avoids the necessity of writing explicit synchronization statements (such as join or wait) in a parent task that must wait for the completion of its children.

Of course, a task with the preceding behavior might, depending on circumstances, be better written as a protected type in Ada. For example, we can write a version of the bounded buffer (Figure 13.10) that uses a task and rendezvous to provide mutual exclusion and synchronization, even though a protected type is likely to be more appropriate. The code is in Figure 13.11. Note that, because tasks, unlike protected types, cannot have functions that return values, but must return values through parameters in entries, the buffer code in Figure 13.11 requires a small modification in the consumer code of Figure 13.10. We leave the details to the reader (Exercise 13.39).

We offer two additional examples of tasks in Ada. The first (Figure 13.12) is an implementation of a semaphore type as a task type. Note in that example that the code block in an accept of a parameterless entry such as signal or wait can be empty, in which case the do ... end can be omitted. The second example (Figure 13.13) is an Ada package using tasks for parallel matrix multiplication.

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

### Figure 13.11 A bounded buffer as an Ada task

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

### Figure 13.12 A semaphore task type in Ada
