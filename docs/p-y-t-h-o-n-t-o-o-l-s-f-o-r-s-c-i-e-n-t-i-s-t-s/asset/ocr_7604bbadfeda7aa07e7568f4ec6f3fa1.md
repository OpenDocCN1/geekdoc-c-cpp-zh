# Creating a New Environment

Let's create a new conda environment named `my_second_env`, given that we've already used Navigator to create `my_first_env`. In the Anaconda Prompt window or terminal, enter the following:

```
conda create --name my_second_env python
```

This will create a new environment with the current version of Python. Enter y when asked if you want to proceed (and continue to do this throughout the chapter).

> **NOTE** You can disable the verification prompt by adding the `--yes` or `-y` flag to the end of a command. This is helpful if you are automating processes, but you should avoid it with day-to-day work to lessen the chance of error.

If you want to install a particular version of Python, say 3.9, you can use this command (but don't run it now):

```
conda create --name my_second_env python=3.9
```

This command is subtle. Because we used a single equal sign (=) when assigning the Python version, the result is the latest version in the Python 3.9 tree (such as Python 3.9.4). To get exactly Python 3.9, you must use a double equal sign (==) when assigning the version number.

To install multiple packages when creating an environment, list them after the Python installation (don't do this now, either):

```
conda create --name my_second_env python numpy pandas
```

To activate the new environment, enter the following:

```
conda activate my_second_env
```

Next, let's check that the environment was created and is active:

```
conda env list
```

This will produce the list shown in Figure 2-15. The asterisk (*) marks the active environment. You can also see `my_first_env`, which we created with Navigator in the previous section, as well as environments that I created earlier, some of which we'll use later in this book.

So that you're always cognizant of which environment is active, the command prompt now includes the name of the environment (first line in Figure 2-15).

To see the list of the packages currently installed in the environment, enter `conda list`. This returns the package names, versions, build, and channel information. To see the contents of a `non-active` environment, such as `my_first_env`, use `conda list -n my_first_env`. Remember, `-n` is just shorthand for `--name`.