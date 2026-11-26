and the main function of our program is:

```
const main = => {
const ast = acorn.parse(TEXT, { sourceType: 'module' })

const allNodes = []
walk.simple(ast, {
VariableDeclarator: (node, state) => {
if (node.init.type ==== 'ArrowFunctionExpression') {
state.push(node)
}
}
}, null, allNodes)

const names = {}
allNodes.forEach(node => insertCounter(names, node))
console.log(initializeCounters(names))
console.log(acodegen.gen(ast))
console.log(reportCounters())
}
```

To insert a count we call insertCounter to record the function's name and modify the node:

```
const insertCounter = (names, node) => {
const name = node.id.name
names[name] = 0

const body = node.init.body.body
const increment =
acorn.parse(`__counters['$${name}'] += 1`, { sourceType: 'module' })
body.unshift(increment)
}
```

Notice how we don't try to build the nodes by hand, but instead construct the string we need, use Acorn to parse that, and use the result. Doing this saves us from embedding multiple lines of JSON in our program and also ensures that if a newer version of Acorn decides to generate a different AST, our program will do the right thing automatically.
Finally, we need to add a couple of helper functions:

```
const initializeCounters = (names) => {
const body = Object.keys(names).map(n => `'$${n}': 0`).join(',\n')
return `const __counters = {\n${body}\n}`
}

const reportCounters = () => {
return 'console.log(__counters)'
}
```

and run it to make sure it all works:

```
const __counters = {
'funcOuter': 0,
'funcInner': 0
};
const funcOuter = param => {
__counters['funcOuter'] += 1;
return param + 1;
};
const funcInner = param => {
__counters['funcInner'] += 1;
```