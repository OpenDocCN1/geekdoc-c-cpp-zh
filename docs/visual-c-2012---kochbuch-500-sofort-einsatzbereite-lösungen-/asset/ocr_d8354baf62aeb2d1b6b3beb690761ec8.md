![](bbox=[0.114, 0.116, 0.722, 0.253])

Mit der ComboBox wählen wir zur Laufzeit die Assembly aus, mit dem Button starten wir die Berechnung.

# Quellcode

```
```csharp
using System.Windows.Forms;
using System.Reflection;
using System.IO;
...
public partial class Form1 : Form
```
```

Mit dem Laden des Formulars informieren wir uns zunächst, welche Assemblies zur Verfügung stehen und tragen deren Namen in die ComboBox ein. So können später jederzeit weitere Bibliotheken hinzugefügt werden.

```
```csharp
private void Form1_Load(object sender, EventArgs e)
{
    DirectoryInfo myDir;
    FileInfo[] myFiles;
    myDir = new DirectoryInfo(Application.StartupPath);
    myFiles = myDir.GetFiles("*.dll");
    foreach (FileInfo f in myFiles)
    {
        comboBox1.Items.Add(f.Name.Substring(0, f.Name.Length - 4));
        comboBox1.SelectedIndex = 0;
    }
}
```
```

Mit dem Klick auf den Button wird es ernst:

```
```csharp
private void button1_Click(object sender, EventArgs e)
{
}
```
```

Laden des Typs aus der gewünschten Assembly:

```
```csharp
Type typ = Assembly.LoadFrom(ComboBox1.Text + ".dll").GetType(ComboBox1.Text + ".Compute");
```
```

Instanz erstellen:

```
```csharp
object obj = Activator.CreateInstance(typ);
```
```

Methode abrufen (hier sehen Sie die Vorteile von Reflection):

```
```csharp
MethodInfo meth = typ.GetMethod("Calc");
```
```