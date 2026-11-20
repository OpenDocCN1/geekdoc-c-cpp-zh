WriteLine
Writes text or number to the text window. A new line character will be appended to the output, so that the next time something is written to the window, it will go in a new line.

TextWindow.WriteLine(data)

data
The text or number to write to the text window.

Returns
Nothing

Figure 2-3: The Help Area information for the WriteLine() method

The Help Area is your friend! Read it to avoid needless mistakes and frustration.

+   **TRY IT OUT 2-1**
+   
+   Point out the object, method, and arguments in these calls:
+   
+   1. Shapes.AddRectangle(100, 50)
+   2. Math.Max(5, 10)
+   3. Sound.PlayBellRing()

# Exploring Other Features

In this section, you'll explore other key features of Small Basic by making small changes to the Welcome.sb program. Each example highlights a different feature, so let's jump right in! Small Basic is warm and inviting!

# Case Sensitivity

You originally typed TextWindow.WriteLine("Welcome to Small Basic."), but Small Basic wouldn't care if you changed the case of any letter in TextWindow or WriteLine. For example, you could write: TextWindow.writeline("Welcome to Small Basic."). This gives you the same output as before because Small Basic is case insensitive, which means that it doesn't matter if your code is written in uppercase or lowercase letters.

Identifiers like WriteLine, writeline, and WRITELINE are all interpreted the same way by the compiler, which reads each line of code and builds the application. But you should get into the habit of respecting the case of identifiers