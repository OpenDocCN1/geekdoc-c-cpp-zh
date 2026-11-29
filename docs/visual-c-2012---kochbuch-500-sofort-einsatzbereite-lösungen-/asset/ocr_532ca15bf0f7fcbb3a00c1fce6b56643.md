HINWEIS: Auf eine Fehlerbehandlung können Sie hier leider nicht verzichten, wie Sie es beim Test noch feststellen werden.

# Test

Nach dem Start der Anwendung sollten Sie zunächst etwas Text eintippen und dann versuchen, auf die Zwischenablage zugreifen. In jedem Fall werden Sie nun von einem Sicherheitsdialog begrüßt, der vor Anwender die erforderliche Zustimmung einholt:

![](bbox=[0.12, 0.285, 0.88, 0.585])

Verweigert der Anwender den Zugriff, tritt ein Laufzeitfehler auf, den wir ja in weiser Voraussicht bereits abgefangen haben.

# R133 Drag & Drop-Unterstützung realisieren

Was in Windows Forms- oder WPF-Anwendungen problemlos möglich ist, war dem Silverlight-Programmierer lange verwehrt – die Rede ist von der Möglichkeit, Drag & Drop-Ereignisse vom Explorer auszuwerten und gegebenenfalls auf die entsprechende Datei zuzugreifen.

Seit Silverlight 4 können Sie nun zumindest teilweise auch in den Genuss dieser Funktionalität, allerdings gibt es hier einige Einschränkungen zu beachten.

So müssen Sie zunächst zwischen Browser- und Out-of-Browser-Anwendung unterscheiden. Erstere erhält zwar das Ereignis und ermöglicht auch den reinen Dateinamen zu ermitteln, aber schon der Zugriff auf den Pfad wird Ihnen verwehrt. Mit einer Out-of-Browser-Anwendung, deren Rechte erhöht wurden, haben Sie Zugriff auf den kompletten Pfad und damit auch auf die phy