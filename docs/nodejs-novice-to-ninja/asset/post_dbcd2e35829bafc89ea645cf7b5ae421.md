
necessary

- c. adding the other user's IP address to the message
- d. all of the above

## 5. Which best describes WebSocket code as used in the ws library?

- a. a message() call that triggers a "sent" event on the other device
- b. a send() call that triggers a "message" event on the other device
- c. a transmit() call that triggers a "received" event on the other device
- d. a send() call that triggers a "receive" event on the other device

## Chapter 12: Useful Node.js APIs

This chapter demonstrates a selection of regularly used APIs that are built in to the standard Node.js runtime. You’ve seen some in previous chapters of this book, but I hope the following sections will pique your interest and encourage you to browse the [Node.js API documentation](https://nodejs.org/api/).

### Module node: URL Imports

Node.js 14 and above support [node: imports](https://nodejs.org/api/modules.html#node:) for both ESM and CommonJS modules. Rather than using the API’s module name:

```
import path from 'path';
```

... you can reference it using an absolute node: URL:

```
import path from 'node:path';
```

This might be practical if you had another module named path or want to distinguish built-in APIs in your code.

### Process

The [process](https://nodejs.org/api/process.html) object provides information about your Node.js application as well as control methods. process is available globally: you can use it without import, although the Node.js documentation recommends you explicitly reference it:

```
import process from 'process';
```

We’ve used process.argv in other scripts to fetch command-line arguments:

```
const firstArg = process.argv[2];
```

[process.argv](https://nodejs.org/api/process.html#processargv) returns an array where the first two items are the Node.js executable path and the script name. The item at index 2 is the first argument passed.

Other useful properties and methods include:

- process.env: returns an object containing environment name/value pairs—such as process.env.NODE_ENV.
- process.cwd(): returns the current working directory.
- process.platform: returns a string identifying the operating system: 'aix', 'darwin' (macOS), 'freebsd', 'linux', 'openbsd', 'sunos', or 'win32' (Windows).
- process.uptime(): returns the number of seconds the Node.js process has been running.
- process.cpuUsage(): returns the user and system CPU time usage of the current process—such as { user: 12345, system: 9876 }. Pass the object back to the method to get a relative reading.
- process.memoryUsage(): returns an object describing memory usage in bytes.
- process.version: returns the Node.js version string—such as 18.0.0.
- process.report: generates a diagnostic report.
- process.exit(code): exits the current application. Use an exit code of 0 to indicate success or an appropriate error code where necessary.

process is also an event emitter (see the “Events” section): you can attach event handler functions to events such as 'beforeExit' to clean up before the process terminates. For example:

```
// clean up when the Node.js process terminates
process.on('beforeExit', code => {
  // ...
});
```

### exit Events

You can also define an exit handler function. However, this can't run asynchronous functions such as disconnecting from a database or outputting a log file, because the Node.js event loop will end on the current iteration and the program will terminate.

### OS

The os API has similarities to process (see the “Process” section above), but it can also return the following:

- os.cpus(): returns an array of objects with information about each logical CPU core. The “Clusters” section below references os.cpus() to fork the process. On a 16-core CPU, you’d have 16 instances of your Node.js application running to improve performance.
- os.hostname(): the OS host name.
- os.version(): a string identifying the OS kernel version.
- os.homedir(): the full path of the user’s home directory.
- os.tmpdir(): the full path of the operating system’s default temporary file directory.
- os.uptime(): the number of seconds the OS has been running.

### Util

The util module provides an assortment of useful JavaScript methods. One of the most useful is util.promisify(function), which takes an error-first callback style function and returns a promise-based function. (See the code in Chapter 9 for a demonstration.)

Further methods include:

- util.callbackify(function): takes a function that returns a promise and returns a callback-based function.
- util.isDeepStrictEqual(object1, object2): returns true when there's a deep equality between two objects (all child properties must match).
- util.format(format, [args]): returns a string using a printf-like format.
- util.inspect(object, options): returns a string representation of an object for debugging. This is similar to using console.dir(object, { depth: null, color: true });.
- util.stripVTControlCharacters(str): strips ANSI escape codes from a string.

util.types provides type checking for common JavaScript and Node.js values. For example:

```
import util from 'util';
util.types.isDate( new Date() ); // true
util.types.isMap( new Map() ); // true
util.types.isRegExp( /abc/ ); // true
util.types.isAsyncFunction( async () => {} ); // true
```

### URL

URL is another global object that lets you safely create, parse, and modify web URLs. For example:

```
const myURL = new URL('https://example.org:8000/path/?
abc=123#target');
console.dir(myURL, { depth: null, color: true });
```

The code above outputs this:

```
{
 href: 'https://example.org:8000/path/?
origin: 'https://example.org:8000',
protocol: 'https:',
username: '',
password: '',
host: 'example.org:8000',
hostname: 'example.org',
port: '8000',
pathname: '/path/',
search: '?abc=123',
searchParams: URLSearchParams { 'abc' => '123' },
hash: '#target'
}
```

You can view and change any property. For example:

```
myURL.port = 8001;
console.log( myURL.href );
// https://example.org:8001/path/?abc=123#target
```

You can then use the URLSearchParams API to modify query string values. For example:

```
myURL.searchParams.delete('abc');
myURL.searchParams.append('xyz', 987);
console.log( myURL.search );
// ?xyz=987
```

There are also methods for converting file system paths to URLs and back again.

The dns module provides name resolution functions so you can look up the IP address, name server, TXT records, and other domain information.

### File System

The fs API can create, read, update, and delete files, directories, and permissions. Recent releases of the Node.js runtime provide promise-based functions in fs/promises, which make it easier to manage asynchronous file operations.

### fs and path

You'll often use fs in conjunction with path to resolve file names on different operating systems.

The example code has a filecompress project, which compresses a text file (typically HTML, CSS, or JS) by removing whitespace and comments. (It's a demonstration—so please don't use it on real files! The compression process is simplistic and will mangle some files.)

The project has a lib/fileinfo.js module that returns information about a file system object using the stat and access methods:

```
// fetch file information
import { constants as fsConstants } from 'fs';
import { access, stat } from 'fs/promises';

export async function getFileInfo(file) {
	const fileInfo = {};

	try {
		const info = await stat(file);
		fileInfo.isFile = info.isFile();
		fileInfo.isDir = info.isDirectory();
	} catch (e) {
		return { new: true };
	}

	try {
		await access(file, fsConstants.R_OK);
		fileInfo.canRead = true;
	} catch (e) {}

	try {
		await access(file, fsConstants.W_OK);
		fileInfo.canWrite = true;
	} catch (e) {}

	return fileInfo;
}
```

When passed a filename, the function returns an object with information
