![](bbox=[0.37, 0.11, 0.64, 0.32])

# Fig. 15.37 | MDI parent window and MDI child windows.

To create an MDI Form, set a Form's IsMdiContainer property to true. The Form changes appearance, as in Fig. 15.38. Next, create a child Form class to be added to the Form. To do this, right click the project in the Solution Explorer, select Project > Add Windows Form... and name the file. Edit the Form as you like. To add the child to the parent, we must create a new child Form object, set its MdiParent property to the parent Form and call the child Form's Show method. In general, to add a child Form to a parent, write

```
ChildFormClass childForm = new ChildFormClass();
childForm.MdiParent = parentForm;
childForm.Show();
```

![](bbox=[0.26, 0.57, 0.72, 0.71])

# Fig. 15.38 | SDI and MDI forms.

In most cases, the parent Form creates the child, so the parentForm reference is this. The code to create a child usually lies inside an event handler, which creates a new window in response to a user action. Menu selections (such as File, followed by a submenu option of New, followed by a submenu option of Window) are common techniques for creating new child windows.

Class Form property MdiChildren returns an array of child Form references. This is useful if the parent window wants to check the status of all its children (for example, ensuring that all are saved before the parent closes). Property ActiveMdiChild returns a reference to the active child window; it returns null if there are no active child windows. Other features of MDI windows are described in Fig. 15.39.