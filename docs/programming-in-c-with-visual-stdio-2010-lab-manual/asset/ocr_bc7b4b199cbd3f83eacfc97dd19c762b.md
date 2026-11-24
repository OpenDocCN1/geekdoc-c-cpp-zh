# Lab 15: Integrating Visual C# Code with Dynamic Languages and COM Components

# Exercise 1: Integrating Code Written by Using a Dynamic Language into a Visual C# Application

# Task 1: Examine the Python and Ruby code

+   1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$word.

+   2. Open Microsoft Visual Studio 2010:

+   • Click Start, point to All Programs, click Microsoft Visual Studio 2010, and then click Microsoft Visual Studio 2010.

+   3. Using Notepad, open the Shuffler.py file in the E:\Labfiles\Lab 15\Python folder:

+   a. Using Windows® Explorer, move to the E:\Labfiles\Lab 15\Python folder.

+   b. Right-click Shuffler.py, and then click Open.

+   c. In the Windows dialog box, click Select a program from a list of installed programs, and then click OK.

+   d. In the Open with dialog box, click Notepad, and then click OK.

In Notepad, examine the Python code.

The Shuffler.py file contains a Python class called Shuffler that provides a method called Shuffle. The Shuffle method takes a parameter called data that contains a collection of items. The Shuffle method implements the Fisher-Yates-Durstenfeld algorithm to randomly shuffle the items in the data collection.

The Python class also exposes a function called CreateShuffler that creates a new instance of the Shuffler class. You will use this method from Microsoft Visual C# to create a Shuffler object.

+   4. Close Notepad.