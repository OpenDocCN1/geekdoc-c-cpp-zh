| XML Node | Description |
| :--- | :--- |
| `<CodeSnippets>` | The parent element for all code snippet information. It references the specific XML namespace used to define snippets within Visual Studio. |
| `<CodeSnippet>` | The root element for a single code snippet. This tag sets the format version information for the snippet. Although multiple `CodeSnippet` elements are possible within the parent `<CodeSnippets>` element, the convention is to place one snippet per file. |
| `<Header>` | A metadata container element for data that describes the snippet. |
| `<Title>` | The title of the code snippet. |
| `<Shortcut>` | Typically, the same as the title, this is the text that appears in the code snippet insertion drop-downs. |
| `<Description>` | A description of the snippet. |
| `<Author>` | The author of the snippet. |
| `<SnippetTypes>` | The parent element for holding elements describing the snippet's type. |
| `<SnippetType>` | The type of the snippet: Expansion, Refactoring, or Surrounds With. You cannot create custom refactoring snippets. This property is really used to tell Visual Studio where the snippet can be inserted within the editor window: Expansion snippets insert at the current cursor position, whereas Surrounds With snippets are inserted before and after the code body identified by the current cursor position or selection. |
| `<Snippet>` | The root element for the snippet code. |
| `<Declarations>` | The root element for the literals and objects used by the snippet. |
| `<Literal>` | A string whose value can be interactively set as part of the snippet expansion process. The Editable attribute on this tag indicates whether the literal is static or editable. The `ctor` snippet is an example of one without an editable literal; contrast this with the form transparency snippet that you saw (an example of a snippet with an editable literal that allows you to set the form name as part of the snippet insertion). |
| `<ID>` | A unique ID for the literal. |
| `<ToolTip>` | A ToolTip to display when the cursor is placed over the literal. |
| `<Function>` | The name of a function (see Table 8.3) to call when the literal receives focus. Functions are available only in C# snippets. |
| `<Default>` | The default string literal to insert into the editor. |
| `<Code>` | An element that contains the actual code to insert. |

TABLE 7.2 XML Snippet File Node Descriptions

The trick to writing a snippet is to understand how literals and variable replacement work. Suppose, for instance, that you want to create a C# snippet that writes out a simple code comment indicating that a class has been reviewed and approved as part of a code review process. In other words, you want something like this.

Click here to view code image

```
// Code review of ContextToken.
// Reviewer: Lars Powers
// Date: 12/1/2015
// Approval: Approved
```

In this snippet, you need to treat four literals as variable; they can change each time the snippet is used: the classname, the reviewer's name, the date, and the approval. You can set them up within the declarations section like this: