```
nano ~/.bashrc
```

Next, add the following lines to the end of the file:

```
export NPM_GLOBAL="$HOME/.npm-global"
export PATH="$NPM_GLOBAL/bin:$PATH"
```

Restart the Bash terminal or update the system manually with source ~/.bashrc.

You can now install global modules without sudo—including updates to npm itself:

```
npm install npm -gglobal
```

# ## How to Install Node.js on macOS

Open the nodejs.org home page in your browser and you'll be directed to download the Node.js .pkg installer for macOS. Launch the file, agree to the terms, and continue the installation.

Verify that Node.js and npm are installed correctly by running the following commands in the terminal to view their version numbers:

```
node -v
npm -v
```

# ## How to Install Node.js on Windows

You can perform a Windows installation of Node.js in three ways:

+   - on Windows directly
+   - on a Linux distro installed in WSL2 (refer to the “How to Install Node.js on Linux (or Windows WSL2)” section above)
+   - on both Windows and Linux!

To install on Windows, open the nodejs.org home page in your browser and you'll be directed to download the Node.js .msi installer. Launch the file,