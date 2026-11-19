
![](img/ac77fa5629f6b6775571d77945ea990e_462_0.png)

FIGURE 17.5: This figure shows what the workspace will look like after you have selected to create your first application.

make a package you can right click on the project and select “Package” from the “New” menu. This will bring up a dialog box where you can enter the package name. For now we will create a package called “simple”. Note that the name is in all lowercase. This is the accepted style for packages. All letters should be lowercase with no spaces or special characters. We called this package simple because it is where we are going to put little code snippets that we will need to write occasionally. We will be creating other packages as well to organize other parts of the code that we write.

Now that we have a package we need to put something in it. If you expand the project and the src directory you can right click on the package. The “New” menu will have a number of different Scala related options. You will see that you can make a class, a trait, an object, or an application. We want to make an application, but we will do it by making an object and including an appropriate main method. You can give the object the name FirstApp and go with all the default settings. After you have done this, a file will be created and will be opened in the main editor area. After you enter the main method you should have a screen that looks like figure 17.5¹.

¹The option to create an application directly uses a technique we have not covered yet.

The application is just a object with the proper main method defined. To make your first little program in Eclipse do something, simply fill in the body of the main method. A println will suffice to prove that it works. There are many ways to tell Eclipse to run a program. Perhaps the most direct is to right click on the editor window with the application and go down to the “Run As” submenu. Select to run it as a Scala application. The result

![](img/ac77fa5629f6b6775571d77945ea990e_463_0.png)

FIGURE 17.6: This shows the application with a single `println` and the result of running it with output in the Console.

you might see from doing this is shown in figure 17.6. Note that the output appears in the “Console” tab at the bottom.

When writing code in Eclipse you will write it in the object-oriented style putting all of your code in classes, traits, or objects. You will not be writing scripts. Ideally each class, trait, or object that you declare at the top level will be in its own file that has the same name as the class, trait, or object. This is not required by Scala, but helps to organize the code and makes it easier to find things. When writing small programs alone it does not matter so much. However, as programs get larger or if you start writing code with other people, the ability to easily find things that you wrote long ago or that others wrote grows more important.

This does not mean that every five-line class you ever write needs its own file. Proper Scala style tends to lead to many smaller classes. Type declarations can be nested just like everything else in Scala. If you find a need for a quick little class in one part of your code and it will only be used in that part of the code, just write it where you need it, even if that is inside of some other class or object. You can even make new types inside of functions/methods. Proper scoping rules will apply.

To get yourself familiar with Eclipse you should consider re-solving some earlier problems writing them as applications instead of scripts. To keep things organized, put each problem in a separate package inside of the simple package. So you might have `simple.rational` or `simple.gui`. You can also bring up an REPL in Eclipse if you right click on a project and select “Scala > Create Scala Interpreter”.

## 17.2 Concurrent Versions System (CVS)

A significant tool of software development is the versioning system. These help developers keep track of code and deal with the difficulties of having multiple people working on software at one time. They can also be useful for individual developers who are working on a piece of code from multiple different computers as it can help in keeping the code on the different computers in sync.

There are a number of different versioning systems that developers choose to use for different reasons. For this book we will be using the Concurrent Versions System (CVS). CVS is one of the older versioning systems, but it is very available. It is also the versioning system that comes by default with Eclipse. You could choose to use an alternate system, such as Subversion or Git, but you will have to install a different plug-in for Eclipse to get that functionality.

### 17.2.1 Making the Repository

To use CVS you need to make a CVS repository on some computer that you can access from any of the locations where you will be working on the project. If you are on a Linux system you can do this from the command-line. First you need to make a directory for the repository. A directory called `CVS` in your home directory will work fine. If you are in your home directory you can do this with `mkdir`.

```
mkdir CVS
```

Once you have the directory, you have to set it up as a CVS repository. The `cvs` command under Linux will do this, and any other functions you need to do with CVS. To see all the different options you have use `man`. If you just want to initialize the directory that you made you can use the following command.

```
cvs -d$HOME/CVS init
```

The `$HOME` can be replaced with the fully specified path of your home directory if it is not defined on your system.

You can use the `cvs` command to commit code to the repository or to update it from the repository. We will be doing these functions from inside of Eclipse instead of from the command-line.

### 17.2.2 Set-up in Eclipse

To get started with CVS in Eclipse you should open the “CVS Repository Exploring” perspective in Eclipse. That will change the workspace to look like figure 17.7. If you right click on the “CVS Repositories” view in the top left you can choose to set up a new repository. That will bring up a window into which you need to enter the information for your system and repository. You might need to ask a system administrator for connection information if there are security restrictions. For example, if your system requires a secure connection, “extssh” could be required.

Once you have a repository set up you can go back to the Scala perspective and right click on the project you want to use with the repository. From that menu you will select “Team > Share Project”. This will let you select the repository you want to place the code in. For sharing a repository, you can skip the previous step of setting up a repository

![](img/ac77fa5629f6b6775571d77945ea990e_465_0.png)

FIGURE 17.7: This figure shows the Eclipse CVS Repository Exploring perspective.

and set one up when you choose to share. Going the other way requires that you set up the repository first though.

At this point you will be asked to commit your code to the repository. A dialog box will come up allowing you to select which files you want to commit and ask you for a comment associated with this commit. When you click that you are done, the current version of your code will be copied into the repository.

### 17.2.3 Getting Access on Other Systems

When you want to gain access to your project on another system you will bring up the “CVS Repository Exploring” perspective again and open the proper repository. Under the repository will be a selection called “HEAD”. If you expand that it will tell you all the projects currently in that repository. Right click on the one you want and check it out. That will pull down the version of that code currently in the repository to your local machine and put it in a project. You can then switch back to the Scala perspective to edit that project.

### 17.2.4 Repository Usage and Rules

Editing the code on any machine does not automatically change what is in the repository. To do this, you have to commit your changes. You also do not automatically get changes from the repository. In order to do that you have to update. Once a project is connected to a repository, the “Team” menu will have options for both commit and update.

Often it is good to see what you are committing or updating from the repository. You can do this by selecting the “Synchronize with Repository” option from the “Team” menu. This option will ask you to switch to a different perspective and you should let it. From there you can see what files you need to commit, what files you could update, and if any file needs both, it will show it as a conflict that you can look through and resolve.

When you are working by yourself and just using the repository to enable a single code base across multiple computers, you just have to remember to update the code anytime you start working on a computer and commit it when you are done. If you forget to do this you will not have the latest version when you go to work on a different machine. Working alone you might find you need to commit code that is not working because you need to go somewhere else, perhaps even to see someone who will be helping you to fix the problems. However, when you are working on a code base as a group, the primary rule of CVS or any other code repository system is that you never commit broken code.

The reason for this is quite simple. If you commit code that does not work and someone else updates before you fix it, now they have the broken code and it might prevent them from compiling or running the full project. Just fix your problems before you commit is not quite enough though. After you have made your changes and made sure everything compiles and runs properly, you need to update from the repository again and check your code one more time before you commit. To understand why you need to do this, imagine you are in a work environment and you last understood your code an hour ago. There are multiple developers on your team, and some might have committed their own changes since you did an update. Just because your code works fine with what was in there an hour ago does not mean it will work fine with what is there now. If you commit without updating and your code does not work with other more recent commits, you will put the repository into a state where the code will be broken for anyone else who updates. So before you commit, you update and check for errors. If there are not any, you can commit. If there are errors, you have to fix them, update again and repeat the process. Basically, you can not commit until your code checks out with an update you have just done.
