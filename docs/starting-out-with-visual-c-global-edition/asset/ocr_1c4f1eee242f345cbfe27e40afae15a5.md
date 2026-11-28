# Figure 2-50 BorderStyle examples

![](bbox=[0.285, 0.11, 0.85, 0.265])

# Figure 2-51 BorderStyle selections

![](bbox=[0.435, 0.31, 0.69, 0.54])

# The AutoSize Property

Label controls have an AutoSize property that controls the way they can be resized. The AutoSize property is a Boolean property, which means that it can be set to one of two possible values: True or False. By default, a Label control's AutoSize property is set to True, which means that the control automatically resizes itself to accommodate the size of the text it displays. For example, look at the three Label controls in Figure 2-52. Each of the controls displays different amounts of text at different font sizes. Because each control's BorderStyle property is set to FixedSingle, you can see that each control is just large enough to accommodate its text.

# Figure 2-52 Label controls with AutoSize set to True

![](bbox=[0.425, 0.74, 0.7, 0.86])

When a Label control's AutoSize property is set to True, you cannot manually change the size of the control by clicking and dragging its bounding box. If you want to manually change the size of a Label control, you have to set its AutoSize property to False. When AutoSize is set to False, sizing handles will appear around the control, allowing you to