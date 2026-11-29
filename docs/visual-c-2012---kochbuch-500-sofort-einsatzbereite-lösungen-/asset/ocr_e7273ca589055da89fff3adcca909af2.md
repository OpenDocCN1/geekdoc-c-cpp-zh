Eine Abfrage für die WMIs zusammenstellen:

```
ManagementObjectSearcher Query = new ManagementObjectSearcher(
    "SELECT * FROM Win32_UserAccount WHERE Domain='" + Dns.GetHostName() + "'");
```

Ausgabe der Nutzer:

```
foreach (ManagementObject mo in Query.Get())
{
    nUser.Nodes.Add(mo["Name"].ToString() + " (" +
        mo["FullName"].ToString() + ")");
}
```

Jetzt noch die Gruppen abfragen:

```
Query = new ManagementObjectSearcher("SELECT * FROM Win32_Group WHERE Domain='" +
    Dns.GetHostName() + "'");
foreach (ManagementObject no in Query.Get())
{
    nGroups.Nodes.Add(mo["Name"].ToString() + " (" +
        mo["Description"].ToString() + ")");
}
```

# Test

Nach dem Programmstart werden bereits alle Nutzer und Gruppen im Baum angezeigt:

![](bbox=[0.115, 0.575, 0.785, 0.87])