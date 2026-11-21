```
<Default>ReviewDate</Default>
</Literal>
<Literal Editable="True">
<ID>approval</ID>
<ToolTip>Replace with Approved or Rejected</ToolTip>
<Default>Approved</Default>
</Literal>
</Declarations>
<Code Language="csharp">
<![CDATA[// Review of $classname$
// Reviewer: $reviewer$
// Date: $currdate$
// Approval: $approval$]]>
</Code>
</Snippet>
</CodeSnippets>
```

When the code snippet is executed, our literals (bracketed by the $ symbols in the preceding code) are replaced by their specified default values and are highlighted to allow the snippet user to easily replace them after they are in the editor. Our $classname$ literal is a bit different in that it places a call to the ClassName() function to get the name of the current, enclosing class.

At this point, the snippet is syntactically complete. Although this snippet is writing comments into the editor, the same process and structure applies for emitting code into the editor. If you want to write a Surround With snippet, you change the <SnippetType> to SurroundsWith.

Now you need to make Visual Studio aware of the snippet.

# Adding a Snippet to Visual Studio

You can use Visual Studio's own XML editor to create the XML document and save it to a directory. (A big bonus for doing so is that you can leverage IntelliSense triggered by the XML snippet schema to help you with your element names and relationships.) The Visual Studio installer creates a default directory to place your custom snippets located in your Documents folder: user\Documents\Visual Studio 2015\Code Snippets\Visual C#\My Code Snippets. If you place your XML template here, Visual Studio automatically includes your snippet for use.

> **Tip**
> If you have placed your snippet file in the correct folder and it still doesn't show up within the Code Snippets Manager dialog box, you probably have a syntax error within the file. A good way to check this is to try to import the snippet file using the Import button. Visual Studio immediately tells you whether the snippet file is valid.

The Code Snippets Manager, which is launched from the Tools menu, is the central control dialog box for browsing the available snippets, adding new