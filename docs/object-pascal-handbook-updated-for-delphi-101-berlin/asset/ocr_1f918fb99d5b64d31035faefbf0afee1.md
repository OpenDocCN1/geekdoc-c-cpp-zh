when the form is created and re-created each time one of the radio buttons is selected (here I'm showing only the code of the second radio button):

```
procedure TFormAnimals.FormCreate(Sender: TObject);
begin
  MyAnimal := TAnimal.Create;
end;

procedure TFormAnimals.RadioButton2Change(Sender: TObject);
begin
  MyAnimal.Free;
  MyAnimal := TDog.Create;
end;
```

![](bbox=[0.11, 0.32, 0.86, 0.53])

Finally, the Kind button calls the getKind method for the current animal and displays the result in the memo covering the bottom part of the form:

```
procedure TFormAnimals.BtnKindClick(Sender: TObject);
begin
  Show(MyAnimal.GetKind);
end;
```

# Late Binding and Polymorphism

Object Pascal functions and procedures are usually based on static binding, which is also called early binding. This means that a method call is resolved by the compiler or the linker, which replaces the request with a call to the specific memory location where the compiled function or procedure resides. (This is also known as the address of the function.) Object-oriented programming languages allow the use of another form of binding, known as dynamic binding, or late binding. In this case,