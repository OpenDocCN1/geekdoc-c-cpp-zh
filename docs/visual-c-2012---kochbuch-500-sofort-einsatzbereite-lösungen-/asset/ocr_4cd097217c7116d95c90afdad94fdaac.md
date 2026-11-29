![](bbox=[0.113, 0.117, 0.563, 0.283])

Der Versuch, die Anwendung trotz fehlerhafter Eingaben über die OK-Schaltfläche zu schließen, wird verhindert, wobei das Meldungsfenster alle Fehler auflistet:

![](bbox=[0.113, 0.362, 0.552, 0.528])

# R90 Eingaben validieren

Dieses Rezept zeigt Ihnen eine weitere Möglichkeit, wie Sie den Anwender Ihres Programms zu gültigen Eingaben zwingen können. In diesem Zusammenhang verdienen insbesondere die Causes-Validation-Eigenschaft der Steuerelemente und ihr Validating-Event Beachtung.

# Oberfläche

Wir benötigen drei TextBoxen für die Eingabe einiger Personendaten und zwei Buttons für das Abbrechen der Eingabe bzw. das Beenden des Programms.

Der folgende Hinweis ist besonders wichtig, weil sonst ein Verlassen des Programms bei ungültigen Eingaben unmöglich wird:

> HINWEIS: Setzen Sie die CausesValidation-Eigenschaft des Abbrechen-Buttons auf False!