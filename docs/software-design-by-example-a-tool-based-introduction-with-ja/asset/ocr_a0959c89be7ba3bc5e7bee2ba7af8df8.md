![](bbox=[0.1, 0.06, 0.9, 0.24])

Figure 9.3: Using the Visitor pattern to evaluate a page template.

```
})
}
this.close(node)
}

open (node) {
assert(false,
'Must implement "open"')
}

close (node) {
assert(false,
'Must implement "close"')
}
}
export default Visitor
```

Visitor defines two methods called open and close that are called when we first arrive at a node and when we are finished with it (shown for the p node in Figure 9.3). The default implementations of these methods throw exceptions to remind the creators of derived classes to implement their own versions.

The Expander class is specialization of Visitor that uses an Env to keep track of variables. It imports a handler for each type of special node we support—we will write those in a moment—and uses them to process each type of node:

+   1. If the node is plain text, copy it to the output.
+   
+   2. If there is a handler for the node, call the handler's open or close method.
+   
+   3. Otherwise, open or close a regular tag.

```
import assert from 'assert'

import Visitor from './visitor.js'
import Env from './env.js'

import z_if from './z-if.js'
import z_loop from './z-loop.js'
import z_num from './z-num.js'
```