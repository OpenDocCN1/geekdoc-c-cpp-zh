# R29 Abschreibungen auf Monatsbasis berechnen

Das Finanzamt verlangt auch vom Freiberufler die Aufsplittung der Abschreibungskosten auf monatlicher Basis.

# Oberfläche

Die Abbildung zeigt einen Vorschlag für die Benutzerschnittstelle:

![](bbox=[0.11, 0.29, 0.71, 0.56])

# Quellcode

```
```csharp
public partial class Form1 : Form
{
    ...
}
```
```

Es sieht professioneller aus, wenn wir die Rückgabewerte der Funktion calcAbschreibung – anstatt in mehreren "lose herumflatternden" globalen Variablen – in einer Struktur kapseln, dabei sind abz die Abschreibungskosten im abzurechnenden Jahr, bw1 der Buchwert am 31.12. des Vorjahresjahrs und bw2 der Buchwert am 31.12. des abzurechnenden Jahres.

```
```csharp
private struct TAbschreibung
{
    public decimal abz, bw1, bw2;
}
```
```

Die an die Funktion calcAbschreibung zu übergebenden Parameter sind das Datum der Anschaffung dr, das abzurechnende Jahr jahr, der Anschaffungspreis netto und die jährliche Abschreibung in % apj:

```
```csharp
private TAbschreibung calcAbschreibung(DateTime dr, int jahr, decimal netto, decimal apj)
{
```
```