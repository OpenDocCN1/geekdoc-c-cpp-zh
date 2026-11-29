Wie Sie sehen, ist die Verwendung recht einfach. Es sind lediglich einige Grundregeln zu beachten:

+   - Die Betreffzeile (subject) ist mit einem Fragezeichen "?" von der Adressangabe zu trennen.
+   - Alle weiteren Optionen sind mit einem "&" voneinander zu trennen.
+   - Zeilennumbrüche in der Textangabe können Sie mit der Kombination "%0A" realisieren.
+   - Leerzeichen in der Adressangabe können Sie mit "%20" einfügen.

# Test

Tragen Sie obige Anweisungen in das Programm ein und klicken Sie auf die Start-Schaltfläche:

![](bbox=[0.117, 0.337, 0.883, 0.632])

# R189 E-Mails mit dem integrierten Mail-Client versenden

Der Ablauf für das Senden einer E-Mail in Windows Forms-Anwendungen entspricht der Vorgehensweise bei ASP.NET-Anwendungen (siehe Kapitel 16). Wir wollen deshalb die theoretischen Grundlagen nicht erneut auswalzen, sondern mit einem kleinen Beispielprogramm die Umsetzung für Windows Forms-Anwendungen demonstrieren.

# Oberfläche

Ein Windows Form, drei TextBoxen (Empfänger, Betreff, Nachricht), einige Labels für die Beschriftung sowie ein Button genügen: