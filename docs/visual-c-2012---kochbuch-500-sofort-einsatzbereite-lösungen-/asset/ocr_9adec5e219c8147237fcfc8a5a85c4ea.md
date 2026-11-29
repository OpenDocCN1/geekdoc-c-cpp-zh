![](bbox=[0.11, 0.11, 0.76, 0.23])

# ## Bemerkung

Denken Sie an die Benutzerkontensteuerung, die Ihnen im Normalfall nur Standardbenutzer-Rechte einräumt. Weitere Details dazu, siehe vorhergehendes Rezept

+   - R204 Testen, ob Nutzer in einer Gruppe enthalten ist

Wie Sie höhere Rechte per UAC zuweisen, zeigt das Rezept

+   - R241 Erhöhte Berechtigungen erhalten

# ## R206 Die IP-Adressen des Computers bestimmen

Soll Ihr Programm über rudimentäre Netzwerkfähigkeiten (Remoting etc.) verfügen, ist meist auch die aktuelle IP-Adresse des Systems von Interesse. Ein kleines Beispiel zeigt, wie es geht.

# ## Oberfläche

Mehr als ein Windows Form und eine ListBox brauchen wir nicht für einen Test.

# ## Quelltext

```
using System.Net:

public partial class Form1 : Form
{
    ...
}

Mit dem Laden des Formulars füllen wir auch die ListBox mit allen gefundenen IP-Adressen:
private void Form1_Load(object sender, EventArgs e)
{
    listBox1.Items.Add("Host: " + Dns.GetHostName());
    foreach (IPAddress ip in Dns.GetHostEntry(Dns.GetHostName()).AddressList)
        listBox1.Items.Add(ip);
}
}
```