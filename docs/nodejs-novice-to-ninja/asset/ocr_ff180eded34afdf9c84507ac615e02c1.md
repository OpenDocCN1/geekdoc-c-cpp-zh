```
});
}
(async () => {
  await waitOneSec();
})();
```

CommonJS was the Node.js module standard until the arrival of ES2015 modules.

# ES2015 Modules (ESM)

A native JavaScript module standard was proposed in ES2015 (ES6).

Everything inside an ES2015 module is private by default and runs in strict mode (there's no need for 'use strict'). Public properties, functions, and classes are exposed using export. For example:

```
// lib.js
export const PI = 3.1415926;

// add values
export function sum(...args) {
  log('sum', args);
  return args.reduce((num, tot) => tot + num);
}

// multiply values
export function mult(...args) {
  log('mult', args);
  return args.reduce((num, tot) => tot * num);
}

// private logging function
function log(...msg) {
  console.log(...msg);
}
```

Alternatively, a single export statement can declare one or more public items. For example:

```
// lib.js
const PI = 3.1415926;
```