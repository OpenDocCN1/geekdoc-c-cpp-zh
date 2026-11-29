
While the designer is creating a user interface, Peridot is continuously trying to guess how the various pieces are related to each other and how to generalize from the examples. Because any inferencing system will occasionally guess wrong, Peridot uses three strategies to protect against incorrect inferences. First, Peridot always asks the designer if guesses are correct by printing a message in the prompt window; second, the results of the inferences can be immediately seen and executed; and third, the inferences can be undone if they are in error.

## Example of Peridot in Action

The best way to demonstrate how easy it is to create a user interface with Peridot is to work through an example. Here, a property sheet will be created. Other examples are available in other papers [Myers 86b] [Myers 87a] [Myers 88], but it is easiest to appreciate how easy Peridot is to use by seeing a videotape [Myers 87b].

To start Peridot, the designer presses a mouse button in the Peridot logo window, and the Peridot prompt window is displayed (Figure 2-a). In this window, the designer types the name of the procedure, the names for all parameters and active values for this procedure, and an example value for each. The example procedure will be called by application programs with a single argument: a list of labels.

```
Command: Peridot
Welcome to Peridot
Please type a name for the procedure you will create [e.g.: MyMenu] PropSheet
How many arguments do you want for PropSheet? [e.g.: 1]
Now type the name of argument # 1 for PropSheet: [e.g.: Items] Items
How will you want an example value for each argument. Remember to use parentheses if you want a list
e.g.: (Replace Move Copy) and " if you want to include a space (e.g. "Single Item").
Please type an example value for Items
[e.g.: (Replace Move Copy)] Bold Italic Strikethrough Underline Superscript Subscript Inverted)
If you want any values that can change at run time (called active values) then type them next.
You will probably want at least 1 active value to hold the return value.
How many active values do you want for PropSheet? [e.g.: 1] 1
Now type the name of active value # 1 for PropSheet: [e.g.: CurrentChoice]
```

### Figure 2-b

![](img/51caaf34f55bf35295cd6b52b928f8ff_154_0.png)

Peridot then displays the menu and windows shown in Figure 2-b and allows the designer to begin drawing the picture. In Figure 2-b, the designer has created a gray rectangle to represent a “drop shadow” for a button. In 2-c, the designer has drawn a black rectangle to represent the background of the button, and Peridot has noticed that this rectangle seems to be the same size as the gray rectangle, offset by a constant 9 pixels. In the prompt area, it is asking the designer to confirm this constraint. (The “N” and “WRT” mentioned in the prompt area are blinking icons that point to objects. In Figure 2-c, the “N” is visible.) The designer types y for “yes,” and Peridot immediately adjusts the black rectangle to be exactly the same size as the gray one (Figure 2-d). If the gray rectangle’s size were now changed, the black rectangle would change size also, because a graphical constraint has been established that keeps both rectangles the same size.

### Figure 2-c

![](img/51caaf34f55bf35295cd6b52b928f8ff_155_0.png)

Next, the designer draws a white rectangle inside the black one (Figure 2-e) and Peridot correctly infers that this rectangle should be evenly nested inside the black one. In Figure 2-f, the designer has selected the first element of the parameter Items, which is the string Bold, and used that as the string to display. Peridot infers that it is centered to the right of the white rectangle. The code that is produced for this string refers to the first element of the first parameter, whatever that is, rather than to the constant string "Bold," so that any value used for the parameter will be displayed.

### Figure 2-d

- Commands
- Circle
- Edit-Picture
- Edit-Pendant
- Rectangle
- Arc
- Arc-3Point
- URL-PropSelect
- URL-ReturnSelect
- URL-ChangeProp
- ChangeFont
- ChangeFont
- Set
- Edit
- Iterate
- Iteration
- Iteration
- Accept
- ReAcceptConstraint
- ReAcceptConstraint
- ReInitialize
- Refresh
- Selection
- String
- Write->Procedure

# Items - Bold Italic Strikethrough Underline Superscript Subscript Inverted

Error Information
The black rectangle [BlackRect@82] (marked with an AI key) needs to be set
to the correct rectangle [GrayRect@802] (marked with WRT) and at
a constant offset of 9.
Apply this rule? (Yes, Almost (yes but change parameter), No, Quit): yes .................................... COMMAND COMPLETED

### Figure 2-e

- Commands
- Circle
- Edit-Picture
- Edit-Pendant
- Rectangle
- Arc
- Arc-3Point
- URL-PropSelect
- URL-ReturnSelect
- URL-ChangeProp
- ChangeFont
- ChangeFont
- Set
- Edit
- Iterate
- Iteration
- Iteration
- Accept
- ReAcceptConstraint
- ReAcceptConstraint
- ReInitialize
- Refresh
- Selection
- String
- Write->Procedure

# Items - Bold Italic Strikethrough Underline Superscript Subscript Inverted

Error Information
The white rectangle [WhiteRect@80] (marked with an AI key) needs to be set
to the correct rectangle [BlackRect@803] (marked with
WRT) with a border of ±1 all around.
Apply this rule? (Yes, Almost (yes but change parameter), No, Quit): yes .................................... COMMAND COMPLETED

### Figure 2-f

![](img/51caaf34f55bf35295cd6b52b928f8ff_157_0.png)

### Figure 2-g

![](img/51caaf34f55bf35295cd6b52b928f8ff_157_1.png)

Next, the designer selects all the objects created so far and specifies that they should be copied to a new position (Figure 2-g). Then the designer edits the second string to refer to the second element of the parameter (Figure 2-h). At this point, Peridot notices that the designer has used the first two elements of a list in the interface, and asks whether the rest of the elements of the list should be displayed in the same way, as part of an iteration over all the elements of the list. The designer confirms this, and the rest are immediately shown (Figure 2-i). In order to perform this conversion, Peridot had to determine what graphical objects should participate in the loop and how they should change in each cycle. Now the presentation aspects of the property sheet are finished.

### Figure 2-h

![](img/51caaf34f55bf35295cd6b52b928f8ff_158_0.png)

### Figure 2-i

Items = (Bold Italic Strikethrough Underline Superscript Subscript Inverted)
Selected-Props = (Italic Underline)
*Mouse*= (-99 -12 - NIL NIL NIL

- Circle
- Edit-Picture
- Rectangle
- Structure
- String
- StringProcedure
- StringReplace
- changefont
- changefont
- ChangeFont
- Edit
- Exit
- Icon
- Icon-Exception
- MOUSE-Exception
- refresh!
- refreshall
- reinitialize
- Select
- Selection
- Set-Cursor
- Write-Procedure

- Bold
- Italic
- Strikethrough
- Underline
- Superscript
- Subscript
- Inverted

The Gray rectangle (GrayRectangle) (marked with W) and
the Gray rectangle (GrayRect804Copy9846) (marked with N)
the initial value is 251 and the subsequent values will be offset by
0.
Is this correct? (Yes, Almost (Yes but change parameter), No) yes:
COMMAND COMPLETED

### Figure 2-j

Items = (Bold Italic Strikethrough Underline Superscript Subscript Inverted)
Selected-Props = (Italic Underline)
*Mouse*= (-99 -12 - NIL NIL NIL

- Circle
- Edit-Picture
- Rectangle
- Structure
- String
- StringProcedure
- StringReplace
- changefont
- changefont
- ChangeFont
- Edit
- Exit
- Icon
- Icon-Exception
- MOUSE-Exception
- refresh!
- refreshall
- reinitialize
- Select
- Selection
- Set-Cursor
- Write-Procedure

- Bold
- Italic
- Strikethrough
- Underline
- Superscript
- Subscript
- Inverted

Is this correct? (Yes, Almost (Yes but change parameter), No) yes:
COMMAND COMPLETED

The Icon CheckMark (Icon8079) (marked with an H) seems to be in the correct order to change parameter values (marked with W)
Apply this rule? (Yes, No, or Quit):
COMMAND COMPLETED
