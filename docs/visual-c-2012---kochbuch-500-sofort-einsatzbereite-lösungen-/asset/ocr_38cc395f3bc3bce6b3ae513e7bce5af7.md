Ein Blick in das Überwachungsfenster des Debuggers sollte uns von der Funktionstüchtigkeit überzeugen:

![](bbox=[0.12, 0.175, 0.8, 0.405])

# R386 XML-Dokumente mit XSLT transformieren

Mit Hilfe eines XSLT-Prozessors (Extensible Style Language Transformation) und eines entsprechenden XSL-Dokuments können Sie ein XML-Dokument in ein anderes Format transformieren. Dies kann neben einer gefilterten/geänderten XML-Datei auch eine HTML- oder PDF-Datei sein.

Unser Beispielprogramm konvertiert die Datei Telefon.xml in das HTML-Format.

# Oberfläche

Lediglich ein Windows Form und ein Button.

# Quelltext

> Das folgende Listing ist recht überschaubar, da die Hauptarbeit von der Transformationsdatei übernommen wird:
> 
> using System.Xml;
> using System.Xml.Xsl;
> public partial class Form1 : Form
> {
>     private void button1_Click(object sender, EventArgs e)
>     {
>         XslCompiledTransform xsl = new XslCompiledTransform();
>         xsl.Load("Telefon.xsl");
>         xsl.Transform("Telefon.xml", "Telefon.html");
>     }
> }