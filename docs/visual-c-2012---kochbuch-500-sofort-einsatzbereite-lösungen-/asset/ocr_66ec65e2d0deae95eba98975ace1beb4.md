```
Dim oServiceManager As Object
oServiceManager = CreateObject("com.sun.star.ServiceManager")
CreateInstance = oServiceManager.createInstance(strServiceName)
End Function
```

Im Konstruktor erstellen wir das zentrale ServiceManager-Objekt:

```
Public Sub New()
    oStarOffice = CreateObject("com.sun.star.ServiceManager")
End Sub
End Class
```

# Kompilieren

> HINWEIS: Kompilieren Sie abschließend die Klassenbibliothek um die gewünschte Assembly zu erstellen.

# C#-Anwendungsprogramm

Damit endet auch schon unser kurzer Ausflug in die VB-Regionen und wir kehren wieder zu unserer vertrauten Programmiersprache zurück.

# Einbinden der VB-Assembly

Wählen Sie in der Solution das C#-Projekt und fügen Sie eine Referenz auf die oben erstellte VB-Klassenbibliothek hinzu (Verweis hinzufügen|Projekte).

![](bbox=[0.123, 0.602, 0.852, 0.862])

Nachfolgend kommen wir schon in den Genuss der vollen Funktionalität unserer Assembly, wir müssen den Namespace nur noch importieren.