| Attribute | Description |
| :--- | :--- |
| Inherits | Defines the base class for the page to inherit. It can be any class derived from the Page class. |
| Language | Indicates the language to use when compiling inline code blocks (<% ... %>) and all the code that appears in the page <script> section. Supported languages include Visual Basic .NET, C#, JScript .NET, and J#. If not otherwise specified, the language defaults to Visual Basic .NET. |
| LinePragmas | Indicates whether the run time should generate line pragmas in the source code to mark specific locations in the file for the sake of debugging tools. |
| MasterPageFile | Indicates the master page for the current page. |
| Src | Indicates the source file that contains the implementation of the base class specified with Inherits. The attribute is not used by Visual Studio and other Rapid Application Development (RAD) designers. |
| Strict | A Boolean value that determines whether the page is compiled with the Visual Basic Option Strict mode set to On. When this attribute is enabled, Option Strict permits only type-safe conversions and prohibits implicit conversions in which loss of data is possible. (In this case, the behavior is identical to that of C#.) The attribute is ignored if the page language is not Visual Basic .NET. |
| Trace | A Boolean value that indicates whether tracing is enabled. If tracing is enabled, extra information is appended to the page's output. The default is false. |
| TraceMode | Indicates how trace messages are to be displayed for the page when tracing is enabled. Feasible values are SortByTime and SortByCategory. The default, when tracing is enabled, is SortByTime. |
| WarningLevel | Indicates the compiler warning level at which you want the compiler to abort compilation for the page. Possible values are 0 through 4. |

Attributes listed in Table 5-5 allow you to control to some extent the overall behavior of the page and the supported range of features. For example, you can set a custom error page, disable session state, and control the transactional behavior of the page.

> **Note** The schema of attributes supported by @Page is not as strict as for other directives. In particular, any public properties defined on the page class can be listed as an attribute, and initialized, in a @Page directive.

# TABLE 5-5 @Page Attributes for Page Behavior

| Attribute | Description |
| :--- | :--- |
| AspCompat | A Boolean attribute that, when set to true, allows the page to be executed on a single-threaded apartment (STA) thread. The setting allows the page to call COM+ 1.0 components and components developed with Microsoft Visual Basic 6.0 that require access to the unmanaged ASP built-in objects. (II return to this topic in Chapter 16, “The HTTP Request Context.”) |
| Async | If this attribute is set to true, the generated page class derives from IHttpAsyncHandler rather than having IHttpHandler add some built-in asynchronous capabilities to the page. |