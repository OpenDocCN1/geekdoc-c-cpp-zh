
## Definition

Lua is the Portuguese word for “Moon.” The official spelling is LUA, with all caps, but I prefer to spell it without all caps because that leads the reader to assume it’s an acronym rather than a word.

## Installing LuaInterface

After compiling the LuaInterface project, you’ll get a file called LuaInterface.dll which contains the .NET assembly for the project. You will also need the Lua runtime library file, lua51.dll. Copy LuaInterface.dll and lua51.dll to any project that needs Lua support and you’ll be all set. (Note also that these files must always be distributed with your game.) Whether you compiled it yourself or just copy it from the chapter resource files, create a new C# project. Then, open the Project menu and select Add Reference. Locate the LuaInterface.dll file and select it, as shown in Figure 15.5.

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_444_0.png)

Figure 15.5 Adding the LuaInterface.dll file to the project.

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_445_0.png)

Figure 15.6 List of referenced components in this project.

Nothing will seem to change in the project. To verify that the component has been added, open Project, Properties, and bring up the References tab, where you should see the component among the others available to your project. See Figure 15.6.

## Testing LuaInterface

Here is our first short example program that loads a Lua script file. The form for this program has a TextBox control, which is used as a simple console for printing out text from both the Lua script and our Basic code. Figure 15.7 shows the result of the program.

```csharp
public partial class Form1 : Form
{
    private TextBox textBox1;
    public Lua lua;

    public Form1()
    {
```

![](img/ef7c2d768caa8a4f5c9ebc578cddbc76_446_0.png)

Figure 15.7 We now have Lua script language support for our game.

```csharp
            InitializeComponent();
        }

        private void Form1_Load(object sender, EventArgs e)
        {
            this.Text = "Lua Script Demo";
            textBox1 = new TextBox();
            textBox1.Dock = DockStyle.Fill;
            textBox1.Multiline = true;
            textBox1.Font = new Font("System", 14, FontStyle.Regular);
            this.Controls.Add(textBox1);

            //create lua object
            lua = new Lua();

            //link a C# function to Lua
            lua.RegisterFunction("DoPrint", this, this.GetType().
                GetMethod("DoPrint"));

            //load lua script file
            lua.DoFile("script.lua");

            //get globals from lua
            string name = lua.GetString("name");
            double age = lua.GetNumber("age");

DoPrint("name = " + name);
DoPrint("age = " + age.ToString());
}

//this function is visible to Lua script
public void DoPrint(string text)
{
    textBox1.Text += text + "\r\n";
}
}
```

## Hint

The LuaInterface.dll requires the .NET Framework 2.0, not the later versions such as 3.5. If you are using Visual C# 2010, it will default to the later version of the .NET Framework. To get LuaInterface to work with your Visual C# 2010 project, you may need to switch to .NET Framework 2.0 (which is done via Project Properties). You may also need to manually set the target from "Any CPU" to "x86" to get the Lua library to work with Visual C# 2010.

First, the TextBox control is created and added to the form with the Multiline property set to true so the control acts like canvas rather than an entry field.

Next, the LuaInterface.Lua object is created. That object, called lua, is then used to register a C# function called DoPrint() (note that it must be declared with public scope in order for Lua to see it). Next, lua.DoFile() is called to load the script code in the script.lua file. This file must be located in the \bin\Debug folder where the executable file is created at compile time. So, we can think of a script file like any game asset file, equivalent to a bitmap file or an audio file.

When DoFile() is called, that not only opens the script file, it also executes the code. This is one of the two ways to open a script file. The second way is to use LoadFile() instead, which simply loads the script into memory, registers the functions and globals, but does not start executing statements yet.

After the script has been loaded and run, then we can tap into the lua object to retrieve globals from the lua object, as well as call functions in the script code. In this example, we just grab two globals (name and age) and print out their values. This demonstrates that Lua can see our Basic function and call it, and that we can tap into the globals, which is the most important thing!

Here is the script.lua file for this project:

```
--This is my first Lua Script!
--create some globals
name = "Rich Golden"
age = 24
--call a function in the program
DoPrint('Welcome to . . . VERSION')
```

The last line in the script.lua file calls DoPrint(), which is not a Lua function; it's a function in our C# program! As soon as a function is registered with Lua using RegisterFunction(), it becomes visible to the script code.

## Hint

Do you see that odd-looking pair of dots in the last line of the script file? The double dot is how you combine strings in Lua (also called concatenation).

## Sharing Tile Data with Lua

Now that we have a Lua linkage in our project, we should give Lua access to the game engine. I want to be able to scroll the game world to any location with a function call, as well as read the data for any tile on the tilemap, including the tile under the player's current position, for obvious reasons. Once those things are done, then it will be possible to add Lua functions to the tilemap via the level editor. At that point, the game engine becomes less of a factor for gameplay code. Any variable in the engine can be sent to the Lua code as a global, and vice versa! This level of cooperation along with the runtime interpretation of Lua script makes it an extremely valuable addition to the game.

## Hint

If you get the unusual runtime error shown below, that usually means the program could not find the lua51.dll file which is a dependent of LuaInterface.dll. Be sure both dll files are located in the .\bin\Debug folder of your project.

> An unhandled exception of type 'System.InvalidOperationException' occurred in Lua Script Demo.exe. Additional information: An error occurred creating the form. See Exception.InnerException for details. The error is: Could not load file or assembly 'lua51, Version=0.0.0.0, Culture=neutral, PublicKeyToken=e1f1b15b02227b8a' or one of its dependencies. The system cannot find the file specified.

## Incorporating Script Into the Engine

The great thing about the source code for the dungeon crawler is that all of the “big pieces” are in classes that are initialized in Form1_Load(). Furthermore, all of the real work is being done in the doUpdate() function, which calls doScrolling(), doMonsters(), doHero(), etc. This is a very clean way to build a game, because it is easy to add new things to it, and we can see easily what’s happening in this game at a glance without wading through hundreds of lines of code muddying up these main functions. The way this code is structured also makes it possible to script much of it with Lua.

In order to give the script something to work on, we have to call a function in the script file. When a script is opened, if there is no function, then it is simply parsed and no more processing takes place. You can continue to use the script global variables but no work takes place in the script unless you tell it to do something from the C# game code. In our Form1_Load() source code, we have a function called doUpdate() that does timing, calls all of the update functions, displays info on the screen, etc.—in other words, this is our workhorse function, the core loop of the game. We’re going to plug the Lua update into the game loop along with the other “do” functions.

## Hint

> The script.lua file must be in the \bin\Debug folder just like bitmap files and other assets.

All of the components of the game can be selectively loaded with script functions, and almost total control is given to the script to override what happens in the default C# code (in Form1_Load() and doUpdate()). Let’s briefly review the properties available. Note that most are all read-only properties. Making changes to them does not affect the game, as they are just intended to supply information to the script. The exception is Scroll1X and Scroll1Y, which are both sent to the script and back to C#, so you can change the player’s current location in the world with these properties. Open the final project to see these script functions in action.

- WindowTitle
- Scroll1X
