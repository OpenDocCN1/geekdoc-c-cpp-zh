there actually is a match found in the path? Any of these can cause problems that are challenging to diagnose.
In Visual Studio, you can define the search paths that are to be used by your project. This means that you are adding the paths intentionally. This eliminates a lot of the challenges, because Visual Studio can assume that you're aware of whether the references are appropriate for your project.
To add a search path to your project, right-click on the Search Paths item in the Solution Explorer and select Add Folder to Search Path. The standard Open File dialog appears. You choose a directory and it appears underneath the Search Paths node. Or you can add a .zip file by choosing the Add Zip Archive to Search Path option from the context menu.

# COOKIECUTTER EXTENSION

The idea behind a template in the Python world is to provide a mechanism to automatically generate code that is reused frequently within or across projects. To help support this productivity, Visual Studio 2017 includes support for the Cookiecutter template extension.
To get started with this workflow, launch the Cookiecutter window with the View . Cookiecutter Explorer option. The pane shown in Figure 20-8 appears.