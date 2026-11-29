```
<Declarations>
  <Literal>
    <ID>message</ID>
    <ToolTip>The message to write to the console</ToolTip>
    <Default>Message</Default>
  </Literal>
  </Declarations>
  <Code Language="CSharp">
    <![CDATA[Console.WriteLine("$message$");]]>
  </Code>
  </Snippet>
  </CodeSnippets>
  </CodeSnippet>
```

Note the addition of a `<Declarations>` section to the `<Snippet>` section defining a literal parameter named message. Also note that the `Code` element has been modified by removing the unnecessary line breaks and adding a reference to the message literal enclosed in dollar signs.

Save and import the modified snippet declaration again. The Code Snippets Manager recognizes that you are importing a snippet file that has already been added to the folder. It pops up a dialog to enable you to decide whether you want to rename or overwrite, or maybe skip it. Choose to overwrite, and the modified snippet will replace the original one.

Let's try that out. After typing "vmc" and pressing the Tab key twice, the snippet's code is inserted and the "Message" text is automatically selected, allowing you to replace it with the text you type in, as shown in Figure 3-14.

![](bbox=[0.7, 0.47, 0.92, 0.56])

You can see how easy it is to declare a new code snippet. Now let's look behind the structure of the code snippet definition file.

# The Code Snippet File Structure

The structure of a code snippet file is simple. It doesn't have too many XML nodes, and its structure can be reflected with the following skeleton:

```
<?xml version="1.0" encoding="utf-8"?>
<CodeSnippets xmlns="http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet">
<CodeSnippet Format="1.0.0">
<Header>
<!- - General information goes here - ->
</Header>
<Snippet>
<!- - Here goes the code template - ->
</Snippet>
</CodeSnippet>
</CodeSnippets>
```