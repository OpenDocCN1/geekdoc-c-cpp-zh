
If the wizard's sidebar is enabled, users can jump from page to page in any order. If the logic you're implementing through the wizard requires that preconditions be met before a certain step is reached, you should write a SideBarButtonClick event handler and ensure that the requirements have been met.

A wizard click event requires a WizardNavigationEventHandler delegate (which is defined for you by ASP.NET):

```
public delegate void WizardNavigationEventHandler(
 object sender,
 WizardNavigationEventArgs e);
```

The WizardNavigationEventArgs structure contains two useful properties that inform you about the 0-based indexes of the page being left and the page being displayed. The CurrentStepIndex property returns the index of the last page visited; NextStepIndex returns the index of the next page. Note that both properties are read-only.

The following code shows a sample handler for the Next button. The handler prepares a summary message to show when the user is going to the Finish page:

```
void OnNext(object sender, WizardNavigationEventArgs e)
{
    // Collect the input data if going to the last page
    // -1 because of 0-based indexing, add -1 if you have a Complete page
    if (e.NextStepIndex == QueryWizard.WizardSteps.Count - 2)
        PrepareFinalStep();
}
```

```
void PrepareFinalStep()
{
    string cmdText = DetermineCommandText();

    // Show a Ready-to-go message
    var sb = new StringBuilder("");
    sb.AppendFormat("You're about to run: <br><br>{0}<hr>", cmdText);
    sb.Append("<b><br>Ready to go?<br>");
    ReadMsg.Text = sb.ToString();
}
```

```
string DetermineCommandText()
{
    // Generate and return command text here
}
```

Each page displayed by the wizard is a kind of panel (actually, a view) defined within a parent control—the wizard. This means that all child controls used in all steps must have a unique ID. It also means that you can access any of these controls just by name. For example, if one of the pages contains a text box named, say, ProviderName, you can access it from any event handler by using the ProviderName identifier.

The preceding code snippet is an excerpt from a sample wizard that collects input and runs a database query. The first step picks up connection information, whereas the second step lets users define tables, fields, and optionally a WHERE clause. The composed command is shown in the Finish page, where the wizard asks for final approval. (See Figure 9-10)

![](img/d5885b58b7e505fdf2c39c12f41dce6f_429_0.png)

FIGURE 9-10 Two successive pages of the sample wizard: query details and the Finish step.

### Canceling Events

The WizardNavigationEventArgs structure also contains a read/write Boolean property named Cancel. If you set this property to true, you just cancel the ongoing transition to the destination page. The following code shows how to prevent the display of the next step if the user is on the Start page and types in john as the user ID:

```
void OnNext(object sender, WizardNavigationEventArgs e)
{
    if (e.CurrentStepIndex == 0 &&
        CommString.Text.IndexOf("UID=john") > -1)
    {
        e.Cancel = true;
        return;
    }
}
```

You can cancel events from within any transition event handler and not just from the NextButtonClick event handler. This trick is useful to block navigation if the server-side validation of the input data has failed. If you do cause a step to fail, though, you're responsible for showing some feedback to the user.

Note You can't cancel navigation from within the ActiveViewChanged event. This event follows any transition events, such as the NextButtonClick or PreviousButtonClick event, and it occurs when the transition has completed. Unlike transition events, the ActiveViewChanged event requires a simpler, parameterless handler—EventHandler.

### Finalizing the Wizard

All wizards have some code to execute to finish the task. If you use the ASP.NET Wizard control, you place this code in the FinishButtonClick event handler. Figure 9-11 shows the final step of a wizard that completed successfully.

```
void OnFinish(object sender, WizardNavigationEventArgs e)
{
    string finalMsg = "The operation completed successfully.";
    try
    {
        // Complete the wizard (compose and run the query)
        var command = DetermineCommandText();
        var table = ExecuteCommand(ConnString.Text, command);
        grid.DataSource = table;
        grid.DataBind();
        // OK color
        finalMsg.ForeColor = Color.Blue;
    }
    catch (Exception ex) {
        finalMsg.ForeColor = Color.Red;
        finalMsg = String.Format("The operation cannot be completed due to:<br />{0}", ex.Message);
    }
    finally {
        finalMsg.Text = finalMsg;
    }
}

string DetermineCommandText()
{
    // Generate and return command text here
}

DataTable ExecuteCommand()
{
    // Execute database query here
}
```

![](img/d5885b58b7e505fdf2c39c12f41dce6f_431_0.png)

FIGURE 9-11 Final step of a wizard that completed successfully.

If the wizard contains a Complete step, that page should be displayed after the Finish button is clicked and the final task has completed. If something goes wrong with the update, you should either cancel the transition to prevent the Complete page from even appearing or adapt the user interface of the completion page to display an appropriate error message. Which option you choose depends on the expected behavior of the implemented operation. If the wizard's operation can fail or succeed, you let the wizard complete and display an error message if something went wrong. If the wizard operation must complete successfully unless the user quits, you should not make the transition to the Complete page; instead, provide users with feedback on what went wrong and give them a chance to try again.

### Summary

Form-based programming is fundamental in Web applications because it's the only way to have users and applications interact. ASP.NET pages can have only one server-side form with a fixed action property. Subsequently, pages are reentrant and always post to themselves. The behavior of the form can't be changed because it is crucial to the behavior of ASP.NET, but a different feature—cross-page posting—comes to the rescue to let users post data from one page to another. Cross-page posting is essential when you have legacy pages to integrate in a new application that, for whatever reason, can't be adapted to a more specific ASP.NET architecture.

Input forms also bring to the table the whole theme of input validation. ASP.NET comes with a stock of native validation controls to cover the basic needs of validation. Validators let you put declarative boundaries around input controls so that any user's input is filtered and validated both on the client and server. This alone is not sufficient to certify an application as secure, but it is a quantum leap in the right direction.

Finally, in this chapter entirely devoted to getting input data into an ASP.NET server application, we covered wizards—namely, a semi-automatic way of breaking up large forms into smaller pieces served individually to the user, while keeping track of some state. Whether you use the ASP.NET Wizard control or roll your own custom solution, the awareness that splitting large forms into sequential screens gives end users a more pleasant experience is what really matters for ASP.NET developers.

## Chapter 10

### Data Binding

> > In matters of style, swim with the current; in matters of principle, stand like a rock.
> > —Thomas Jefferson

Web applications are, for the most part, just data-driven applications. For this reason, the ability to bind HTML elements such as drop-down lists or tables to structured data is a key feature for any Web development platform. Data binding is the process that retrieves data from a given source and associates it with properties on UI elements. In ASP.NET, a valid target for a data binding operation is a server control, also known as a *data-bound* control.

Data-bound server controls are not another family of controls; they're simply server controls that feature a few well-known data-related properties and feed them using a well-known set of collection objects.

In ASP.NET, there are three main categories of data-bound controls: list, iterative, and view controls. As you'll see in more detail later on, list controls repeat a fixed template for each item found in the data source. Iterative controls are more flexible and let you explicitly define the template to repeat, as well as other templates that directly influence the final layout of the control. Finally, view controls are rich user interface components that provide fixed and data-driven behavior, such as showing a table of records or a single record.

In this chapter, we'll first review the pillars of data binding in ASP.NET and then proceed to examine the various types of data-bound controls.

### Foundation of the Data Binding Model

ASP.NET data binding is built around a few properties that any data-bound control exposes. Page authors can assign collections of data to data-bound controls at any time by setting data binding properties. However, the simple assignment of values to data binding properties is not sufficient to modify the control's user interface. The actual data binding process starts when the page execution flow executes the method *DataBind* on the page or a particular control.

For a control, performing a data binding action means updating its internal state to reflect the collection of values assigned to its bindable properties. Finally, when the control renders out its markup, the markup will incorporate any bound data.

What kind of data can you pass on to a data-bound control?
