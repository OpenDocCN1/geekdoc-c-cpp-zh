The conda package manager, represented by the crane in Figure 2-1, finds and installs packages into your environments. Think of each package as a separate item packed in a shipping container like that heavy box of National Geographic magazines you should’ve recycled years ago.

The package manager ensures that you have the latest stable version of a package or of a version that you specify. It also finds and loads all the dependencies the main package needs to run at the correctly matched ver‐ sion. A dependency is just another Python package that provides supporting functionality. For example, Matplotlib (for plotting) and pandas (for data analysis) are both built on NumPy (Numerical Python) and won’t run without it. For this reason, it’s best to install all the packages that you’re going to need for a project at the same time, if possible, to avoid dependency conflicts.

If you’re worried that installing packages in each conda environment is poor space management, set your mind to rest. No copies are created. Conda downloads packages into a package cache, and each environment links to the appropriate packages in this cache.

By default, this package cache is in the pkgs directory of your Anaconda distribution. To find it, open Anaconda Prompt or a terminal (see the instructions in Chapter 1) and enter conda info. Depending on your oper‐ ating system, you should find the package cache at C:\Users\<username>\ anaconda3\pkgs (Windows), ~/opt/anaconda3 (macOS), or /home/<username>/ anaconda3/pkgs (Linux).

Of course, <username> here refers to your personal username. The macOS location shown is for the graphical installation. If you installed Anaconda using the shell, you can find it at /Users/<username>/anaconda3. In any case, the conda info command will reveal its location.

NOTE By default, each user has their own package cache that’s not shared with anyone else. It’s possible to set up a shared package cache to save disk space and reduce installa‐ tion times. If you want to share packages among multiple users, see the instructions at https://docs.anaconda.com/anaconda/user-guide/tasks/shared-pkg-cache/.

You can also use the conda info command (or conda info --envs) to show where your conda environments are stored. In Windows, for example, the default location is C:\Users\<username>\anaconda3\envs.

The base environment is created by default when you install Anaconda, and it includes a Python installation and core system libraries and depen‐ dencies of conda. As a general guideline, avoid installing additional packages into your base environment. If you need to install additional packages for a new project, first create a new conda environment.