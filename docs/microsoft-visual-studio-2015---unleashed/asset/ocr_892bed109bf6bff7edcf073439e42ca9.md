to search on orders and edit data.

# Preliminary Design

A few basic components have been established as de facto standards for a Windows form: menus, toolbars, and status bars are all standard fare and can certainly be leveraged within this fictional order application.

Beyond those staples, you know that you need to list orders on the screen and provide for a region that shows order details. By borrowing liberally from an existing layout theme à la Microsoft Outlook, you might arrive at a tentative form layout plan like the one shown in Figure 20.1.

![](bbox=[0.12, 0.26, 0.87, 0.63])

FIGURE 20.1 An initial layout plan.

It is important to pay some attention to the concept of resizing. How do the form's constituent controls respond relative to one another when a user resizes the form? What if a control element is resized because of a language change or a change in the underlying data? By fleshing out some of the resizing design intent now, you can save a mountain of work later. The prototype sketch in Figure 20.1 includes some simple text to remind you how to accommodate the different form regions during resizing.

# Creating a Form

Although there are many different ways of approaching form design, the starting point for all of them within Visual Studio is the Windows Forms Application project template. From the New Project dialog box, select this template, give the project an appropriate name, and click OK (see Figure 20.2).