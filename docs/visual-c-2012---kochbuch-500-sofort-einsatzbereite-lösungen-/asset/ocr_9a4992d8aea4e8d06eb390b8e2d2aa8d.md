![](bbox=[0.116, 0.116, 0.715, 0.505])

Damit ist zunächst das Datenmodell mit zwei Entitäten erzeugt und wir können uns der Web-Schnittstelle zuwenden.

# ## Erstellen des WCF Data Service

Fügen Sie über den Projektmappen Explorer dem ASP.NET-Testprojekt (Kontextmenü Hinzufügen|Neues Element hinzufügen) einen WCF Data-Service hinzu.

![](bbox=[0.116, 0.675, 0.4, 0.705])

Öffnen Sie nachfolgend die Datei WcfDataService1.svc.cs und nehmen Sie folgende Änderungen vor:

Wir "zapfen" das gewünschte Entity-Modell an:

```
```csharp
public class WcfDataService1 : DataService<NorthwindEntities>
{
    public static void InitializeService(DataServiceConfiguration config)
    {
```
```

Hier bestimmen wir, welche Entitäten wir freigeben und welche Zugriffsrechte erteilt werden:

```
```csharp
config.SetEntitySetAccessRule("Customers", EntitySetRights.All);
```
```