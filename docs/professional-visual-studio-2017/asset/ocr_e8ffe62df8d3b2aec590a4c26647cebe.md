![](bbox=[0.16, 0.09, 0.88, 0.46])

# FIGURE 19-4

There are a number of additional files that are included in the project template but are not in a particular folder.

+   > app.js: This is the main file for the Express application. When the application is launched, this file is executed and within it, it defines all of the components that make up Express. This includes, for example, which routing files to use, the templating engine, the logging engine, how cookies are parsed, how the body of any request is parsed (URL-encoded JSON is the default), and how to handle errors (errors are handled differently in the development and production environments).

+   > package.json: This is, more or less, the configuration file for the application. It includes basic information, such as the name, description, version, and author of the application. It also contains a list of the dependencies, which is used by npm to retrieve the packages when required.

+   > Web.config/Web.debug.config: These files are not specifically required by the Node application. However, they are required to