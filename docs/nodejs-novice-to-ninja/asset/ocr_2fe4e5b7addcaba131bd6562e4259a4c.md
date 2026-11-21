```
npx rollup --config --environment NODE_ENV:development --
sourcemap --watch
--no-watch.clearScreen
```

It can therefore be defined as a script in package.json. For example:

```
"scripts": {
  "rollup": "rollup --config --environment NODE_ENV:development -
  -sourcemap
  --watch --no-watch.clearScreen"
}
```

Note that npx isn't required in the command, because npm can execute
locally installed packages.

You can now start the rollup command with npm run rollup.

Any number of scripts can be added to package.json, but each must have a
unique name.

# ## Special Scripts

The following script names can be defined when appropriate:

+   - "start": starts your application. You used it in previous chapters to
+     launch "nodemon index.js".
+   - "test": runs tests on your application code using a test runner such as
+     Mocha, Jest, or AVA.
+   - "stop": stops your application. This may only be necessary if your
+     application starts in the background. I've never used it!

The run command isn't required, so you can launch these scripts with npm
start, npm test, and npm stop.

# ## Pre and Post Scripts

Any script can have one or both of these:

+   - a "pre<name>" script, which automatically runs before "<name>"
+   - a "post<name>" script, which automatically runs after "<name>"