
Download and install the software. No account is necessary to download and install the software. Just a few dialogs during the installation need to be clicked through with default settings and you’re done.

Git changes how you’ll want to save files. Without Git you’ll often resort to saving a file as Character1.cs followed by Character2.cs and eventually Character2Final_Final2.cs, hardly optimal. Also consider that the contents of the file can interfere with one another. Using Git you’ll leave the file’s name unchanged, but Git will retain the content history of each file. At any time, you’ll be able to retrieve any version of any file.

## 2.3.2 GitHub.com Sign Up! (Also Optional)

To fully leverage the power of Git you’ll want to start your own GitHub.com account. If for some reason you don’t need GitHub, then you can skip to the next section and just get into the basics of the Git software.

GitHub is an independent service that integrates with Git. It’s an on-line storage system that makes source code available on the internet and can act as a back-up for your projects. It’s also a resource used by many programmers to share example code and open-source projects with the world. You’ll find tens of thousands of Unity and C# projects on GitHub, the contents of this book are just some of them.

Visit https://github.com/ and fill in the new account form.

![](img/c2d973d966e3bd0374c67db0671bafd0_36_0.png)

Make sure to write down your information since we’ll need to match this up with the Git software we just installed in the previous chapter.

### Free

The basics of GitHub for every developer

$0 per month

### Includes:

- Unlimited public and private repositories
- 3 collaborators for private repositories
- Issues and bug tracking
- Project management

Are you a student? Get access to the best developer tools for free with the GitHub Student Developer Pack.

To start, select the Free option; this will give you unlimited private repos. Then, select Continue. You may need to wait for an email from GitHub to verify your humanity. After doing this, you'll be able to make a clone of the book contents to your own GitHub account.

Fill in the questionnaire with any response you feel comfortable with. These aren't going to change your interaction with the software, so the step is optional.

Next, you'll want to find the repo for this book. While you're logged in your new GitHub account, visit https://github.com/CSharpWithUnity/BookContents to find the contents for this book. On that page you'll have several options; the one we're looking for is called fork.

![](img/c2d973d966e3bd0374c67db0671bafd0_37_0.png)

Clicking on this button will tell GitHub that you want to make a personal copy of the BookContents on the GitHub site. This means you'll have your own version, which you'll be able to edit and make changes to without disturbing the original.

### Forking CSharpWithUnity/BookContents

It should only take a few seconds.

![](img/c2d973d966e3bd0374c67db0671bafd0_38_0.png)

The above image indicates that GitHub is busy making a copy. Once complete, you’ll have a new URL which points to your own copy of the contents for this book. This is your version; a completely independent copy of the contents of the book you’re free to play with, modify, and share.

![](img/c2d973d966e3bd0374c67db0671bafd0_38_1.png)

## 2.3.3 Git: The Basics

Git runs in what’s called a console. A console is sometimes called a command line or, in OSX, a Terminal. The console looks like a text window, but it’s a tool that uses text commands, which are usually referred to as shell commands, to carry out operations. Git Bash is a console window that uses Unix-like shell commands on a Windows machine. Examples of these commands will be following soon.

Mac users have the built-in Terminal. Windows users can also use the native Windows console or the PowerShell. For this book, we’ll be using the Git Bash since the commands are the same in OSX’s Terminal software.

![](img/c2d973d966e3bd0374c67db0671bafd0_38_2.png)

A new window should pop up once Git has finished installing. There should also be a shortcut to Git Bash located either in your start menu, or desktop. This new window is a shell, or sometimes folks refer to it as a Terminal. The “$” symbol is called a “Prompt” and indicates the shell is ready for a shell command to execute. Our first command will be asking Git what version is running. In the window type the following:

```
git --version
```

The start of the line “git” calls on the Git software. The double dash or perhaps minus-minus indicates the start of a command for Git to run. The enter key at the end tells Git to execute the command. When run, Git should reply with something like the following:

```
git version 2.18.0.windows.1
```

![](img/c2d973d966e3bd0374c67db0671bafd0_39_0.png)

Git should reply with whatever version was installed. No doubt a newer version has come out since the writing of this chapter. Git gets updated often so expect a higher number than shown here.

Simply entering the following:

```
git
```

starts the Git software without any commands. Git replies with a list of commands it’s able to run. In this list is “clone,” which we will use to make a copy of the contents of the book.

Enter the shell command:

```
git clone
```

This will reveal the help text for the Git clone command. The first line is “fatal: You must specify a repository to clone.” Don’t worry, nothing died: “fatal” is just a dramatic word Git uses when it stops doing something unexpectedly. From here you should also type in:

```
pwd
```

The “pwd” command is a regular shell command used to print out in what directory you’re currently performing operations. When you want to know where you are in your computer the “pwd” command will tell you. For me I get “/c/Users/alexokita” indicating I’m in my user home directory. If you open your file browser, you can also find the same directory. Next, move into our Documents directory by using this command:

```
cd Documents
```

The letters “cd” is another regular Unix shell command that means “change directory” the following word is the directory you want to change to. This command also changes the prompt we’ve been seeing above the command prompt. You'll see your user name @ computer name followed by "~/Documents" this tells you that you're now running commands in your Documents directory. To get a list of what is in the Documents directory use the shell command:

```
ls
```

This will print out in text the names of the directories and files visible in the Documents directory. If there's nothing named BookContents then we'll make a clone of the Contents for the book here. If you have somewhere else that you'd prefer the "BookContents" dir, then you can navigate there using the cd or change directory command. To go back a directory use cd .. or cd followed by a space and two dots.

```
git clone https://github.com/CSharpWithUnity/BookContents.git
```

This command begins downloading the repository to a directory in Documents and automatically creates a directory called "BookContents" named after the repo from Git.

```
alexokita@Buggy MINGW64 ~/Documents
$ git clone https://github.com/CSharpWithUnity/BookContents.git
Cloning into 'BookContents'...
remote: Enumerating objects: 91, done.
remote: Counting objects: 100% (91/91), done.
remote: Compressing objects: 100% (66/66), done.
remote: Total 91 (delta 22), reused 60 (delta 22), pack-reused 2176
Receiving objects: 100% (2267/2267), 4.80 MiB | 1.45 MiB/s, done.
Resolving deltas: 100% (1403/1403), done.
Checking out files: 100% (725/725), done.
```

Your results might look a bit different, but you'll get the contents so long as you're connected to the internet and can reach GitHub.

## 2.3.4 Your First Repo

On your GitHub account with the book contents repo open, look for the Clone or Download button located to the right of the contents. This is how Git will locate the online version of your code. If you didn't create your own account and skipped creating a fork, you can clone directly from this URL instead: https://github.com/CSharpWithUnity/BookContents.

![](img/c2d973d966e3bd0374c67db0671bafd0_40_0.png)

Copy the URL that's in the pop-up box. This works the same from your own fork as it does from the original repo you may have forked. You can do this by clicking on the clipboard icon on the right. Now back to that Git Bash window.
