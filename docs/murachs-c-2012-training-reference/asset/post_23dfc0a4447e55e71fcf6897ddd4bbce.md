
## The event handlers for the Menu page

```
private void btnFutureValue_Click(object sender, RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(FutureValuePage));
}

private void btnDepreciation_Click(object sender, RoutedEventArgs e)
{
    this.Frame.Navigate(typeof(DepreciationPage));
}
```

## The event handler for the Future Value page

```
private void btnCalculate_Click(object sender, RoutedEventArgs e)
{
    try
    {
        if (IsValidData())
        {
            decimal monthlyInvestment =
                Convert.ToDecimal(txtMonthlyInvestment.Text);
            decimal interestRateYearly =
                Convert.ToDecimal(txtInterestRate.Text);
            int years = Convert.ToInt32(txtYears.Text);

            int months = years * 12;
            decimal monthlyInterestRate = interestRateYearly / 12 / 100;
            decimal futureValue = CalculateFutureValue(
                monthlyInvestment, monthlyInterestRate, months);

            txtFutureValue.Text = futureValue.ToString("c");
            txtMonthlyInvestment.Focus(FocusState.Programmatic);
        }
    }
    catch (Exception ex)
    {
        MessageDialog msg = new MessageDialog(ex.Message + "\n\n" +
            ex.GetType().ToString() + "\n" +
            ex.StackTrace, "Exception");
        var result = msg.ShowAsync();
    }

    // Call the XAML animation for the future value text block
    DropDownResult.Begin();
}
```

## The event handlers for the Depreciation page

Part 2 of figure 26-9 presents the two event handlers for the Depreciation page. The first one is executed when the page is loaded. It loads the combo box with the values the user can select for the life of an asset. Then, it sets the SelectedIndex property of the combo box to 4 so the fifth item in the list is displayed by default.

The second event handler is executed when the Calculate button is clicked. Like the Future Value page, the code for this page includes an argument on the Focus method that moves the focus to the Initial Cost text box. It also uses the MessageDialog class to display error messages. And it uses the Begin method of the ChangeListColor resource that's defined in the XAML for the page to start the animation for the list box.

```
private void pageRoot_Loaded(object sender, RoutedEventArgs e)
{
    // populate the Life combo box with ints from 1 to 40
    for (int i = 1; i <= 40; i++)
    {
        cboLife.Items.Add(i);
    }
    cboLife.SelectedIndex = 4;
}

private void btnCalculate_Click(object sender, RoutedEventArgs e)
{
    try
    {
        if (IsValidData())
        {
            double cost = Convert.ToDouble(txtInitialCost.Text);
            double salvage = Convert.ToDouble(txtFinalValue.Text);
            lstDepreciation.Items.Clear();
            int life = Convert.ToInt32(cboLife.SelectedItem);
            double dLife = (double)life;

            for (int i = 1; i <= life; i++)
            {
                double period = (double)i;
                double yearlyAllowance =
                    CalculateSYDDepreciation(
                    cost, salvage, dLife, period);
                lstDepreciation.Items.Add(
                    "Year " + i + ": " + yearlyAllowance.ToString("c"));
            }
            txtInitialCost.Focus(FocusState.Programmatic);
        }
    }
    catch (Exception ex)
    {
        MessageDialog msg = new MessageDialog(ex.Message + "\n\n" +
            ex.GetType().ToString() + "\n" +
            ex.StackTrace, "Exception");
        var result = msg.ShowAsync();
    }

    // Call the XAML animation for the list box
    ChangeListColor.Begin();
}
```

## Visual Studio features for developing Windows Store apps

Visual Studio 2012 includes several features that can help you develop Windows Store apps. You'll learn about some of these features in the topics that follow. Note that these features are available with any of the full editions of Visual Studio 2012. In addition, they're available with Visual Studio 2012 Express for Windows 8.

## The Windows Store app project templates

Figure 26-10 describes the three templates it provides for creating Windows Store projects. You can use the Split App template to create a project with two pages like the ones shown at the top of this figure. Here, the first page includes a list of groups. Then, if the user selects a group, the second page displays the items in the group and the user can select an item to display its details.

The Grid App template is similar, but it provides for three pages. The first page uses a grid to display groups, along with the items in each group. Then, the user can select a group to display another page that provides the details for the group and a list of the items in the group. The third page displays the details for an individual item, and the user can display this page by selecting an item in one of the other two pages.

The Split App and Grid App templates are useful when you want to create an app that displays information by navigating among groups and the items in those groups. For all other apps, you'll want to use the Blank App template. This template creates a project with a single, blank page. In most cases, you'll delete this page and add the pages you want using the provided page templates. That includes templates for all of the pages of the Split App and Grid App project templates. It also includes a Basic Page template that includes the code for a back button and page title and the code that provides for layout awareness.

Before I go on, you should know that you have to have a developer license before you can create a Windows Store app. The first time you try to create a Windows Store app, you'll be prompted to get a license. This license is free, but it must be renewed every 30 days unless you have a developer account, which lets you submit your apps to the Windows Store. If you have a developer account, the license is good for 90 days. Visual Studio will prompt you to renew the license when it expires. You can also renew it before it expires using the Project→Store→Acquire Developer License command (or the Store→Acquire Developer License command from Visual Studio Express).

### The two pages of the Split App template

![](img/02fb839fef7d0d6dbcc9389ed7c298da_832_0.png)

### Three Windows Store app project templates

| Template | Description |
| :--- | :--- |
| Blank App | Creates a single-page project with no predefined controls or layout. |
| Split App | Creates a two-page project that provides for navigating among grouped items displayed in a list. The first page lists the groups and lets the user select a group. The second page lists the items in the selected group and lets the user select an item to display its details. |
| Grid App | Creates a three-page project that provides for navigating among groups of items displayed in a grid. The first page displays the groups of items and lets the user select a group or an item. The second page displays the details for a selected group, along with a list of the items in that group, and lets the user select an item. The third page displays the details for an item. |

### Description

- The Split App and Grid App templates generate code that provides for hierarchical navigation, moving between group and detail levels, and layout awareness.
- Visual Studio also provides individual page templates, including a Basic Page template that provides a page template, a back button, and layout awareness.

## How to use the XAML Designer

To design the user interface for a Windows Store app, you use the XAML Designer shown in figure 26-11. The main difference between this designer and the Form Designer is that the XAML Designer consists of two panes. The XAML pane displays the XAML for the page, and the Design pane shows the user interface that the XAML creates.

To add controls to a page, you can use the same basic skills you use to add controls to a form. For example, you can click on a control in the Toolbox and then click in the page where you want to place the control. Or, you can drag the control from the Toolbox to the page. When you develop a Windows Store app, you can also drag a control from the Toolbox to the XAML pane. Finally, you can enter the code for a control directly into the XAML pane.

To change the properties of a control, you can select it in the Design pane or place the cursor in the element that defines the control in the XAML pane. Then, the properties of the control are displayed in the Properties window and you can change them from there. You can also change properties directly in the XAML pane.

When you design a page for a Windows Store app, you typically start by designing the page that will be displayed in full-screen landscape view state. Then, when you have that view state the way you want it, you can provide code for displaying the page in the other view states. One way to do that is to use the Device tab that’s shown in this figure.

To display a page in the various view states, you can use the View buttons at the top of the Device tab. To see how the page will look in snapped view state, for example, you can click the Snapped button. The first time you do that, the size of the back button and page title will be reduced if you started the page from a template that includes the code for making those changes. However, the rest of the elements will remain at their full size, and any portion of the page that extends beyond 320 pixels is cut off.

At this point, you can make any changes you need for the page to fit in the allotted space. That includes resizing and repositioning elements as well as deleting elements. But first, you should select the Enable State Recording option on the Device tab. That way, any changes you make will be recorded in the Visual State Manager as you saw earlier in this chapter. When you’re done, be sure to remove the check mark from this option.

As you develop a Windows Store app, you’ll want to run and test it to be sure it works the way it should. You can run an app from Visual Studio on your local machine, on a remote machine, or in the simulator. To change the location, you select an option from the drop-down list to the right of the Run button. Then, you can click this button or press F5 to run the app in the selected location.

When you first run an app, it occupies the entire screen. If you want to see what the app looks like when it’s displayed in snapped view, you can use the Windows+Period key combination. The first time you use this key combination, the app is displayed in snapped view at the right side of the screen. The second time, it’s displayed in snapped view at the left side of the screen. And the third time, it’s redisplayed in full-screen landscape view.
