
## Class Review

After completing this class, you should understand:

- How to detect and use mouse events
- How to add persistence to graphics objects without a Paint event
- How to draw lines, polygons and filled polygons
- How to draw curves, closed curves and filled closed curves
- How to use hatch, gradient and texture brushes
- How to add text to a graphics object
- How to do animation using DrawImage
- How to work with scrolling backgrounds
- The basics of sprite animation
- How to use keyboard events and detect collision of two rectangular regions
- How to play sound files

## Practice Problems 9

- Problem 9-1. Blackboard Problem. Modify the **Blackboard** application (Example 9-2) to allow adjustable line width while drawing. Also, allow saving and opening of drawing files.
- Problem 9-2. Rubber Band Problem. Build an application where the user draws a ‘rubber band’ rectangle on the form. Let a left-click start drawing (defining upper left corner). Then move the mouse until the rectangle is as desired and release the mouse button. When the ‘rubber band’ is complete, draw an ellipse in the defined region.
- Problem 9-3. Shape Guessing Game. Build a game where the user is presented with three different shapes. Give the user one shape name and have them identify the matching shape.
- Problem 9-4. Plot Labels Problem. In Problem 8-4, we built an application that plotted the win streak for the Seattle Mariners 1995 season. Use the DrawString method to add any labeling information desired.
- Problem 9-5. Bouncing Balls Problem. Build an application with two bouncing balls. When they collide make them disappear with some kind of sound. Add any other effects you might like.
- Problem 9-6. Moon Problem. In the LearnVCS\VCS Code\Class 9\Problem 9-6 folder is a bitmap file named THEMOON.BMP. It is a large (450 pixels high, 640 pixels wide) lunar landscape. Build an application that lets you traverse this landscape in a small viewing window. Use cursor control keys to move horizontally and vertically.
- Problem 9-7. Sound Files Problem. Build an application that lets you look through your computer directories for sound files (.wav extension). When you select a file, play it using the **SoundPlayer** object. The image viewer (Example 5-4) built in Class 5 is a good starting point.

## Exercise 9

### The Original Video Game - Pong!

In the early 1970's, Nolan Bushnell began the video game revolution with Atari's Pong game -- a very simple Ping-Pong kind of game. Try to replicate this game using Visual C#. In the game, a ball bounces from one end of a court to another, bouncing off sidewalls. Players try to deflect the ball at each end using a controllable paddle. Use sounds where appropriate.

## 10. Other Windows Application Topics

### Review and Preview

In this class, we conclude our discussion of general Visual C# Windows applications. We look at some other controls, how to add and use controls at run-time, how to print from an application, how to use the Windows API (Application Programming Interface) and how to add help systems to our applications. In the final chapter (Chapter 11), we look at how to use Visual C# for database management and an exciting new feature of Visual C# – the Web form. This form lets us build applications that work on the Internet.

### Other Controls

In the past several chapters, we’ve looked at many of the controls in the Visual C# toolbox. But, there are still others. We will look at several of these other controls in this chapter. For each control, we will build a short example to demonstrate its use. With your programming skills, you should be able to expand these examples to fit your particular needs.

What if you can’t find the exact control you need for a particular task? Another skill you can develop, using the knowledge gained in this course, is the ability to build and deploy your own Visual C# controls. You can modify an existing control (seen in Chapter 3), build a control made up of several existing controls or create an entirely new control. Building your own controls is beyond the scope of this course. There are several excellent texts and websites that address this topic.

### LinkLabel Control

#### In Toolbox:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1057_0.png)

#### On Form (Default Properties):

![](img/da3db8c23c9184c7b36b2733f0aad18a_1057_1.png)

A LinkLabel control is like the Label control we've used many times before, with one important additional feature. The LinkLabel control allows you to put web style URL (Universal Resource Locator; a web page address) links in a Visual C# application. This lets your user visit relevant web sites from within an application.

#### LinkLabel Properties:

| Name | Description |
| :--- | :--- |
| Name | Gets or sets the name of the link label (three letter prefix for label name is lkl). |
| ActiveLinkColor | Gets or sets the color used to display an active link. |
| AutoSize | Gets or sets a value indicating whether the link label is automatically resized to display its entire contents. |
| BackColor | Gets or sets the link label background color. |
| BorderStyle | Gets or sets the border style for the link label. |
| DisabledLinkColor | Gets or sets the color used when displaying a disabled link. |
| Font | Gets or sets font name, style, size. |
| ForeColor | Gets or sets color of text or graphics. |
| LinkArea | Gets or sets the range in the text to treat as a link. |
| LinkBehavior | Gets or sets a value that represents the behavior of a link. |
| LinkColor | Gets or sets the color used when displaying a normal link. |
| LinkVisited | Gets or sets a value indicating whether a link should be displayed as though it were visited. |
| Text | Gets or sets string displayed on link label. |
| TextAlign | Gets or sets the alignment of text in the link label. |
| VisitedLinkColor | Gets or sets the color used when displaying a link that has been previously visited. |

#### LinkLabel Methods:

| Refresh | Forces an update of the link label control contents. |

#### LinkLabel Events:

| LinkClicked | Occurs when a link is clicked within the control (default event). |

Once a link is clicked in the link label control, we need to know how to display the specified web page. Knowing a URL (the Text property of the link label control), the web page is displayed using the Process.Start method in the Visual C# System.Diagnostics namespace. In code, this line would be for a control named lklExample: System.Diagnostics.Process.Start(lklExample.Text);

Typical use of LinkLabel control:

- Set the Name and Text property (the URL for the web page).
- You may also want to change the Font and various link colors.
- Write code in the link label's LinkClicked event. This code should access the web page (using Process.Start) and set the LinkVisited property to True.

## Example 10-1

### Link Label Control

1. Start a new project. In this project, you’ll use the link label control to visit some web site (we’ve selected ours; you can use any one you want). This is a popular feature of many commercial applications. Place a link label control on the form.

2. Set the properties of the form and each object.

   - Form1:
     - Name frmLinkLabel
     - FormBorderStyle FixedSingle
     - StartPosition CenterScreen
     - Text Link Label Example

   - linkLabel1:
     - Name lklURL
     - Text Visit Our Web Site!
     - Font Size 14

Your finished form should look like this:

![](img/da3db8c23c9184c7b36b2733f0aad18a_1061_0.png)

4. Use the following code in the lklURL LinkClicked event.

```csharp
private void lklURL_LinkClicked(object sender, LinkLabelLinkClickedEventArgs e) {
   // Call the Process.Start method to open the default browser with a URL:
   lklURL.LinkVisited = true;
   System.Diagnostics.Process.Start("http://www.kidwaresoftware.com");
}
```

5. Save your project (saved in Example 10-1 folder in the LearnVCS/VCS Code\Class 10 folder). Run the application. Click the link. What happens next depends on the state of your computer. Here’s the
