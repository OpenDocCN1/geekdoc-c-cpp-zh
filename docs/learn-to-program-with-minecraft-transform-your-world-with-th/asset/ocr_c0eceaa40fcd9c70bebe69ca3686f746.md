# IMPORTING ALL FUNCTIONS WITH *

You can also import all the functions in a module so you don’t need to include the name of the module with dot notation every time you use it. You do this by entering an asterisk (*) at the end of the import statement, like this:

```
from pickle import *
locations = {'John': 'Forest', 'Phillipa': 'Mountains', 'Pete': 'City'}
secretfile = open('secretfile', 'wb')
dump(locations, secretfile)
locations = load(secretfile)
print(locations['Phillipa'])
```

Because this code imported all the functions in the module using an asterisk ①, we don’t need to use dot notation when we call the dump() ② and load() ③ functions.

The * option is very handy, but it comes with a risk! If you’re working with multiple modules, two modules might share the same function names. When this happens, Python will get confused and you might get an error. So when you’re working with many modules, it’s best to avoid using the * option and instead import only the functions you need to use.

# GIVING A MODULE A NICKNAME

Sometimes you’ll want to rename a module because its name is too long and you want to use a shorter name in your program. Or, you want to change the module’s name to make it easier to remember. Or, perhaps you want to change its name because the module shares the same name as another module and you want to avoid conflicts.

You can use the as clause with the import statement to give a module an alias—a nickname. For example, this code imports the pickle module and renames it to p:

```
import pickle as p
```

Now, every time you want to use the pickle module, you can write p in your program instead of pickle. Here’s an example of this in action:

```
p.dump(locations, secretfile)
```

Notice that p.dump() is used instead of pickle.dump(). This saves you time because you don’t have to keep typing pickle!