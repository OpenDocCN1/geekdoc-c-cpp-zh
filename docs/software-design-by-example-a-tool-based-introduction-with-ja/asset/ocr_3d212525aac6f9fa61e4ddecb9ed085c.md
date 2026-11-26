```
import graphlib from '@dagrejs/graphlib';

import AddTimestamps from './add-stamps.js';

class UpdateOnTimestamps extends AddTimestamps {
  run () {
    const sorted = graphlib.alg.topsort(this.graph)
    const startTime = 1 * Math.max(...sorted.map(
      n => this.graph.node(n).timestamp))
    console.log('${startTime}: START')
    const endTime = sorted.reduce((currTime, node) => {
      if (this.isStale(node)) {
        console.log('${currTime}: ${node}')
        this.graph.node(node).recipes.forEach(
          a => console.log('  update ${a}'))
        this.graph.node(node).timestamp = currTime
        currTime += 1
      }
      return currTime
    }, startTime + 1)
    console.log('${endTime}: END')
  }

  isStale (node) {
    return this.graph.predecessors(node).some(
      other => this.graph.node(other).timestamp >=
        this.graph.node(node).timestamp
    )
  }
}

export default UpdateOnTimestamps
```

The run method:

+   1. gets a sorted list of nodes;
+   2. sets the starting time to be one unit past the largest file time; and then
+   3. uses Array.reduce to operate on each node (i.e., each file) in order. If that file is stale, we print the steps we would run and then update the file's timestamp. We only advance the notional current time when we do an update.

To check if a file is stale, we see if any of its dependencies currently have timestamps greater than or equal to its own. When we run this, it seems to do the right thing:

```
node driver.js ./update-stamps.js three-simple-rules.yml add-stamps.yml
```

```
9: START
9: B
update B from C
10: A
update A from B and C
11: END
```