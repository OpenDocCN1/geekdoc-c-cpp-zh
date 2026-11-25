+   1. **Path**: This variable contains a list of directories where the operating system searches for executable files, including the Python interpreter. When you type "python" in the command prompt, the operating system looks for the "python.exe" file in these directories.
+   
+   2. **Pythonpath**: This variable contains a list of directories where Python looks for modules and packages. You can add your own directories to this list to make your own modules and packages available to your Python code.
+   
+   3. **Pythonhome**: This variable points to the root directory of your Python installation. If you move your Python installation to a different directory, you can update this variable to point to the new location.
+   
+   4. **Pythonstartup**: This variable points to a Python script that is executed every time you start the Python interpreter. You can use this script to define your own Python environment, such as importing modules, defining functions, or setting default values.
+   
+   5. **Pythonioencoding**: This variable sets the default encoding for input and output streams, such as stdin, stdout, and stderr. By default, Python uses the system's default encoding, but you can change it to a different encoding if needed.

These are just a few examples of Python environment variables. You can access and modify them using the os module in Python.

# ## 1.11 Running Python

To run Python code, you first need to install Python on your computer. You can download and install the latest version of Python from the official website: https://www.python.org/downloads/. Once you have installed Python, you can run it in several ways.

+   1. **Using the Python shell**: The Python shell is an interactive environment that allows you to run Python code line by line. To open the Python shell, simply type "python" in your terminal or command prompt.
+   
+   2. **Using a text editor**: You can write your Python code in a text editor, save it with a .py file extension, and then run it from the command prompt by typing "python filename.py".
+   
+   3. **Using an Integrated Development Environment (IDE)**: An IDE provides a more advanced environment for writing, debugging, and