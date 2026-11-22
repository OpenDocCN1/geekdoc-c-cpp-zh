```
{$DEFINE USECustomFixedSizeMoveRoutines} // active setting
```

For this demo I've turned on the following relevant settings, reported here to give you an idea of the kind of available defines:

```
{$DEFINE FullDebugMode}
{$DEFINE LogErrorsToFile}
{$DEFINE EnableMemoryLeakReporting}
{$DEFINE HideExpectedLeaksRegisteredByPointer}
{$DEFINE RequireDebuggerPresenceForLeakReporting}
```

The test program (in the folder FastMMCode, which also includes the full source of the version of FastMM4 that I used, for your convenience) activates the custom version of the memory manager in the project source code file, by setting it as the first program unit:

```
program FastMMCode;
uses
  FastMM4 in 'FastMM4.pas',
  Forms,
  FastMMForm in 'FastMMForm.pas'; {Form1}
```

You'll also need a local copy of the FastMM_FullDebugMode.dll file to make it work. This demo program causes a buffer overrun by getting more text that it can fit in the local buffer, as Length(Caption) is larger than the 5 characters provided:

```
procedure TForm1.Button2Click(Sender: TObject);
var
  pch1: PChar;
begin
  GetMem (pch1, 5);
  GetWindowText(Handle, pch1, Length(Caption));
  ShowMessage (pch1);
  FreeMem (pch1);
end;
```

The memory manager allocates extra bytes at the beginning and at the end of each memory block with special values, and checks for those values when you free each memory block. This is why you get the error on the FreeMem call. As you press the button (in the debugger) you'll see a very long error message, which is also logged to the file:

```
FastMMCode_MemoryManager_EventLog.txt
```

This is the output of the overrun error, with stack traces at the time of the allocation and free operations, plus the current stack trace and (mostly omitted) memory dump:

```
FastMM has detected an error during a FreeMem operation. The block footer has been corrupted.
The block size is: 5
```