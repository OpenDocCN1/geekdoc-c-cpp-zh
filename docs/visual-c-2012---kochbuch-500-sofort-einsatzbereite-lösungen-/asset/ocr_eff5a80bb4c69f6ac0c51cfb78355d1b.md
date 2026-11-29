# Test

![](bbox=[0.11, 0.16, 0.5, 0.33])

# R313 Auf einzelne GIF-Frames zugreifen

Im vorhergehenden Rezept haben wir eine Möglichkeit aufgezeigt, wie Sie als Programmierer die einzelnen Frames einer animierten GIF-Datei auslesen können, um zum Beispiel eine Animation zu realisieren. Allerdings haben Sie mit den o. g. Mitteln keinen Zugriff auf einen beliebigen Frame und Sie können auch nicht die Anzahl der Frames bestimmen.

Verantwortlich für diese Aufgaben ist ein FrameDimension-Objekt, dessen Konstruktor übergeben Sie die GUID der FrameDimensionsList des gewählten Bildes.

# BEISPIEL: Abrufen eines FrameDimension-Objekts

```
FrameDimension fdim = new FrameDimension(img.FrameDimensionsList[0]);
```

> HINWEIS: Über die FrameDimensionsList werden die einzelnen Frames bzw. verschiedenen Auflösungen des Bildes von .NET verwaltet.

Unser Beispielprogramm zeigt, wie Sie auf einzelne Frames zugreifen können.

# Oberfläche

Ein Windows Form und ein TrackBar. Fügen Sie zusätzlich eine GIF-Grafik in die Projekt-ressourcen ein.

# Quelltext

Möchten Sie einzelne Frames wiedergeben (zum Beispiel durch Verschieben eines TrackBars), brauchen Sie neben der Anzahl der Frames auch eine Möglichkeit, den aktuellen Frame zu setzen. In beiden Fällen hilft Ihnen das o. g. FrameDimensions-Objekt weiter.