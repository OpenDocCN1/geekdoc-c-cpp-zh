# Using Text Files for Animation

Animation in Python can be handled with the likes of the Tkinter and Pygame modules, however, there’s more than one way to achieve a decent end result. Using some clever, text file reading code, we can create command-line animations.

# ASCII ANIMATION

Let’s assume you wanted to create an animated ASCII Happy Birthday Python script, with the words Happy and Birthday alternating in appearance. Here’s how it’s done.

# STEP 1

First we need to create some ASCII-like text, head over to http://patorjk.com/software/taag. This is an online Text to ASCII generator, created by Patrick Gillespie. Start by entering Happy into the text box, the result will be displayed in the main window. You can change the font with the drop-down menu, to the side of the text box; we’ve opted for Big.

![](bbox=[0.06, 0.5, 0.48, 0.65])

# STEP 3

Save the text file as 1.txt (you can call it what you like, but now for ease of use 1.txt will suffice). Save the file in the newly created Test folder. When it’s saved, do exactly the same for the word Birthday. You can select a new font from the ASCII Generator, or add extra characters and when you’re ready, save the file as 2.txt.

![](bbox=[0.5, 0.5, 0.93, 0.65])

# STEP 2

Now create a folder in your Python code directory on your computer (call it Test, for now), and open either Notepad for a Windows 10 computer, or, if you’re using Linux, then the currently installed text editor. Click on the Select & Copy button at the bottom of the ASCII Generator webpage, and paste the contents into the text editor.

![](bbox=[0.06, 0.76, 0.48, 0.93])

# STEP 4

Open up Python and create a New File. We’re going to need to import the OS and Time modules for this example, followed by a line to clear the screen of any content. If you’re using Windows, then you’ll use the CLS command, whereas it’s Clear for Linux. We can create a simple if/else statement to handle the command.

![](bbox=[0.5, 0.76, 0.93, 0.93])