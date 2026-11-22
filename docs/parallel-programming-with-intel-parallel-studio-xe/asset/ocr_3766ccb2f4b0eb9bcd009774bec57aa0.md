If you want the sources of a library to be part of the analysis, you must first perform the analysis on the library sources and build the library from the resulting pseudo-object modules. For example, in Figure 5-1, the contents of libb-a will participate fully in the error analysis, but libb-b, which might be a third-party library or some other library whose sources have not been analyzed, will not participate.

You can use either the GUI or the command-line version of Inspector XE to view or manage the results.

As you investigate the results using Inspector XE, record your conclusions by assigning state information to diagnostics. You can mark the problem as **Confirmed**, meaning it is a real issue that needs to be fixed, or as **Not a problem**, meaning the issue described in the diagnostic does not require fixing. This state information is carried forward from the previous result automatically when a new result is first loaded into Inspector XE.

When new results are loaded, Inspector XE constructs a problem-by-problem correspondence between the old and the new results. The correspondence engine is quite intelligent and is able to match problems between the old and new results, even if the sources have been moved around. Thanks to the correspondence engine, you should not have to reinvestigate old problems as your code grows and changes.

The steps for conducting a Static Security analysis are as follows:

# If you are building inside Visual Studio

+   1. Select the projects or solution that you want to analyze.

+   2. Invoke the menu item in the Build menu named Build Solution for Intel Static Security Analysis.

The first time you do this, a new build configuration, `Intel_SSA`, is created. The analysis session then commences by building this configuration.

# If you are **not** using Visual Studio

+   1. Create a new build configuration specifically for the analysis. This should be based on a debug build.

+   2. Adjust the settings for the new configuration, adding the compiler and linker options that enable Static Security analysis (see Table 5-1).

# TABLE 5-1: Options to Enable Static Security Analysis

| OPTION | DESCRIPTION |
|---|---|
| `/Qdiag-enable:sc([1|2|3])` (linux `-diag-enable:sc ..`) | Enables Static Security analysis. The number specifies the severity level of diagnostics reported, as follows:
1 — Only critical errors
2 — All errors
3 — All errors and warnings |
| `/Qdiag-enable:sc-include` (linux `-diag-enable:sc-include`) | Analyzes include files as well as source files. By default, apparent errors in include files are not reported. |