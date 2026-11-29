# # R115 Einfache Zeichnungen zur Laufzeit ausgeben

Dieses Rezept soll Ihnen einige Möglichkeiten der Grafikausgabe an einem recht einfachen Beispiel demonstrieren. Aufgabe ist die Darstellung einer Sinuskurve im Bereich 0 ... π, die Grafik soll abhängig von der Größe des Fensters skaliert werden.

# ## Oberfläche

```
```xml
<Window x:Class="Einfache_Zeichnung.Window1"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Window1" Height="300" Width="300">
    <StackPanel>
    </StackPanel>
</Window>
```
```

Zunächst ein "Miniatur-Toolbar":

```
```xml
<StackPanel Orientation="Horizontal">
    <Button Click="Button_Click">Test</Button>
</StackPanel>
<UniformGrid />
```
```

Wir geben die Grafik einmal in einem reinen Canvas aus:

```
```xml
<Canvas Width="100" Height="100" Name="canvas1" Background="AntiqueWhite"/>
```
```

Im Folgenden wird der Canvas in eine ViewBox eingefügt:

```
```xml
<Viewbox Stretch="Fill" Name="view1">
    <Canvas Width="100" Height="100" Name="canvas2" Background="Cornsilk">
    </Canvas>
</Viewbox>
<UniformGrid>
</StackPanel>
</Window>
```
```

# ## Quelltext

```
```csharp
public partial class Window1 : Window
{
```
```

Mit dem Klick auf den Button beginnen die Schwierigkeiten, altes mathematisches Schulwissen ist gefragt:

```
```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
```
```

Zunächst zeichnen wir die X-Achse:

```
```csharp
Line l1 = new Line();
l1.X1 = 0; l1.Y1 = 50;
```
```