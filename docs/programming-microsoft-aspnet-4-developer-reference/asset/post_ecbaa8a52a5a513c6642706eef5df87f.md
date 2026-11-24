
## Adding Steps to Wizard

A WizardStep object represents one of the child views that the wizard can display. The WizardStep class ultimately derives from View and adds just a few public properties to it. A View object represents a control that acts as a container for a group of controls. A view is hosted within a MultiView control. To create its output, the wizard makes internal use of a MultiView control. However, the wizard is not derived from the MultiView class.

You define the views of a wizard through distinct instances of the WizardStep class, all grouped under the <WizardSteps> tag. The <WizardSteps> tag corresponds to the WizardSteps collection property exposed by the Wizard control:

```
<wizardSteps>
<asp:WizardStep>
...
</asp:WizardStep>
<asp:WizardStep>
</asp:WizardStep>
</wizardSteps>
```

Each wizard step is characterized by a title and a type. The Title property provides a brief description of the view. This information is not used unless the sidebar is enabled. If the sidebar is enabled, the title of each step is used to create a list of steps. If the sidebar is enabled but no title is provided for the various steps, the ID of the WizardStep objects is used to populate the sidebar, as shown earlier in Figure 9-8.

While defining a step, you can also set the AllowReturn property, which indicates whether the user is allowed to return to the current step from a subsequent step. The default value of the property is true.

## Types of Wizard Steps

The StepType property indicates how a particular step should be handled and rendered within a wizard. Acceptable values for the step type come from the WizardStepType enumeration, as listed in Table 9-10.

| Property | Description |
| :--- | :--- |
| Auto | The default setting, which forces the wizard to determine how each contained step should be treated. |
| Complete | The last page that the wizard displays, usually after the wizard has been completed. The navigation bar and the sidebar aren't displayed. |
| Finish | The last page used for collecting user data. It lacks the Next button, and it shows the Previous and Finish buttons. |
| Start | The first screen displayed, with no Previous button. |
| Step | All other intermediate pages, in which the Previous and Next buttons are displayed. |

When the wizard is in automatic mode—the default type Auto—it determines the type of each step based on the order in which the steps appear in the source code. For example, the first step is considered to be of type Start and the last step is marked as Finish. No Complete step is assumed. If you correctly assign step types to your wizard steps yourself, rather than use the Auto type, the order in which you declare your steps in the .aspx source is not relevant.

## Creating an Input Step

The following code shows a sample wizard step used to collect the provider name and the connection string to connect to a database and search for some data. For better graphical results, the content of the step is encapsulated in a fixed-height <div> tag. If all the steps are configured in this way, users navigating through the wizard won't experience sudden changes in the overall page size and layout:

```
<asp:WizardStep ID="wizardstep1" runat="server" title="Connect">
<div>
<table>
<tr><td>Provider:</td><td>
<asp:textbox runat="server" id="ProviderName"
text="System.Data.SqlClient" />
</td></tr>
<tr><td>Connection String:</td><td>
<asp:textbox runat="server" id="ConnString"
text="SERVER=(local);DATABASE=northwind; ..." />
</td></tr>
<tr><td height="100px"></td></tr>
</table>
</div>
</asp:WizardStep>
```

Figure 9-9 shows a preview of the step. As you could probably guess, the step is recognized as a Start step. As a result, the wizard is added only to the Next button.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_426_0.png)

FIGURE 9-9 A sample Start wizard step.

A wizard is usually created for collecting input data, so validation becomes a critical issue. You can validate the input data in two nonexclusive ways—using validators and using transition event handlers.

The first option involves placing validator controls in the wizard step. This guarantees that invalid input—empty fields or incompatible data types—is caught quickly and, optionally, already on the client:

```
<asp:RequiredFieldValidator ID="RequiredField1" runat="server"
text="*"
errormessage="Must indicate a connection string"
setfocusonerror="true"
controltovalidate="ConnString" />
```

If you need to access server-side resources to validate the input data, you're better off using transition event handlers. A transition event is an event the wizard raises when it is about to switch to another view. For example, the NextButtonClick event is raised when the user clicks the Next button to jump to the subsequent step. You can intercept this event, do any required validation, and cancel the transition if necessary. I'll return to this topic in a moment.

## Defining the Sidebar

The sidebar is a left-side panel that lists buttons to quickly and randomly reach any step of the wizard. It's a sort of quick-launch menu for the various steps that form the wizard. You control the sidebar's visibility through the Boolean DisplaySideBar attribute and define its contents through the SideBarTemplate property.

Regardless of the template, the internal layout of the sidebar is not left entirely to your imagination. In particular, the <SideBarTemplate> tag must contain a DataList control with a well-known ID—SideBarList. In addition, the <ItemTemplate> block must contain a button object with the name of SideBarButton. The button object must be any object that implements the IButtonControl interface.

> Note For better graphical results, you might want to use explicit heights and widths for all steps and the sidebar as well. Likewise, the push buttons in the navigation bar might look better if they are made the same size. You do this by setting the Width and Height properties on the NavigationButtonStyle object.

### Navigating Through the Wizard

When a button is clicked to move to another step, an event is fired to the hosting page. It's up to you to decide when and how to perform any critical validation, such as deciding whether or not conditions exist to move to the next step.

In most cases, you'll want to perform server-side validation only when the user clicks the Finish button to complete the wizard. You can be sure that whatever route the user has taken within the wizard, clicking the Finish button will complete it. Any code you bind to the FinishButtonClick event is executed only once, and only when strictly necessary.

By contrast, any code bound to the Previous or Next button executes when the user moves back or forward. The page posts back on both events.

### Filtering Page Navigation with Events

You should perform server-side validation if what the user can do next depends on the data she entered in the previous step. This means that in most cases you just need to write a NextButtonClick event handler:

```
<asp:wizard runat="server" id="QueryWizard"
    OnNextButtonClick="OnNext">
    ...
</asp:wizard>
```

If the user moves back to a previously visited page, you can usually ignore any data entered in the current step and avoid validation. Because the user is moving back, you can safely assume she is not going to use any fresh data. When a back movement is requested, you can assume that any preconditions needed to visit that previous page are verified. This happens by design if your users take a sequential route.
