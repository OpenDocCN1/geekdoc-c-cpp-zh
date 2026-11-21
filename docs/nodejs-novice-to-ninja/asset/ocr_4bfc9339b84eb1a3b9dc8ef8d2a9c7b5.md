```
// add values
function sum(...args) {
  log('sum', args);
  return args.reduce((num, tot) => tot + num);
}

// multiply values
function mult(...args) {
  log('mult', args);
  return args.reduce((num, tot) => tot * num);
}

// private logging function
function log(...msg) {
  console.log(...msg);
}

export { PI, sum, mult };
```

An import statement includes ES modules using either:

+   - a relative URL (starting ./ or ../)
+   - a fully qualified URL (such as file:///home/path/lib.js)
+   - its npm name following installation (express, chalk, etc.)

# Importing External URLs

Deno and browser JavaScript can import URLs from other domains:

```
import { someFunction } from 'https://example.com/lib.js';
```

This isn't supported in Node.js but will arrive in a future release. You can use an HTTPS loader, although it's slower than disk access, the module isn't cached, and there are security implications.

All ES modules and their submodules are resolved and imported once before your script executes. It doesn't matter where they're declared in your script.

You can import specific named items:

```
import { sum, mult } from './lib.js';
```