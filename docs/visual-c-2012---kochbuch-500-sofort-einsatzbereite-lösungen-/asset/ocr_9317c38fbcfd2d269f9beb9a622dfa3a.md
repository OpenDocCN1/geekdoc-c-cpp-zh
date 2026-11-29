# ## Oberfläche

Ein Windows Form, ein WebBrowser-Control und ein Button.

# ## Quelltext

```
public partial class Form1 : form
{
}
Mit Klick auf den Button weisen wir dem WebBrowser-Control ein XML-Dokument zu:
private void button1_Click(object sender, EventArgs e)
{
    webBrowser1.DocumentText =
        "<html><body><span style=\"font-family: Arial\"><strong>Drucktest mittels" +
        " WebBrowser-Control.</br></body></html>";
}
```

HINWEIS: Wer gleich nach dem Zuweisen der DocumentText-Eigenschaft versucht, das neue Dokument zu drucken, wird keinen Erfolg haben. Erst nach dem Auslösen des DocumentCompleted-Ereignisses steht die Druckfunktion zur Verfügung.

```
private void webBrowser1_DocumentCompleted(object sender,
    WebBrowserDocumentCompletedEventArgs e)
{
    webBrowser1.Print();
}
```

# ## Test

Nach dem Programmstart klicken Sie auf den Button, um den Druckvorgang zu starten:

![](bbox=[0.112, 0.682, 0.492, 0.832])

HINWEIS: Wer den Webbrowser nicht anzeigen will, kann diesen mittels Visible-Eigenschaft ausblenden.