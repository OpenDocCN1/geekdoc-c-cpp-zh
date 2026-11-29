# R352 Alle Unterverzeichnisse auflisten

Das vorliegende Rezept demonstriert, wie man mit der GetDirectories-Methode zu einem gegebenen Verzeichnis alle Unterverzeichnisse ermittelt und in einem DirectoryInfo-Array ablegen kann.

# Oberfläche

Ein Formular mit einer ListBox genügt uns.

# Quellcode

```
...
using System.IO;

public partial class Form1 : Form
{
    Die Anzeigeprozedur wird am einfachsten gleich im Konstruktorcode von Form1 aufgerufen:
    public Form1()
    {
        InitializeComponent();
        ListAllSubDirectories("c:\\", listBox1);
    }

    Der Anzeigeprozedur werden als Parameter das übergeordnete Verzeichnis (hier Root-Directory)
    und eine ListBox übergeben:
    public void listAllSubDirectories(string pfad, ListBox lb)
    {

        DirectoryInfo-Objekt erzeugen:
        DirectoryInfo myDir = new DirectoryInfo(pfad);

        Array zum Speichern der Unterverzeichnisse anlegen:
        DirectoryInfo[] myDirs;

        Unterverzeichnisse ermitteln und im Array ablegen:
        myDirs = myDir.GetDirectories();

        Unterverzeichnisse durchlaufen ...
        for (int i = 0; i < myDirs.Length; i++)
        ... und Verzeichnisnamen zur ListBox hinzufügen:
        lb.Items.Add(myDirs[i].Name);
    }
}
```