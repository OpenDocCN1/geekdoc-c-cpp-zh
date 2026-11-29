![](bbox=[0.112, 0.113, 0.768, 0.447])

# ## Bemerkungen

+   - Die in diesem Rezept praktizierte Ereignisprogrammierung weicht etwas von der von Microsoft empfohlenen Konvention ab, dürfte aber dafür umso einfacher verständlich sein. In R277 wird das gleiche Beispiel noch einmal unter strenger Beachtung der Regeln des *Microsoft Event Pattern* demonstriert.

+   - Im folgenden Rezept R276 zeigen wir anhand des Observer-Pattern einen allgemeineren Ansatz zur Modellierung dieses Beispiels.

# ## R276 Ein Entwurfsmuster umsetzen

Aufgrund ihres Facettenreichtums kann man OOP nicht erlernen, sondern man kann sie sich nur schrittweise durch praktische Experimente erschließen.

Jeder, der ernsthafte Software entwickeln will, sollte sich früher oder später mit den so genannten "Entwurfsmustern" (Design Pattern) auseinandersetzen. Eines der bedeutendsten Pattern ist das Observer-Pattern. Es liefert die Grundlage für das .NET-Ereignismodell. Ziel ist eine maximale Entkopplung der Objekte, der Nachrichtenaustausch erfolgt ausschließlich ereignisgesteuert.

Am Observer Pattern des vorliegenden Beispiels sind drei Objekte *Form2*, *Auto1* und *Auto2* beteiligt. Das Startformular *Form1* gehört selbst nicht zum Observer-Pattern! Seine Aufgabe ist die Instanzierung aller am Observer-Pattern beteiligten Objekte (*Form2*, *Auto1* und *Auto2*), sowie die Registrierung bzw. Deregistrierung aller benötigten Eventhandler bei den entsprechenden Ereignissen.