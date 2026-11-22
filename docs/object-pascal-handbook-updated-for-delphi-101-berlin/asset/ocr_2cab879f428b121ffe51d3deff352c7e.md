This is done to emphasize how different instances of the same form type each have their own clicks count. This is the code of the two methods:

```
procedure TForm1.Button1Click(Sender: TObject);
var
  NewForm: TForm1;
begin
  NewForm := TForm1.Create(Application);
  NewForm.Show;
end;

procedure TForm1.Button2Click(Sender: TObject);
begin
  Close;
end;
```

# The Self Keyword

We've seen that methods are very similar to procedures and functions. The real difference is that methods have an extra, implicit parameter. This is a reference to the current object, the object the method is applied to. Within a method you can refer to this parameter—the current object—using the self keyword.

This extra hidden parameter is needed when you create several objects of the same class, so that each time you apply a method to one of the objects, the method will operate only on its own data and not affect the other sibling objects.

> We have already seen the role of the self keywords in Chapter 5, while discussing records. The concept and its implementation are very similar. Again, historically self was first introduced for classes and later extended to records, when methods were added also to this data structure.

For example, in the SetValue method of the TDate class, listed earlier, we simply use Month, Year, and day to refer to the fields of the current object, something you might express as:

```
Self.Month := m;
Self.Day := d;
```

This is actually how the Object Pascal compiler translates the code, not how you are supposed to write it. The Self keyword is a fundamental language construct used by the compiler, but at times it is used by programmers to resolve name conflicts and to make tricky code more readable.