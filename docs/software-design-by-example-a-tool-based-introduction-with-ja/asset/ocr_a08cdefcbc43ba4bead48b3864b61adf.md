```
const large = (caller) => {
  console.log('large from ${caller}')
  small.publicFunction('${caller} to large')
}

export default large

})(result, need)

undefined:2
import need from './need'
^^^^^^
SyntaxError: Cannot use import statement outside a module
at loadModule (/u/stjs/module-loader/load-module.js:8:8)
at need (/u/stjs/module-loader/need.js:8:22)
at /u/stjs/module-loader/test-need-large-module.js:3:15
at ModuleJob.run (internal/modules/esm/module_job.js:152:23)
at async Loader.import (internal/modules/esm/loader.js:166:24)
at async Object.loadESM (internal/process/esm_loader.js:68:5)
```

This doesn't work because import only works at the top level of a program, not inside a function. Our system can therefore only run loaded modules by needing them:

```
const small = need('./small-module.js')
const large = (caller) => {
  return small.publicFunction('large called from ${caller}')
}

module.exports = large
```

```
import need from './need.js'

const large = need('./large-needless.js')
console.log(large('main'))
```

```
full text for eval:
((module, need) => {
  const small = need('./small-module.js')

  const large = (caller) => {
    return small.publicFunction('large called from ${caller}')
  }

  module.exports = large

})(result, need)

full text for eval:
((module, need) => {
  const publicValue = 'public value'

  const privateValue = 'private value'

  const publicFunction = (caller) => {
    return `publicFunction called from ${caller}`
  }

  module.exports = { publicValue, publicFunction }
```