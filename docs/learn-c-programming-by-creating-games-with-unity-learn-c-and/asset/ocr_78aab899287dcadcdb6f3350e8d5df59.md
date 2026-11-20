```
x = float.Parse(coordinates.Split(",")[0]);
y = float.Parse(coordinates.Split(",")[1]);
z = float.Parse(coordinates.Split(",")[2]);
playerPosition = new Vector3(x,y,z);
if (playersName == newName)
{
playerName = playersName;
}
SceneManager.LoadScene(lastLevel);
}
}
}
```

In the previous code, we do the same as in the function except that we create a conditional statement where we check that the name of the player for which we will display information, is the same as the one we are looking for. In that case, we load the corresponding scene.

Please modify the functions LoadData and SavaData as follows:

```
void SaveData()
{
//SaveData1();
//SaveData2();
//SaveData3();
// SaveData4();
//SaveData5();
SaveData6();
}
```