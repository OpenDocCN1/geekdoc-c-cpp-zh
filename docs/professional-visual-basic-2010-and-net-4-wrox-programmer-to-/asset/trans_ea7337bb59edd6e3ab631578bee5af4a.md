

新活动具有三个属性：输入文本、定义源语言和目标语言的语言对，以及输出文本（后者是只读属性）。你可以在活动中正常创建属性，但最好创建它们，使它们能够参与工作流并可供其他活动使用。为此，请使用以下模式来描述你的属性：

```vb
Public Shared SomeProperty As DependencyProperty = _
    DependencyProperty.Register("PropertyName", _
    GetType(ReturnType), _
    GetType(ClassName))

    Public Property PropertyName() As ReturnType
        Get
            Return CType(MyBase.GetValue(SomeProperty), _
            ReturnType)
        End Get
        Set(ByVal value As ReturnType)
            MyBase.SetValue(SomeProperty, value)
        End Set
    End Property
```
*来自 TranslateActivity 的代码片段*

类型为 DependencyProperty 的初始共享字段标识将用于与其他活动通信的字段。DependencyProperty 是 WF 编程中常用的一种类型，可实现嵌套类型之间更轻松的通信。公共属性可实现属性的更常见用法。请注意，它将数据存储在该类型所有实例之间的共享属性中。

如前所述，翻译活动中有三个属性：

```vb
Public Shared InputTextProperty As DependencyProperty = _
    DependencyProperty.Register("InputText", _
    GetType(String), _
    GetType(TranslateActivity))

    Public Shared TranslationTypeProperty As DependencyProperty = _
    DependencyProperty.Register("TranslationType", _
    GetType(TranslationOption), _
    GetType(TranslateActivity))

    Public Shared OutputTextProperty As DependencyProperty = _
    DependencyProperty.Register("OutputText", _
    GetType(System.String), _
    GetType(TranslateActivity))

    <DesignerSerializationVisibility(DesignerSerializationVisibility.Visible)> _
    <BrowsableAttribute(True)> _
    <DescriptionAttribute("Text to be translated")> _
    Public Property InputText() As String
        Get
            Return CStr(MyBase.GetValue(InputTextProperty))
        End Get
        Set(ByVal value As String)
            MyBase.SetValue(InputTextProperty, value)
        End Set
    End Property

    <DesignerSerializationVisibility(DesignerSerializationVisibility.Visible)> _
    <BrowsableAttribute(False)> _
    <DescriptionAttribute("Translated text")> _
    Public Property OutputText() As String
        Get
            Return CStr(MyBase.GetValue(OutputTextProperty))
        End Get
        Set(ByVal value As String)
            MyBase.SetValue(OutputTextProperty, value)
        End Set
    End Property

    <DesignerSerializationVisibility(DesignerSerializationVisibility.Visible)> _
    <BrowsableAttribute(True)> _
    <DescriptionAttribute("Language pair to use for the translation")> _
    Public Property TranslationType() As TranslationOptions
        Get
            Return CType(MyBase.GetValue(TranslationTypeProperty), TranslationOptions)
        End Get
        Set(ByVal value As TranslationOptions)
            MyBase.SetValue(TranslationTypeProperty, value)
        End Set
    End Property
```

> 虽然你可能会想在某些长行中省略行延续字符，但请记住，你的目标是 .NET Framework 3.5，因此这里仍需继续使用行延续字符。

将特性添加到属性中，以便与设计器进行通信。核心翻译方法分配给 Code 活动的 ExecuteCode 属性。它会调用 Google AJAX 翻译服务：

```vb
Private Const SERVICE_URL As String = _
    "http://ajax.googleapis.com/ajax/services/language/translate"
Private _fromLanguage As String = String.Empty
Private _toLanguage As String = String.Empty
ByVal e As System.EventArgs
Dim reqString As String = _
    String.Format("{0}?v=1.0&q={1}&langpair={2}", _
    SERVICE_URL, _
    _fromLanguage, _
    _toLanguage)
Dim request As HttpWebRequest = _
    BuildLanguageClause(Me.TranslationType)
Dim respString As String
Try
    request = CType(WebRequest.Create(reqString), HttpWebRequest)
    request.ProtocolVersion = HttpVersion.Version10
    Using resp As HttpWebResponse = CType(request.GetResponse(), _
        HttpWebResponse)
        If resp.StatusCode = HttpStatusCode.OK Then
            respString = ExtractText(resp.GetResponseStream)
        Else
            respString = "Error translating text"
        End If
    End Using
    If Not String.IsNullOrEmpty(respString) Then
        MyBase.SetValue(OutputTextProperty, _
            Decode(respString))
    End If
Catch ex As Exception
    Console.WriteLine("Error translating text: " & ex.Message)
End Try
End Sub
```

对 Google AJAX 翻译服务的典型请求是使用服务 URL 执行的，该 URL 可于 http://ajax.googleapis.com/ajax/services/language/translate 获取。你可以在 http://code.google.com/apis/ajaxlanguage/documentation 上了解有关此 API 的更多信息。该服务随后会返回 JSON（JavaScript 对象表示法）响应。典型响应如下所示：

```json
{ "responseData": {
},
"translatedText":"ciao mondo"
},
"responseDetails": null, "responseStatus": 200}
```

其中，结果是“translatedText”标签后的文本。你可以使用常规字符串处理来查找结果文本。相反，我使用了 System.ServiceModel.Web.dll 中的 JSON 处理代码。要使用这些类，你需要引用 .NET 程序集 System.ServiceModel.Web.dll 和 System.Runtime.Serialization.dll。

Translate 方法使用的例程如下：

```vb
Private _langOptions As New List(Of String)()
Public Sub New()
    ' This call is required by the Windows Form Designer.
    InitializeComponent()
    ' Add any initialization after the InitializeComponent() call.
    _langOptions.Add("en|fr")
    _langOptions.Add("en|es")
    _langOptions.Add("en|de")
    _langOptions.Add("en|it")
    _langOptions.Add("en|zh-CHS")
    _langOptions.Add("en|ru")
    _langOptions.Add("fr|en")
    _langOptions.Add("es|en")
    _langOptions.Add("de|en")
    _langOptions.Add("it|en")
    _langOptions.Add("zh-CHS|en")
    _langOptions.Add("ru|en")
End Sub
Private Function Encode(ByVal value As String) As String
    Return Web.HttpUtility.UrlEncode(value)
End Function
Private Function Decode(ByVal value As String) As String
    Return Web.HttpUtility.HtmlDecode(value)
End Function
Private Function BuildLanguageClause(
    ByVal languages As TranslationOptions) As String
    Dim result As String = String.Empty
    result = Encode(_langOptions.Item(languages))
    Return result
End Function
Private Function ExtractText(ByVal data As Stream) As String
    Dim result As String = String.Empty
    Dim reader As XmlDictionaryReader = _
    JsonReaderWriterFactory.CreateReader(
    data, XmlDictionaryReaderQuotas.Max)
    While reader.Read
        If reader.Name = "translatedText" Then
            result = reader.ReadElementString()
        End If
    End While
    Return result
End Function
```

_langOptions 列表用于跟踪各语言对所需的字符串。BuildLanguageClause 方法使用它将适当的语言对写入发布的数据。TranslationOptions 枚举中的项顺序与将项添加到列表中的顺序匹配，因此 BuildLanguageOptions 方法只需在列表中进行查找即可。

ExtractText 函数使用 XmlDictionaryReader 提取翻译后的文本。这是使用 JsonReaderWriterFactory 类创建的。要使用这些类，你还需要向 Translate.vb 文件添加几个导入语句：

```vb
Imports System.Net
Imports System.Runtime.Serialization.Json
Imports System.Xml
Imports System.IO
```

### 来自 TranslateActivity 的代码片段

生成的活动现在可以编译并包含在其他工作流中。与自定义控件一样，编译后，你可以使用“选择工具箱项”对话框将此 DLL 添加到工具箱。如果工作流活动项目与工作流位于同一解决方案中，则编译后它会自动添加到工具箱。图 C-10 显示了将 Translate 活动添加到先前示例中的情况。

请回顾，Message 字段用于存储你希望工作流生成的消息。这就是你想要翻译的文本。选择 TranslateActivity，并在属性网格中单击 InputText 属性上的省略号按钮，以打开绑定对话框属性（见图 C-11）。这样你就可以直观地将 Message 字段连接到 TranslateActivity 的输入。

![](img/855329d412afe94041d9d66af91073f1_1220_0.png)

![](img/855329d412afe94041d9d66af91073f1_1220_1.png)

### 图 C-10

### 图 C-11

对工作流的最后更改是更新输出的文本。修改 SayGreetings 方法的代码以显示 TranslateActivity 的 OutputText，如下所示：

```vb
Private Sub SayGreetings(ByVal sender As System.Object,
 ByVal e As System.EventArgs)
 Console.WriteLine("Begin")
 Console.WriteLine(TranslateActivity1.OutputText & ", from workflow")
 Console.WriteLine("Press enter to continue")
 Console.ReadLine()
End Sub
```

### 来自 HelloWorkflowTranslate 的代码片段

选择 TranslationType 并运行测试项目。根据一天中的时间和所选语言，你应该会看到类似图 C-12 中所示的内容。

