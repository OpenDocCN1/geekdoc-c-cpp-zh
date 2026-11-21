# Note

Visual Studio helps manage the many code windows you step through while in a debug session. It does not fully open them. Instead, it presents them to you and closes each one as it is no longer needed. This prevents you from having a dozen or more code windows open at the end of your debug session.

If you want to keep a code window open, however, you can do so using the Keep Open icon on the Window tab. You can also use the Text Editor toolbar to set flags on certain code elements to return to them later.

# Step Into Specific

The Visual Studio debugger is set by default to step over property calls and basic operators. This eliminates simple calls like a property read that you likely do not want to interrogate line by line. You will get a warning message about this behavior from the IDE the first time you encounter it. You can tell the IDE to stop reminding you about this fact.

There are times, however, when you do want to step into a specific property or operation. To do so, you can right-click the line of code about to be executed and choose Step Into Specific from the context menu, as shown in Figure 10.20. This line of code has two options: call the property getter for the DAL Student object, or step into the Find code in the DataSet class of System.Data.