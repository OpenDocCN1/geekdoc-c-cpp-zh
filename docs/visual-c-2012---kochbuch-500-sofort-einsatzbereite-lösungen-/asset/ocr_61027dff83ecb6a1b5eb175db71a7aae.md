# # R274 Vererbung und Polymorphie anwenden

Die OOP unter C# gibt dem Programmierer noch weitaus mehr Trümpfe in die Hand, als wir sie bisher kennen gelernt haben. Nehmen wir spaßeshalber einmal an, dass auf unserer Rennstrecke nicht nur Autos, sondern auch Fahrräder unterwegs sind. Sicher wäre es möglich, eine neue Klasse CFahrrad zu definieren und dabei vom Prinzip her genauso vorzugehen, wie wir es bisher mit CAuto praktiziert haben.

Sehr schnell werden Sie aber feststellen, dass sowohl Autos als auch Fahrräder gleich lautende Eigenschaften (Farbe, Tacho) oder Methoden (Schneller, Bremsen) haben. Klar ist, dass trotz gleichen Namens diese Member für jede Klasse unterschiedlich zu implementieren sind. Das nennt man dann Polymorphie (Vielgestaltigkeit).

Ganz deutlich wird die Polymorphie, wenn Sie sich die Methode Zeichnen der CAuto-Klasse aus den Vorgängerrezepten betrachten. Auch für eine CFahrrad-Klasse hätte diese Methode den gleichen Namen, müsste aber völlig anders implementiert werden.

All diese Probleme können wir mit Vererbung elegant, übersichtlich und zeitsparend programmieren, d.h., wir bilden eine abstrakte Klasse CFahrzeug, in die wir all die Eigenschaften und Methoden hinein packen, die für die Nachkommen CAuto und CFahrrad gleichermaßen von Interesse sind. Die anderen (speziellen) Eigenschaften und Methoden können später in den Unterklassen hinzugefügt werden.

Für unser Beispiel brauchen wir außer der Formularklasse Form1 noch drei weitere Klassen: CFahrzeug, CAuto und CFahrrad.

# ## Klassendiagramm

Damit wir gleich zu Beginn das Endziel vor Augen haben, können wir uns zunächst einen Blick auf das angestrebte Klassendiagramm: