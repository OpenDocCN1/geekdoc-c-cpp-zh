class form. If you change the caption of one of the buttons and add a new button the textual description will change accordingly:

```
inherited Form2: TForm2
  Caption = 'Form2'
  ...
  inherited Button1: TButton
    Text = 'Hide Form'
  end
  object Button3: TButton
    Text = 'New Button'
    OnClick = Button3Click
  end
end
```

Only the properties with a different value are listed, because the others are simply inherited as they are.

# Figure 2.7:
The two forms of the
VirtualInheritTest
example at run time

![](bbox=[0.42, 0.4, 0.88, 0.67])

Each of the buttons of the first form has an onclick handler, with simple code. The first button shows the second form calling its Show method; the second button a simple message.

What happens in the inherited form? First we should change the behavior of the Show button to implement it as a Hide button. This implies not executing the base class event handler (so we've commented out the default inherited call). For the Hello button, instead, we can add a second message to the one displayed by the base class, by leaving the inherited call:

```
procedure TForm2.Button1Click(Sender: TObject);
```