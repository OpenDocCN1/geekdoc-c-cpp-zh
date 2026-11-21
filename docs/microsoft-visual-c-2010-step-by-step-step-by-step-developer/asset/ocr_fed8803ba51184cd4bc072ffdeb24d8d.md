+   6. In the Privilege Level combo box, select Premium Executive, and then on the File menu click Purchase.

Verify that a Purchased message box now appears displaying the text "Event: Little Mudford Festival Customer: C1234 Privilege: PremiumExecutive Tickets: 8" and that none of the controls on the form are highlighted. The data is now complete and consistent.

+   7. Experiment with other combinations of values, and verify that the validation works as expected. When you other have finished, close the form and return to Visual Studio.

In this chapter, you saw how to perform basic validation by using the default exception validation rule processing provided by using data binding. You learned how to define your own custom validation rules if you want to perform more complex checks.

+   - If you want to continue to the next chapter
+     Keep Visual Studio 2010 running, and turn to Chapter 25.
+   - If you want to exit Visual Studio 2010 now
+     On the File menu, click Exit. If you see a Save dialog box, click Yes and save the project.

# Chapter 24 Quick Reference

| To | Do this |
|---|---|
| Use data binding to bind a property of a control on a form to a property of another control on the same form | In the XAML code for the property of the control, create a binding. Reference the control containing the property to bind to by using the ElementName tag, and the property to bind to by using the Path tag. For example:
<TextBox ...>
    <TextBox.Text>
        <Binding ElementName="numberOfTickets"
                 Path="Value" />
    </TextBox.Text>
</TextBox> |
| Use data binding to bind a property of a control on a form to a property of an object | In the XAML code for the property of the control, specify a binding source identifying the object and the name of the property in the object to bind to. For example:
<TextBox ...>
    <TextBox.Text>
        <Binding Source="{StaticResource orderData}"
                 Path="ForeName" />
    </TextBox.Text>
</TextBox> |