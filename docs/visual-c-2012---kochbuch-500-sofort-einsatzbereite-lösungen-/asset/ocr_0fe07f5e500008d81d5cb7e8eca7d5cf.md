![](bbox=[0.121, 0.119, 0.762, 0.306])

# ## Bemerkungen

+   - Während das Überladen mehrere Versionen einer Methode innerhalb einer Klasse erlaubt, wird durch das Überschreiben eine geerbte Methode komplett oder teilweise ersetzt.

+   - Überladung wird beispielsweise verwendet, wenn eine Methode mehrere optionale Parameter besitzen soll. Die Auswahl unter Visual Studio fällt leicht, da die IntelliSense alle Überladungen und deren Signaturen anzeigt.

+   - Überschreibung kommt bei der Vererbung zum Einsatz. So kann eine Basisklasse die Implementierung einer Methode vorschreiben, die jedoch bei jeder Ableitung – trotz gleicher Signatur – eine unterschiedliche Aufgabe lösen soll. Dieses Verhalten ist als "Polymorphie" bekannt und gehört mit zu den zentralen OOP-Konzepten.

# ## R50 Aggregation und Vererbung gegenüberstellen

Jeder "richtige" Programmierer hat den Ehrgeiz, mit möglichst wenig Schreibarbeit auszukommen und möglichst viel von seinem Code wieder verwenden zu können. Voraussetzung dafür sind optimale Klassendiagramme, für die es unter dem Aspekt der Wiederverwendbarkeit bzw. Vererbung von Code zwei wesentliche Beziehungen gibt:

+   - Aggregation/Komposition

+   - Vererbung

Ob wir von Aggregation oder Komposition sprechen ist in diesem Zusammenhang unerheblich, denn die Komposition stellt lediglich die stärkere Form der Aggregation dar.

Unter Vererbung ist hier genau genommen die Implementierungsvererbung gemeint, denn die unter .NET ebenfalls mögliche Interfacevererbung erspart keinerlei Schreibarbeit.

> > **HINWEIS:** Sowohl Aggregation/Komposition als auch Vererbung verlangen eine spezifische Herangehensweise bei der Implementierung, die clientseitige Nutzung der Klasse ist aber identisch.