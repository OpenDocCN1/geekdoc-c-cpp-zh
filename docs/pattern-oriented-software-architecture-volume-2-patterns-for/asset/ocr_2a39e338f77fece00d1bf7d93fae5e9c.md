Our concrete proactor implementation overrides the pure virtual methods it inherits from class Proactor_Implementation:

```
class Win32_Proactor_Implementation :
    public Proactor_Implementation {
    public:
```

The Win32_Proactor_Implementation constructor creates the completion port and caches it in the completion_port_ data member:

```
Win32_Proactor_Implementation:: () {
    completion_port_ = CreateIoCompletionPort
        (INVALID_HANDLE, 0, 0, 0);
}
```

The register_handle() method associates a HANDLE with the completion port:

```
void Win32_Proactor_Implementation::register_handle
    (HANDLE h) {
    CreateIoCompletionPort (h, completion_port_,0,0);
}
```

All subsequent completion events hat result from asynchronous operations invoked via the HANDLE will be inserted into this proactor's completion port by the Windows NT operating system.

The next code fragment shows how to implement the handle_events() method:

```
void Win32_Proactor_Implementation::handle_events
    (Time_Value *wait_time = 0) {
    u_long num_bytes;
    OVERLAPPED *act;
}
```

This method first calls the GetQueuedCompletionStatus() asynchronous event demultiplexing function to dequeue the next completion event from the completion port:

```
BOOL status = GetQueuedCompletionStatus
    (completion_port_, &num_bytes,
    0, &act,
    wait_time == 0 ? : wait_time->msec ());
```

When this function returns, the ACT received from the Windows NT operating system is downcast to become an Async_Result *:

```
Async_Result *async_result =
    static_cast <Async_Result *> (act);
```