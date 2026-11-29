# Kleiner OOP-Crashkurs

Für den Newcomer – oder auch für den von der prozeduralen Programmierung kommenden Umsteiger – ist das Konzept der Objektorientierten Programmierung (OOP) durchaus gewöhnungsbedürftig und mit zahlreichen neuen Begriffen und Regeln verbunden.

Diese Rezepte-Serie soll den Einstieg erleichtern, sie beinhaltet mehrere Demoprogramme, die systematisch aufeinander aufbauen. Ziel ist eine verständliche Einführung in die Entwicklung eigener (benutzerdefinierter) Klassen unter C#, wobei etappenweise die folgenden zentralen Begriffe in den Mittelpunkt gerückt werden:

+   - Klassen und Objekte,
+   - Konstruktor und Destruktor,
+   - Eigenschaften,
+   - Vererbung und Polymorphie,
+   - Ereignisse,
+   - Microsoft Event Pattern.

Damit bei all dieser trockenen Materie der Spaß nicht zu kurz kommt, soll das Ganze als “Auto-rennen” grafisch in Szene gesetzt werden.

# R271 Klassen und Objekte verstehen

Wir wollen zunächst eine Klasse CAuto definieren, das ist gewissermaßen die “Konstruktionsvorschrift” für unsere Objekte. Später werden wir dann mit dieser Klasse zwei verschiedene Objekte (Auto1, Auto2) herstellen.