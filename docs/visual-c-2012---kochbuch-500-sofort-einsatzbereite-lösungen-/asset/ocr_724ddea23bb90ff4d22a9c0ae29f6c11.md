# # Kleiner C#-Anfängerkurs

Vor Beginn des Windows-Zeitalters wurden Programme geschrieben, die für jede Ein- und Ausgabe von Daten eine neue Textzeile in einem Bildschirmfenster (Konsole) erzeugten. Dieses Verhalten war ein Erbe aus jener Zeit, als lediglich Fernschreiber für die Ein- und Ausgabefunktionen von Computern zur Verfügung standen.

Aber auch heute noch kann es für den Newcomer durchaus sinnvoll sein, wenn er für seine ersten Schritte die gute alte Konsoletechnik verwendet. So kann er sich doch auf das zunächst Wesentliche, nämlich die Logik von C#-Befehlen, konzentrieren, ohne von der erdrückenden Vielfalt der Windows-Oberfläche abgelenkt zu werden.

Die folgende Serie von sechs absoluten Anfängerbeispielen benutzt zunächst Konsolenanwendungen, um einige grundlegende C#-Sprachelemente zu demonstrieren. Die letzten beiden Beispiele zeigen dann den Übergang zur zeitgemäßen Windows-Programmierung.

> > **HINWEIS:** Der "Kleine C#-Crashkurs" kann keinesfalls das Studium einführender C#-Literatur ersetzen (siehe z.B. unser Buch [Visual C# 2012 – Grundlagen und Profiwissen]), sondern ist lediglich als Ergänzung zu verstehen.

# ## R1 Das EVA-Prinzip anwenden

Jeder Weg, und ist er noch so weit, beginnt mit dem ersten Schritt! Für den Anfang soll uns deshalb ein ganz einfaches Beispiel genügen.

# ### Aufgabenstellung

Nacheinander sind drei positive ganze Zahlen einzugeben. Das Programm soll die größte der drei Zahlen ermitteln und das Ergebnis anzeigen.