```
set { this._vorname = value; }
        }

        public string Nachname
        {
            get { return this._nachname; }
            set { this._nachname = value; }
        }

        public bool Student
        {
            get { return this._student; }
            set { this._student = value; }
        }

        public string Geburtstag
        {
            get { return this._geburt.ToShortDateString(); }
            set { this._geburt = Convert.ToDateTime(value); }
        }
    }
```

**HINWEIS:** Am übersichtlichsten ist es, wenn Sie obigen Code in einem separaten Klassenmodul CPerson.cs speichern, dessen Rahmencode Sie über das Menü Projekt|Klasse hinzufügen... erzeugen.

# Quellcode für Form1

```
public partial class Form1 : Form
    {
        ...
    }
```

Eine generische List mit den Daten sollte auf Klassenebene verfügbar sein:

```
private List<CPerson> Persons = new List<CPerson>();
```

Beim Laden von Form1 sind wichtige Vorbereitungen zu treffen:

```
private void Form1_Load(object sender, EventArgs e)
    {
    }
```

Die List mit einigen Personen-Objekten füllen:

```
Persons.Add(new CPerson("Maxehl", "Müller", "3.2.1953", false));
        Persons.Add(new CPerson("Siegbast", "Senf", "5.11.1981", true));
        Persons.Add(new CPerson("Tobalt", "Müller", "13.6.1979", true));
        Persons.Add(new CPerson("Wahnfried", "Wagner", "15.12.1975", true));
        Persons.Add(new CPerson("Susi", "Sorglos", "28.5.1973", false));
```