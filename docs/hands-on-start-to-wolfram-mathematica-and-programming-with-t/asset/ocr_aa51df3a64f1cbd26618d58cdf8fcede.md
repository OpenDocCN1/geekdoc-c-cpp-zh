```
WordTranslation["enjeu", "French" -> All]
<|
English -> (stake, wager),
Spanish -> (interés, apuesta, estaca, poste, apostar),
Portuguese -> (participação, parte, aposta, estaca, poste, apostar, arriscar),
Japanese -> {杙, 枠, 棒代, 棒杭, 火刑, 賭け, 賭ける, 賭ける, 利害関係},
German -> {Bedeutung, Anteil, Einsatz, Pfahl, Wette, wetten}, Italian ->
{interesse, quota, posta, palo, picchetto, scommessa, scommettere}, Dutch ->
{belang, aandeel, inzet, paal, staak, weddenschap, wedden, verwedden},
Swedish -> (intresse, andel, insats, stake, påle, stolpe, vad, slå vad),
Latin -> (talea) |>
```

A related function, LanguageIdentify, can be used to identify the language for a particular word or phrase.

```
LanguageIdentify["enjeu"]
```

```
French
```

# Using Curated Data to Visualize Relationships

With a working knowledge of how the curated datasets work in Mathematica, it is possible to use the datasets to create visualizations and investigate relationships in groups of data. An introductory example in this chapter investigated the ratio of the number of cellular phones to the population of certain countries. The Table command can be used to construct a dataset of interest by having the iterator run through a list of symbolic values instead of numerical ones.

First, a list of all available countries is constructed.

```
listOfAllCountries = CountryData[All];
```