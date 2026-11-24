
panel for you. Choose the light gray (Mercury) crayon, which changes the rectangle next to the Background attribute in the Inspector from white to gray.

If you take a look at the middle pane, which represents the iPhone’s window, you see that it has changed to gray, as shown in Figure 21.10.

![](img/5c938370611bc26a999128688b854a97_444_0.png)

Figure 21.10 iPhone’s window changes to gray

You can create new objects in your iPhone interface window by dragging an object from the Objects Library pane into the iPhone window. Locate and drag a Label now. Release the mouse when the label is near the left of the window, close to the top, as shown in Figure 21.11.

![](img/5c938370611bc26a999128688b854a97_445_0.png)

Figure 21.11 Adding a label

Blue guide lines appear as you move the label around inside your window. Sometimes they help you align objects with other objects previously placed in the window. At other times, they ensure that your objects are spaced far enough apart from other objects and from the edges of the window to be consistent with Apple's human interface guidelines.

You can always reposition the label in the window at any time in the future by selecting it and dragging it to another spot inside the window.

Let's now set some attributes for this label. In your iPhone window, if it's not currently selected, click the label you just created to select it. Notice that the Inspector pane gives you information about the currently selected object in your window.

Change the background color for the label to Silver (or any other color you choose), like you changed the window's background color to Mercury. We don't want any text to appear by default for this label, so change the Text value to an empty string. (That is, delete the string Label from the text field shown in the Inspector's pane.)

For the Alignment attribute, select the right-justified icon. Let's make the size of the text larger by setting the Font attribute to System 28.0. Finally, let's now change the size of the label. Go back to the window and simply resize the label by pulling out along its corners and sides. Resize and reposition the label so that it looks like the one shown in Figure 21.12.

![](img/5c938370611bc26a999128688b854a97_446_0.png)

Figure 21.12 Changing the label's attributes and size

Now we'll add a button to the interface. From the Object Library pane, drag a Round Rect Button object into your interface window, placing it toward the lower-left corner of the window, as shown in Figure 21.13. (Set the background color of the button to match your label—in this case that color would be Silver.) You can change the text on the button in one of two ways: by double-clicking on the button and then typing your text, or by setting the second row of the Title field in the Inspector pane. Either way you choose, make your window match the one shown in Figure 21.13.

![](img/5c938370611bc26a999128688b854a97_447_0.png)

Figure 21.13 Adding a button to the interface

Now we have a label that we want to connect to our `display` instance variable in our program so that when we set the variable in our program the label's text will be changed.

We also have a button labeled 1 that we want to set to invoke our `click1` method whenever it gets pressed. That method sets the value of `display`'s text field to 1. And because that variable will be connected to the label, the label will then be updated. As a recap, here's the sequence we want to set up:

- 1. The user presses the button labeled 1.
- 2. This event causes the `click1` method to be executed.
- 3. The `click1` method changes the text property of the instance variable `display` to the string 1.
- 4. Because the `UILabel` object `display` connects to the label in the iPhone's window, this label updates to the corresponding text value, or to the value 1.

For this sequence to work, we just need to make the two connections. You can do this in several different ways, but here we just describe one method.

First, let's get the source code displayed in the rightmost pane. To do this, we first hide the utilities pane by pressing the third icon grouped in the rightmost side of the toolbar under View. This un-highlights it and closes the utilities pane. Next, we open an editor in the rightmost pane by selecting the middle icon in the Editor grouping on the toolbar (that icon that looks like a tuxedo). Your Xcode window should now resemble that shown in Figure 21.14. If the implementation file is displayed instead of the interface file, select the latter from the breadcrumb path shown at the top of the rightmost pane.

![](img/5c938370611bc26a999128688b854a97_448_0.png)

Figure 21.14 Displaying source code alongside the interface

Let’s connect the button to the IBAction method click1. You do this by holding down the Control key while you click the button and drag the blue line that appears on the screen to the click1 method displayed in the rightmost pane (and you can drag it to either the method where it’s declared in the interface section or where it’s defined in the implementation section). This is shown in Figure 21.15.

![](img/5c938370611bc26a999128688b854a97_449_0.png)

Figure 21.15 Adding an action for a button

Now, let's connect the display variable to the label. Select the label in the iPhone’s window, hold down the Control key, and click-drag the blue line that appears to the display property declaration in the interface file. This is shown in Figure 21.16.

![](img/5c938370611bc26a999128688b854a97_450_0.png)

Figure 21.16 Connecting an outlet variable

When you release the mouse, the connection is made.

That's it; you're done! Select Run from the Product menu or press the Play button from the toolbar. If all goes well, the program successfully builds and begins execution. When execution begins, your program is loaded into the iPhone simulator, which appears on your computer's display. The simulator window should appear as shown in Figure 21.1 at the start of this chapter. You simulate pressing a button with the simulator by simply clicking it. When you do that, the sequence of steps we outlined and the connections you made should result in the appearance of a 1 at the top of the display, as shown in Figure 21.2.

## An iPhone Fraction Calculator

The next example is a bit more involved, but the concepts from the previous example apply here as well. We do not show all the steps to create this example, but rather give a summary of the steps and an overview of the design methodology. Of course, we also show all the code.

First, let's see how the application works. Figure 21.17 shows what the application looks like in the simulator just after launching.

![](img/5c938370611bc26a999128688b854a97_451_0.png)

Figure 21.17 Fraction calculator after launch

The calculator application allows you to enter fractions by first keying in the numerator, pressing the key labeled Over, and then keying in the denominator. So, to enter the fraction 2/5, you press 2, followed by Over, followed by 5. Note that, unlike other calculators, this one actually shows the fraction in the display, so 2/5 is displayed as 2/5.

After keying in one fraction, you then choose an operation (addition, subtraction, multiplication, or division) by pressing the appropriately labeled key +, -, ×, or ÷, respectively.

After keying-in the second fraction, you then complete the operation by pressing the = key, just as you would with a standard calculator.

> Note
> 
> This calculator is designed to perform just a single operation between two fractions. It's left as an exercise at the end of this chapter for you to remove this limitation.

The display continuously updates as keys are pressed. Figure 21.18 shows the display after the fraction 4/6 has been entered and the multiplication key has been pressed.

![](img/5c938370611bc26a999128688b854a97_452_0.png)

Figure 21.18 Keying in an operation

Figure 21.19 shows the result of multiplying the fractions 4/6 and 2/8 together. Note that the result of 1/6 indicates that the result has been reduced.
