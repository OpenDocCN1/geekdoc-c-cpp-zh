If you don't specify a channel, Anaconda will automatically use the channel at the top of the channels configuration list in your .condarc file. To see your channels list, enter:

```
conda config --show channels
```

which produces this output:

```
channels:
  - conda-forge
  - defaults
```

As configured in this example, Anaconda will look for packages in the conda-forge channel first.

If the package you're looking for is in the highest priority channel, it will be installed, even if more up-to-date versions are available in the next channel in the list. In this case, if you install Matplotlib without specifying a version or channel, you'll end up with the most up-to-date version available, as conda-forge has top priority.

When I repeat the previous exercise for the pillow package, I see that both channels use the same version (8.2.0), so the channel doesn't matter. Now, let's install both packages together in my_second_env, specifying the latest versions (use the version numbers shown here or update them to whatever is current for you):

```
conda install matplotlib=3.4.2 pillow=8.2.0
```

Now let's verify the installation:

```
conda list
```

You should see the correct versions for the packages as well as the conda-forge source channel. The defaults channel, however, will appear as a blank in the “Channel” column.

If you want conda to install the newest version of a package in any listed channel, you can turn off the channel priority order using this command:

```
conda config --set channel_priority: false
```

You can force conda to use a specific channel by using the --channel flag and the name of the channel, like this (for the defaults channel):

```
conda install -c defaults matplotlib=3.3.4
```

To get the most up-to-date version available on that channel, you can leave off the version number, though this is not advised.