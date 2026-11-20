In the fragment we create a new set of data to save. In here we create a number of characters. The ParameterData settings in the Inspector panel in the editor will make modifications to the data being saved.

| Players | 5 |
| Min Range | 3 |
| Max Range | 10 |

The data here turns into settings to be saved in the data.

```
{
"Characters": [
{
"Name": "FaFa",
"HitPoints": 9,
"Defense": 5,
"Offense": 9
},
{
"Name": "MaFa",
"HitPoints": 8,
"Defense": 9,
"Offense": 8
},
{
"Name": "LaLa",
"HitPoints": 4,
"Defense": 8,
"Offense": 3
},
{
"Name": "MaMa",
"HitPoints": 8,
"Defense": 3,
"Offense": 3
},
{
"Name": "LaDa",
"HitPoints": 7,
"Defense": 9,
"Offense": 7
}
],
"Town": "Someville",
"players": 5
}
```

Characters are saved and written to a Data.json file in the Chapter 8 Unity Project directory. When the file is first opened it’ll be a long unbroken stream of text. In Visual Studio you can reformat the Json file into what is seen above. If the [Serializable] tag is left out, then the array of characters gets omitted from being written to the data file being saved.