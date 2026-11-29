![](bbox=[0.115, 0.118, 0.69, 0.24])

Im Ergebnis finden sich im Anwendungsverzeichnis neben der Quell-Datei Test1.txt die beiden neu erzeugten Dateien Test.zip und Test2.txt. Vergleichen Sie die Inhalte von Test1.txt und Test2.txt, so müssen diese identisch sein.

| Name | Änderungsdatum | Typ | Größe |
|---|---|---|---|
| Compress.exe | 13.03.2008 16:39 | Anwendung | 9 KB |
| Compress.pdb | 13.03.2008 16:39 | Program Debug Database | 34 KB |
| Compress.vshost.exe | 13.03.2008 16:38 | Anwendung | 10 KB |
| Compress.vshost.exe... | 21.07.2007 02:33 | MANIFEST-Datei | 1 KB |
| Test1.bat | 15.03.2006 16:19 | Textdokument | 1 KB |
| Test2.bat | 13.03.2008 16:39 | Textdokument | 1 KB |
| Test.zip | 13.03.2008 16:39 | ZIP-komprimierter Ordner | 1 KB |

**HINWEIS:** Falls es sich, wie in unserem Beispiel, um sehr kleine Dateien handelt (siehe obige Abbildung) ist ein Kompressionseffekt allerdings kaum nachweisbar.

# # R366 Die vorhandenen Laufwerke feststellen

Die (nicht vererbbare) Environment-Klasse stellt Informationen zur aktuellen Umgebung und Plattform zur Verfügung. Das vorliegende Rezept zeigt, wie Sie mit der GetLogicalDrives-Methode die Namen aller logischen Laufwerke Ihres PCs ermitteln können.

# ## Oberfläche

Ein Formular, eine ListBox und ein Button genügen.

# ## Quellcode

```
public partial class Form1 : Form
{
    ...
    private void button1_Click(object sender, EventArgs e)
    {
        foreach (string s in Environment.GetLogicalDrives())

```