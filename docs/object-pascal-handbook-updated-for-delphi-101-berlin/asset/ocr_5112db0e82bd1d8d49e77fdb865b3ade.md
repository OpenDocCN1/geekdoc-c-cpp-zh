# The Free and DisposeOf Methods Under ARC

Object Pascal developers are used to calling the Free method and generally protect it with a try-finally block. Given most developers who used the language for a long time will have a lot of code based on this pattern, and might still need to write this code for Delphi for Windows compatibility, it is important to focus on the use of Free under ARC.

In short, your existing code will work, but you should keep reading this section to understand how it works, what changes, and which options are available. For example, you'd generally write the code above as:

```
var
MyObj : TMySimpleClass;
begin
  MyObj := TMySimpleClass.Create;
  try
    MyObj.DoSomething;
  finally
    MyObj.Free;
  end;
end;
```

In the classic, non-ARC Object Pascal compilers, Free is a method of TObject that checks if the current reference is not nil and if this is the case calls the Destroy destructor, which removes the objects from memory after executing the proper destructor code.

In the new ARC Object Pascal compilers, instead, the call to Free is “replaced” with the assignment of the variable to nil. Where this was the last reference to the object, it will still be removed from memory after calling its destructor. In this case the behavior is identical between the two memory models. If there are other outstanding references, nothing happens (except for a decrease in the reference count), which is different from the traditional model, in which the object gets deleted anyway and you end up with a dangling reference (a reference to an object that doesn’t exist any more).

What about calling FreeAndNil (MyObj), rather than just calling Free? The scenario is almost identical, as the only different is that in non-ARC compilers we also have the object reference set to nil, something the ARC compilers do anyway when Free is called.

So is this all fine? Well, in most cases but not always. There are scenarios when you really want to execute the destructor code (maybe closing a file or a database connection) right away, regardless of the fact that there might be other pending references. There are also cases in the Object Pascal RTL libraries and other third