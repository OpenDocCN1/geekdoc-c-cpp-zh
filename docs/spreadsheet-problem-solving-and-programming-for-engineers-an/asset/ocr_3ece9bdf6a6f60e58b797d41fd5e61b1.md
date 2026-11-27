While the Sub in Figure 12.21 is executing, you cannot do other work on the spreadsheet or in VBE. A modification of the code provides a structure for timed execution of a Sub called TaskSub at a five-second interval.

```
Sub TimerTest()
Dim DelTime, InitTime, NewTime
DelTime = 5
InitTime = Timer
NewTime = InitTime + DelTime
Do
  If Timer >= NewTime Then
    NewTime = NewTime + DelTime
    Call TaskSub()
  EndIf
Loop
End Sub
```

This code forms an infinite loop that will never be exited until the user aborts execution. A possible use for this structure would be timed acquisition of information external to Excel, such as live data acquisition from a process or experiment.

The OnKey command is also programmed in a module. It can be used to set up on the execution of a procedure in response to a keystroke or combination keystrokes. The syntax of the command is

```
Application.OnKey "keycode", "key procedure"
```

and to cancel the event response

```
Application.OnKey "(keycode)"
```

with no procedure specified. The key codes are many. Several examples are

+   - "A" The A key
+   - "+A" Shift-A key combination
+   - "^A" Ctrl-A key combination
+   - "%A" Alt-A key combination
+   - "{ESC}" Escape key
+   - "{F12}" F12 key

The key procedure must be enclosed in quotation marks. More information is available from VBA Help.

We already used the On Error command in the example of the InputBox method in Section 12.3. It can be placed in any VBA procedure and will respond when an error occurs. There are two common implementations.

```
On Error Resume Next
```