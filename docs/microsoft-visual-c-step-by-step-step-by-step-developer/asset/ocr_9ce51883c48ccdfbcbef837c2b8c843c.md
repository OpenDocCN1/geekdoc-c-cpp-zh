The NextCustomer Command object specifies the Next method as the operation to perform when the Execute method is invoked. The lambda expression () => { return this.customers.Count > 1 && this.IsAtEnd; } is specified as the function to call when the CanExecute method runs.

This expression returns true as long as the customers list contains more than one customer and the ViewModel isn’t positioned on the final customer in this list. The PreviousCustomer Command object follows the same pattern: it invokes the Previous method to retrieve the previous customer from the list. The CanExecute method returns the expression () => { return this.customers.Count > 0 && this.IsAtStart; }, which returns true as long as the customers list contains at least one customer and the ViewModel isn’t positioned on the first customer in this list.

+   9. On the **Build** menu, select **Build Solution** and verify that your app still builds without errors.

Now that you’ve added the NextCustomer and PreviousCustomer commands to the ViewModel, you can bind these commands to buttons in the view. When the user selects a button, the appropriate command will run.

Microsoft publishes guidelines for adding buttons to views in UWP apps. The general recommendation is that buttons that invoke commands should be placed on a command bar. UWP apps provide two command bars: one at the top of the form and the other at the bottom. Buttons that navigate through an app or data are commonly placed on the top command bar; this is the approach that you’ll adopt in the next exercise.

> Note You can find the Microsoft guidelines for implementing command bars at https://docs.microsoft.com/windows/apps/design/controls/command-bar.

# To add Next and Previous buttons to the Customers form

+   1. Open the MainPage.xaml file in the Design View window.

+   2. Scroll to the bottom of the **XAML** pane and add the following markup shown in bold, immediately after the final </Grid> tag but before the closing </Page> tag:

```
...
</Grid>
<Page.TopAppBar>
<CommandBar>
<AppBarButton x:Name="previousCustomer" Icon="Previous"
Label="Previous" Command="{Binding Path=PreviousCustomer}"/>
<AppBarButton x:Name="nextCustomer" Icon="Next"
Label="Next" Command="{Binding Path=NextCustomer}"/>
</CommandBar>
</Page.TopAppBar>
</Page>
```