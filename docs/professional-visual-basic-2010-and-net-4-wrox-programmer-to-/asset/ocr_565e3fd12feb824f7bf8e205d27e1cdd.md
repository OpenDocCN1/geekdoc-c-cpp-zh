```
Public Property TranslationType() As TranslationOptions
    Get
        Return CType(MyBase.GetValue(TranslationTypeProperty), TranslationOptions)
    End Get
    Set(ByVal value As TranslationOptions)
        MyBase.SetValue(TranslationTypeProperty, value)
    End Set
End Property
```

> While you may be tempted to not include the line continuation characters on some of these long lines, remember that you are targeting .NET Framework 3.5, so you will need to continue to use line continuation characters here.

Attributes are added to the properties to enable communication with the designer. The core translation method is assigned to the ExecuteCode property of the Code activity. It calls the Google AJAX translation service:

```
Private Const SERVICE_URL As String = _
    "http://ajax.googleapis.com/ajax/services/language/translate"
Private _fromLanguage As String = String.Empty
Private _toLanguage As String = String.Empty
ByVal e As System.EventArgs
Dim regString As String = _
    String.Format("{0}?v=1.0&q={1}&langpair={2}", _
    SERVICE_URL, _
    _fromLanguage, _
    _toLanguage)
Dim request As HttpWebRequest = _
    BuildLanguageClassText(Me.TranslationType)
Dim reqString As String
Dim respString As String
Try
    req = CType(WebRequest.Create(regString), HttpWebRequest)
    reg.ProtocolVersion = HttpVersion.Version10
    Using resp As HttpWebResponse = CType(req.GetResponse(), _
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

A typical request to the Google AJAX translation service is performed using the service URL, available at http://ajax.googleapis.com/ajax/services/language/translate. You can get more information on this API at http://code.google.com/apis/ajaxlanguage/documentation. The service then returns a JSON (JavaScript Object Notation) response. A typical response looks like

```
{ "responseData": {
},
"translatedText":"ciao mondo"
},
"responseDetails": null, "responseStatus": 200}
```