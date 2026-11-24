(continued)

```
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

# Figure 13.11 A bounded buffer as an Ada task

```
task type Semaphore is
    entry initSem (n: in integer);
    entry wait; -- use wait instead of delay, which is reserved in Ada
    entry wait;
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

# Figure 13.12 A semaphore task type in Ada