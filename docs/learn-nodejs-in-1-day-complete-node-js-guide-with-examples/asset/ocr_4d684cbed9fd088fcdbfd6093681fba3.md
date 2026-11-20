# # Managing third party packages with npm

As we have seen, the "Node package manager" has the ability to manage modules, which are required by Node.js applications.

Let's look at some of the functions available in the node package manager for managing modules

+   1. Installing packages in global mode – Modules can be installed at the global level, which just basically means that these modules would be available for all Node.js projects on a local machine.

The example below shows how to install the "express module" with the global option.

```
npm install express --global
```

The global option in the above statement is what allows the modules to be installed at a global level.

+   2. Listing all of the global packages installed on a local machine. This can be done by executing the below command in the command prompt

```
npm list --global
```

Below is the output which will be shown, if you have previously installed the "express module" on your system.

Here you can see the different modules installed on the local machine.