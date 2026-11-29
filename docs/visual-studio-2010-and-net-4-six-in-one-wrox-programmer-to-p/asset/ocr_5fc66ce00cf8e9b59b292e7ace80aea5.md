All elements in the file should be in the http://schemas.microsoft.com/VisualStudio/2005/CodeSnippet namespace, as indicated in the <CodeSnippets> section. A single .snippet file may contain one or more snippets, with each of them represented by one <CodeSnippet> element. This element is valid only with its mandatory Format attribute set to the version number of the format used. For Visual Studio format numbers, the major number is 1. Although you can use just about any minor version number, you cannot leave the minor version tag empty.

Each <CodeSnippet> must have two mandatory sections:

+   - <Header> — This section defines general information about the snippet. The Code Snippets Manager leverages information from this section to display snippet properties.
+   - <Snippet> — This section defines the body, or the code template.

The schema definition requires that the <Header> be specified before <Snippet>. However, you can import the snippet even if this condition is not satisfied.

# The <Header> Element

Child nodes of the <Header> element contain general information about the code snippet — such as its title, a detailed description, the shortcut to activate it, and so on. Table 3-1 summarizes the available children of <Header>.

# TABLE 3-1: Child Elements of <Header>

| ELEMENT | DESCRIPTION |
|---|---|
| `<Author>` | This element is a placeholder to specify the author of the snippet and any other related information (such as trademarks, copyright symbols, and so on). |
| `<Title>` | This is a short title or name of the snippet. This name is indicated in the folder list of Code Snippets Manager. You should keep it short but expressive. |
| `<Description>` | The name often does not tell enough about the snippet. This element allows you to add a more verbose description to the snippet, and this description is displayed in the Code Snippets Manager when the snippet is selected in the folder list. |
| `<Shortcut>` | This element defines the shortcut text used with the snippet. Typing this shortcut and pressing the Tab key will activate the snippet, and the related code template is processed. When code completion is enabled, this shortcut also appears on the completion list with an icon indicating that this shortcut is going to invoke a code snippet. |
| `<Keywords>` | This element acts as a container for the <Keyword> child elements. Each <Keyword> child contains a custom keyword for the snippet. Although this is currently not used by Visual Studio, it represents a standard way of keywording code snippets for online content providers. |