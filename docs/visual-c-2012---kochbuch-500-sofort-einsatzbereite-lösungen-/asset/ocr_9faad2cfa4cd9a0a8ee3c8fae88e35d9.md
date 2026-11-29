```
Farbänderung:
Panel1.Attributes.Add("onmouseout", "this.style.backgroundColor='#8F8F8F'");
Panel1.Attributes.Add("onmouseover", "this.style.backgroundColor='#7FFF00'");
Ändern der Grafik:
Image1.Attributes.Add("onmouseout", "this.src='maus863.png'");
Image1.Attributes.Add("onmouseover", "this.src='maus866.png'");
}
}
```

# Test

Bewegen Sie die Maus über das Panel, wird die Hintergrundfarbe geändert:

![](bbox=[0.12, 0.37, 0.64, 0.47])

Bewegen Sie die Maus über das Image, ändert sich die angezeigte Grafik:

![](bbox=[0.12, 0.52, 0.85, 0.64])

# R469 Server Controls zur Laufzeit erzeugen

Nicht in jedem Fall steht schon zur Entwurfzeit der Anwendung das endgültige Aussehen fest. Wie auch bei den Windows Forms ist es häufig wünschenswert, erst zur Laufzeit Controls zur Anwendung hinzuzufügen und dynamisch mit Ereignismethoden zu verknüpfen.

Unser Beispielprogramm erstellt zur Laufzeit 10 Buttons und verknüpft diese mit einer gemeinsamen Ereignismethode.

# Oberfläche

Fügen Sie dem Web Form ein PlaceHolder-Control und eine ListBox hinzu: