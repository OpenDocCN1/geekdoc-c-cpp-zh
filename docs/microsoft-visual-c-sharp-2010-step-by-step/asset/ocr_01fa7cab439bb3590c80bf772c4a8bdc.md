+   6. Add the equivalent binding and binding rule to the Text property of the eventList combo box, associating it with the EventName property of the orderData object, as shown here in bold:

```
<ComboBox Height="23" HorizontalAlignment="Left" Margin="156,29,0,0"
Name="eventList" VerticalAlignment="Top" Width="205" >
<ComboBox.Text>
<Binding Source="{StaticResource orderData}" Path="EventName" >
<Binding.ValidationRules>
<ExceptionValidationRule/>
</Binding.ValidationRules>
</Binding>
</ComboBox.Text>
</ComboBox.Items>
</ComboBox>
```

+   7. On the Debug menu, click Start Without Debugging to build and run the application.

+   8. When the form appears, on the File menu click Purchase without entering any data.
+   The message “Purchasing 0 tickets for customer: for event:” appears.

+   9. Click OK.

+   10. On the Ticket Orders form, select Little Mudford Festival from the Event combo box,
+   type C1234 in the customerReference text box, and then select Premium in the Privilege
+   Level combo box.

Nothing noteworthy should happen.

+   11. Click the customerReference text box, delete the reference number you entered, and
+   then click the Privilege Level combo box again.

This time, the customerReference text box is highlighted with a red border. When
the binding attempted to copy the value that the user entered to the TickerOrder
object, the value was an empty string, so the CustomerReference property throws an
ApplicationException exception. In these circumstances, a control that uses binding
indicates that an exception has occurred by displaying a red border.

+   12. Type C1234 in the customerReference text box again, and then click the Privilege Level
+   combo box.

The red box around the customerReference text box disappears.

+   13. Delete the value in the customerReference text box again. On the File menu, click
+   Purchase.

Rather, surprisingly, no red border appears around the customerReference text box.

+   14. In the message box, click OK, and then click the Privilege Level combo box.

The red border now appears around the customerReference text box.