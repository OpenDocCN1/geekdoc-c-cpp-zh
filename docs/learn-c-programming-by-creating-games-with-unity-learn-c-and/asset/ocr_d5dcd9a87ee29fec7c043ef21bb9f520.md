# Using JSON and XML for more complex data

So, in the last section, we have seen how it is possible to store and read multiple data from multiple users, and this feature is quite useful because of the amount if data that we can store for each user, making it possible for the player to stop and resume the game at any stage; This being said, sometimes you may need to save more complex data, that would make the usual text file a not-so-easy format to do so. On the other hand, we could use a format that allows for more complex data to be solved, with minimum effort to save/read, and the format that can be used in that case is JSON.

So, in this section, we will see, how JSON, a common format used in the software industry, can be employed to save and read multiple information for players.

So the next steps will consist in:

+   - Creating a class that gives a template for the data to be stored in the JSON file.
+   - Create the code to save data in a JSON file based on that class.
+   - Create the code to read the data present in the JSON file.

So first let's create the class to be used to store the player's information:

Please add the following code to the script:

```
private class DataToSave
{
public string name;
public int score;
```