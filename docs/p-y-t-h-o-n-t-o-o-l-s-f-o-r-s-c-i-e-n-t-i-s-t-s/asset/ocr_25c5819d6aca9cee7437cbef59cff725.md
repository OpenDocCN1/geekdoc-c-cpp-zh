It then continues the installation, which may take a few minutes to complete. When the installer asks, “Do you wish the installer to initialize Anaconda3 by running conda init?” the recommended answer is “yes.” If for some reason you decide to say “no,” see the instructions and FAQ on the installation website.

When the installer finishes, you’ll see a message, thanking you for installing Anaconda. Ignore the link for installing the PyCharm or DataSpell IDE, as we’ll be using the Spyder IDE that comes preinstalled.

For the installation to take effect, you’ll need to either close and open your terminal window or enter the command source ~/.bashrc. To control whether each shell session has the base environment activated by default, run conda config --set auto_activate_base True. If base activation is not desired, set this to False. In general, you will want to use the base environment as the default.

To verify installation, open a terminal and type conda list. If Anaconda is working correctly, this will display a list of all installed packages and their version numbers. You can also enter anaconda-navigator to open Navigator.

# Getting to Know Anaconda Navigator

Anaconda Navigator is a desktop GUI. It provides a friendly point-and-click alternative to opening a command prompt or terminal and using typed commands to manipulate Anaconda. You can use Navigator to launch applications, search for packages on Anaconda.org or in a local Anaconda repository, manage conda environments, channels, and packages, and access a huge volume of training material. It works on Windows, macOS, and Linux.

# Launching Navigator

On Windows, the installer will create a Start menu shortcut for Navigator. For Linux or macOS with Anaconda installed via the *.sh installer (as we did previously), open a terminal and enter anaconda-navigator. If you used the GUI (.pkg) installer on macOS, click the Navigator icon in Launchpad.

# The Home Tab

Navigator opens with a window similar to the one shown in Figure 1-4. The app tiles, such as for Jupyter Notebook and Spyder, may be arranged differently in your view.