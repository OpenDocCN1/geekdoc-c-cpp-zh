**HINWEIS:** Das Observer-Pattern verlangt ein rigoroses Umdenken und die Abkehr von der Praxis der Vorgängerbeispiele, wo zunächst die Objekte im Bedienformular instanziiert wurden, um dann in den Eventhandlern der Bedienelemente (Buttons) die Methoden der Objekte aufzurufen.

Beide Auto-Objekte "beobachten" das Formular, d.h., sie werfen die vom Form-Objekt ausgelösten Ereignisse aus. Das sind im Wesentlichen die Bedienfunktionen, also z.B. Klick auf die Schaltfläche "Gabegeben" von Auto1.

**HINWEIS:** Charakteristisch für das Observer Pattern ist eine lose Kopplung der Objekte, die jederzeit wieder aufgelöst werden kann. Damit gibt es keine zirkulären Referenzen, denn die miteinander interagierenden Objekte instanzieren sich nicht gegenseitig, sondern "belauschen" sich nur und reagieren entsprechend.

Jedes CAuto-Objekt sorgt also selbst dafür, dass es neu gezeichnet wird! Dazu muss es allerdings von Form2 "beobachtet" werden, d.h., hier sind die Rollen von Subjekt und Observer vertauscht!

# Oberfläche

Die Programmoberfläche besteht aus dem Hauptformular Form1 (FormBorderStyle=FixedDialog) und dem randlosen Formular Form2 (FormBorderStyle=None). Nach außen hin wirken beide später wie ein einziges Formular, da Form2 später zum "nackten MDI-Child-Fenster" von Form1 gemacht wird.

![](bbox=[0.113, 0.571, 0.887, 0.914])