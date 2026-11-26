```
assert(this.graph.hasNode(node),
    `Graph does not have node ${node}`)
this.graph.node(node).timestamp = times[node]
}
const missing = this.graph.nodes().filter(
    n => !(timestamp in this.graph.node(n))
)
assert.strictEqual(missing.length, 0,
    `Timestamp missing for node(s) ${missing}`)
}

run () {
    console.log(this.graph.nodes().map(
        n => `${n}: ${JSON.stringify(this.graph.node(n))}`
    ))
}

export default AddTimestamps
```

**Not quite what we were expecting**

The steps defined in SkeletonBuilder.build don't change when we do this, so people reading the code don't have to change their mental model of what it does overall. However, if we had really in advance that we were going to want to add timestamps from a file, we would probably have added a step for that in the template method. And if someone ever wants to inject a new step between building the graph and adding timestamps, they will have to override addTimestamps and put their step at the top before calling super.addTimestamps, which will make the code a lot harder to understand.

Before we move on, let's make sure that adding timestamps works as we want:

```
node driver.js ./add-stamps.js three-simple-rules.yml add-stamps.yml
```

```
[
  'A': {"recipes":["update A from B and C"],"timestamp":"2"},
  'B': {"recipes":["update B from C"],"timestamp":"5"},
  'C': {"recipes":[],"timestamp":"8"}
]
```

# 10.4 How can we update out-of-date files?

To figure out which recipes to execute and in which order, we set the pretended current time to the latest time of any file, then look at each file in topological order. If a file is older than any of its dependencies, we update the file and its pretended timestamp to trigger an update of anything that depends on it.

We can pretend that updating a file always takes one unit of time, so we advance our fictional clock by one for each build. Using graphlib.alg.topsort to create the topological order, we get this: