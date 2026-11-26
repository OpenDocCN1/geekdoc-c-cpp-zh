If we run this program with the name of a directory as its argument, `fs.readdir` returns (the names of the things in that directory as an array of strings. The program uses `for (const name of results)` to loop over the contents of that array. We could use `let` instead of `const`, but it's good practice to declare things as `const` wherever possible so that anyone reading the program the variable isn't actually going to vary—doing this reduces the *cognitive load* on people reading the program. Finally, `console.log` is JavaScript's equivalent of other languages' print command; its strange name comes from the fact that its original purpose was to create log messages in the browser console. Unfortunately, our program doesn't work:

```
node list-dir-wrong.js .
```

```
node:internal/process/esm_loader:74
    internalBinding('errors').triggerUncaughtException(
                                ^
TypeError [ERR_INVALID_CALLBACK]: Callback must be a function. Received \
undefined
    at makeCallback (node:fs:181:3)
    at Object.readdir (node:fs:1030:14)
    at /wstaj/systems-programming/list-dir-wrong.js:4:20
    at ModuleJob._run (node:internal/modules/esm/module_job:154:23)
    at async Loader.import (node:internal/modules/esm/loader:177:24)
    at async Object.loadESM (node:internal/process/esm_loader:68:5) {
  code: 'ERR_INVALID_CALLBACK'
}
```

The error message comes from something we didn't write whose source we would struggle to read. If we look at the name of our file (list-dir-wrong.js) we see the error occurred on line 4; everything above that is inside `fs.readdir`, while everything below it is Node loading and running our program.

The problem is that `fs.readdir` doesn't return anything. Instead, its documentation says that it needs a callback function that tells it what to do when data is available, so we need to explore those in order to make our program work.

> > **A theorem**
> > 1. Every program contains at least one bug.
> > 2. Every program can be made one line shorter.
> > 3. Therefore, every program can be reduced to a single statement which is wrong.
> > — variously attributed

# 2.2 What is a callback function?

JavaScript uses a *single-threaded* programming model: as the introduction to this lesson said, it splits operations like file I/O into “please do this” and “do this when data is available”. `fs.readdir` is the first part, but we need to write a function that specifies the second part.