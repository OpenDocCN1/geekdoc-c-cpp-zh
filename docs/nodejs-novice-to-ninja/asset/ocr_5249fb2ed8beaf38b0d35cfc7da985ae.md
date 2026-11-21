# Chapter 12: Useful Node.js APIs

This chapter demonstrates a selection of regularly used APIs that are built in to the standard Node.js runtime. You’ve seen some in previous chapters of this book, but I hope the following sections will pique your interest and encourage you to browse the [Node.js API documentation](https://nodejs.org/api/).

# Module node: URL Imports

Node.js 14 and above support [node: imports](https://nodejs.org/api/modules.html#node:) for both ESM and CommonJS modules. Rather than using the API’s module name:

```
import path from 'path';
```

... you can reference it using an absolute node : URL:

```
import path from 'node:path';
```

This might be practical if you had another module named path or want to distinguish built-in APIs in your code.

# Process

The [process](https://nodejs.org/api/process.html) object provides information about your Node.js application as well as control methods. process is available globally: you can use it without import, although the Node.js documentation recommends you explicitly reference it:

```
import process from 'process';
```

We’ve used process.argv in other scripts to fetch commmand-line arguments:

```
const firstArg = process.argv[2];
```

[process.argv](https://nodejs.org/api/process.html#processargv) returns an array where the first two items are the Node.js