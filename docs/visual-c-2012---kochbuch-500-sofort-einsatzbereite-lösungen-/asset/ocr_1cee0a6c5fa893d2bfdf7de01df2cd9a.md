# Test

Nach kurzer Ladephase sollten die Grafik und die neue Schriftart im Silverlight-Plugin angezeigt werden:

![](bbox=[0.12, 0.21, 0.55, 0.45])

# R142 Kommunikation zwischen Plugins realisieren

Enthält Ihre Webanwendung mehrere Silverlight-Plugins auf einer Seite, ist es manchmal sinnvoll, Daten zwischen diesen einzelnen Plugins auszutauschen. Genau für diesen Anwendungszweck bietet sich das lokale Messaging an, bei der Sie Daten zwischen einem LocalMessageSender-Objekt und einem LocalMessageReceiver-Objekt austauschen können

Ein kleines Beispiel demonstriert wie Sie die Verbindung aufbauen und Daten austauschen.

> HINWEIS: Sowohl Sender als auch Empfänger erzeugen Sie bitte innerhalb einer Solution!

# Den Sender programmieren

Der Server bzw. Sender initiiert die Verbindung und sendet eine Meldung an den Empfänger. Dieser antwortet auf die Nachricht. Der Datenaustausch erfolgt, wie nicht anders zu erwarten, asynchron.

# Oberfläche

Wir beschränken uns auf eine TextBox (die zu sendende Nachricht) und eine ListBox (zur Anzeige der ausgetauschten Meldungen).