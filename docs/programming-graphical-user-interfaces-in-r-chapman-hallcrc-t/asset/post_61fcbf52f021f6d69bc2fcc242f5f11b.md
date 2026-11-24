
- A group of checkboxes . . . . . . . . . . . . . . . . . . . . . . 63
- A combo box . . . . . . . . . . . . . . . . . . . . . . . . . . 64
- A slider control . . . . . . . . . . . . . . . . . . . . . . . . 67
- A spin button control . . . . . . . . . . . . . . . . . . . . . 68
- Selecting from the file system . . . . . . . . . . . . . . . . . 68
- Selecting a date . . . . . . . . . . . . . . . . . . . . . . . . 68

### 4.5 Display of tabular data . . . . . . . . . . . . . . . . . . . 70
### 4.6 Display of hierarchical data . . . . . . . . . . . . . . . . 83
### 4.7 Actions, menus, and toolbars . . . . . . . . . . . . . . . . 86
- Toolbars . . . . . . . . . . . . . . . . . . . . . . . . . . . . 87
- Menu bars and pop-up menus . . . . . . . . . . . . . . . . . . . 88

## 5 gWidgets: R-specific Widgets . . . . . . . . . . . . . . . . . 91
### 5.1 A graphics device . . . . . . . . . . . . . . . . . . . . . 91
### 5.2 A data frame editor . . . . . . . . . . . . . . . . . . . . 96
### 5.3 Workspace browser . . . . . . . . . . . . . . . . . . . . . 97
### 5.4 Help browser . . . . . . . . . . . . . . . . . . . . . . . . 99
### 5.5 Command line widget . . . . . . . . . . . . . . . . . . . . 100
### 5.6 Simplifying creation of dialogs . . . . . . . . . . . . . . . 100

## II The RGtk2 Package . . . . . . . . . . . . . . . . . . . . . . 101

## 6 RGtk2: Overview . . . . . . . . . . . . . . . . . . . . . . . 103
### 6.1 Synopsis of the RGtk2 Package: RGtk2 API . . . . . . . . . . 104
### 6.2 Objects and classes . . . . . . . . . . . . . . . . . . . . 104
### 6.3 Constructors . . . . . . . . . . . . . . . . . . . . . . . . 105
### 6.4 Methods . . . . . . . . . . . . . . . . . . . . . . . . . . 108
### 6.5 Properties . . . . . . . . . . . . . . . . . . . . . . . . . 109
### 6.6 Events and signals . . . . . . . . . . . . . . . . . . . . . 110
### 6.7 Enumerated types and flags . . . . . . . . . . . . . . . . . 112
### 6.8 The event loop . . . . . . . . . . . . . . . . . . . . . . . 113
### 6.9 Importing a GUI from Glade . . . . . . . . . . . . . . . . . 114

## 7 RGtk2: Windows, Containers, and Dialogs . . . . . . . . . . . . 115
### 7.1 Top-level windows . . . . . . . . . . . . . . . . . . . . . 115
### 7.2 Layout containers . . . . . . . . . . . . . . . . . . . . . 117
- Basics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 117
- Widget size negotiation . . . . . . . . . . . . . . . . . . . . 118
- Box containers . . . . . . . . . . . . . . . . . . . . . . . . . 119
- Alignment . . . . . . . . . . . . . . . . . . . . . . . . . . . 123
### 7.3 Dialogs . . . . . . . . . . . . . . . . . . . . . . . . . . . 124
- Message dialogs . . . . . . . . . . . . . . . . . . . . . . . . 124
- Custom dialogs . . . . . . . . . . . . . . . . . . . . . . . . . 125
- File chooser . . . . . . . . . . . . . . . . . . . . 126
- Other choosers . . . . . . . . . . . . . . . . . . . 127
- Print dialog . . . . . . . . . . . . . . . . . . . . 127
### 7.4 Special-purpose containers . . . . . . . . . . . 128
- Framed containers . . . . . . . . . . . . . . . . . . 128
- Expandable containers . . . . . . . . . . . . . . . . 128
- Notebooks . . . . . . . . . . . . . . . . . . . . . . 128
- Scrollable windows . . . . . . . . . . . . . . . . . . 131
- Divided containers . . . . . . . . . . . . . . . . . . 132
- Tabular layout . . . . . . . . . . . . . . . . . . . . 133

## 8 RGtk2: Basic Components . . . . . . . . . . . . . 137
### 8.1 Buttons . . . . . . . . . . . . . . . . . . . . . 137
### 8.2 Static text and images . . . . . . . . . . . . . 140
- Labels . . . . . . . . . . . . . . . . . . . . . . . . 140
- Images . . . . . . . . . . . . . . . . . . . . . . . . 142
- Stock icons . . . . . . . . . . . . . . . . . . . . . 143
### 8.3 Input controls . . . . . . . . . . . . . . . . . . 143
- Text entry . . . . . . . . . . . . . . . . . . . . . . 143
- Check button . . . . . . . . . . . . . . . . . . . . . 145
- Radio-button groups . . . . . . . . . . . . . . . . . 146
- Combo boxes . . . . . . . . . . . . . . . . . . . . . 147
- Sliders and spin buttons . . . . . . . . . . . . . . . 149
### 8.4 Progress reporting . . . . . . . . . . . . . . . . 150
- Progress bars . . . . . . . . . . . . . . . . . . . . 150
- Spinners . . . . . . . . . . . . . . . . . . . . . . . 151
### 8.5 Wizards . . . . . . . . . . . . . . . . . . . . . 151
### 8.6 Embedding R graphics . . . . . . . . . . . . . . . 156
### 8.7 Drag-and-drop . . . . . . . . . . . . . . . . . . 162
- Initiating a drag . . . . . . . . . . . . . . . . . . . 163
- Handling drops . . . . . . . . . . . . . . . . . . . . 164

## 9 RGtk2: Widgets Using Data Models . . . . . . . . . 165
### 9.1 Displaying tabular data . . . . . . . . . . . . . 165
- Loading a data frame . . . . . . . . . . . . . . . . . 165
- Displaying data as a list or table . . . . . . . . . . 166
- Accessing GtkTreeModel . . . . . . . . . . . . . . . . 169
- Selection . . . . . . . . . . . . . . . . . . . . . . . 171
- Sorting . . . . . . . . . . . . . . . . . . . . . . . . 172
- Filtering . . . . . . . . . . . . . . . . . . . . . . . 173
- Cell renderer details . . . . . . . . . . . . . . . . . 175
### 9.2 Displaying hierarchical data . . . . . . . . . . . 188
- Loading hierarchical data . . . . . . . . . . . . . . . 188
- Displaying data as a tree . . . . . . . . . . . . . . . 189
### 9.3 Model-based combo boxes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 190
### 9.4 Text-entry widgets with completion . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 192
### 9.5 Sharing buffers between text entries . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 194
### 9.6 Text views . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 194
### 9.7 Text buffers . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 196
- Iterators . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 196
- Marks . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 198
- Tags . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 199
- Selection and the clipboard . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 200
- Inserting nontext items . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 200

## 10 RGtk2: Application Windows . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 205
### 10.1 Actions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 205
### 10.2 Menus . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 207
- Menu bars . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 207
- Pop-up menus . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 209
### 10.3 Toolbars . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 210
### 10.4 Status reporting . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 213
- Status bars . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 213
- Info bars . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 214
### 10.5 Managing a complex user interface . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 215

## 11 Extending GObject Classes . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 221

## III The qtbase Package . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 225

## 12 Qt: Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 227
### 12.1 The Qt library . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 227
### 12.2 An introductory example . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 228
### 12.3 Classes and objects . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 231
### 12.4 Methods and dispatch . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 233
### 12.5 Properties . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 234
### 12.6 Signals . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 235
### 12.7 Enumerations and flags . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 237
### 12.8 Extending Qt classes from R . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 237
- Defining a class . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 238
- Defining methods . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 238
- Defining signals and slots . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 239
- Defining properties . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 240
### 12.9 QWidget basics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 243
- Fonts . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 244
- Styles . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 245
### 12.10 Importing a GUI from QtDesigner . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 247
