The first statement creates a stream that encapsulates the file `Trace.txt` that will be created in the current directory. You can specify a full path if you want; just set the first argument to the `FileStream` constructor as `"C:\Debug Output\MyTrace.txt"`, for example. The next two statements set up an object that can write to the stream, `fs`, and make it flush data to the stream automatically. The last statement reassigns `Console::Out` to the `StreamWriter` object. To compile this code successfully you must add a `using` directive for the `System::IO` namespace to the header file containing the class definition for the form.

With this code in place you can put `Console` output statements anywhere in the code for the form to trace the execution sequence or to record data values. You can inspect the trace file with any simple text editor, such as Notepad.

# SUMMARY

Debugging is a big topic, and Visual C++ 2010 provides many debugging facilities beyond what I have discussed here. If you are comfortable with what I have covered in this chapter, you should have little trouble expanding your knowledge of the debug capabilities through the Visual C++ 2010 documentation. Searching on “debugging” should generate a rich list of further information.

With the basics of debugging added to your knowledge of C++, you are ready for the big one: Windows programming!