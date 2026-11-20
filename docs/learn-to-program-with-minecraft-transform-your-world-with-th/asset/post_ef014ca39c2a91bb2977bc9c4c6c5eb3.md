
## STORING LOTS OF DATA WITH THE SHELVE MODULE

The pickle module can store only one piece of data at a time. In some programs, you might want to store several variables; if you use the pickle module, you'll need to create several files, which can be difficult to manage.

Python's shelve module solves this problem. It can store several items of data in a single file. It works like a dictionary in which each data value has a key that you can use to store and retrieve the data. Think of shelve like a shelf: each compartment in the shelf stores different data values.

### OPENING A FILE WITH SHELVE

After importing the shelve module, you'll use its open() function to open a file. If the file doesn't already exist, a new one will be created.

The following code opens the locationsFile.db file and stores it in the shelfFile variable:

```
import shelve
shelfFile = shelve.open("locationsFile.db")
```

The open() function takes only one argument, the name of the file. You don't need to specify file permissions when you use the shelve module because it automatically grants read-and-write privileges.

When naming a file with the shelve module, you must include the .db extension at the end of the filename. You can see the .db at the end of my locationsFile.db file.

### ADDING, MODIFYING, AND ACCESSING ITEMS WITH SHELVE

The shelve module works like a dictionary. To add data to the file, you use square brackets with a key name to store a value. For example, let's say a secret agent named Beatrice is on a submarine, and we want to store Beatrice's location in the shelfFile dictionary:

```
import shelve
shelfFile = shelve.open("locationsFile.db")
shelfFile['Beatrice'] = 'Submarine'
shelfFile.close()
```

First we open the file. Next, we give the shelfFile dictionary a key of 'Beatrice' and the value 'Submarine'. This line creates a new item in the shelfFile dictionary with the key 'Beatrice' and the value 'Submarine'.

Then we use the close() function to add the new data to the file and safely close the file.

If a key already exists in a shelf file, this code would update the old value to the new value. Let’s say that Beatrice finishes her mission and returns to headquarters. You could update Beatrice’s location like this:

```
import shelve
shelfFile = shelve.open('locationsFile.db')
shelfFile['Beatrice'] = 'Headquarters'
shelfFile.close()
```

Now the corresponding value of the Beatrice key is 'Headquarters'.

Accessing a value from shelve works just like a dictionary, too. You use keys to access specific values. For example, to print Beatrice’s location, we’d use the following code:

```
import shelve
shelfFile = shelve.open('locationsFile.db')
print(shelfFile['Beatrice'])
```

This will output Beatrice’s location, Headquarters.

Just like a standard dictionary, the shelve module can store any data type, including floats, strings, Booleans, multidimensional lists, other dictionaries, and so on. In fact, in the next mission you’ll store and access multi-dimensional lists to save and load multiple structures!

## MISSION #66: SAVE A COLLECTION OF STRUCTURES

The programs in this mission will store and load all of your saved structures using a single file. This mission is once again divided into two programs: one for saving and the other for loading.

You’ll need to convert the programs from Mission #65 to use the shelve module instead of the pickle module. You’ll also add code to take user input so users can name their buildings. Open the saveStructure.py and loadStructure.py files and save them as saveCollection.py and loadCollection.py.

As we did in the previous mission, let’s make the changes to these programs in two parts.

### PART 1: SAVING A STRUCTURE TO A COLLECTION

Part of the original saveStructure.py file is included and annotated here to help identify where you’ll make the changes. Here’s the first line and the last few lines of saveCollection.py:

```
saveCollection.py
import pickle
--snip--
# Name the structure
structureName = input("What do you want to call the structure?")
```

```
# Store the structure in a file
pickleFile = open("pickleFile", "wb")
pickleFile.dump(structure)
```

An extra line is added to the file to ask what you want to call the structure when you save it with pickle 2. For example, my version of the program asks “What do you want to call the structure?” and I can reply with something like “House” or “Cake forest.” Make sure you call each new structure by a different name; if a new structure has the same name as another one, the old structure will be overwritten by the new one.

To change this program to use the shelve module instead of pickle, you need to make two changes. First, swap the module import from pickle to shelve 3. Second, change the last few lines of the code to use shelve instead of pickle. Open a file called structuresFile.db and store it in a variable called shelfFile using the shelve.open() function 4. Then store the structure variable in a shelf dictionary using the structureName variable for the name of the dictionary’s key 5. It should look something like this: shelfFile[structureName] = structure. Finally, close shelfFile on the last line by using close().

### PART 2: LOADING A STRUCTURE FROM A COLLECTION

Now you need to change the loadCollection.py file. I’ve removed the middle of the file to save space here and to make the bits you need to change easier to see:

```
import pickle
--snip--
structure = pickle.load("pickleFile")
structureName = input("Enter the structure's name")
pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z
buildStructure(x, y, z, structureDictionary[structureName])
```

I’ve added an extra line to the code that asks for the name of the structure you want to build 6. Also, I added a bit of code to the last line that gets the structure from the shelf dictionary and passes it to the buildStructure() function.

You need to make a couple of changes to this program. First, as in saveCollection.py, change import to shelve instead of pickle 7. Second, load the shelfFile that you created in saveCollection.py by using shelve.open() 8. Store the data returned by the shelf.open() function in the variable structureDictionary. The code should look something like the following: structureDictionary = shelve.open('structuresFile.db').

All of the data for the structures, including their names and blocks, are stored in the structuresFile.db file, which means you don't need to make any changes to loadCollection.py before you run it. All you need to do is enter the name of the structure that you want to use when you run the program.

Let's see the program in action, using a structure from my Minecraft world. First, I copy the structure using saveCollection.py by flying to one corner of the structure and pressing ENTER (Figure 11-7).

![](img/2b5b059d88b6dd261650731fcdce517a_272_0.png)

Figure 11-7 I move to one corner of the structure I want to save.

Next, I fly to the opposite corner of the structure and press ENTER again (Figure 11-8).

![](img/2b5b059d88b6dd261650731fcdce517a_272_1.png)

Figure 11-8 I move to the opposite corner.

Then the program prompts me to enter a name for my structure. Figure 11-9 shows that I've called my structure "cake tree".

![](img/2b5b059d88b6dd261650731fcdce517a_273_0.png)

Figure 11-9: I enter the name that I want to save the structure as.

Finally, I run loadCollection.py, fly to the location where I want to build a copy of the structure, and enter the name of the structure I want to build (Figure 11-10). The program starts building in front of me, just like magic!

![](img/2b5b059d88b6dd261650731fcdce517a_273_1.png)

Figure 11-10: Now when I want to create a copy, I just enter the name of the structure and it builds.

You can repeat this process with as many buildings or structures as you want; for example, I've made a copy of a hut in Figure 11-11. After you've copied a structure once, you can load it anytime you want just by running loadCollection.py and entering the structure's name!
