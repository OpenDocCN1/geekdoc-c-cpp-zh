Here is the public interface:

```
class Menu :
    def .__init__...(self) :
        . . .
    def addOption(self, option) :
        . . .
    def getInput(self) :
        . . .
```

# Step 3 Document the public interface.

Supply a documentation comment for the class, then comment each method.

```
## A menu that is displayed in the terminal window.
#
class Menu :
    ## Constructs a menu with no options.
    #
    def __init__(self) :
        . . .
    ## Adds an option to the end of this menu.
    # @param option the option to add
    def addOption(self, option) :
        . . .
    ## Displays the menu, with options numbered starting with 1, and prompts
    # the user for input. Repeats until a valid input is supplied.
    # @return the number that the user supplied
    def getInput(self) :
```

# Step 4 Determine instance variables.

Ask yourself what information an object needs to store to do its job. The object needs to be able to process every method using just its instance variables and the method arguments.
Go through each method, perhaps starting with a simple one or an interesting one, and ask yourself what the object needs in order to carry out the method’s task. Which data items are required in addition to the method arguments? Make instance variables for those data items.
In our example, let’s start with the addOption method. We clearly need to store the added menu option so that it can be displayed later as part of the menu. How should we store the options? As a list of strings? As one long string? Both approaches can be made to work. We will use a list here. Exercise P9.9 asks you to implement the other approach.
Now consider the getInput method. It shows the stored options and reads an integer. When checking whether the input is valid, we need to know the number of menu items. Because we store them in a list, the number of menu items is simply the size of the list. If you stored the menu items in one long string, you might want to keep another instance variable to store the item count.

# Step 5 Implement the constructor.

Implement the constructor of your class, which defines and initializes the instance variables.
In this case, options is set to an empty list.

```
def __init__(self) :
    self.__options = []
```

# Step 6 Implement the methods.

Implement the methods in your class, one at a time, starting with the easiest ones. For example, here is the implementation of the addOption method:

```
def addOption(self, option) :
    self.__options.append(option)
```