# Test

Nach dem Programmstart dauert es einige Sekunden, bevor in der ListBox die gesuchten Dateien erscheinen. Die ganze Zeit über ist die Oberfläche bedienbar, da die Suche im Hintergrund-Thread ausgeführt wird.

# R127 Das User-Interface aus dem Task aktualisieren

Neben der im vorherigen Rezept gezeigten Lösung, das User-Interface am Ende eines Task zu aktualisieren, ist meist auch die kontinuierliche Anzeige von Daten aus dem Task heraus notwendig. Die Lösung in diesem Fall: Sie erstellen einen weiteren Task, der im Context der WPF-Oberfläche läuft.

# Oberfläche

Ein einfaches Fenster mit einer Schaltfläche und einer ListBox:

```
<Window x:Class="Task_Ende.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350" Width="525">
    <DockPanel>
        <Button DockPanel.Dock="Top" Content="Start" Height="23" Name="button1"
            Click="button1_Click" />
        <ListBox Name="listBox1" />
    </DockPanel>
</Window>
```

# Quelltext

Einbinden der Namespace:

```
using System.Threading;
using System.Threading.Tasks;
...
private void button1_Click(object sender, EventArgs e)
{
}
```

Zunächst ermitteln wir das TaskScheduler-Objekt für die Oberfläche:

```
var uiSched = TaskScheduler.FromCurrentSynchronizationContext();
```

Ganz nebenbei benötigen wir noch einen CancellationToken (eigentlich brauchen wir ihn nicht, die Parameterliste für das Erzeugen eines Task mit vorgegebenem TaskScheduler erfordert jedoch diese Angabe):

```
var token = Task.Factory.CancellationToken;
```