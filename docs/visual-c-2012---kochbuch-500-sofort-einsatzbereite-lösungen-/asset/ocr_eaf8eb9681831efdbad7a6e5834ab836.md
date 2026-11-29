Im oberen Teil des Designers sehen Sie den grafischen Editor, im unteren Teil den XAML-Editor, dem wir uns nachfolgend zuwenden wollen.

> HINWEIS: Im Unterschied zu den Windows Forms werden die Oberflächen in WPF sprachneutral mittels XAML-Code beschrieben, weitere Details zu dieser recht umfangreichen Thematik finden Sie in unserem Buch [Visual C# 2012 – Grundlagen und Profiwissen].

Erweitern Sie den bereits im Editor vorhandenen Code um die im Folgenden fett gedruckten XAML-Anweisungen:

```
<UserControl x:Class="ElementHost_Bsp.UserControl1"
    ...
    d:DesignHeight="300" d:DesignWidth="300">
    <Canvas Width="300" Height="300">
        <Image Source="uhr.png" Width="300" Height="300" />
        <Line X1="150" Y1="25" X2="150" Y2="150" Width="300" Stroke="Black"
            Height="300">
            <Line.RenderTransform>
                <RotateTransform x:Name="sec" CenterX="150" CenterY="150" Angle="0" />
            </Line.RenderTransform>
        </Line>
        <Line X1="150" Y1="30" X2="150" Y2="150" Width="300" Stroke="Black" Height="300"
            StrokeThickness="7">
            <Line.RenderTransform>
                <RotateTransform x:Name="min" CenterX="150" CenterY="150" Angle="0" />
            </Line.RenderTransform>
        </Line>
        <Line X1="150" Y1="60" X2="150" Y2="150" Width="300" Stroke="Black"
            Height="300" StrokeThickness="7">
            <Line.RenderTransform>
                <RotateTransform x:Name="hour" CenterX="150" CenterY="150" Angle="0" />
            </Line.RenderTransform>
        </Line>
    </Canvas>
</UserControl>
```

An dieser Stelle nur soviel zum Code: Aufbauend auf einem Layout-Element (<Canvas>) fügen wir ein Image sowie drei Line-Elemente hinzu. Letztere verfügen über eine RotTransformation, die wir zur Laufzeit anpassen wollen.

Der Code für unser WPF-UserControl:

```
...
using System.Windows.Threading;
using System.ComponentModel;
...
```