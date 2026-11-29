```
</body>
</html>
</xsl:template></xsl:stylesheet>
```

Speichern Sie die obigen Dokumente im Webverzeichnis. Setzen Sie die DocumentSource-Eigenschaft beider XML-Controls auf den Wert "~/.daten.xml". TransformSource weisen Sie jeweils die Namen der Transformationsdateien zu.

# Test

Zur Laufzeit dürfte sich Ihnen der folgende Anblick bieten:

![](bbox=[0.12, 0.31, 0.88, 0.72])

Wie Sie sehen, kann durch einfachen Austausch der Transformationsdateien ein gänzlich unterschiedliches Ergebnis erreicht werden (natürlich könnten Sie auch andere Filterbedingungen setzen und zum Beispiel nur die Namen ausgeben lassen, etc.).