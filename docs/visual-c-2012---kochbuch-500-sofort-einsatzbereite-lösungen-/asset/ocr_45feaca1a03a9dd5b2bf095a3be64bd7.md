```
private void Form1_Load(object sender, EventArgs e)
{
    String[] args = Environment.GetCommandLineArgs();
    foreach (string s in args)
        listBox1.Items.Add(s);
    }
}
```

# Test

Bevor Sie das Programm starten, sollten Sie über den Menüpunkt Projekt|Eigenschaften einige "Befehlszeilenargumente" vorgeben:

![](bbox=[0.11, 0.36, 0.88, 0.6])

![](bbox=[0.11, 0.62, 0.73, 0.78])

# R247 Tastaturbefehle senden

Geht es darum, Anwendungen zu steuern, die nicht automatisierbar oder anders steuerbar sind, bietet es sich an, mit dem SendKeys-Objekt Tastatureingaben durch den Bediener zu simulieren.