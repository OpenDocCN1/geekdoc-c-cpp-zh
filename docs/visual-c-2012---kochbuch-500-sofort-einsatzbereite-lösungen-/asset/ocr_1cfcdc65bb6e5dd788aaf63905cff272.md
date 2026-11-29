# # R463 Die Browser-Kopfzeile zur Laufzeit ändern

Vielleicht ist Ihnen in den vielen Rezepten des vorliegenden Kapitels schon die trostlose Titelzeile des Browsers unangenehm aufgefallen:

![](bbox=[0.12, 0.22, 0.63, 0.31])

Über die Titel-Eigenschaft von Page-Objekts haben Sie die Möglichkeit, die Kopfzeile Ihren Wünschen anzupassen.

# ## BEISPIEL: Anzeige der Systemzeit:

```
protected void Button1_Click(object sender, EventArgs e)
{
    Page.Title = "Es ist jetzt " + System.DateTime.Now.ToString();
}
```

![](bbox=[0.12, 0.49, 0.65, 0.58])

# # R464 Einen Zeilenumbruch im Label-Control realisieren

Wenn die Funktionalität des Label-Controls auf den ersten Blick nicht ausreicht, der kann sich im Fundus der HTML-Programmierung bedienen. Fast alle HTML-Formatierungen lassen sich so zur optischen Gestaltung des Labels einsetzen.

# ## BEISPIEL: Zeilenumbrüche

```
Label1.Text = "Erste Zeile" + "<br>" +
                "Zweite Zeile" + "<br>" +
                "Dritte Zeile";
```

![](bbox=[0.12, 0.86, 0.3, 0.92])