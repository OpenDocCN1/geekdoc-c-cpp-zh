3. Auslösen des Ereignisses im Subjekt innerhalb einer On...-Methode. Dabei werden eine Referenz auf die Subjekt-Klasse (*sender*) und eine Instanz der von *EventArgs* abgeleiteten Klasse (*e*) mit übergeben.

4. Definition eines *Update*-Eventhandlers für dieses Ereignis im Observer.

5. Verbinden des Observers mit dem Subjekt, d.h., Verbinden des Ereignisses mit dem Eventhandler. Diese Verbindung kann jederzeit wieder gelöst werden (Registrieren/ Deregistrieren).

Dank Multicast-Events dürfen sich mehrere Observer (bzw. deren Eventhandler) bei einem bestimmten Ereignis des Subjekts registrieren. Es sind nur geringe Code-Ergänzungen erforderlich, um weitere Ereignisse zu beliebigen Objekten (Subjekten) hinzuzufügen und diese in beliebigen anderen Objekten (Observern) zu behandeln.

In unserem Beispiel sind die Klassen *Form1* (bzw. *Form2*) und *CDaten* sowohl Subjekt als auch Observer.

Charakteristisch für das Observer-Pattern ist die lose Kopplung der Objekte, die jederzeit leicht wieder aufgelöst werden kann. Damit ist den gefürchteten zirkulären Referenzen der Näherboden entzogen, denn die miteinander interagierenden Objekte instanzieren sich nicht gegenseitig, sondern "belauschen" sich nur und reagieren entsprechend, die klassischen Methoden-Callbacks sind überflüssig geworden.

Mit wachsender Projektgröße macht sich der Mehraufwand an Schreibarbeit schnell bezahlt, als Lohn der Mühe winken Stabilität, Übersichtlichkeit und Erweiterbarkeit sowie das tolle Gefühl, auf den Höhen der OOP zu wandeln.