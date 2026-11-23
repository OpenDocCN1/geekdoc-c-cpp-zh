```
<Button>
x:Name="buttonSave"
Command="Save"
Content="Save"
HorizontalAlignment="Left"
Margin="174,121,0,0"
VerticalAlignment="Top"
Width="90" Height="34"
/>
```

If the above steps are followed, run project and you will enter some information for new employee as the below output.

![](bbox=[0.15, 0.41, 0.87, 0.53])

Click Save button, it will call SaveData method which takes values from controls through Entity Data Model and save into Employees table in ERP database.

You will have received a dialog from above example if it's successfully inserted.

![](bbox=[0.36, 0.65, 0.65, 0.78])

By clicking OK button to close this dialog and continue click Display button after then, you have see an added employee as follows.