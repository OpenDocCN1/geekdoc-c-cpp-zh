![](bbox=[0.112, 0.115, 0.498, 0.428])

**HINWEIS:** Beim Gegenüberstellen der drei Varianten werden Sie merken, dass der Verzicht auf DoEvents (Variante 1) noch mit einem weiteren Nachtteil behaftet ist: So ist es unmöglich, das Programm während des Schleifendurchlaufs zu beenden.

# # R263 Eine Pause realisieren

Einen Delay-Befehl werden Sie unter C# vergeblich suchen, und das ist auch gut so, schließlich ist Windows ein Multitasking-System.

Wir zeigen in diesem Rezept zwei Varianten, mit denen Sie sich helfen können:

+   - Sie verwenden eine Hilfsprozedur delay(zeit) mit einer DoEvents-Schleife. Die DoEvents-Anweisung ermöglicht anderen Anwendungen (auch einem Timer oder weiterem Thread Ihrer Anwendung), ihre "Tätigkeit" fortzusetzen. Sollten Sie diese Anweisung weglassen, "steht" der Rechner für die angegebene Zeit.

+   - Alternativ können Sie auch die Thread.Sleep-Methode verwenden. Ihre Anwendung ist für einige Sekunden in den Tiefschlaf versetzt und benötigt überhaupt keine Rechenzeit mehr. Allerdings lässt sich die Anwendung nicht mehr bedienen, der gesamte Prozess, und dazu gehören auch alle Funktionen der Oberfläche, "schläft".

# ## Oberfläche

Zwei Buttons und eine ListBox für die Statusanzeige genügen.