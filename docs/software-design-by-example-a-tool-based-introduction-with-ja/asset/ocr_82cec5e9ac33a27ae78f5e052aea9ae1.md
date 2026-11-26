```
[15, "print", ["getA", "b", ["getV", "i"]],
[16, "setV", "i", ["add", ["getV", "i"], ["num", 1]]]
]
```

Building the source map from that is simple; for now, we just modify `exec` to ignore the line number:

```
import assert from 'assert'
import VirtualMachineBase from './vm.base.js'
class VirtualMachineSourceMap extends VirtualMachineBase {
  compile (lines) {
    const original = super.compile(lines)
    this.sourceMap = {}
    const result = original.map(command => this.transform(command))
    return result
  }

  transform (node) {
    if (!Array.isArray(node)) {
      return node
    }
    if (node.length === 0) {
      return []
    }
    const [first, ...rest] = node
    if (typeof first === 'number') {
      return [first, null, ...rest.map(arg => this.transform(arg))]
    }
    const [op, ...args] = rest
    this.sourceMap[first] = [op, first, ...args.map(arg => this.transform(arg))]
    return this.sourceMap[first]
  }

  exec (command) {
    const [op, lineNum, ...args] = command
    assert(op in this,
      `Unknown op ${op}()`)
    return this[op](args)
  }
}
export default VirtualMachineSourceMap
```

# It's not really cheating

We said that adding line numbers by hand was cheating, but it isn't. What we're actually doing is deferring a problem until we're sure we need to solve it. If our approach is clumsy or fails outright because of some aspect of design we didn't foresee, there will be been no point handling line numbers the 'right' way. A good rule for software design is to tackle the thing you're least sure about first, using temporary code in place of what you think you'll eventually need.