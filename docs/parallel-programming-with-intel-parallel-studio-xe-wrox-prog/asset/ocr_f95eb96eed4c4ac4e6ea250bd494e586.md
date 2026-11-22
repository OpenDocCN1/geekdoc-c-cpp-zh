# Creating a Build Specification File by Injection

The inspxe-inject utility automatically recognizes the Intel C++ compiler, Intel Fortran compiler, Microsoft C compiler, and the GNU GCC compiler. Figure 5-8 shows how the injection works.

The inspxe-inject utility launches a build. Each invocation of the compiler, linker, or librarian is recorded in a build specification file.

After creating the build specification file, you can use it to run an analysis. Start the analysis by calling the utility inspxe-runc. This replays every action in the build specification file, but uses the Intel compiler and adds options to enable Static Security analysis. This has the benefit that your main build could use another compiler, for example GCC, but the Intel compiler would still be used to perform the Static Security analysis. The results are placed in the folder specified on the command line (test1 in this example).

![](bbox=[0.5, 0.15, 0.88, 0.41])

You can either view the results from the GUI version of Inspector XE or query them from the command-line version of Inspector XE. When the results are first loaded into Inspector XE, each problem found is given a state.

Following is an example call to the inspxe-inject utility All the options after the -- are the build commands. In this example, make is called to perform a build:

```
inspxe-inject -save-spec myfile.spec -- make
```

After creating the specification file, use inspxe-runc to launch an analysis:

```
inspxe-runc -spec-file myfile.spec -r test1
```

# Utility Options

Table 5-3 shows the command-line options available with the inspxe-inject utility.

| OPTION | DESCRIPTION |
|---|---|
| -?, -h, -help | Displays brief tool description and usage |
| -V, -version | Displays version information |
| -option-file=<string> | Specifies the file that contains a list of tool options |
| -tmp-dir=<string> | Uses the specified directory to store temporary files |