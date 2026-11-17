
## Modules

If you want to make use of the functions that you have already created from another program to another, instead of having to rewrite the entire code, then you can use modules.

The simplest way to make modules is to create a file that contains all the variables and functions that you may need to use in a future program and then save it as a .py file. Alternatively, you can also create your modules in a language in which the Python interpreter is written, such as the C language. You can also have a module imported by another program and use all the functionality saved in there, which is the same as you use the standard libraries that you use in Python.

Take a look at how you can use a standard library module through this example:

```
import sys

print("The command line arguments are:")
for i in sys.argv:
    print(i)

print("\n\nThe PYTHONPATH is", sys.path, "\n")
```

Save this code as module_using_sys.py and then run it on the interpreter prompt. You should get this output:

```
$ python module_using_sys.py we are arguments
The command line arguments are:
module_using_sys.py
we
are
arguments

The PYTHONPATH is ['/tmp/py/',
# many entries here, not shown here
'/Library/Python/2.7/site-packages/',
'/usr/local/lib/python2.7/site-packages']
```

What happened here is that you first imported the sys module. By using the import statement, you are able to tell python that you want to use a module that contains the functionality that is related to the Python environment. When this programming language executes the statement, it will then look for the sys module. Since this is a built-in module, Python knows the location where it can be found.

In any case you are trying to import a module written in Python, the interpreter will then search all directories that are listed in the variable sys.path. Once it is found, the statements found in that module will be run, making it available for you to use. This initialization process only takes place the first time you import a module.

### Sys Module

Python has a built-in module that provides you access to all objects that the programming language's interpreter maintains or uses. Called the sys module, this module includes command line arguments, maximum size of integers that can be used, flags, path hooks, as well as other available modules.

Being able to interact with the sys module will allow you to create different scripts that you can use for different hacking purposes. For example, you may want to analyze different command line arguments during runtime. If you are going to build a scanner to discover system vulnerabilities, you may want to pass a filename as a command line argument, which can be done by using the list sys.argv which is comprised of all the command line arguments. Take a look at this sample code to see how this module is used:

```
import sys
if len(sys.argv)==2:
    filename = sys.argv[1]
    print "[+] Reading Vulnerabilities From: "+filename
```

When you run this piece of code, you will see that the command line argument has been analyzed and then Python prints out the results on the screen. The output will look like this:

```
programmer@python vuln-scanner.py vuln-banners.txt
[+] Reading Vulnerabilities From: vuln-banners.txt
```

### OS Module

Python's OS module provides a great deal of routines for different operating systems, such as Mac, Posix, and NT. Using this module, you can allow the programming language to interact on its own with the file-system, permissions, user database, and different OS environment.

Using the previous example, you, the user, submitted a text file as a command line argument. However, it will also be of value if you can check if the file that you have passed exists and the current user of the machine you are targeting have the necessary permissions to read that file. To determine this, you can create a code that will display an error message if either one of the condition is not met. You can use this code to do that:

```
import sys
import os
if len(sys.argv) == 2:
    filename = sys.argv[1]
    if not os.path.isfile(filename):
        print '[-] '+ filename + ' does not exist.'
        exit(0)
    if not os.access(filename, os.R_OK):
        print '[-] '+ filename + ' access denied.'
        exit(0)
    print '[+] Reading Vulnerabilities From : ' + filename
```

To check your code, you can attempt to read a file that is not available in the system, which will cause the script you just typed in to display the error. Afterwards, you can enter a filename that will be successfully read. Finally, you can create permission restrictions and see that the script that you have created print out a conventional Access Denied message:

```
programmers$ python test.py vuln-banners.txt
[-] vuln-banners.txt does not exist.
programmers$ touch vuln-banners.txt
programmers$ python test.py vuln-banners.txt
[+] Reading Vulnerabilities From: vuln-banners.txt
programmers$ chmod 000 vuln-banners.txt
programmers$ python test.py vuln-banners.txt
[-] vuln-banners.txt access denied.
```

## The Python Standard Library

Python's library is pretty much the collection of almost every element there is in this programming language. This extensive collection contains several built-in modules that allow you to access different functionalities in the system. The Python's standard library is also responsible for providing you access to modules, which are designed to enhance Python's inherent portability. This means that you are able to do away with platforms when it comes to creating your codes.

If you are running Python from a Windows machine, you are likely to have the entire standard library included in your installation. If you are operating using UNIX or any similar operating system, you may need to use the packaging tools available in your operating system if you want to get some of the optional components.

At this point, you already know the essentials in Python. As you create your own codes for hacking or import modules from libraries, you will be able to discover more functionalities and learn what they are for.

Since you are learning how to code in order to hack, the best way for you to pick up your pace is to learn as you create tools that you can use for hacking. This means that it is time for you to do the exciting stuff!

## Chapter 7: Setting Up for Hacking

At this point, you have a basic idea of how Python works and how programs were created using this programming language. Now, you are ready to learn how you can use Python scripts to compromise websites, networks, and more.

Learning how to hack entails being able to set up the right environment that you can work in order to develop your own exploitation tools. Since you have already installed Python and the standard library that comes with it, you are pretty much set up for hacking. All you need to do now is to install other tools and libraries that you can use for the exploits that will be detailed in this book.

### Installing Third Party Libraries

Third party libraries are essentially libraries that do not come native with your installation of Python. All you need to do to get them is to download them from a targeted source, perform uncompressing on the package that you just downloaded, and then change into the target directory.

As you might have already guessed, third party libraries are extremely useful when it comes to developing your own tools out of the resources that are already created by someone else. Since Python is a highly collaborative programming language, you can use libraries that you may find from website sources such as GitHub or the Python website and incorporate them into your code. There

Once you are inside the directory, you can install the downloaded package using the command python setup.py install. Take a look at this example to see how it is done:

```
programmer:~# wget http://xael.org/norman/python/python-nmap/python-nmap-0.2.4.tar.gz
--2012-04-24 15:51:51-- http://xael.org/norman/python/python-nmap/
python-nmap-0.2.4.tar.gz
Resolving xael.org... 194.36.166.10
Connecting to xael.org|194.36.166.10|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 29620 (29K) [application/x-gzip]
Saving to: `map.tar.gz'
100%[======================================>] 29,620 60.8K/s in 0.5s
2012-04-24 15:51:52 (60.8 KB/s) - `map.tar.gz' saved [29620/29620]
programmer:~# tar -xzf map.tar.gz
programmer:~# cd python-nmap-0.2.4
programmer:~# python setup.py install
running install
running build
running build_py
creating build
creating build/lib.linux-x86_64-2.6
creating build/lib.linux-x86_64-2.6/map
creating nmap/__init__.py -> build/lib.linux-x86_64-2.6/map
copying map/example.py -> build/lib.linux-x86_64-2.6/map
copying nmap/map.py -> build/lib.linux-x86_64-2.6/map
running install_lib
creating /usr/local/lib/python2.6/dist-packages/map
copying build/lib.linux-x86_64-2.6/map/__init__.py -> /usr/local/lib/
python2.6/dist-packages/map
copying build/lib.linux-x86_64-2.6/map/example.py -> /usr/local/lib/
python2.6/dist-packages/map
copying build/lib.linux-x86_64-2.6/map/map.py -> /usr/local/lib/
python2.6/dist-packages/map
running install_egg_info
Writing /usr/local/lib/python2.6/dist-packages/python_nmap-0.2.4.egg-info
```

What just happened here is that you were able to install a package that will allow you to parse
