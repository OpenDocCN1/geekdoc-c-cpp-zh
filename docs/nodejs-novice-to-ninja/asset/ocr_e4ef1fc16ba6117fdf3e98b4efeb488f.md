executable path and the script name. The item at index 2 is the first argument passed.

Other useful properties and methods include:

+   - process.env: returns an object containing environment name/value pairs—such as process.env.NODE_ENV.
+   - process.cwd(): returns the current working directory.
+   - process.platform: returns a string identifying the operating system: 'aix', 'darwin' (macOS), 'freebsd', 'linux', 'openbsd', 'sunos', or 'win32' (Windows).
+   - process.uptime(): returns the number of seconds the Node.js process has been running.
+   - process.cpuUsage(): returns the user and system CPU time usage of the current process—such as { user: 12345, system: 9876 }. Pass the object back to the method to get a relative reading.
+   - process.memoryUsage(): returns an object describing memory usage in bytes.
+   - process.version: returns the Node.js version string—such as 18.0.0.
+   - process.report: generates a diagnostic report.
+   - process.exit(code): exits the current application. Use an exit code of 0 to indicate success or an appropriate error code where necessary.

process is also an event emitter (see the “Events” section): you can attach event handler functions to events such as 'beforeExit' to clean up before the process terminates. For example:

```
// clean up when the Node.js process terminates
process.on('beforeExit', code => {
  // ...
});
```