```
listBox1.Items.Add("UserName: " + SystemInformation.UserName);
listBox1.Items.Add("UserDomainName: " + SystemInformation.UserDomainName);
listBox1.Items.Add("UserInteractive: " +
SystemInformation.UserInteractive.ToString());
}
```

# BEISPIEL: Ausgabe der obigen Anweisungen

```
ComputerName: AS1
MachineName: AS1
Network: True
TerminalServerSession: False
UserName: Tom
UserDomainName: AS1
UserInteractive: True
```

Weitere Informationen über Nutzer und Gruppen, siehe

+   ▶ R204 Testen, ob Nutzer in einer Gruppe enthalten ist

# Environment Variablen auslesen

Nicht alle, aber viele Informationen über Betriebssystem etc. können Sie über die Environment-Variablen auslesen:

```
private void DtoolStripMenuItem5_Click(object sender, EventArgs e)
{
    foreach (DictionaryEntry de in Environment.GetEnvironmentVariables())
        listBox1.Items.Add(de.Key + " = " + de.Value);
}
```

# BEISPIEL: Ausgabe

```
Path = C:\Program Files\CodeGear\RAD Studio\5.0\bin;C:\Users\Public\Documen...
Temp = C:\Users\Tom\AppData\Local\Temp
TMP = C:\Users\Tom\AppData\Local\Temp
USERDOMAIN = C:\Windows
USERDOMAIN_ROAMINGPROFILE = C:\Users\Tom
USERNAME = Tom
... (truncated visible lines)
```