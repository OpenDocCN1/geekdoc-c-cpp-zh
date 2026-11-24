
“environment” the same as yours, in a sense, in that they now have all the necessary packages for your code to run. Think of a virtual environment as a virtual space that follows the source code around from one developer to the next.

Each Python app you create should have its own folder (directory) on your system. The virtual environment for that app then becomes just a subfolder for that app. You can name that subfolder anything you like. I typically name mine venv just to remind myself of what’s in that subfolder and how I created it (using the venv module). In the next sections, we create and activate a virtual environment named venv in a new, empty folder named Example.

## Creating a virtual environment

To create a virtual environment in VS Code, first make sure that you open VS Code as well as your app folder (the folder in which you’ll be storing the Python code you’ll be writing yourself). Open the Terminal pane in VS Code by choosing View→Terminal from VS Code’s menu bar. In Windows, you should be able to create your virtual environment using this command:

```
python -m venv venv
```

If you get an error message, try entering this command instead:

```
py -m venv venv
```

On a Mac, you’ll probably have to use this command:

```
python3 -m venv venv
```

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_366_0.png)

You may see a prompt asking if you’d like to select it for your workspace folder. A workspace in VS Code is a set of configurations and files that you might set up for a particular project. But it’s entirely optional, and not directly related to the Python. So feel free to ignore any suggestions about VS Code workspaces until you get a chance to learn more about them.

If you don’t get an error message, the command was probably successful. You should see a subfolder named venv in your app now, as in Figure 4-2. If your folder names are on one line, as in EXAMPLE\venv, that’s because of an optional VS Code setting, which you can change at any time. In Windows, choose File → Preferences → Settings from the menu bar. On a Mac, choose Code → Code → Settings. Search for the word folders, and deselect Compact Folders (if you want to see the folder names on two lines, like in my example). Or, if you’re familiar with settings.json in VS Code, you can just add the line "explorer.compactFolders": false to that file.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_367_0.png)

FIGURE 4-2: The venv subfolder is a virtual environment.

In all three of the preceding commands, the first occurrence of the word venv (right after the -m) is the name of the module Python will run to set up the environment. The last word in that line will be the name of your subfolder. In the preceding examples, the subfolder will be named venv, as shown in Figure 4-2. If you want to name your subfolder something different, replace the last word in the appropriate preceding command with whatever name you want to give your subfolder.

At this point, the virtual environment exists, and it even contains a few files (which you don’t need to mess with). However, the virtual environment isn’t active yet, meaning that if you start installing packages to this app right now, they won’t be associated with this app and virtual environment. Make sure to always activate a virtual environment before using it, as described in the next section.

## Activating a virtual environment

Before you start adding packages to a new app, make sure you activate its virtual environment. You can do that from the Terminal pane in VS Code. The exact syntax depends on your operating system, however. If you’re using Windows, enter the following command in the Terminal pane. If you didn’t name your subfolder venv, replace the word venv with your subfolder name:

```
venv\scripts\activate
```

On a Mac, use the following command, but again, replace venv with whatever subfolder name you used, if you named yours differently:

```
source venv/bin/activate
```

After your virtual environment is activated, you’ll see its name in parentheses at the start of the command prompt in the Terminal pane (see Figure 4-3). That name is the only indication that the virtual environment is active.

At this point, you can use pip install (or perhaps pip3 install on a Mac) to install whatever packages your app needs. You don’t have to install them all immediately. Chances are, you may not even be sure, at this point, what packages you need. But no worries. You can install any needed package at any time. Just make sure to activate the virtual environment before installing any new packages for this app.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_368_0.png)

FIGURE 4-3: The name in parentheses at the start of the prompt indicates an active virtual environment.

Name of active virtual environment

## Creating a requirements.txt file

If you're going to share your app with other developers, you can make life easier for them by creating a requirements.txt file. That file lists all the packages installed in the virtual environment, plus it allows other developers to install them all in one fell swoop.

To create a requirements.txt file, make sure you're in your app folder and your virtual environment is active. Then, at the command prompt in the pane, enter this command:

```
pip freeze > requirements.txt
```

Again, if the command fails, replace the word pip with pip3 and try again. If the command is successful, you'll see a new file named requirements.txt in VS Code's Explorer window, as shown in Figure 4-4.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_368_1.png)

FIGURE 4-4: requirements.txt file added to a Python app.

Any developers who get a hold of your app can use the requirements.txt file to install all the required files in one fell swoop. They just need to enter this command in their own Terminal pane:

```
pip install -r requirements.txt
```

That command stores copies of the required packages in the virtual environment, so they’re available to the program when you run the program.

## Deactivating a virtual environment

The simple act of closing VS Code will close your virtual environment. So when you reopen the app, always take a look at the command prompt in the Terminal pane for the venv name (or whatever you named your subfolder). If you don’t see that name in the command prompt, make sure to activate the virtual environment before installing any new packages.

But what if you want to deactivate the virtual environment without closing the entire app? You may never have to do that, but just in case, know that you can deactivate the current virtual environment just by entering the command at the command prompt in the Terminal pane:

```
deactivate
```

The name of the current virtual environment disappears from the left side of the command prompt. If you install any packages now, they will be installed globally rather than to the current app’s virtual environment.

Remember that you don’t have to memorize all the commands for managing virtual environments right off the bat. If you can remember the basic terminology, you can search the web or chatbot generative AI like Claude or ChatGPT for reminders. For example, searching for python venv virtual environments will get you quick reminders on all the commands required for managing virtual environments.

So that’s it for Python libraries, packages, and modules. All three represent code written by others that you’re allowed to use in any Python code you write. The only real difference is size. A library may contain several packages, a package may contain several modules, and the modules usually contain functions, classes, or other prewritten chunks of code that you’re free to use.

In the chapters that follow, you’ll see lots of modules and classes because they make Python so modular and applicable to many different types of work and study. But keep in mind that the core principles of the Python language that you’ve learned in these first three minibooks apply everywhere, whether you’re doing data science or AI or robotics. You’ll be using that core language to work with code that others have written for that one specialized area.
