
![](img/505bcd46a30c0c14db2ecd47c17ee6c5_105_0.png)

## FIGURE 2.30 Pinning and unpinning windows in the IDE.

An unpinned window slides the window closed but keeps it accessible to you (versus closing it altogether). When a window is unpinned, a vertical tab represents the window. The Toolbox and Properties tabs on the far left and right of Figure 2.30 are examples. Clicking on this tab results in the window unfolding for your use. After you use it, however, it goes back to its hiding spot.

## Docking

Docking is the process of connecting windows to various sticky spots within the IDE. Typically, this means docking to the left, top, right, or bottom of the IDE. For example, the Toolbox is, by default, docked to the left side of the IDE. You might prefer to put it at the bottom of the screen, docked below the active designer. You might also want to dock the Solution Explorer to the top of the screen and then unpin it for quick access. You can see an example of this docking approach in Figure 2.31.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_106_0.png)

## FIGURE 2.31 Horizontally docking windows in the IDE.

You can also dock windows to one another. For example, you might want to dock the Properties window below the Solution Explorer. Or you might want the Properties window to be a tab within the same window to which the Solution Explorer is docked. Figure 2.32 shows an example of the Properties window being docked to the bottom of the Solution Explorer window.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_106_1.png)

## FIGURE 2.32 Docking one window to another in the IDE.

To help with docking, Visual Studio 2015 has provided visual cues and helpers. First, click and hold the title bar with the mouse, and then drag the window to where you want to dock it. Visual Studio displays some docking icons.

Four icons are at the edge of the IDE, one each at the left, top, right, and bottom. These icons are used for docking the window at the given edge of the IDE. Using these icons results in the window being docked across the full length (or width) of the IDE. Figure 2.32 shows each of these icons as the Properties window is being docked.

There is also an icon that shows over the top of a window to which you might want to dock. This icon is used for docking the selected window relative to another window in the IDE. For example, you might want to dock the Properties window under the Solution Explorer window (as shown in Figure 2.32). You do so with the bottom icon inside this icon group.

Of course, you can also undock items. This is simply the process of floating windows off by themselves (outside, or on top of, the IDE). To do so, you simply grab (click with the mouse) a window by the title bar and move it off to the side of the IDE or just don't choose a docking icon.

Finally, when working with a window, you can right-click the title bar and tell Visual Studio how the window should behave. Figure 2.33 shows the available options. The down-arrow icon on the window title bar provides access to the same features. The Float option indicates that the window floats wherever you put it, on top of the IDE. This can be useful if you find yourself moving windows about or need to use multiple monitors. You turn off this option by choosing Dock. You can also use the Dock as Tabbed Document option to add a window to the center of your IDE (just like the default positioning of a designer or code editor).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_107_0.png)

## FIGURE 2.33 The float and docking options of a window in the IDE.

## Custom Window Layouts

Visual Studio 2015 provides support for saving your custom window layouts. This allows you to tweak your IDE for different functions such as C# coding versus XAML layout activities. You can then save your window layout with a name and apply it when the time is right.

As an example, suppose you configure the IDE to look similar to that shown in Figure 2.34. This layout is optimized for focusing on code and code files. The Toolbox and properties windows are unpinned.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_108_0.png)

## FIGURE 2.34 You can create a custom window layout and save it.

You can save this layout from the Window menu. You select Save Window Layout. You are then presented with a simple dialog to give the window layout a name.

When you easily apply your saved window layout (or you end up making changes to the IDE), you can easily apply your saved window layout. To do so, you select the Window menus and choose Apply Window Layout. Figure 2.35 shows an example. Notice the window layout behind the menu has changed. Clicking Apply Window Layout resets to the saved layout. Also, notice that your window layouts are automatically given keyboard shortcuts (Ctrl+Alt+1). This makes switching between layouts even easier.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_109_0.png)

## FIGURE 2.35 You can apply a custom window layout to your IDE.

Finally, Visual Studio also allows you to manage your saved windows. You do so from the Windows menu, Manage Window Layouts. Figure 2.36 shows an example. Here you can rename a layout, delete it, or move it up and down in the sequence (and thus change the keyboard shortcut associated with the layout).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_109_1.png)

## FIGURE 2.36 Manage custom window layouts.

## Navigating IDE Windows

You can navigate open windows in the IDE without touching a mouse. This keeps your fingers on the keyboard and can lead to greater productivity. Visual Studio 2015 provides a couple of options here. The first is a simple window-switching hotkey. Suppose you have a number of code windows open in the IDE. To navigate forward (left to right) through them, you can use the key combination Ctrl+- (minus sign). This is for the standard development settings in the IDE; your settings might differ. To go backward (right to left), you use Ctrl+Shift+- (minus sign). This provides faster window switching without requiring that you scroll with the mouse or search through your solution.

You can get similar results using a visual aid called the IDE Navigator. This tool is similar to the Alt+Tab feature of Windows that allows for fast application switching. To access it, you use Ctrl+Tab (and Ctrl+Shift+Tab). You use this key combination to open the dialog box and navigate open code windows and active tool windows. Figure 2.37 shows the result. Notice that active files are cycled through on the right. You can jump between the active tools and active file lists using the right- and left-arrow keys.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_110_0.png)

## FIGURE 2.37 Use the IDE Navigator to jump between the many open windows in your IDE.

## Note

To change the keyboard combinations assigned to the IDE navigator, select the menu option Tools, Options. Under the Environment node, select Keyboard. Here you can set keyboard shortcut keys. The settings to change are as follows: Window.NextDocumentWindowNav and Window.PreviousDocumentWindowNav.

## Touch Support

Visual Studio 2015 introduces touch support to the code editor. Developers with touch monitors, touch laptops, or coding on a Surface will find this useful. You likely will still type with your keyboard. However, you can use basic gestures in the code editor to simplify a few key tasks including these:

- Scroll via tapping and dragging on the code editor
- Zoom and shrink via the pinch and expand gesture
- Select a line of text by tapping in the margin of the editor
- Select a single “word” of code by double-tapping the word
- Press and hold your finger on the editor to open the context (right-click) menu

## Customize Your IDE Font

You can change the font that your IDE uses for menus and related items. To do so, you open the Options dialog from the Tools menu. You first select the Environment node and the Fonts and Colors subnode. At the top of the options for fonts and colors is a drop-down for selecting where you wish to modify the Fonts and Colors (for example, the Text Editor, Output Window, All Text Tool Windows, and more). You can also use this drop down to set the font for the entire IDE to the selection of your choice. Figure 2.38 shows selecting this option (Environment Font) and changing the font from Automatic to Arial Narrow.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_111_0.png)

## FIGURE 2.38 Changing the font for your IDE.

Figure 2.39 shows the results. Notice the menu items and Solution Explorer are now using the new font choice. Other items such as the Toolbox, Server Explorer, and dialogs (like New Project) will pick up this same setting. If you do not like your change, you can always change it back the same way by selecting Automatic as your font choice.
