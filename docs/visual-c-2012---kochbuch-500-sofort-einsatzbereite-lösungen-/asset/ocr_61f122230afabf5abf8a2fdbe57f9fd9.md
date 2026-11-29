| Konstante | Beschreibung |
| :--- | :--- |
| Vertical | Vorderseite<br>Seite 1<br>Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text.<br><br>Rückseite<br>Seite 2<br>Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. Hier steht Text. |

# R338 Bestimmte Seitenbereiche drucken

Die Überschrift dürfte auf den ersten Blick etwas missverständlich klingen, da Sie doch selbst über den zu druckenden Inhalt entscheiden. Wenn Sie sich jedoch an den Standard-Druckerdialog erinnern, sind dort auch Optionen für die Seitenauswahl möglich:

![](bbox=[0.115, 0.54, 0.39, 0.64])

Leider ist die Unterstützung dieser Option nicht ganz leicht verständlicher Brocken.

Zunächst einmal unterstützen Sie die vier gewählten Optionen (Alles, Markierung, Seiten, Aktuelle Seite) mit Hilfe der folgenden Konstanten über die PrintRange-Eigenschaft.

| Konstante | Beschreibung |
| :--- | :--- |
| AllPages | Alle Seiten drucken. |
| Selection | Die ausgewählten Seiten drucken (diese müssen in Ihrem Programm ausgewählt werden). |
| SomePages | Die Seiten zwischen FromPage und ToPage sollen gedruckt werden. |
| CurrentPage | Die aktuelle Seite drucken (was die aktuelle Seite ist, bestimmt Ihr Programm). |

Ein Beispiel zeigt die Auswertung der vier Varianten im Zusammenhang.