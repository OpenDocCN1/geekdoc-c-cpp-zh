# # R210 Die Registrierdatenbank verwenden

Auch wenn .NET mittlerweile andere Alternativen zur Registrierdatenbank zu bieten hat, dürfte diese noch lange im Gebrauch bleiben. Sei es, dass Sie bestehende Einträge auslesen müssen oder dass Sie einfach beim Umstellen vorhandener Programme nicht alles Know-how über Bord werfen wollen.

.NET bietet Ihnen mit den Klassen `Registry` und `RegistryKey` eine objektorientierte Schnittstelle, sodass Sie auf die Verwendung von API-Funktionen verzichten können.

**HINWEIS:** Vergessen Sie nicht, den Namespace `Microsoft.Win32` in Ihr Programm aufzunehmen, wenn Sie die beiden Klassen nutzen wollen.

# ## Registry-Unterstützung in C#

Für alle Hauptzweige des Registry-Baums bietet die `Registry`-Klasse eigene Eigenschaften, die ein `RegistryKey`-Objekt zurückgeben:

| Eigenschaft | Für den Zugriff auf ... |
|---|---|
| ClassesRoot | HKEY_CLASSES_ROOT |
| CurrentConfig | HKEY_CURRENT_CONFIG |
| CurrentUser | HKEY_CURRENT_USER |
| DynData | HKEY_DYN_DATA |
| LocalMachine | HKEY_LOCAL_MACHINE |
| PerformanceData | HKEY_PERFORMANCE_DATA |
| Users | HKEY_USERS |

# ### BEISPIEL: Zugriff auf den Baumzweig HKEY_CURRENT_USER realisieren

```
using Microsoft.Win32;
...
RegistryKey reg = Registry.CurrentUser;
...
```

Mit diesem Objekt können Sie dann etwas mehr anfangen, wie die folgenden Tabellen zeigen:

| Eigenschaft | Beschreibung |
|---|---|
| Name | ... der Name des jeweiligen Schlüssels. |
| SubKeyCount | ... die Anzahl der direkt untergeordneten Schlüssel. |
| ValueCount | ... die Anzahl der Werte in diesem Schlüssel. |