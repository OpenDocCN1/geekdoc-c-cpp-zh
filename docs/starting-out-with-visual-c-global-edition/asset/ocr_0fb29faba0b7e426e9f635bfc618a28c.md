The IntelliSense system is anticipating what you are about to type, and as you type characters, the content of the list box is reduced. The list box shown in Figure 2-61 shows all the names starting with `tra` that might be a candidate for the statement you are typing. Notice that `translationLabel` is selected in the list box. With that item selected, you can press the `Enter` key on the keyboard, and the `tra` that you previously typed becomes `translationLabel`.

Next, when you type a period, an IntelliSense list pops up showing every property and method belonging to the `translationLabel` control. Type `te` and the Text property becomes selected, as shown in Figure 2-62. When you press the `Enter` key to select the Text property, your statement automatically becomes `translationLabel.Text`. At this point, you can continue typing until you have completed the statement.

# Figure 2-62 IntelliSense list box after typing ".te"

![](bbox=[0.283, 0.333, 0.75, 0.462])

Now that you have an idea of how IntelliSense works, you are encouraged to experiment with it as you write code in future projects. With a little practice, it will become intuitive.

# 2.7 PictureBox Controls

> CONCEPT: A PictureBox control displays a graphic image on a form. PictureBox controls have properties for controlling the way the image is displayed. A PictureBox control can have a Click event handler that responds when the user clicks the control at run time.

You can use a PictureBox control to display a graphic image on a form. A PictureBox control can display images that have been saved in the bitmap, GIF, JPEG, metafile, or icon graphics formats.

In the Toolbox, the PictureBox tool is located in the Common Controls group. When you double-click the tool, the empty PictureBox control is created on the form, as shown in Figure 2-63. Although the control does not yet display an image, it has a bounding box that shows its size and location, as well as sizing handles. When you create PictureBox controls, they are automatically given default names such as pictureBox1, pictureBox2, and so forth. You should always change the default name to something more meaningful.