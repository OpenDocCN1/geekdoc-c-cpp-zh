# ## 2.1 Unix/Linux (includes Mac OS X)

This section covers the environment you will encounter in a Linux and Unix environment. Mac OS X is built on top of BSD Unix so everything here applies to the Mac. If you are on a Mac you can open a console to get access to the command-line tools.

# ### 2.1.1 Command-Line

Most people these days are used to the point and click approach of a Graphical User Interface, GUI. This is not how people have always interacted with computers. Indeed, a GUI takes a significant amount of processing power to run. For many years, computers had to have a simpler interface. Even today, there are times when you will need to interact with a computer without a GUI. This can happen when something goes wrong with the computer or if you need to use a computer that is located far away. There are also situations where people will need to not run a GUI on a computer simply because they don't want to waste the processing power.

Even when a computer is running a GUI, you can choose to interact using a command-line interface. The GUI can give you the ability to keep multiple command prompts open at once and using the command-line itself provides you with abilities that are not easily accomplished with a GUI. The reason why many people choose not to use a command prompt is that it does have a bit of a learning curve. You have to know some basic commands to be able to do anything. If you are going to spend much time working on computers it is worth putting in the small amount of effort to learn the basic commands for the command prompt interface on your OS. Odds are that you will find that not only does it speed things up on a regular basis, but there will be times when it allows you to do things that you simply could not do otherwise.

Figure 2.1 shows a terminal window under Linux that gives a command prompt. Your command prompt might look different than this. In general, the prompt should display some useful information followed by a character that signifies the end of the prompt. In this figure the prompt shows the user name and computer name followed by the current directory and a $. It is the $ that signifies the end of the prompt. Commands that you enter appear after the $. Anything that the command displays will be printed out below the prompt. After the command finishes, another prompt will be given.

# #### 2.1.1.1 Files and Directories

In a GUI you organize your files in folders. You have icons that represent different file types or folders and you can place files/folders inside of folders to organize them. These concepts came from the systems already place on the command-line. The only change is terminology. The term folder worked well from a graphical standpoint. On the command-line they have long been called directories.

The first set of commands we will learn about allow us to work with files and directories so that we can navigate around and do the types of things we are used to doing by clicking, double-clicking, or drag and dropping. Here is a list of commands with a brief description of each. You will notice that in general they are abbreviations for what they do.

+   - cat – Display the contents of one or more files.

+   - cd – Change directory.

+   - cp – Copy one file to another name or location.