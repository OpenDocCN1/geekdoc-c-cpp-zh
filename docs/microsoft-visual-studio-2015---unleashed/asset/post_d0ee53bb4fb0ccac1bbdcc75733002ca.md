
Yellow is used for new code that has yet to be saved. The highlighted line turns green after a save and disappears after you close and reopen the file. This feature enables you to track where you have made changes to code during your current session.

- The name of the open code file is listed as the code window's tab across the top. The asterisk indicates that the code has changed since the last time it was saved.
- IntelliSense is invoked as you type. You can use the arrow keys to quickly find the item in the list. Hovering over the item shows details for the given item (tip text to the right). You can press the Tab key to complete the item from IntelliSense. Note that the completion also occurs after you press SPACE.
- The code is highlighted in various colors. By default, keywords are navy blue, comments are green, text is black, types you create are light blue, string values are red, and so on.
- The three drop-downs at the top of the code editor enable you to navigate between projects (left-most side), between the classes in the file (middle drop-down) and methods, fields, and properties within a given class (right-side drop-down).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_98_0.png)

FIGURE 2.23 The C# code editor in action.

## The Visual Basic Code Editor

The Visual Basic code editor works much the same way as the C# editor. Figure 2.24 shows the code editor, this time with a Visual Basic file loaded. Over time, these editors have become more and more similar. The primary difference currently (outside the language syntax) is the horizontal lines used to separate methods and properties within the editor.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_99_0.png)

FIGURE 2.24 The Visual Basic code editor in action.

Of course, Visual Studio contains many more text editors. There are other language editors (C++ and F#), XML editors, XHTML editors, and more. Each has similar features to the two code editors shown here.

## Editor Customizations

You can customize nearly every aspect of the many code editors to your every whim. From our experience, it seems no two developers see their code the same way. You can use the Options dialog box (Tools, Options) to change the editor’s background color or the color and font of various text elements within the editor. You also can turn on line numbering and manage indenting (tabs) and whitespace. You can set options based on language and editor. The full list of customizations for the editors is large.

Figure 2.25 shows the Options dialog box set for Fonts and Colors. From here, you can tweak the many display items in the editor in terms of their color, font, and font size.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_100_0.png)

FIGURE 2.25 Use the Options dialog box to set Fonts and Colors of the text editors.

If you look a little closer at the Options dialog box, you come across the Text Editor node as a topmost element in the option tree. From here, you can manipulate even more settings for the text editor in general for language-specific editors. For example, you can remove the horizontal procedure separators in the Visual Basic editor or turn off the automatic reformatting of code by the editor.

One common change we see developers make is controlling how the editor automatically formats code inside the C# editor. It seems granular control of curly braces is a big deal to those who look at code all day. For instance, you might like to see all your curly braces on separate lines, or you might prefer them to start on the line that starts the given code block. Fortunately, you can control all of that from the Options dialog box. Figure 2.26 shows some of these options available for formatting C# inside the editor. Notice how the option also shows an example of how the editor formats the code.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_101_0.png)

FIGURE 2.26 Use the Options dialog to control how code is formatted by the editor.

## The Visual Designers

Visual Designers are the canvases that you work on using the mouse to create items such as forms via drag, drop, move, resize, and the like. Visual Studio 2015 ships with many such visual designers. Together, they enable you to build the items that make up your application. Items include Windows forms, web forms, class diagrams, XML schemas, and more.

All the visual designers work in a similar way. First, they take center stage within the IDE as tabbed windows surrounded by various menus, toolbars, and panes. Second, you use the Toolbox (discussed in a moment) as a palette from which you place items (such as controls) onto the given designer. You then configure each item's many properties using the Properties window.

Figure 2.27 shows the WPF Form Designer in action (the middle, highlighted tab). Note that the Toolbox is on the left and the Properties window is on the bottom right. We cover the majority of the visual designers in depth in the coming chapters. You can also get a better overview from Chapter 6, “Introducing the Editors and Designers.”

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_102_0.png)

FIGURE 2.27 An example of a designer (WPF) inside the IDE.

### The Toolbox

The Visual Studio 2015 Toolbox provides access to the many controls when you're building web and Windows forms. It also provides access to nearly anything that can be dragged onto one of the numerous designers used for creating forms, XML schemas, class diagrams, and more. As an example, if you are building a web form, the Toolbox provides the many controls, grouped for easier access, that can be added to the form. Furthermore, if you are working with a text editor, the Toolbox enables you to save clips of text for quick access.

Figure 2.28 shows the Toolbox in a standard configuration (undocked from the IDE) for building a web form. The many controls inside this Toolbox and those inside other Toolbox dialogs are covered throughout the rest of the book in their respective chapters.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_103_0.png)

FIGURE 2.28 The Visual Studio Toolbox used to add controls to a form (in this case, a web form).

### Tip

You can customize the Toolbox to your liking. For example, you can add your own groups (called tabs). You can also configure the Toolbox to show more icons on the screen at a time. As you familiarize yourself with the various standard controls, you can turn off their text descriptions and simply show them as icons. To do so, right-click the control group (tab) and uncheck List View.

## The Properties Window

The many tools, controls, and rich designers that free us from repetitive code also require our attention in the form of maintenance. This work is typically done through the manipulation of the hundreds of properties that work in concert to define our application. This is where the Properties window comes into play. It enables us to control the size, appearance, and behavior of our controls. Furthermore, the Properties window groups common properties into sets for easier access. Finally, the Properties window gives us access to connecting the events for a given control to the code inside our application. Figure 2.29 shows the Properties window (undocked from the IDE) for a web form button control. Note that the window can group similar properties into sections via banded categories, such as Appearance. You can also list properties in alphabetic order by clicking the AZ icon on the Properties window toolbar. Another item worth noting is the lightning bolt icon on the toolbar. This gives you access to the events for the given control. From the list of events, you can select an event and wire it to code in your project (or double-click it to generate an event handler).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_104_0.png)

FIGURE 2.29 A save button inside the Properties window.

## Managing the Many Windows of the IDE

To round out our whirlwind tour, we thought it important to provide you with guidance on customizing and managing the plethora of windows available within the IDE (lest they leave you with a postage-stamp-size window in which to write your code). To manage these windows, you really need to know only two skills: pinning and docking. In addition, Visual Studio 2015 brings you custom window layouts for saving and applying different layouts.

### Pinning

Pinning refers to the process of making a window stick in the open position. It is called pinning in reference to the visual cue you use to perform the act: a pushpin. Pinning is a key concept because you sometimes want full-screen real estate for writing code or designing a form. In this case, you should unpin (auto hide) the various extraneous windows in your IDE. Figure 2.30 shows the mouse cursor over the pin of the Solution Explorer window. Note that this window is currently pinned open. You would push this pin to unpin the window.
