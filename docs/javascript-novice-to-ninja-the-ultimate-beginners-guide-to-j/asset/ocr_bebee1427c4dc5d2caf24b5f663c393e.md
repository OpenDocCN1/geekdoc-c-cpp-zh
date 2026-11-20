![](bbox=[0.095, 0.065, 0.145, 0.115])

# Use npm To Remove Packages

You can easily remove a package that has been installed locally by simply deleting its directory from the node_modules directory, but it is preferable to use npm as this will also take care of removing any redundant dependencies as well as updating the package.json file to reflect the changes.

To remove it from the dependencies in package.json, you will need to use the save flag:

```
npm uninstall --save lodash
```

If it was installed as a devDependency, you will need to add the --save-dev flag to remove it from the package.json file:

```
npm uninstall --save-dev jest
```

Global packages can be uninstalled by adding the --global or -g to the uninstall command:

```
npm uninstall --global lodash
```

# Aliases

npm uses a number of aliases for common commands that can be used to cut down on a few keystrokes.

i is an alias for install un is an alias for uninstall up is an alias for update ls is an alias for list

# Yarn

Yarn25 has emerged recently as a popular alternative to npm. It was developed to try and get around some problems that npm had with the speed and consistency