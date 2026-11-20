We create three records this time, each with three types of information: a name, a set of 3 coordinates (i.e., the position of the player), and a number (the score).
We then save this information in the file
Finally, we write a message to specify that the saving is complete.

Now, lets create the function that will read this information:

Please add the following function to the script:

```
void LoadData5()
{
string dataRead = File.ReadAllText(Application.dataPath +
"/gameData.txt");

string newRecord;
for (int i = 0; i < 2; i++)
{
newRecord = dataRead.Split("*")[i];
string playersName = newRecord.Split("|")[PLAYER_NAME];
string coordinates = newRecord.Split("|")[PLAYER_POSITION];
int score = int.Parse (newRecord.Split("|")[PLAYER_SCORE]);
}
}
```

Please add the following code within the loop, just after the code that you have already typed previously:
float x,y,z;