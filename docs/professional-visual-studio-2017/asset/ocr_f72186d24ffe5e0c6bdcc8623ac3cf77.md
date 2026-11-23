# TASK RUNNER EXPLORER

As you have seen throughout this chapter, Visual Studio 2017 has a lot of relatively new features aimed at improving the life of front-end web developers. Support for tools like Node and npm help increase the productivity of development environments that are commonly used in other platforms. To extend this a little further, Visual Studio 2017 also includes support for Task Runners, like grunt and gulp.

It might not be completely clear from the name what a Task Runner is used for. When you are creating a web-based application (or even other kinds of applications, but the Task Runner Explorer is mostly focused on web applications with a heavy front-end component), there are a large number of tasks that need to take place prior to deployment. This would include tasks like minifying the JavaScript (removing extraneous characters to minimize the file size), concatenating files, linting the JavaScript code (which checks the JavaScript for errors), and compiling various extensions (such as the SASS or LESS extensions for CSS). These are repetitive tasks that, once the proper commands have been determined, need to be run with each compilation and deployment.

The goal of a Task Runner is to automate the execution of these repetitive tasks. In the web front-end world, two of the leading task runners are known as grunt and gulp. Both of those tools are supported by the Task Runner Explorer. In this case, support means that if your project is configured to have either grunt tasks or gulp tasks, those tasks will be visible through the Task Runner Explorer and you can manipulate or execute them as described in this section. The examples in this chapter use grunt, but everything you see done using grunt could be done using gulp.

In the previous section, you used npm to install grunt into your projects. In this section, we will use grunt to demonstrate the functionality of the Task Runner Explorer window.

So that you can follow along, there are a couple of changes that need to be made to the `package.json` file, as well as the addition of a file named `gruntfile.js`.

To start with, add a `devDependencies` section to the `package.json` file. It should look like the following: