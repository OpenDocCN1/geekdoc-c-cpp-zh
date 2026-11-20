# # How Visual C# Puts Controls on a Form

A thought may have come to you by now. You might be asking, if controls are objects, why don't we ever write code to declare and construct controls, including definition of all their properties? The answer is that we do write such code; well, actually, the Visual C# development environment writes it for us. When we move a control from the toolbox onto a form and establish properties using the Properties window, code mimicking all these steps is written for us. All of this code resides in a hidden area of our project. Let's take a look.

Start a new project and put a single button control on the form. Here's my form:

![](bbox=[0.0, 0.21, 0.38, 0.36])

Now, go to the Solution Explorer window and click on the Show All Files button to display all files in the project. Expand the element next to Form1.cs:

![](bbox=[0.0, 0.4, 0.4, 0.68])

Open the Form1.Designer.cs file. This is the file where Visual C# writes the code to create the form.

Let's see how the single button is declared and constructed, then positioned on the form. The code window should appear as:

![](bbox=[0.25, 0.76, 0.92, 0.86])

Expand the Windows Form Designer generated code line. This line should appear: this.button1 = new System.Windows.Forms.Button(); This line is equivalent to a statement declaring button1 to be a member of the Button class. It also constructs an instance of the button.