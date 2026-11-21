![](bbox=[0.225, 0.07, 0.775, 0.37])

# FIGURE 20.31 Designing a user control.

# Embedding the User Control

Now that you have a completed design for your user control, the only remaining step is to embed the control into your primary form. If you compile the project, Visual Studio automatically recognizes the user control class and includes an entry for the control in the Toolbox. From there, you are just a drag and drop away from implementing the OrderDisplay control.

# Creating a Custom Control

Custom controls represent the ultimate in extensibility because they are built from scratch. As a result, they are relatively hard to develop because they require you to worry not only about functionality but also about every single aspect of the control’s visual appearance. Because the physical user interface of the custom control needs to be drawn 100% by custom code, a steep learning curve is associated with authoring a custom control.

Because much of the work that goes into creating a custom control is at the code level, we won’t try to tackle this subject with any useful degree of detail in this book. You should note, however, that the process starts the same way as with other control options: Visual Studio has a custom control project item template; adding this to your project gives you a baseline of code to start with. From there, it’s up to you.