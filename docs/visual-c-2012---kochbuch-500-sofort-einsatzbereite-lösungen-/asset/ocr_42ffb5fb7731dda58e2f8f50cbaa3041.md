Je nach Abmessungen der beiden Matrizen und Anzahl der Prozessorkerne Ihres PCs wird es zu unterschiedlichen Ergebnissen kommen. Je größer die Matrizen sind, umso deutlicher ist der Leistungsunterschied zwischen der parallelen und der sequenziellen Version. Bei kleineren Matrizen ist die sequenzielle Version schneller, da hier der Overhead der parallelen Schleife die Vorteile der parallelen Abarbeitung wieder zunichte macht.

Die obige Abbildung bezieht sich auf einen PC mit drei Prozessorkernen.

# Bemerkungen

+   In unserem Beispiel wird nur die äußere Schleife parallelisiert, das ist in der Regel die beste Möglichkeit, die Vorteile der Parallellität zu maximieren.

+   Wir haben in unserem Beispielcode nur die einfachste Überladung der For-Methode verwendet, da wir die Iterationen weder abbrechen noch unterbrechen und auch keinen lokalen Zustand eines Threads beibehalten müssen. Der dritte Parameter dieser Überladung ist ein Delegat vom Typ Action<int>. Ein Action-Delegat gibt immer void zurück. Hier wird dieser Delegat mittels eines Lambda-Ausdrucks erstellt. Wollen Sie mehr Einfluss auf die Parallelitätsbene, so verwenden Sie eine der zahlreichen Überladungen von For.

+   Obiger Delegat verwendet einen einzelnen Übergabeparameter i, dessen Wert der aktuellen Iteration entspricht und von der Runtime bereitgestellt wird. Startwert ist der Index des ersten Elements des Segments der Quelle, die im aktuellen Thread verarbeitet wird.

+   Nachdem alle Threads abgearbeitet sind, gibt für ein System.Threading.Tasks.ParallelLoopResult-Objekt zurück, welches bestimmte Informationen speichert, z.B. ob die letzte Iteration vollständig ausgeführt wurde. Die Auswertung dieses Objekts kann nützlich sein, wenn Sie z.B. die Schleife manuell anhalten oder unterbrechen wollen. In unserem Beispielcode verwenden wir den Rückgabewert von For allerdings nicht.

+   Treten Ausnahmen in einem der Threads auf, wird eine System.AggregateException ausgelöst.

# R253 Client/Server-Anwendung mit zwei Projekten

Visual Studio unterstützt die komponentenbasierte Entwicklung u.a. dadurch, dass innerhalb einer Projektmappe auch Anwendungen bearbeitet werden können, die aus mehreren Komponenten (Projekten) bestehen.

Das vorliegende Rezept demonstriert dies anhand einer aus zwei Komponenten (Client und Server) bestehenden einfachen Anwendung:

+   ResServer kapselt eine Bitmap-Ressource

+   ResClient zeigt diese Bitmap an

Dabei kommt auch der in die Projekteigenschaften integrierte Ressourceneditor von Visual Studio zum Einsatz.