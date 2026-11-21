```
eslint file.js
```

Rather than installing it globally, you can run a local package by defining an npm script (see the “Using npm Scripts” section below) or using npx. This command works:

```
npx eslint file.js
```

# Listing Packages

To list all the packages installed in your project, enter `npm list` (or use the aliases `ls`, `la`, or `ll` in place of `list`).

![](bbox=[0.11, 0.36, 0.77, 0.61])

Older versions of npm show all packages and child packages. Add `--depth=0` to view the top-level installations only:

```
npm list --depth=0
```

The `--depth` argument can be used to view the package dependency tree to a specific level. For example, `npm list --depth=1` shows your installed packages and their immediate dependencies but doesn’t go any deeper.