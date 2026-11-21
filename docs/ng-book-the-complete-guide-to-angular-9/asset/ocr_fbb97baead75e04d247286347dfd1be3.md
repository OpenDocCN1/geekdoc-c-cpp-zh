# # Creating your First Mobile Application with NativeScript and Angular

To be successful in developing NativeScript applications with Angular, you should already have the NativeScript CLI tool installed and either Xcode or the Android SDK installed, or both.

The goal here is to become familiar with the mobile application creation process and some of the UX and UI differences between an Angular web application and an Angular NativeScript application.

Using the Command Prompt (Windows) or Terminal (Mac and Linux), execute the following:

```
tns create NgProject --ng
```

The above command will create a project directory, NgProject, wherever your command line's active directory is located. The --ng flag indicates that we want to create an Angular with TypeScript project. It is necessary to use the --ng flag because NativeScript doesn't require Angular to build mobile applications. It is an option, one that we're going to take full advantage of.

# ## Adding Build Platforms for Cross Platform Deployment

While a project has been created and can be actively developed, there are no build platforms such as Android or iOS enabled for building and deployment.

To build for a specific platform, it must first be added. Using the NativeScript CLI, execute the following:

```
tns platform add [platform]
```

Just swap out [platform] with either android or ios depending on which you wish to add, remembering that iOS requires a Mac with Xcode installed.