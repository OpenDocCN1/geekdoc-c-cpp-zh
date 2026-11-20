+   to include multiple statements in branch of if, must group statements into single statement using brace brackets

```
if (expression) {
    statement1,1
    statement1,2
    statement1,3
    ...
} else {
    statement2,1
    statement2,2
    statement2,3
    ...
}
```

+   advisable to always include brace brackets even when not necessary, as this avoids potential bugs caused by forgetting to include brackets later when more statements added to branch of if