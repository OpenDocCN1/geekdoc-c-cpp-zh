```
namespace Ribbon_8sp
{
 public partial class MainWindow : RibbonWindow
 {
 public MainWindow()
 {
 InitializeComponent();
 }
 }
```

Mit dem Laden des Fensters füllen wir die beiden Ribbon-Galleries:

```
for (int i = 0; i < 10; ++i)
{
 RibbonGalleryCategory1.Items.Add("Zeile " + i.ToString());
}
for (int i = 0; i < 6; ++i)
{
 RibbonGalleryCategory2.Items.Add("Zeile " + i.ToString());
}
```

Ein paar Inhalte für das Anwendungsmenü erzeugen:

```
DateiList1.Items.Add("Kündigung Müller.doc");
DateiList1.Items.Add("Kündigung Maier.doc");
DateiList1.Items.Add("Kündigung Lorenz.doc");
DateiList1.Items.Add("Kündigung Schmidt.doc");
DateiList1.Items.Add("Kündigung Heinze.doc");
DateiList1.Items.Add("Kündigung Koch.doc");
DateiList1.Items.Add("Kündigung Walter.doc");
DateiList1.Items.Add("Kündigung Gewinnus.doc");
}
```

Reaktion auf eine Auswahl:

```
private void RibbonGallery_SelectionChanged(object sender,
 RoutedPropertyChangedEventArgs<object> e)
{
 MessageBox.Show(e.NewValue.ToString());
}
}
```

# Test

Nach dem Start sollte sich Ihnen folgende Ansicht präsentieren:

![](bbox=[0.115, 0.72, 0.9, 0.93])