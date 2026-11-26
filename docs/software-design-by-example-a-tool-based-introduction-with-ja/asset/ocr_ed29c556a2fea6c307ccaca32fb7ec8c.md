and then put the file doing the importing in the current directory:

```
import need from './need-path.js'
const imported = need('./imported-left.js')
imported('called from test-import-left.js')
```

We now need to set the variable NEED_PATH. There are many ways to do this in shell; if we only need the variable to exist for a single command, the simplest is to write it as:

```
NAME=value command
```

right before the command (on the same line). Here's the shell command that runs our test case using $PWD to get the current working directory:

```
NEED_PATH=$PWD/modules/ node test-import-left.js
```

```
loading value for imported-left.js
trying /u/staj/file-interpolator/modules/imported-left.js for \
imported-left.js
in LEFT with message "called from test-import-left.js"
```

Now let's create a second importable file in the modules directory:

```
// Define.
const report = (message) => {
  console.log('in RIGHT with message "${message}"')
}

// Export.
report
```

and load that twice to check that caching works:

```
import need from './need-path.js'
const imported = need('./imported-right.js')
imported('called from test-import-right.js')

const alsoImported = need('./imported-right.js')
alsoImported('called from test-import-right.js')
```

```
loading value for imported-right.js
trying /u/staj/file-interpolator/modules/imported-right.js for \
imported-right.js
in RIGHT with message "called from test-import-right.js"
returning cached value for imported-right.js
in RIGHT with message "called from test-import-right.js"
```

Interpolating files is straightforward once we have this machinery in place. We modify Cache.find to return a directory and a file path, then add an interpolate method to replace special comments: