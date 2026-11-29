```
```csharp
else if (p_weight > 0) weight = "a very light ";
text += weight;

if (p_category == "Weapon") text += "weapon";
else if (p_category == "Armor") text += "armor item";
else if (p_category == "Necklace") text += "necklace";
else if (p_category == "Ring") text += "ring";
else text += p_category.ToLower() + " item";

if (p_attacknumdice != 0)
{
    text += ", attacks at " + p_attacknumdice.ToString()
        + "D" + p_attackdie.ToString()
        + " (" + p_attacknumdice.ToString() + " - "
        + (p_attackdie * p_attacknumdice).ToString()
        + " damage)";
}

if (p_defense != 0)
    text += ", adds " + p_defense.ToString() +
        " armor points";

string fmt = "+#;-#;";
if (p_buffStr != 0)
    text += ", " + p_buffStr.ToString(fmt) + " STR";

if (p_buffDex != 0)
    text += ", " + p_buffDex.ToString(fmt) + " DEX";

if (p_buffSta != 0)
    text += ", " + p_buffSta.ToString(fmt) + " STA";

if (p_buffInt != 0)
    text += ", " + p_buffInt.ToString(fmt) + " INT";

if (p_buffCha != 0)
    text += ", " + p_buffCha.ToString(fmt) + " CHA";

return text + ".";
}
```
```