
We declare an array of strings made of two strings: the value of the variable score (that will be converted to a string), and the value of the variable playersName (Patrick). We then use the function string.Join to create a string that will include the value of the variables and separated by a pipe sign (for example Finally, we write a message that indicates that we have saved the data.

Now that we have written the code to save the data, we can create a function that will read this data, bearing in mind that the data is written in the format

Please add the following function to the script:

```
void LoadData3()
{
string dataRead = File.ReadAllText(Application.dataPath +
"/gameData.txt");
string[] multiDataLoaded = dataRead.Split("|");

int newScore = int.Parse(multiDataLoaded[0]);
string newName = multiDataLoaded[1];
print("Data Loaded: score ==" + newScore + ", Name=" + newName);
}
```

In the previous code:

We read the content of the file, and save the data read inside the variable called

We then use the Split function to split the string variable so that each of the strings found around the | sign within, are saved as part of a string array called. In other words, if we had the data test1|test2 in the file, we would create an array that includes two elements: test1. Since the array now includes two elements, the first element (at the rank 0) is saved in the variable while the second element (at the rank 1), is saved in the variable. Finally, we display the data that has been loaded (i.e., the score and the name).

We just need to modify the code in the functions SaveData and LoadData now (new code in bold):

```
void SaveData()
{
//SaveData1();
//SaveData2();
SaveData3();
}
void LoadData()
{
//LoadData1();
//LoadData2();
LoadData3();
}
```

You can now save your code, check that it compiles properly and play your scene. Click once on the Game view and then press, successively the letters S and You should see the following messages in the Console window:

Saving complete
Data Loaded: score =30, Name=Patrick

## Saving multiple Data for several players

In the previous section, we have managed to save multiple data for one user; following from this, we will use a similar technique to save multiple data for several users.

Please open the script and add the following code:

```
void SaveData4()
{
string multipleData = "Patrick|2*Mary|3";
File.WriteAllText(Application.dataPath +
"/gameData.txt", ""+multipleData);
print("Saving complete");
}
```

We create a new string variable that includes information about two players; the * sign is used to separate each user, and the | sign is used to separate every information about each user. So, in this example, the first player has the data Patrick and

We then write this data to the file

Finally, we write a message in the Console window that specifies that the saving is complete.

Next, we need to create a function that will read the content that we have just written in the file.

Please add the following function to the script:

```
void LoadData4()
{
string dataRead = File.ReadAllText(Application.dataPath +
"/gameData.txt");
string newRecord;
for (int i = 0; i < 2; i++)
{
newRecord = dataRead.Split("*")[i];
print("Record " + i + ": name=" + newRecord.Split("|")[0] + "score=" + newRecord.Split("|")[1]);
}
}
```

In the previous code:

We create string variable called dataRead and store the content of the data read in the file gameData in that variable.

We create a new variable called

We then create a loop that will make it possible to go through the data of the 2 users included in the file (i.e., Patrick and

We record the data related to each player in the variable newRecord by using the function Split.

Then, for each individual (using the variable we extract the corresponding name and score.

We just need to modify the code in the functions SaveData and LoadData now (new code in bold):

```
void SaveData()
{
//SaveData1();
//SaveData2();
//SaveData3();
SaveData4();
}
void LoadData()
{
//LoadData1();
//LoadData2();
//LoadData3();
LoadData4();
}
```

You can now save your code, check that it compiles properly and play your scene.
Click once on the Game view and then press, successively the letters S and
You should see the following messages in the Console window:

Saving complete
Record 0: name=Patrick score=2
Record 1: name=Mary score=3

### Saving Multiple Data (Continued)

In the previous section, we have seen how we could save multiple records in one file so that information such as name and score can be stored and retrieved easily for each player. In this section, we will expand on this principle, and add ways to facilitate and clarify the data we want to access using constant variables instead of indexes, that can be misinterpreted.

Please add this code at the beginning of the class:

```
const int PLAYER_NAME = 0;
const int PLAYER_POSITION = 1;
const int PLAYER_SCORE = 2;
const int PLAYER_LAST_LEVEL = 3;
const int PLAYER_DIFFICULTY_LEVEL = 4;
Vector3 playerPosition;
string playerName;
```

In the previous code, we declare constants that will be used to access the player's name, position, score, last level, or difficulty level, along with the position of the player (a vector) and the name of the player.

Please add this code, just after the code that you have just typed

```
public GameObject playerCharacter;
```

In the previous code, we declare a public variable of type as we will instantiate an object at the position stored in the file, as you would instantiate the player at its previous position as s/he resumes the game.

Add this function to the script:

```
void SaveData5()
{
string multipleData = "Patrick|2,1,2|100*Mary|5,1,1|100";
File.WriteAllText(Application.dataPath +
"/gameData.txt",""+multipleData);
print("Saving complete");
}
```

In the previous code: We create three records this time, each with three types of information: a name, a set of 3 coordinates (i.e., the position of the player), and a number (the score).
We then save this information in the file
Finally, we write a message to specify that the saving is complete.

Now, let's create the function that will read this information:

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
int score = int.Parse(newRecord.Split("|")[PLAYER_SCORE]);
}
}
```

Please add the following code within the loop, just after the code that you have already typed previously:
float x,y,z;

```
x = float.Parse(coordinates.Split(",")[0]);
y = float.Parse(coordinates.Split(",")[1]);
z = float.Parse(coordinates.Split(",")[2]);
Vector3 newPosition = new Vector3(x,y,z);
```

In the previous code:

We create three float variables x,y and z that correspond to the coordinates of the player.
We then read the variable called coordinates which is in the format data1, data2, to extract each coordinate at the index 0 (for x), 1 (for y) and 2 (for z).

Finally, we create a new vector of type Vector3 using these 3 coordinates.

Finally, please add this code within the loop:

```
print("Players Name=" + playersName);
print("New Position=" + newPosition);
print("Current Score = " + score);
GameObject t = Instantiate(playerCharacter, newPosition, Quaternion.identity);
t.name = playersName;
```

In the previous code:

We print information about the player (name, position and score).
We create a new GameObject at the position defined earlier.
We also set the name of this object to the name of the player.

Before we can use this new code, we just need to do two things:
modify the function LoadData and SaveData, then create an object that will be used to represent the player at its new position.

Please modify the code in the functions SaveData and LoadData now (new code in bold):

```
void SaveData()
{
//SaveData1();
//SaveData2();

//SaveData3();
// SaveData4();
SaveData5();
}
void LoadData()
{
//LoadData1();
//LoadData2();
//LoadData3();
//LoadData4();
LoadData5();
}
```

You can now save your code, check that it compiles properly and play your scene.

Now, we just need to create a new object that will be used to represent the player, so please do the following:
