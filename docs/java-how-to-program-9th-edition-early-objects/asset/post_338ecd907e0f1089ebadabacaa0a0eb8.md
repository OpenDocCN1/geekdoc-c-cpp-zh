
```java
// convert String inputs to int values for use in a calculation
int number1 = Integer.parseInt( firstNumber );
int number2 = Integer.parseInt( secondNumber );

int sum = number1 + number2; // add numbers

// display result in a JOptionPane message dialog
JOptionPane.showMessageDialog( null, "The sum is " + sum,
   "Sum of Two Integers", JOptionPane.PLAIN_MESSAGE );
} // end method main
} // end class Addition
```

![](img/7bdfb16b216e105fe58410de9f72b932_590_0.png)

Fig. 14.2 | Addition program that uses JOptionPane for input and output. (Part 2 of 2).

## Input Dialogs

Line 3 imports class JOptionPane. Lines 10–11 declare the local String variable firstNumber and assign it the result of the call to JOptionPane static method showInputDialog. This method displays an input dialog (see the first screen capture in Fig. 14.2), using the method’s String argument (“Enter first integer”) as a prompt.

> **Look-and-Feel Observation 14.2**
> 
> The prompt in an input dialog typically uses sentence-style capitalization—a style that capitalizes only the first letter of the first word in the text unless the word is a proper noun (for example, Jones).

The user types characters in the text field, then clicks OK or presses the Enter key to submit the String to the program. Clicking OK also dismisses (hides) the dialog. [Note: If you type in the text field and nothing appears, activate the text field by clicking it with the mouse.] Unlike Scanner, which can be used to input values of several types from the user at the keyboard, an input dialog can input only Strings. This is typical of most GUI components. The user can type any characters in the input dialog’s text field. Our program assumes that the user enters a valid integer. If the user clicks Cancel, showInputDialog returns null. If the user either types a noninteger value or clicks the Cancel button in the input dialog, an exception will occur and the program will not operate correctly. Chapter 11 discussed how to handle such errors. Lines 12–13 display another input dialog that prompts the user to enter the second number. Each JOptionPane dialog that you display is a so called modal dialog—while the dialog is on the screen, the user cannot interact with the rest of the application.

> **Look-and-Feel Observation 14.3**
> Do not overuse modal dialogs, as they can reduce the usability of your applications. Use a modal dialog only when it’s necessary to prevent users from interacting with the rest of an application until they dismiss the dialog.

## Converting Strings to int Values

To perform the calculation, we convert the Strings that the user entered to int values. Recall that the Integer class’s static method parseInt converts its String argument to an int value. Lines 16–17 assign the converted values to local variables number1 and number2, and line 19 sums these values.

## Message Dialogs

Lines 22–23 use JOptionPane static method showMessageDialog to display a message dialog (the last screen of Fig. 14.2) containing the sum. The first argument helps the Java application determine where to position the dialog box. A dialog is typically displayed from a GUI application with its own window. The first argument refers to that window (known as the parent window) and causes the dialog to appear centered over the parent (as we’ll do in Section 14.9). If the first argument is null, the dialog box is displayed at the center of your screen. The second argument is the message to display—in this case, the result of concatenating the String "The sum is " and the value of sum. The third argument—"Sum of Two Integers"—is the String that should appear in the title bar at the top of the dialog. The fourth argument—JOptionPane.PLAIN_MESSAGE—is the type of message dialog to display. A PLAIN_MESSAGE dialog does not display an icon to the left of the message. Class JOptionPane provides several overloaded versions of methods showInputDialog and showMessageDialog, as well as methods that display other dialog types. For complete information on class JOptionPane, visit download.oracle.com/javase/6/docs/api/javax/swing/JOptionPane.html.

> **Look-and-Feel Observation 14.4**
> The title bar of a window typically uses book-title capitalization—a style that capitalizes the first letter of each significant word in the text and does not end with any punctuation (for example, Capitalization in a Book Title).

## JOptionPane Message Dialog Constants

The constants that represent the message dialog types are shown in Fig. 14.3. All message dialog types except PLAIN_MESSAGE display an icon to the left of the message. These icons provide a visual indication of the message’s importance to the user. A QUESTION_MESSAGE icon is the default icon for an input dialog box (see Fig. 14.2).

| Message dialog type | Icon | Description |
| :--- | :--- | :--- |
| ERROR_MESSAGE | [Red circle with exclamation mark] | Indicates an error. |
| INFORMATION_MESSAGE | [Blue circle with 'i'] | Indicates an informational message. |
| WARNING_MESSAGE | [Yellow triangle with exclamation mark] | Warns of a potential problem. |
| QUESTION_MESSAGE | [Blue circle with question mark] | Poses a question. This dialog normally requires a response, such as clicking a Yes or a No button. |
| PLAIN_MESSAGE | no icon | A dialog that contains a message, but no icon. |

Fig. 14.3 | JOptionPane static constants for message dialogs.

## 14.4 Overview of Swing Components

Though it's possible to perform input and output using the JOptionPane dialogs, most GUI applications require more elaborate user interfaces. The remainder of this chapter discusses many GUI components that enable application developers to create robust GUIs. Figure 14.4 lists several basic Swing GUI components that we discuss.

| Component | Description |
| :--- | :--- |
| JLabel | Displays uneditable text and/or icons. |
| JTextField | Typically receives input from the user. |
| JButton | Triggers an event when clicked with the mouse. |
| JCheckBox | Specifies an option that can be selected or not selected. |
| JComboBox | A drop-down list of items from which the user can make a selection. |
| JList | A list of items from which the user can make a selection by clicking on any one of them. Multiple elements can be selected. |
| JPanel | An area in which components can be placed and organized. |

Fig. 14.4 | Some basic GUI components.

## Swing vs. AWT

There are actually two sets of Java GUI components. In Java's early days, GUIs were built with components from the Abstract Window Toolkit (AWT) package java.awt. These look like the native GUI components of the platform on which a Java program executes. For example, a Button object displayed in a Java program running on Microsoft Windows looks like those in other Windows applications. On Apple Mac OS X, the Button looks like those in other Mac applications. Sometimes, even the manner in which a user can interact with an AWT component differs between platforms. The component's appearance and the way in which the user interacts with it are known as its look-and-feel.

## Look-and-Feel Observation 14.5

Swing GUI components allow you to specify a uniform look-and-feel for your application across all platforms or to use each platform’s custom look-and-feel. An application can even change the look-and-feel during execution to enable users to choose their own preferred look-and-feel.

## Lightweight vs. Heavyweight GUI Components

Most Swing components are **lightweight components**—they’re written, manipulated and displayed completely in Java. AWT components are **heavyweight components**, because they rely on the local platform’s **windowing system** to determine their functionality and their look-and-feel. Several Swing components are heavyweight components.

## Superclasses of Swing's Lightweight GUI Components

The UML class diagram of Fig. 14.5 shows an inheritance hierarchy of classes from which lightweight Swing components inherit their common attributes and behaviors.

![](img/7bdfb16b216e105fe58410de9f72b932_593_0.png)

**Fig. 14.5** | Common superclasses of the lightweight Swing components.

Class **Component** (package java.awt) is a superclass that declares the common features of GUI components in packages java.awt and javax.swing. Any object that *is a Container* (package java.awt) can be used to organize Components by attaching the Components to the Container. Containers can be placed in other Containers to organize a GUI.

Class **JComponent** (package javax.swing) is a subclass of Container. JComponent is the superclass of all lightweight Swing components and declares their common attributes and behaviors. Because JComponent is a subclass of Container, all lightweight Swing components are also Containers. Some common features supported by JComponent include:

- A pluggable look-and-feel for customizing the appearance of components (e.g., for use on particular platforms). You’ll see an example of this in Section 25.6.
- Shortcut keys (called **mnemonics**) for direct access to GUI components through the keyboard. You’ll see an example of this in Section 25.4.
- Brief descriptions of a GUI component’s purpose (called **tool tips**) that are displayed when the mouse cursor is positioned over the component for a short time. You’ll see an example of this in the next section.
- Support for accessibility, such as braille screen readers for the visually impaired.
- Support for user-interface localization—that is, customizing the user interface to display in different languages and use local cultural conventions.
