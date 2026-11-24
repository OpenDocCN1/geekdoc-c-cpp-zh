You will use the DLR to invoke an IronRuby script and an IronPython script (scripts for both languages are provided), create objects by using the types that are defined in these scripts, and call methods that these objects expose.

The main tasks for this exercise are as follows:

+   1. Examine the Python and Ruby code.
+   2. Open a starter project.
+   3. Create a Python object and call Python methods.
+   4. Test the Python code.
+   5. Create a Ruby object and call Ruby methods.
+   6. Test the Ruby code.

# Task 1: Examine the Python and Ruby code

+   1. Log on to the 10266A-GEN-DEV virtual machine as Student with the password Pa$$Word.
+   2. Open Visual Studio 2010.
+   3. Using Notepad, open the Shuffler.py file in the E:\Labfiles\Lab 15\Python folder.
+   4. In Notepad, examine the Python code.

The Shuffler.py file contains a Python class called Shuffler that provides a method called Shuffle. The Shuffle method takes a parameter called data that contains a collection of items. The Shuffle method implements the Fisher-Yates-Durstenfeld algorithm to randomly shuffle the items in the data collection.

The Python class also exposes a function called CreateShuffler that creates a new instance of the Shuffler class. You will use this method from Visual C# to create a Shuffler object.

+   5. Close Notepad.

+   6. Using Notepad, open the Trapezoid.rb file in the E:\Labfiles\Lab 15\Ruby folder.

+   7. In Notepad, examine the Ruby code.

The Trapezoid.rb file contains a Ruby class called Trapezoid that models simple trapezoids. The constructor expects the angle of the lower-left vertex,