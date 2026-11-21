The screenshot above shows a nodemon launch configuration. The **Add Configuration** button provides a nodemon option; it's only necessary to edit the "program" property to point at ${workspaceFolder}/webhello.js.

Save launch.json, then select nodemon from the drop-down list at the top of the Run and Debug pane, and click the green run icon.

![](bbox=[0.11, 0.24, 0.48, 0.34])

nodemon will launch your application. You can edit the code and set breakpoints or logpoints as before.

For further information, refer to the [VS Code launch configurations](https://code.visualstudio.com/docs/nodejs/nodejs-debugging#_launch-configurations).

VS Code can debug any Node.js application, but the following extensions can make life easier:

+   * Remote - Containers: connect to apps running in Docker containers
+   * Remote - WSL: connect to apps running on Linux in WSL on Windows

# ## Other Node.js Debugging Tools

The [Node.js Debugging Guide](https://code.visualstudio.com/docs/nodejs/nodejs-debugging) provides advice for other IDEs and editors including Visual Studio, JetBrains, WebStorm, Gitpod, and Eclipse. Atom also has a node-debug extension.

[ndb](https://github.com/google/ndb) offers an improved debugging experience with powerful features such as attaching to child processes and script blackboxing so that only code in specific folders is shown.

The [IBM report-toolkit for Node.js](https://github.com/IBM/node-report) works by analyzing data output when node runs with an `--experimental-report` option.

Finally, commercial services such as [LogRocket](https://logrocket.com) and [Sentry.io](https://sentry.io) integrate with