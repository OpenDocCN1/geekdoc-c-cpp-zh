It's imported by this script:

```
```javascript
// ESM one.mjs
console.log('running one');
import { hello } from './two.mjs';
console.log(hello);
```
```

This is the output when running node one.mjs:

```
```
running two
running one
hello from two
```
```

Now consider this CommonJS module:

```
```javascript
// CommonJS two.cjs
console.log('running two');
module.exports = 'Hello from two';
```
```

It's required by this script:

```
```javascript
// CommonJS one.cjs
console.log('running one');
const hello = require('./two.cjs');
console.log(hello);
```
```

This is the output when running node one.cjs:

```
```
running one
running two
hello from two
```
```

**Execution order is critical in some applications—and what would happen if ES2015 and CommonJS modules were mixed in the same file?**

It took several years for ESM support to arrive in Node.js. The following approach was adopted to resolve potential compatibility problems:

+   - CommonJS is the default (or set "type": "commonjs" in package.json).
+   - Any file with a .cjs extension is parsed as CommonJS.
+   - Any file with a .mjs extension is parsed as ESM.