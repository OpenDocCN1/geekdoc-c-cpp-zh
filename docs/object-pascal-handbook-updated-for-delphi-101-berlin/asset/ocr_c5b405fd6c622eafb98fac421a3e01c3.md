```
AButton: TButton;
begin
  AButton := TButton.Create(Self);
  AButton.Parent := Self;
  AButton.SetBounds(X, Y, 100, 40);
  Inc (FCounter);
  AButton.Text := 'Button' + IntToStr (FCounter);
  AButton.OnClick := btnNewClick;
end;
```

With this code each of the dynamically created buttons will react to a click of the mouse by showing a message that depends on the button, even if using a single event handler, thanks to the use of the sender parameter of the event. An example of the output is visible in Figure 10.1.

**Figure 10.1:**
The message displayed by dynamically created buttons in the DynamicEvents application project

![](bbox=[0.54, 0.35, 0.89, 0.75])