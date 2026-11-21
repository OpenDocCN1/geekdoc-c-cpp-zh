+   • forEachChangedItem, for keys that were changed

Each method will call the provided callback with a record. For the key-value differ, this record will be an instance of the KVChangeRecord class.

```
KVChangeRecord (key: "likes", previousValue: null, currentValue: 10, _nextPrevious null, _next: null)
_next: null
_nextAdded: null
_nextChanged: null
_nextPrevious: null
_prev: null
_prevRemoved: null
_previous: null
currentValue: 10
key: "likes"
previousValue: 10
```

# Example of a KVChangeRecord instance

The important fields for understanding what changed are key, previousValue and currentValue.

Next, let's write a method that will log to the console a nice sentence about what changed:

```
code/advanced-components/src/app/lifecycle/differs/comment.component.ts
40 logChange(action, r) {
41   if (action == 'changed') {
42     console.log(
43       r.key,
44       action,
45       'from',
46       r.previousValue,
47       'to',
48       r.currentValue
49     );
50   }
51   if (action == 'added') {
52     console.log(action, r.key, 'with', r.currentValue);
53   }
54   if (action == 'removed') {
55     console.log(
56       action,
57       r.key,
58       'was ' + r.previousValue + ').
59     );
60   }
61 }
```