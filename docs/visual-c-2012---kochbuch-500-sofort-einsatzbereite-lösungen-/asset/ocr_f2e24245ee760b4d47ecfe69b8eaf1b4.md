# # R161 Die Modern UI-Live Tiles ansteuern

Auf gestandene Desktop-Anwendungsprogrammierer wartet hier eine echte Neuerung: statt statischer Desktop-Symbole bieten Apps die Möglichkeit, zeitgesteuert zusätzliche Inhalte in der zugehörigen App-Kachel darzustellen. Dies können neben ganz normalen Text auch Grafiken sein. Nicht genug der Flexibilität, auch die Größe der Kacheln (quadratisch, rechteckig) auf dem Desktop ist steuerbar.

![](bbox=[0.112, 0.272, 0.572, 0.432])

Welche Kachelvorlagen noch möglich sind, zeigt die folgende Seite:

LINK: http://msdn.microsoft.com/de-de/library/windows/apps/hh761491.aspx

Doch diese Flexibilität hat auch ihre Tücken: Es wird sich kaum jemandem erschließen, warum zum Beispiel die Kachel für die Kontakte mit wechselnden Inhalten daherkommen muss. Vielleicht, um etwas mehr Leben auf den Desktop zu bringen, oder nur um ein paar bunte Bilder durch die Gegend zu "schubsen". Gleiches trifft auf die News zu, wo andauernd ein und dasselbe Bild mal größer und mal kleiner dargestellt wird.

> > **HINWEIS:** Hier hilft nur eins: Abschalten der Kachelaktualisierung, um nicht "des Wahnsinns fette Beute" zu werden.

Abgesehen von diesen Negativbeispielen aus dem Hause Microsoft gibt es sicher genug Anwendungen, wo es angebracht ist, den Nutzer auch auf dem Modern UI-Desktop darüber zu informieren, dass zum Beispiel eine neue E-Mail eingegangen ist, die Schwiegermutter zu Besuch kommt, etc.

In unserem Beispiel wollen wir Ihnen zeigen, wie Ihre App Inhalte (Text und Grafik) auf der Kachel ändert.

> > **HINWEIS:** Wir gehen nicht auf zeitgesteuerte Aktualisierungen von Webinhalten etc. ein, dies würde zu weit führen und umfangreichere Ausführungen erfordern, die nicht Gegenstand dieses Buches sind.