

```xml
<Literal>
    <ID>max</ID>
    <Default>Length</Default>
    <ToolTip>Length</ToolTip>
</Literal>
</Code>
<Code Language="csharp"><![CDATA[ for ( int $index$ = 0;
$index$ < $max$; $index$++)
{
    $selected$ $end$
]]>
</Code>
</Snippet>
</CodeSnippets>
```

As shown in Listing 12-1, a snippet is an XML file where all data is defined by begin and end tags arranged in a hierarchy. Inside of the `CodeSnippet` tags are `Header` and `Snippet` elements.

Inside of the `Header` element is a `Shortcut` element that defines the prefix you must type in the VS editor to use the snippet. The `Title` and `Description` tags define what displays for Intellisense in VS when the shortcut is being typed. `Author` tells who wrote the snippet.

The `SnippetTypes` element defines the two ways to use a snippet: `Expansion` and `SurroundsWith`. Chapter 2 describes many snippets that work via `Expansion`. However, `SurroundsWith` snippets are also very useful. To use a `SurroundsWith` snippet, highlight the code that you want to surround, press `CTRL-SPACE`, and select the snippet. After selecting the snippet, the snippet template will appear in VS, with its blocks surrounding the highlighted text. Since the `for` loop has a block that can contain statements, it makes sense that the `for` snippet is both a `SurroundsWith` and `Expansion` snippet.

The `Snippet` element in Listing 12-1 contains a `Declarations` and `Code` element, where the declarations are used in the code. Thinking about how snippet templates work, remember that your cursor is positioned on blocks of code that you change and tab through to complete the snippet. The blocks of code to be filled in correspond to `Literal` elements in the declaration.

Each `Literal` element has an `ID` that is used in the `Code` to define where the `Literal` is located. `Default` describes the data shown in the template before you start typing. Whenever you’re filling in a snippet template, you can hover over the data field and a tooltip will describe what information should go into the data field. This tooltip is defined in the `ToolTip` element of the snippet definition. The `ID` of each literal is defined in the `Code` element.

Inside the `Code` element is the code for the snippet. The variables in the code with `$` prefix and suffix help define how the snippet template works. Notice that `$index$` and `$max$` match `Literal` elements in the `Declarations` element: this is where you must fill in data items when filling in the snippet template in VS. The $end$ variable defines where the cursor ends up after the snippet is complete (after pressing ENTER in the snippet template). You'll want to locate $end$ where a developer would normally continue typing. The $selected$ variable is used with $surroundsWith$ snippets, defining the relationship of selected text with where snippet code should be. Now that you have a basic familiarity with snippets, the next section brings you to the next level as you actually create a new snippet.

## Creating New Snippets

To create a new snippet, you can either work from an existing snippet file or start from scratch. If you work from an existing snippet, find and open the snippet closest to what you want to do, using the techniques described in the preceding section. Starting from scratch, there is a quick way to get started using a snippet snippet; that's right, there is a snippet that helps you create new snippets.

As you learned in the preceding section, snippets are defined as XML files. Fortunately, VS has a nice XML editor that supports XML snippets. So, when I say that we're going to create a snippet from scratch, that's not quite true, because we're going to leverage VS to get a quick start. In the following steps, I'll show you how to create a snippet you can use to add a C# method to a class quickly:

- 1. With VS open, press CTRL+N and create a new XML file. If you were opening the file from an existing project, you would need to provide a name, which would be meth snippet. The new XML file has a single line, which is called an XML prefix.
- 2. Move to the line below the XML prefix, press CTRL+K+X, type sn to select Snippet in the Intellisense list, and press ENTER. You'll see an XML snippet template with the values for Title, Author, Shortcut, Description, ID, and Default.
- 3. Fill in data and tab through the snippet template as follows: Title as Method Snippet, Author as <your name>, Shortcut as meth, Description as Create a New Method, ID as access, and Default as public. Press ENTER when complete.
- 4. The resulting snippet still needs code and template item definitions, which is accomplished by filling in the Code element and adding needed Literal elements. First, modify the code element as follows:

```
<Code Language="csharp">
<![CDATA[$access$ $return$ $methodName$($paramList$)
{
    $end$
}
]]>
</Code>
```

- 5. In addition to access, the code example in the preceding step includes variables for return, methodName, and paramList. Add Literal elements for each of these variables, where the ID is the variable name and the Default is set to return as void, methodName as MethodName, and paramList as int p1.
- 6. Save the file and name it methSnippet. The next section will explain where to put the file, but for now put it in a location that you can remember so you can copy it later. BTW, the Save File dialog box has Snippet Files (*.snippet) for a Save as Type option, which you can use to ensure the snippet has the correct file extension.

You now have a workable snippet. Listing 12-2 shows the snippet in its entirety. Additionally, notice how each Literal has a Tooltip to help the user of the snippet fill in each data item. Also, notice that the Language attribute of the Code element is spelled csharp, rather than C#. These small nuances, such as the spelling for a language, could make the snippet file invalid. A good troubleshooting technique is to open a similar snippet predefined for VS, as described in the preceding section, and compare formats to see if you might have mistyped something. The next section will explain what to do with this snippet file so that you can begin using it.

## Listing 12-2 A custom method snippet

```
<?xml version="1.0" encoding="utf-8"?>
<CodeSnippet Format="1.0.0"
xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
<Header>
<Title>Method Snippet</Title>
<Author>Joe Mayo</Author>
<Shortcut>meth</Shortcut>
<Description>Create a New Method</Description>
<SnippetTypes>
<SnippetType>SurroundsWith</SnippetType>
<SnippetType>Expansion</SnippetType>
</SnippetTypes>
</Header>
<Snippet>
<Declarations>
<Literal>
<ID>access</ID>
<Default>public</Default>
<ToolTip>Access modifier</ToolTip>
</Literal>
<Literal>
<ID>return</ID>
<Default>void</Default>
<ToolTip>Return value</ToolTip>
</Literal>
<Literal>
<ID>methodName</ID>
<Default>MethodName</Default>
<ToolTip>Name of Method</ToolTip>
</Literal>
<Literal>
<ID>paramList</ID>
<Default>int p1</Default>
<ToolTip>
Comma-separated list of parameters
</ToolTip>
</Literal>
</Declarations>
<Code Language="csharp" >
<![CDATA[
$access$ $return$ $methodName$($paramList$)
{
    $end$
}]]>
</Code>
</Snippet>
</CodeSnippet>
```

## Managing the Snippet Library

To use a snippet, you can either copy the snippet into a VS folder or use a VS tool called the Snippet Manager. This section will explain how to make the *method* snippet, created in the preceding section, available to your code.

## File Folders Holding Snippets

The local snippets folder is located at C:\Users\<your name>\Documents\Visual Studio 2010\Code Snippets. You'll see a set of folders for each language/technology, which each have subfolders for organizing snippets. Copy and paste the snippet file into one of these folders, such as Visual C#\My Code Snippets, and the snippet will be immediately available to your code.

The local snippets folder makes a snippet available to your machine login. You can also make the snippet available to everyone who logs on to the machine by copying the snippet to a global snippet folder, located at \Program Files\Microsoft Visual Studio

