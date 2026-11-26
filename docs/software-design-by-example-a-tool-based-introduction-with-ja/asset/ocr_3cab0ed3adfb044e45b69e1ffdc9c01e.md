![](bbox=[0.32, 0.06, 0.68, 0.16])

Figure 2.1: How Node stores command-line arguments in process.argv.

# ## 2.1 How can we list a directory?

To start, let's try listing the contents of a directory the way we would in Python² or Java³:

```
import fs from 'fs'

const arcDir = process.argv[2]
const results = fs.readdirSync(arcDir)
for (const name of results) {
  console.log(name)
}
```

We use `import module from 'source'` to load the library `source` and assign its contents to `module`. After that, we can refer to things in the library using `module.component` just as we refer to things in any other object. We can use whatever name we want for the module, which allows us to give short nicknames to libraries with long names; we will take advantage of this in future chapters.

> **require versus import**
> 
> In 2015, a new version of JavaScript called ES6 introduced the keyword `import` for importing modules. It improves on the older `require` function in several ways, but Node still uses `require` by default. To tell it to use `import`, we have added `"type": "module"` at the top level of our Node package `.json` file.

Our little program uses the `fs`⁴ library which contains functions to create directories, read or delete files, etc. (Its name is short for "filesystem".) We tell the program what to list using command-line arguments, which Node automatically stores in an array called `process.argv`. The name of the program used to run our code is stored `process.argv[0]` (which in this case is `node`), while `process.argv[1]` is the name of our program (in this case `list-dir-wrong.js`). The rest of `process.argv` holds whatever arguments we gave at the command line when we ran the program, so `process.argv[2]` is the first argument after the name of our program (Figure 2.1).