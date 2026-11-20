project (they are installed in the system folders on your machine) and there will be no reference to the package as a dependency in the package.json file.

There are some cases, however, when it makes sense to install a package globally. This is usually when the package is to be used on a system-wide basis, rather than just for a specific project.

To install a package globally, the global flag needs to be added to the install command:

```
npm install --global lodash
```

There are also some cases where it makes sense to have a global install as well as a local install. Lodash is a good example of this. You might want it available on your system so you can have quick access to the library when you're experimenting with code in the Node REPL, but you might also want it as a specific dependency in a web application you build. If you didn't install it locally, this would mean the code would work fine on your machine (because you have a global install), but it wouldn't work on a machine that didn't have a global install of Lodash. The easiest solution to this is to install the package both globally and locally. There is nothing wrong with this, it just means the files exist in two (or more) different places on your machine.

# ## Permissions

You need to be careful about permissions when installing packages globally. When you install locally, you are installing packages to a directory that the current user owns and has permission to alter. When you install globally you are sometimes required to install the package into a system directory that you don't have permission to access. This means you often need to sign in as a "super user" to install them. There are some security issues with doing this, and there can also be permission issues if packages try to alter or write to any files.

Three ways to fix this problem are explained on the npm website24.