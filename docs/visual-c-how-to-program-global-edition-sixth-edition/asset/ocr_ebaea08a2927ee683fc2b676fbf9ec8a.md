| Class Control properties and methods | Description |
| :--- | :--- |
| **Common Properties** | |
| BackColor | The control's background color. |
| BackgroundImage | The control's background image. |
| Enabled | Specifies whether the control is _enabled_ (i.e., if the user can interact with it). Typically, portions of a _disabled_ control appear "grayed out" as a visual indication to the user that the control is disabled. |
| Focused | Indicates whether the control _has the focus_ (only available at runtime). |
| Font | The Font used to display the control's text. |
| ForeColor | The control's foreground color. This usually determines the color of the text in the Text property. |
| TabIndex | The _tab order_ of the control. When the Tab key is pressed, the focus transfers between controls based on the tab order. You can set this order. |
| TabStop | If true, then a user can give focus to this control via the Tab key. |
| Text | The text associated with the control. The location and appearance of the text vary depending on the type of control. |
| Visible | Indicates whether the control is visible. |
| **Common Methods** | |
| Hide | Hides the control (sets the Visible property to false). |
| Select | _Acquires the focus_. |
| Show | Shows the control (sets the Visible property to true). |

Fig. 14.11 | Class Control properties and methods.

Method Select transfers the focus to a control and makes it the **active control**. When you press the Tab key in an executing Windows Forms app, controls _receive the focus_ in the order specified by their TabIndex property. This property is set by Visual Studio based on the order in which controls are added to a Form, but you can change the tabbing order using **View > Tab Order**. TabIndex is helpful for users who enter information in many controls, such as a set of TextBoxes that represent a user's name, address and telephone number. The user can enter information, then quickly select the next control by pressing the Tab key.

Property Enabled indicates whether the user can interact with a control to generate an event. Often, if a control is disabled, it's because an operation is unavailable to the user at that time. For example, text editor apps often disable the "paste" command until the user cuts or copies some text. In most cases, a disabled control's text appears in gray (rather than black). You also can hide a control from the user without disabling it by setting the Visible property to false or by calling method Hide. In each case, the control still exists but is not visible on the Form.

# 14.4.1 Anchoring and Docking

You can use anchoring and docking to specify the layout of controls inside a **container**—such as a Form or, within a Form, a control that groups other controls (such as a Panel),