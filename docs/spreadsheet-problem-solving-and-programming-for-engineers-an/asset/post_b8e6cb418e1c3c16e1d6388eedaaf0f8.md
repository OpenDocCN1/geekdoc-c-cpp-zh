
### TABLE 12.2 Button Result Codes and Numerical Equivalents

| Code | Number |
| :--- | :--- |
| vbOk | 1 |
| vbCancel | 2 |
| vbAbort | 3 |
| vbRetry | 4 |
| vbIgnore | 5 |
| vbYes | 6 |
| vbNo | 7 |

Certain button codes can be combined by addition, and the combination is unambiguous. For example,

```
vbYesNo + vbExclamation = 4 + 48 = 52
```

To check if this is possible, we use binary numbers for eight-bit bytes:

```
00000100₂ + 00110000₂ = 00110100₂
```

Since the bits superimpose without interference,³ there is no ambiguity in the meaning.

The MsgBox function returns a code result that corresponds to the button clicked by the user. Table 12.2 defines the response code and related numerical value. Figure 12.8 shows a VBA macro that illustrates how button codes and result codes can be used. A simple InputBox function is used to obtain a button code from the user, and then that code is used in a MsgBox function to display the box with the corresponding buttons. The MsgBox function returns a code that is assigned to the Ans variable. The Ans value is then displayed in a second message box. The example illustrates the use of the Yes and No buttons and shows the result value when the user clicks the Yes button.

```
Option Explicit
Sub MessageBoxExample()
Dim buttonCode As Integer, Ans As Integer
buttonCode = InputBox("Enter a button code : ")
MsgBox "Button Test", buttonCode
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_377_0.png)

### FIGURE 12.8 VBA macro to illustrate button codes and result codes.

```
Option Explicit
Sub MessageBoxExample2()
    Dim Ans As VbMsgBoxResult
    Ans = MsgBox("Continue?", vbYesNo)
    Select Case Ans
    Case vbYes
        MsgBox "here for a yes button click"
    Case vbNo
        MsgBox "You clicked No"
    Case vbCancel
        MsgBox "You clicked No"
    End Select
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_378_0.png)

### FIGURE 12.9 Use of Msgbox buttons to direct a Select Case structure.

A more practical structure for use of Msgbox buttons is shown in Figure 12.9. Here, the selection of the Yes or No button is used to direct the code in a Select Case structure. You will notice that it is not necessary to use numerical codes for buttons and button results. In fact, the use of code names like vbYes makes the VBA Sub easier to understand.

There are three formatting features of message boxes that we find useful. The first is to change the box title to something more relevant than Microsoft Excel. This can be done by adding the title argument after the button code argument. If only the default button code, OK, is used, that specification can be left blank the MsgBox command. This is shown in Figure 12.10. Notice the pair of adjacent commas in the MsgBox command. This corresponds to the blank for the button code, which causes the default OK button to be displayed.

We have seen before the use of the vbCrLf keyword to cause a new line for MsgBox text. Figure 12.11 illustrates this using the & symbol to concatenate the elements of the text. Note here that the continuation of the MsgBox command with the underscore character ( _ ) to a second line has nothing to do with the two-line format in the message box. This is created by interposing the vbCrLf code between the two text strings.

Another useful feature of the MsgBox is controlling the display of real numbers. This is accomplished with the FormatNumber function. We have seen an example of it earlier in the text. Figure 12.12 illustrates it again. In this case, we use the InputBox function to get a number and specify the number of decimal digits for display. Then, the FormatNumber function is used in the MsgBox command. Note by this example that the display is rounded to the actual number.

```
Option Explicit
Sub MessageBoxWithTitle()
    MsgBox "see custom title above", , "Custom Title"
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_378_1.png)

### FIGURE 12.10 Establishing a custom title for the message box.

```
Option Explicit
Sub MessageBoxNewLine()
    MsgBox "This is the first line. " & vbCrLf _
    & "and this is the second line."
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_379_0.png)

### FIGURE 12.11 Use of the vbCrLf code to create new lines in MsgBox box.

```
Option Explicit
Sub FormatNumberExample()
    Dim x As Double, x2 As Integer
    x = InputBox("Enter a number: ")
    x2 = InputBox("Enter number of decimal places: ")
    MsgBox FormatNumber(x, x2)
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_379_1.png)

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_379_2.png)

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_379_3.png)

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_379_4.png)

### FIGURE 12.12 Use of the FormatNumber function to control the display of decimal digits.

For many user interfaces developed with VBA we choose userforms over message boxes; however, message boxes can be used to advantage in various situations. One of these is corrective messages for erroneous user input as will be illustrated later in this chapter when we develop userforms.

## 12.3 INPUT BOXES

As we have already seen, input boxes are a very convenient interface element for user input. They can be programmed quickly without much design or complexity. The simplest implementation is the InputBox Function, and there is a more sophisticated alternative, the InputBox method.

Input boxes are designed to allow a single entry. The result returned by the input box is a text string. If that string represents a number to be used later in a calculation, it will have to be converted into a numerical type. That typically occurs via assignment of the input box result to a variable of a specific type, like Double, or a Variant variable that can adapt to subsequent calculations.

We use the InputBox function commonly. Its simplified syntax is

```
InputBox(prompt, title, default value)
```

We have not seen the latter two arguments before. They are optional. The title is, as was the case for the message box, used to customize the window title to something relevant rather than the standard: “Microsoft Excel.” The default value argument can be useful. It is the value that appears in the “Input” field when the box appears. In case the user just clicks OK or presses Enter, this is the value that will be returned.

The syntax for the complete InputBox function is

```
InputBox(prompt, title, default, xpos, ypos, helpfile, context)
```

Again, all but the first argument is optional. The xpos, ypos arguments allow the positioning of the InputBox on the monitor screen. These arguments are dependent on the resolution of the computer monitor, and therefore it is not possible to make them adapt to different screen sizes without more information available. The helpfile and context are similar to those arguments in the MsgBox command, and we rarely use them. We note that there is no control over the size and shape of both message and input boxes. Simplicity brings its limitations.

Figure 12.13 shows an example Sub with InputBox and MsgBox commands. The InputBox, titled Item Count, appears in the upper left of the display screen (in this case, for 1920 × 1080 screen resolution) and appears with the default value of 1 displayed. Here, the user changes the default value to 10 and clicks OK. The message box simply displays the value entered in the InputBox. Although the x value has adapted type Variant/String, if it were to be used in a numerical calculation, the Variant type would adapt it to the required numeric type.

```
Option Explicit
Sub InputBoxExample()
Dim i, x
x = InputBox("How many items? ", "Item count", 1, 500, 500)
MsgBox x
y = Sqr(x)
End Sub
```

![](img/b30cee89e6bb5e1b38816376a8ca7aa5_380_0.png)

### FIGURE 12.13 InputBox example with title, default value, and positioning.

| Type Code | Description |
| :--- | :--- |
| 0 | formula |
| 1 | number |
| 2 | string |
| 4 | logical |
| 8 | cell reference |
| 16 | error value |
| 64 | array of values |

The InputBox method is different and represents an alternative to the corresponding function. The syntax is

```
objectname.InputBox(prompt, title, default, xpos, ypos, helpfile, context, type)
```

The additional argument is type. The type of input required is specified, and Table 12.3 shows the type codes and their description.
The codes in the table can be combined to allow for inputs of multiple types, e.g., code 3 allows a number or a string.

Figure 12.14 shows a Sub using the InputBox method. This example is a little more involved than previous ones. First, the result of the InputBox method is defined as a Range type. Then, the DefaultRange string variable is set equal to the Address property of the Selection on the spreadsheet. An addition to this Sub is the On Error event handler that jumps to the empty Canceled: statement if any error occurs and exits the Sub.

The main statement of the Sub is the Set UserRange with the InputBox method. You note that, since the Range type is an object, the Set keyword must be used in an assignment. An additional feature is the use of keywords for the arguments with the := assignment operator. Using this style, arguments may be entered in any order or left out. The type argument is 8, specifying a cell reference, per Table 12.3.

Once the UserRange variable is set, it is used with the ClearContents and select methods to take action on the spreadsheet. The figure shows the results of executing the Sub on a sub-range of a block of random numbers on the spreadsheet.
