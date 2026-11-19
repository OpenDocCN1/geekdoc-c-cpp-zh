# 2. do...while loop:

```
do {
    loopBody
} while ( LoopCondition ) ;
```

+   a. Execute loopBody first.

+   b. Evaluate loopCondition.

+   c. Execute loopBody repeatedly until loopCondition is false.

# 3. for loop:

```
for ( initStatement; loopCondition; incrStmt ) {
    loopBody
}
```

+   a. Execute initStatement first.

+   b. Execute loopBody repeatedly until loopCondition is false.

+   c. After each execution of loopBody, execute incrStmt.

With each of these iteration structures, the loopBody code gets repeated as long as loopCondition evaluates to true. The do loop differs from the other two in that its loopCondition gets checked at the bottom of the loop, so its loopBody is always executed at least once.

A common programming error is to place a semicolon after the while:

```
while (notFinished()) ;
doSomething();
```

The first semicolon terminates the while statement entirely and produces a loop with an empty loopBody. Even though doSomething() is indented, it does not get executed inside the loop. The loopBody is responsible for changing the loopCondition. If notFinished() is initially true, then the empty loopBody causes an infinite loop. If notFinished() is initially false, then the loop terminates immediately and doSomething() gets executed exactly once.

C++ provides break and continue for finer control over code executed inside loops:

```
while (moreWorkToDo) {
    statement1;
    if ( specialCase ) continue;
    statement2;
}
```