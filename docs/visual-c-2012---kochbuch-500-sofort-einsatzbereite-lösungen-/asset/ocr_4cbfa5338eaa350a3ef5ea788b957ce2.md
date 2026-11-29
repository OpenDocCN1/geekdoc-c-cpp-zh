# Bemerkung

Wie Sie die Navigationshistorie beim App-Ende abspeichern können, zeigt Ihnen das Rezept

+   ▶ R149 App-Zustände vor dem Programmende sichern

# R152 Informationen zwischen Seiten austauschen

Verfügt Ihre App über mehr als eine Seite, was meist der Fall sein wird, so stehen Sie zum einen vor der Aufgabe, einen Seitenwechsel zu realisieren, zum anderen müssen häufig auch Informationen an die aufgerufene Seite übergeben werden.

Wie Sie diese Aufgabe mit Hilfe der Methode OnNavigatedTo und deren Parameter e.Parameter realisieren können, zeigt Ihnen das Rezept

+   ▶ R151 Zwischen App-Seiten navigieren

Alternativ können Sie natürlich jederzeit auch globale statische Variablen nutzen, was jedoch nicht sehr elegant und übersichtlich ist.

# R153 Auflösungsabhängige Bild-Ressourcen einbetten

Vermutlich ist Ihnen die technische Entwicklung der letzten Zeit nicht verborgen geblieben und so werden Sie sicher auch den Trend zu immer größeren Bildschirmauflösungen verfolgt haben. Dies betrifft im Wesentlichen die sogenannten Tablets. Spitzenreiter ist derzeit das Nexus 10 von Samsung mit einer Auflösung von 2560x1600 Pixeln auf einer Fläche von 10 Zoll. Dagegen nehmen sich die aktuellen Auflösungen der Surface-Tablets von Microsoft mit gerade mal 1366x768 Pixeln auf fast 11 Zoll recht bescheiden aus. Gehen Sie jedoch davon aus, dass auch hier die Entwicklung weitergeht.

Wichtig ist an dieser Stelle nur, dass es Ihre App mit einer recht großen Bandbreite an Bildschirmauflösungen aufnehmen muss. Schwachpunkt dabei ist meist die Auflösung von Pixelgrafiken, die je nach Bildschirmauflösung schon recht stark skaliert werden müssen, um den gleichen Platz auf dem Display zu füllen. Bezogen auf obiges Beispiel müsste eine Grafik doppelt so große Abmessungen haben, um in der gleichen Größe dargestellt zu werden

Für diesen Fall haben die Microsoft-Entwickler vorgesorgt. So können Sie Ihre App für fast jeden Einsatzfall entsprechende Pixelgrafiken mitgeben. WinRT kümmert sich zur Laufzeit darum, welche Grafik zu welcher Bildschirmauflösung am besten passt. Allerdings müssen Sie sich in diesem Fall an gewissen Konventionen halten, was die Benennung der Grafiken anbelangt. Speichern Sie einfach mehrere Versionen der Grafik mit unterschiedlicher Auflösung, die der folgenden Namenskonvention folgen: