+   • Running node --input-type=module index.js parses the entry script as ESM.

+   • Setting "type": "module" in package.json parses the entry script as ESM.

# # Importing CommonJS Modules in ES2015

Node.js can import a CommonJS module into an ESM file. For example:

```
import lib from './lib.cjs';
```

This usually works well, and Node.js makes syntax suggestions when problems occur.

# # Requiring ES2015 Modules in CommonJS

You can’t require an ES module in a CommonJS file. ESM modules load asynchronously, so they aren’t compatible with synchronous loading and execution in CommonJS.

One way around this is the dynamic import() function, which loads a module on demand:

```
// CommonJS script
(async () => {
const lib = await import('./lib.mjs');
// ... use lib ...
})();
```

Alternatively, the esm package provides a way to import ESM code in CommonJS.

This chapter’s video demonstrates how CommonJS and ESM modules can be used interchangeably.