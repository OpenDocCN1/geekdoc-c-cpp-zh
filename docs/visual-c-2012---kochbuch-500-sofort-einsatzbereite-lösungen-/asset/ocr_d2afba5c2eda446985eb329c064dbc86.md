```
this.InitializeComponent();
this.Suspending += OnSuspending;
...
```

HINWEIS: Nutzen Sie obige Methode, dürfen Sie den Wert RequestedTheme in der Datei App.xaml nicht setzen.

# Test

Starten Sie die App und wechseln Sie das Theme per ComboBox-Auswahl. Nach dem Neustart sollte die Einstellung dauerhaft erhalten bleiben.

# Bemerkung

Alternativ kann die Einstellung auch unter ApplicationData.Current.RoamingSettings gespeichert werden, in diesem Fall steht die Einstellung auch auf allen anderen Geräten mit gleichem Konto zur Verfügung.

# R155 Die Windows-Kontakt-Liste verwenden

Windows 8 bietet eine zentrale Kontaktliste, in der die Daten verschiedener Konten (Hotmail, Google-Mail etc.) zusammengeführt sind. Was liegt näher, als sich aus Ihrer App in diesem reichhaltigen Fundus zu bedienen, auf diese Weise ersparen Sie dem Nutzer eventuell die mühsame Recherche bei eigenen Eingaben (Telefonnummern, E-Mail-Adressen) in Ihrer App.

![](bbox=[0.12, 0.62, 0.88, 0.925])