# Providing Quick Information

When you hover the cursor over a .NET Framework type, IntelliSense displays a Quick Info ToolTip that contains basic documentation about that type.

# Providing Parameter Information

When you enter a method name in the Code Editor and then type an opening parenthesis, IntelliSense displays a Parameter Info ToolTip that shows the method's parameter list. If the method is overloaded, multiple method signatures are displayed and you can scroll through them.

# Adding using Statements

If you attempt to create an instance of a .NET Framework class without a sufficiently qualified name, IntelliSense displays a Smart Tag after the unresolved identifier. When you click the Smart Tag, IntelliSense displays a list of using statements to help you resolve the identifier. When you select a statement from the list, IntelliSense adds the using directive to the top of your source code file, and you can continue to write code at your current location.

# Code Snippets

**Code snippets** are small units of commonly used C# source code that you can enter accurately and quickly with only a couple of keystrokes. To access the code snippet menu, right-click in the Code Editor. You can browse from the many snippets provided with Visual C#, and you can also create your own.

# Wavy Underlines

Wavy underlines give you instant feedback about errors in your code as you type. A red wavy underline identifies a syntax error, such as a missing semicolon or mismatched braces. A green wavy underline identifies a potential compiler warning, and blue identifies an Edit and Continue issue. In Figure C-2, two wavy underlines appear (under button1 and the closing curly brace that follows it) because the code in the last statement is not yet complete.